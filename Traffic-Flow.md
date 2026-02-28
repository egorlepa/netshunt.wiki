This page explains exactly how traffic flows through netshunt's split-tunneling pipeline.

## The Big Picture

```mermaid
sequenceDiagram
    participant Client as LAN Client
    participant DNS as netshunt forwarder :53
    participant Crypt as dnscrypt-proxy :9153
    participant IPSet as ipset bypass
    participant IPT as iptables
    participant Proxy as Transparent Proxy :1080
    participant VPN as VPN / Tunnel

    Note over Client,Crypt: DNS Resolution Phase
    Client->>DNS: DNS query: example.com?
    DNS->>Crypt: forward (encrypted upstream)
    Crypt-->>DNS: A: 93.184.216.34
    DNS->>DNS: matcher: domain matches?
    DNS->>IPSet: tracker: add to bypass
    DNS-->>Client: 93.184.216.34

    Note over Client,VPN: Connection Phase
    Client->>IPT: TCP SYN to matched IP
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
4. dnscrypt-proxy resolves via DoH/DoT upstream and returns A records (and AAAA records if IPv6 is enabled)
5. The forwarder checks its **matcher** — `example.com` matches (suffix, exact, keyword, or regexp rule)
6. The **tracker** adds resolved IPs to the `bypass` ipset (IPs persist until the domain is removed or daemon restarts). When IPv6 is enabled, AAAA record IPs are tracked in a separate `bypass6` ipset; when disabled (default), AAAA records are stripped from the response
7. The forwarder returns the IPs to the client
8. The client opens a connection to the resolved address
9. The packet hits **iptables** PREROUTING (or **ip6tables** when IPv6 is enabled)
10. Excluded networks (private ranges) are checked first — no match
11. The ipset match finds the IP in the `bypass` set (or `bypass6` for IPv6)
12. The packet is redirected to the local transparent proxy port (1080)
13. The proxy forwards it through the VPN/tunnel

## Step-by-Step: Direct IP/CIDR Entry

For IP and CIDR entries, DNS is not involved:

1. The reconciler adds IP/CIDR entries to the `bypass` ipset (and to `bypass6` when IPv6 is enabled)
2. When a connection to a matching IP is made, iptables catches it in PREROUTING (ip6tables when IPv6 is enabled)
3. Traffic is redirected to the proxy

## IPv4 TCP Path (NAT REDIRECT)

```
iptables -t nat -N NSHUNT
iptables -t nat -A NSHUNT -d 10.0.0.0/8 -j RETURN
iptables -t nat -A NSHUNT -d 172.16.0.0/12 -j RETURN
iptables -t nat -A NSHUNT -d 192.168.0.0/16 -j RETURN
iptables -t nat -A NSHUNT -p tcp -m set --match-set bypass dst -j REDIRECT --to-port 1080
iptables -t nat -A PREROUTING -i br0 -j NSHUNT
```

## IPv6 TCP Path (NAT REDIRECT)

> IPv6 rules are only created when `ipv6: true` is set in [config.yaml](Configuration). Disabled by default.

```
ip6tables -t nat -N NSHUNT6
ip6tables -t nat -A NSHUNT6 -d fc00::/7 -j RETURN
ip6tables -t nat -A NSHUNT6 -d fe80::/10 -j RETURN
ip6tables -t nat -A NSHUNT6 -d ::1/128 -j RETURN
ip6tables -t nat -A NSHUNT6 -p tcp -m set --match-set bypass6 dst -j REDIRECT --to-port 1080
ip6tables -t nat -A PREROUTING -i br0 -j NSHUNT6
```

IPv6 rules are set up with graceful degradation — if `ip6table_nat` is not available on the kernel, IPv6 TCP redirection is skipped and a warning is logged.

## IPv4 UDP Path (TPROXY)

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

## IPv6 UDP Path (TPROXY)

> IPv6 rules are only created when `ipv6: true` is set in [config.yaml](Configuration). Disabled by default.

```sh
ip6tables -t mangle -N NSHUNT6_UDP
ip6tables -t mangle -A NSHUNT6_UDP -d fc00::/7 -j RETURN
ip6tables -t mangle -A NSHUNT6_UDP -d fe80::/10 -j RETURN
ip6tables -t mangle -A NSHUNT6_UDP -d ::1/128 -j RETURN
ip6tables -t mangle -A NSHUNT6_UDP -p udp -m set --match-set bypass6 dst -j TPROXY --on-port 1080 --tproxy-mark 0x1/0x1
ip6tables -t mangle -A PREROUTING -i br0 -j NSHUNT6_UDP
ip -6 rule add fwmark 0x1 table 100
ip -6 route replace local ::/0 dev lo table 100
```

TPROXY is different from REDIRECT: it doesn't modify the packet destination. Instead, it marks the packet with `fwmark 0x1` and delivers it to the local proxy socket transparently. The policy routing rules (`ip rule` + `ip route`) ensure marked packets are routed to the loopback interface.

## Excluded Networks

By default, private network ranges bypass the proxy:

**IPv4:**
- `10.0.0.0/8` — private (Class A)
- `172.16.0.0/12` — private (Class B)
- `192.168.0.0/16` — private (Class C)

**IPv6:**
- `fc00::/7` — Unique Local Addresses (ULA)
- `fe80::/10` — link-local
- `::1/128` — loopback

These are checked **before** the ipset match in both TCP and UDP chains using `-j RETURN` rules. IPv4 exclusions apply to iptables rules, IPv6 exclusions to ip6tables rules. This prevents local traffic from being unnecessarily redirected, even if a local IP ends up in the ipset.

Additional excluded networks can be configured in `config.yaml`.

## DNS DNAT

`SetupRules` installs DNAT rules to force all DNS traffic through the local forwarder (IPv6 DNAT rules are only installed when IPv6 is enabled):

```
iptables -t nat -A PREROUTING -i br0 -p udp --dport 53 -j DNAT --to 127.0.0.1
iptables -t nat -A PREROUTING -i br0 -p tcp --dport 53 -j DNAT --to 127.0.0.1
ip6tables -t nat -A PREROUTING -i br0 -p udp --dport 53 -j DNAT --to [::1]
ip6tables -t nat -A PREROUTING -i br0 -p tcp --dport 53 -j DNAT --to [::1]
```

This ensures clients can't bypass the ipset mechanism by using external DNS servers. All DNS queries on the LAN go through the forwarder, which matches domains and populates both ipsets via the tracker.

These rules are cleaned up by `TeardownRules` during uninstall.
