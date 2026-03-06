# Troubleshooting

---

## Script Not Appearing in Page Source

**Check these in order:**

1. Verify you clicked **Save Head Scripts** (or **Save Footer Scripts**) after entering your code
2. Clear your WordPress cache and browser cache
3. View page source (`Ctrl+U`) to check if the script tag is present in the expected location (`<head>` or before `</body>`)
4. Check **Load Conditions** _(Pro)_ — if set to anything other than "All pages", the script is intentionally suppressed on non-matching pages. On free installations, scripts always load on all pages
5. Check that your theme calls `wp_head()` in `<head>` and `wp_footer()` before `</body>`
6. Try disabling other plugins temporarily to check for conflicts

---

## JavaScript Errors in the Browser Console

1. Open browser DevTools (`F12`) and check the **Console** tab for specific error messages
2. Validate your JavaScript syntax (copy into a linter or the browser console)
3. Check the **Network** tab to ensure external resources are loading
4. Test with a simple `console.log('test')` first to verify injection is working
5. Check for conflicts with other scripts on the page

---

## Cannot Save / Changes Not Taking Effect

1. Verify you have **Administrator** privileges
2. Check if the inline script exceeds the **100 KB** maximum length. For JS files, the limit is set by the server's PHP configuration — the current limit is shown beneath the editor
3. Remove any HTML tags — only JavaScript is accepted
4. Check your browser console for JavaScript errors that might be preventing form submission
5. Try a different browser to rule out extension interference

---

## Restore Button Not Working

- The **Restore** button is disabled on the **most recent entry** of each dataset — it already reflects the live state
- The **Restore** button is also disabled on restore-type log entries themselves
- If the AJAX call fails, check your browser console for errors and verify nonces haven't expired (navigate away and back)

---

## File Upload Errors

| Error | Solution |
|---|---|
| "Only .js files accepted" | The file must have a `.js` extension and a JavaScript MIME type. Rename the file or select the correct one |
| "File too large" | The upload limit is set by your server's PHP configuration (`upload_max_filesize`), not this plugin. The current limit is shown beneath the upload field |
| "Upload failed / write failed" | Check that `wp-content/uploads/scriptomatic/` exists and is writable by the web server |
| "No file received" | Ensure you selected a file before clicking Upload |

---

## REST API Returns 4xx or 5xx

| Code | Cause | Fix |
|---|---|---|
| `404` | Pro licence not active — the `scriptomatic/v1` namespace is not registered on free installs | Activate a Pro licence |
| `503 rest_api_disabled` | **API Enable / Disable** is unchecked in Preferences | Re-enable it: **Scriptomatic → Preferences → REST API** |
| `403 rest_user_forbidden` | **API Allowed Users** list is populated and your account is not on it | Add your account or clear the list |
| `403 rest_ip_forbidden` | **API Allowed IPs** list is populated and your IP is not on it | Add your IP or clear the list |
| `403 rest_forbidden` | The authenticated user does not have `manage_options` | Use an Administrator account |
| `401` | Invalid Application Password or no `Authorization` header | Verify credentials |

---

## WP-CLI: Command Not Found

- Confirm the Pro licence is active
- Check that `WP_CLI` constant is defined — Scriptomatic loads the CLI class only when `WP_CLI` is defined
- Run `wp plugin list` to confirm the plugin is active

---

## Notifications Not Being Received

- Verify WordPress can send email at all: try **WP Mail SMTP** or similar diagnostic plugin
- Check the spam/junk folder
- If you are not the site admin, confirm the **Scriptomatic Notifications** checkbox is checked on your profile page (**Users → Your Profile**)
- The site admin address is taken from **Settings → General → Administration Email Address** — verify it is correct

---

## Getting Help

- **In-plugin Help tab:** click the **Help** button (top-right of any Scriptomatic admin page)
- **GitHub Issues:** [https://github.com/richardkentgates/scriptomatic/issues](https://github.com/richardkentgates/scriptomatic/issues)
- **Plugin website:** [https://scriptomatic.richardkentgates.com](https://scriptomatic.richardkentgates.com)

← [Home](Home)
