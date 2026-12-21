# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/question-circle.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/question-circle.svg" width="24" alt="question-circle icon"></picture> Frequently Asked Questions

## Contents

- [What is Warracker?](#what-is-warracker)
- [What do I need to run it?](#what-do-i-need-to-run-it)
- [Can I use SQLite or another database instead of PostgreSQL?](#can-i-use-sqlite-or-another-database-instead-of-postgresql)
- [Can I run Warracker without Docker?](#can-i-run-warracker-without-docker)
- [Where is my data?](#where-is-my-data)
- [Is there a mobile app?](#is-there-a-mobile-app)
- [How many users can I have?](#how-many-users-can-i-have)
- [How do I disable registration after my users are created?](#how-do-i-disable-registration-after-my-users-are-created)
- [Can I share my warranties with other users, like my family?](#can-i-share-my-warranties-with-other-users-like-my-family)
- [I forgot my password. How do I get back in?](#i-forgot-my-password-how-do-i-get-back-in)
- [OIDC sign-in redirects to localhost, or fails — what should I check?](#oidc-sign-in-redirects-to-localhost-or-fails--what-should-i-check)
- [Can I serve Warracker under a subpath, like example.com/warracker?](#can-i-serve-warracker-under-a-subpath-like-examplecomwarracker)
- [Can each user connect their own Paperless-ngx account?](#can-each-user-connect-their-own-paperless-ngx-account)
- [Does deleting a warranty or claim delete my documents from Paperless-ngx?](#does-deleting-a-warranty-or-claim-delete-my-documents-from-paperless-ngx)
- [Can I export everything, files included, as one archive?](#can-i-export-everything-files-included-as-one-archive)
- [Can Warracker fill in a warranty from a photo of the invoice?](#can-warracker-fill-in-a-warranty-from-a-photo-of-the-invoice)
- [How do QR code labels work?](#how-do-qr-code-labels-work)
- [What happens if I import warranties I already have?](#what-happens-if-i-import-warranties-i-already-have)
- [My CSV import fails or imports nothing — what does the file need?](#my-csv-import-fails-or-imports-nothing--what-does-the-file-need)
- [Can I set the expiration date directly instead of a duration?](#can-i-set-the-expiration-date-directly-instead-of-a-duration)
- [What happens on the day a warranty expires?](#what-happens-on-the-day-a-warranty-expires)
- [Do expiry notifications repeat?](#do-expiry-notifications-repeat)
- [Does Warracker handle multiple currencies?](#does-warracker-handle-multiple-currencies)
- [How do I update Warracker?](#how-do-i-update-warracker)
- [How do I report a bug or request a feature?](#how-do-i-report-a-bug-or-request-a-feature)

## What is Warracker?

Warracker is an open-source, self-hosted warranty tracker. It organizes product warranties, monitors expiration dates, and stores receipts, invoices, manuals, and other documents in one place. See [Home](Home) for the feature list.

## What do I need to run it?

Docker and Docker Compose. The compose file includes PostgreSQL, so you do not need a separate database server. See [Getting Started](Getting-Started).

## Can I use SQLite or another database instead of PostgreSQL?

No. Warracker requires PostgreSQL — the compose file runs one for you, and there is no embedded-database mode. If you already run PostgreSQL elsewhere, point the `DB_*` variables at it instead (see [Configuration](Configuration)).

## Can I run Warracker without Docker?

Yes, from source, but Docker is the supported install. From source you need Python, a PostgreSQL server, and to run the database migrations yourself (`backend/migrations/apply_migrations.py`), then serve the static frontend files and run the backend with Gunicorn. The Docker image does all of that for you on startup.

## Where is my data?

On your own server: warranties and users live in PostgreSQL, uploaded files live in the uploads volume (`/data/uploads` inside the container). Your warranty data is not sent anywhere. The only outbound call is the About page checking GitHub for a newer release.

## Is there a mobile app?

No native app. The web interface is responsive and works on phones and tablets, and it is installable as a progressive web app (PWA): use your browser's "Add to Home Screen" / "Install" option to get an app-like icon.

## How many users can I have?

There is no hard limit. The first account created on a fresh install automatically becomes the owner/admin. See [Authentication](Authentication) for roles and the global view.

## How do I disable registration after my users are created?

An admin can turn registration off in the admin site settings (the registration toggle in Settings). Existing accounts are unaffected; new sign-ups are refused. See [Security](Security) for the recommended setup.

## Can I share my warranties with other users, like my family?

Yes — that is what the global view is for. When it is on (it is by default), every signed-in user on the instance can browse all warranties, including invoices, manuals, and product photos. "Other documents" and claim documents stay visible to the owner and admins only. Admins can turn the global view off, or limit it to admins, in the site settings. See [Authentication](Authentication).

## I forgot my password. How do I get back in?

Use the "Forgot password" link on the login page. That sends a reset link by email, so it only works if SMTP is configured (see [Configuration](Configuration)). An admin cannot reset another user's password from the admin panel, so keep a second admin account as a backup — see [Security](Security).

## OIDC sign-in redirects to localhost, or fails — what should I check?

Almost always the public URL. Warracker builds the OIDC redirect address from the URL it believes it lives at, so the frontend URL in [Configuration](Configuration) must be your real public address — including the port, if it is non-standard — not localhost. If the identity provider itself cannot be reached, check the server's network path to it as well. [Authentication](Authentication) and [Troubleshooting](Troubleshooting) walk through the common cases.

## Can I serve Warracker under a subpath, like example.com/warracker?

Not currently. Warracker must be served at the root of a domain (for example, warracker.example.com). Subpath support is an open feature request. See [Reverse Proxy](Reverse-Proxy) for root-domain examples.

## Can each user connect their own Paperless-ngx account?

Not yet. Paperless-ngx is configured once for the whole instance, and document access is then tracked per Warracker user (see [Paperless-ngx](Paperless-ngx)). Per-user Paperless tokens are an open feature request.

## Does deleting a warranty or claim delete my documents from Paperless-ngx?

No. Warracker never deletes anything from Paperless-ngx. Deleting a warranty or a claim removes Warracker's link to the document and deletes files stored locally in Warracker, but the document itself stays in Paperless-ngx untouched.

## Can I export everything, files included, as one archive?

Yes, for your own warranties. **Data → Backup ZIP** downloads a ZIP with the warranty CSV, local document files, and restore metadata. **Data → Import** can restore that ZIP. It is not a full instance backup, and Paperless-ngx originals stay in Paperless-ngx. A full backup is still a database dump plus a copy of the uploads folder. See [Backup and Restore](Backup-and-Restore).

## Can Warracker fill in a warranty from a photo of the invoice?

Yes, since 1.1.0. In the Add Warranty form, **Scan invoice** at the top of the first tab reads an invoice image or PDF (up to 5 pages) with OCR on your own server, shows a review step with confidence indicators and a line-item picker for multi-item receipts, then pre-fills the product, vendor, purchase date, price, currency, model, and serial. The scanned file is attached as the invoice document. Warranty duration stays manual, and nothing is saved until you confirm. The Docker image includes all 21 OCR language packs; non-Docker installs need Tesseract and Poppler, and the scan buttons hide when OCR is unavailable. See the [User Guide](User-Guide#scan-the-invoice-first-ocr) and [Configuration](Configuration#invoice-ocr).

## How do QR code labels work?

Every warranty has a QR code in its card menu under **Show QR code**, with **Copy link** and **Download PNG** for printing a label for the product or its box. Scanning the label opens that warranty after sign-in, in the edit form for owners and admins and in the read-only notes view for other Global view users. On a home network the link uses the address you reached Warracker on, so LAN scans work. The **Scan QR** button in the warranties header scans a label with the camera, or from an uploaded image, without leaving the page; camera scanning needs a browser with `BarcodeDetector` support such as Chrome or Edge. See the [User Guide](User-Guide#-exporting-one-warranty-and-qr-codes).

## What happens if I import warranties I already have?

Since 1.1.0, CSV and Backup ZIP imports preview the file first. Rows that match an existing warranty, or repeat inside the file, open a **Resolve duplicate warranties** step showing existing and incoming side by side. For each duplicate you can keep the existing warranty, overwrite it, choose individual fields from either side, or keep both as a copy, and bulk buttons apply one choice to all duplicates. Nothing is written until you confirm. See [duplicate detection on import](User-Guide#duplicate-detection-on-import).

## My CSV import fails or imports nothing — what does the file need?

The required columns are `ProductName` and `PurchaseDate` in ISO format (`YYYY-MM-DD`), plus a duration (years, months, or days) — unless the row is a lifetime warranty or gives an `ExpirationDate` instead. A file exported from Warracker always re-imports cleanly. The full field reference is in the [User Guide](User-Guide#csv-import-and-export).

## Can I set the expiration date directly instead of a duration?

Yes. The add and edit forms accept either a duration — years, months, and days in any combination — or an exact expiration date; use whichever the paperwork states. Lifetime warranties have no expiration date at all. CSV import accepts an `ExpirationDate` column the same way.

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
