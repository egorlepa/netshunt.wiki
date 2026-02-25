Shunts are named collections of domains, IPs, and CIDRs. Entries in enabled shunts are routed through the proxy. Disabled shunts are preserved but inactive.

## Entry Types

| Type | Example | How It Works |
|---|---|---|
| Domain (suffix) | `example.com` or `domain:example.com` | Matches the domain and all subdomains; DNS forwarder resolves and adds IPs to ipset |
| Domain (exact) | `full:example.com` | Matches only the exact domain; DNS forwarder resolves and adds IPs to ipset |
| Domain (keyword) | `keyword:example` | Matches any domain containing the substring; DNS forwarder resolves and adds IPs to ipset |
| Domain (regexp) | `regexp:\.example\.` | Matches domains against the regular expression; DNS forwarder resolves and adds IPs to ipset |
| IP | `93.184.216.34` | Added directly to the ipset table |
| CIDR | `10.0.0.0/24` | Added directly to the ipset table |

### Domain Match Prefixes

Bare domains (without a prefix) use suffix matching by default — `example.com` matches `example.com`, `www.example.com`, `sub.example.com`, etc. Use prefixes for other match types:

- `domain:` — explicit suffix match (same as bare domain)
- `full:` — exact match only
- `keyword:` — substring match anywhere in the domain
- `regexp:` — regular expression match

### Entry Normalization

Entries are automatically cleaned when added:

- URL schemes are stripped: `https://example.com/path` → `example.com`
- Paths, query strings, and fragments are removed
- Ports are stripped: `example.com:8080` → `example.com`
- Converted to lowercase
- Duplicates are rejected

## YAML Format

```yaml
shunts:
  - name: Default
    description: ""
    enabled: true
    entries:
      - value: example.com
      - value: 93.184.216.34
      - value: 10.0.0.0/24
  - name: streaming
    description: Streaming services
    enabled: true
    entries:
      - value: netflix.com
      - value: hulu.com
```

Import merges shunts: existing shunts with the same name are updated, new shunts are created.

## Web UI

All shunt operations are available in the [Web UI](Web-UI) at `/shunts`:

- Create/delete shunts
- Add single entries or bulk add (paste multiple entries, one per line)
- Enable/disable shunts
- Import/export as YAML

The web UI is the primary interface for managing shunts and entries.

## Geosite Categories

Instead of adding domains manually, you can import entire curated domain categories from the v2fly domain-list-community database. Imported geosite shunts are read-only and updated from the database.

See [Geosite Integration](Geosite) for details.

## Daemon Interaction

Shunt mutations (create, delete, add/remove entries, enable/disable, import) are performed through the web UI or HTTP API. The daemon reconciles state immediately after each change.
