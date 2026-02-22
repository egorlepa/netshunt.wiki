# Managing Groups

Groups are named collections of domains, IPs, and CIDRs. Entries in enabled groups are routed through the proxy. Disabled groups are preserved but inactive.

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

## CLI Group Management

### Create and Delete

```sh
# Create a group with a description
netshunt group create streaming -d "Streaming services"

# Delete a group
netshunt group delete streaming
```

### Enable and Disable

```sh
# Disable a group (entries preserved, routing stopped)
netshunt group disable streaming

# Re-enable
netshunt group enable streaming
```

### List Groups

```sh
netshunt group list
```

Output:

```
  Default              [enabled] 3 entries
  streaming            [disabled] 5 entries — Streaming services
```

### Add and Remove Entries

```sh
# Add to a specific group
netshunt add -g streaming netflix.com

# Remove from a specific group
netshunt del -g streaming netflix.com

# Add to the Default group (no -g flag needed)
netshunt add example.com
```

## Import and Export

Groups can be shared as YAML files.

### Export

```sh
# Export all groups to stdout
netshunt group export

# Export all groups to a file
netshunt group export -o groups.yaml

# Export a single group
netshunt group export streaming
```

### Import

```sh
# Import from a file
netshunt group import groups.yaml
```

### YAML Format

```yaml
groups:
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

Import merges groups: existing groups with the same name are updated, new groups are created.

## Web UI

All group operations are also available in the [Web UI](Web-UI) at `/groups`:

- Create/delete groups
- Add single entries or bulk add (paste multiple entries, one per line)
- Enable/disable groups
- Import/export as YAML

## Daemon Interaction

When the daemon is running, CLI commands automatically delegate to it via HTTP API. This ensures changes are applied atomically and the daemon reconciles state immediately.

When the daemon is not running, CLI commands write directly to the groups file (`/opt/etc/netshunt/groups.yaml`). A note reminds you to start the daemon to reconcile:

```
Added "example.com" to group "Default"
Note: daemon is not running — start it to reconcile changes.
```
