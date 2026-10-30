# Notifications

Warracker sends proactive alerts before warranties expire, so a
deadline never sneaks up on you. There are two delivery channels,
configured per user in **Settings → Notification Settings**, plus
site-wide Apprise settings for admins.

## Contents

- [Email notifications](#-email-notifications)
- [Apprise notifications (100+ services)](#-apprise-notifications-100-services)
- [Notify once per threshold](#-notify-once-per-threshold)
- [Testing that alerts work](#-testing-that-alerts-work)

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/envelope.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/envelope.svg" width="20" alt="envelope icon"></picture> Email notifications

Set **Notification Channel** to **Email** (or **Both**) in your
Notification Settings. Then choose:

- **Notification Frequency** — Daily, Weekly, or Monthly: how often
  the scheduler sends you a digest of warranties approaching expiry.
- **Notification Time** — the time of day (24-hour format) the digest
  goes out.
- **Timezone** — so the send time is interpreted in your local time.

Email alerts cover warranties inside your **Expiring Soon Days**
window (Settings → Preferences, default 30 days). The links inside
notification emails are built from the admin's **Email Base URL**
(Site Settings), so make sure it points at your public Warracker
address.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/bullhorn.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/bullhorn.svg" width="20" alt="bullhorn icon"></picture> Apprise notifications (100+ services)

Set **Notification Channel** to **Apprise** (or **Both**) for push
alerts via [Apprise](https://github.com/caronc/apprise) — Discord,
Slack, Telegram, Gotify, ntfy, email-to-push, and 100+ more. Each user
picks their own frequency, time, and timezone, same as email.

Admins also configure **site-wide** Apprise in
**Settings → Admin Settings → Apprise Notifications**:

- **Notification Mode** — **Global Summary** (one digest) or
  **Per User** (each user notified individually).
- **Warranty Scope** — **All Users' Warranties** or **Admin's
  Warranties Only**.
- **Notification URLs** — Apprise service URLs, one per line.
- **Notification Days** — the thresholds, comma-separated, default
  `7,30`.
- **Check Frequency** — how often the system scans: Daily, Weekly,
  or Monthly.
- **Message Title Prefix** — default `[Warracker]`.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/check-circle.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/check-circle.svg" width="20" alt="check-circle icon"></picture> Notify once per threshold

This is the key behavior to understand: **each expiry threshold
notifies exactly once per warranty, per channel**. If a warranty is
30 days from expiry, you get the 30-day alert once — not every day
until it expires. When it reaches the 7-day threshold, you get one
7-day alert. The system records each sent alert, so restarts and
repeated scheduler runs never double-notify you.

For email, the window is your Expiring Soon Days setting; for
site-wide Apprise, the thresholds are the Notification Days list
(`7,30` by default). A warranty that expires *today* still counts as
active, so it is included in the expiring-soon alerts, not treated as
already gone.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/vial.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/vial.svg" width="20" alt="vial icon"></picture> Testing that alerts work

- **Send Warranty Notifications** (Admin Actions in Settings) runs
  the notification job on demand — use it after changing settings to
  confirm alerts flow, instead of waiting for the scheduled run.
- **Check Scheduler Status** (Admin Actions) reports whether the
  notification scheduler is running and healthy.
- **Test URL** in the site Apprise settings sends a single test
  notification to one URL without saving it to the configuration.
