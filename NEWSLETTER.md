# Newsletter subscriptions and campaigns

Owner request: implement the newsletter link/page, durable signup, email confirmation,
campaign sending and unsubscribe (2026-12-13).

## Customer flow

The footer's **Newsletter** link opens `/newsletter`. Its signup form and the page
form use the same public API. No account is required, and registration/checkout
never enroll a customer automatically. The visitor supplies an email and explicitly
accepts the displayed newsletter consent. The backend records the consent time,
source (`FOOTER` or `PAGE`), and `newsletter-v1` text version.

Signup returns a generic accepted response after a durable confirmation-email
intent has been committed. This response establishes neither an active subscription
nor mailbox delivery. Existing confirmed addresses receive the same response without
another email. Addresses are trimmed, validated and deduplicated case-insensitively.

Email opens `/newsletter/confirm#token=…`. The page captures the token in memory,
removes the fragment from the address bar, and asks for an explicit confirmation.
The 24-hour link activates the subscription only through a CSRF-protected POST.
Retries of a successfully confirmed link are safe. Pending requests have a 30-minute
resend cooldown; resending supersedes the previous confirmation. Signup permits
three requests per hashed mailbox slot per 30-minute window; additional requests
are silently suppressed. IP limits are 10 requests per 15 minutes, with 500 globally.
Confirmation/unsubscribe actions allow 30 per IP and 1,000 globally per 15 minutes.
IP/global exhaustion returns `429` and `Retry-After: 900`. Fixed 4,096-slot scopes
bound PostgreSQL throttle storage; collisions conservatively share budgets. Source
addresses use the application's trusted-proxy resolver.

Each confirmation and campaign email contains a personal unsubscribe link opening
`/newsletter/unsubscribe#token=…`. Opening the page makes no mutation; its explicit
button sends a CSRF-protected POST. Unsubscribe is replay-safe, records suppression
and cancels waiting/retrying/claimed newsletter delivery intents. Order/account
email is independent. An SMTP send already in progress can still complete. The
unsubscribe operation remains available with `NEWSLETTER_ENABLED=false` as long as
the signing secret is retained. A fresh explicit signup after unsubscribe starts a
new consent lifecycle and requires confirmation again; old links and old campaign
jobs cannot reactivate it. Mailbox request limits still apply.
Confirmation and unsubscribe pages and their POST APIs remain available during
storefront maintenance and staff preview; ordinary newsletter signup does not.

## Admin workflow

Open **Admin → Storefront → Newsletter** (`/admin/storefront/newsletter`). Backend
reads and writes require `ADMIN`; the existing `settings.write` capability gates
the navigation and route. Other staff/customer roles cannot list subscriber emails,
create campaigns, send or retry. All mutations retain session-bound CSRF protection;
admin and public newsletter responses use `Cache-Control: no-store`.

The screen displays confirmed/pending/unsubscribed counts, a paginated subscriber
list with status filter, a draft editor, content review, and paginated campaigns.
Drafts accept a single-line subject (160 characters) and plain-text body (20,000
characters). The email renderer escapes HTML; no arbitrary HTML or unsupported
coupon promise is accepted by the editor. Saving a draft sends nothing. Review is
available only for a saved, unchanged draft with an enabled sender and confirmed
audience. A separate acknowledgement and **Confirm & queue newsletter** button
queue the reviewed draft version.

An atomic send command locks the campaign, checks its version, freezes content and
inserts one delivery intent per currently confirmed subscriber. Concurrent/retried
send commands for the same campaign never create another audience or batch. A
stale draft cannot overwrite or send newer content. Queued content is immutable;
create a new draft for a later newsletter. Draft creation, editing, queueing and
manual failure retries are recorded in existing privileged audit events.

Campaign counts distinguish SMTP-accepted messages, waiting/retrying intents,
exhausted failures and suppressed recipients. **Refresh** fetches current counts.
Finished does not imply that all emails were delivered; inspect failure counts.
**Retry failed** explicitly restarts only terminal failed intents whose subscriber
still has the original confirmed consent lifecycle. It never resends successful or
suppressed deliveries. Correct email configuration before retrying configuration
failures.

## Persistence, tokens and worker

Flyway `V78__newsletter.sql` adds `newsletter_subscribers`, `newsletter_campaigns`,
`newsletter_deliveries` and bounded `newsletter_throttles`. Newsletter deliveries
form a dedicated transactional outbox with references to immutable campaign content
and subscriber consent generations. Existing order/invoice outboxes are unchanged.
No historical subscriber/customer data is auto-enrolled or backfilled.

Bearer tokens are not persisted in the database, jobs, audit records or browser
storage. Purpose-separated HMAC-SHA256 tokens are reconstructed at send time using
the subscriber UUID, a random lifecycle/confirmation nonce and the server signing
secret; verification compares in constant time. HTTPS links use a configured public
storefront origin, never a request Host or forwarding header. HTTP is permitted only
for loopback development. The action pages set a no-referrer policy and noindex.

The worker claims intents in short transactions with `FOR UPDATE SKIP LOCKED`, a
300-second lease and claim token. SMTP runs after the claim commits. The worker
rechecks current status, consent generation, confirmation expiry and campaign state
before sending. Success is SMTP acceptance (`SENT`), not mailbox delivery. Failed
sends retry with exponential backoff/jitter (30 seconds through one hour) and eight
attempts. Invalid mail configuration is terminal; stale/withdrawn consent is
cancelled. Expired claims recover after restart, with the same bounded attempt
budget. `commerce.newsletter.delivery{outcome}` reports bounded result codes.
Provider exception messages, addresses and bearer links are not logged.

SMTP acknowledgement loss or a crash after send can produce duplicate external
delivery. Delivery is at least once; the application does not claim exactly-once
email. Each message has a stable `X-Newsletter-Delivery-Id`. No live provider calls
are part of automated tests. The List-Unsubscribe header opens the same explicit
unsubscribe page; this implementation does not advertise an HTTP one-click endpoint.

## Configuration and rollout

Reuses existing `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`,
`SMTP_AUTH` and STARTTLS settings. Existing connection/read/write timeouts remain.
Use a provider-verified sender authorized for your store. No separate campaign
service or new dependency is required.

Set these on the **backend service** when ready to activate email:

```dotenv
NEWSLETTER_ENABLED=true
NEWSLETTER_EMAIL_FROM=your-provider-verified-sender@example.com
NEWSLETTER_WEBSITE_URL=https://your-storefront.example.com
NEWSLETTER_TOKEN_SECRET=<a securely generated random secret of at least 32 bytes>
```

`NEWSLETTER_WEBSITE_URL` is the origin only: no path, credentials, query or fragment.
For development use `http://localhost:5173`. Do not paste an example signing secret
into production. Generate and store a stable secret in the deployment's secret
manager; use the same secret on every backend replica and retain it while disabled
so existing unsubscribe links continue to work. Changing it invalidates all issued
links. The sender falls back to `ADMIN_ORDER_EMAIL_FROM` if
`NEWSLETTER_EMAIL_FROM` is omitted.

Default `NEWSLETTER_ENABLED=false` returns an explicit `503` on signup/send,
does not queue false successes, and still permits preparing admin drafts.
`NEWSLETTER_WORKER_ENABLED=true` is the default worker flag; set it to false only
when deliberately pausing delivery or manually driving mocked tests. When paused,
accepted requests remain durably queued. The worker runs every five seconds after
a ten-second startup delay and handles at most 20 messages per pass.

Deploy/rebuild the backend first to apply V78 and supply the APIs, then deploy the
matching frontend. Restart is required for environment changes. No email provider
settings, application environment files, live accounts, customer data, running
application service or deployment are changed by this implementation task. Test
confirmation and unsubscribe using a controlled mailbox before sending a real
campaign; this is separate from automated checks with a mocked sender.

There is no automatic weekly campaign, coupon issuance, imported mailing list,
tracking pixel, open/click analytics, bounce/complaint webhook or external provider
sync in this feature. Operators explicitly author and queue campaigns. Newsletter
records contain personal data; retention/deletion rules remain subject to the
project's unresolved owner-approved policy. Preserve suppression when implementing
future retention/export work; do not silently delete and re-enroll unsubscribers.

## API contract

All paths are under `/api/v1`. Public writes require the normal CSRF cookie/token
obtained by `GET /auth/csrf`; the shared frontend client already handles it.

| Method and path | Input/result |
| --- | --- |
| `POST /public/newsletter/subscriptions` | `{email,consent:true,source:"PAGE" or "FOOTER"}` → `202 {message}` |
| `POST /public/newsletter/confirm` | `{token}` → `204`; invalid/expired `400` |
| `POST /public/newsletter/unsubscribe` | `{token}` → `204`; invalid `400` |
| `GET /admin/newsletter/summary` | `{enabled,pending,confirmed,unsubscribed}` |
| `GET /admin/newsletter/subscribers?status=ALL&page=0&size=25` | `{items,total,page,size}`; status also PENDING/CONFIRMED/UNSUBSCRIBED |
| `GET /admin/newsletter/campaigns?page=0&size=20` | Paginated campaigns with content, version and delivery counts |
| `GET /admin/newsletter/campaigns/{id}` | One campaign |
| `POST /admin/newsletter/campaigns` | `{subject,body,version:0}` → saved draft |
| `PUT /admin/newsletter/campaigns/{id}` | `{subject,body,version}` → updated draft; stale/queued `409` |
| `POST /admin/newsletter/campaigns/{id}/send` | `{version}` → queued campaign; empty audience/stale draft `409` |
| `POST /admin/newsletter/campaigns/{id}/retry` | Restart eligible DEAD_LETTER campaign intents |

Page indices are 0–10,000; page size 1–50. Campaign states returned are DRAFT,
QUEUED, and COMPLETED (queued and no waiting/retrying work). `failed` counts terminal
failures; `pending` includes scheduled transient retries.

## Verification recorded 2026-12-13

42 distinct backend cases passed across the initial regression and final newsletter
run, including 25 newsletter cases, using disposable PostgreSQL 16/Redis 7 and mocked
SMTP. The runs cover validation/CSRF, public guest consent, duplicate normalization,
purpose/expiry checks, durable mail/retry/lease recovery, confirmed-only audiences,
withdrawal and fresh re-consent, stale/admin commands, concurrent queue/workers,
disabled signup with continued unsubscribe, and existing storefront/security/
migration behavior. Both backend runs cleaned up their test containers/volumes.

67 frontend cases passed across six suites; two action-title/StrictMode cases were
also rerun after the browser-discovered title fix. Production frontend/backend
builds, scoped Java formatting, focused frontend lint and whitespace checks passed.
Existing Sass notices remain. Desktop/390px phone checks verified page layout and
no horizontal overflow; the standalone unsubscribe screen was checked without
submitting real consent. Live SMTP acceptance, mailbox delivery and sending a real
campaign remain deployment acceptance checks.
