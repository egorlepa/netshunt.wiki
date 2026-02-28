netshunt includes a built-in DNS forwarder that intercepts DNS responses, matches domains against shunt entries, and tracks resolved IPs in the kernel ipset. This page explains how it works and how to tune it.

## DNS Pipeline

```mermaid
flowchart LR
    Clients([LAN Clients]) -->|port 53| Forwarder[netshunt forwarder :53]
    Forwarder -->|forward| dnscrypt[dnscrypt-proxy :9153]
    dnscrypt --> upstream((Encrypted Upstream))
    Forwarder -.->|matched| ipset4[(ipset bypass)]
    Forwarder -.->|matched IPv6 ‹if enabled›| ipset6[(ipset bypass6)]
```

1. **LAN clients** send DNS queries to port 53 on the router
2. **netshunt forwarder** receives the query and forwards it to dnscrypt-proxy
3. **dnscrypt-proxy** resolves the query via an encrypted upstream (DNS-over-HTTPS or DNS-over-TLS)
4. When the response comes back, the forwarder checks if the queried domain matches any rule in the **matcher**
5. If it matches, the resolved A record IPs are passed to the **tracker**, which adds them to the ipset table. When IPv6 is enabled (`ipv6: true`), AAAA records are also tracked and added to the IPv6 ipset. When IPv6 is disabled (default), AAAA records are stripped from the response to prevent IPv6 bypass

This is the core mechanism: traffic can only be redirected to the proxy if the destination IP is in the ipset. For domain entries, the forwarder handles this transparently at DNS query time.

All DNS traffic from the LAN is force-redirected to the local forwarder via DNAT rules, even if a client uses a hardcoded DNS server. This prevents clients from bypassing the ipset mechanism.

## DNS Override (Keenetic)

Keenetic routers handle DNS on port 53 by default. The setup wizard enables `dns-override` to delegate DNS to the netshunt forwarder. This is managed automatically by setup and uninstall.

## Forwarder Configuration

The forwarder is configured via `dns.listen_addr` in [config.yaml](Configuration):

| Setting | Default | Description |
|---|---|---|
| `dns.listen_addr` | `:53` | Address the forwarder listens on (e.g. `:53`, `127.0.0.1:53`) |
| `dnscrypt.port` | `9153` | Upstream dnscrypt-proxy port |

The forwarder starts automatically as part of the netshunt daemon. It serves both UDP and TCP DNS queries.

## Domain Matching

The forwarder uses 4 match types for domain entries. Bare domains (without a prefix) default to suffix matching.

| Match Type | Prefix | Example Entry | Matches |
|---|---|---|---|
| Suffix | `domain:` or bare | `example.com` | `example.com`, `sub.example.com`, `a.b.example.com` |
| Exact | `full:` | `full:example.com` | `example.com` only |
| Keyword | `keyword:` | `keyword:tube` | `youtube.com`, `tubegalore.net`, etc. |
| Regexp | `regexp:` | `regexp:^.+\.google\.` | `maps.google.com`, `mail.google.co.uk`, etc. |

The matcher is thread-safe and updated atomically by the reconciler whenever shunt entries change.

## Domain-to-IP Tracking

The **tracker** maintains a bidirectional mapping between domains and their resolved IPs:

- **Forward map**: domain → IPs — tracks which IPs belong to each domain
- **Reverse map**: IP → domains — reference counting ensures an IP is only removed from ipset when no domain needs it

Key behaviors:

- IPv4 (A record) IPs are always tracked and added to the `bypass` ipset. IPv6 (AAAA record) IPs are tracked and added to the `bypass6` ipset only when IPv6 is enabled (`ipv6: true` in config)
- IPs are added to ipset immediately when a matched DNS response arrives
- IPs persist in the map (and ipset) until the domain is removed from shunts or the daemon restarts — DNS TTLs are intentionally ignored to prevent mid-session routing interruptions
- When a domain is removed from shunts, the tracker removes its IPs from the ipset (unless another domain still references them)

> Direct IP and CIDR entries skip the forwarder entirely — they are added to the appropriate ipset directly by the reconciler.

## IPv6 Support

IPv6 routing is **optional and disabled by default** (`ipv6: false`). Enable it in the [Settings](Web-UI) page or by setting `ipv6: true` in [config.yaml](Configuration).

**When disabled (default):** AAAA records are stripped from matched DNS responses, preventing clients from connecting to IPv6 addresses that would bypass the proxy. No IPv6 ipset or ip6tables rules are created.

**When enabled:** Both A (IPv4) and AAAA (IPv6) records are tracked for matched domains. IPv4 addresses go to the `bypass` ipset (hash:net family inet), IPv6 addresses go to the `bypass6` ipset (hash:net family inet6). The IPv6 table name is automatically derived by appending `6` to the configured table name. Matching ip6tables rules ensure IPv6 traffic is redirected to the proxy, with graceful degradation — if `ip6table_nat` is not available on the kernel, IPv6 redirection is skipped and a warning is logged.

## dnscrypt-proxy

[dnscrypt-proxy2](https://github.com/DNSCrypt/dnscrypt-proxy) provides encrypted DNS resolution. It is configured separately via its own config file at `/opt/etc/dnscrypt-proxy.toml`.

The forwarder forwards queries to `127.0.0.1:9153` (the default dnscrypt-proxy port). If you change the dnscrypt-proxy port, update `dnscrypt.port` in netshunt's [configuration](Configuration).
