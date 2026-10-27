# Settings

Open Settings from the user menu (top right). The page is divided into
your own sections, plus an Admin Settings section that only admins see.

![Settings page, Account Settings section](images/settings.png)

## Account Settings

Edit your profile: first name, last name, and email. Click Save Changes
to apply.

## Preferences

- **Language:** your preferred interface language (20 languages
  available).
- **Dark Mode:** switch between the light and dark themes.
- **Default View:** how warranties are shown by default: grid, list,
  or table view.
- **Currency Symbol and Position:** the symbol displayed for prices,
  and whether it appears on the left or right of numbers.
- **Expiring Soon Days:** how many days before expiration a warranty
  counts as "Expiring Soon".
- **Date Format:** how dates are displayed throughout the app.

## Notification Settings

- **Notification Channel:** Disabled, Email, Apprise, or Both.
- **Email Settings:** notification frequency (daily, weekly, or
  monthly), time of day (24-hour format), and timezone.
- **Apprise Settings:** the same frequency, time, and timezone
  controls for Apprise push notifications to 100+ services (Discord,
  Slack, and more).
- Each threshold notifies once; alerts do not repeat daily.

## Security

Change your account password from the Security section.

## Danger Zone

Delete Account permanently deletes your account and all of its data.
This cannot be undone.

## Admin Settings (admins only)

- **Admin Actions:** refresh the user list, check admin status, view
  users, test the API, trigger notifications on demand, and check the
  notification scheduler status.
- **Site Settings:** Global View Enabled, and Global View Admin Only
  (restricts global view access to administrators; requires Global
  View to be enabled).
- **OIDC SSO Configuration:** enable OIDC login, OIDC-only login mode
  (hides the username/password form), skip login screen (in
  OIDC-only mode, redirect straight to the provider), provider name,
  client ID and secret, issuer URL, scope, and the admin group (the
  group whose members get admin privileges; blank disables it).
- **Paperless-ngx Integration:** enable the integration, Paperless-ngx
  URL, API token (generated in Paperless-ngx under Settings, API
  Tokens), view documents inside Warracker, and connection testing
  (test connection, debug config, test upload). See
  [Paperless-ngx](Paperless-ngx).
- **Apprise Notifications (site level):** site-wide Apprise settings,
  including whether notifications cover only the admin's warranties,
  plus current status and supported services.
- **Audit Trail:** a log of recent changes made by administrators and
  users.
- **Transfer Ownership:** transfer application ownership to another
  admin user. This is irreversible: you become a regular admin and the
  new owner has ultimate control.
- **User Management:** the users list, editing a user (including
  granting or revoking admin privileges), and deleting a user.
