# CLI Reference

## Global Usage

```
netshunt — selective traffic routing through proxy/VPN

Usage:
  netshunt [command]
```

## Commands

### `add`

Add a domain, IP, or CIDR to a group.

```
netshunt add <host> [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--group` | `-g` | Target group (default: `Default`) |

Examples:

```sh
netshunt add example.com
netshunt add 93.184.216.34 -g work
netshunt add 10.0.0.0/24 --group vpn
```

When the daemon is running, changes are applied immediately. When stopped, changes are written to the groups file and a reminder is shown.

---

### `del`

Remove a domain, IP, or CIDR from a group.

```
netshunt del <host> [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--group` | `-g` | Target group (default: `Default`) |

Examples:

```sh
netshunt del example.com
netshunt del 10.0.0.0/24 -g vpn
```

---

### `list`

List entries in a group or all groups.

```
netshunt list [filter] [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--group` | `-g` | Show only this group |

Examples:

```sh
netshunt list              # All groups and entries
netshunt list google       # Filter entries containing "google"
netshunt list -g Default   # Show only the Default group
```

Output:

```
[Default] (enabled)
  example.com
  93.184.216.34

[streaming] (disabled) — Streaming services
  netflix.com
  hulu.com
```

---

### `group`

Manage host groups.

#### `group list`

List all groups with entry counts.

```sh
netshunt group list
```

```
  Default              [enabled] 3 entries
  streaming            [disabled] 5 entries — Streaming services
```

#### `group create`

Create a new empty group.

```
netshunt group create <name> [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--description` | `-d` | Group description |

```sh
netshunt group create work -d "Work-related services"
```

#### `group delete`

Delete a group and all its entries.

```sh
netshunt group delete work
```

#### `group enable`

Enable a group (entries become active).

```sh
netshunt group enable streaming
```

#### `group disable`

Disable a group (entries preserved but inactive).

```sh
netshunt group disable streaming
```

#### `group import`

Import groups from a YAML file. See [Managing Groups](Managing-Groups) for the format.

```sh
netshunt group import groups.yaml
```

#### `group export`

Export groups as YAML.

```
netshunt group export [name] [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--output` | `-o` | Output file (default: stdout) |

```sh
netshunt group export                   # All groups to stdout
netshunt group export -o backup.yaml    # All groups to file
netshunt group export streaming         # Single group to stdout
```

---

### `setup`

Interactive initial setup wizard. Configures dependencies, DNS, proxy port, network interface, and starts all services. See [Setup](Setup) for a full walkthrough.

```sh
netshunt setup
```

---

### `daemon`

Run the daemon that serves the web UI and reconciles routing state.

```sh
netshunt daemon
```

The daemon:
- Performs an initial full reconciliation
- Starts the web UI on the configured listen address
- Handles graceful shutdown on SIGINT/SIGTERM

Normally started via the init.d script, not run directly.

---

### `reconcile`

Manually trigger a full state reconciliation (reload dnsmasq config, repopulate ipset, reinstall iptables rules).

```sh
netshunt reconcile
```

Useful after manually editing `config.yaml` or `groups.yaml` without the daemon running.

---

### `test`

Run end-to-end health checks on the split tunnel pipeline.

```
netshunt test [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--domain` | `-d` | Domain to probe (default: `ifconfig.me`) |

```sh
netshunt test
netshunt test -d google.com
```

Checks services, routing, ipset, iptables, dnsmasq config, and groups. Then probes a domain to verify the full DNS → ipset pipeline.

Exits with code 1 if any check fails.

---

### `debug`

Dump diagnostic information for troubleshooting.

```sh
netshunt debug
```

Shows:
- Service status (dnsmasq, dnscrypt-proxy, daemon: installed/running)
- IPSet table contents
- IPTables NAT rules
- dnsmasq ipset config file
- Current configuration values

---

### `dns`

DNS diagnostics.

#### `dns test`

Test DNS resolution via local dnsmasq.

```
netshunt dns test [domain]
```

Default domain: `example.com`.

```sh
netshunt dns test
netshunt dns test google.com
```

```
Resolving google.com via 127.0.0.1 (dnsmasq)...
  142.250.80.46
```

#### `dns crypt-status`

Show dnscrypt-proxy installation and running status.

```sh
netshunt dns crypt-status
```

```
dnscrypt-proxy:
  Installed: true
  Running:   true
```

---

### `install-hooks`

Install NDM hooks and the init.d script. Normally done by the setup wizard.

```sh
netshunt install-hooks
```

---

### `uninstall`

Remove all netshunt rules, configs, and scripts. See [Uninstall](Uninstall) for details.

```sh
netshunt uninstall
```

---

### `version`

Print the version.

```sh
netshunt version
```

---

### `hook` (internal)

Handle NDM event hooks. Called by hook scripts, not intended for direct use.

```
netshunt hook <event> [args...]
```

Events: `fs`, `netfilter`, `dns-local`, `ifstate`, `wan`.
