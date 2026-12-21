<p align="center">
  <img src="images/logo.png" width="110" alt="Warracker logo">
</p>

# Warracker Wiki

Welcome to the Warracker wiki.

Warracker is an open-source, self-hosted warranty tracker. It lets individuals and teams organize product warranties, monitor expiration dates, and store receipts, invoices, manuals, and other documents in one place. You own the data.

## Key features

- Centralized warranty management with purchase dates, durations, notes, team notes, expiry change history, and product photos
- Expiration monitoring with proactive alerts via email or Apprise (Discord, Slack, and 100+ other services)
- Document storage, local or via Paperless-ngx integration
- Warranty claims with statuses, dates, resolutions, and attached documents
- Status dashboard with charts, statistics, Total Value, and CSV export
- Tags, archiving, void status, multi-user support, global warranty view, and OIDC single sign-on
- CSV import and export covering every field, so a re-import restores data exactly, with duplicate detection and merge choices on import
- Invoice OCR: scan a receipt or invoice and the add form fills itself in, in 21 languages
- Single-warranty export to PDF, Excel, CSV, or ZIP, plus a QR code per warranty and an in-app QR scanner
- 21 interface languages

## What's in this wiki

- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/rocket.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/rocket.svg" width="16" alt="rocket icon"></picture> **[Getting Started](Getting-Started)** — install with Docker
  Compose, Unraid, Proxmox, or TrueNAS, and the first-run
  checklist.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/book-open.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/book-open.svg" width="16" alt="book-open icon"></picture> **[User Guide](User-Guide)** — the full tour: every button on
  the dashboard, every field of the add/edit forms, cards, filters,
  views, tags, archiving, void status, claims, the status dashboard,
  and CSV import/export — with screenshots and tutorial GIFs.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/user-shield.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/user-shield.svg" width="16" alt="user-shield icon"></picture> **[Admin Guide](Admin-Guide)** — running an instance
  for other people: user management, sharing settings, site-wide
  integrations, ownership, and routine maintenance.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/users.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/users.svg" width="16" alt="users icon"></picture> **[Multi-User Guide](Multi-User-Guide)** — sharing one
  instance with a household or team: what stays private, what global
  view shares, and who can edit what.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/key.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/key.svg" width="16" alt="key icon"></picture> **[Authentication](Authentication)** — local accounts, OIDC
  single sign-on, roles, and the global view.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/bell.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/bell.svg" width="16" alt="bell icon"></picture> **[Notifications](Notifications)** — email and Apprise alerts,
  thresholds, and the notify-once rule.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/file-alt.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/file-alt.svg" width="16" alt="file-alt icon"></picture> **[Paperless-ngx](Paperless-ngx)** — setup, the document
  browser, and per-user access rules.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/cog.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/cog.svg" width="16" alt="cog icon"></picture> **[Settings](Settings)** — every setting explained: your
  preferences and notifications, plus the admin-only sections
  (site settings, OIDC, Paperless-ngx, site Apprise, audit trail,
  ownership transfer, user management).
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/question-circle.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/question-circle.svg" width="16" alt="question-circle icon"></picture> **[FAQ](FAQ)** — the questions every new user asks,
  answered in one place.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/wrench.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/wrench.svg" width="16" alt="wrench icon"></picture> **[Troubleshooting](Troubleshooting)** — when something
  breaks: login and OIDC problems, missing notifications, empty
  Paperless browse, failed uploads, stale pages after an update.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/sliders-h.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/sliders-h.svg" width="16" alt="sliders-h icon"></picture> **[Configuration](Configuration)** — every environment
  variable, what it does, and its default, plus how the container
  fits together.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/database.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/database.svg" width="16" alt="database icon"></picture> **[Backup and Restore](Backup-and-Restore)** — what to back
  up (database, uploads, `.env`), how to automate it, and how to
  restore.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/sync-alt.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/sync-alt.svg" width="16" alt="sync-alt icon"></picture> **[Updating](Updating)** — how to update, which image tag
  to use, and how to roll back safely.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/server.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/server.svg" width="16" alt="server icon"></picture> **[Reverse Proxy](Reverse-Proxy)** — Nginx, Caddy, Traefik, and Cloudflare Tunnel
  examples for serving Warracker on your own domain with
  HTTPS.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/shield-alt.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/shield-alt.svg" width="16" alt="shield-alt icon"></picture> **[Security](Security)** — HTTPS, secrets, closing
  registration, Global View trade-offs, and how to report a
  vulnerability.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/code.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/code.svg" width="16" alt="code icon"></picture> **[Contributing](Contributing)** — how to contribute code
  and translations, and how to set up a development environment.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/compass.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/compass.svg" width="16" alt="compass icon"></picture> **[Roadmap](Roadmap)** — what is planned
  next: longer-term planned work and the feature
  requests under consideration.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/cubes.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/cubes.svg" width="16" alt="cubes icon"></picture> **[Proxmox](Proxmox)** — install with the community
  helper script: one command creates an LXC and installs Warracker
  in it, no Docker required.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/hdd.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/hdd.svg" width="16" alt="hdd icon"></picture> **[TrueNAS](TrueNAS)** — install from the official
  TrueNAS Apps catalog, or as a Custom App with the compose file.
- <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/server.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/server.svg" width="16" alt="server icon"></picture> **[Unraid](Getting-Started#install-on-unraid)** — install from
  Community Apps (Tools > System), straight from the catalog listing.

## Getting started

The fastest way to run Warracker is Docker Compose. See the
[Setup section of the README](https://github.com/sassanix/Warracker#setup)
and the `docker-compose.yml` in the repository. Warracker requires a
PostgreSQL database: install a PostgreSQL container first, create a
database and user, then point `DB_HOST`, `DB_NAME`, `DB_USER`, and
`DB_PASSWORD` at it.

Unraid users can install Warracker from Community Apps
(Tools > System), where the listing points at
`ghcr.io/sassanix/warracker/main:latest`.

## Links

- [Repository](https://github.com/sassanix/Warracker)
- [README](https://github.com/sassanix/Warracker#readme)
- [Releases](https://github.com/sassanix/Warracker/releases)
- [Changelog](https://github.com/sassanix/Warracker/blob/main/CHANGELOG.md)
- [Issue tracker](https://github.com/sassanix/Warracker/issues)
- [Security advisories](https://github.com/sassanix/Warracker/security/advisories)

## Screenshots

The warranty list, with search, filters, and days-remaining on each card:

![Warranty list](images/dashboard.png)

The status dashboard:

![Status dashboard](images/status-dashboard-2026.png)

## About this wiki

This wiki is maintained alongside the repository. The README is the
quick overview; this wiki holds the full reference — setup,
configuration, usage, and the roadmap. Corrections and additions are
welcome.

Icons on this wiki are [Font Awesome Free](https://fontawesome.com/)
(CC BY 4.0), matching the icons used in the application itself.