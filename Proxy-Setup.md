netshunt redirects matched traffic to a local port using iptables. It **does not care** what proxy is listening on that port — any transparent proxy will work.

## How Redirection Works

netshunt uses two iptables mechanisms:

| Protocol | Method | iptables Table | Target |
|---|---|---|---|
| TCP | NAT REDIRECT | `nat` | `REDIRECT --to-port <port>` |
| UDP | TPROXY | `mangle` | `TPROXY --on-port <port>` |

Both redirect traffic destined for IPs in the ipset table to the configured local port (default: `1080`). Whatever is listening on that port receives the traffic.

## Tested Proxies

The following proxies have been tested with netshunt. Any other transparent proxy that can accept redirected/tproxied traffic will work too.

### Shadowsocks (ss-redir)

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

### Hysteria 2

Configure a tproxy inbound listening on the configured port. Refer to the [Hysteria 2 documentation](https://v2.hysteria.network/) for config details.

## TCP vs UDP

**TCP (NAT REDIRECT)**: Works out of the box with any transparent proxy. iptables rewrites the destination to localhost:port using NAT. The proxy reads the original destination from the socket option.

**UDP (TPROXY)**: Requires:
- iptables with `xt_TPROXY` module (the setup wizard checks this)
- Policy routing: `ip rule add fwmark 0x1 table 100` + `ip route replace local 0/0 dev lo table 100`
- Your proxy must support TPROXY

If TPROXY is not available, netshunt still works — only TCP traffic will be proxied. This covers most use cases (HTTP/HTTPS).

## Verifying the Proxy

After setting up both the proxy and netshunt, run the full pipeline check:

```sh
netshunt test
```

This verifies both that the proxy is listening and that traffic actually flows through it:

```
  ✓ proxy: listening on 127.0.0.1:1080
  ✓ connectivity: HTTP 204
  ...
  Domain probe: ifconfig.me
    ✓ 34.117.59.81 in ipset
```

- **proxy** — checks that something is listening on the configured port
- **connectivity** — makes an outbound HTTP request through the tunnel to verify end-to-end reachability

As a final sanity check, open `https://ifconfig.me` in a browser on a LAN device. You should see the proxy's exit IP, not your real IP.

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
