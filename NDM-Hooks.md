NDM (Network Device Management) is Keenetic's event system that triggers scripts when network state changes. netshunt installs hooks to automatically maintain its iptables rules and ipset tables across reboots, WAN reconnects, and interface changes.

## Hook Locations

Hooks are installed to `/opt/etc/ndm/` subdirectories:

| Directory | Hook Script | Event |
|---|---|---|
| `fs.d/` | `100-ipset` | Filesystem ready (Entware mounted) |
| `netfilter.d/` | `100-proxy-redirect` | iptables or ip6tables rules rebuilt by the system |
| `ifstatechanged.d/` | `100-ifstate` | Network interface state changed |
| `wan.d/` | `internet-up` | WAN connection established |

## What Each Hook Does

### `fs.d/100-ipset` — Filesystem Ready

Triggered when Entware's filesystem is mounted. Ensures both ipset tables (`bypass` and `bypass6`) exist so that subsequent iptables/ip6tables rules can reference them.

```sh
netshunt hook fs start
```

### `netfilter.d/100-proxy-redirect` — Netfilter Rebuild

Triggered when Keenetic rebuilds its iptables or ip6tables rules (after boot, firmware update, or configuration change). Re-installs the NSHUNT/NSHUNT6 chains, redirect/TPROXY rules, and DNS DNAT rules for both IPv4 and IPv6.

```sh
netshunt hook netfilter iptables nat
netshunt hook netfilter ip6tables nat
```

### `ifstatechanged.d/100-ifstate` — Interface State Changed

Triggered when a network interface goes up or down. Re-establishes (or tears down) iptables redirect rules for the configured interface.

```sh
netshunt hook ifstate --id br0 --connected yes --link up --up yes
```

### `wan.d/internet-up` — WAN Connected

Triggered when WAN connectivity is established. Delegates a full reconciliation to the running daemon via its HTTP API. No-op if the daemon is not running.

```sh
netshunt hook wan start
```

## Installing Hooks

Hooks are installed automatically during [setup](Setup). To reinstall manually:

```sh
netshunt install-hooks
```

This installs both the NDM hooks and the init.d script.

## Hook Script Format

Each hook is a small shell script that delegates to the `netshunt hook` command:

```sh
#!/bin/sh
[ -x /opt/bin/netshunt ] && /opt/bin/netshunt hook fs "$@"
```

The `[ -x ... ]` check ensures the script silently does nothing if netshunt is not installed.

## Init Script

In addition to NDM hooks, netshunt installs an init.d script at `/opt/etc/init.d/S96netshunt` for starting the daemon on boot:

```sh
/opt/etc/init.d/S96netshunt start    # Start daemon
/opt/etc/init.d/S96netshunt stop     # Stop daemon
/opt/etc/init.d/S96netshunt restart  # Restart daemon
/opt/etc/init.d/S96netshunt status   # Check status
```

The `S96` prefix ensures netshunt starts after dnscrypt-proxy (`S09`).

## Removing Hooks

Hooks are removed automatically by `netshunt uninstall`. To remove manually:

The hooks are located at:

```
/opt/etc/ndm/fs.d/100-ipset
/opt/etc/ndm/netfilter.d/100-proxy-redirect
/opt/etc/ndm/ifstatechanged.d/100-ifstate
/opt/etc/ndm/wan.d/internet-up
/opt/etc/init.d/S96netshunt
```
