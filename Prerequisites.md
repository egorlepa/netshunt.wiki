## Router Requirements

netshunt is designed for **Keenetic routers** running [Entware](https://github.com/Entware/Entware).

- **Architecture**: aarch64 (ARM 64-bit) — e.g. Keenetic Giga (KN-1012), Keenetic Ultra, and other models with Entware support
- **Entware**: must be installed and working (typically on a USB drive or internal storage)
- **SSH access**: you need SSH access to the router to install and run netshunt

## Transparent Proxy

netshunt **does not manage the proxy itself**. It simply redirects matched traffic to a local port — any transparent proxy listening on that port will work. netshunt doesn't care what's on the other end.

The proxy must be listening **before** you run `netshunt setup`. The default port is `1080`, but you can configure any port during setup.

Tested proxies: Shadowsocks (ss-redir), xray, sing-box, Hysteria 2. See [Proxy Setup](Proxy-Setup) for details.

## System Packages

Required packages are declared as opkg dependencies in the netshunt IPK package and will be **installed automatically** by opkg when you install netshunt:

| Package | opkg name | Purpose |
|---|---|---|
| ipset | `ipset` | Kernel IP set management |
| iptables | `iptables` | Firewall rules (NAT REDIRECT, TPROXY) |
| ip | `ip-full` | Policy routing for TPROXY (UDP) |
| dnscrypt-proxy | `dnscrypt-proxy2` | Encrypted DNS resolution (DoH/DoT) |

If installing manually (without the IPK), install them yourself:

```sh
opkg update
opkg install ipset iptables ip-full dnscrypt-proxy2
```

## Optional: TPROXY Support

UDP proxying requires the `xt_TPROXY` iptables module. If your iptables build doesn't include it, the setup wizard will offer to upgrade. Without TPROXY, only TCP traffic will be proxied (which covers most use cases).

## Next Steps

DNS resolution is handled by netshunt's built-in DNS forwarder — no external DNS server (e.g., dnsmasq) is required.

Once you have Entware, a transparent proxy running, and the required packages — proceed to [Installation](Installation).
