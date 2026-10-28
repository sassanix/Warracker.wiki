# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/wrench.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/wrench.svg" width="24" alt="wrench icon"></picture> Troubleshooting

Start with the logs — most problems show up there:

```bash
docker compose logs warracker
docker compose logs warrackerdb
docker compose ps
```

## The app container won't start

- Check that the database container is healthy first: `docker compose ps` should show `warrackerdb` as healthy. The app waits for the database (up to 30 attempts) and exits if it never becomes ready.
- Check that the database settings match between the two services: `DB_HOST`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD` in the app must match the `POSTGRES_*` values of the database container. See [Configuration](Configuration).
- Look for `Running database migrations...` in the app log. If migrations fail, the app cannot start — check the error lines above it, which usually point at the database connection.

## I can't log in / OIDC login loops

- For local accounts, check the password and that the account is active (an admin can check this in User Management).
- For OIDC, check the provider settings one by one: issuer URL, client ID, and client secret. The redirect URI you register at your provider must be your public URL plus `/oidc/callback` (for example, `https://warracker.example.com/oidc/callback`).
- `FRONTEND_URL` and `APP_BASE_URL` must match your public URL, or redirects and email links break. See [Configuration](Configuration) and [Reverse Proxy](Reverse-Proxy).
- The "skip login screen" option only works together with OIDC-only mode. If you enabled one without the other, nothing happens — that combination is by design.
- If you locked yourself out of OIDC-only mode, set `OIDC_ONLY_MODE=false` in your `.env`, recreate the container, and log in with a local account.

## I forgot my password and email isn't set up

Password reset needs working SMTP. If you never configured email, there is no self-service recovery and an admin cannot reset your password from the panel. Prevention is the fix: keep a second admin account, and configure SMTP (see [Configuration](Configuration) and [Security](Security)).

## Notifications aren't arriving

Work through this list in order:

1. Is the notification channel enabled? Email needs SMTP settings; Apprise needs `APPRISE_ENABLED` and at least one URL.
2. Is the warranty's expiry within one of your thresholds? Email uses your per-user "Expiring Soon Days"; Apprise uses the site-wide Notification Days.
3. Is the scheduled time right? Check the notification time and timezone in Settings — a wrong timezone looks exactly like "notifications never arrive".
4. Have you already been notified for this threshold? Notifications are sent once per threshold per warranty per channel, so a second alert for the same threshold will not come.
5. Use the test buttons: "Send Warranty Notifications" (email) and "Test URL" (Apprise) in Settings, and check the spam folder.
6. Check the logs for delivery errors.

See [Notifications](Notifications) for the full rules.

## Paperless-ngx browse is empty or the connection fails

- Use the admin test buttons in Settings: Test Connection, Debug Config, and Test Upload. They tell you whether the URL and token work at all.
- The Paperless URL must be reachable *from inside the Warracker container*. If both run in Docker, use the Paperless container/service name (for example, `http://paperless:8000`), not `localhost` — `localhost` inside the Warracker container means Warracker itself.
- Non-admin users only see Paperless documents they own or that are linked to their own warranties. An empty browser for a regular user is often correct behavior, not a connection failure. See [Paperless-ngx](Paperless-ngx).

## Uploads fail

- Check the file type: product photos accept PNG, JPG, and WebP; invoices and manuals accept PDF, PNG, JPG, and JPEG; other files accept ZIP and RAR.
- Check the size: the default limit is 16 MB in the compose file (32 MB in the code default). A `413` error means the file is over the limit. Raise `MAX_UPLOAD_MB` *and* `NGINX_MAX_BODY_SIZE_VALUE` together — the nginx value must match or exceed the app value. See [Configuration](Configuration).
- Check that the uploads volume is writable and not full.

## The page looks old after an update

Static files are cached for up to a year, so your browser may show the previous version after an update. Hard-refresh: Ctrl+Shift+R (Windows/Linux) or Cmd+Shift+R (macOS). If that does not fix it, clear the site's cached files and reload.

## The Scope (Personal/Global) switch is missing

The switch only appears when an admin has enabled Global View in Settings. If it is off, every user sees only their own warranties. See [Authentication](Authentication).

## CSV import fails

- Every row needs a product name and a purchase date in `YYYY-MM-DD` format, plus either a warranty duration or the lifetime flag.
- A single field larger than 128 KB is rejected, and the whole import reports the error — check the row the log points at.
- Re-importing the same file creates duplicates unless you delete the old warranties first; import does not merge. See the [User Guide](User-Guide) CSV section.

## I can see another user's warranties

That is the global view, and it is intentional for family/team instances: when Global View is on, every user can see every warranty, including downloading invoices, manuals, and photos. Claim documents and "other documents" are never shared through the global view — they stay owner/admin-only. If you did not intend this, turn Global View off in Settings, or switch it to "Admin Only". See [Authentication](Authentication).

## Still stuck?

Open an issue on [GitHub](https://github.com/sassanix/Warracker/issues) with your version, install method, steps to reproduce, and the relevant log lines — see [FAQ](FAQ).
