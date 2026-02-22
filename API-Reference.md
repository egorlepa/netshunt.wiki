# API Reference

The daemon serves an HTTP API on the configured listen address (default `:8080`). The API is primarily used by the HTMX-based web UI, but can be called directly for scripting and automation.

## Endpoints

### Pages

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Dashboard page |
| `GET` | `/dashboard-content` | Dashboard content partial (HTMX) |
| `GET` | `/groups` | Groups management page |
| `GET` | `/groups/{name}` | Group detail page |
| `GET` | `/settings` | Settings page |
| `GET` | `/diagnostics` | Diagnostics page |

### Group Mutations

| Method | Path | Description |
|---|---|---|
| `POST` | `/groups` | Create a new group |
| `DELETE` | `/groups/{name}` | Delete a group |
| `PUT` | `/groups/{name}/enable` | Enable a group |
| `PUT` | `/groups/{name}/disable` | Disable a group |

### Entry Mutations

| Method | Path | Description |
|---|---|---|
| `POST` | `/groups/{name}/entries` | Add an entry (form field: `value`) |
| `DELETE` | `/groups/{name}/entries/{value}` | Delete an entry |
| `POST` | `/groups/{name}/entries/bulk` | Bulk add entries (form field: `values`, newline-separated) |

### Import/Export

| Method | Path | Description |
|---|---|---|
| `POST` | `/groups/import` | Import groups from YAML (form field: `body`) |
| `GET` | `/groups/export` | Export all groups as YAML |

### Settings

| Method | Path | Description |
|---|---|---|
| `PUT` | `/settings` | Update settings (form-encoded fields matching config) |

### Actions

| Method | Path | Description |
|---|---|---|
| `POST` | `/actions/reconcile` | Trigger full state reconciliation |
| `POST` | `/actions/restart` | Restart all services |

### Diagnostics

| Method | Path | Description |
|---|---|---|
| `GET` | `/diagnostics/run` | Run health checks (returns HTML partial) |
| `POST` | `/diagnostics/probe` | Probe a domain (form field: `domain`) |

### Health

| Method | Path | Description |
|---|---|---|
| `GET` | `/ready` | Readiness probe. Returns `200 OK` when daemon is ready, `503` during startup. |

### Static Files

| Method | Path | Description |
|---|---|---|
| `GET` | `/static/*` | CSS, JavaScript, and other static assets |

## Response Format

Most mutation endpoints return HTMX-compatible responses:

- **Success**: HTML partial for HTMX to swap into the page, plus `HX-Trigger` header with a toast notification
- **Error**: `HX-Retarget: none` header to prevent DOM replacement, plus `HX-Trigger` header with an error toast

### Toast Notifications

Successful mutations trigger a toast via the `HX-Trigger` header:

```json
{"showToast": {"message": "Entry added", "type": "success"}}
```

Errors:

```json
{"showToast": {"message": "Group not found", "type": "error"}}
```

## CLI-Daemon Communication

When the daemon is running, CLI commands like `add`, `del`, and `group import` communicate with the daemon via these API endpoints. This ensures atomic writes and immediate reconciliation.

## Examples

```sh
# Add an entry via curl
curl -X POST http://localhost:8080/groups/Default/entries \
  -d "value=example.com"

# Trigger reconciliation
curl -X POST http://localhost:8080/actions/reconcile

# Check readiness
curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/ready

# Export groups
curl -s http://localhost:8080/groups/export
```
