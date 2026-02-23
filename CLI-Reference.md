## Global Usage

```
netshunt — selective traffic routing through proxy/VPN

Usage:
  netshunt [command]
```

## Commands

### `add`

Add a domain, IP, or CIDR to a shunt.

```
netshunt add <host> [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--shunt` | `-s` | Target shunt (default: `Default`) |

Examples:

```sh
netshunt add example.com
netshunt add 93.184.216.34 -s work
netshunt add 10.0.0.0/24 --shunt vpn
```

When the daemon is running, changes are applied immediately. When stopped, changes are written to the shunts file and a reminder is shown.

---

### `del`

Remove a domain, IP, or CIDR from a shunt.

```
netshunt del <host> [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--shunt` | `-s` | Target shunt (default: `Default`) |

Examples:

```sh
netshunt del example.com
netshunt del 10.0.0.0/24 -s vpn
```

---

### `list`

List entries in a shunt or all shunts.

```
netshunt list [filter] [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--shunt` | `-s` | Show only this shunt |

Examples:

```sh
netshunt list              # All shunts and entries
netshunt list google       # Filter entries containing "google"
netshunt list -s Default   # Show only the Default shunt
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

### `shunt`

Manage host shunts.

#### `shunt list`

List all shunts with entry counts.

```sh
netshunt shunt list
```

```
  Default              [enabled] 3 entries
  streaming            [disabled] 5 entries — Streaming services
```

#### `shunt create`

Create a new empty shunt.

```
netshunt shunt create <name> [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--description` | `-d` | Shunt description |

```sh
netshunt shunt create work -d "Work-related services"
```

#### `shunt delete`

Delete a shunt and all its entries.

```sh
netshunt shunt delete work
```

#### `shunt enable`

Enable a shunt (entries become active).

```sh
netshunt shunt enable streaming
```

#### `shunt disable`

Disable a shunt (entries preserved but inactive).

```sh
netshunt shunt disable streaming
```

#### `shunt import`

Import shunts from a YAML file. See [Managing Shunts](Managing-Shunts) for the format.

```sh
netshunt shunt import shunts.yaml
```

#### `shunt export`

Export shunts as YAML.

```
netshunt shunt export [name] [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--output` | `-o` | Output file (default: stdout) |

```sh
netshunt shunt export                   # All shunts to stdout
netshunt shunt export -o backup.yaml    # All shunts to file
netshunt shunt export streaming         # Single shunt to stdout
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

Useful after manually editing `config.yaml` or `shunts.yaml` without the daemon running.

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

Checks services, routing, ipset, iptables, dnsmasq config, and shunts. Then probes a domain to verify the full DNS → ipset pipeline.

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
