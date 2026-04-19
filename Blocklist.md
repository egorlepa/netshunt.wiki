netshunt includes a built-in DNS-level blocklist that drops queries for ad, tracker, malware, and phishing domains before they ever reach an upstream resolver. It works by checking each query against a matcher built from one or more curated remote lists, and replying immediately with a configurable response (NXDOMAIN by default).

This is the same approach used by AdGuard Home, Pi-hole, and similar tools — except it's integrated into the netshunt forwarder, so there's no extra service to run.

## How It Works

1. You enable one or more **sources** (curated remote lists like Hagezi Light or Hagezi Multi PRO) on the Blocklist page
2. Click **Update** to fetch the lists — they're cached as flat files on disk
3. The reconciler builds a single deduplicated matcher from all enabled sources
4. The DNS forwarder checks each incoming query against the matcher *before* forwarding it upstream
5. Matched queries get an immediate synthetic reply; non-matched queries flow through the normal pipeline

The check happens at the very start of `handleQuery`, so blocked queries never touch dnscrypt-proxy or the network.

## Web UI

Navigate to `/blocklist` in the web dashboard.

### First Use

The page lists all built-in source presets. By default, **Hagezi Light** is enabled but no list has been fetched yet. Click **Update Enabled Sources** to download the lists and build the matcher.

To turn blocking on, tick **Enable DNS blocking**.

### Toggling Sources

Each row has a checkbox — toggle it to enable or disable that source. The matcher rebuilds atomically on the next change; no DNS downtime.

### Updating Sources

- **Update** button per row — re-fetch a single source
- **Update Enabled Sources** at the top — re-fetch all enabled sources sequentially and rebuild the matcher

Fetches run one at a time to keep router memory and flash writes predictable — parallel downloads gave no speedup on a single CPU core and risked OOM on bigger lists.

Subsequent fetches are conditional (`If-None-Match` / `If-Modified-Since`); if upstream returns `304 Not Modified`, the cached file and matcher stay untouched and no parse runs.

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
| `hagezi-light` | [Hagezi Light](https://github.com/hagezi/dns-blocklists) | domains | enabled | Router-friendly default: ads, tracking, telemetry, phishing. ~130k entries, ~3 MB. Low false-positive rate. |
| `hagezi-pro` | [Hagezi Multi PRO](https://github.com/hagezi/dns-blocklists) | domains | disabled | Heavier coverage: adds malware, scam, fake, cryptojacking. ~410k entries, ~10 MB. Needs RAM headroom on the router. |

You can stack multiple sources — domains shared between them are deduplicated when the matcher is built, so RAM usage stays proportional to the *unique* domain count, not the sum.

### Adding More Sources

Sources are defined in `internal/blocklist/blocklist.go` as a `Presets` slice. Adding a new one is a single struct entry. Pull requests welcome.

## Storage

| Path | Description |
|---|---|
| `/opt/etc/netshunt/blocklist.yaml` | Per-source state: enabled flag, last-fetched timestamp, domain count, last error |
| `/opt/etc/netshunt/blocklist-cache/<source-id>.txt` | Cached raw list, one per enabled source |

The metadata file is small (a few bytes per source). The cache directory holds one file per fetched source — Hagezi Light alone is ~3 MB, Hagezi Multi PRO is ~10 MB.

### Memory Footprint

Build path streams each cache file line-by-line directly into the matcher's suffix map — no intermediate slice of entries is ever materialised. Steady-state RAM is proportional to the unique domain count of all enabled sources combined. A matcher holding 130k domains costs roughly 10–20 MB; 410k costs roughly 30–50 MB. On a constrained router, prefer `hagezi-light`.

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
