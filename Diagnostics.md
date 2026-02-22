# Diagnostics

netshunt provides several diagnostic tools to verify the split-tunneling pipeline.

## Health Checks (`netshunt test`)

Runs a comprehensive check of all components:

```sh
netshunt test
```

```
  ✓ dnsmasq: running
  ✓ dnscrypt-proxy: running
  ✓ netshunt: running
  ✓ routing: redirect (port 1080) — active
  ✓ ipset: 15 entries
  ✓ iptables: NSHUNT chain in nat table
  ✓ dnsmasq config: 8 domains
  ✓ groups: 2 enabled, 12 entries

  Domain probe: ifconfig.me
    ✓ 34.117.59.81 in ipset
```

### What Each Check Verifies

| Check | What It Tests | Failure Means |
|---|---|---|
| dnsmasq | Service installed and running | DNS pipeline is broken |
| dnscrypt-proxy | Service installed and running | Encrypted DNS upstream unavailable |
| netshunt | Daemon installed and running | Web UI and auto-reconciliation offline |
| routing | Something listening on the proxy port | Transparent proxy is not running |
| ipset | `bypass` table exists and has entries | No IPs are being tracked for routing |
| iptables | `NSHUNT` chain exists in the nat table | Traffic is not being redirected |
| dnsmasq config | ipset config file exists and has domains | dnsmasq won't populate ipset on DNS queries |
| groups | At least one enabled group with entries | Nothing to route |

### Custom Domain Probe

Test a specific domain:

```sh
netshunt test -d google.com
```

This ensures the domain is in a group, triggers reconciliation, then resolves it and checks the ipset.

Exits with code 1 if any check fails — useful in scripts.

## Debug Dump (`netshunt debug`)

Dumps the full system state for troubleshooting:

```sh
netshunt debug
```

### Output Sections

**Services** — installation and running status:

```
--- Services ---
dnsmasq                   installed=true  running=true
dnscrypt-proxy2           installed=true  running=true
netshunt                  installed=true  running=true
```

**IPSet** — current ipset table contents:

```
--- IPSet ---
Table "bypass": 15 entries
  34.117.59.81
  93.184.216.34
  10.0.0.0/24
  ...
```

**IPTables NAT** — all NAT rules (shows NSHUNT chain and rules):

```
--- IPTables NAT ---
Chain PREROUTING (policy ACCEPT)
num  target     prot opt source    destination
1    NSHUNT     all  --  0.0.0.0/0  0.0.0.0/0

Chain NSHUNT (1 references)
num  target     prot opt source    destination
1    RETURN     all  --  0.0.0.0/0  10.0.0.0/8
2    RETURN     all  --  0.0.0.0/0  172.16.0.0/12
3    RETURN     all  --  0.0.0.0/0  192.168.0.0/16
4    REDIRECT   tcp  --  0.0.0.0/0  0.0.0.0/0  match-set bypass dst redir ports 1080
```

**dnsmasq ipset config** — generated directives:

```
--- dnsmasq ipset config ---
ipset=/example.com/bypass
ipset=/ifconfig.me/bypass
```

**Config** — current configuration values:

```
--- Config ---
Routing port:      1080
DNSCrypt port:     9153
Interface:         br0
Web listen:        :8080
Setup finished:    true
```

## DNS Test (`netshunt dns test`)

Test DNS resolution through the local dnsmasq:

```sh
netshunt dns test example.com
```

```
Resolving example.com via 127.0.0.1 (dnsmasq)...
  93.184.216.34
```

Verifies that dnsmasq is resolving and returning IPs. If this fails, the DNS pipeline is broken.

## dnscrypt-proxy Status (`netshunt dns crypt-status`)

Check encrypted DNS upstream:

```sh
netshunt dns crypt-status
```

```
dnscrypt-proxy:
  Installed: true
  Running:   true
```

## Web UI Diagnostics

The `/diagnostics` page in the web UI provides the same capabilities:

- **Run checks** — equivalent to `netshunt test`
- **Domain probe** — enter a domain, see if it resolves and appears in ipset
