# Activity Log & Rollback

Every save, rollback, URL change, file event, and restore is automatically recorded in the **Activity Log** — a persistent table embedded at the bottom of each admin page.

---

## What Gets Logged

| Action | Description |
|---|---|
| `save` | Inline script content (and/or conditions) saved |
| `rollback` | Inline script restored from a snapshot |
| `url_save` | External URL list saved |
| `url_rollback` | External URL list restored from a snapshot |
| `url_added` | A single URL was added |
| `url_removed` | A single URL was removed |
| `conditions_save` | Load conditions changed independently |
| `conditions_restored` | Load conditions restored from a snapshot |
| `url_list_restored` | URL list restored |
| `file_save` | A managed JS file was created or updated |
| `file_rollback` | A managed JS file was restored |
| `file_delete` | A managed JS file was deleted |

Each entry captures: **timestamp**, **username**, **action**, **Via** (Dashboard / API / CLI), and a human-readable summary of what changed.

> **Note:** IP addresses are intentionally not logged (privacy decision).

---

## Separate Independent Histories

Inline script changes and external URL list changes are written as **separate entries**:

- Each has its own **View** and **Restore** buttons
- Restoring the inline script never touches the URL list, and vice versa
- JS file events appear in the JS Files page log and the all-files log panel

---

## Via Column

Every log entry includes a **Via** column showing the originating channel:

| Value | Meaning |
|---|---|
| `Dashboard` | Change made from the WordPress admin UI |
| `API` | Change made via the REST API |
| `CLI` | Change made via WP-CLI |

---

## Viewing a Snapshot

Click **View** on any log entry to open a lightbox showing the full saved state — script content, URL list, or file contents — before deciding whether to restore it.

---

## Restoring a Snapshot

Click **Restore** on any log entry to instantly roll back that dataset via AJAX — no page reload needed and no further Save required.

- The **Restore** button is disabled on the most recent entry of each dataset (it already reflects the live state)
- The **Restore** button is also disabled on restore-type entries themselves
- For inline script entries, Restore writes back both the script content and load conditions
- For URL entries, Restore writes back the external URLs as they were
- For JS file entries, Restore writes the snapshot directly to disk

---

## Log Limit

The log retains the most recent N entries per site (configurable in **Preferences**):

- **Default:** 200 entries
- **Range:** 3–1,000
- When the limit is reduced, oldest entries are pruned immediately

---

## Preferences Action History

The **Preferences** page has its own audit trail at the bottom — the **Preferences Action History** — showing the last 100 entries, paginated 20/page with AJAX navigation. This log is read-only (no Restore button), as preferences changes are not reversible via snapshot.

Columns: **Date/Time**, **User**, **Via**, **Changes**.

---

## WP-CLI

```bash
# List activity log for all locations
wp scriptomatic log list

# Filter by location
wp scriptomatic log list --location=head
wp scriptomatic log list --location=footer
wp scriptomatic log list --location=file

# Limit entries
wp scriptomatic log list --limit=50 --format=json
```

← [Home](Home)
