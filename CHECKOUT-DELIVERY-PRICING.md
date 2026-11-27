# Shiprocket checkout delivery pricing

Owner requirements, 25 November 2026: calculate the cheapest available courier
rate for the whole order; show courier identity only to staff; use the saved
customer delivery charge in every subsequent order, email and invoice view.

## Activation and compatibility

Deploy backend migration V66 and the matching frontend together. All new checkout
quotes use Shiprocket. Fixed-charge calculation and its configuration fields
have been removed. Historical orders keep their saved amounts; retired
`shippingCharge` and `deliveryPricingMode` keys in stored policy JSON are ignored
and never exposed by new settings responses. No policy-data rewrite or new
migration is needed for removal of those keys from the application contract.

Admin > Settings retains a **Delivery pricing** dropdown, with the explanation
below its control, separate from the returns grid. `deliveryPricingRule` defaults
to `LOWEST`. `GET /api/v1/admin/settings` advertises the supported
`deliveryPricingRules` as `{code,label}` entries, derived from the backend
`DeliveryPricingRule` registry; the UI builds its options from that list. Add a
future implemented rule to the enum and selection switch to advertise it through
the same API and dropdown. Unsupported rules are rejected. The owner mentioned
selecting the middle rate (75 for 100, 75, 50) as future work: no median rule or
placeholder option is implemented in this release.

Use the existing backend LIVE integration, API credentials, account key,
registered pickup PIN, SKU measurements and packaging settings. MOCK and
DISABLED cannot provide customer purchase rates. This change does not enable
LIVE, change credentials or book a courier. Policy changes retain the existing
production tax-approval gate. Existing optional free-delivery offers can waive
the customer fee while preserving the underlying provider quote.

## Quote and order contract

`POST /api/v1/checkout/quote` accepts `pincode` (six-digit Indian PIN) and
`paymentMethod` (`COD` or `RAZORPAY`) alongside `stateCode` and `couponCode`.
These inputs are required by the delivery-pricing service for every new quote. The server reads the cart, prices,
discounts, SKU measurements and packaging policy, estimates one packed parcel,
and calls `GET /courier/serviceability/`. Declared value is discounted goods
including product GST; dimensions and packed weight come from the existing
planner. Prepaid/COD requests are distinct. Existing provider `rate` parsing and
COD eligibility filtering remain authoritative; COD charges must not be added
again to an already combined provider rate.

Choose the lowest valid nonnegative rate, breaking equal-price ties by courier
ID. The quoted rate becomes the stated customer delivery fee, subject to the
saved optional free-delivery policy. Existing inclusive/exclusive seller GST
treatment and deterministic line-level delivery allocations are preserved.
Account acceptance should compare actual serviceability responses, COD fee
breakdowns and billed provider costs; mocked tests do not prove those facts.

A five-minute PostgreSQL quote snapshot is bound to customer, cart commercial
fingerprint, destination state/PIN, payment method, declared value, packed
measurements, packaging/policy revisions, pricing rule, pickup PIN, provider mode and account.
Its random identity is included in the existing checkout quote hash. Matching
requests reuse it; concurrent inserts retain a still-fresh quote. Failures are
not cached. Instance limits allow four concurrent uncached lookups and 60 per
minute; expired records are removed in bounded batches during quote writes.

Placement recalculates local commercial inputs and validates a fresh stored
quote, with no network call while inventory/promotion locks are held. Expiry,
changed inputs or a changed quote require a refreshed customer review before
acceptance. Existing order/payment idempotency remains unchanged. No eligible
courier produces 422; provider/configuration/packing failures do not produce a
guessed fee. Provider failures use a generic retryable 503 response.

## Durable amounts and visibility

V66 adds `checkout_delivery_quotes` and nullable
`orders.delivery_quote_snapshot`. Acceptance copies the quote into the order
and writes its customer fee to existing `orders.shipping_total`, with the
existing item delivery/GST allocations. Later provider prices, bookings or
policy edits cannot reprice that order. Existing invoice, notification,
payment, cancellation and return allocations read those saved commercial
amounts. Partial cancellation/credit notes continue their existing allocation
rules; they do not request a new customer delivery fee.

Customer quote and order DTOs contain the amount, with no quote courier fields.
Customer tracking returns a null carrier and no private delivery-quote snapshot,
and displays the saved delivery amount. Staff order details expose
`commercial.deliveryQuote` and label it **Checkout delivery quote**, separate
from the actual booked courier/cost. The existing external Track package link
remains available, as explicitly confirmed by the owner; that third-party page
may display the actual courier name.
Cart and general storefront messages say delivery is calculated at checkout
because the cart has no confirmed destination/payment method. Its delivery
amount remains zero as an unresolved estimate, not a free-delivery promise.

## Verification

The database-backed delivery tests cover cheapest whole-cart rates, stable
cached quotes, payment/PIN changes, expiry, replay, unavailable routes,
provider failures, missing measurements, free-delivery overrides, admin-only
courier identity and saved invoice/email amounts. Existing checkout, policy,
provider HTTP-wire and invoice tests remain applicable. Frontend tests cover
valid-PIN gating, payment changes, stale-response rejection, retry behavior,
settings activation, customer visibility and the separate admin quote panel.

Official provider contract: [Shiprocket API](https://apidocs.shiprocket.in/).

### Settings and storefront refresh clarification (26 November 2026)

Every saved business-policy revision retains the existing exact-revision tax
approval requirement. Settings help/save text directs the Admin to GST & tax;
the action is labelled Approve business policy because it includes seller,
price-treatment and delivery settings. Existing accepted orders keep snapshots.

Checkout displays current configured delivery/free-shipping terms before address
completion. Actual GST, delivery charges and totals still require a valid state,
PIN and server quote. The public policy cache refreshes on mounting and on return
to the page (focus/visibility); concurrent requests are deduplicated. Refreshed
policy data triggers a new checkout quote while preserving entered delivery
fields. Saved-order/payment recovery continues to display its accepted snapshot.
