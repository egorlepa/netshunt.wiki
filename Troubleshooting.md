# Troubleshooting

## Quick Diagnostic

Run a full pipeline check:

```sh
netshunt test
```

This verifies services, routing, ipset, iptables, dnsmasq config, and groups, then probes a domain to test the full pipeline.

For detailed system state:

```sh
netshunt debug
```

## Common Issues

### Domain not routing through proxy

**Symptoms**: traffic to a domain goes through the default connection instead of the proxy.

**Checklist**:

1. **Is the domain in an enabled group?**
   ```sh
   netshunt list | grep example.com
   ```

2. **Is the dnsmasq config generated?**
   ```sh
   netshunt debug
   # Check "dnsmasq ipset config" section for ipset=/example.com/bypass
   ```

3. **Does DNS resolve through dnsmasq?**
   ```sh
   netshunt dns test example.com
   ```

4. **Is the IP in the ipset?**
   ```sh
   netshunt debug
   # Check "IPSet" section for the resolved IP
   ```
   If the IP is missing, try accessing the domain first (dnsmasq adds IPs on DNS query).

5. **Are iptables rules present?**
   ```sh
   netshunt debug
   # Check "IPTables NAT" section for the NSHUNT chain
   ```

6. **Is the proxy running?**
   ```sh
   netshunt test
   # Check "routing: redirect (port 1080) — active/inactive"
   ```

### UDP not working

**Symptoms**: TCP traffic routes through proxy, but UDP doesn't.

- Check TPROXY support: the setup wizard warns if TPROXY is not available
- Try upgrading iptables: `opkg upgrade iptables`
- Check for the `xt_TPROXY` kernel module
- Verify your proxy supports TPROXY (ss-redir needs `-u` flag, xray needs `tproxy` sockopt)

### DNS not resolving

**Symptoms**: `netshunt dns test` fails or returns no results.

1. **Is dnsmasq running?**
   ```sh
   /opt/etc/init.d/S56dnsmasq status
   ```
   If stopped: `/opt/etc/init.d/S56dnsmasq start`

2. **Is dns-override enabled?** (Keenetic only)
   ```sh
   curl -s http://localhost:79/rci/opkg/dns-override
   ```
   Should return `true`. If not: `netshunt setup` will re-enable it.

3. **Is dnscrypt-proxy running?**
   ```sh
   netshunt dns crypt-status
   ```
   If stopped: `/opt/etc/init.d/S09dnscrypt-proxy2 start`

4. **Check dnsmasq.conf** for correct upstream:
   The `server=` line should point to `127.0.0.1#9153` (dnscrypt-proxy port).

### Web UI not accessible

**Symptoms**: can't reach `http://<router-ip>:8080`.

1. **Is the daemon running?**
   ```sh
   /opt/etc/init.d/S96netshunt status
   ```

2. **Check listen address** in config:
   ```sh
   netshunt debug
   # Check "Config" section for "Web listen"
   ```
   The default `:8080` listens on all interfaces. If set to `127.0.0.1:8080`, it's only accessible from the router itself.

3. **Check for port conflicts** — another service might be using port 8080.

### Changes not taking effect

**Symptoms**: added a domain but traffic isn't being routed.

- If daemon is running, changes apply automatically. Check the daemon logs for errors.
- If daemon is not running, start it: `/opt/etc/init.d/S96netshunt start`
- Force a manual reconcile: `netshunt reconcile`

### Rules lost after reboot

**Symptoms**: netshunt works until the router reboots, then stops.

- Verify the init script is installed: `ls -la /opt/etc/init.d/S96netshunt`
- Verify NDM hooks are installed: `ls -la /opt/etc/ndm/*/`
- Reinstall hooks: `netshunt install-hooks`

### "daemon is not running" warning

The CLI shows this when adding/removing entries without the daemon:

```
Note: daemon is not running — start it to reconcile changes.
```

Changes are saved to the groups file but not applied. Start the daemon to activate:

```sh
/opt/etc/init.d/S96netshunt start
```

## Getting More Help

If you can't resolve the issue:

1. Run `netshunt debug` and save the output
2. Run `netshunt test` and save the output
3. Open an issue on [GitHub](https://github.com/egorlepa/netshunt/issues) with the debug output
