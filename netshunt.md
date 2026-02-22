# netshunt

**Selective traffic routing through proxy/VPN for Keenetic routers.**

netshunt routes specific domains, IPs, and CIDRs through a transparent proxy or VPN while everything else uses the default connection. It runs on Keenetic routers with [Entware](https://github.com/Entware/Entware) and manages the entire split-tunneling pipeline: DNS resolution, ipset population, and iptables redirection.

## Key Features

- **Group-based routing** — organize domains, IPs, and CIDRs into named groups. Enable or disable entire groups at once.
- **Web dashboard** — manage groups, view service status, adjust settings, and run diagnostics from your browser.
- **CLI** — full command-line interface for scripting and automation.
- **Encrypted DNS** — DNS queries flow through dnsmasq to dnscrypt-proxy for encrypted upstream resolution (DoH/DoT).
- **Automatic IP tracking** — dnsmasq populates the ipset table in real-time on DNS queries. No batch updates, no stale IPs.
- **TCP + UDP** — NAT REDIRECT for TCP, TPROXY for UDP. Works with any transparent proxy (ss-redir, xray, sing-box).
- **Keenetic integration** — NDM hooks automatically restore routing rules on network events (reboots, WAN changes, interface restarts).
- **Import/export** — share group configurations as YAML files.

## Quick Install

```sh
# Download the latest IPK from GitHub Releases
opkg install netshunt_<version>_aarch64.ipk

# Run the interactive setup wizard
netshunt setup

# Add your first domain
netshunt add example.com

# Open the web UI
# http://<router-ip>:8080
```

## How It Works

1. You add domains/IPs to groups (via CLI or web UI)
2. dnsmasq resolves DNS queries and automatically adds resolved IPs to the kernel ipset table
3. iptables rules redirect matching traffic to your transparent proxy

```
                                ┌──────────────────┐
                                │  dnscrypt-proxy   │
                                │    (encrypted)    │
                                └────────▲─────────┘
                                         │
Client ──► dnsmasq ──► ipset table       │
           (port 53)   (bypass)          DNS
               │                          │
               ▼                          │
         iptables rules ──► transparent proxy ──► VPN/tunnel ──► internet
         (REDIRECT/TPROXY)   (your proxy)
```

## Documentation

| Section | Description |
|---|---|
| [Getting Started](Prerequisites) | Prerequisites, installation, setup wizard, first steps |
| [User Guide](Web-UI) | Web UI, managing groups, DNS configuration, proxy setup |
| [Reference](CLI-Reference) | CLI commands, configuration files, API endpoints, NDM hooks |
| [Architecture](Architecture) | System design, traffic flow, reconciler internals |
| [Troubleshooting](Troubleshooting) | Common issues, diagnostics commands, uninstall |
| [Contributing](Contributing) | Building from source, testing, packaging |
