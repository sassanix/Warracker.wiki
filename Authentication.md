# Authentication

## Local accounts

Warracker supports traditional local accounts with username and
password. The first account created becomes the admin. Password reset
uses a token-based flow.

## OIDC single sign-on

Warracker supports OIDC/SSO with providers such as Google, GitHub, and
Keycloak. In OIDC-only mode, the login page can redirect straight to
the identity provider instead of showing a login screen.

- The first OIDC user becomes both owner and admin, matching local
  registration.
- The current owner keeps admin access regardless of admin-group
  membership; after ownership transfers, the former owner follows
  normal admin-group synchronization on their next login.

## Global view

Authenticated users can view global warranty data when the admin
enables the global view, with role-based permissions. Global view
covers warranty data; Paperless document access is separately
ownership-gated (see [Paperless-ngx](Paperless-ngx)).
