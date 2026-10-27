# Warracker Wiki

Welcome to the Warracker wiki.

Warracker is an open-source, self-hosted warranty tracker. It lets individuals and teams organize product warranties, monitor expiration dates, and store receipts, invoices, manuals, and other documents in one place. You own the data.

## Key features

- Centralized warranty management with purchase dates, durations, notes, and product photos
- Expiration monitoring with proactive alerts via email or Apprise (Discord, Slack, and 100+ other services)
- Document storage, local or via Paperless-ngx integration
- Warranty claims with statuses, dates, resolutions, and attached documents
- Status dashboard with charts, statistics, Total Value, and CSV export
- Tags, archiving, void status, multi-user support, global warranty view, and OIDC single sign-on
- CSV import and export covering every field, so a re-import restores data exactly
- 20 interface languages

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
- [Community Apps listing](https://ca.unraid.net/apps/warracker-0pkvcdo0mizgxc)

## Screenshots

The warranty list, with search, filters, and days-remaining on each card:

![Warranty list](images/dashboard.png)

The status dashboard:

![Status dashboard](https://github.com/user-attachments/assets/fca09073-7c34-4165-ad5c-86a03618ec87)

## About this wiki

This wiki is maintained alongside the repository. The README remains
the primary documentation; pages here expand on setup, configuration,
and usage. Corrections and additions are welcome.