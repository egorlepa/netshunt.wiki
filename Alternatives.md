There are several tools for selective traffic routing on Keenetic routers. This page compares them to help you understand the differences and choose the right one.

## Routing Approaches

Tools in this space fall into three categories based on how they handle traffic:

### Kernel-level selective routing (netshunt, kvas, keen-pbr)

```
Client DNS query → DNS forwarder resolves → IP added to ipset
Client TCP/UDP   → iptables checks dst IP against ipset → redirect to proxy/interface
```

Only matched traffic gets redirected. Everything else flows through the kernel's normal routing path with **zero overhead**. The routing decision is made by the kernel (iptables + ipset), not by any userspace application.

### Application-level routing (xkeen)

```
Client traffic → iptables redirects ALL traffic to Xray
Xray inspects connection → matches against routing rules
Xray decides: send through remote server OR "direct" outbound
```

**All traffic** passes through Xray, even connections that end up going direct. "Direct" is just an Xray outbound tag — the traffic still gets intercepted, parsed by Xray's routing engine, and forwarded. This adds a userspace hop to every single connection on the router.

### DPI bypass (nfqws, zapret)

```
Client traffic → netfilter NFQUEUE captures first few packets
nfqws modifies packet structure → reinjects into network stack
```

No proxy at all. These tools modify packets at the netfilter level to defeat Deep Packet Inspection. Useful when sites are blocked via DPI rather than IP-level blocks.

## Comparison Table

| | **netshunt** | **kvas** | **keen-pbr** | **xkeen** | **nfqws/zapret** |
|---|---|---|---|---|---|
| **Approach** | Kernel-level | Kernel-level | Kernel-level | Application-level | DPI bypass |
| **Language** | Go | Shell | Go | Shell | C |
| **Routing decision** | Kernel (ipset) | Kernel (ipset) | Kernel (ipset+fwmark) | Xray (userspace) | N/A (packet modification) |
| **Routes to** | Local proxy port | VPN/proxy | Interface (WG, OVPN) | Xray outbounds | Nowhere (direct, modifies packets) |
| **Proxy coupling** | None — any transparent proxy | VPN/Shadowsocks | None — any interface | Xray (or Mihomo) | No proxy needed |
| **Non-proxied traffic overhead** | Zero | Zero | Zero | All traffic through Xray | Near-zero (first few packets only) |
| **Web UI** | Built-in | No | No | Separate community project | No |
| **Packaging** | IPK (opkg) | Install script | IPK (opkg) | tar + install script | IPK (opkg) |
| **Shunt groups** | Yes — named, toggleable collections | No | List-based | No | N/A |
| **Geosite** | v2fly (on-demand update) | No | External lists | v2fly + AntiZapret + AntiFilter | Domain lists |
| **DNS** | Built-in Go forwarder + dnscrypt-proxy2 | dnsmasq + dnscrypt-proxy2 (or AdGuardHome) | dnsmasq | Xray built-in DNS | N/A |
| **UDP support** | TPROXY with graceful degradation | Depends on backend | Via routing table | Limited | QUIC support |
| **NDM hooks** | Idempotent hooks for fs, netfilter, wan, ifstatechanged | Init script | netfilter.d + ifstatechanged.d | Init.d autostart | NDM hooks |
| **Unit tests** | Yes | No | No | No | No |
| **Diagnostics** | Built-in healthchecks and domain probing | Debug output | No | Basic connectivity test | No |
| **IPv6** | Optional (disabled by default) | No | No | Supported | Supported |

## Detailed Comparisons

### netshunt vs kvas

[kvas](https://github.com/qzeleza/kvas) is the spiritual predecessor to netshunt. Both use the same kernel-level routing principle (ipset + iptables), though netshunt uses a built-in DNS forwarder while kvas relies on dnsmasq.

netshunt improves on kvas by:
- Rewriting everything in Go instead of shell scripts — typed, testable, maintainable
- Adding the **shunt abstraction** — named, toggleable groups of entries instead of a flat domain list
- Built-in **web UI** with dashboard, shunt management, diagnostics, and geosite import
- Proper **IPK packaging** with dependency resolution and lifecycle scripts
- **Geosite integration** — import curated domain categories from v2fly
- **Healthcheck system** — verify services, routing rules, ipset state, probe domains
- **Daemon with reconciler** — continuously ensures system state matches declared configuration
- **CLI + HTTP API** for programmatic control

### netshunt vs keen-pbr

[keen-pbr](https://github.com/maksimkurb/keen-pbr) is the closest architectural relative — also written in Go, also uses ipset + iptables at the kernel level.

The key difference is **what they route to**:
- **netshunt** redirects matched traffic to a **local proxy port** (REDIRECT/TPROXY). You run a transparent proxy (xray, sing-box, etc.) that forwards traffic through a tunnel.
- **keen-pbr** marks packets with **fwmark** and routes them to a **specific interface** (WireGuard, OpenVPN, etc.) via policy routing tables.

keen-pbr is the better choice if your tunnel is a kernel-level interface (WireGuard, OpenVPN TUN). netshunt is the better choice if you use a userspace proxy (xray, sing-box, ss-redir, hysteria).

### netshunt vs xkeen

[Xkeen](https://github.com/Skrill0/XKeen) takes a fundamentally different approach. Instead of kernel-level traffic selection, it sends **all traffic** through Xray and lets Xray's routing engine decide what to proxy and what to send direct.

This means every connection on the router — proxied or not — passes through Xray in userspace. netshunt's kernel-level approach adds **zero overhead** to non-proxied traffic.

Xkeen also tightly couples to Xray: it installs, configures, updates, and runs the Xray binary. netshunt is proxy-agnostic — swap from xray to sing-box without changing a single routing rule.

Xkeen's advantage is Xray's powerful routing engine: protocol sniffing, GeoIP rules, FakeDNS. netshunt's built-in DNS forwarder supports suffix, exact, keyword, and regexp domain matching.

### netshunt vs nfqws/zapret

[nfqws](https://github.com/Anonym-tsk/nfqws-keenetic) and [zapret](https://github.com/bol-van/zapret) solve a **different problem entirely**. They don't route traffic through a proxy — they modify packets at the netfilter level to defeat DPI (Deep Packet Inspection).

Techniques include injecting fake packets with bad checksums, fragmenting TLS ClientHello, reordering TCP segments — all to prevent DPI systems from identifying and blocking connections.

These tools are useful when blocks are implemented via DPI (inspecting packet contents) rather than IP-level blocking. They're complementary to netshunt — you could use both together if needed.
