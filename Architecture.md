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

- **CLI** (`internal/cli/`) — cobra-based command interface. Commands either delegate to the daemon API (when running) or operate directly on files.
- **Web Server** (`internal/web/`) — HTMX-based HTTP server. Serves pages and handles mutations. Triggers reconciliation after shunt changes.
- **Daemon** (`internal/daemon/`) — long-running process that orchestrates everything. Writes PID file, handles signals, runs the web server, and performs initial reconciliation.

### State Layer

- **Config** (`internal/config/`) — YAML-based configuration at `/opt/etc/netshunt/config.yaml`. Defines routing port, DNS settings, network interface, excluded networks.
- **Shunt Store** (`internal/shunt/`) — YAML-based persistent storage for shunts and entries. Thread-safe with mutex protection. Normalizes and deduplicates entries.
- **Reconciler** (`internal/daemon/reconciler.go`) — the core state machine. Reads desired state from config/shunts and applies it to the system (forwarder matcher, ipset, iptables). See [Reconciler](Reconciler).

### System Layer

- **DNS** (`internal/dns/`) — built-in DNS forwarder with domain matcher and IP tracker. Intercepts DNS responses, matches domains against shunt rules, and manages ipset entries via the tracker. Also provides a DNS resolver for health checks and dnscrypt-proxy integration.
  - **Forwarder** (`forwarder.go`) — DNS proxy that listens on UDP and TCP, forwards to dnscrypt-proxy, and processes matched responses. Tracks A record IPs; when IPv6 is enabled, also tracks AAAA records. When IPv6 is disabled (default), AAAA records are stripped from matched responses.
  - **Matcher** (`matcher.go`) — thread-safe domain matcher supporting 4 rule types: suffix, exact, keyword, and regexp. Updated atomically by the reconciler.
  - **Tracker** (`tracker.go`) — bidirectional domain-to-IP mapping with reference counting. Routes IPs to the ipset table (IPv6 IPs go to a separate ipset when enabled). IPs persist until the domain is removed or the daemon restarts.
- **Netfilter** (`internal/netfilter/`) — wraps `ipset`, `iptables`, and `ip6tables` commands. Supports dual-stack ipset tables (hash:net family inet/inet6) when IPv6 is enabled.
- **Routing** (`internal/routing/`) — implements the redirect mode (NAT REDIRECT for TCP, TPROXY for UDP). IPv6 ip6tables rules are only set up when IPv6 is enabled. See [Traffic Flow](Traffic-Flow).
- **Service** (`internal/service/`) — manages system services (start/stop/restart dnscrypt-proxy, daemon).

### Platform Layer

- **Deploy** (`internal/deploy/`) — dependency checking, NDM hook installation, init script installation.
- **Platform** (`internal/platform/`) — path constants, command execution helpers, structured logging.
- **Router** (`internal/router/`) — Keenetic RCI API client for interface detection and DNS override management.
- **Health Check** (`internal/healthcheck/`) — end-to-end pipeline verification. Checks services, DNS forwarder, ipset, iptables, shunts, and domain probing.

## Project Structure

```
cmd/netshunt/main.go              Entry point, version injection
internal/
  cli/                            CLI commands (cobra)
    root.go                       Command registration
    cmd_setup.go                  Setup wizard
    cmd_daemon.go                 Daemon runner
    cmd_healthcheck.go            Health checks
    cmd_debug.go, cmd_dns.go      Diagnostics
    cmd_hook.go                   NDM hook handler
    cmd_install.go                Hook installation
    cmd_uninstall.go              Uninstall
  config/
    config.go                     Load/save YAML config
    types.go                      Config struct definitions + defaults
  daemon/
    daemon.go                     Daemon lifecycle (PID, signals, web server)
    reconciler.go                 State reconciliation engine
  shunt/
    shunt.go                      Entry/Shunt types, normalization
    store.go                      File-backed YAML persistence
  routing/
    mode.go                       Mode interface
    redirect.go                   NAT REDIRECT + TPROXY implementation
  netfilter/
    ipset.go                      ipset table management
    iptables.go                   iptables rule management
  dns/
    forwarder.go                  Built-in DNS proxy (UDP + TCP)
    matcher.go                    Domain matching (suffix, exact, keyword, regexp)
    tracker.go                    Domain-to-IP tracking with reference counting
    resolver.go                   DNS query client (miekg/dns)
  web/
    server.go                     HTTP server, route registration
    handler_shunts.go             Shunt/entry CRUD handlers
    handler_config.go             Settings handlers
    handler_status.go             Dashboard/status handlers
    handler_diagnostics.go        Diagnostics/probe handlers
    handler_geosite.go            Geosite browser/import handlers
    static/                       CSS, JS (HTMX)
    templates/                    Templ-generated HTML templates
  deploy/
    deploy.go                     Dependency checks, config generation, hooks
  healthcheck/
    healthcheck.go                Pipeline verification
  platform/
    paths.go                      File path constants
    exec.go                       Command execution helpers
    logger.go                     Structured logging (slog)
    logbuffer.go                  In-memory ring buffer (last 500 log lines)
  service/
    manager.go                    Service control (start/stop/restart)
  router/
    keenetic.go                   Keenetic RCI API client
scripts/
  ndm/                            NDM hook scripts (packaged in IPK)
  init.d/                         Init script template
packaging/
  ipk/                            IPK package metadata and lifecycle scripts
magefile.go                       Mage build system
```

## Key Design Decisions

1. **Built-in forwarder for real-time IP tracking** — instead of relying on an external DNS server, netshunt includes a Go DNS forwarder (using miekg/dns) that intercepts responses at query time. The matcher checks domains against 4 rule types (suffix, exact, keyword, regexp), and the tracker adds resolved IPs to the ipset with reference counting. When IPv6 is enabled, AAAA records are also tracked in a separate ipset; when disabled (default), AAAA records are stripped to prevent bypass. IPs persist until the domain is removed from shunts or the daemon restarts, ensuring long-lived connections are never disrupted mid-session by TTL expiry.

2. **Kernel-level filtering** — ipset and iptables operate at the kernel level, so matching happens before packets reach userspace. This is more efficient than application-layer proxies that inspect every packet. When IPv6 is enabled, dual-stack support uses separate ipset tables (`bypass` for IPv4, `bypass6` for IPv6) with mirrored ip6tables rule chains.

3. **Separation of proxy and routing** — netshunt doesn't manage the proxy. It only manages the "routing" part (which traffic goes to the proxy). This keeps the tool focused and compatible with any transparent proxy.

4. **Reconciler pattern** — instead of maintaining state incrementally (which is error-prone), the reconciler can always rebuild the full desired state from config + shunts. This makes the system self-healing after crashes, reboots, or manual interference.

5. **Web UI / API as the only mutation interface** — all shunt mutations (create, delete, add/remove entries, enable/disable) go through the HTTP API. The CLI provides only read-only and operational commands (setup, daemon, diagnostics, hooks, uninstall). This keeps the mutation surface small and ensures reconciliation always runs after changes.
