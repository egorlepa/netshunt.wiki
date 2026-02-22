# Installation

## IPK Package (Recommended)

Download the latest `.ipk` from [GitHub Releases](https://github.com/egorlepa/netshunt/releases) and install via opkg:

```sh
# Copy the IPK to your router
scp netshunt_0.0.6_aarch64.ipk root@<router-ip>:/tmp/

# SSH into the router and install
ssh root@<router-ip>
opkg install /tmp/netshunt_0.0.6_aarch64.ipk
```

The package installs:

| Path | Description |
|---|---|
| `/opt/bin/netshunt` | Main binary |
| `/opt/etc/netshunt/ndm/` | NDM hook scripts (installed to `/opt/etc/ndm/` by postinst) |
| `/opt/etc/netshunt/init.d/S96netshunt` | Init script template |

Verify the installation:

```sh
netshunt version
```

## Manual Installation

If you prefer to build from source, see [Contributing](Contributing).

After building, copy the binary:

```sh
scp dist/netshunt_aarch64 root@<router-ip>:/opt/bin/netshunt
ssh root@<router-ip> chmod +x /opt/bin/netshunt
```

## What's Next

After installation, run the [Setup](Setup) wizard to configure netshunt.
