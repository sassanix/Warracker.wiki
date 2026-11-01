# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/compass.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/compass.svg" width="24" alt="compass icon"></picture> Roadmap

What is planned for Warracker, in one place. Shipped work is not
listed here — see the
[changelog](https://github.com/sassanix/Warracker/blob/main/CHANGELOG.md)
and the [releases](https://github.com/sassanix/Warracker/releases)
for what each version added.

## Contents

- [Next — 1.0.5](#next--105)
- [Planned](#planned)
- [Under consideration](#under-consideration)
- [Proposing something](#proposing-something)

## Next — 1.0.5

- **Mobile photo capture** — take a photo of a product or receipt
  directly from the add and edit forms on a phone; large images are
  downscaled in the browser before upload.
  ([PR #249](https://github.com/sassanix/Warracker/pull/249))
- **Product photo first** — the photo upload opens the Add Warranty
  form, so a receipt photo can be read while filling in the details.
  ([Issue #146](https://github.com/sassanix/Warracker/issues/146))
- **Other documents accept more file types** — PDFs and images can
  now be attached, not just ZIP and RAR archives.
  ([Issue #222](https://github.com/sassanix/Warracker/issues/222))
- **No new claims on voided warranties** — claim creation is blocked
  once a warranty is voided, with the reason shown in the claims
  view; claims recorded before the void stay editable.
- **Admin user management** — the Users list shows how each account
  signs in (Local or OIDC), and an admin can edit a user's email
  address.
  ([Issue #134](https://github.com/sassanix/Warracker/issues/134))
- **Database credential defaults deprecated** — `DB_USER`,
  `DB_PASSWORD`, `DB_ADMIN_USER`, and `DB_ADMIN_PASSWORD` should be
  set explicitly; the app warns at startup about any that are unset.
  The built-in defaults still work in 1.0.5 and will be removed in
  1.0.6.
  ([PR #221](https://github.com/sassanix/Warracker/pull/221))

## Planned

- **Calendar integration** — see upcoming warranty expirations
  alongside your other events.

## Under consideration

Open feature requests being weighed. Discussion and reactions on an
issue are the clearest signal for what should come next:

- [Export a warranty as PDF](https://github.com/sassanix/Warracker/issues/152)
- [Backup / exporting everything](https://github.com/sassanix/Warracker/issues/182)
- [Per-user Paperless-ngx accounts](https://github.com/sassanix/Warracker/issues/210)
- [A quantity field for warranties](https://github.com/sassanix/Warracker/issues/237)
- [Running under a subpath](https://github.com/sassanix/Warracker/issues/260)

## Proposing something

New ideas start as a
[feature request](https://github.com/sassanix/Warracker/issues/new/choose).
Search the existing issues first — someone may already have asked,
and adding your case there carries more weight than a duplicate.
