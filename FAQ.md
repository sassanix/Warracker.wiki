# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/question-circle.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/question-circle.svg" width="24" alt="question-circle icon"></picture> Frequently Asked Questions

## Contents

- [What is Warracker?](#what-is-warracker)
- [What do I need to run it?](#what-do-i-need-to-run-it)
- [Can I run Warracker without Docker?](#can-i-run-warracker-without-docker)
- [Where is my data?](#where-is-my-data)
- [Is there a mobile app?](#is-there-a-mobile-app)
- [How many users can I have?](#how-many-users-can-i-have)
- [I forgot my password. How do I get back in?](#i-forgot-my-password-how-do-i-get-back-in)
- [Can I serve Warracker under a subpath, like example.com/warracker?](#can-i-serve-warracker-under-a-subpath-like-examplecomwarracker)
- [Can each user connect their own Paperless-ngx account?](#can-each-user-connect-their-own-paperless-ngx-account)
- [Can I export everything, files included, as one archive?](#can-i-export-everything-files-included-as-one-archive)
- [What happens on the day a warranty expires?](#what-happens-on-the-day-a-warranty-expires)
- [Do expiry notifications repeat?](#do-expiry-notifications-repeat)
- [Does Warracker handle multiple currencies?](#does-warracker-handle-multiple-currencies)
- [How do I update Warracker?](#how-do-i-update-warracker)
- [How do I report a bug or request a feature?](#how-do-i-report-a-bug-or-request-a-feature)

## What is Warracker?

Warracker is an open-source, self-hosted warranty tracker. It organizes product warranties, monitors expiration dates, and stores receipts, invoices, manuals, and other documents in one place. See [Home](Home) for the feature list.

## What do I need to run it?

Docker and Docker Compose. The compose file includes PostgreSQL, so you do not need a separate database server. See [Getting Started](Getting-Started).

## Can I run Warracker without Docker?

Yes, from source, but Docker is the supported install. From source you need Python, a PostgreSQL server, and to run the database migrations yourself (`backend/migrations/apply_migrations.py`), then serve the static frontend files and run the backend with Gunicorn. The Docker image does all of that for you on startup.

## Where is my data?

On your own server: warranties and users live in PostgreSQL, uploaded files live in the uploads volume (`/data/uploads` inside the container). Your warranty data is not sent anywhere. The only outbound call is the About page checking GitHub for a newer release.

## Is there a mobile app?

No native app. The web interface is responsive and works on phones and tablets, and it is installable as a progressive web app (PWA): use your browser's "Add to Home Screen" / "Install" option to get an app-like icon.

## How many users can I have?

There is no hard limit. The first account created on a fresh install automatically becomes the owner/admin. See [Authentication](Authentication) for roles and the global view.

## I forgot my password. How do I get back in?

Use the "Forgot password" link on the login page. That sends a reset link by email, so it only works if SMTP is configured (see [Configuration](Configuration)). An admin cannot reset another user's password from the admin panel, so keep a second admin account as a backup — see [Security](Security).

## Can I serve Warracker under a subpath, like example.com/warracker?

Not currently. Warracker must be served at the root of a domain (for example, warracker.example.com). Subpath support is an open feature request. See [Reverse Proxy](Reverse-Proxy) for root-domain examples.

## Can each user connect their own Paperless-ngx account?

Not yet. Paperless-ngx is configured once for the whole instance, and document access is then tracked per Warracker user (see [Paperless-ngx](Paperless-ngx)). Per-user Paperless tokens are an open feature request.

## Can I export everything, files included, as one archive?

Not yet. CSV export covers all warranty data but not the uploaded files. A full backup is a database dump plus a copy of the uploads folder — see [Backup and Restore](Backup-and-Restore). A single-archive export is an open feature request.

## What happens on the day a warranty expires?

The warranty is still active until the end of the expiry date. It flips to Expired the following day.

## Do expiry notifications repeat?

No. Each notification is sent once per threshold per warranty per channel. If you set thresholds of 7 and 30 days, you get one notification at each threshold, not daily reminders. See [Notifications](Notifications).

## Does Warracker handle multiple currencies?

Yes. Each warranty has its own currency. The status dashboard's Total Value counts warranties in your settings currency plus warranties saved with no currency; warranties in a different currency are excluded by design.

## How do I update Warracker?

See [Updating](Updating). Short version: back up, pull the new image, recreate the container — database migrations run automatically on startup.

## How do I report a bug or request a feature?

Open an issue on [GitHub](https://github.com/sassanix/Warracker/issues) and include:

- The Warracker version (shown on the About page)
- How you installed it (Docker Compose, Unraid, from source)
- Steps to reproduce the problem
- Relevant lines from `docker compose logs warracker`

For security vulnerabilities, do not open a public issue — use GitHub's private vulnerability reporting on the repository instead. See [Security](Security).
