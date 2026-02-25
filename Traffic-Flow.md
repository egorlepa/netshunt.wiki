This page explains exactly how traffic flows through netshunt's split-tunneling pipeline.

## The Big Picture

```mermaid
sequenceDiagram
    participant Client as LAN Client
    participant DNS as netshunt forwarder :53
    participant Crypt as dnscrypt-proxy :9153
    participant IPSet as ipset "bypass"
    participant IPT as iptables PREROUTING
    participant Proxy as Transparent Proxy :1080
    participant VPN as VPN / Tunnel

    Note over Client,Crypt: DNS Resolution Phase
    Client->>DNS: DNS query: example.com?
    DNS->>Crypt: forward (encrypted upstream)
    Crypt-->>DNS: A: 93.184.216.34
    DNS->>DNS: matcher: domain matches?
    DNS->>IPSet: tracker: add 93.184.216.34
    DNS-->>Client: 93.184.216.34 (AAAA stripped)

    Note over Client,VPN: Connection Phase
    Client->>IPT: TCP SYN → 93.184.216.34
    IPT->>IPT: check excluded networks (pass)
    IPT->>IPSet: match-set bypass dst?
    IPSet-->>IPT: match!
    IPT->>Proxy: REDIRECT :1080
    Proxy->>VPN: forward through tunnel
    VPN-->>Client: response
```

## Step-by-Step: Domain Entry

1. A device on the LAN requests `example.com`
2. The DNS query reaches the **netshunt forwarder** on port 53
3. The forwarder forwards the query to **dnscrypt-proxy** on port 9153 for encrypted resolution
4. dnscrypt-proxy resolves via DoH/DoT upstream and returns `93.184.216.34`
5. The forwarder checks its **matcher** — `example.com` matches (suffix, exact, keyword, or regexp rule)
6. The **tracker** adds `93.184.216.34` to the `bypass` ipset table (IP persists until the domain is removed or daemon restarts)
7. AAAA records are stripped from the response to prevent IPv6 bypass
8. The forwarder returns the IP to the client
9. The client opens a TCP connection to `93.184.216.34`
10. The packet hits **iptables PREROUTING**
11. Excluded networks (private ranges) are checked first — no match
12. The ipset match finds `93.184.216.34` in the `bypass` set
13. The packet is redirected to the local transparent proxy port (1080)
14. The proxy forwards it through the VPN/tunnel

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

```mermaid
flowchart TD
    PR[PREROUTING - nat table] --> NSHUNT[NSHUNT chain]
    NSHUNT --> R1{dest 10.0.0.0/8?}
    R1 -->|Yes| RET1([RETURN])
    R1 -->|No| R2{dest 172.16.0.0/12?}
    R2 -->|Yes| RET2([RETURN])
    R2 -->|No| R3{dest 192.168.0.0/16?}
    R3 -->|Yes| RET3([RETURN])
    R3 -->|No| MATCH{TCP + ipset bypass match?}
    MATCH -->|Yes| REDIR([REDIRECT :1080])
```

How REDIRECT works: the kernel rewrites the destination address to `127.0.0.1:1080`. The original destination is preserved in the socket's `SO_ORIGINAL_DST` option, which the transparent proxy reads.

## UDP Path (TPROXY)

```sh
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

```mermaid
flowchart TD
    PR[PREROUTING - mangle table] --> NSHUNT[NSHUNT_UDP chain]
    NSHUNT --> R1{dest 10.0.0.0/8?}
    R1 -->|Yes| RET1([RETURN])
    R1 -->|No| R2{dest 172.16.0.0/12?}
    R2 -->|Yes| RET2([RETURN])
    R2 -->|No| R3{dest 192.168.0.0/16?}
    R3 -->|Yes| RET3([RETURN])
    R3 -->|No| MATCH{UDP + ipset bypass match?}
    MATCH -->|Yes| TPROXY([TPROXY :1080 mark 0x1])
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

The `dns-local` NDM hook installs DNAT rules to force all DNS traffic through the local forwarder:

```
iptables -t nat -A PREROUTING -i br0 -p udp --dport 53 -j DNAT --to 127.0.0.1
iptables -t nat -A PREROUTING -i br0 -p tcp --dport 53 -j DNAT --to 127.0.0.1
```

This ensures clients can't bypass the ipset mechanism by using external DNS servers (like 8.8.8.8). All DNS queries on the LAN go through the forwarder, which matches domains and populates the ipset via the tracker.

These rules are cleaned up by `TeardownRules` during uninstall.
