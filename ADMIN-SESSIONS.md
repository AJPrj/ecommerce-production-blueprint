# Staff session lifetime

All seven staff roles, including staff/customer mixed accounts, have two
server-enforced limits after successful email-code verification:

| Backend setting | Default | Meaning |
|---|---|---|
| `ADMIN_SESSION_IDLE_TIMEOUT` | `30m` | Time since the last accepted foreground activity signal. |
| `ADMIN_SESSION_MAXIMUM_DURATION` | `8h` | Time since completed authentication; activity never moves this deadline. |

The corresponding Spring properties are
`commerce.identity.admin-session.idle-timeout` and
`commerce.identity.admin-session.maximum-duration`. Use duration values such as
`15m`, `30m`, `8h` or ISO-8601 durations. Values must be at least one second;
the inactivity timeout must fit the servlet session's integer seconds field.
Invalid configuration fails startup. Customer session behavior is unchanged.

## Enforcement and activity

The authentication strategy saves the authentication and last-activity times as
server-side Redis session attributes, after the staff challenge succeeds. The
authorization filter checks both deadlines on **every authenticated staff
request**, before the protected operation. At or beyond either deadline it
clears authentication, invalidates the session, removes its local session-registry
entry and returns a non-cacheable `401` ProblemDetail with code
`ADMIN_SESSION_EXPIRED`. An already expired session cannot be revived by activity.
Existing authorization-version, account-enabled and verification checks remain.

Normal API reads, writes, session checks, page loading and background polling do
not update the activity timestamp. HTTP session access time may still move in
Redis, but that cannot override either explicit policy deadline. The servlet
inactivity interval also uses the configured staff idle limit.

`POST /api/v1/auth/admin/activity` requires an authenticated verified staff
session and the existing session-bound CSRF token. It has no client timestamp
or lifetime input. A successful signal updates only the server's last-activity
time and returns `200`, `Cache-Control: no-store`, and
`{"activityIntervalMillis":30000}` under the defaults. The response recommends
an event throttle of at most 30 seconds, shortened to a quarter of the idle
interval for shorter configured limits.

The app reports trusted browser pointer, touch, wheel and keyboard events only
while the document is visible. Mounting, focus, visibility changes, API success
and timers do not generate activity. Continuous interaction sends at most one
signal per recommended interval per tab, with no concurrent sends or timer-driven
retries. Listeners and pending requests are cancelled on identity change/logout.
The idle timestamp therefore reflects sampled, server-received interaction;
with defaults the last interaction can precede the last signal by up to 30 seconds.
Network/service failure never grants extra time. All tabs share the browser's
session, so foreground activity in one tab keeps that session active.

The activity signal is an authenticated client assertion, not cryptographic
proof of a human: an authorized custom client could intentionally call it.
Ordinary background API polling cannot renew idle time, and the absolute limit
still applies even to a client repeatedly sending activity signals. No new
infrastructure or database migration is required. Replicas should use the same
configuration and synchronized clocks. Concurrent requests may conservatively
overwrite activity with an earlier time; they cannot change authenticated-at.

## Rollout and verification

Deploy the matching frontend and **all** backend replicas together. Existing
staff sessions without policy timestamps must sign in again; their first request
receives `401`. Older frontends cannot report foreground activity and will expire
even while staff are using them. A backend rollback removes this enforcement.
Only a fresh completed staff login starts another authenticated lifetime.

Existing Axios `401` handling clears local authentication, and protected routes
return to staff sign-in on the next request failure. This is server access
enforcement, not a guarantee that an already-rendered page is erased at the exact
deadline while the browser is offline or makes no requests.

Regression coverage includes clock-controlled exact idle/absolute boundaries,
configured limits, missing/malformed legacy metadata, late-signal rejection,
regular polling, CSRF/customer/unverified-staff rejection, session invalidation,
customer compatibility, foreground-event throttling, failure/no timer retry,
shorter server limits and cleanup. The Redis integration test also verifies
timestamp serialization and that a subsequent read does not update last activity.

Production acceptance: leave staff polling without interaction for 30 minutes,
then verify that the next protected request requires sign-in. In a controlled
test environment, shorten both settings to test idle renewal and the absolute
deadline without waiting eight hours. Do not use shortened test values in
production. Verify across replicas and retain secure cookie/CSRF settings.

## Implementation verification — 2026-12-05

- Passed 13 backend unit/MVC tests across `AdminSessionPolicyTest`,
  `AdminSessionSecurityTest`, `ControllerSessionLimitTest` and `AuthServiceTest`.
  They use a controlled clock/mocked persistence and no external services.
- Passed 21 frontend tests across `useStaffActivity.test.tsx` and `axios.test.ts`;
  focused frontend lint, TypeScript/Vite production build and backend `bootJar`
  passed. Existing Sass deprecation warnings remain in the frontend build.
- The Redis serialization/expiry integration test was updated and compiled, but
  not executed because Docker Desktop's engine was not running. Run that test
  with the repository's disposable PostgreSQL/Redis services before deployment.
- No production restart, database migration or deployment was performed.
