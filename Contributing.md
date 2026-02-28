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
