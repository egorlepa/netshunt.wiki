# Traffic Flow

This page explains exactly how traffic flows through netshunt's split-tunneling pipeline.

## The Big Picture

```
                DNS Query                          TCP/UDP Connection
               ──────────                         ────────────────────

LAN Client                                  LAN Client
    │                                            │
    │ DNS query: example.com?                    │ TCP SYN to 93.184.216.34
    ▼                                            ▼
┌────────────┐                              ┌──────────────────────────────┐
│  dnsmasq   │                              │  iptables PREROUTING         │
│  port 53   │                              │                              │
│            │                              │  1. Check excluded networks  │
│  ┌─────────┤                              │     (10/8, 172.16/12, etc.) │
│  │ ipset=  │  Match? Add IP to ipset      │  2. Match ipset "bypass"    │
│  │ bypass  │─────────────────────┐        │  3. REDIRECT / TPROXY       │
│  └─────────┤                     │        └───────────────┬──────────────┘
│            │                     ▼                        │
│  Forward to│              ┌──────────┐                    ▼
│  upstream  │              │  ipset   │            ┌──────────────────┐
└─────┬──────┘              │ "bypass" │            │ Transparent Proxy │
      │                     │          │            │ (port 1080)       │
      ▼                     │ 93.184.  │            └────────┬─────────┘
┌─────────────┐             │ 216.34   │                     │
│ dnscrypt-   │             └──────────┘                     ▼
│ proxy :9153 │                                        ┌──────────┐
│ (encrypted) │                                        │  VPN /   │
└─────────────┘                                        │  Tunnel  │
                                                       └──────────┘
```

## Step-by-Step: Domain Entry

1. A device on the LAN requests `example.com`
2. The DNS query reaches **dnsmasq** on port 53
3. dnsmasq forwards the query to **dnscrypt-proxy** on port 9153 for encrypted resolution
4. dnscrypt-proxy resolves via DoH/DoT upstream and returns `93.184.216.34`
5. dnsmasq checks its `ipset=` directives — `example.com` matches → adds `93.184.216.34` to the `bypass` ipset table
6. dnsmasq returns the IP to the client
7. The client opens a TCP connection to `93.184.216.34`
8. The packet hits **iptables PREROUTING**
9. Excluded networks (private ranges) are checked first — no match
10. The ipset match finds `93.184.216.34` in the `bypass` set
11. The packet is redirected to the local transparent proxy port (1080)
12. The proxy forwards it through the VPN/tunnel

## Step-by-Step: Direct IP/CIDR Entry

For IP and CIDR entries, DNS is not involved:

1. The reconciler adds the IP/CIDR directly to the ipset table
2. When a connection to a matching IP is made, iptables catches it in PREROUTING
3. Traffic is redirected to the proxy

## TCP Path (NAT REDIRECT)

```
iptables -t nat -N NSHUNT
iptables -t nat -A NSHUNT -d 10.0.0.0/8 -j RETURN
iptables -t nat -A NSHUNT -d 172.16.0.0/12 -j RETURN
iptables -t nat -A NSHUNT -d 192.168.0.0/16 -j RETURN
iptables -t nat -A NSHUNT -p tcp -m set --match-set bypass dst -j REDIRECT --to-port 1080
iptables -t nat -A PREROUTING -i br0 -j NSHUNT
```

Chain structure:

```
PREROUTING (nat)
    └─► NSHUNT
          ├── RETURN if dest is 10.0.0.0/8
          ├── RETURN if dest is 172.16.0.0/12
          ├── RETURN if dest is 192.168.0.0/16
          └── TCP + match ipset "bypass" → REDIRECT :1080
```

How REDIRECT works: the kernel rewrites the destination address to `127.0.0.1:1080`. The original destination is preserved in the socket's `SO_ORIGINAL_DST` option, which the transparent proxy reads.

## UDP Path (TPROXY)

```
iptables -t mangle -N NSHUNT_UDP
iptables -t mangle -A NSHUNT_UDP -d 10.0.0.0/8 -j RETURN
iptables -t mangle -A NSHUNT_UDP -d 172.16.0.0/12 -j RETURN
iptables -t mangle -A NSHUNT_UDP -d 192.168.0.0/16 -j RETURN
iptables -t mangle -A NSHUNT_UDP -p udp -m set --match-set bypass dst -j TPROXY --on-port 1080 --tproxy-mark 0x1/0x1
iptables -t mangle -A PREROUTING -i br0 -j NSHUNT_UDP
ip rule add fwmark 0x1 table 100
ip route replace local 0/0 dev lo table 100
```

Chain structure:

```
PREROUTING (mangle)
    └─► NSHUNT_UDP
          ├── RETURN if dest is 10.0.0.0/8
          ├── RETURN if dest is 172.16.0.0/12
          ├── RETURN if dest is 192.168.0.0/16
          └── UDP + match ipset "bypass" → TPROXY :1080 mark 0x1
```

TPROXY is different from REDIRECT: it doesn't modify the packet destination. Instead, it marks the packet with `fwmark 0x1` and delivers it to the local proxy socket transparently. The policy routing rules (`ip rule` + `ip route`) ensure marked packets are routed to the loopback interface.

## Excluded Networks

By default, private network ranges bypass the proxy:

- `10.0.0.0/8` — private (Class A)
- `172.16.0.0/12` — private (Class B)
- `192.168.0.0/16` — private (Class C)

These are checked **before** the ipset match in both TCP and UDP chains using `-j RETURN` rules. This prevents local traffic from being unnecessarily redirected, even if a local IP ends up in the ipset.

Additional excluded networks can be configured in `config.yaml`.

## DNS DNAT

The `dns-local` NDM hook installs DNAT rules to force all DNS traffic through the local dnsmasq:

```
iptables -t nat -A PREROUTING -i br0 -p udp --dport 53 -j DNAT --to 127.0.0.1
iptables -t nat -A PREROUTING -i br0 -p tcp --dport 53 -j DNAT --to 127.0.0.1
```

This ensures clients can't bypass the ipset mechanism by using external DNS servers (like 8.8.8.8). All DNS queries on the LAN go through dnsmasq, which populates the ipset.

These rules are cleaned up by `TeardownRules` during uninstall.
