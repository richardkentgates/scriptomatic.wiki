# WP-CLI Reference _(Pro)_

> **Pro feature.** WP-CLI commands require an active Scriptomatic Pro licence. A 3-day free trial is available — visit **Scriptomatic → Account**.

All commands are in the `wp scriptomatic` group. Write commands share the same service layer as the REST API and admin UI — identical validation and activity logging apply.

**Preferences management** (`prefs get`, `prefs set`, `prefs history`) is available via WP-CLI and Dashboard only — intentionally absent from the REST API.

---

## Subcommand Summary

| Command | Synopsis | Description |
|---|---|---|
| `script get` | `--location=<head\|footer>` | Print current inline script |
| `script set` | `--location=<head\|footer> [--content=<js>] [--file=<path>] [--conditions=<json>]` | Save inline script |
| `script rollback` | `--location=<head\|footer> --id=<id>` | Restore script snapshot |
| `history` | `--location=<head\|footer> [--format=<format>]` | List inline script history |
| `urls get` | `--location=<head\|footer> [--format=<format>]` | Print external URL list |
| `urls set` | `--location=<head\|footer> (--urls=<json> \| --file=<path>)` | Replace URL list |
| `urls rollback` | `--location=<head\|footer> --id=<id>` | Restore URL snapshot |
| `urls history` | `--location=<head\|footer> [--format=<format>]` | List URL history |
| `files list` | `[--format=<format>]` | List all managed JS files |
| `files get` | `--id=<file-id> [--format=<table\|json>]` | Print file content + metadata |
| `files set` | `--label=<label> (--content=<js> \| --file=<path>) [--id=<id>] [--filename=<fn>] [--location=<head\|footer>] [--conditions=<json>]` | Create or update a file |
| `files upload` | `--path=<local-path> [--label=<label>] [--id=<id>] [--location=<head\|footer>] [--conditions=<json>]` | Upload a `.js` file |
| `files delete` | `--id=<file-id> [--yes]` | Delete a managed JS file |
| `log list` | `[--location=<head\|footer\|file\|all>] [--limit=<n>] [--format=<format>]` | Print activity log entries |
| `prefs get` | `[--format=<table\|json\|csv\|yaml>]` | Display all current preferences |
| `prefs set` | `--key=<key> --value=<value>` | Set one preference value |
| `prefs history` | `[--format=<table\|json\|csv\|yaml\|count>]` | List preferences change history |

`--format` defaults to `table`. Accepts `table`, `json`, `csv`, `yaml`, `count`.

---

## Inline Script

```bash
# Get current inline script
wp scriptomatic script get --location=head
wp scriptomatic script get --location=footer

# Save inline script from a string
wp scriptomatic script set --location=head --content="console.log('hello');"

# Save inline script from a file
wp scriptomatic script set --location=footer --file=/path/to/script.js

# Save with load conditions
wp scriptomatic script set --location=head \
  --content="console.log('front');" \
  --conditions='{"logic":"and","rules":[{"type":"front_page","values":[]}]}'

# Rollback to a snapshot (get --id from `wp scriptomatic history`)
wp scriptomatic script rollback --location=head --id=42

# List history
wp scriptomatic history --location=head
wp scriptomatic history --location=footer --format=json
```

---

## External URLs

```bash
# Get current URL list
wp scriptomatic urls get --location=head
wp scriptomatic urls get --location=footer --format=json

# Replace URL list from a JSON string
wp scriptomatic urls set --location=head \
  --urls='[{"url":"https://example.com/a.js","conditions":{"logic":"and","rules":[]}}]'

# Replace URL list from a file
wp scriptomatic urls set --location=footer --file=/tmp/urls.json

# Rollback URL list to a snapshot
wp scriptomatic urls rollback --location=head --id=42

# List URL history
wp scriptomatic urls history --location=head
wp scriptomatic urls history --location=footer --format=json
```

---

## Managed JS Files

```bash
# List all files
wp scriptomatic files list
wp scriptomatic files list --format=json

# Get file content + metadata
wp scriptomatic files get --id=my-tracker

# Create a new file
wp scriptomatic files set --label="My Tracker" --content="console.log(1);" --location=head

# Update an existing file
wp scriptomatic files set --id=my-tracker --label="My Tracker" --file=/path/to/script.js

# Upload a local file
wp scriptomatic files upload --path=/tmp/analytics.js --label="Analytics" --location=head

# Upload and replace an existing file
wp scriptomatic files upload --path=/tmp/updated.js --id=my-tracker

# Delete a file (with confirmation prompt suppressed)
wp scriptomatic files delete --id=my-tracker --yes
```

---

## Activity Log

```bash
# List all activity log entries (all locations)
wp scriptomatic log list

# Filter by location
wp scriptomatic log list --location=head
wp scriptomatic log list --location=footer
wp scriptomatic log list --location=file
wp scriptomatic log list --location=all

# Limit and format
wp scriptomatic log list --limit=20 --format=json
```

---

## Preferences

> Preferences management is available from the Dashboard and WP-CLI only — intentionally absent from the REST API.

```bash
# View all preferences
wp scriptomatic prefs get
wp scriptomatic prefs get --format=json

# Set preferences
wp scriptomatic prefs set --key=max_log_entries --value=500
wp scriptomatic prefs set --key=keep_data_on_uninstall --value=true
wp scriptomatic prefs set --key=save_confirm_enabled --value=false
wp scriptomatic prefs set --key=api_enabled --value=true           # Pro
wp scriptomatic prefs set --key=api_allowed_ips --value="203.0.113.0/24,192.0.2.1"  # Pro
wp scriptomatic prefs set --key=api_allowed_users --value="admin,editor2"            # Pro

# View preferences change history
wp scriptomatic prefs history
wp scriptomatic prefs history --format=json
```

### Valid keys for `prefs set`

| Key | Type | Notes |
|---|---|---|
| `max_log_entries` | integer 3–1,000 | Maximum number of activity log entries to retain |
| `keep_data_on_uninstall` | bool | Preserve all plugin data when uninstalling |
| `save_confirm_enabled` | bool | Show a confirmation dialog before saving changes |
| `api_enabled` | bool | Enable or disable the REST API site-wide _(Pro)_ |
| `api_allowed_ips` | string | Newline- or comma-separated IPv4/IPv6/CIDR ranges _(Pro)_ |
| `api_allowed_users` | string | Comma-separated administrator logins or user IDs _(Pro)_ |

---

## Common Flags

- `--conditions` — JSON string: `'{"logic":"and","rules":[{"type":"front_page","values":[]}]}'`
- `--id` — DB row primary key of a snapshot; obtain from history commands
- `--format` — defaults to `table`; also accepts `json`, `csv`, `yaml`, `count`
- `--yes` — skip confirmation prompts (e.g., for `files delete`)

← [Home](Home)
