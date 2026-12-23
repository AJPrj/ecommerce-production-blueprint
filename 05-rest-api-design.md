# PART V — REST API Design

## Customer shipment tracking links — 2026-11-20

Shipment responses add nullable `trackingUrl`. The backend builds
`https://shiprocket.co/tracking/{awb}` from the active booking's saved, validated
AWB only for `LIVE` Shiprocket bookings and non-cancelled shipments. Missing
bookings/AWBs, invalid AWBs, mock bookings and cancelled bookings/shipments return
null. Runtime provider configuration does not reinterpret a saved booking.
The existing owned-order tracking endpoint and authorization remain unchanged.

The customer tracking page shows a separate **Track package** link for each
shipment with a URL, opening Shiprocket in a new tab. Existing automatic/manual
refresh makes newly discovered dashboard AWBs visible before the first courier
scan. AWB assignment does not imply dispatch; the local timeline remains
authoritative for the page's fulfillment stage. Older backends without the field
retain the existing tracking-number/timeline display. No migration or new
configuration is required.

The admin order workbench and quick preview also render `trackingUrl` for each
package, including for staff with read-only order access. They reuse the same
shipment field and backend eligibility rules without additional API requests.

## Purchased variant labels — 2026-11-18

Customer order items and customer/staff tracking item responses add
`variantName`, read from the existing immutable `variant_name_snapshot`.
Checkout quote items also include the server-selected variant name. Customer
history, confirmation, reserved checkout, tracking, shipment/cancellation lists
and return controls, plus staff preview/workbench and package controls display
this name with the existing product/SKU information. Catalog renames cannot
change saved order labels. Older responses and blank historical snapshots keep
their SKU identification; no current catalog name is substituted or backfilled.
No migration, request payload, financial rule or authorization change is needed.

## Customer order thumbnails — 2026-11-18

Customer order item responses add nullable `image` and `productId` fields for
account thumbnails and product links. Metadata is resolved in batches only after
the existing customer ownership checks, using the purchased variant ID and the
catalog's shared image inheritance rules. These are current catalog references;
saved order names, SKUs, quantities, prices and tax snapshots remain authoritative.
Missing catalog metadata leaves the existing item details and fallback icon
available. No migration or request payload change is required.

Account order cards initially show two item types. A keyboard-accessible button
expands all remaining items within that order and collapses them again, with
`aria-expanded` and `aria-controls`. Expansion performs no API mutation.

## Buy again from customer orders — 2026-12-12

Customer order item responses also include nullable `productVariantId` from the
saved purchased variant reference. For older responses without it, the account
looks up the current published product by the returned `productId` and selects
only an exact matching SKU. A missing or ambiguous match is reported as unavailable
rather than substituting another variant.
The account's Buy again action adds each original variant and quantity to the
existing cart through `POST /api/v1/cart/items`; it never copies historical prices,
discounts, or shipping into the cart. The cart API validates current publication,
stock, and quantity limits. If a line cannot be added, other lines are attempted
and the account page reports the partial result. Checkout still recalculates all
commercial values. This adds no reorder endpoint or database migration.

## Implemented packaging reads and plan review — 2026-11-15

- `GET /api/v1/admin/shipping/packaging/presets` is restricted to ADMIN and
  FULFILLMENT. It returns `{revision, boxes}` with each box's `code`, outer
  length/width/height in cm, nullable empty mass and maximum gross mass in grams.
  It exposes no material policy, inner dimensions or unrelated settings. Full
  packaging GET/PUT remain ADMIN-only. Reading/selecting a preset performs no
  configuration write, preparation or provider booking.
- `GET /api/v1/admin/shipping/jobs?page=0&orderNumber=...` adds an optional exact,
  parameter-bound order filter under the existing shipping-read roles. The
  unfiltered paginated contract remains available. Empty results do not confirm
  creation or authorize a manual workaround. Invalid blank/oversized order
  filters are rejected using the existing conflict response convention.
- Forward and reverse job responses add nullable `estimate` metadata with
  `settingsRevision`, `source`, `boxCode`, outer dimensions and `outerTareGrams`
  from saved plan snapshots. Reverse settings revision is not supplied where
  absent from its snapshot. Missing historical metadata remains null. The
  existing `estimateReviewRequired`, job version, issues and provider-derived
  state retain their meanings. No plan is recalculated during reads.

Deploy matching frontend/backend to enable the full review. No migration or new
environment setting is required; mutation payloads and authorization are
unchanged. Saved-box dimensions round up to the existing whole-cm parcel command
contract in the client, matching automatic planning; empty mass never substitutes
for measured packed gross mass. See
[verification](../output/admin-logistics-20261115/README.md).

## 1. Base conventions

The public `GET /api/v1/public/business-policy` response includes boolean
`codEnabled`, sourced from backend `COD_ENABLED` (default false). Checkout shows
COD only when true. New COD placement while disabled returns 422 before commerce
writes; an accepted order's idempotent replay remains valid. Product shipping
serviceability omits COD lookups and returns `codAvailable=false` when disabled.
No database migration is required. See the backend README for setup and
the retained zero-value online-order restriction.

Implemented product-page delivery lookup:
[`GET /api/v1/public/shipping/serviceability`](PUBLIC-DELIVERY-AVAILABILITY.md)
accepts product/variant IDs, quantity and a PIN code. It returns safe prepaid/COD
serviceability and a provider delivery-date estimate without creating a shipment
or changing checkout delivery charges.

Implemented catalog description/review behavior and endpoint contracts are documented in
[Product descriptions and customer reviews](PRODUCT-DESCRIPTIONS-AND-REVIEWS.md).

Use:

```text
/api/v1/...
```

Rules:

- JSON request/response
- ISO-8601 timestamps
- Explicit currency code
- Stable public IDs
- Consistent pagination
- Consistent errors
- Idempotency for critical mutations
- Request/correlation ID support

## 2. Authentication

```text
POST   /api/v1/auth/login
POST   /api/v1/auth/logout
POST   /api/v1/auth/refresh
POST   /api/v1/auth/register
POST   /api/v1/auth/verify-email
POST   /api/v1/auth/forgot-password
POST   /api/v1/auth/reset-password
GET    /api/v1/auth/me
```

Forgot-password must return a generic response to prevent account enumeration.

The implemented customer recovery contract uses `POST /auth/forgot-password`
with `{email}` (`202` with a generic message) and `POST /auth/reset-password`
with `{token,newPassword}` (`204`). Both retain CSRF protection. Email links
open the configured frontend `/reset-password` page with a token fragment.
See [Customer password recovery](PASSWORD-RECOVERY.md) for configuration,
eligibility, expiration, throttling and delivery limitations. Other auth
endpoints in the design list still require implementation verification.

## 3. Customer

```text
GET    /api/v1/customers/me
PATCH  /api/v1/customers/me
GET    /api/v1/customers/me/addresses
POST   /api/v1/customers/me/addresses
PATCH  /api/v1/customers/me/addresses/{id}
DELETE /api/v1/customers/me/addresses/{id}
```

## 4. Catalog

Category deletion conflicts caused by promotion references retain HTTP 409 and
the existing `detail`, and add `promotionReferences`: up to 25 matching rules,
ordered by name and ID, with `id`, `name`, `kind` (`AUTOMATIC`/`COUPON`), `active`,
`included` and `excluded`. Inactive and expired rules still block deletion.
The category confirmation links each rule to its promotion or coupon editor and
identifies the eligibility lists to update. Retry deletion after saving to check
for remaining references. Product reassignment does not bypass this guard.

Promotion editors use the ADMIN taxonomy projection, including inactive
categories, and show explicit removal buttons for every saved category ID.
Unlisted IDs remain visible and removable if the taxonomy request fails or its
1,000-row limit omits a saved reference. Saved category selections expand the
eligibility section. Changes retain the existing review, reason, version and
audit requirements; no references are removed automatically and there is no
schema migration.

The implemented landing-page contract is `GET /api/v1/catalog/homepage`, returning
server-selected `featured`, `bestsellers`, `special`,
`specialMaxDiscountPercent` and `bestsellerWindowDays`. The corresponding
`GET/PUT /api/v1/catalog/admin/homepage` and nonmutating
`POST /api/v1/catalog/admin/homepage/preview` require `catalog.write`; PUT/POST
also require CSRF. Saves replace ordered product-ID selections and check an
optimistic version. See [Homepage merchandising](HOMEPAGE-MERCHANDISING.md) for
payloads, eligibility, ranking, backups and conflict handling.

`GET /api/v1/catalog/collections/{featured|bestsellers|special}` returns all
currently eligible collection members as the existing catalog page
`{items,totalItems,page,size,totalPages}`. It accepts search/price/sort/page
parameters and keeps staff selection order or bestseller ranking by default.
PostgreSQL applies filtering and pagination before product projection. Collection
URLs are independent of product categories; homepage previews remain limited
to four. See the same merchandising contract for parameters and validation.

```text
GET /api/v1/categories
GET /api/v1/categories/{slug}
GET /api/v1/products
GET /api/v1/products/{slug}
GET /api/v1/products/{id}/reviews
GET /api/v1/products/{id}/related
```

Filtering should be server-side.

Implemented `GET /api/v1/catalog/products` price bounds are inclusive and match
one available variant's effective selling price (`priceOverride`, falling back
to the product base price). When both bounds are supplied, the same variant must
satisfy both, with on-hand stock greater than reserved stock. A base price alone
cannot match when all SKU overrides are outside the range. Filtering precedes
pagination and counts each product once; all variant options remain in the
response for explicit selection. Without price bounds, ordinary catalog reads
retain sold-out products. Collection price bounds use the same variant rule,
alongside their existing membership and eligibility checks. Public `price`,
`price-low` and `price-high` sorting uses the lowest effective variant price shown
by an unselected card, including sold-out options that remain selectable. Null
overrides inherit base price; products without variants fall back to base price.
Both directions use this minimum, with ascending product ID as the tie breaker,
before pagination. Choosing a variant updates the card without reordering results.
Admin price sorting retains its product base-price basis.

Example:

```text
GET /api/v1/products?
category=electronics&
brand=samsung&
minPrice=100&
maxPrice=1000&
sort=priceAsc&
page=0&
size=24
```

Implemented category hierarchy uses `GET /api/v1/catalog/categories` and the
existing Admin-protected `GET/POST /api/v1/catalog/admin/taxonomy/categories`
and `PUT /api/v1/catalog/admin/taxonomy/categories/{id}`. Mutations also require
CSRF. Category responses add
nullable `parentId`; the public list includes active categories. Create/update
accepts `parentId` as a category UUID or `null` for a top-level category. These
are complete updates: an omitted parent also makes the category top-level.
Unknown parents, self-parent links and moves under descendants return 400.
Brands and attributes cannot have parents. Category slugs remain globally unique.

`GET /api/v1/catalog/products?category={slug}` includes products assigned directly
to the selected category or any depth of descendants, with the existing public
product visibility, price, sort and pagination rules. Public category
`productCount` uses the same subtree scope. Admin product `categoryId` filtering
remains an exact assignment filter. Activation is per category, without cascading
to children or changing existing product publication. Active children whose
parents are absent from the public list appear as roots in storefront navigation.
Hierarchy does not change category targeting for promotion or return rules.
Category deletion still requires children to be reassigned or removed first.

Product detail and Admin `details.variants[]` add nullable `shipping` with the same
measurement fields as product shipping. Admin `variants[]` create/update accepts
this measurement set: an object replaces the complete set. Null/omitted is
allowed in drafts, but product fallback applies only to single-SKU products.
Multi-variant publication and new orders require each SKU's own measurements. Drafts may omit required measurements; publication requires
complete positive integer weight/dimensions for every persisted variant. Optional
packaging weight accepts integer zero. The catalog `ProductDto` adds `variantCount`
and `variantOptions: [{id,name,sku,price,stock}]` for explicit inline selection
from product cards. Options use effective prices and nonnegative on-hand minus
reserved stock, batched with existing product mapping; no additional per-card
request or migration is required. Primary SKU comes first, then name/ID order.
Saved wishlist projections retain their exact SKU and an empty options list. No checkout/cart client
price or measurement fields are introduced; the server resolves and snapshots
complete effective measurements on new order lines through the existing APIs.

## 5. Search

```text
GET /api/v1/search/suggestions?q=phone
GET /api/v1/search?q=phone&page=0&size=24
```

Search implementation may start with PostgreSQL full-text/trigram capabilities and later move to OpenSearch/Elasticsearch if scale and relevance requirements justify it.

## 6. Wishlist

```text
GET    /api/v1/wishlist
POST   /api/v1/wishlist/items
DELETE /api/v1/wishlist/items/{variantId}
```

Implemented customer contract: all three operations require an active signed-in
customer and return `200` with `{ "items": ProductDto[] }` and `Cache-Control:
no-store`. POST accepts `{ "productVariantId": "<uuid>" }`; the customer identity
comes from the session. Mutations require the existing CSRF token. Repeated adds
and removals are idempotent, with one saved entry per customer/variant.

Entries are returned newest first with the saved variant's current catalog price
and available stock. Out-of-stock products can stay saved. Draft, archived and
deleted products are omitted and cannot be newly saved; saved entries can still
be removed by variant ID. Saving never reserves inventory. Adding a saved item to
the cart uses the existing authoritative cart API and keeps it in the wishlist.
Guest wishlist storage and merging are outside this account-backed contract.

## 7. Cart

```text
GET    /api/v1/cart
POST   /api/v1/cart/items
PATCH  /api/v1/cart/items/{itemId}
DELETE /api/v1/cart/items/{itemId}
POST   /api/v1/cart/coupon
DELETE /api/v1/cart/coupon
POST   /api/v1/cart/reprice
```

The server recalculates all monetary totals.

Implemented `/api/v1/cart` reads and item mutations return each line's exact
`productVariantId`, `sku` and additive `variantName` from the saved catalog SKU;
`name` remains the product name. Same-product variants retain independent
quantities and prices. The cart page and drawer display variant name and SKU,
and quantity/remove controls include that identity in their accessible names.
Older responses without `variantName` still display the SKU. Variant names use
the existing batched catalog reads; no extra per-line lookup or migration is needed.

Cart quantities are whole numbers up to 50 per SKU, with the aggregate quantity
across repeated adds also capped at 50 and bounded by available stock. Add accepts
1-50; quantity updates accept 0-50, with zero removing the line. PDP, product-card
and cart controls use the same stock-limited 50-unit maximum. The PDP identifies
this as a per-variant cart cap rather than a ten-unit per-order rule.

## 8. Checkout

```text
POST /api/v1/checkout/validate
POST /api/v1/checkout/shipping-options
POST /api/v1/checkout/payment-intent
POST /api/v1/orders
```

`POST /orders` requires:

```text
Idempotency-Key: <unique-client-generated-key>
```

The earlier specification used an idempotency header to prevent duplicate charges; standardize the name to `Idempotency-Key`. fileciteturn3file1L1215-L1229

## 9. Orders

```text
GET  /api/v1/orders
GET  /api/v1/orders/{id}
POST /api/v1/orders/{id}/cancel
GET  /api/v1/orders/{id}/tracking
GET  /api/v1/orders/{id}/invoice
```

Customer endpoints must enforce ownership.

The implemented customer order and tracking responses include each line item's
optional `productId` and `image` URL. The ID targets `/product/{productId}`;
the image resolves the effective current image for that exact SKU using the
catalog's variant-image inheritance rules. Clients retain a neutral thumbnail
fallback when older responses or catalog records have no image.

## 10. Returns

```text
POST /api/v1/orders/{id}/returns
GET  /api/v1/returns
GET  /api/v1/returns/{id}
POST /api/v1/returns/{id}/cancel
```

## 11. Payments

```text
GET  /api/v1/orders/{id}/payments
POST /api/v1/payments/{id}/retry
POST /api/v1/payments/webhooks/{provider}
```

Webhook endpoint is authenticated using provider signature verification.

## 12. Admin APIs

```text
GET    /api/v1/admin/products
POST   /api/v1/admin/products
GET    /api/v1/admin/products/{id}
PATCH  /api/v1/admin/products/{id}
POST   /api/v1/admin/products/{id}/publish
POST   /api/v1/admin/products/{id}/archive

GET    /api/v1/admin/orders
GET    /api/v1/admin/orders/{id}
POST   /api/v1/admin/orders/{id}/status

GET    /api/v1/admin/inventory
POST   /api/v1/admin/inventory/adjustments

GET    /api/v1/admin/customers
GET    /api/v1/admin/customers/{id}

GET    /api/v1/admin/returns
POST   /api/v1/admin/returns/{id}/approve
POST   /api/v1/admin/returns/{id}/reject
POST   /api/v1/admin/returns/{id}/refund

GET    /api/v1/admin/reports
POST   /api/v1/admin/reports/jobs
GET    /api/v1/admin/reports/jobs/{id}
```

## 13. Pagination

The implemented operations order queue,
`GET /api/v1/admin/operations/orders`, accepts
`paymentStatus=PAID_OR_CAPTURED` to include both captured and legacy paid orders.
The database applies this group alongside search, order status and date bounds
before pagination. Exact `PAID`, `CAPTURED` and other payment-state filters retain
their existing semantics.

Shipment creation, return requests and cancellation requests reject null
elements in their quantity arrays with 400. Unknown/foreign return order-item
IDs retain the existing 404 lookup response. Carrier webhook acknowledgements
remain empty 200 responses; persisted shipment status is read through tracking
or operations detail.

Use:

```json
{
  "content": [],
  "page": 0,
  "size": 25,
  "totalElements": 120,
  "totalPages": 5
}
```

For very high-volume feeds, prefer cursor/keyset pagination.

## 14. HTTP semantics

- 200: successful retrieval/update
- 201: resource created
- 202: accepted asynchronous job
- 204: successful deletion/no-content action
- 400: malformed request
- 401: unauthenticated
- 403: authenticated but unauthorized
- 404: resource absent
- 409: business/concurrency conflict
- 422: semantic validation failure where used consistently
- 429: rate limit
- 5xx: server/integration failure

## 15. Idempotency

Required for:

- Order creation
- Payment initiation
- Refund
- Return creation where duplicate submission is harmful
- Other externally effectful commands

Persist the idempotency key, request fingerprint, resulting status and replayable response/reference.

## 16. API security

- Validate content type
- Request size limits
- Rate limiting
- Authorization on every protected endpoint
- No mass assignment
- DTO allowlists
- Safe file upload
- No sensitive information in error responses
- Audit privileged mutations

## 17. API compatibility

Never remove or rename fields abruptly.

Use:

1. Add new field
2. Release clients
3. Migrate consumers
4. Deprecate old field
5. Remove in a future breaking version

## Complete variant content

See [Shared products and complete variants](VARIANT-CONTENT.md). The Admin-only
`GET /api/v1/catalog/admin/capabilities` returns `variantContentVersion: 1`.
Modern create/update requests verify this capability before writing, then send
`variantContentEnabled: true`, `variants[].priceOverride` as each explicit selling
price, and `variants[].content` with description, primary image, ordered images,
list price (`mrp`) and status. Details advertise the version and adoption flag.
Unsupported/missing capabilities preserve the frontend draft without a write.

For adopted products, empty variant `content.image` plus empty `content.images`
means dynamic inheritance from the existing primary SKU's whole image set.
Admin responses preserve these raw empty fields; public detail/options, exact
wishlist projections and cart return effective images. Any custom image set
disables inheritance for that variant. No request or schema fields are added.

### Admin tax maintenance (2026-11-26)

Category deletion update (2026-11-27): `DELETE /api/v1/admin/tax/categories/{code}`
requires ADMIN, CSRF and a JSON body containing the reviewed `expectedRevision`
and nonblank `reason` (maximum 255 characters). It returns 204 after soft deletion,
409 for stale revisions or any assigned products (including drafts and archived
products), and 404 for missing/deleted codes.
Unlike the older unused-entry removal action below, explicit category deletion
also permits unused approved categories: their category/rate rows and approvals
are retained. The existing V68 `removed_at` markers archive the category and all
its remaining rates atomically; no new migration is needed. Archived entries are
excluded from configuration, approval work and runtime lookups. Deleted codes
remain reserved. Historical orders are unchanged. Product assignment and rate
creation take the same category lock as deletion to serialize concurrent writes.
The endpoint uses the maintenance service's existing revision checks, locks and
detailed audit records. The UI requires maintenance metadata and captures its
reviewed revision when opening the confirmation. Deploy the matching backend
before using the new UI action.

All routes below are under `/api/v1/admin/tax`, require ADMIN authorization and use the existing CSRF protection. Commands require `expectedRevision` (nonnegative) and a nonblank `reason` (maximum 255 characters). Conflicts return 409 without partial changes; missing/removed targets return 404.

- `GET /maintenance`: category/rate revisions, category product counts, removal eligibility and explanations.
- `PUT /categories/{code}`: `description`, `hsnSacCode`, revision and reason. Codes cannot be changed. HSN changes invalidate affected tax approvals.
- `POST /categories/{code}/deactivate`: blocks assigned products; retains configuration and approval history.
- `POST /categories/{code}/remove`: archives unused, never-approved categories after rate/product/order reference checks.
- `POST /rates/{id}/change`: `ratePercent`, `effectiveFrom`, revision and reason; returns the replacement `id`. Ends the source and creates an unapproved replacement atomically.
- `POST /rates/{id}/remove`: archives an unused, never-approved rule; restores its predecessor interval when removing an unused replacement.

Category/rate approval status now includes `revision`. Existing approval commands accept an optional `expectedRevision` for compatibility; the Admin UI sends the revision it reviewed. Removed entries are excluded from configuration lists, approval queues, overlap checks and effective rate lookup. Retired categories are excluded from pending approval work. V68 preserves approval provenance, revisions, archived rows and detailed tax configuration audit history.

### Approval review context (2026-11-26)

`GET /api/v1/admin/tax/approvals` adds a `changes` map keyed by
`category:{code}`, `rate:{id}` and `policy:{revision}` for pending items.
Each entry includes change kind, source sections, human change reason (nullable),
author/time, field-level before/after values, history availability, comparison
revision and intervening save reasons. Business-policy changes compare against
the last approved effective policy. Tax changes compare with the latest recorded
approval snapshot, retaining later edit reasons. Missing legacy context is explicit;
older system-generated audit reasons are not relabelled as human explanations.

Category/rate creation accepts optional `reason` for API compatibility; the Admin
UI requires it. Provided reasons must contain non-whitespace text and be at most
255 characters. V69 records structured tax change and approval snapshots. Existing
approval authorization, synthetic-data restrictions and exact revision checks remain.
Deploy the backend/migration with the new UI: the UI blocks approval when the
review-context contract is unavailable. No automatic approval or rejection is added.
