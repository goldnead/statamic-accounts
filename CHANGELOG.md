# Changelog

## 0.6.0 — 2026-11-30

Minor because `accounts:purge` has a new exit code (`FAILURE` when a deletion throws).

### Fixed

- Deletion request: if the "deletion scheduled" mail cannot be sent, the request is removed again and the error reaches the caller. Before, the open request stayed and a retry returned it without a mail, so the person never got the withdraw link.
- Deletion purge: a failing mail, event listener or ledger entry after the commit no longer aborts the run with a misleading "stays scheduled" log. Each step is logged as an error on its own; the account is deleted and the request completed.
- Email change: a failing notice to the old address after a confirmed change no longer ends in an error page and no longer swallows the `EmailChanged` event. It is logged as an error.
- `accounts:purge` counts the deletions that threw and keeps going with the rest. When some failed, it prints how many did not go (`purged` and the new `purge_failed` message) and exits with `FAILURE`. Before, it exited with `SUCCESS` and only logged the errors.
- Resending the verification mail to an address that is already confirmed shows "already confirmed" as an error. Before, it showed "verification sent" and sent nothing.
- Withdrawing a deletion or an email change that is no longer open shows an error ("There is nothing to withdraw."), not a success message.
- A confirmed deletion or email change that comes back after its confirmation window has expired shows an error ("The confirmation has expired. Start the action again.") instead of landing silently on the page.
- The wiring page logs a warning when it cannot read the core mail list, the automation count or the webhook count. The page still shows them as unknown or empty, as before.

### Upgrading

- No migration, no new config key, Control-Panel bundle unchanged. Three new translation keys in `lang/de` and `lang/en`: `confirmation_expired`, `nothing_to_withdraw`, `purge_failed`.
- Exit code: `accounts:purge` now returns `FAILURE` when a deletion throws. If a scheduler or monitor treats a non-zero exit as an alert, it will alert on those runs.

## 0.5.1 — 2026-10-17

### Changed

- Settings: the addon now declares `settingsNavParent()` (`[section, name]` of its own Control Panel navigation entry). With statamic-brand-context 1.16 or newer its settings show as the sub-item "Einstellungen" under that entry; addons without a navigation of their own share one "Addon-Suite" page under Settings. Older brand-context versions ignore the method and keep the previous layout.

### Upgrading

- No migration, no new config key.

## 0.5.0 — 2026-10-08

Found while walking through account deletion on adriangoldner.com: buyers who sign in by link
could not confirm, and the subscription blocker spoke in handles.

### Added

- **A code instead of the password.** The confirmation page offers "send a code by email
  instead" to an account that has a password (`?by=code`, `statamic.accounts.confirm.code`),
  with a way back. Accounts created for a buyer carry a placeholder password nobody knows;
  core would only ask for that. Core's confirmation accepts the mailed code from any
  account and still checks it.

### Fixed

- **The subscription blocker names the product.** It showed the handle
  (`offer:choiraccelerator-raten`); it now asks payments' catalogue for the name
  (also for offers) and keeps the handle only when there is none.
- **The portal address in the "deletion blocked" mail is a link** (it was plain text).

## 0.4.0 — 2026-10-07

Deleting an account on adriangoldner.com still left certificates, coaching rooms, the inbox,
seats and funnel visits behind, asked for the same click twice, and confirmed on a page in
Control Panel style.

### Added

- **certificates**: export and erasure of the certificates issued to the user, PDFs included.
- **clientrooms**: export and erasure of the rooms held for the address or owned by the user,
  with sittings, tasks, answers and documents. Deleted through the room model when installed,
  so the asset files go too.
- **inbox**: export and erasure of the conversations with the address, their mails and
  attachment files (Statamic's copy only; the mail server is not touched).
- **offers**: export and erasure of seats held by the address. A pool the person bought is
  deleted when nobody else is seated in it, otherwise kept for the others without the buyer's
  name and address and with a new management link.
- **funnels**: export and erasure of visits under the address, their steps and funnel mails.
- **Confirmation page in the site's look**: `statamic.accounts.confirm`
  (`/!/statamic-accounts/confirm`), for `statamic.users.elevated_sessions_url`. Password or
  mailed code, posting to core's own confirmation. View `accounts::confirm` extends
  `accounts::layout`, which a site overrides.

### Changed

- **No second click after the confirmation.** Deleting and changing the address without an
  elevated session used to come back to the form after confirming, and the button had to be
  pressed again. The action now waits in the session (30 minutes) and runs once the
  confirmation returns (`statamic.accounts.resume`), then goes where the form would have.
- The export leaves out `manage_token` like other tokens.

## 0.3.0 — 2026-10-07

Deleting an account on adriangoldner.com left the newsletter subscription, the free downloads
and the course progress behind.

### Added

- **marketing**: export and erasure of list subscriptions (newsletter and every other list), the
  campaign mails sent to them with opens and clicks, and the frequency-cap log, by normalised
  address across brands. Deleted, not unsubscribed. The suppression list stays untouched.
- **lead-magnets**: export and erasure of the free-download grants requested with the address and
  their download log. The access grant lead-magnets writes into entitlements goes with the
  entitlements eraser, as before.
- **courses**: export and erasure of enrolments, lesson progress and progress events under the
  user id, and course team seats the person holds or owns.

## 0.2.0 — 2026-09-25

Findings from the ChoirLive end-to-end check.

### Added

- **"Your password was changed"** (`password_changed`, slug `accounts-password-changed`, in the
  email-templates registry, editable in the CP). Sent to the account's address after any change
  of the password: Statamic's profile form (which fires no event of its own), the Control Panel,
  a reset link, the host's own code. Watched at `UserSaving`/`UserSaved` (Eloquent: the model's
  dirty state; file users: the hash stored on disk). New accounts are not told. New config key
  `password_change.notify` (default `true`), also on the settings screen.
- Event `PasswordChanged` (`accounts.password.changed`): a trigger in automations and
  webhook-manager and a row on the Wiring screen. Payload `user_id`, `email`, `name`, never the
  password. Ledger entry `accounts.password_changed`.
- **Change of address, told before it happens:** `email_change_requested`
  (slug `accounts-email-change-requested`) goes to the current address as soon as a new one is
  entered. Until now the old address heard of it only after the new one was confirmed, which is
  too late when a taken-over session moves the account. Same switch as before,
  `email_change.notify_old_address`.

### Checked

- The notice after confirmation (`email_changed`) was sent all along, for file and Eloquent users
  (new test `the_old_address_hears_of_the_change_with_eloquent_users`).

### Upgrading

- No migration. Two new template slugs; sites that import templates run
  `php please email-templates:import` again to get them as editable entries.

## 0.1.1 — 2026-09-25

- `export.throttle` is applied: the customer's download is limited per person
  (`max,minutes`, default 3 per 60 minutes), read per request through the named rate
  limiter `accounts-export`. Before, the setting was not read and the route was
  unlimited.
- `export.enabled = false` switches off only the customer's download, as the README
  says. The Control Panel export for admins with `export account data` stays, so a
  request under Art. 15 GDPR can always be answered.

## 0.1.0 — 2026-09-25

First version.

- Email verification for frontend users: signed link with an address hash, "send again"
  form (`accounts:verify_notice`), `accounts.verified` middleware, mail after core's
  registration.
- Changing the address with confirmation (`accounts:change_email_form`): the new address
  becomes active only once its link is opened; the old address is told.
- Account deletion with a grace period (`accounts:delete_form`, default 14 days), a
  withdraw link in the mail, daily `accounts:purge`, `AccountDeleting` hook before and
  `AccountDeleted` after.
- Personal data export as a ZIP with one JSON file per contributor; contract
  `ContributesPersonalData`; shipped contributors for the account, payments,
  entitlements, leadhub, notifications and teams.
- Customer overview in the Control Panel with payments, subscriptions, access grants,
  teams and history; "Sign in as" through core's impersonation, recorded in activity and
  attributed through identity-contracts.
- Wiring screen: events, mail templates, listening automations and webhooks, installed
  siblings, export contributors.
- Every event is an automation trigger and a webhook trigger when those addons are
  installed. Every mail is an email-templates slug with a shipped default.
- Settings through brand-context's settings layer.
- Works with file and Eloquent users.
- Deleting erases, not only the user: contract `ErasesPersonalData` with erasers for
  entitlements, teams, leadhub, notifications, activity (through `activity:anonymize`)
  and this addon's own requests; payments and invoices are kept (§ 147 AO, § 14b UStG)
  and reported. The deletion record keeps what was deleted, anonymised and kept.
- A running subscription blocks the deletion with a link to the customer portal, or,
  with `deletion.active_subscriptions = cancel`, is cancelled through payments. Being
  the only owner of a team with other members blocks it too.
- Changing the address, deleting and exporting ask for Statamic's elevated session
  instead of a password field, and are closed during an impersonation.
- Scheduling a deletion in the Control Panel needs core's `delete users`; a super admin
  only by a super admin.
- Entries written during an impersonation name the admin as actor.
- Statuses, intervals, sources, roles and activity types in the customer overview are
  translated.
- `deletion.grace_days` is at least 1.
- The five mails register with email-templates' template registry (occasion, event,
  placeholders with examples, defaults). The wiring screen lists Statamic's and
  Laravel's own account mails next to them.
- A due deletion that something blocks becomes `blocked`: one mail with the reasons and
  a withdraw link, event `AccountDeletionBlocked`, marked in the Control Panel, retried
  daily. Blocked and overdue requests can be withdrawn.
- The `cancel` policy cancels subscriptions right before the erasure, not at the
  request. `AccountDeleting` fires after a successful erasure, inside the transaction
  that also deletes the user.
- Withdrawing (deletion, address change) and every export are closed during an
  impersonation. This addon's ledger entries carry ids only, no addresses; deletion
  rows keep no name. Blockers are phrased in the third person in the Control Panel,
  with the portal URL as a link. A site that turns elevated sessions on without the
  confirmation route gets a 403 instead of a 500.
- The purge checks that the user is really gone (a `UserDeleting` veto, a user file
  that could not be removed) and otherwise rolls back: no `completed`, no last mail.
  A subscription cancelled before a failed run is recorded (request meta, ledger
  `accounts.subscriptions_cancelled`) and named when the request is withdrawn. The
  blocked state is saved only after its mail went out; the blocked mail says how long
  its button works. A request whose account is already gone is logged, not closed
  silently. The customer list shows since when a deletion is blocked.
- One confirmation mail: `verification.mail = auto` sends Laravel's `VerifyEmail`
  (`core-verify-email`) for `MustVerifyEmail` models and this addon's mail otherwise;
  Laravel's `Verified` event becomes `EmailVerified`.
