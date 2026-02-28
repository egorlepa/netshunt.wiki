The reconciler is netshunt's state synchronization engine. It reads the desired state from configuration and shunts, then applies it to the system (forwarder matcher, ipset table, iptables rules).

## Full Reconciliation

`Reconcile()` performs a complete state sync. This is called:

- On daemon startup
- Via web UI "Reconcile" button or API (`POST /actions/reconcile`)
- By NDM hooks on network events

### Steps

```mermaid
flowchart TD
    A[1. Load enabled entries from all shunts] --> B[2. Update forwarder matcher with domain entries]
    B --> C[3. Ensure ipset tables exist - bypass, bypass6 if IPv6 on]
    C --> D[4. Flush ipsets + tracker state]
    D --> E[5. Populate ipsets with IP/CIDR entries]
    E --> F[6a. Teardown old iptables rules]
    F --> G[6b. Setup new iptables rules + ip6tables if IPv6 on]
    G --> H([Reconcile complete])
```

After a full reconcile, domain-resolved IPs repopulate naturally as DNS queries flow through the forwarder. This is by design: a TCP connection cannot precede its DNS lookup, so the IP will be in the ipset before the connection is attempted.

### Why teardown + setup?

Instead of checking if rules exist and patching them, the reconciler tears down everything and rebuilds. This is simpler and more reliable:

- Handles port changes (old port rules are removed)
- Handles interface changes
- Removes stale rules from crashes or manual interference
- Idempotent — running it multiple times produces the same result

## Mutation Apply

`ApplyMutation()` is a lightweight update called after shunt changes (add entry, remove entry, enable/disable shunt). It's triggered automatically by the web UI when the daemon is running.

### Differences from Full Reconcile

| | Full Reconcile | Mutation Apply |
|---|---|---|
| Forwarder matcher | Update | Update |
| Tracker | Flush all state | Diff: remove stale domains |
| ipset (bypass; bypass6 if IPv6 on) | Flush + repopulate IP/CIDRs | Ensure + populate IP/CIDRs |
| iptables rules (+ ip6tables if IPv6 on) | Teardown + setup | **No** (unchanged) |

Mutation apply skips iptables because shunt changes don't affect the redirect rules — those depend on the proxy port and interface, not the entries.

### Domain Removal Diffing

When a mutation occurs, the reconciler compares the current domain set against a snapshot from the previous reconcile. Domains that were removed are cleaned up via the tracker's `RemoveDomain()` method, which:

1. Removes all IPs associated with the domain from the tracker's forward map
2. Decrements the reference count for each IP in the reverse map
3. Only removes an IP from the kernel ipset if no other domain still references it

This reference counting prevents premature ipset removal when multiple domains resolve to the same IP (e.g., CDNs).

## How Domain IPs Enter ipset

Domain IPs are **not** resolved by the reconciler. Instead, the DNS forwarder handles this at query time:

1. The reconciler updates the forwarder's **matcher** with the current domain rules
2. When a LAN client queries a domain, the forwarder checks the matcher
3. If the domain matches, the forwarder passes resolved A record IPs to the **tracker** (and AAAA record IPs when IPv6 is enabled; AAAA records are stripped when IPv6 is disabled)
4. The tracker adds IPs to the kernel ipset (`bypass`; IPv6 IPs go to `bypass6` when enabled). IPs persist until the domain is removed or the daemon restarts

This approach is:

- **Correct**: IPs are in the ipset before any connection to them is attempted
- **Stable**: DNS TTLs are intentionally ignored — IPs persist as long as the domain is in a shunt, preventing mid-session routing interruptions when TTLs expire
- **Complete**: handles DNS round-robin, CDN IP changes, and multiple domains sharing IPs

Direct IP and CIDR entries bypass DNS entirely and are added to ipset by `populateIPSet()`.

## Entry Types in Reconciliation

| Entry Type | Forwarder Matcher | ipset Direct Add |
|---|---|---|
| Domain (`example.com`) | Suffix rule added | -- (forwarder handles via tracker) |
| Domain (`full:example.com`) | Exact rule added | -- (forwarder handles via tracker) |
| Domain (`keyword:tube`) | Keyword rule added | -- (forwarder handles via tracker) |
| Domain (`regexp:^.+\.google\.`) | Regexp rule added | -- (forwarder handles via tracker) |
| IP (`1.2.3.4`) | -- | `ipset add bypass 1.2.3.4` |
| IP (`2001:db8::1`) | -- | `ipset add bypass6 2001:db8::1` (IPv6 only) |
| CIDR (`10.0.0.0/24`) | -- | `ipset add bypass 10.0.0.0/24` |
| CIDR (`2001:db8::/32`) | -- | `ipset add bypass6 2001:db8::/32` (IPv6 only) |

## Self-Healing

The reconciler pattern makes netshunt self-healing:

- **After a crash**: the init script restarts the daemon, which runs a full reconcile on startup. Domain IPs repopulate as clients make DNS queries.
- **After manual interference**: triggering reconcile from the web UI or API rebuilds everything.
- **After network events**: NDM hooks trigger reconciliation when interfaces change, WAN reconnects, or iptables is rebuilt by the system.

The system doesn't rely on state being preserved in memory — it can always reconstruct the correct state from the config and shunts files on disk. DNS-resolved IPs are transient by design and repopulate naturally through normal traffic.

## Code Reference

The reconciler implementation is in `internal/daemon/reconciler.go`:

- `Reconciler` struct — holds references to config, shunts, ipsets (v4; v6 when enabled), forwarder, and routing mode
- `Reconcile()` — full 6-step reconciliation
- `ApplyMutation()` — lightweight post-mutation update with domain removal diffing
- `populateIPSet()` — classifies IP/CIDR entries by family and adds to the correct ipset table (IPv6 entries skipped when IPv6 is disabled)
