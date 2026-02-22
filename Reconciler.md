# Reconciler

The reconciler is netshunt's state synchronization engine. It reads the desired state from configuration and groups, then applies it to the system (dnsmasq config, ipset table, iptables rules).

## Full Reconciliation

`Reconcile()` performs a complete state sync. This is called:

- On daemon startup
- On manual `netshunt reconcile`
- Via web UI "Reconcile" button
- By NDM hooks on network events

### Steps

```
┌───────────────────────────────────────┐
│ 1. Load enabled entries from groups   │
│    (deduplicated across all groups)   │
└─────────────────┬─────────────────────┘
                  │
                  ▼
┌───────────────────────────────────────┐
│ 2. Generate dnsmasq ipset config      │
│    (ipset=/domain/bypass directives)  │
│                                       │
│    Config changed? → Restart dnsmasq  │
└─────────────────┬─────────────────────┘
                  │
                  ▼
┌───────────────────────────────────────┐
│ 3. Ensure ipset table exists          │
│    (create hash:net table if missing) │
└─────────────────┬─────────────────────┘
                  │
                  ▼
┌───────────────────────────────────────┐
│ 4. Populate ipset with IP/CIDR        │
│    entries (domains handled by        │
│    dnsmasq at query time)             │
└─────────────────┬─────────────────────┘
                  │
                  ▼
┌───────────────────────────────────────┐
│ 5. Teardown old iptables rules        │
│    then setup new rules               │
│    (ensures stale rules don't linger) │
└───────────────────────────────────────┘
```

### Why teardown + setup?

Instead of checking if rules exist and patching them, the reconciler tears down everything and rebuilds. This is simpler and more reliable:

- Handles port changes (old port rules are removed)
- Handles interface changes
- Removes stale rules from crashes or manual interference
- Idempotent — running it multiple times produces the same result

## Mutation Apply

`ApplyMutation()` is a lightweight update called after group changes (add entry, remove entry, enable/disable group). It's triggered automatically by the web UI and CLI when the daemon is running.

### Differences from Full Reconcile

| | Full Reconcile | Mutation Apply |
|---|---|---|
| dnsmasq config | Yes | Yes |
| Restart dnsmasq | If config changed | If config changed |
| ipset table | Ensure + populate | Ensure + populate |
| iptables rules | Teardown + setup | **No** (unchanged) |

Mutation apply skips iptables because group changes don't affect the redirect rules — those depend on the proxy port and interface, not the entries.

## Why No DNS Resolution?

A common question: why doesn't the reconciler resolve domains and add their IPs to ipset?

The answer is in dnsmasq's `ipset=` directive. When a client on the LAN queries a domain that matches an `ipset=` rule, dnsmasq adds the resolved IPs to the ipset table **at query time**. This is:

- **Correct**: a TCP connection cannot precede its DNS lookup. By the time a connection is attempted, the IP is already in the ipset.
- **Efficient**: no polling, no scheduled resolution, no stale entries.
- **Complete**: handles DNS round-robin, CDN IP changes, and TTL expiration naturally.

Direct IP and CIDR entries bypass DNS entirely and are added to ipset by `populateIPSet()`.

## Entry Types in Reconciliation

| Entry Type | dnsmasq Config | ipset Direct Add |
|---|---|---|
| Domain (`example.com`) | `ipset=/example.com/bypass` | — (dnsmasq handles it) |
| IP (`1.2.3.4`) | — | `ipset add bypass 1.2.3.4` |
| CIDR (`10.0.0.0/24`) | — | `ipset add bypass 10.0.0.0/24` |

## Self-Healing

The reconciler pattern makes netshunt self-healing:

- **After a crash**: the init script restarts the daemon, which runs a full reconcile on startup.
- **After manual interference**: running `netshunt reconcile` or triggering from the web UI rebuilds everything.
- **After network events**: NDM hooks trigger reconciliation when interfaces change, WAN reconnects, or iptables is rebuilt by the system.

The system doesn't rely on state being preserved in memory — it can always reconstruct the correct state from the config and groups files on disk.

## Code Reference

The reconciler implementation is in `internal/daemon/reconciler.go`:

- `Reconciler` struct — holds references to config, groups, ipset, dnsmasq, and routing mode
- `Reconcile()` — full 5-step reconciliation
- `ApplyMutation()` — lightweight post-mutation update
- `populateIPSet()` — adds direct IP/CIDR entries to the ipset table
