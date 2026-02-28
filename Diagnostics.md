netshunt provides several diagnostic tools to verify the split-tunneling pipeline.

## Health Checks (`netshunt test`)

Runs a comprehensive check of all components:

```sh
netshunt test
```

### What Each Check Verifies

| Check | What It Tests | Failure Means |
|---|---|---|
| dns forwarder | Built-in DNS forwarder is responding | DNS pipeline is broken |
| dnscrypt-proxy | Service installed and running | Encrypted DNS upstream unavailable |
| netshunt | Daemon installed and running | Web UI and auto-reconciliation offline |
| proxy | TCP dial to the configured local port | Transparent proxy is not running |
| connectivity | HTTP GET to a known connectivity endpoint | No internet access or routing failure |
| ipset | `bypass` table exists and has entries | No IPs are being tracked for routing |
| iptables | `NSHUNT` chain exists in the nat table | Traffic is not being redirected |
| shunts | At least one enabled shunt with entries | Nothing to route |

### Custom Domain Probe

Test a specific domain:

```sh
netshunt test -d google.com
```

This ensures the domain is in a shunt, triggers reconciliation, then resolves it and checks the ipset.

Exits with code 1 if any check fails — useful in scripts.

## Debug Dump (`netshunt debug`)

Dumps the full system state for troubleshooting — services, ipset contents, iptables rules, and configuration values.

```sh
netshunt debug
```

## DNS Test (`netshunt dns test`)

Test DNS resolution via local forwarder:

```sh
netshunt dns test example.com
```

Verifies that the built-in DNS forwarder is resolving and returning IPs.

## dnscrypt-proxy Status (`netshunt dns crypt-status`)

Check encrypted DNS upstream:

```sh
netshunt dns crypt-status
```
