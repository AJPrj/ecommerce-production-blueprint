# Staff passwords

Staff in all seven operational roles can change their own password at
`/admin/security`, also linked as **Change password** in the staff sidebar.
The operation requires the current password, a different new password of at
least 15 Unicode characters and at most 72 UTF-8 bytes, and browser confirmation.
Passwords are not trimmed. Password managers and paste remain supported.

New staff accounts have `password_change_required=true`. Flyway V74 also marks
existing staff accounts because their passwords may still be administrator-assigned.
After normal password and email-code verification, the frontend directs these
accounts to the password form before loading capabilities or workspace data.
The server independently denies other requests with HTTP 403 and problem code
`PASSWORD_CHANGE_REQUIRED`. Only session identity, CSRF, sign-out and the password
change endpoint remain accessible until completion. Active sessions discover the
restriction on their next request; the frontend updates its session state from
this error as well as from `/auth/me`.

`POST /api/v1/admin/me/password` accepts `currentPassword` and `newPassword`.
It requires a verified staff session and the existing session-bound CSRF token.
The service locks the active account row and checks current database staff roles.
Attempts have separate persistent IP/account throttle budgets: 20 per IP and 10
per account per fixed 15-minute window. A successful change returns 204 with
`Cache-Control: no-store`, clears the required-change flag, advances `auth_version`,
deletes recovery links and pending login challenges, records `STAFF_PASSWORD_CHANGED`
and signs out the current session. Other sessions fail their next authorization
version check. Audit entries contain no password or hash.

Email-only recovery is **disabled for all staff accounts**, including accounts
that also have the CUSTOMER role. Staff login sends its verification code to the
same mailbox; allowing that mailbox to reset the password would let mailbox
control alone satisfy both login steps. Public recovery now requires an active
CUSTOMER account with no other roles. Both token issuance and consumption enforce
this rule against current database roles while locking the account row. This
rejects previously issued staff links, customer links after staff access is
granted, and queued customer requests whose account becomes staff before issuance.
Requests retain the generic accepted response and send no staff recovery email.

**Forgot password?** on staff sign-in explains this restriction and directs the
person to the store owner/system administrator for independently verified manual
recovery. Legacy `?staff=1` reset pages remove the token fragment and show guidance
instead of a password form. The parameter is presentation only: removing it or
calling the public APIs directly cannot bypass the server's role checks.
Authenticated changes using the current password remain available to all staff.

An automated administrator reset endpoint, recovery codes and an independent
factor such as a passkey or authenticator app are not implemented by this fix.
Forgotten staff passwords need operator recovery with identity proof independent
of the mailbox. Do not weaken this rule by treating an email request or an emailed
login code as sufficient recovery proof, or by recreating privileged accounts
through the customer registration flow.

## Rollout

Deploy the matching backend and frontend, apply V74, and update all backend
replicas before admitting staff traffic. Older backends do not enforce the new
restriction. Existing staff must replace their password once after this migration.
No customer accounts without staff roles are flagged. No password values are
backfilled or exposed, and role grants stay unchanged. Existing recovery settings
apply to customer-only recovery. Staff password changes do not depend on the
recovery feature being enabled. SMTP delivery for staff login remains a separate
deployment acceptance check with a controlled mailbox.

The recovery restriction requires updating **all backend replicas**; an older
replica with staff email recovery enabled can still accept a staff token. No
additional schema migration is required for the restriction: the backend rejects
old links even when their stored token version is current. Deploy the matching
frontend guidance alongside it. No hosted settings or live identities are changed
by the local implementation.
