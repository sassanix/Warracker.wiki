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
- **Invoice scan-to-prefill** — upload or scan an invoice and
  Warracker reads the product name, vendor, purchase date, and price
  from it, then opens the add form pre-filled for review. The scanned
  file is stored as the warranty's invoice document. Extraction runs
  locally on the server with Tesseract OCR — no cloud service sees
  your documents. Warranty duration stays a manual choice, and a
  scan never creates a warranty on its own.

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
