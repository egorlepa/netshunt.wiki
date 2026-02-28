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

### `netfilter.d/100-proxy-redirect` — Netfilter Rebuild

Triggered when Keenetic rebuilds its iptables or ip6tables rules (after boot, firmware update, or configuration change). Re-installs the NSHUNT/NSHUNT6 chains, redirect/TPROXY rules, and DNS DNAT rules for both IPv4 and IPv6.

### `ifstatechanged.d/100-ifstate` — Interface State Changed

Triggered when a network interface goes up or down. Re-establishes (or tears down) iptables redirect rules for the configured interface.

### `wan.d/internet-up` — WAN Connected

Triggered when WAN connectivity is established. Delegates a full reconciliation to the running daemon via its HTTP API. No-op if the daemon is not running.

## Installing Hooks

Hooks are installed automatically during [setup](Setup). To reinstall manually:

```sh
netshunt install-hooks
```

This installs both the NDM hooks and the init.d script.

## Init Script

In addition to NDM hooks, netshunt installs an init.d script at `/opt/etc/init.d/S96netshunt` for starting the daemon on boot. The `S96` prefix ensures netshunt starts after dnscrypt-proxy (`S09`).

## Removing Hooks

Hooks are removed automatically by `netshunt uninstall`.
