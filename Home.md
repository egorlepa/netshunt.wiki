Selective traffic routing through a transparent proxy for Keenetic routers. See the [README](https://github.com/egorlepa/netshunt) for a project overview.

## Getting Started

- [Prerequisites](Prerequisites) — router requirements, proxy setup
- [Installation](Installation) — IPK install, manual install
- [Setup](Setup) — interactive setup wizard walkthrough
- [Quick Start](Quick-Start) — add your first domains and verify

## User Guide

- [Web UI](Web-UI) — dashboard, shunts, settings, diagnostics
- [Managing Shunts](Managing-Shunts) — create, import/export, bulk add
- [DNS Configuration](DNS-Configuration) — dnsmasq, dnscrypt-proxy, cache
- [Proxy Setup](Proxy-Setup) — transparent proxy configuration

## Reference

- [CLI Reference](CLI-Reference) — all commands, flags, examples
- [Configuration](Configuration) — config.yaml and shunts.yaml schema
- [API Reference](API-Reference) — HTTP endpoints for programmatic control
- [NDM Hooks](NDM-Hooks) — Keenetic hook scripts

## Architecture

- [Overview](Architecture) — system design and components
- [Traffic Flow](Traffic-Flow) — DNS → ipset → iptables → proxy pipeline
- [Reconciler](Reconciler) — state machine internals

## Troubleshooting

- [Common Issues](Troubleshooting) — FAQ and fixes
- [Diagnostics](Diagnostics) — health checks and debug commands
- [Uninstall](Uninstall) — clean removal

## Development

- [Contributing](Contributing) — building from source, testing, packaging
