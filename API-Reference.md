The daemon serves an HTTP API on the configured listen address (default `:8080`). The API is primarily used by the HTMX-based web UI, but can be called directly for scripting and automation.

## Endpoints

### Pages

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Dashboard page |
| `GET` | `/dashboard-content` | Dashboard content partial (HTMX) |
| `GET` | `/shunts` | Shunts management page |
| `GET` | `/shunts/{name}` | Shunt detail page |
| `GET` | `/settings` | Settings page |
| `GET` | `/diagnostics` | Diagnostics page |

### Shunt Mutations

| Method | Path | Description |
|---|---|---|
| `POST` | `/shunts` | Create a new shunt |
| `DELETE` | `/shunts/{name}` | Delete a shunt |
| `PUT` | `/shunts/{name}/enable` | Enable a shunt |
| `PUT` | `/shunts/{name}/disable` | Disable a shunt |

### Entry Mutations

| Method | Path | Description |
|---|---|---|
| `POST` | `/shunts/{name}/entries` | Add an entry (form field: `value`) |
| `DELETE` | `/shunts/{name}/entries/{value}` | Delete an entry |
| `POST` | `/shunts/{name}/entries/bulk` | Bulk add entries (form field: `values`, newline-separated) |

### Import/Export

| Method | Path | Description |
|---|---|---|
| `POST` | `/shunts/import` | Import shunts from YAML (form field: `body`) |
| `GET` | `/shunts/export` | Export all shunts as YAML |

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
{"showToast": {"message": "Shunt not found", "type": "error"}}
```

## CLI-Daemon Communication

When the daemon is running, CLI commands like `add`, `del`, and `shunt import` communicate with the daemon via these API endpoints. This ensures atomic writes and immediate reconciliation.

## Examples

```sh
# Add an entry via curl
curl -X POST http://localhost:8080/shunts/Default/entries \
  -d "value=example.com"

# Trigger reconciliation
curl -X POST http://localhost:8080/actions/reconcile

# Check readiness
curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/ready

# Export shunts
curl -s http://localhost:8080/shunts/export
```
