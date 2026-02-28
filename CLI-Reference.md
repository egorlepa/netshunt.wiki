## Commands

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

The daemon performs an initial full reconciliation, starts the web UI on the configured listen address, and handles graceful shutdown on SIGINT/SIGTERM.

Normally started via the init.d script, not run directly.

---

### `test`

Run end-to-end health checks on the split tunnel pipeline.

```sh
netshunt test [flags]
```

| Flag | Short | Description |
|---|---|---|
| `--domain` | `-d` | Domain to probe (default: `ifconfig.me`) |

Checks services, routing, ipset, iptables, and shunts. Then probes a domain to verify the full DNS → ipset pipeline. Exits with code 1 if any check fails.

---

### `debug`

Dump diagnostic information for troubleshooting — service status, ipset table contents, iptables NAT rules, and current configuration values.

```sh
netshunt debug
```

---

### `dns`

DNS diagnostics.

#### `dns test`

Test DNS resolution via local forwarder. Default domain: `example.com`.

```sh
netshunt dns test [domain]
```

#### `dns crypt-status`

Show dnscrypt-proxy installation and running status.

```sh
netshunt dns crypt-status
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

Events: `fs`, `netfilter`, `ifstate`, `wan`.
