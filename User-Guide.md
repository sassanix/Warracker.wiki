# User Guide

## Accounts and roles

- The first account created in the system automatically becomes the
  admin account.
- The admin can manage other users, assign roles, and has full system
  permissions.
- Regular users can only manage their own warranties unless granted
  additional privileges by the admin.

## Adding a warranty

1. Click **Add Warranty** and fill in the product details.
2. Enter the purchase date and warranty duration.
3. Optionally upload a receipt or other documentation.
4. Click the **Add Warranty** button.

The add form walks through Product, Warranty, Documents, Tags, and Summary steps:

![Add New Warranty form](images/add-warranty.png)

## Managing warranties

- Use the search box to filter warranties by product name, serial
  number, vendor, tags, and more.
- Click the edit icon to modify warranty details.
- Click the delete icon to remove a warranty.
- A warranty that expires today is still counted as active (not
  expired) across the dashboard, warranty lists, and expiry
  notifications.

## Organizing

- **Tags:** organize warranties with custom tags, including
  admin-managed and user-specific tags.
- **Archiving:** archive expired or unused warranties while keeping
  the records accessible.
- **Void status:** a warranty can be marked void when its conditions
  are broken before the expiration date, without deleting the item or
  changing its expiration date. Voided warranties stay in the list
  with a Void status and are excluded from totals and counts.
- **Status dashboard:** charts, statistics, Total Value (in your
  default currency), and CSV export of the filtered view.

Example: a voided warranty (purple, Void) next to an active one:

![Void warranty example](images/void-status.png)

## Claims

Warranty claims are managed end-to-end with statuses, dates,
resolutions, and full lifecycle visibility. Claims can carry
documents: attach a file directly, or upload it to Paperless-ngx and
link it.

Example claim with attached documents, including one linked from Paperless-ngx:

![Claim with documents](images/claim-documents.png)

## CSV import and export

Use **Data** > **Import** to import warranty data from CSV, and the
export actions to download your data. Exports include every field
(notes, currency, model, warranty type), so a re-import restores your
data exactly. Required import fields are the product name and purchase
date (ISO format `YYYY-MM-DD`), plus a duration (years, months, or
days) unless the warranty is lifetime. The full field reference is in
the [Usage section of the
README](https://github.com/sassanix/Warracker#usage).
