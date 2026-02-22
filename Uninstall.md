# Uninstall

## Automatic Uninstall

```sh
netshunt uninstall
```

This removes everything netshunt has configured, in order:

| Step | Action |
|---|---|
| 1 | Stop the netshunt daemon |
| 2 | Stop dnscrypt-proxy |
| 3 | Remove iptables rules (NSHUNT chains, TPROXY rules, DNS DNAT) |
| 4 | Flush and destroy the ipset table |
| 5 | Stop dnsmasq |
| 6 | Disable dns-override (returns DNS control to Keenetic) |
| 7 | Remove dnsmasq config files |
| 8 | Remove init.d script |
| 9 | Remove NDM hooks |
| 10 | Remove netshunt config (**groups are preserved**) |

After uninstall:

```
netshunt removed. Groups preserved in /opt/etc/netshunt/groups.yaml
Next steps:
  opkg remove netshunt dnsmasq-full dnscrypt-proxy2
```

## What's Preserved

- **Groups file** (`/opt/etc/netshunt/groups.yaml`) — kept so you can reinstall without losing your domain lists
- **System packages** — dnsmasq, dnscrypt-proxy, ipset, etc. are not removed (you may need them for other purposes)

## Full Cleanup

To remove everything including packages:

```sh
# Uninstall netshunt
netshunt uninstall

# Remove the groups file
rm -f /opt/etc/netshunt/groups.yaml
rmdir /opt/etc/netshunt 2>/dev/null

# Remove the binary
rm -f /opt/bin/netshunt

# Optionally remove system packages
opkg remove netshunt dnsmasq-full dnscrypt-proxy2
```

## Reinstalling

After uninstall, you can reinstall by running `netshunt setup` again. If the groups file was preserved, your domain lists will be automatically loaded.
