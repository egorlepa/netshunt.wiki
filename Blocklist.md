netshunt includes a built-in DNS-level blocklist that drops queries for ad, tracker, malware, and phishing domains before they ever reach an upstream resolver. It works by checking each query against a matcher built from one or more curated remote lists, and replying immediately with a configurable response (NXDOMAIN by default).

This is the same approach used by AdGuard Home, Pi-hole, and similar tools — except it's integrated into the netshunt forwarder, so there's no extra service to run.

## How It Works

1. You enable one or more **sources** (curated remote lists like OISD or Hagezi) on the Blocklist page
2. Click **Update** to fetch the lists — they're cached as flat files on disk
3. The reconciler builds a single deduplicated matcher from all enabled sources
4. The DNS forwarder checks each incoming query against the matcher *before* forwarding it upstream
5. Matched queries get an immediate synthetic reply; non-matched queries flow through the normal pipeline

The check happens at the very start of `handleQuery`, so blocked queries never touch dnscrypt-proxy or the network.

## Web UI

Navigate to `/blocklist` in the web dashboard.

### First Use

The page lists all built-in source presets. By default, **OISD Big** is enabled but no list has been fetched yet. Click **Update Enabled Sources** to download the lists and build the matcher.

To turn blocking on, tick **Enable DNS blocking**.

### Toggling Sources

Each row has a checkbox — toggle it to enable or disable that source. The matcher rebuilds atomically on the next change; no DNS downtime.

### Updating Sources

- **Update** button per row — re-fetch a single source
- **Update Enabled Sources** at the top — re-fetch all enabled sources in parallel and rebuild the matcher

There is **no automatic update**. Lists are only re-fetched when you click. (This mirrors the geosite "manual download" flow.)

### Choosing the Block Response

The **Response when blocked** dropdown picks how the forwarder replies to a matched query:

| Response | Behavior | When to use |
|---|---|---|
| **NXDOMAIN** (default) | Returns `RCODE=NXDOMAIN` ("domain does not exist") | Recommended. Fast fail, negative-cached by clients, standards-clean |
| **NODATA** | Returns `RCODE=NOERROR` with an empty answer section | Stealthier — some ad scripts detect NXDOMAIN and react. NODATA looks like the domain just has no A/AAAA record |
| **0.0.0.0 / ::** | Returns the unspecified address (matches the query type — A or AAAA) | Maximum compatibility with hosts-file style tooling. Client wastes a TCP attempt before giving up |

## Built-in Sources

| ID | Source | Format | Default | Notes |
|---|---|---|---|---|
| `oisd-big` | [OISD Big](https://oisd.nl/) | domains | enabled | Aggregated ads/tracking/malware list. Combines ~80 upstream lists with false-positive filtering. **Balanced default.** |
| `hagezi-tif` | [Hagezi Threat Intelligence](https://github.com/hagezi/dns-blocklists) | domains | disabled | Malware, phishing, scam domains. Pairs well with a general ad list. |
| `stevenblack` | [StevenBlack Unified Hosts](https://github.com/StevenBlack/hosts) | hosts | disabled | Community-maintained hosts file (ads + malware). |

You can stack multiple sources — domains shared between them are deduplicated when the matcher is built, so RAM usage stays proportional to the *unique* domain count, not the sum.

### Adding More Sources

Sources are defined in `internal/blocklist/blocklist.go` as a `Presets` slice. Adding a new one is a single struct entry. Pull requests welcome.

## Storage

| Path | Description |
|---|---|
| `/opt/etc/netshunt/blocklist.yaml` | Per-source state: enabled flag, last-fetched timestamp, domain count, last error |
| `/opt/etc/netshunt/blocklist-cache/<source-id>.txt` | Cached raw list, one per enabled source |

The metadata file is small (a few bytes per source). The cache directory holds one file per fetched source — for a typical setup with OISD Big enabled, this is around 5–10 MB on disk.

### Why Flat Files Instead of a Database

Lookups happen through an in-memory matcher (suffix trie + exact map), so on-disk random access isn't needed. Sequential file reads at startup are simpler, greppable for debugging, and avoid an extra dependency.

## Configuration

The `blocklist` section of `/opt/etc/netshunt/config.yaml` controls the feature:

```yaml
blocklist:
  enabled: false              # Master switch — off by default
  response: nxdomain          # nxdomain | nodata | zero
```

When `enabled` is `false`, the matcher is cleared and the forwarder skips the blocklist check entirely — zero overhead.

## Interaction with Shunts

Blocklist matching runs **before** shunt matching. A blocked domain is dropped at the forwarder; it never gets resolved, never enters the ipset, and never sees the proxy. If a domain happens to appear in both a shunt and a blocklist source, the block wins.

To unblock a specific domain, disable the source it came from — there is no manual override list. (If you need this, file a feature request.)
