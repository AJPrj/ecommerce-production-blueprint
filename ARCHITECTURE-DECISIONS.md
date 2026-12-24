# Key Architecture Decisions

## Newsletter subscriptions and campaigns — 2026-12-13

Owner-approved newsletters use a separate guest subscription/consent lifecycle,
24-hour confirmation, purpose-separated signed links and a dedicated PostgreSQL
delivery outbox. Explicit ADMIN-reviewed campaigns freeze content and confirmed
audience atomically; workers recheck current consent and suppress waiting mail
after unsubscribe. The existing SMTP transport is reused, with bounded leased
retries and disabled-by-default activation. Customer accounts and transactional
notifications remain independent. See [Newsletter](NEWSLETTER.md) for contracts,
secret configuration and delivery limits.

## 1. Modular monolith first
Chosen to preserve transactional simplicity and reduce operational overhead. Domain boundaries remain explicit so services can be extracted later.

## 2. PostgreSQL is the source of truth
Orders, inventory, payments, tax snapshots, audit and other business-critical state live in PostgreSQL.

## 3. Redis is supporting infrastructure
Used for caching/rate limiting/short-lived coordination, never as the sole source of business truth.

## 4. Transactional outbox
Used for reliable delivery of side effects after database commits.

Owner-approved customer placement email (2026-11-19) records an immutable
`CUSTOMER_ORDER_PLACED` snapshot in checkout's transaction. A bounded executor
attempts delivery after commit; a leased scheduled worker recovers/retries durable
work. COD confirmation and pending online payment have distinct copy. See
[customer order email](CUSTOMER-ORDER-EMAIL.md).

## 5. Server-authoritative commerce
The server calculates price, discount, tax, shipping and inventory availability.

## 6. Immutable commercial snapshots
Orders retain product, price, tax and address snapshots so historical documents remain correct.

## 7. Durable idempotency
Critical commands are safe to retry.

Customer payment recovery reuses the original local order, checkout key, and
provider order. An authenticated, owner-scoped, CSRF-protected recovery command
checks provider state before offering another payment attempt and requires an
active unexpired stock reservation. Unknown outcomes require a status check;
they do not create a replacement order. See [payment recovery](PAYMENT-RECOVERY.md).

## 8. Explicit state machines

Staff HTTP sessions have independent server-side foreground-activity and
authenticated-at timestamps. Configurable defaults are 30 minutes idle and
8 hours absolute; normal polling cannot refresh them. Reuse Redis sessions and
CSRF protection, with no new infrastructure. See [staff sessions](ADMIN-SESSIONS.md).

Authentication bot protection is a server-enforced gate on the four selected
public credential/recovery operations. Turnstile complements PostgreSQL request
budgets and the existing staff email-code verification; it does not grant a
session or replace authorization. Production enforcement is an explicit,
coordinated frontend/backend rollout with exact hostname/action checks and no
provider-outage bypass. See [Turnstile](TURNSTILE.md).

Orders, payments, returns and shipments cannot be mutated into arbitrary states.

## 9. Compatibility-first database changes
Schema changes follow expand/contract and support overlapping application versions.

## 10. Measure before distributing
Read replicas, search clusters, partitioning and microservices are introduced based on measured bottlenecks and operational requirements.

## 11. Record commercial rules and provisional assumptions
The current Kerala dispatch, GST-inclusive price, shipping, rounding, invoice, credit-note, cancellation, and return decisions are recorded in [COMMERCE-DECISIONS.md](COMMERCE-DECISIONS.md). Its development defaults are not production tax approval; synthetic GST data stays isolated in the demo database.

## 12. PostgreSQL catalog images for small deployments

The owner approved PostgreSQL image storage when S3 is absent for a shop of approximately 100 products on Railway or a VPS. New uploads use a separate bounded binary media table, server image validation/optimization, stable image URLs and HTTP caching; ordinary product responses contain only references. `AUTO` chooses database storage only when S3 settings are entirely absent. Explicit `DATABASE`/`S3` modes are supported, and S3 request failures never trigger a silent storage switch. Existing image URLs remain compatible. Database capacity/backups include media; automatic orphan cleanup and migration of existing bytes to S3 are separate work. Publication now requires description/image, effective GST classification and complete positive shipping measurements while retaining incomplete drafts.

## 13. Explicit variant choice and per-SKU shipping measurements

Multi-variant products require a customer choice before purchase, and catalog
cards offer an inline chooser using compact batched variant/price/stock projections.
Older responses without options route to the product page for selection. Each
variant of a multi-variant product must have its own complete unit measurements
and optional packaging weight/class. Product fallback is retained only for a
single SKU. Publication validates every persisted variant, and checkout rejects
missing multi-variant measurements. New orders snapshot complete
effective measurements so forward and return planning remain stable across
catalog changes. Legacy/incomplete order lines retain the established correction
and held-plan retry flow. Financial snapshots and created provider intent remain
immutable. V43 adds nullable JSONB overrides/snapshots without inventing values
for existing rows.

## 14. Server-selected homepage merchandising

PostgreSQL stores ordered, versioned featured/special selections, including backup
choices. A dedicated public catalog projection evaluates the whole eligible
catalog and returns up to four products per section. Bestsellers use net paid
delivered quantities over 90 days across variants, with verified shipment-level
COD collection and accepted return allocations. Current variant inventory and
effective compare-at discounts govern display and its maximum discount claim.
Unsaved Admin preview shares the same calculation without writing configuration.
No rating heuristic, first-page slicing, fixed discount claim or filler supplies
the landing sections. See [Homepage merchandising](HOMEPAGE-MERCHANDISING.md).

## 15. Customer recovery through existing SMTP

Customer password recovery reuses the configured SMTP provider with a dedicated
sender, a trusted frontend reset URL, hashed single-use PostgreSQL tokens and
authorization-version session revocation. Request throttles persist bounded
hashed slots across instances. A bounded asynchronous queue prevents SMTP timing
from revealing account existence. Short-lived recovery email is replaceable and
does not persist its bearer token in an outbox; restart or delivery failure
requires another request. This is a limited, explicit exception to durable
notification processing, leaving commercial order-email outbox behavior intact.
See [Customer password recovery](PASSWORD-RECOVERY.md) for contracts and setup.

## 16. Immutable customer tax documents

Owner update (2026-11-19): prepaid invoices are requested durably at verified
payment capture and attempted immediately after payment commit, with bounded
background retry batches. Invoice/PDF failure never reverses a captured payment.
Existing invoice enablement, seller/tax approval and commercial checks remain;
COD retains staff issuance. Customers can download from confirmation/tracking.
Later adjustments require reviewed credit notes. See [Invoicing](INVOICING.md).

The single-seller B2C flow issues prepaid invoices after verified payment capture
and staff-issued COD invoices before handover, from saved unit commercial
allocations. PostgreSQL atomically
stores the annual sequence, immutable snapshot, bounded PDF bytes/hash and
optional customer-email intent. This small-store storage choice avoids a
database/object-store dual write; backups include document bytes. Downloads and
resends use the archive. Source-linked full-unit credit notes preserve original
documents and remain separate from payment refunds. Issuance stays disabled
until actual seller identity, regular GST scheme, numbering and business
acceptance are supplied. See [Invoicing](INVOICING.md).

## 17. Complete variant content with shared product families

The owner approved independent variant descriptions, primary/additional images,
list/selling prices and Draft/Published/Archived states. Product name, category,
brand, optional common information, classification, SEO and reviews stay shared.
V51 preserves existing SKU identities and commercial state while copying the
existing presentation into variant content. Adoption is explicit and older
writers cannot overwrite adopted products. Public projections and purchase
checks exclude draft/archived variants; variant-only edits advance the product
version. See [Variant content](VARIANT-CONTENT.md) for workflow, contracts and
backend-first rollout requirements.

Owner-approved refinement (2026-11-08): a variant with no primary or gallery
images automatically uses the primary SKU's whole image set. Custom images
replace that set completely. Inheritance stays dynamic and is resolved by the
backend for publication, public projections and media access; Admin retains
empty own fields. Other variant content remains independently owned.

Admin gallery ordering (2026-11-16) combines the separately stored primary URL
and additional URLs into one ordered view, shared by the variant and legacy
product editors. Position zero remains primary; explicit moves update both form
fields with dirty tracking, preserve unique URL references and require Save.
Inherited previews retain empty own fields and remain read-only. Native desktop
dragging has the same behavior as keyboard/touch move buttons; stale or foreign
drags cannot overwrite a changed gallery. The current model has no per-image alt
metadata; no new media payload, upload command or dependency is introduced.

Admin matrix generation (2026-11-16) resolves entered axes against active catalog
attribute names/slugs and preserves exact configured value spelling required by
the existing backend. At most three axes and 50 preview combinations are allowed;
the complete product remains bounded to 50 variants. Exact nonempty attribute
sets are compared independent of ordering/case/whitespace, including archived
rows; collisions are excluded and individual new combinations can be unchecked.
Generated SKUs are deterministic, sanitized and distinct within the product and
batch; catalog-wide uniqueness stays server-authoritative at Save. Insertion
revalidates the latest form and attribute rules, appends independent zero-stock
DRAFT rows through useFieldArray and requires explicit Save. It does not clone
content/prices/measurements or create taxonomy, stock movements or server records.

Owner-approved variant presentation (2026-11-19): the primary SKU selection and
customer display order are independent, versioned catalog settings. V65 stores
per-variant positions; the existing product primary reference remains the image
inheritance/default-presentation source. Both save transactionally through the
variant editor and preserve explicit customer choice before multi-variant
purchase. See [Variant content](VARIANT-CONTENT.md).

Catalog presentation refinement (owner approved, 2026-11-25): modern product pages
initially show the published primary variant's description and full gallery, or
the first published variant when the primary is unavailable. Common overview is
removed from the supported Admin form while its saved text remains compatible.
Initial From pricing, explicit multi-variant purchase choice and image inheritance
remain; selection changes exact variant content and Clear selection restores the
landing presentation. See [Variant content](VARIANT-CONTENT.md).

## 18. Account-scoped delivery preferences

Extend the existing saved-address model with optional labels and an explicit
default-shipping flag; do not infer defaults from list order. A minimal PostgreSQL
preference stores an owned address reference or manual PIN. Current-session
explicit selection precedes account preference/default and guest browser PIN,
including a guest PIN entered before login. Only guest PINs persist in
localStorage; customer address data is cleared on identity changes. Checkout
uses the selection to prefill and preserves edited drafts. The header makes no
delivery promise or geographic inference. See [delivery location](DELIVERY-LOCATION.md).

## 19. Required staff email verification

Staff password lifecycle (2026-12-03): require replacement of initial passwords
before workspace access and support authenticated own-password changes. Email-only
recovery excludes staff, including mixed customer/staff identities, because the
same mailbox receives login verification codes. Staff recovery requires independent
identity proof outside this automated flow. Password changes revoke sessions
and pending challenges; email-code verification remains required. See
[staff passwords](STAFF-PASSWORDS.md), including V74 and existing-staff rollout.

All staff roles authenticate with password plus a short-lived code through the
existing SMTP/Brevo connection. PostgreSQL stores bounded hashed challenges and
throttles; the browser session holds only a separate pending token until code
consumption establishes the normal rotated authenticated session. Staff cannot
use customer password login. Prior password-only staff sessions are rejected.
Mail failure never disables the verification requirement. Short-lived email is
replaceable and excluded from the commercial notification outbox; actual mailbox
delivery and stronger phishing-resistant factors remain separate acceptance and
enhancement work. See [Admin login verification](ADMIN-LOGIN-VERIFICATION.md).

## 20. Server-quoted delivery with private courier snapshots

Owner update (2026-11-25): every new checkout uses Shiprocket quotes; fixed
customer delivery fees and their settings have been removed. Reuse the whole-cart
parcel planner and provider adapter, persist a five-minute bound quote, and
validate it without network I/O under inventory locks. Copy the accepted fee and
private courier metadata into the order; downstream commercial documents retain
those saved amounts. Courier identity is staff-only, distinct from dashboard
booking. Historical orders stay unchanged and retired policy keys are ignored.

Retain the Admin pricing-rule dropdown for future extensions. Its options come
from the backend's supported-rule registry, with LOWEST the only current rule.
The proposed median-rate rule is future work. See [checkout delivery pricing](CHECKOUT-DELIVERY-PRICING.md).

## 21. Dedicated admin hostname on the existing application

Owner-approved deployment (2026-12-24): `admin.eyeonbay.com` uses a separate TLS
certificate and Nginx virtual host, proxying the existing frontend and same-origin
API. Its root redirects to `/admin/login`. Owner refinement: storefront `/admin`
and `/admin/...` requests return 404 with no redirect on HTTP and HTTPS, including
`www`; `/api/v1/auth/admin/` is also blocked on those customer hostnames. A frontend
root route loader enforces the same not-found behavior for internal SPA navigation,
and the customer maintenance page omits the staff sign-in link. Backend CORS and
Turnstile lists explicitly include the
admin hostname. Session cookies remain host-only, so moving to the admin hostname
requires signing in there. Authentication, email-code verification and backend
authorization remain authoritative. This adds no separate application or shared
parent-domain session. See the deployment repository's admin subdomain instructions.
