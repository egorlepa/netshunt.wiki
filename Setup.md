The interactive setup wizard configures everything netshunt needs to run.

```sh
netshunt setup
```

## What the Wizard Does

### Step 1: Check Dependencies

Verifies that all required packages are installed (`ipset`, `iptables`, `ip-full`, `dnscrypt-proxy2`). If anything is missing, it offers to install via `opkg install`.

### Step 2: Check TPROXY Support

Tests whether iptables supports the TPROXY target (needed for UDP proxying). If not available, offers to upgrade iptables. Without TPROXY, only TCP will be proxied.

### Step 3: Enable DNS Override

Keenetic routers manage DNS on port 53 by default. netshunt needs to take over port 53 for its built-in DNS forwarder. The wizard enables `dns-override` via the Keenetic RCI API.

> If the RCI API is unreachable (non-Keenetic system), you'll need to ensure the netshunt forwarder can listen on port 53 manually.

### Step 4: Create Directories

Creates `/opt/etc/netshunt/`.

### Step 5: Configure Proxy Port

Prompts for the local port your transparent proxy listens on. Default: `1080`.

```
Transparent proxy configuration:
  Set up your proxy (ss-redir, xray, etc.) separately.
  netshunt will redirect matched TCP and UDP traffic to the specified port.
  Local port your proxy listens on [1080]:
```

### Step 6: Select Network Interface

Lists available bridge interfaces detected from the router. Pick the one Entware uses (typically `br0`).

```
Network interface:
  Available bridge interfaces:
    1) br0 (default)
    2) br1
  Pick interface [1]:
```

### Step 7: Save Configuration

Writes `config.yaml` to `/opt/etc/netshunt/config.yaml`.

### Step 8: Start DNS Services

- Starts **dnscrypt-proxy** (encrypted DNS upstream, port 9153)

### Step 9: Install Hooks

- Installs **NDM hooks** to `/opt/etc/ndm/` — these restore iptables rules after network events (reboots, WAN reconnects, interface changes)
- Installs **init.d script** at `/opt/etc/init.d/S96netshunt` — starts the daemon on boot

### Step 10: Start Daemon

- Creates a default shunt with `ifconfig.me` as a test entry
- Starts the netshunt daemon (starts DNS forwarder, performs initial reconciliation, starts web UI)
- Waits for the daemon to report ready via `/ready` endpoint

### Step 11: Health Check

Runs a full diagnostic to verify everything is working:

```
Health check:
  ✓ dnscrypt-proxy: running
  ✓ netshunt: running
  ✓ dns forwarder: responding on :53
  ✓ routing: redirect (port 1080) — active
  ✓ ipset: 2 entries
  ✓ iptables: NSHUNT chain in nat table
  ✓ shunts: 1 enabled, 1 entries

Domain probe: ifconfig.me
  ✓ 34.117.59.81 in ipset
```

### Step 12: Verify

After setup completes:

```
Verify your setup:
  Open https://ifconfig.me in your browser.
  You should see your VPN/proxy IP, not your real IP.

Next steps:
  Web UI: http://192.168.1.1:8080
```

## Re-running Setup

You can safely re-run `netshunt setup` at any time. It will update the configuration and restart services as needed.

## Next Steps

Proceed to [Quick Start](Quick-Start) to add your first domains.
