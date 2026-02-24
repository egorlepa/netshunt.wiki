The web dashboard is accessible at `http://<router-ip>:8080` (configurable via `daemon.web_listen` in [config](Configuration)).

The UI is built with HTMX for instant interactions without full page reloads.

## Dashboard

The root page (`/`) shows an overview of the system status:

- **Service status** — whether dnsmasq, dnscrypt-proxy, and the netshunt daemon are running
- **Routing status** — current mode (redirect), configured port, and whether the proxy is active
- **IPSet** — number of IPs currently in the bypass set
- **Shunts** — number of enabled shunts and total entries
- **Version** — current netshunt version

**Actions:**

- **Reconcile** — triggers a full state reconciliation (reload dnsmasq config, repopulate ipset, reinstall iptables rules)
- **Restart** — restarts all services

The dashboard auto-refreshes status data.

## Shunts Page

Navigate to `/shunts` to manage your routing shunts.

### Creating a Shunt

Click the create shunt form, enter a name and optional description. New shunts are enabled by default.

### Managing Entries

Each shunt shows its entries as a list. You can:

- **Add a single entry** — type a domain, IP, or CIDR and submit
- **Bulk add** — paste multiple entries (one per line) into the bulk add form
- **Delete entries** — click the delete button next to any entry

### Shunt Actions

- **Enable/Disable** — toggle routing for the entire shunt without deleting entries
- **Delete** — remove the shunt and all its entries
- **Import** — paste YAML to import shunts (see [Managing Shunts](Managing-Shunts) for the format)
- **Export** — download all shunts as a YAML file

## Geosite Page

Navigate to `/geosite` to browse and import domain categories from the [v2fly domain-list-community](https://github.com/v2fly/domain-list-community).

- **Download** — fetch the latest `dlc.dat` database (first use)
- **Search** — filter 1400+ categories by name
- **Import** — import a category as a read-only shunt with all its domains
- **Remove** — delete an imported geosite shunt
- **Update** — re-download the database and refresh all imported shunts

Imported shunts appear on the Shunts page with a yellow **geosite** badge and read-only entries.

See [Geosite Integration](Geosite) for full details.

## Settings Page

Navigate to `/settings` to configure netshunt.

| Setting | Description | Default |
|---|---|---|
| Routing port | Local port your transparent proxy listens on | `1080` |
| DNSCrypt port | Port dnscrypt-proxy listens on | `9153` |
| DNS cache enabled | Enable dnsmasq DNS cache | `true` |
| DNS cache size | Number of cached DNS entries | `1536` |
| IPSet table name | Name of the kernel ipset table | `bypass` |
| Network interface | Entware bridge interface (e.g., `br0`) | — |
| Excluded networks | CIDRs that bypass the proxy (one per line) | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` |
| Web listen address | Address and port for the web UI | `:8080` |
| Log level | Daemon log verbosity (`debug`, `info`, `warn`, `error`) | `info` |

Saving settings triggers a full reconciliation to apply the changes.

## Diagnostics Page

Navigate to `/diagnostics` for health checks and troubleshooting.

### Health Checks

Click **Run checks** to test the full pipeline:

- Service status (dnsmasq, dnscrypt-proxy, daemon)
- Routing mode active
- IPSet table exists and has entries
- IPTables rules present
- dnsmasq config file exists
- Shunts configured

### Domain Probe

Enter a domain name and click **Probe** to:

1. Resolve the domain via local dnsmasq
2. Check if the resolved IPs exist in the ipset table
3. Show pass/fail for each IP

This verifies the complete DNS → ipset pipeline for a specific domain.
