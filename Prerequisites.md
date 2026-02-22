# Prerequisites

## Router Requirements

netshunt is designed for **Keenetic routers** running [Entware](https://github.com/Entware/Entware).

- **Architecture**: aarch64 (ARM 64-bit) — e.g. Keenetic Giga (KN-1012), Keenetic Ultra, and other models with Entware support
- **Entware**: must be installed and working (typically on a USB drive or internal storage)
- **SSH access**: you need SSH access to the router to install and run netshunt

## Transparent Proxy

netshunt **does not manage the proxy itself**. You need a transparent proxy already configured and listening on a local port. netshunt redirects matched traffic to that port.

Compatible proxies:

| Proxy | Mode | Notes |
|---|---|---|
| **ss-redir** | Transparent redirect | Shadowsocks, use `-u` flag for UDP |
| **xray** | dokodemo-door inbound | V2Ray/Xray, configure `tproxy` for UDP |
| **sing-box** | tproxy/redirect inbound | Modern proxy with good UDP support |

The proxy must be listening **before** you run `netshunt setup`. The default port is `1080`, but you can configure any port during setup.

## System Packages

The setup wizard checks for these and offers to install them automatically:

| Package | opkg name | Purpose |
|---|---|---|
| ipset | `ipset` | Kernel IP set management |
| iptables | `iptables` | Firewall rules (NAT REDIRECT, TPROXY) |
| ip | `ip-full` | Policy routing for TPROXY (UDP) |
| dnsmasq | `dnsmasq-full` | DNS server with ipset support |
| dnscrypt-proxy | `dnscrypt-proxy2` | Encrypted DNS resolution (DoH/DoT) |

To install manually:

```sh
opkg update
opkg install ipset iptables ip-full dnsmasq-full dnscrypt-proxy2
```

## Optional: TPROXY Support

UDP proxying requires the `xt_TPROXY` iptables module. If your iptables build doesn't include it, the setup wizard will offer to upgrade. Without TPROXY, only TCP traffic will be proxied (which covers most use cases).

## Next Steps

Once you have Entware, a transparent proxy running, and the required packages — proceed to [Installation](Installation).
