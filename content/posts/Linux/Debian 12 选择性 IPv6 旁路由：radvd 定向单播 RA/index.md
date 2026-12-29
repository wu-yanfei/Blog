---
title: "Debian 12 选择性 IPv6 旁路由：radvd 定向单播 RA"
slug: debian12-selective-ipv6-side-router-radvd-unicast-ra
translationKey: debian12-selective-ipv6-side-router-radvd-unicast-ra
description: "记录在家庭网络中用 Debian 12 做旁路由时，通过 radvd 向指定电脑定向单播高优先级 RA 并配置公网 DNS，实现个人设备双栈分流且不影响家人设备的方法。"
date: 2026-12-29
lastmod: 2026-12-29
draft: false
tags:
  - Debian
  - IPv6
  - radvd
  - 旁路由
  - sing-box
categories:
  - Linux
---

家里用主路由拨号、Debian 12 小主机（网卡 `enp1s0`）做旁路由时，只把个人电脑的 IPv4 网关改成旁路由是不够的——电脑的 IPv6 默认网关还是主路由，双栈连接走 IPv6 时会直接绕过旁路由上的 `sing-box`。但旁路由也不能向全网广播高优先级 RA，否则家里人的设备也会被一起接管。

比较省心的做法是：用 `radvd` 的 `clients` 白名单，**只给自己的电脑单播高优先级 RA**。

```text
主路由 (192.168.31.1, 全网正常上网)
  ├─ 家人设备：保持自动获取，直连主路由
  ├─ Debian 旁路由 (192.168.31.2, enp1s0, fe80::2)
  └─ 个人电脑 Windows (192.168.31.3, fe80::10) -> 仅这台接收旁路由单播高优先级 RA
```

> 如果是随身 Wi-Fi 等上游没有下发 PD 前缀导致下游没公网 IPv6，可以看另一篇：[OpenWrt 无 PD 前缀时的 IPv6 中继配置](/p/openwrt-ipv6-relay-without-pd/)。

## 1. 开启 Debian IPv6 转发

Linux 开启 `forwarding=1` 后默认会忽略主路由发来的 RA，导致旁路由自己丢掉 IPv6 默认路由。所以必须同时把网卡 `enp1s0` 的 `accept_ra` 设为 `2`（把 `enp1s0` 换成你自己的实际网卡名）：

```shell
sudo tee /etc/sysctl.d/99-ipv6-router.conf >/dev/null <<'EOF'
net.ipv6.conf.enp1s0.accept_ra = 2
net.ipv6.conf.all.forwarding = 1
net.ipv6.conf.enp1s0.accept_redirects = 0
EOF

sudo /usr/sbin/sysctl -p /etc/sysctl.d/99-ipv6-router.conf
```

执行后用 `ip -6 route show default` 确认旁路由自己的默认路由还在即可。

## 2. 配置 radvd 定向单播

安装 `radvd`：

```shell
sudo apt update
sudo apt install -y radvd
```

先在 Windows 上用 `ipconfig` 查看无线/有线网卡的**本地链接 IPv6 地址**（`fe80::...`），然后编辑旁路由上的 `/etc/radvd.conf`：

```text
interface enp1s0
{
    AdvSendAdvert on;
    MinRtrAdvInterval 10;
    MaxRtrAdvInterval 30;
    AdvDefaultLifetime 90;
    AdvDefaultPreference high;

    clients
    {
        # 填入自己电脑的 fe80 链路本地地址
        fe80::10;
    };
};
```

几个关键点：

- **`clients` 白名单**：只给列表里的地址发单播 RA，不会向全网组播，家人设备完全感知不到旁路由。
- **不写 `prefix`**：公网 IPv6 前缀仍然由主路由下发，旁路由只负责接管默认网关。
- **`AdvDefaultLifetime 90`**：万一旁路由关机维护，最多 90 秒电脑就会自动切回主路由上网。

检查语法并设置开机自启：

```shell
sudo /usr/sbin/radvd -c -C /etc/radvd.conf
sudo systemctl enable --now radvd
```

## 3. 手动修改电脑 DNS

电脑的 IPv4 手动填旁路由网关（如 `192.168.31.2`），IPv6 保持自动获取即可。

但要注意一个坑：**主路由广播的链路本地 DNS（`fe80::...`）和电脑在同一个局域网内，电脑查 DNS 会直连主路由，不经过旁路由网关**。解决办法是直接在电脑网卡上手动填局域网外的公网 DNS（比如 `223.5.5.5` 和 `2606:4700:4700::1111`），这样 DNS 请求就必须经过旁路由，由 `sing-box` 正常劫持分流。

可以在 Windows 网络设置界面改，也可以用管理员 PowerShell（把 `8` 换成 `Get-NetAdapter` 查到的网卡 `ifIndex`）：

```powershell
Set-DnsClientServerAddress -InterfaceIndex 8 `
  -ServerAddresses ("223.5.5.5","2606:4700:4700::1111")
ipconfig /flushdns
```

## 4. 测试与恢复

在 Windows PowerShell 测试国内外 IPv6 出口：

```powershell
curl.exe -6 https://myip.ipip.net
curl.exe -6 https://ip.sb
```

- `myip.ipip.net` 显示家里的运营商公网 IPv6；
- `ip.sb` 显示远端代理节点的 IPv6，即配置完成。

如果以后想停用旁路由 IPv6 接管：

```shell
# 旁路由停掉 radvd（90 秒内电脑 IPv6 网关自动回主路由）
sudo systemctl disable --now radvd
```

电脑端再把 IPv4 和 DNS 改回自动获取即可：

```powershell
Set-DnsClientServerAddress -InterfaceIndex 8 -ResetServerAddresses
ipconfig /flushdns
```
