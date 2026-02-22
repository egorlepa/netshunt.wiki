# Proxy Setup

netshunt redirects traffic to a transparent proxy — it **does not** manage the proxy itself. You need to set up and configure your own proxy separately.

## How Redirection Works

netshunt uses two iptables mechanisms to redirect traffic to the proxy port:

| Protocol | Method | iptables Table | Target |
|---|---|---|---|
| TCP | NAT REDIRECT | `nat` | `REDIRECT --to-port <port>` |
| UDP | TPROXY | `mangle` | `TPROXY --on-port <port>` |

Both redirect traffic destined for IPs in the ipset table to the local proxy port.

## Compatible Proxies

### ss-redir (Shadowsocks)

```json
{
    "server": "your-server",
    "server_port": 8388,
    "local_address": "0.0.0.0",
    "local_port": 1080,
    "password": "your-password",
    "method": "aes-256-gcm"
}
```

Run with UDP relay:

```sh
ss-redir -c /opt/etc/shadowsocks.json -u
```

### xray / v2ray

Configure a `dokodemo-door` inbound for transparent proxying:

```json
{
    "inbounds": [
        {
            "port": 1080,
            "protocol": "dokodemo-door",
            "settings": {
                "network": "tcp,udp",
                "followRedirect": true
            },
            "streamSettings": {
                "sockopt": {
                    "tproxy": "redirect"
                }
            }
        }
    ]
}
```

For UDP support via TPROXY, change `"tproxy"` to `"tproxy"` in sockopt.

### sing-box

```json
{
    "inbounds": [
        {
            "type": "redirect",
            "listen": "::",
            "listen_port": 1080
        },
        {
            "type": "tproxy",
            "listen": "::",
            "listen_port": 1080,
            "udp_fragment": true
        }
    ]
}
```

## TCP vs UDP

**TCP (NAT REDIRECT)**: Works out of the box with any transparent proxy. iptables rewrites the destination to localhost:port using NAT. The proxy reads the original destination from the socket option.

**UDP (TPROXY)**: Requires:
- iptables with `xt_TPROXY` module (the setup wizard checks this)
- Policy routing: `ip rule add fwmark 0x1 table 100` + `ip route replace local 0/0 dev lo table 100`
- Your proxy must support TPROXY (ss-redir with `-u`, xray with `tproxy` sockopt, sing-box tproxy inbound)

If TPROXY is not available, netshunt still works — only TCP traffic will be proxied. This covers most use cases (HTTP/HTTPS).

## Verifying the Proxy

After setting up both the proxy and netshunt:

1. Check that the proxy is listening:

```sh
netshunt test
```

Look for:

```
  ✓ routing: redirect (port 1080) — active
```

If it says "inactive", the proxy is not listening on the configured port.

2. Open `https://ifconfig.me` in a browser on a device behind the router. You should see the proxy's exit IP, not your real IP.

## Changing the Port

If your proxy uses a different port:

```sh
# Via config file
# Edit /opt/etc/netshunt/config.yaml:
# routing:
#   local_port: 9090

# Or via the web UI Settings page
```

After changing the port, the daemon will reconcile automatically (teardown old rules, set up new ones with the updated port).
