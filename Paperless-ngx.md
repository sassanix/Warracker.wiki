# Paperless-ngx Integration

Warracker can store and manage documents directly in Paperless-ngx,
instead of (or alongside) local file storage.

## What it does

- Upload a document to Paperless-ngx from Warracker and link it to a
  warranty, manual, photo, or claim.
- Search your Paperless-ngx library from Warracker and link existing
  documents to a warranty.
- Documents uploaded through Warracker are titled after the
  warranty's product name, for example `<Product> - Invoice`,
  `<Product> - Manual`, or `<Product> - Claim document`.

Example: a claim's Documents section showing local files and one document linked from Paperless-ngx:

![Claim documents including a Paperless link](images/claim-documents.png)

## Access rules

- Paperless documents are tracked per user: search results are scoped
  to documents you own or already reference, and linking a document
  owned by someone else is rejected.
- Claim documents and "other" documents are owner/admin-only, even
  when the global warranty view is enabled.
- The Paperless debug endpoints are admin-only.

## Setup

Connect Warracker to Paperless-ngx from the admin settings with your
Paperless-ngx URL and API token. The Paperless enabled flag is also
available to signed-in users through a dedicated status endpoint, so
non-admin users see the browse and link sections once the integration
is enabled.
