---
title: "OpenWrt 无 PD 前缀时的 IPv6 中继配置"
slug: openwrt-ipv6-relay-without-pd
translationKey: openwrt-ipv6-relay-without-pd
description: "记录上游（如 5G 随身 Wi-Fi）仅分配单个 /64、没有 PD 前缀时，在 OpenWrt 中通过 odhcpd 中继模式让下游设备获取原生公网 IPv6 的配置步骤。"
date: 2026-12-29
lastmod: 2026-12-29
draft: false
tags:
  - OpenWrt
  - ImmortalWrt
  - IPv6
  - odhcpd
  - sing-box
categories:
  - Linux
---

用 5G 随身 Wi-Fi（如 F50 USB 共享）接 OpenWrt 路由器时，运营商通常只给单个 `/64` 地址，没有下发 PD 前缀（`ipv6-prefix` 为空）。结果路由器自己有公网 IPv6，连在后面的电脑却拿不到公网 IPv6。

不需要搞 NAT66，直接把 OpenWrt 的 `odhcpd` 改成**中继模式**，就能让下游设备共用上游的 `/64` 拿到原生公网 IPv6。

```text
5G 随身 Wi-Fi (USB 共享) -> OpenWrt (wan6 / lan 中继) -> Mac 等下游设备
```

> 如果是家里主路由已有公网 IPv6、只想让自己的电脑走 Debian 旁路由而不影响家人，可以看另一篇：[Debian 12 选择性 IPv6 旁路由：radvd 定向单播 RA](/p/debian12-selective-ipv6-side-router-radvd-unicast-ra/)。

## 1. 开启 IPv6 中继

先确认路由器 `wan6` 自己已经拿到公网 IPv6：

```shell
ip -6 addr show
```

然后通过网页或命令行开启中继（二选一即可），改完后把电脑 Wi-Fi 断开重连一次。

### 方式一：LuCI 网页设置

进入 **网络 → 接口**，分别编辑 `wan6` 和 `LAN` 的 **DHCP 服务器 → IPv6 设置**：

- **`wan6`（上游）**：勾选 **指定的主接口**；`RA 服务`、`DHCPv6 服务`、`NDP 代理` 全部选 **中继模式**（常规设置里保持勾选“忽略此接口”，不要在 WAN 口开 IPv4 DHCP）。
- **`LAN`（下游）**：不勾选主接口；`RA 服务`、`DHCPv6 服务`、`NDP 代理` 全部选 **中继模式**。

### 方式二：SSH 命令行设置

先备份原配置，再改为中继模式并重启 `odhcpd`：

```shell
cp /etc/config/dhcp /etc/config/dhcp.bak

uci set dhcp.wan6=dhcp
uci set dhcp.wan6.interface='wan6'
uci set dhcp.wan6.ignore='1'
uci set dhcp.wan6.master='1'
uci set dhcp.wan6.ra='relay'
uci set dhcp.wan6.dhcpv6='relay'
uci set dhcp.wan6.ndp='relay'

uci set dhcp.lan.master='0'
uci set dhcp.lan.ra='relay'
uci set dhcp.lan.dhcpv6='relay'
uci set dhcp.lan.ndp='relay'

uci commit dhcp
/etc/init.d/odhcpd restart
```

## 2. 检查 DNS 与 sing-box 设置

确认 `dnsmasq` 没有过滤 IPv6 的 `AAAA` 记录：

```shell
uci get dhcp.@dnsmasq[0].filter_aaaa
```

如果输出是 `1`，改成 `0` 并重启 `dnsmasq`：

```shell
uci set dhcp.@dnsmasq[0].filter_aaaa='0'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

如果路由器上跑了 `sing-box` 双栈 TUN，顺手检查配置文件里的 `dns.strategy`，不要设成 `ipv4_only`（需要双栈解析可设为 `prefer_ipv4` 或留空）。

## 3. 测试与恢复

电脑重连 Wi-Fi 后，在终端测试 IPv6 地址和国内外分流出口：

```shell
ifconfig | grep inet6
ping6 -c 4 240c::6666
curl -6 https://myip.ipip.net
curl -6 https://ip.sb
```

- `myip.ipip.net` 返回电脑自己的运营商公网 IPv6，说明原生直连正常；
- `ip.sb` 返回远端代理节点的 IPv6，说明双栈分流正常。

如需恢复修改前的配置：

```shell
cp /etc/config/dhcp.bak /etc/config/dhcp
/etc/init.d/odhcpd restart
/etc/init.d/dnsmasq restart
```
