# Quick Start

After running [setup](Setup), netshunt is ready to route traffic. Here's how to get started.

## Add Domains

```sh
# Route a domain through the proxy
netshunt add example.com

# Route an IP address
netshunt add 93.184.216.34

# Route a CIDR block
netshunt add 10.0.0.0/24
```

Entries are added to the **Default** group. Use `-g` to target a specific group:

```sh
netshunt add -g work internal.company.com
```

## Verify Routing

Check that the domain resolves through the pipeline:

```sh
netshunt test
```

Expected output:

```
  ✓ dnsmasq: running
  ✓ dnscrypt-proxy: running
  ✓ netshunt: running
  ✓ routing: redirect (port 1080) — active
  ✓ ipset: 3 entries
  ✓ iptables: NSHUNT chain in nat table
  ✓ dnsmasq config: 2 domains
  ✓ groups: 1 enabled, 3 entries

  Domain probe: ifconfig.me
    ✓ 34.117.59.81 in ipset
```

Open `https://ifconfig.me` in your browser — you should see your proxy/VPN IP, not your real IP.

## List Entries

```sh
# List all groups and entries
netshunt list

# Filter entries
netshunt list google

# List a specific group
netshunt list -g Default
```

## Remove Entries

```sh
netshunt del example.com
```

## Create Groups

Organize entries into groups for easy management:

```sh
# Create a group
netshunt group create streaming -d "Streaming services"

# Add entries to it
netshunt add -g streaming netflix.com
netshunt add -g streaming hulu.com

# Disable the entire group (stops routing without deleting)
netshunt group disable streaming

# Re-enable it
netshunt group enable streaming
```

## Open the Web UI

Access the web dashboard at:

```
http://<router-ip>:8080
```

The web UI provides the same functionality as the CLI with a visual interface — see [Web UI](Web-UI) for details.

## Next Steps

- [Web UI](Web-UI) — manage everything from a browser
- [Managing Groups](Managing-Groups) — advanced group operations (import/export, bulk add)
- [CLI Reference](CLI-Reference) — full command reference
- [Troubleshooting](Troubleshooting) — if something isn't working
