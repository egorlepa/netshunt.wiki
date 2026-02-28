## Quick Diagnostic

Run a full pipeline check:

```sh
netshunt test
```

This verifies services, DNS forwarder, routing, ipset, iptables, and shunts, then probes a domain to test the full pipeline.

For detailed system state:

```sh
netshunt debug
```

## Common Issues

### Domain not routing through proxy

**Symptoms**: traffic to a domain goes through the default connection instead of the proxy.

**Checklist**:

1. **Is the domain in an enabled shunt?**
   Check the Shunts page in the web UI, or export shunts via the API:
   ```sh
   curl -s http://localhost:8765/shunts/export | grep example.com
   ```

2. **Does DNS resolve through the forwarder?**
   ```sh
   netshunt dns test example.com
   ```

3. **Is the domain matched by the forwarder?**
   ```sh
   netshunt debug
   # Check "Matcher" section for rule counts (suffix, exact, keyword, regexp)
   ```

4. **Is the IP in the ipset?**
   ```sh
   netshunt debug
   # Check "IPSet" section for the resolved IP
   ```
   If the IP is missing, try accessing the domain first (the forwarder adds IPs to ipset on DNS query).

5. **Are iptables rules present?**
   ```sh
   netshunt debug
   # Check "IPTables NAT" section for the NSHUNT chain
   ```

6. **Is the proxy running?**
   ```sh
   netshunt test
   # Check "proxy: listening on 127.0.0.1:1080"
   ```

### IPv6 not routing through proxy

**Symptoms**: IPv4 traffic routes correctly through the proxy, but IPv6 traffic bypasses it.

> **Prerequisite**: IPv6 routing must be enabled (`ipv6: true` in [config.yaml](Configuration) or via the Settings page toggle). When disabled (default), AAAA records are intentionally stripped and no IPv6 rules are created.

**Checklist**:

1. **Is IPv6 enabled in config?**
   Check the Settings page in the web UI, or verify `ipv6: true` in `/opt/etc/netshunt/config.yaml`.

2. **Does the `bypass6` ipset table exist?**
   ```sh
   ipset list bypass6
   ```
   If missing, trigger a reconcile from the web UI.

3. **Are ip6tables rules present?**
   ```sh
   ip6tables -t nat -L NSHUNT6 -n
   ```
   If the `NSHUNT6` chain doesn't exist, the `ip6table_nat` kernel module may not be available. Check:
   ```sh
   lsmod | grep ip6table_nat
   ```
   IPv6 NAT REDIRECT requires kernel support. If unavailable, only IPv4 traffic will be proxied (graceful degradation).

4. **Are AAAA records being resolved?**
   ```sh
   netshunt dns test example.com
   ```
   Both A and AAAA records should appear. If only A records show, check that your upstream DNS (dnscrypt-proxy) supports AAAA queries.

5. **Is the IPv6 IP in the bypass6 ipset?**
   ```sh
   ipset test bypass6 2001:db8::1
   ```
   If missing, access the domain first to trigger DNS resolution and ipset population.

6. **Does your proxy support IPv6?**
   Ensure your transparent proxy handles IPv6 connections. Some proxy configurations only bind to IPv4.

### UDP not working

**Symptoms**: TCP traffic routes through proxy, but UDP doesn't.

- Check TPROXY support: the setup wizard warns if TPROXY is not available
- Try upgrading iptables: `opkg upgrade iptables`
- Check for the `xt_TPROXY` kernel module
- Verify your proxy supports TPROXY (ss-redir needs `-u` flag, xray needs `tproxy` sockopt)

### DNS not resolving

**Symptoms**: `netshunt dns test` fails or returns no results.

1. **Is the netshunt daemon running?**
   ```sh
   /opt/etc/init.d/S96netshunt status
   ```
   The DNS forwarder runs as part of the daemon. If stopped: `/opt/etc/init.d/S96netshunt start`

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

4. **Check the forwarder's upstream** in config:
   ```sh
   netshunt debug
   # Check "Config" section for "dnscrypt.port"
   ```
   The forwarder forwards to `127.0.0.1:<dnscrypt-port>` (default 9153).

### Web UI not accessible

**Symptoms**: can't reach `http://<router-ip>:8765`.

1. **Is the daemon running?**
   ```sh
   /opt/etc/init.d/S96netshunt status
   ```

2. **Check listen address** in config:
   ```sh
   netshunt debug
   # Check "Config" section for "Web listen"
   ```
   The default `:8765` listens on all interfaces. If set to `127.0.0.1:8765`, it's only accessible from the router itself.

3. **Check for port conflicts** — another service might be using port 8765.

### Changes not taking effect

**Symptoms**: added a domain but traffic isn't being routed.

- If daemon is running, changes apply automatically. Check the daemon logs for errors.
- If daemon is not running, start it: `/opt/etc/init.d/S96netshunt start`
- Force a manual reconcile via the web UI or API: `curl -X POST http://localhost:8765/actions/reconcile`

### Rules lost after reboot

**Symptoms**: netshunt works until the router reboots, then stops.

- Verify the init script is installed: `ls -la /opt/etc/init.d/S96netshunt`
- Verify NDM hooks are installed: `ls -la /opt/etc/ndm/*/`
- Reinstall hooks: `netshunt install-hooks`

### Daemon not running

If the daemon is not running, the DNS forwarder, web UI, and automatic reconciliation are all inactive. Changes saved to the shunts file via other means won't take effect until the daemon starts.

Start the daemon:

```sh
/opt/etc/init.d/S96netshunt start
```

## Getting More Help

If you can't resolve the issue:

1. Run `netshunt debug` and save the output
2. Run `netshunt test` and save the output
3. Open an issue on [GitHub](https://github.com/egorlepa/netshunt/issues) with the debug output
