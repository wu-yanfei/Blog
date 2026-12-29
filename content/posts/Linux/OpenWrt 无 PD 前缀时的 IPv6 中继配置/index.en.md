---
title: "OpenWrt IPv6 Relay Configuration Without Upstream PD"
slug: openwrt-ipv6-relay-without-pd
translationKey: openwrt-ipv6-relay-without-pd
description: "Steps to configure OpenWrt odhcpd in relay mode so downstream devices obtain native public IPv6 when an upstream 5G hotspot provides only a single /64 without DHCPv6-PD."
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

When connecting an OpenWrt router behind a 5G hotspot (such as an F50 via USB tethering), the carrier usually assigns only a single `/64` without delegating a PD prefix (`ipv6-prefix` is empty). As a result, the router itself gets a public IPv6 address, while computers behind it do not.

Instead of setting up NAT66, switching OpenWrt's `odhcpd` to **relay mode** lets downstream devices share the upstream `/64` and get native public IPv6 directly.

```text
5G Hotspot (USB tethering) -> OpenWrt (wan6 / lan relay) -> Mac & downstream devices
```

> If your home main router already has public IPv6 and you only want specific personal computers to route through a Debian side router without affecting family devices, see: [Selective IPv6 Side Router on Debian 12: Unicast RA with radvd](/en/p/debian12-selective-ipv6-side-router-radvd-unicast-ra/).

## 1. Enable IPv6 Relay

First verify that `wan6` on the router already has a public IPv6 address:

```shell
ip -6 addr show
```

Then enable relay mode either in LuCI or over SSH, and reconnect Wi-Fi on your computer afterward.

### Option 1: LuCI Web UI

Go to **Network → Interfaces**, and edit **DHCP Server → IPv6 Settings** on both `wan6` and `LAN`:

- **`wan6` (upstream)**: Check **Designated master**; set `RA-Service`, `DHCPv6-Service`, and `NDP-Proxy` to **relay mode** (keep "Ignore interface" checked under General Setup so IPv4 DHCP does not run on WAN).
- **`LAN` (downstream)**: Leave Designated master unchecked; set `RA-Service`, `DHCPv6-Service`, and `NDP-Proxy` to **relay mode**.

### Option 2: SSH Commands

Back up `/etc/config/dhcp`, apply relay mode, and restart `odhcpd`:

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

## 2. Check DNS and sing-box Settings

Make sure `dnsmasq` is not filtering out IPv6 `AAAA` records:

```shell
uci get dhcp.@dnsmasq[0].filter_aaaa
```

If it outputs `1`, set it to `0` and restart `dnsmasq`:

```shell
uci set dhcp.@dnsmasq[0].filter_aaaa='0'
uci commit dhcp
/etc/init.d/dnsmasq restart
```

If the router runs a dual-stack `sing-box` TUN setup, also check `dns.strategy` in its config and make sure it is not set to `ipv4_only` (use `prefer_ipv4` or leave it unset).

## 3. Test and Rollback

Reconnect Wi-Fi on the Mac and test IPv6 connectivity and dual-stack routing:

```shell
ifconfig | grep inet6
ping6 -c 4 240c::6666
curl -6 https://myip.ipip.net
curl -6 https://ip.sb
```

- `myip.ipip.net` returning the Mac's own carrier public IPv6 confirms native direct access;
- `ip.sb` returning the remote proxy node's IPv6 confirms dual-stack split routing.

To restore the previous configuration if needed:

```shell
cp /etc/config/dhcp.bak /etc/config/dhcp
/etc/init.d/odhcpd restart
/etc/init.d/dnsmasq restart
```
