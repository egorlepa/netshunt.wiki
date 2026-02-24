Shunts are named collections of domains, IPs, and CIDRs. Entries in enabled shunts are routed through the proxy. Disabled shunts are preserved but inactive.

## Entry Types

| Type | Example | How It Works |
|---|---|---|
| Domain | `example.com` | dnsmasq resolves DNS and adds IPs to ipset automatically |
| IP | `93.184.216.34` | Added directly to the ipset table |
| CIDR | `10.0.0.0/24` | Added directly to the ipset table |

### Entry Normalization

Entries are automatically cleaned when added:

- URL schemes are stripped: `https://example.com/path` → `example.com`
- Paths, query strings, and fragments are removed
- Ports are stripped: `example.com:8080` → `example.com`
- Converted to lowercase
- Duplicates are rejected

## CLI Shunt Management

### Create and Delete

```sh
# Create a shunt with a description
netshunt shunt create streaming -d "Streaming services"

# Delete a shunt
netshunt shunt delete streaming
```

### Enable and Disable

```sh
# Disable a shunt (entries preserved, routing stopped)
netshunt shunt disable streaming

# Re-enable
netshunt shunt enable streaming
```

### List Shunts

```sh
netshunt shunt list
```

Output:

```
  Default              [enabled] 3 entries
  streaming            [disabled] 5 entries — Streaming services
```

### Add and Remove Entries

```sh
# Add to a specific shunt
netshunt add -s streaming netflix.com

# Remove from a specific shunt
netshunt del -s streaming netflix.com

# Add to the Default shunt (no -s flag needed)
netshunt add example.com
```

## Import and Export

Shunts can be shared as YAML files.

### Export

```sh
# Export all shunts to stdout
netshunt shunt export

# Export all shunts to a file
netshunt shunt export -o shunts.yaml

# Export a single shunt
netshunt shunt export streaming
```

### Import

```sh
# Import from a file
netshunt shunt import shunts.yaml
```

### YAML Format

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

All shunt operations are also available in the [Web UI](Web-UI) at `/shunts`:

- Create/delete shunts
- Add single entries or bulk add (paste multiple entries, one per line)
- Enable/disable shunts
- Import/export as YAML

## Geosite Categories

Instead of adding domains manually, you can import entire curated domain categories from the v2fly domain-list-community database. Imported geosite shunts are read-only and updated from the database.

See [Geosite Integration](Geosite) for details.

## Daemon Interaction

When the daemon is running, CLI commands automatically delegate to it via HTTP API. This ensures changes are applied atomically and the daemon reconciles state immediately.

When the daemon is not running, CLI commands write directly to the shunts file (`/opt/etc/netshunt/shunts.yaml`). A note reminds you to start the daemon to reconcile:

```
Added "example.com" to shunt "Default"
Note: daemon is not running — start it to reconcile changes.
```
