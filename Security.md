# Security

Scriptomatic is built with security as a top priority. This page describes the protections in place.

---

## Capability Checks

Only users with the `manage_options` capability (Administrators) can:

- Access any Scriptomatic admin page
- Save scripts, URLs, or file content
- Access the REST API
- Run WP-CLI commands

Non-admin users are rejected with `wp_die()` on page load and `WP_Error` from the REST API.

---

## Nonce Verification

Every form submission carries **two** nonces:

1. The **WordPress Settings API nonce** (`_wpnonce`)
2. A **secondary location-specific nonce** (`SCRIPTOMATIC_HEAD_NONCE` / `SCRIPTOMATIC_FOOTER_NONCE`)

Both are verified on every save. AJAX rollback and file operations use their own dedicated nonces.

---

## Input Validation

All script content passes through a central validation pipeline:

| Check | Detail |
|---|---|
| UTF-8 validity | Content must be valid UTF-8 |
| Control characters | Disallowed control characters are rejected |
| Maximum length | Inline scripts: 100 KB. JS file uploads: server `upload_max_filesize` |
| PHP tag detection | `<?php` and `?>` tags are rejected |
| Dangerous HTML tags | `<iframe>`, `<object>`, `<embed>`, `<link>`, `<style>`, `<meta>` trigger a warning |
| `<script>` stripping | `<script>` and `</script>` tags are automatically stripped (prevents double-wrapping) |

---

## REST API Access Controls _(Pro)_

See [REST API Reference → Access Controls](REST-API-Reference#access-controls) for full details.

Three independent controls in **Preferences**:

- **Enable / Disable** — `503 rest_api_disabled` when off
- **IP Allowlist** — `403 rest_ip_forbidden` for unlisted IPv4/IPv6/CIDR
- **Allowed Users** — `403 rest_user_forbidden` for unlisted administrators

All REST endpoints are `POST`-only. Authentication exclusively via WordPress Application Passwords.

---

## JS File Upload Validation

All upload paths (admin UI, REST API, WP-CLI) run through the same central validator:

- Extension must be `.js`
- MIME type validated via `finfo_open()` / `mime_content_type()` fallback
- File size checked against `wp_max_upload_size()`
- Must be a genuine HTTP file upload (`is_uploaded_file()`) — CLI callers use a synthetic flag to bypass this check safely
- All uploads are recorded in the Activity Log

---

## SQL Injection Prevention

All queries against the custom `{prefix}scriptomatic_log` and `{prefix}scriptomatic_prefs_log` tables use `$wpdb->prepare()` with typed placeholders (`%i`, `%d`, `%s`). No raw SQL from user input is ever concatenated into a query.

---

## Output Escaping

All content displayed in the WordPress admin interface is escaped with the appropriate WordPress escaping function (`esc_html()`, `esc_attr()`, `esc_url()`, `wp_kses_post()`) before output.

---

## Activity Log & Auditability

Every change — regardless of channel (Dashboard, REST API, WP-CLI) — is recorded in the Activity Log with a **Via** column. See [Activity Log & Rollback](Activity-Log-and-Rollback) for full details.

> IP addresses are intentionally not logged (privacy decision).

---

## Reporting a Vulnerability

Please report security vulnerabilities privately via:

- **Email:** See [SECURITY.md](https://github.com/richardkentgates/scriptomatic/blob/main/SECURITY.md)
- **GitHub:** [Security Advisories](https://github.com/richardkentgates/scriptomatic/security/advisories)

Do not open a public GitHub issue for security vulnerabilities.

← [Home](Home)
