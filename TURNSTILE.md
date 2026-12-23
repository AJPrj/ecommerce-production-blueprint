# Authentication bot protection

## Implemented scope

Customer login, customer registration, staff password login, and customer forgot
password use Cloudflare Turnstile when enabled. The existing staff email-code
step remains required and is not challenged again. Staff email-only recovery
remains unavailable. Existing authenticated sessions, browsing, cart, payment
callbacks, and password-reset token consumption are outside this CAPTCHA scope.

React uses explicit widget rendering with a shared script loader. Loading is
bounded to 15 seconds; failed downloads can be retried. The form requires a token
and invalidates it after submission, expiry, action changes, or closure. Widgets
and timers are cleaned up when their form is removed. Password-manager and paste
behavior remains available.

Protected requests carry proof in `X-Turnstile-Token`. The API does not accept a
client-selected verification action. MVC method annotations choose:

| POST endpoint | Expected action |
| --- | --- |
| `/api/v1/auth/login` | `customer_login` |
| `/api/v1/auth/register` | `registration` |
| `/api/v1/auth/admin/login` | `admin_login` |
| `/api/v1/auth/forgot-password` | `forgot_password` |

Spring Security authentication/CSRF checks precede the MVC verification gate.
Before any provider call, a separate PostgreSQL budget caps attempts at 60 per
client-address slot per minute and 1,000 globally per minute. V75 creates the
bounded `turnstile_request_throttles` table; it stores no email, raw IP, or proof.
Hash-slot collisions conservatively share budgets. Counts commit independently,
including rejected proof. These are starting budgets, not measured capacity.

The verifier calls the fixed Cloudflare HTTPS Siteverify endpoint with bounded
connection/read timeouts (3/5 seconds). It checks `success`, exact allowed
hostname, expected action, and a timestamp no older than five minutes (up to one
minute of future clock skew). Missing/oversized/invalid proof returns a generic
400; malformed/unavailable provider responses return 503. Limited requests return
429 and `Retry-After: 60`. Verification failures never authenticate or send mail.
There is no automatic bypass during a provider outage. Database/connection-pool
timeouts and network scheduling can add to the individual operation timeouts.

## Production configuration

Backend environment (hostnames only, without schemes, ports, paths, or wildcards):

```dotenv
TURNSTILE_ENABLED=true
TURNSTILE_REQUIRED=true
TURNSTILE_TEST_MODE=false
TURNSTILE_SECRET_KEY=<hosting-secret>
TURNSTILE_HOSTNAMES=eyeonbay.com,www.eyeonbay.com
AUTH_TRUSTED_PROXY_CIDRS=<verified numeric ingress proxy IPs/CIDRs>
FORWARDED_HEADERS_STRATEGY=NONE
```

Frontend build environment:

```dotenv
VITE_TURNSTILE_SITE_KEY=<public-widget-site-key>
VITE_TURNSTILE_REQUIRED=true
```

The hostname examples must be replaced by the approved actual production/staging
hosts, also configured in the Cloudflare widget. Never expose the secret using a
`VITE_` variable. Required protection with disabled/missing configuration fails
closed. Backend and frontend default to disabled for a coordinated opt-in rollout;
committing this code does not activate hosted protection. Production deployments
must explicitly set the required flags and use real keys. A Vite build is required
when changing public widget settings. No hosted settings are changed by this work.

Deploy the matching frontend/backend, apply V75, and then enable enforcement in a
coordinated release. Old clients that omit proof will be rejected once enforcement
is enabled. Nginx's report-only CSP includes the exact Cloudflare challenge origin
in `script-src` and `frame-src`; any hosting/edge enforced policy needs the same
allowances. No pre-clearance cookie is used.

## Local development and QA

Use Cloudflare's official test keys only with an explicit local/test/payment-sandbox
profile and `TURNSTILE_TEST_MODE=true`. Production/prod profiles forbid this mode,
including when combined with a local profile. Known dummy secrets require test
mode, and test mode cannot be used with real credentials.

Cloudflare dummy responses always report `example.com` and omit action. Explicit
test mode therefore accepts only the documented dummy token, a successful
Siteverify response, and that fixed dummy hostname; it does not exercise real
hostname/action/time binding. Set `TURNSTILE_HOSTNAMES=example.com` for this mode.
Test mode still calls Siteverify; it is not a local validation bypass. Real-key
mode retains all binding checks. Automated tests mock SDK/provider responses;
they do not use real Cloudflare credentials or live requests.

## Trusted client addresses

The resolver ignores forwarding headers unless the socket peer matches an explicit
numeric trusted proxy IP/CIDR. It walks `X-Forwarded-For` right to left, stopping at
the first untrusted hop, and bounds header length/hop count. Invalid trusted suffixes
fall back to the socket peer. It performs no hostname resolution. Trust-all ranges
are rejected. Framework/container header rewriting must remain disabled so the
actual socket peer remains available. No `Forwarded`/`X-Real-IP` override is used.

Confirm ingress replacement/append behavior and prevent access through alternate
origin URLs before trusting any proxy. With no trusted peers, users behind a shared
proxy share its IP budget. This configuration handles client IP only; operators must
separately verify HTTPS recognition, redirects, and Secure/HttpOnly/SameSite cookies.
Cloudflare Access and origin lockdown are separate deployment controls.

## Verification — 2026-12-04

- The final complete authentication regression run passed 63 backend tests,
  using disposable PostgreSQL/Redis and mocked verification. The follow-up
  mock-only run passed 15 tests, including two additional cases for official dummy
  responses and repeated forwarding headers: 65 distinct backend tests across
  these runs. A final six-test verifier rerun also passed after adding the explicit
  missing-hostname response guard.
- All 56 distinct frontend tests passed across existing customer/staff/recovery
  flows, enabled widget behavior, SDK loading recovery, and proof-header transport.
  The first run passed 50 cases; the later 12-case run added six distinct cases.
- Final backend `bootJar`, TypeScript/Vite production build, scoped Spotless,
  focused frontend lint, and whitespace checks passed. Existing Sass notices and
  Java deprecation/unchecked-operation notes remain.
- Initial failures were resolved: the staff IP-limit fixture now resets both
  applicable budgets and rotates account names to isolate its intended IP limit;
  an in-flight build had captured an older resolver before the repeated-header
  source edit, so the final source was rebuilt and all 15 mocked cases passed.
  Existing assertions were retained and shared-account rejection has its own test.
- Live Cloudflare validation, browser acceptance, actual ingress identity/cookies,
  and production activation remain unverified. No live settings, credentials,
  restart, or deployment were changed. Configure the approved hostnames and keys,
  apply V75 through the normal release, rebuild the frontend, and enable both
  required flags together with backend enforcement.

## Official documentation

- [Server validation](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/)
- [Explicit rendering](https://developers.cloudflare.com/turnstile/get-started/client-side-rendering/)
- [Official test keys](https://developers.cloudflare.com/turnstile/troubleshooting/testing/)
- [CSP requirements](https://developers.cloudflare.com/turnstile/reference/content-security-policy/)
