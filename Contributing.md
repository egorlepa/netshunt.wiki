## Prerequisites

- **Go** 1.25 or later
- **Mage** — Go build tool ([magefile.org](https://magefile.org))
- **templ** — template code generation ([templ.guide](https://templ.guide))
- **golangci-lint** — linter (optional, for `mage lint`)

## Building

### For Your Machine

```sh
mage build
```

Outputs: `dist/netshunt`

### Cross-Compile for Router (aarch64)

```sh
mage buildRouter
```

Outputs: `dist/netshunt_aarch64`

### Build IPK Package

```sh
mage package
```

Outputs: `dist/netshunt_<version>_aarch64.ipk`

This runs `buildRouter` first, then packages the binary with NDM hooks, init script, and package metadata into an installable IPK.

## Mage Targets

| Target | Description |
|---|---|
| `mage build` | Build for host platform |
| `mage buildRouter` | Cross-compile for linux/arm64 (aarch64) |
| `mage package` | Build + create IPK package |
| `mage test` | Run all tests (`go test ./...`) |
| `mage lint` | Run golangci-lint |
| `mage clean` | Remove `dist/` directory |

All build targets run `go generate` first to regenerate templ templates.

## Code Generation

The web UI uses [templ](https://templ.guide) for server-side templates. Template files are `.templ` files in `internal/web/templates/`. Run code generation with:

```sh
go generate ./...
```

Or let `mage build` handle it automatically.

## Testing

```sh
mage test
```

Tests are in:
- `internal/shunt/store_test.go` — shunt store operations
- `internal/dns/matcher_test.go` — domain matcher
- `internal/dns/tracker_test.go` — domain-to-IP tracker
- `internal/geosite/geosite_test.go` — geosite database parsing

## Deploying to Router

```sh
# Build for the router
mage buildRouter

# Copy to router
scp dist/netshunt_aarch64 root@<router-ip>:/opt/bin/netshunt

# Or build and install the full package
mage package
scp dist/netshunt_<version>_aarch64.ipk root@<router-ip>:/tmp/
ssh root@<router-ip> opkg install /tmp/netshunt_<version>_aarch64.ipk
```

## IPK Package Structure

The IPK is a tar.gz containing:

```
debian-binary          # Package format version (2.0)
control.tar.gz         # Package metadata
  control              # Name, version, architecture, dependencies, size
  postinst             # Post-install script (install hooks)
  prerm                # Pre-remove script (stop daemon)
  postrm               # Post-remove script (cleanup)
  conffiles            # Protected config files
data.tar.gz            # File tree
  opt/bin/netshunt                                      # Binary
  opt/etc/netshunt/ndm/fs.d/100-ipset                  # NDM hooks
  opt/etc/netshunt/ndm/netfilter.d/100-proxy-redirect
  opt/etc/netshunt/ndm/ifstatechanged.d/100-ifstate
  opt/etc/netshunt/ndm/wan.d/internet-up
  opt/etc/netshunt/init.d/S96netshunt                   # Init script
```

## Project Layout

See [Architecture](Architecture) for a complete source tree description.

Key directories:

| Directory | Purpose |
|---|---|
| `cmd/netshunt/` | Binary entry point |
| `internal/cli/` | CLI commands |
| `internal/config/` | Configuration types and load/save |
| `internal/daemon/` | Daemon and reconciler |
| `internal/shunt/` | Shunt/entry types and storage |
| `internal/routing/` | iptables routing mode |
| `internal/netfilter/` | ipset and iptables wrappers |
| `internal/dns/` | DNS forwarder, matcher, tracker, dnscrypt integration |
| `internal/web/` | Web server, handlers, templates |
| `internal/deploy/` | Setup and deployment logic |
| `internal/healthcheck/` | Diagnostic checks |
| `internal/platform/` | Path constants, exec helpers, logging |
| `internal/service/` | Service management |
| `internal/router/` | Keenetic RCI API client |
| `scripts/` | NDM hooks and init script |
| `packaging/ipk/` | IPK package metadata |
