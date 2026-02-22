# NDM Hooks

NDM (Network Device Management) is Keenetic's event system that triggers scripts when network state changes. netshunt installs hooks to automatically maintain its iptables rules and ipset tables across reboots, WAN reconnects, and interface changes.

## Hook Locations

Hooks are installed to `/opt/etc/ndm/` subdirectories:

| Directory | Hook Script | Event |
|---|---|---|
| `fs.d/` | `100-ipset` | Filesystem ready (Entware mounted) |
| `netfilter.d/` | `100-proxy-redirect` | iptables rules rebuilt by the system |
| `netfilter.d/` | `100-dns-local` | DNS-related netfilter rules changed |
| `ifstatechanged.d/` | `100-unblock` | Network interface state changed |
| `wan.d/` | `internet-up` | WAN connection established |

## What Each Hook Does

### `fs.d/100-ipset` — Filesystem Ready

Triggered when Entware's filesystem is mounted. Ensures the ipset table exists so that subsequent iptables rules can reference it.

```sh
netshunt hook fs start
```

### `netfilter.d/100-proxy-redirect` — Netfilter Rebuild

Triggered when Keenetic rebuilds its iptables rules (after boot, firmware update, or configuration change). Re-installs the NSHUNT chains and redirect/TPROXY rules.

```sh
netshunt hook netfilter nat filter
```

### `netfilter.d/100-dns-local` — DNS Local

Installs DNAT rules to redirect all DNS traffic (port 53) from the LAN to the local dnsmasq. This ensures clients can't bypass the local DNS by hardcoding external DNS servers.

```sh
netshunt hook netfilter nat filter
```

### `ifstatechanged.d/100-unblock` — Interface State Changed

Triggered when a network interface goes up or down. Runs a full reconciliation to ensure routing state is consistent.

```sh
netshunt hook ifstate --id br0 --system-name br0 --connected true --link up --up true
```

### `wan.d/internet-up` — WAN Connected

Triggered when WAN connectivity is established. Runs a full reconciliation to restore routing rules.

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

The `S96` prefix ensures netshunt starts after dnsmasq (`S56`) and dnscrypt-proxy (`S09`).

## Removing Hooks

Hooks are removed automatically by `netshunt uninstall`. To remove manually:

The hooks are located at:

```
/opt/etc/ndm/fs.d/100-ipset
/opt/etc/ndm/netfilter.d/100-proxy-redirect
/opt/etc/ndm/netfilter.d/100-dns-local
/opt/etc/ndm/ifstatechanged.d/100-unblock
/opt/etc/ndm/wan.d/internet-up
/opt/etc/init.d/S96netshunt
```
