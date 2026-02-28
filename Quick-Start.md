After running [setup](Setup), netshunt is ready to route traffic. Here's how to get started.

## Add Domains

Open the [Web UI](Web-UI) at `http://<router-ip>:8765` and navigate to the Shunts page. Add domains, IPs, or CIDRs to route through the proxy.

## Verify Routing

Run `netshunt test` to verify the full pipeline (services, DNS, ipset, iptables, proxy).

Open `https://ifconfig.me` in your browser — you should see your proxy/VPN IP, not your real IP.

## Manage Shunts

Use the [Web UI](Web-UI) to organize entries into shunts — named, toggleable collections of domains, IPs, and CIDRs. You can create shunts, add entries individually or in bulk, enable/disable shunts, and import/export as YAML.

## Next Steps

- [Web UI](Web-UI) — manage everything from a browser
- [Managing Shunts](Managing-Shunts) — advanced shunt operations (import/export, bulk add)
- [CLI Reference](CLI-Reference) — full command reference
- [Troubleshooting](Troubleshooting) — if something isn't working
