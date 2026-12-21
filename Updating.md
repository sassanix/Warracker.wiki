# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/sync-alt.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/sync-alt.svg" width="24" alt="sync-alt icon"></picture> Updating

## Contents

- [Before you update](#before-you-update)
- [Version 1.1.0 notes](#version-110-notes)
- [Version 1.0.8 notes](#version-108-notes)
- [Version 1.0.7 notes](#version-107-notes)
- [Docker Compose](#docker-compose)
- [Choosing a version](#choosing-a-version)
- [Unraid](#unraid)
- [Automatic updates](#automatic-updates)
- [Rolling back](#rolling-back)

## Before you update

1. **Back up.** See [Backup and Restore](Backup-and-Restore) — a database dump plus the uploads folder. Updates are tested, but a backup is the only way back.
2. **Read the release notes** for the version you are moving to, especially for breaking changes. Releases live on [GitHub](https://github.com/sassanix/Warracker/releases), and the [changelog](https://github.com/sassanix/Warracker/blob/main/CHANGELOG.md) lists every change.

## Version 1.1.0 notes

- **Back up first.** Three migrations run automatically on startup
  (060, 061, and 062). The container applies them for you; a backup
  is still the only way back.
- **Paperless strict ownership turns on at upgrade.** Migration 060
  enables **Restrict Pre-Existing Documents to Admins** once,
  including on installs where it was deliberately off. If you run a
  trusted shared Paperless instance and want the old behavior, turn
  it off again in Settings after updating. Documents uploaded
  through Warracker and already-owned documents are unaffected.
- **Global view is read-only for non-owners, enforced everywhere.**
  Non-owners can no longer add team notes or see claim records on
  other users' warranties. Reading warranties and team notes under
  Global view still works.
- **OIDC email changes need verification.** A returning SSO login
  only updates the account email when the provider marks it
  verified and no other account uses that address. Unverified
  changes are ignored and the stored email is kept.
- **Sessions and password checks are stricter.** Tokens without the
  full claim set are rejected, and password verification,
  registration, and password reset are rate limited. Expect to sign
  in again after updating.
- **The Docker image is larger.** It now bundles Tesseract, Poppler,
  and all 21 OCR language packs for invoice scanning. Non-Docker
  installs need Tesseract and Poppler installed to use scanning;
  without them the scan buttons hide. See
  [Configuration](Configuration#invoice-ocr) for `OCR_LANGUAGES`.
- **SSO and password resets work on non-UTC databases.** Auth
  timestamps are timezone aware from this release, so PostgreSQL
  sessions outside UTC no longer break SSO login codes or password
  resets.

## Version 1.0.8 notes

- **Two migrations run automatically.** Version 1.0.8 adds tables for team note entries and warranty expiry history. Back up first, then update normally; the container runs pending migrations on startup.
- **Product photo fetching no longer follows environment proxy settings.** Photo-by-URL fetches connect directly to the validated address so a proxy cannot resolve the hostname itself. Installs that relied on an environment proxy for outbound photo fetches will fetch directly instead.
- **Paperless-ngx 3.x uploads and duplicate notifications are fixed.** No settings change is needed for either fix.
- **API tokens must use the Authorization header.** Query-string and form-field JWT fallbacks are rejected. The web UI already uses the header; scripts or integrations that put tokens in URLs must switch.
- **Local account self-deletion asks for the current password.** Passwordless OIDC accounts are unaffected.
- **Proxy header trust is stricter by default.** Deployments behind a public-address proxy should set `TRUST_PROXY_HEADERS=true` or `GUNICORN_FORWARDED_ALLOW_IPS` as appropriate.
- **OIDC redirect URIs follow the configured public URL.** If your OIDC provider registered an `http://<your-domain>/api/oidc/callback` redirect URI while `FRONTEND_URL` or `APP_BASE_URL` uses `https://`, update the provider's Authorized Redirect URI to `https://<your-domain>/api/oidc/callback` to avoid `redirect_uri_mismatch`.
- **Paperless strict ownership is opt-in.** The new **Restrict Pre-Existing Documents to Admins** toggle is off by default.

## Version 1.0.7 notes

- **Database credentials are now required.** Before pulling 1.0.7, set `DB_USER` and `DB_PASSWORD` in `.env` (or a `DATABASE_URL` with a username and password). The admin pair is optional: omit both and no admin role is created. Installs that relied on the built-in defaults will not start until the values are set.
- **Password reset links issued before the upgrade stop working.** Request a fresh link after upgrading.
- **One failed SSO sign-in after the upgrade is expected for some users.** A stale cached redirect page fails once, then sign-in works.
- **CSV imports that relied on flexible numeric dates need their dates rewritten.** Only ISO and named-month dates are accepted now.

## Docker Compose

From the directory containing your compose file:

```bash
docker compose pull
docker compose up -d
```

That is the whole update. On startup the container waits for the database and runs any pending migrations automatically, so the database is brought up to date for you. Watch the log to confirm:

```bash
docker compose logs -f warracker
```

Look for `Running database migrations...` followed by normal startup lines. Then open the app and check the version on the About page.

If the page still looks like the old version, hard-refresh: Ctrl+Shift+R (Windows/Linux) or Cmd+Shift+R (macOS). Static files are cached for up to a year, so a stale-looking page after an update is almost always the browser cache — see [Troubleshooting](Troubleshooting).

## Choosing a version

Images are published to `ghcr.io/sassanix/warracker`:

- `main:latest` — the newest release.
- `main:1.0.5` (and other plain version numbers, no `v` prefix) — a pinned release.

Pinning a version is the safer choice for a set-and-forget instance: you update when you choose to, after reading the release notes. `latest` is for tracking development closely.

## Unraid

Update from the Docker tab (or Community Apps) the same way as any other container: check for updates and apply. Your data lives in the appdata volumes, so updating the image does not touch it — but back up first anyway (see [Backup and Restore](Backup-and-Restore)).

## Automatic updates

Tools like Watchtower can pull and recreate the container automatically. That works, but it skips the "read the release notes" step — if you use one, keep automated backups so a bad update is recoverable.

## Rolling back

Database migrations only run forward. If you roll the image back to an older version, the database may be ahead of what that version expects. The reliable way back is to restore from the backup you took before updating (see [Backup and Restore](Backup-and-Restore)), not to just pull the old image.
