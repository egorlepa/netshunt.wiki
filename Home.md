Selective traffic routing through a transparent proxy for Keenetic routers running Entware.

netshunt manages DNS-based routing rules to selectively route traffic for specific domains and IPs through a proxy using a built-in DNS forwarder, ipset, and iptables.

### Key Features

- **Shunt-based routing** — organize domains, IPs, and CIDRs into named groups that route through the proxy
- **Web dashboard** — manage shunts, monitor services, run diagnostics, and configure settings
- **Geosite integration** — import curated domain categories (google, netflix, etc.) from the [v2fly domain-list-community](https://github.com/v2fly/domain-list-community)
- **DNS-level blocklist** — drop ad/tracker/malware queries via curated remote lists (OISD, Hagezi, StevenBlack)
- **Web UI + HTTP API** — manage everything from the browser or programmatically
- **Encrypted DNS** — built-in dnscrypt-proxy integration

### Get Started

1. Check [Prerequisites](Prerequisites) for router requirements
2. Follow the [Installation](Installation) guide
3. Run [Setup](Setup) to configure your router
4. Try the [Quick Start](Quick-Start) to add your first domains
