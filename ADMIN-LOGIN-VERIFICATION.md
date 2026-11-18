# Admin email verification

All Seller Desk roles require a password followed by a six-digit email code:
`ADMIN`, `FULFILLMENT`, `RETURNS`, `REFUNDS`, `SUPPORT`, `FINANCE` and `REPORTING`.
The recipient is the staff account's registered email, never the order-alert
recipient. Customer password login and registration retain their existing flow.
Accounts with both customer and staff roles must use Admin sign in.

## Brevo configuration and rollout

The implementation reuses the existing `SMTP_*` connection, including Brevo.
No Brevo API key, hosted template or provider-account change is required.
The sender defaults to `ADMIN_ORDER_EMAIL_FROM`; optionally set:

```dotenv
ADMIN_LOGIN_EMAIL_FROM=verified-sender@example.com
```

Use an actual provider-verified sender. The backend launch environment must have
the existing SMTP host, port, username/password and TLS settings. Do not commit
credentials. The workspace launcher reads `java-ecommerce-app_latest.env`;
hosted deployments need these settings on the Java backend service.

Verification is required without an opt-out flag. Missing configuration or SMTP
failure returns `503` and never falls back to password-only staff login. Delivery
uses the existing bounded SMTP timeouts and is synchronous after valid credentials.
The backend reports SMTP acceptance, which does not guarantee inbox delivery.
Check spam/provider logs if a code does not arrive; start again with the password
to request a replacement, subject to the send limit.

Deploy the matching frontend and backend together, apply Flyway V62, and update
all backend replicas before admitting staff traffic. Older frontend clients
cannot complete the new challenge response. Existing staff sessions without the
verification marker are rejected on their next protected request; staff must
sign in again. Customer sessions remain compatible. Reverting to a backend that
predates this feature restores password-only login and is not a secure fallback.
No live credentials, provider settings or deployment are changed by this work.

## API contract

All mutations require the existing session-bound CSRF token from
`GET /api/v1/auth/csrf`. The client refreshes its cached CSRF token after either
successful authentication step because session IDs rotate.

`POST /api/v1/auth/admin/login` accepts `{"email":"staff@example.com","password":"..."}`.
Valid staff credentials return `202`, `Cache-Control: no-store` and:

```json
{"verificationRequired":true,"expiresInSeconds":300,"message":"A verification code was sent to your account email."}
```

This response has no user identity or roles. It clears any previous authenticated
identity and binds a pending challenge to a new anonymous browser session. No
authenticated session or staff authority is saved before code verification.

`POST /api/v1/auth/admin/verify` accepts `{"code":"123456"}` from that same browser
session. Success returns the usual user `AuthResponse` and rotates the session
ID through the existing session/concurrency controls. Invalid, expired,
superseded, already consumed or exhausted challenges return `401`. Malformed
codes return `400`. No email or challenge identifier is accepted for this step.
The frontend retains the safe Admin deep link until verification succeeds.

`POST /api/v1/auth/login` returns `403` for every staff account, including accounts
that also have `CUSTOMER`, preventing a password-only alternative route.

## Storage and abuse controls

- Codes use `SecureRandom`, expire after five minutes, allow at most five wrong
  guesses and are consumed once. PostgreSQL stores bcrypt code hashes and a
  SHA-256 hash of a separate random 256-bit browser challenge token. The pending
  token exists only in the server-side session; neither it nor the code is
  returned in the API response or persisted in browser storage.
- V62 permits at most one challenge per user. Requesting a new code replaces the
  old one across browsers. Expired records remain bounded by staff accounts and
  are removed on verification or replaced on the next request.
- User-row locks and transactional challenge consumption prevent simultaneous
  use from authenticating twice. Wrong-attempt increments commit even when the
  API returns an authentication failure. Account activity, current staff roles
  and issuing `auth_version` are checked again before consumption succeeds.
- Login permits 20 attempts per socket source IP and 500 globally per fixed
  15-minute window. Valid credentials permit three email sends per account per
  window. Verification permits 30 submissions per source IP per window, including
  requests with no pending challenge. Limits return `429` and `Retry-After: 900`.
  Fixed hashed slots bound throttle storage; collisions conservatively share a
  limit. Arbitrary forwarded headers are not trusted. Configure the deployment's
  trusted proxy boundary so legitimate users are not grouped under one address.
- SMTP failure removes only the failed delivery's challenge; a concurrent newer
  challenge is preserved. Code bodies and bearer tokens are not written to an
  outbox. Failed delivery logs contain no recipient, code or provider exception.

Email verification adds protection against password theft but depends on the
security of the staff mailbox and is not phishing-resistant. Authenticator apps
or WebAuthn/passkeys would provide stronger factors in a later change. See the
[OWASP MFA guidance](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html).

Automated tests mock SMTP and use disposable PostgreSQL/Redis services. Actual
Brevo inbox delivery must be checked separately with a controlled staff mailbox.
