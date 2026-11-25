# Paperless-ngx Integration

Warracker can store and manage documents directly in Paperless-ngx,
instead of (or alongside) local file storage. Invoices, manuals,
product photos, and claim documents can all live in Paperless-ngx and
stay linked to the right warranty.

## Contents

- [What it does](#what-it-does)
- [Setup](#-setup)
- [Attaching Paperless documents to a warranty](#-attaching-paperless-documents-to-a-warranty)
- [The Paperless document browser](#-the-paperless-document-browser)
- [Claim documents in Paperless-ngx](#-claim-documents-in-paperless-ngx)
- [Access rules](#-access-rules)

## What it does

- Upload a document to Paperless-ngx from Warracker and link it to a
  warranty, manual, photo, or claim.
- Search your Paperless-ngx library from Warracker and link existing
  documents to a warranty.
- Documents uploaded through Warracker are titled after the
  warranty's product name, for example `<Product> - Invoice`,
  `<Product> - Manual`, or `<Product> - Claim document` — so they are
  easy to find later in Paperless-ngx itself.

Example: a claim's Documents section showing local files and one document linked from Paperless-ngx:

![Claim documents including a Paperless link](images/claim-documents-2026.png)

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/cog.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/cog.svg" width="20" alt="cog icon"></picture> Setup

In **Settings → Admin Settings → Paperless-ngx Integration**
(admins only):

1. **Enable Paperless-ngx Integration** — turns the feature on.
2. **Paperless-ngx URL** — your Paperless-ngx instance address.
3. **API Token** — generate it in Paperless-ngx under
   Settings → API Tokens, and paste it here.
4. **View Documents in Warracker** — on: Paperless documents open
   inside Warracker; off: they open in the Paperless-ngx UI.
5. Verify with **Connection Testing**: **Test Connection**
   (reachability + credentials), **Debug Config** (what Warracker
   thinks is configured), and **Test Upload** (push a test document
   through). All three are admin-only.

Once enabled, non-admin users automatically see the browse and link
sections in the add/edit forms — the enabled flag is exposed to
signed-in users through a dedicated status endpoint, so no admin
action is needed per user.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/file-alt.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/file-alt.svg" width="20" alt="file-alt icon"></picture> Attaching Paperless documents to a warranty

In the add/edit form's **Documents** tab, the Invoice and Manual
sections gain a storage choice when the integration is enabled:

- **Store Locally** — the classic upload, kept on Warracker's disk.
- **Store in Paperless-ngx** — uploads the file to Paperless-ngx
  (titled `<Product> - Invoice` / `<Product> - Manual`) and links it.

Either way, **Browse Paperless-ngx Documents** lets you link a
document that already exists in Paperless-ngx instead of uploading.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/search.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/search.svg" width="20" alt="search icon"></picture> The Paperless document browser

Clicking **Browse Paperless-ngx Documents** opens the browser:

![Paperless document browser](images/paperless-browser.png)

- **Search documents by title, content, or tags** + **Search** —
  full-text search across your Paperless-ngx library.
- **Show All** — lists everything (within your access scope, below).
- **All Document Types** — filter to PDF Documents, Images, or
  Archives.
- **All Tags** — filter by Paperless-ngx tag.
- **Previous / Next** — pages through results.
- Select a document, then **Select Document** to link it to the
  warranty. The linked document's name appears in the form, with a
  **×** to clear the selection.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/paperclip.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/paperclip.svg" width="20" alt="paperclip icon"></picture> Claim documents in Paperless-ngx

Claim documents work the same way: in a claim's Documents section,
the **Upload file** dropdown offers uploading to Paperless-ngx when
the integration is on, and the document is titled
`<Product> - Claim document`.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/dark/lock.svg"><img src="https://raw.githubusercontent.com/wiki/sassanix/Warracker/images/icons/lock.svg" width="20" alt="lock icon"></picture> Access rules

- Paperless documents are **tracked per user**: search results are
  scoped to documents you own or already reference, and linking a
  document owned by someone else is rejected (a `403` error).
- The **first user to link** a document nobody owns or references
  yet becomes its owner in Warracker, unless **Restrict Pre-Existing
  Documents to Admins** is on. With that setting on, standard users
  cannot claim pre-existing unowned documents.
- **Admins are unscoped** — they see the whole Paperless-ngx
  library.
- **Claim documents and "other" documents are owner/admin-only**,
  even when the global warranty view is enabled — global view never
  exposes another user's claim files.
- The Paperless **debug endpoints are admin-only**.

One honest limitation: with strict ownership off, a Paperless-ngx
document that was never uploaded or linked through Warracker can be
claimed by the first Warracker user who links it. Turn on **Restrict
Pre-Existing Documents to Admins** to close that path for standard
users. Fully per-user Paperless-ngx tokens remain a planned feature,
not yet built.
