# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/compass.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/compass.svg" width="24" alt="compass icon"></picture> Roadmap

What is planned for Warracker, in one place. Shipped work is not
listed here — see the
[changelog](https://github.com/sassanix/Warracker/blob/main/CHANGELOG.md)
and the [releases](https://github.com/sassanix/Warracker/releases)
for what each version added.

## Contents

- [Next — 1.0.7](#next--107)
- [Planned](#planned)
- [Under consideration](#under-consideration)
- [Proposing something](#proposing-something)

## Next — 1.0.7

- **Database credential defaults removed:** `DB_USER`, `DB_PASSWORD`,
  `DB_ADMIN_USER`, and `DB_ADMIN_PASSWORD` must be set explicitly.
  The defaults were deprecated in 1.0.5, which logs a startup warning
  naming any that are unset; 1.0.7 removes them (the removal was first
  announced for 1.0.6, which shipped as a hotfix instead), completing the work
  from
  [PR #221](https://github.com/sassanix/Warracker/pull/221) and
  [issue #98](https://github.com/sassanix/Warracker/issues/98).
- **PKCE (S256) for OIDC sign-in:** when the identity provider
  advertises S256 in its discovery document, the authorization code
  flow uses PKCE, which binds the code to a verifier only Warracker
  holds. Providers without S256 support keep the current flow, and
  there is nothing to configure. Tracked in
  [issue #288](https://github.com/sassanix/Warracker/issues/288).

## Planned

- **Calendar integration** — see upcoming warranty expirations
  alongside your other events.

## Under consideration

Open feature requests being weighed. Discussion and reactions on an
issue are the clearest signal for what should come next:

- [Export a warranty as PDF](https://github.com/sassanix/Warracker/issues/152)
- [Merging when importing a CSV](https://github.com/sassanix/Warracker/issues/179)
- [Backup / exporting everything](https://github.com/sassanix/Warracker/issues/182)
- [Tracking maintenance, spare parts, and licenses](https://github.com/sassanix/Warracker/issues/261)
- [Multi-user Paperless integration via a service account](https://github.com/sassanix/Warracker/issues/210)
- [Linking an OIDC identity to an existing account, with password confirmation](https://github.com/sassanix/Warracker/issues/202)

## Proposing something

New ideas start as a
[feature request](https://github.com/sassanix/Warracker/issues/new/choose).
Search the existing issues first — someone may already have asked,
and adding your case there carries more weight than a duplicate.
