# User Guide

## Contents

- [Header and navigation](#-header-and-navigation)
- [Accounts and roles](#-accounts-and-roles)
- [Adding a warranty](#-adding-a-warranty)
  - [Scan the invoice first (OCR)](#scan-the-invoice-first-ocr)
  - [Tab 1 — Product (box icon)](#tab-1--product-box-icon)
  - [Tab 2 — Warranty (shield icon)](#tab-2--warranty-shield-icon)
  - [Tab 3 — Documents (file icon)](#tab-3--documents-file-icon)
  - [Tab 4 — Tags (tag icon)](#tab-4--tags-tag-icon)
  - [Tab 5 — Summary (checkmark icon)](#tab-5--summary-checkmark-icon)
- [Editing a warranty](#-editing-a-warranty)
- [Exporting one warranty, and QR codes](#-exporting-one-warranty-and-qr-codes)
  - [QR code for a warranty](#qr-code-for-a-warranty)
  - [Scan QR in the app](#scan-qr-in-the-app)
- [Warranty cards — what you see, and what each button does](#-warranty-cards--what-you-see-and-what-each-button-does)
- [Searching, filtering, and sorting](#-searching-filtering-and-sorting)
- [Organizing](#-organizing)
  - [Tags](#tags)
  - [Views](#views)
  - [Dark mode](#dark-mode)
  - [Scope: Personal vs Global](#scope-personal-vs-global)
  - [Archiving](#archiving)
  - [Void status](#void-status)
- [Claims](#-claims)
  - [Adding or editing a claim](#adding-or-editing-a-claim)
  - [Claim documents](#claim-documents)
- [Status dashboard](#-status-dashboard)
- [CSV import and export](#-csv-import-and-export)
  - [Duplicate detection on import](#duplicate-detection-on-import)
  - [Import field reference](#import-field-reference)
- [Languages](#-languages)
  - [Supported languages](#supported-languages)
  - [Language selection features](#language-selection-features)

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/compass.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/compass.svg" width="20" alt="compass icon"></picture> Header and navigation

Every page shares the same header:

- **Warracker logo** (left) — the app home.
- **Home** (house icon) — your warranty list.
- **Status** (chart icon) — the status dashboard (see below).
- **User menu** (top right, your username) — opens **Settings** (your
  preferences, notifications, and, for admins, the admin sections),
  **About** (version and project info), and **Logout**.
- **Mobile menu** (hamburger icon, small screens) — the same navigation
  in a slide-out panel.

When you are signed out, the header instead shows **Login** and
**Register** buttons.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/users.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/users.svg" width="20" alt="users icon"></picture> Accounts and roles

- The **first account created** in the system automatically becomes the
  **owner** and an **admin**. The owner has ultimate control (including
  transferring ownership, see [Settings](Settings)).
- **Admins** manage other users, assign roles, and configure the site
  (global view, OIDC, Paperless-ngx, site-wide Apprise).
- **Regular users** manage only their own warranties, unless the admin
  enables the global view — then they can also *see* other users'
  warranties (read-only for warranties they don't own). Claim documents
  and "other" documents stay owner/admin-only even in global view.

Running an instance for other people is covered in the
[Admin Guide](Admin-Guide); how sharing works day to day is covered
in the [Multi-User Guide](Multi-User-Guide).

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/plus.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/plus.svg" width="20" alt="plus icon"></picture> Adding a warranty

Click **Add New Warranty** (blue button, top right of the list). The
form walks through five tabs — click a tab directly, or use
**Previous** / **Next** to step through. The **×** closes without
saving.

![Add New Warranty form](images/add-warranty.png)

### Scan the invoice first (OCR)

Have the invoice handy? The top of the first tab offers **Scan
invoice** before you type anything: "Have the invoice? Scan it and
we will fill this in." Pick an invoice image or PDF (or take a photo
on your phone) and Warracker reads it on the server with Tesseract
OCR. Nothing leaves your instance.

![Scan invoice banner at the top of the Add Warranty form](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/invoice-scan-first-desktop.png)

![Scan invoice banner on mobile](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/invoice-scan-first-mobile.png)

A review step shows what was found before anything is applied:
product name, vendor, purchase date, purchase price, currency, model
number, and serial numbers, each with a confidence indicator. On a
multi-item receipt, a line-item picker lets you choose which item
this warranty is for. Confirm with **Use these values** and the form
is pre-filled, with the scanned file attached as the invoice
document. Warranty duration and expiration stay manual, and OCR
never creates a warranty by itself, so check the values and finish
the form as usual.

![Invoice OCR review step with confidence indicators](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/invoice-ocr-review-desktop.png)

![Invoice OCR review step on mobile](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/invoice-ocr-review-mobile.png)

![Add Warranty form pre-filled from the scanned invoice](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/invoice-ocr-prefilled-desktop.png)

Good to know:

- The same **Scan invoice** button also sits in the Documents tab
  (Tab 3) and in the Edit Warranty form, so you can scan later or
  replace an invoice on an existing warranty.
- PDFs are scanned up to the first 5 pages. Handwriting is not read;
  a clear, straight photo or scan works best.
- Invoice-style layouts are handled: a product name on its own line
  is found, the labelled item price or subtotal is preferred over
  the tax-inclusive grand total, and an explicit currency code on
  the invoice (for example CAD) wins over a bare `$`.
- Multi-language invoices are supported. The Docker image bundles
  all 21 Tesseract language packs matching the interface languages,
  your interface language is included automatically, and admins can
  add more with `OCR_LANGUAGES` (see
  [Configuration](Configuration#invoice-ocr)).
- If OCR is unavailable on your install, the scan buttons hide
  themselves and normal invoice upload works as before. Non-Docker
  installs need Tesseract and Poppler installed for scanning.

![Scan invoice button in the Edit Warranty form](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/invoice-ocr-edit-desktop.png)


### Tab 1 — Product (box icon)

- **Product Photo** (optional): the first field in the form. Three
  ways to add one: **Choose Photo** (upload a PNG, JPG, WebP or GIF),
  **Take Photo** (on a phone, opens the camera; large photos are
  downscaled in the browser before upload), or **paste a photo URL**
  and Warracker downloads and stores the image. The photo becomes
  the card thumbnail; clicking it opens the full-size image.
- **Product Name** (required) — the product, e.g. "Bosch Dishwasher".
- **Product URL** (optional) — a link to the product page.
- **Serial Numbers** — one or more; **Add another serial number** adds
  another field. Serials are searchable.
- **Model Number** (optional) — e.g. "SM-G991U1".
- **Vendor** (optional) — where you bought it, e.g. "Amazon". Vendors
  appear in the Filter dropdown and on the card.

### Tab 2 — Warranty (shield icon)

- **Purchase Date** (required) — the date you bought the product.
- **Lifetime Warranty** (checkbox) — tick this for a warranty that
  never expires; the duration fields disappear.
- **Warranty Entry Method** — two ways to define the end date:
  - **Warranty Duration** — enter **Years**, **Months**, and/or
    **Days**; the expiration date is calculated from the purchase
    date.
  - **Exact Expiration Date** — pick the expiration date directly
    from the calendar.
- **Warranty Type** (optional) — Standard, Extended, Manufacturer,
  Third Party, Store, Premium, Limited, Full, Parts Only, Labor Only,
  International, Accidental Damage, or **Other (Custom)**, which
  reveals a text field for your own type name.
- **Currency** — the currency for this warranty's price. It defaults
  to your currency setting; a warranty priced in a different currency
  is excluded from the Total Value card on the status dashboard.
- **Purchase Price** (optional): the price paid for the product,
  not the cost of the warranty; for a warranty that came included
  with a product, enter the product's price. Feeds the Total Value
  statistic. The help icon next to the label explains this in the
  form itself.
- **Notes** (optional) — free text; notes are searchable.

### Tab 3 — Documents (file icon)

- **Invoice**: the **Scan invoice** button here reads the invoice
  with OCR and pre-fills the form (see Scan the invoice first
  above). To attach it manually, three ways: **Choose File** (upload a
  PDF or image, stored locally), **Store in Paperless-ngx** (when the
  integration is enabled — pick the storage radio, then
  **Browse Paperless-ngx Documents** to link an existing document),
  or **Or Link to Invoice URL** (paste an external link).
- **Product Manual** (optional) — same three options as the invoice.
- **Files (Optional)**: PDFs, images, or ZIP/RAR archives of extra
  files, uploaded or linked by URL. These are "other" documents:
  owner/admin-only even in global view.

### Tab 4 — Tags (tag icon)

- **Search or add new tag** — type to filter existing tags, or type a
  new name to create one on the spot. Click a tag to attach it;
  attached tags show above the field.
- **Manage Tags** — opens the tag manager (see Organizing below).

### Tab 5 — Summary (checkmark icon)

Reviews everything before you commit: Product Information, Warranty
Details, Documents, and Tags. Click **Add Warranty** to save. The new
card appears in your list immediately.

Watch the whole flow:

![Adding a warranty, start to finish](images/add-warranty.gif)

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/edit.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/edit.svg" width="20" alt="edit icon"></picture> Editing a warranty

Click the **pencil (Edit)** icon on a card. The edit form has the same
five tabs as the add form, pre-filled, plus per-document
**Delete Photo** / **Delete Invoice** / **Delete Manual** /
**Delete Files** buttons in the Documents tab. In the edit form the
product photo lives in the Documents tab, where the same three ways
to set it apply (upload, Take Photo, or paste a photo URL). Click
**Save Changes** to apply, or **Cancel** to discard.

If you change the expiration date, duration, or lifetime status, the
Warranty Details tab shows an optional reason field for that change.
Saving records the previous value, new value, editor, time, and reason
in the warranty's expiry history. Claims do not move expiration dates
automatically; edit the warranty itself when coverage changes.

![Edit warranty form](images/edit-warranty.png)

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/th-large.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/th-large.svg" width="20" alt="th-large icon"></picture> Warranty cards — what you see, and what each button does

Each card shows: the product name, **Age** (time since purchase),
**Warranty** (duration), **Warranty Ends** (expiration date),
**Price**, **Vendor**, and a bottom bar with either **days remaining**
or the status. Clicking the photo thumbnail opens the full-size image.

Cards always show a **Notes** link. It opens the warranty notes and
the team note thread; when team notes exist, the link shows their
count. Anyone who can view the warranty can add a team note, and each
entry shows who added it and when. Team notes default to newest
first, and the notes modal has a sort control to switch between
Newest first and Oldest first. The warranty's own notes field
stays editable only by the owner or an admin. A team note can be
deleted by its author, the warranty owner, or an admin.

When a warranty has recorded expiry changes, a small history badge
appears next to **Warranty Ends**. Click it to see the expiry history:
previous value, new value, editor, time, and the reason when one was
given. The same history appears in the Edit Warranty modal and on the
Status page.

Status colors (highest precedence first: Archived, then Void, then the
date-based status):

- <img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/circle-green.svg" width="14" alt="circle-green icon"> **Active** — green header, days remaining shown.
- <img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/circle-orange.svg" width="14" alt="circle-orange icon"> **Expiring Soon** — orange header, inside your "Expiring Soon
  Days" window (default 30 days, set in Settings).
- <img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/circle-red.svg" width="14" alt="circle-red icon"> **Expired** — red header. A warranty that expires *today* still
  counts as active, not expired, everywhere (list, dashboard,
  notifications).
- <img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/circle-purple.svg" width="14" alt="circle-purple icon"> **Void** — purple header and a **Void** bar; the warranty stays
  in the list but is excluded from totals, counts, the timeline, and
  expiry notifications.
- <img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/circle-gray.svg" width="14" alt="circle-gray icon"> **Archived** — kept for reference, excluded from the active
  views; find archived items with the Archived filter.

The card header actions (in the Archived filter view, Archive becomes Unarchive). In grid view, only Claims and Edit sit in the header; Archive, Void, Duplicate, and Delete live in the overflow menu (the ⋯ button), so product names get the full header width. In list and table views, every action is an icon in the header, left to right:

![Grid view card with the overflow menu open](images/grid-menu-2026.png)

| Icon | Button | What it does |
| --- | --- | --- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/clipboard-list.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/clipboard-list.svg" width="16" alt="clipboard-list icon"></picture> | **Claims** | Opens the warranty's claims (see Claims below). |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/edit.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/edit.svg" width="16" alt="edit icon"></picture> | **Edit** | Opens the edit form. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/archive.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/archive.svg" width="16" alt="archive icon"></picture> | **Archive** | Asks for confirmation, then archives the warranty. Archived items are not deleted; use the Archived filter to find them again. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/box-open.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/box-open.svg" width="16" alt="box-open icon"></picture> | **Unarchive** (archived view) | In the Archived filter view, the archive button becomes Unarchive, restoring the warranty to the main list. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/ban.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/ban.svg" width="16" alt="ban icon"></picture> | **Void / Unvoid** | Marks the warranty void (or restores a voided one). Voiding never changes the expiration date. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/copy.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/copy.svg" width="16" alt="copy icon"></picture> | **Duplicate** | Opens the Add Warranty form prefilled with this warranty's details (name, dates, price, vendor, model, serial numbers, type, notes and tags), so a second, similar warranty takes seconds. Photos, documents and claims are not copied. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/trash.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/trash.svg" width="16" alt="trash icon"></picture> | **Delete** | Asks for confirmation ("Are you sure? This action cannot be undone") and permanently deletes the warranty and its documents. |

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/file-alt.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/file-alt.svg" width="20" alt="file-alt icon"></picture> Exporting one warranty, and QR codes

Every warranty card's overflow menu (grid, list, and table views)
has an **Export** submenu for that single warranty:

- **Export PDF**: a printable summary with the warranty details,
  claims, document list, product photo, and its QR code.
- **Export Excel**: `Warranty`, `Claims`, and `Documents` sheets.
- **Export CSV**: one row, same columns as the bulk CSV export.
- **Export ZIP**: the CSV, PDF, and Excel files plus the QR code
  image and the warranty's local documents and photos in one
  archive. Paperless-ngx originals are listed in the archive, not
  downloaded.

![Export submenu on a warranty card](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/single-warranty-export-desktop.png)

![Export submenu on mobile](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/single-warranty-export-mobile.png)

Under Global view, exports of other users' warranties leave out
their private "other" documents and claim records, matching what
you can see in the app.

### QR code for a warranty

**Show QR code** in the same menu opens the warranty's QR code. It
links straight to that warranty, so scanning it with a phone opens
the warranty after sign-in. Owners and admins land in the edit form;
other users viewing under Global view land in the read-only notes
view, matching what they are allowed to change. The modal also offers **Copy link** and
**Download PNG**, handy for printing a label for the product or its
box. On a home network, the link uses the address you reached
Warracker on, so phone scans over your LAN work without extra
configuration.

![QR code modal with Copy link and Download PNG](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/qr-code-modal-desktop.png)

### Scan QR in the app

The **Scan QR** button in the warranties header opens an in-app
scanner: point the camera at a Warracker QR label, or upload an
image of one, and the warranty opens without leaving the page.
Camera scanning needs a browser with `BarcodeDetector` support
(Chrome and Edge qualify; where it is missing, the scanner explains
that and image upload still works).

![Scan QR button in the warranties header](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/scan-qr-header-desktop.png)

![Scan QR button in the mobile header](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/scan-qr-header-mobile.png)

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/search.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/search.svg" width="20" alt="search icon"></picture> Searching, filtering, and sorting

Above the list, left to right:

- **Search box** — filters as you type (with a **× Clear search**
  button once text is entered). It matches product name, model,
  vendor, notes, tags, and serial numbers.
- **Filter** (funnel icon) — opens a popover with four dropdowns:
  **Status** (All Status, Active, Expiring Soon, Expired, Void,
  Archived), **Tag**, **Vendor**, and **Warranty Type**. Click
  **Apply** to filter, **Clear** to reset. A dot on the Filter button
  shows when a filter is active.

  ![Filter popover](images/filter-popover.png)

- **Sort** (sort icon) — orders the list by **Expiration Date**
  (default), **Purchase Date**, **Age**, **Product Name**, **Vendor**,
  or **Warranty Type**.

  ![Sort popover](images/sort-popover.png)

- **Refresh** (circular arrow, next to Add New Warranty) — reloads
  the list from the server.
- **Previous / Next** — pages through the list when there are more
  warranties than fit on one page.

Watch filtering in action — here, narrowing the list to voided
warranties only:

![Filtering to void warranties](images/filter-void.gif)

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/tags.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/tags.svg" width="20" alt="tags icon"></picture> Organizing

### Tags

Click **Tags** in the toolbar to open the tag manager:

- **New tag name** + **color picker** + **Add Tag** — creates a tag.
  Tags have colors, so a card's tags are recognizable at a glance.
- **Existing Tags** — the tags already defined, with edit/delete
  options.

Tags are also managed from inside the add/edit forms
(**Manage Tags** button on the Tags tab), and attached to a warranty
from that same tab.

![Manage Tags](images/tags-manage.png)

### Views

**View** (eye icon) switches how the list is rendered — your choice is
remembered, and it is also the **Default View** setting in Settings:

- **Grid** — cards (default).
- **List** — compact rows.
- **Table** — columns for Product, Purchase Date, Expiration, Status,
  and Actions.

![Table view](images/table-view.png)

![List view with product photo](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/list-view-photo.png)

### Dark mode

The interface also has a dark theme, switched with the **Dark Mode**
toggle in Settings → Preferences. The same views in dark mode:

![Grid view, dark mode](images/dashboard-grid-dark-2026.png)

![Table view, dark mode](images/table-view-dark-2026.png)

![Status dashboard, dark mode](images/status-dashboard-dark-2026.png)

### Scope: Personal vs Global

**Scope** (people icon) appears when the admin has enabled the global
view. **Personal** shows only your warranties; **Global** shows every
user's warranties. Other users' warranties are read-only for you, and
their claim/"other" documents are never shown to you.

### Archiving

Archive from the card's box icon. Archiving is reversible in spirit —
nothing is deleted — but there is no "unarchive" button: archived
warranties live under the **Archived** filter, and you can edit or
delete them from there.

### Void status

Void from the card's circle icon when a warranty's conditions are
broken before its expiration date — e.g. an unauthorized repair. The
warranty keeps its expiration date, stays visible with a purple Void
status, and drops out of every total, count, chart, and notification.
New claims cannot be added while it is void (existing claims stay
editable). Click the icon again (**Unvoid**) to restore it.

Example: a voided warranty (purple, Void) next to an active one:

![Void warranty example](images/void-status.png)

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/clipboard-list.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/clipboard-list.svg" width="20" alt="clipboard-list icon"></picture> Claims

Click the **document (Claims)** icon on a card. The claims window
shows the warranty (name, vendor, expiration, days remaining) and its
claims, each with its status badge, dates, description, resolution,
and documents.

Claims belong to the user who added the warranty: only that user can
create, edit or delete its claims. Admins can edit, archive or delete
anyone's warranty, but they cannot file claims on another user's
warranty; in global view, other users' claims are visible read-only.

New claims cannot be added to a voided warranty; unvoid it first.
Claims recorded before the void stay editable.

![Claim with documents](images/claim-documents-2026.png)

### Adding or editing a claim

**Add New Claim** (or **Edit** on an existing claim) opens the claim
form:

- **Claim Date** (required) — when you filed the claim.
- **Status** — Submitted, In Progress, Approved, Denied, Resolved, or
  Cancelled.
- **Claim Number** (optional) — the reference your vendor gave you,
  e.g. "CLM-2025-001".
- **Description** — the issue and reason for the claim.
- **Resolution** — what the vendor did (fill in later as the claim
  progresses).
- **Resolution Date** — when it was resolved.

**Save** stores the claim; **Cancel** discards it. **Delete** on a
claim removes it permanently.

![Add Claim form](images/claim-form.png)

### Claim documents

Each claim has a **Documents** section:

- **Upload file** dropdown + **Attach document** button — attach a
  file directly to the claim. (When Paperless-ngx is enabled, the
  dropdown also offers uploading to Paperless-ngx.)
- **×** next to a document — removes that document from the claim.
- Documents linked from Paperless-ngx show a Paperless badge; like
  other claim documents, they are visible only to the warranty's
  owner and admins, even in global view.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/chart-pie.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/chart-pie.svg" width="20" alt="chart-pie icon"></picture> Status dashboard

Open it from the header's **Status** link. It shows:

- **Stat cards** — Active, Expiring Soon, Expired, Total, Archived,
  and Void counts, plus **Total Value**. Clicking the **<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/info-circle.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/info-circle.svg" width="14" alt="info-circle icon"></picture>** on Total
  Value explains the rule: the sum of purchase prices of warranties
  that aren't archived or voided, counted in your default currency.
  Warranties with no currency set use your default currency;
  warranties priced in a different currency, and warranties without a
  price, are excluded (counted as 0).
- **Warranty Distribution** — donut chart of Active / Expiring Soon /
  Expired.
- **Expiration Timeline** — bar chart of expirations over time.
- **Recently Expired or Expiring Soon** — a table with its own
  search box, status filter, sortable columns (Product, Purchase
  Date, Expiration Date, Status), and **Export** button for a CSV of
  the filtered view.
- **Personal / Global toggle** (top right, when global view is
  enabled) and a **Refresh** button to reload the dashboard.

![Status dashboard](images/status-dashboard-2026.png)

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/file-csv.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/file-csv.svg" width="20" alt="file-csv icon"></picture> CSV import and export

**Data** (database icon) in the toolbar has three options:

- **Import** — opens a file picker for a CSV file or a Backup ZIP
  file. The CSV field reference is below.
- **Export** — downloads your warranties as a CSV file.
- **Backup ZIP** — downloads a ZIP archive with the warranty CSV,
  local document files, and restore metadata for your warranties.

### Backup ZIP

Backup ZIP is a per-user warranty backup. It includes the warranties
owned by the signed-in user, even when Global view is showing other
users' warranties.

![Backup ZIP in the Data menu](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/backup-zip-menu-desktop.png)

![Backup ZIP in the mobile Data menu](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/backup-zip-menu-mobile.png)

The ZIP contains `warranties.csv`, `manifest.json`, and local invoice,
manual, other document, product photo, and claim document files for
the exported warranties. Paperless-ngx documents are not copied into
the ZIP. The manifest records their Paperless IDs so Warracker can
relink them during import when the importing user is allowed to link
those documents.

To restore a Backup ZIP, use **Data → Import** and choose the ZIP
file. Warracker creates new warranties for the importing user. If a
product name and purchase date already exist, the
[duplicate resolution step](#duplicate-detection-on-import) asks how
to handle each match before anything is written, so nothing is
overwritten or copied without your choice. Import restores tags, serial numbers,
archived and voided state, local documents, claims, and claim
documents. Documents or Paperless links that cannot be restored are
reported as skipped.

Backup ZIP is not a full instance backup. It does not include users,
settings, team notes, expiration change history, custom tag colors,
or files that are not attached to an exported warranty. For a complete
instance backup, use the database and uploads backup in
[Backup and Restore](Backup-and-Restore). The ZIP is not encrypted,
so store it like other sensitive backups. Backup ZIP uploads follow
the configured upload limits.

### Duplicate detection on import

Importing a CSV or Backup ZIP previews the file first. When rows
match warranties you already have (same product name and purchase
date), or repeat inside the file itself, a **Resolve duplicate
warranties** step opens before anything is written. Each duplicate
shows the existing warranty and the incoming row side by side, with
four choices: **Keep existing** (skip the row, the default),
**Overwrite existing** (update it in place), **Choose fields**
(pick individual differing fields from either side), or **Keep
both** (import as a copy with a `(1)` suffix). Bulk buttons apply
one choice to every duplicate at once. Clean imports with no
duplicates go straight through with no extra clicks.

![Resolve duplicate warranties step during import](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/import-duplicates-desktop.png)

![Resolve duplicate warranties on mobile](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/import-duplicates-mobile.png)

This applies to Backup ZIP restores too: matching warranties are
resolved interactively instead of always getting a suffix, which was
the behavior before 1.1.0.

### Import field reference

| Field Name     | Format / Example                          | Required?                                              | Notes                                                                 |
|----------------|-------------------------------------------|--------------------------------------------------------|-----------------------------------------------------------------------|
| **ProductName** | Text                                       | ✅ Yes                                                  | Provide the name of the product.                                     |
| **PurchaseDate** | Date (`YYYY-MM-DD`, e.g., `2024-05-21`)   | ✅ Yes                                                  | Only ISO `YYYY-MM-DD` and named-month dates are accepted (15 Mar 2024, Mar 15, 2024, and variants); ambiguous numeric dates are rejected. |
| **WarrantyDurationYears** | Whole Number (`0`, `1`, `5`)              | ✅ Yes, if `IsLifetime` is `FALSE` and Months/Days are 0/blank. At least one duration field (Years, Months, Days) must be non-zero if not lifetime. | Represents the years part of the warranty. Can be combined with Months and Days. Maximum 999. |
| **WarrantyDurationMonths** | Whole Number (`0`, `6`, `18`)             | ✅ Yes, if `IsLifetime` is `FALSE` and Years/Days are 0/blank. At least one duration field (Years, Months, Days) must be non-zero if not lifetime. | Represents the months part of the warranty. Can be combined with Years and Days. There is no upper limit; values over 11 roll into years when the expiration date is calculated. |
| **WarrantyDurationDays** | Whole Number (`0`, `15`, `90`)              | ✅ Yes, if `IsLifetime` is `FALSE` and Years/Months are 0/blank. At least one duration field (Years, Months, Days) must be non-zero if not lifetime. | Represents the days part of the warranty. Can be combined with Years and Months. There is no upper limit; larger values roll into months when the expiration date is calculated. |
| **ExpirationDate** | Date (`YYYY-MM-DD`, e.g., `2031-10-08`)   | ❌ No (Optional)                                        | Use this if duration fields are 0 and `IsLifetime` is `FALSE`. Parsed like `PurchaseDate`: only ISO and named-month dates, ambiguous numeric dates rejected. |
| **IsLifetime**  | `TRUE` or `FALSE` (case-insensitive)       | ❌ No (Optional)                                        | If omitted, defaults to `FALSE`. If `TRUE`, duration fields are ignored. |
| **PurchasePrice** | Number (`199.99`, `50`)                    | ❌ No (Optional)                                               | Cannot be negative if provided.                                      |
| **SerialNumber** | Text (`SN123`, `SN123,SN456`)              | ❌ No (Optional)                                        | For multiple values, separate with commas. Exports use JSON encoding when a value itself contains a comma; the importer accepts both formats. |
| **ProductURL**   | Text (URL format)                         | ❌ No (Optional)                                        | Full URL to product page (optional field). https://producturl.com                           |
| **Vendor**       | Text                                      | ❌ No (Optional)                                        | Name of the vendor or seller where the product was purchased.        |
| **Tags**         | Text (`tag1,tag2`)                        | ❌ No (Optional)                                        | Use comma-separated values for multiple tags. Exports use JSON encoding when a tag itself contains a comma; the importer accepts both formats. |
| **Notes**        | Text                                      | ❌ No (Optional)                                        | Free-text notes stored with the warranty. Included in CSV exports, so re-importing an export restores them. |
| **Currency**     | Currency code (`USD`, `EUR`, `CAD`)       | ❌ No (Optional)                                        | Must be a supported currency code; unknown codes fall back to your preferred currency. Included in CSV exports. |
| **ModelNumber**  | Text                                      | ❌ No (Optional)                                        | Product model number. Included in CSV exports.                       |
| **WarrantyType** | Text                                      | ❌ No (Optional)                                        | Warranty type (e.g. manufacturer, extended). Included in CSV exports. |

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/globe.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/globe.svg" width="20" alt="globe icon"></picture> Languages

The interface is available in 21 languages, switched from
**Settings → Preferences → Language**. Warranty data itself (product
names, notes) is never translated — only the interface text.

### Supported languages

| Language | Code | Native Name | Notes |
|---|---:|---|---|
| <img src="https://flagcdn.com/16x12/sa.png" width="16" height="12" alt="SA"> Arabic | ar | العربية | *RTL Support* |
| <img src="https://flagcdn.com/16x12/dk.png" width="16" height="12" alt="DK"> Danish | da | Dansk | |
| <img src="https://flagcdn.com/16x12/cz.png" width="16" height="12" alt="CZ"> Czech | cs | Čeština | |
| <img src="https://flagcdn.com/16x12/de.png" width="16" height="12" alt="DE"> German | de | Deutsch | |
| <img src="https://flagcdn.com/16x12/gb.png" width="16" height="12" alt="GB"> English | en | English | *Default* |
| <img src="https://flagcdn.com/16x12/es.png" width="16" height="12" alt="ES"> Spanish | es | Español | |
| <img src="https://abs.twimg.com/responsive-web/client-web/1f1ee-1f1f7.4a41f56a.svg" width="16" height="12" alt="IR"> Persian | fa | فارسی | *RTL Support* |
| <img src="https://flagcdn.com/16x12/fr.png" width="16" height="12" alt="FR"> French | fr | Français | |
| <img src="https://flagcdn.com/16x12/in.png" width="16" height="12" alt="IN"> Hindi | hi | हिन्दी | |
| <img src="https://flagcdn.com/16x12/it.png" width="16" height="12" alt="IT"> Italian | it | Italiano | |
| <img src="https://flagcdn.com/16x12/jp.png" width="16" height="12" alt="JP"> Japanese | ja | 日本語 | |
| <img src="https://flagcdn.com/16x12/kr.png" width="16" height="12" alt="KR"> Korean | ko | 한국어 | |
| <img src="https://flagcdn.com/16x12/nl.png" width="16" height="12" alt="NL"> Dutch | nl | Nederlands | |
| <img src="https://flagcdn.com/16x12/pt.png" width="16" height="12" alt="PT"> Portuguese | pt | Português | |
| <img src="https://flagcdn.com/16x12/ru.png" width="16" height="12" alt="RU"> Russian | ru | Русский | |
| <img src="https://flagcdn.com/16x12/ua.png" width="16" height="12" alt="UA"> Ukrainian | uk | Українська | |
| <img src="https://flagcdn.com/16x12/cn.png" width="16" height="12" alt="CN"> Chinese (Simplified) | zh_CN | 简体中文 | |
| <img src="https://flagcdn.com/16x12/hk.png" width="16" height="12" alt="HK"> Chinese (Hong Kong) | zh_HK | 繁體中文 (香港) | |
| <img src="https://flagcdn.com/16x12/tr.png" width="16" height="12" alt="TR"> Turkish | tr | Türkçe | |
| <img src="https://flagcdn.com/16x12/pl.png" width="16" height="12" alt="PL"> Polish | pl | Polski | |
| <img src="https://flagcdn.com/16x12/il.png" width="16" height="12" alt="IL"> Hebrew | he | עברית | *RTL Support* |

### Language selection features

- **Auto-Detection:** Automatically detects browser language on first visit
- **User Preference:** Saves individual language choice to user profile
- **Native Names:** Dropdown displays language names in native scripts for clarity
- **Instant Switching:** Change languages in real-time without page reload

![Dashboard in Danish](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/danish-dashboard.png)

![Danish selected in Settings](https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/danish-settings.png)
