---
title: "Selective IPv6 Side Router on Debian 12: Unicast RA with radvd"
slug: debian12-selective-ipv6-side-router-radvd-unicast-ra
translationKey: debian12-selective-ipv6-side-router-radvd-unicast-ra
description: "How to route dual-stack traffic from a specific computer through a Debian 12 side router using radvd targeted unicast high-priority RA and public DNS without affecting family devices."
date: 2026-12-29
lastmod: 2026-12-29
draft: false
tags:
  - Debian
  - IPv6
  - radvd
  - Side Router
  - sing-box
categories:
  - Linux
---

When using a main router for PPPoE and a Debian 12 mini-PC (NIC `enp1s0`) as a side router at home, changing only your computer's IPv4 gateway is not enough—its IPv6 default gateway still points to the main router, so dual-stack IPv6 traffic bypasses `sing-box` on the side router. Broadcasting high-priority RAs globally from the side router is not an option either, since that would take over family members' devices as well.

A clean fix is to use `radvd`'s `clients` whitelist to **send unicast high-priority RAs only to your own computer**.

```text
Main Router (192.168.31.1, normal home internet)
  ├─ Family devices: automatic settings, direct via main router
  ├─ Debian side router (192.168.31.2, enp1s0, fe80::2)
  └─ Personal PC Windows (192.168.31.3, fe80::10) -> receives unicast high RA only
```

> If your upstream connection (such as a 5G hotspot) does not provide a PD prefix at all, see: [OpenWrt IPv6 Relay Configuration Without Upstream PD](/en/p/openwrt-ipv6-relay-without-pd/).

## 1. Enable IPv6 Forwarding on Debian

Enabling `forwarding=1` on Linux makes the kernel ignore incoming RAs by default, which drops the side router's own IPv6 default route. Set `accept_ra = 2` on `enp1s0` at the same time (replace `enp1s0` with your actual NIC name):

```shell
sudo tee /etc/sysctl.d/99-ipv6-router.conf >/dev/null <<'EOF'
net.ipv6.conf.enp1s0.accept_ra = 2
net.ipv6.conf.all.forwarding = 1
net.ipv6.conf.enp1s0.accept_redirects = 0
EOF

sudo /usr/sbin/sysctl -p /etc/sysctl.d/99-ipv6-router.conf
```

Run `ip -6 route show default` afterward to confirm the side router still keeps its default route.

## 2. Configure Targeted Unicast RA in radvd

Install `radvd`:

```shell
sudo apt update
sudo apt install -y radvd
```

Run `ipconfig` on Windows to find your adapter's **Link-local IPv6 Address** (`fe80::...`), then edit `/etc/radvd.conf` on the side router:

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
        # Your PC's fe80 link-local address
        fe80::10;
    };
};
```

Key details:

- **`clients` whitelist**: Sends unicast RAs only to listed addresses instead of multicasting to the whole LAN, leaving family devices untouched.
- **No `prefix` block**: Public IPv6 prefixes are still assigned by the main router; the side router only takes over the default gateway.
- **`AdvDefaultLifetime 90`**: If the side router shuts down, your PC automatically falls back to the main router within 90 seconds.

Check syntax and enable the service:

```shell
sudo /usr/sbin/radvd -c -C /etc/radvd.conf
sudo systemctl enable --now radvd
```

## 3. Set Public DNS Manually on the PC

Point your PC's IPv4 gateway to the side router (e.g. `192.168.31.2`) and leave IPv6 address assignment on automatic.

One catch: **the link-local DNS (`fe80::...`) advertised by the main router sits on the same LAN, so DNS queries go straight to the main router without crossing the side router**. To fix this, manually set public DNS addresses outside your LAN subnet on the PC (such as `223.5.5.5` and `2606:4700:4700::1111`) so all DNS queries traverse the side router and enter `sing-box`.

You can set this in Windows network settings or via elevated PowerShell (replace `8` with your adapter's `ifIndex` from `Get-NetAdapter`):

```powershell
Set-DnsClientServerAddress -InterfaceIndex 8 `
  -ServerAddresses ("223.5.5.5","2606:4700:4700::1111")
ipconfig /flushdns
```

## 4. Test and Rollback

Test domestic and international IPv6 egress in Windows PowerShell:

```powershell
curl.exe -6 https://myip.ipip.net
curl.exe -6 https://ip.sb
```

- `myip.ipip.net` showing your home ISP public IPv6 and `ip.sb` showing the remote proxy IPv6 confirms everything is working.

To disable IPv6 takeover later:

```shell
# Stop radvd on the side router (Windows falls back to the main router within 90s)
sudo systemctl disable --now radvd
```

Then reset IPv4 and DNS back to automatic on Windows:

```powershell
Set-DnsClientServerAddress -InterfaceIndex 8 -ResetServerAddresses
ipconfig /flushdns
```
