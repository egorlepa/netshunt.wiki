# Architecture

## Overview

netshunt is a split-tunneling system that selectively routes traffic through a transparent proxy. It ties together several Linux networking components into a cohesive pipeline:

```
┌─────────────────────────────────────────────────────────────────────┐
│                         netshunt daemon                             │
│                                                                     │
│  ┌──────────┐    ┌──────────────┐    ┌──────────────────────────┐  │
│  │ Web UI   │    │  Reconciler  │    │  Group Store             │  │
│  │ (HTMX)   │───▶│              │◀──▶│  (groups.yaml)           │  │
│  └──────────┘    └──────┬───────┘    └──────────────────────────┘  │
│                         │                                           │
└─────────────────────────┼───────────────────────────────────────────┘
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
        ┌──────────┐ ┌────────┐ ┌──────────┐
        │ dnsmasq  │ │ ipset  │ │ iptables │
        │ config   │ │ table  │ │ rules    │
        └────┬─────┘ └────────┘ └─────┬────┘
             │                        │
             ▼                        ▼
        ┌──────────┐           ┌────────────┐
        │ dnsmasq  │           │ transparent │
        │ process  │           │ proxy       │
        └────┬─────┘           └─────┬──────┘
             │                       │
             ▼                       ▼
        ┌──────────┐           ┌──────────┐
        │ dnscrypt │           │ VPN /    │
        │ proxy    │           │ tunnel   │
        └──────────┘           └──────────┘
```

## Component Layers

### Control Layer

- **CLI** (`internal/cli/`) — cobra-based command interface. Commands either delegate to the daemon API (when running) or operate directly on files.
- **Web Server** (`internal/web/`) — HTMX-based HTTP server. Serves pages and handles mutations. Triggers reconciliation after group changes.
- **Daemon** (`internal/daemon/`) — long-running process that orchestrates everything. Writes PID file, handles signals, runs the web server, and performs initial reconciliation.

### State Layer

- **Config** (`internal/config/`) — YAML-based configuration at `/opt/etc/netshunt/config.yaml`. Defines routing port, DNS settings, network interface, excluded networks.
- **Group Store** (`internal/group/`) — YAML-based persistent storage for groups and entries. Thread-safe with mutex protection. Normalizes and deduplicates entries.
- **Reconciler** (`internal/daemon/reconciler.go`) — the core state machine. Reads desired state from config/groups and applies it to the system. See [Reconciler](Reconciler).

### System Layer

- **DNS** (`internal/dns/`) — generates dnsmasq ipset config, manages dnscrypt-proxy integration, provides DNS resolver for health checks.
- **Netfilter** (`internal/netfilter/`) — wraps `ipset` and `iptables` commands. Creates/destroys tables and chains, adds/removes rules.
- **Routing** (`internal/routing/`) — implements the redirect mode (NAT REDIRECT for TCP, TPROXY for UDP). See [Traffic Flow](Traffic-Flow).
- **Service** (`internal/service/`) — manages system services (start/stop/restart dnsmasq, dnscrypt-proxy, daemon).

### Platform Layer

- **Deploy** (`internal/deploy/`) — dependency checking, dnsmasq.conf generation, NDM hook installation, init script installation.
- **Platform** (`internal/platform/`) — path constants, command execution helpers, structured logging.
- **Router** (`internal/router/`) — Keenetic RCI API client for interface detection and DNS override management.
- **Health Check** (`internal/healthcheck/`) — end-to-end pipeline verification. Checks services, ipset, iptables, dnsmasq config, groups, and domain probing.

## Project Structure

```
cmd/netshunt/main.go              Entry point, version injection
internal/
  cli/                            CLI commands (cobra)
    root.go                       Command registration
    cmd_setup.go                  Setup wizard
    cmd_daemon.go                 Daemon runner
    cmd_add.go, cmd_del.go        Entry management
    cmd_list.go, cmd_group.go     Group management
    cmd_healthcheck.go            Health checks
    cmd_debug.go, cmd_dns.go      Diagnostics
    cmd_install.go                Hook installation
    cmd_uninstall.go              Uninstall
    daemon_api.go                 CLI → daemon HTTP communication
  config/
    config.go                     Load/save YAML config
    types.go                      Config struct definitions + defaults
  daemon/
    daemon.go                     Daemon lifecycle (PID, signals, web server)
    reconciler.go                 State reconciliation engine
  group/
    group.go                      Entry/Group types, normalization
    store.go                      File-backed YAML persistence
  routing/
    mode.go                       Mode interface
    redirect.go                   NAT REDIRECT + TPROXY implementation
  netfilter/
    ipset.go                      ipset table management
    iptables.go                   iptables rule management
  dns/
    dnsmasq.go                    dnsmasq ipset config generation
    dnscrypt.go                   dnscrypt-proxy integration
    resolver.go                   DNS query client (miekg/dns)
  web/
    server.go                     HTTP server, route registration
    handler_groups.go             Group/entry CRUD handlers
    handler_config.go             Settings handlers
    handler_status.go             Dashboard/status handlers
    handler_diagnostics.go        Diagnostics/probe handlers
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

1. **dnsmasq for real-time IP tracking** — instead of resolving domains in the daemon and batch-updating ipset, netshunt uses dnsmasq's native `ipset=` directive. This means IPs are added to the set at DNS query time, which is both correct (a TCP connection can't precede its DNS lookup) and efficient (no polling or scheduled resolution).

2. **Kernel-level filtering** — ipset and iptables operate at the kernel level, so matching happens before packets reach userspace. This is more efficient than application-layer proxies that inspect every packet.

3. **Separation of proxy and routing** — netshunt doesn't manage the proxy. It only manages the "routing" part (which traffic goes to the proxy). This keeps the tool focused and compatible with any transparent proxy.

4. **Reconciler pattern** — instead of maintaining state incrementally (which is error-prone), the reconciler can always rebuild the full desired state from config + groups. This makes the system self-healing after crashes, reboots, or manual interference.

5. **CLI-daemon delegation** — CLI commands automatically delegate to the daemon when it's running. This ensures atomic operations and immediate reconciliation. When the daemon is not running, commands fall back to direct file writes.
