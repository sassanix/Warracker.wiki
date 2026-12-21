# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/sliders-h.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/sliders-h.svg" width="24" alt="sliders-h icon"></picture> Configuration

Warracker has two layers of configuration:

- **Environment variables** (`.env`) — deployment-time values: database, secrets, SMTP, OIDC, upload limits. Set these before first start; change them by editing `.env` and recreating the container.
- **Settings UI** — everything you change after install: user preferences, notification channels, OIDC and Paperless details, site settings. See [Settings](Settings).

Copy `Docker/.env.example` (also available as `env.example` at the repository root) to `.env` next to your compose file and fill in the values.

## Contents

- [How it works](#how-it-works)
- [Database](#database)
- [Security](#security)
- [Email / SMTP](#email--smtp)
- [URLs](#urls)
- [File uploads](#file-uploads)
- [Performance](#performance)
- [OIDC / SSO](#oidc--sso)
- [Apprise notifications](#apprise-notifications)
- [Invoice OCR](#invoice-ocr)
- [Advanced](#advanced)

## How it works

Inside the container, three services run under a supervisor:

- **nginx** on port 80 (mapped to host port 8005 by default) — serves the static frontend and proxies API calls to the backend.
- **Gunicorn** — runs the Flask backend, which talks to PostgreSQL.
- **cron** — runs the scheduled notification checks.

On every container start, the entrypoint waits for the database, runs any pending database migrations, fixes permissions, and compiles translations. That is why updates are just "pull and recreate" — see [Updating](Updating).

## Database

| Variable | Default | Notes |
|---|---|---|
| `DB_HOST` | `warrackerdb` | Service name of the database container |
| `DB_PORT` | `5432` | |
| `DB_NAME` | `warranty_db` | Must match the database container's database |
| `DB_USER` / `DB_PASSWORD` | Required, no default | App credentials, set in `.env` |
| `DATABASE_URL` | — | Supplies `DB_USER` and `DB_PASSWORD` from one URL, for example `postgresql://user:pass@warrackerdb:5432/warranty_db`. Also honored by the entrypoint readiness probe and `fix_permissions.py`. |
| `DB_ADMIN_USER` / `DB_ADMIN_PASSWORD` | Optional, no default | Used for migrations and setup, set in `.env`. Omit both to skip the optional admin role; setting only one stops startup naming the missing one. |
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | Same as above | These configure the database container itself; keep them in sync with `DB_*` |

PostgreSQL is required — there is no SQLite option.

**Required credentials (1.0.7):** the built-in defaults for
`DB_USER`, `DB_PASSWORD`, `DB_ADMIN_USER`, and `DB_ADMIN_PASSWORD`
(deprecated in 1.0.5) are removed. `DB_USER` and `DB_PASSWORD` must be
set explicitly; if either is missing, startup stops with a message
naming the missing variables. A `DATABASE_URL` containing a username
and password can supply the app credentials instead. The two admin
variables are optional with no defaults: omit both and no admin role
is created; set only one and startup stops naming the missing
counterpart.

## Security

| Variable | Default | Notes |
|---|---|---|
| `SECRET_KEY` | (empty) | Signs JWTs and Flask sessions. Generate one with `openssl rand -hex 32`. If left empty, the app generates a random key and saves it inside the container — it is lost on container recreate, which invalidates sessions (data is unaffected). Always set it explicitly in production. |
| `SECRET_KEY_FILE` | — | Names an explicit file for the generated secret key, overriding the default location inside the uploads folder. |
| `JWT_EXPIRATION_HOURS` | `24` | How long login tokens stay valid |
| `TRUST_PROXY_HEADERS` | (unset) | Forwarded headers are honored only from local and private-network peers unless this is set. Set to `true` to trust them from any proxy, for example a proxy on a public address; set to `false` to trust none. |
| `CORS_ALLOWED_ORIGINS` | (empty) | Comma-separated list of origins allowed to make cross-origin API calls with credentials. Empty by default; the shipped setup serves the frontend from the same origin and needs no change. |

## Email / SMTP

Email powers password resets and email notifications. Without it, password reset does not work (see [FAQ](FAQ)).

| Variable | Default | Notes |
|---|---|---|
| `SMTP_HOST` / `SMTP_PORT` | `smtp.gmail.com` / `587` | |
| `SMTP_USERNAME` / `SMTP_PASSWORD` | — | Login for the SMTP server |
| `SMTP_USE_TLS` / `SMTP_USE_SSL` | `true` / `false` | Use one or the other, not both |
| `SMTP_SENDER_EMAIL` | `noreply@warracker.com` | Shown as the sender |
| `SMTP_FROM_ADDRESS` | (falls back to username) | Override the from address if your provider requires it |

## URLs

| Variable | Default | Notes |
|---|---|---|
| `FRONTEND_URL` | `http://localhost:8005` | Your public URL. Must match the real public address, or OIDC redirects and email links break. |
| `APP_BASE_URL` | `http://localhost:8005` | Same value as `FRONTEND_URL` in practice; used for links in emails and redirects. |

When you put Warracker behind a reverse proxy, set both to the public `https://` URL — see [Reverse Proxy](Reverse-Proxy).

## File uploads

| Variable | Default | Notes |
|---|---|---|
| `MAX_UPLOAD_MB` | `16` in the compose file (`32` code default) | Per-file limit. The value in your compose file / `.env` wins. |
| `NGINX_MAX_BODY_SIZE_VALUE` | `16M` in the compose file | Must match or exceed `MAX_UPLOAD_MB`, or nginx rejects the upload before the app sees it. |
| `UPLOAD_FOLDER` | `/data/uploads` | Where files are stored inside the container; back this up (see [Backup and Restore](Backup-and-Restore)). |

## Performance

| Variable | Default | Notes |
|---|---|---|
| `WARRACKER_MEMORY_MODE` | `optimized` | `optimized`: 2 workers, ~60–80 MB RAM. `ultra-light`: 1 worker, ~40–50 MB. `performance`: 4 workers, ~150–200 MB. |
| `DB_POOL_MAX` | `4` | Most connections one worker holds at once. |
| `DB_POOL_MIN` | `1` | Idle connections kept open. |
| `DB_POOL_WAIT_SECONDS` | `30` | How long a request waits for a free connection before failing with "connection pool exhausted" (`0` = do not wait). |

## OIDC / SSO

| Variable | Default | Notes |
|---|---|---|
| `OIDC_ENABLED` | `false` | |
| `OIDC_ONLY_MODE` | `false` | Hides the username/password form; OIDC login only. Overrides the Settings UI value when set. |
| `OIDC_SKIP_LOGIN_SCREEN` | `false` | Redirects straight to the provider. Only takes effect together with `OIDC_ONLY_MODE`. |
| `OIDC_PROVIDER_NAME` | `oidc` | Affects button branding: `google`, `github`, `microsoft`, `keycloak`, and others. |
| `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` | — | From your identity provider. |
| `OIDC_ISSUER_URL` | — | For example, `https://accounts.google.com`. |
| `OIDC_SCOPE` | `openid email profile` | |
| `OIDC_ADMIN_GROUP` | — | Optional; requires the group scope. Members of this provider group become admins. |

The redirect URI to register at your provider is your public URL plus `/oidc/callback`. Full behavior is documented in [Authentication](Authentication).

Environment variables win over Settings for OIDC. When an OIDC variable is set, the matching Settings field is locked and shows the environment value, except the client secret stays hidden. A Settings-saved OIDC Admin Group applies on login when `OIDC_ADMIN_GROUP` is not set.

## Apprise notifications

Apprise can also be configured in the Settings UI; these variables set the deployment-time values.

| Variable | Default | Notes |
|---|---|---|
| `APPRISE_ENABLED` | `false` | |
| `APPRISE_URLS` | — | Comma-separated notification URLs, for example `mailto://user:pass@gmail.com,discord://webhook_id/webhook_token`. |
| `APPRISE_EXPIRATION_DAYS` | `7,30` | Days before expiry to notify. |
| `APPRISE_NOTIFICATION_TIME` | `09:00` | Time of day (`HH:MM`). |
| `APPRISE_TITLE_PREFIX` | `[Warracker]` | Prefix for notification titles. |

## Invoice OCR

Invoice scanning (see the
[User Guide](User-Guide#scan-the-invoice-first-ocr)) runs on the
server with Tesseract. The Docker image bundles Tesseract, Poppler,
and all 21 language packs matching the interface languages, so
scanning works out of the box and the image is larger than it used
to be. Non-Docker installs need Tesseract and Poppler
(`poppler-utils`) installed; without them the scan buttons hide and
normal invoice upload still works.

| Variable | Default | Notes |
|---|---|---|
| `OCR_LANGUAGES` | `eng` | `+`-separated Tesseract language packs to scan with, for example `eng+deu+fra`. At most 4 installed packs are used at once, and the signed-in user's interface language pack is included automatically when installed. The Unraid template exposes this as an optional field. |

## Advanced

| Variable | Default | Notes |
|---|---|---|
| `DISABLE_NGINX` | `false` | Set to `true` to run Gunicorn directly on port 5000 without the container's nginx — useful if your own reverse proxy handles static files and TLS. Publish port 5000 in that case. |
| `GUNICORN_FORWARDED_ALLOW_IPS` | `127.0.0.1,::1` | Proxy addresses Gunicorn trusts for forwarded headers. With `DISABLE_NGINX=true`, private proxy ranges are trusted by default; set this explicitly for unusual proxy layouts. |
| `PHOTO_FETCH_TIMEOUT_SECONDS` | `60` | Total deadline in seconds for a photo-by-URL fetch, covering redirects and the body read. |
| `FLASK_ENV` | `production` | `development` enables debug mode; never use it in production. |
| `FLASK_DEBUG` | `false` | |
| `FLASK_RUN_PORT` | `5000` | Development only. |
| `PYTHONUNBUFFERED` | `1` | Keeps container logs readable. |
