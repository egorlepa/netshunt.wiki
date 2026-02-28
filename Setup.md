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

Prompts for the local port your transparent proxy listens on (default: `1080`).

### Step 6: Select Network Interface

Lists available bridge interfaces detected from the router. Pick the one Entware uses (typically `br0`).

### Step 7: Save Configuration

Writes `config.yaml` to `/opt/etc/netshunt/config.yaml`.

### Step 8: Start DNS Services

Starts dnscrypt-proxy (encrypted DNS upstream, port 9153).

### Step 9: Install Hooks

Installs NDM hooks and the init.d script for automatic rule restoration after network events and reboots.

### Step 10: Start Daemon

Creates a default shunt with `ifconfig.me` as a test entry, starts the netshunt daemon, and waits for it to report ready.

### Step 11: Health Check

Runs a full diagnostic to verify everything is working (equivalent to `netshunt test`).

### Step 12: Verify

After setup completes, open `https://ifconfig.me` in your browser. You should see your VPN/proxy IP, not your real IP. The web UI address is printed at the end.

## Re-running Setup

You can safely re-run `netshunt setup` at any time. It will update the configuration and restart services as needed.

## Next Steps

Proceed to [Quick Start](Quick-Start) to add your first domains.
