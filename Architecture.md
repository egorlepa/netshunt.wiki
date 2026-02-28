## Overview

netshunt is a split-tunneling system that selectively routes traffic through a transparent proxy. It ties together several Linux networking components into a cohesive pipeline:

```mermaid
graph TD
    subgraph daemon [netshunt daemon]
        WebUI[Web UI - HTMX] --> Reconciler
        Reconciler <--> ShuntStore[Shunt Store - shunts.yaml]
        Reconciler --> Matcher[Matcher]
        Forwarder[DNS Forwarder :53] --> Matcher
        Forwarder --> Tracker[Domain-IP Tracker]
    end

    Tracker --> IPSet[ipset table]
    Reconciler --> IPSet
    Reconciler --> IPTables[iptables rules]
    Forwarder --> DNSCrypt[dnscrypt-proxy :9153]

    IPTables --> Proxy[Transparent Proxy]
    Proxy --> Tunnel[VPN / Tunnel]
```

## Component Layers

### Control Layer

- **CLI** — cobra-based command interface for setup, diagnostics, and hooks.
- **Web Server** — HTMX-based HTTP server. Serves pages and handles mutations. Triggers reconciliation after shunt changes.
- **Daemon** — long-running process that orchestrates everything. Writes PID file, handles signals, runs the web server, and performs initial reconciliation.

### State Layer

- **Config** — YAML-based configuration at `/opt/etc/netshunt/config.yaml`. Defines routing port, DNS settings, network interface, excluded networks.
- **Shunt Store** — YAML-based persistent storage for shunts and entries. Thread-safe with mutex protection. Normalizes and deduplicates entries.
- **Reconciler** — the core state machine. Reads desired state from config/shunts and applies it to the system (forwarder matcher, ipset, iptables). See [Reconciler](#reconciler) below.

### System Layer

- **DNS** — built-in DNS forwarder with domain matcher and IP tracker. Intercepts DNS responses, matches domains against shunt rules, and manages ipset entries via the tracker.
- **Netfilter** — wraps `ipset`, `iptables`, and `ip6tables` commands. Supports dual-stack ipset tables when IPv6 is enabled.
- **Routing** — implements the redirect mode (NAT REDIRECT for TCP, TPROXY for UDP). IPv6 ip6tables rules are only set up when IPv6 is enabled.
- **Service** — manages system services (start/stop/restart dnscrypt-proxy, daemon).

### Platform Layer

- **Deploy** — dependency checking, NDM hook installation, init script installation.
- **Platform** — path constants, command execution helpers, structured logging.
- **Router** — Keenetic RCI API client for interface detection and DNS override management.
- **Health Check** — end-to-end pipeline verification. Checks services, DNS forwarder, ipset, iptables, shunts, and domain probing.

## Traffic Flow

```mermaid
sequenceDiagram
    participant Client as LAN Client
    participant DNS as netshunt forwarder :53
    participant Crypt as dnscrypt-proxy :9153
    participant IPSet as ipset bypass
    participant IPT as iptables
    participant Proxy as Transparent Proxy :1080
    participant VPN as VPN / Tunnel

    Note over Client,Crypt: DNS Resolution Phase
    Client->>DNS: DNS query: example.com?
    DNS->>Crypt: forward (encrypted upstream)
    Crypt-->>DNS: A: 93.184.216.34
    DNS->>DNS: matcher: domain matches?
    DNS->>IPSet: tracker: add to bypass
    DNS-->>Client: 93.184.216.34

    Note over Client,VPN: Connection Phase
    Client->>IPT: TCP SYN to matched IP
    IPT->>IPSet: match-set bypass dst?
    IPSet-->>IPT: match!
    IPT->>Proxy: REDIRECT :1080
    Proxy->>VPN: forward through tunnel
    VPN-->>Client: response
```

Traffic routing happens in two phases. First, the DNS forwarder intercepts queries, forwards them to dnscrypt-proxy for encrypted resolution, and checks the response against the matcher. If the domain matches a shunt entry, the resolved IPs are added to the kernel ipset table. Second, when the client connects to a matched IP, iptables catches the packet in PREROUTING and redirects it to the local transparent proxy.

TCP uses NAT REDIRECT; UDP uses TPROXY (requires `xt_TPROXY` kernel module). Private network ranges are excluded before the ipset match so local traffic is never redirected. When IPv6 is enabled, parallel ip6tables rules and a separate ipset table handle IPv6 traffic.

Direct IP and CIDR entries bypass DNS entirely — the reconciler adds them to ipset directly.

## Reconciler

The reconciler is netshunt's state synchronization engine. It reads the desired state from configuration and shunts, then applies it to the system (forwarder matcher, ipset, iptables).

**Full reconciliation** runs on daemon startup, via the web UI, or when NDM hooks fire on network events. It rebuilds everything from scratch: updates the forwarder matcher, flushes and repopulates ipset, tears down and re-creates iptables rules. This teardown-and-rebuild approach is simpler and more reliable than incremental patching — it handles port changes, interface changes, and stale rules from crashes.

**Mutation apply** is a lightweight update triggered automatically after shunt changes (add/remove entries, enable/disable shunts). It updates the matcher and ipset but skips iptables since redirect rules don't depend on entry content.

Domain-resolved IPs repopulate naturally after a full reconcile as DNS queries flow through the forwarder. This is by design: a TCP connection cannot precede its DNS lookup, so the IP will be in the ipset before the connection is attempted.

The reconciler makes netshunt self-healing — after crashes, reboots, or manual interference, it can always reconstruct the correct state from the config and shunts files on disk.

## Key Design Decisions

1. **Built-in forwarder for real-time IP tracking** — instead of relying on an external DNS server, netshunt includes a Go DNS forwarder that intercepts responses at query time. The matcher checks domains against 4 rule types (suffix, exact, keyword, regexp), and the tracker adds resolved IPs to the ipset with reference counting. IPs persist until the domain is removed from shunts or the daemon restarts, ensuring long-lived connections are never disrupted by TTL expiry.

2. **Kernel-level filtering** — ipset and iptables operate at the kernel level, so matching happens before packets reach userspace. This is more efficient than application-layer proxies that inspect every packet.

3. **Separation of proxy and routing** — netshunt doesn't manage the proxy. It only manages the "routing" part (which traffic goes to the proxy). This keeps the tool focused and compatible with any transparent proxy.

4. **Reconciler pattern** — instead of maintaining state incrementally (which is error-prone), the reconciler can always rebuild the full desired state from config + shunts. This makes the system self-healing after crashes, reboots, or manual interference.

5. **Web UI / API as the only mutation interface** — all shunt mutations go through the HTTP API. The CLI provides only read-only and operational commands. This keeps the mutation surface small and ensures reconciliation always runs after changes.
