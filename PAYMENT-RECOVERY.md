# Customer payment recovery

Customers can continue or retry payment on the existing order from checkout,
order confirmation, or order tracking. Order links use `/checkout?order=...` and
work with an empty cart and without the original tab's session storage.

`POST /api/v1/orders/{orderNumber}/payment/recover` requires authentication,
order ownership, and CSRF. It returns the existing `CheckoutResponse` contract:
the current order plus payment checkout details only when retry is permitted.
It never creates a replacement local order or changes commercial snapshots.
Provider setup recovery uses the original checkout key, receipt, and existing
provider-order creation lease.

Before returning payment details, recovery queries the provider and applies
observed payment state through the existing reconciliation/persistence rules.
Authorized, captured, refunded, uncertain provider attempts, review, cancelled,
and expired orders cannot reopen payment. A provider lookup failure fails closed.
Only pending/failed/retry-required online orders with an eligible local payment
and unexpired active inventory reservations can continue. Webhooks and scheduled
reconciliation remain authoritative recovery paths for delayed events. A late
capture after stock release follows the existing payment-review policy.

The UI distinguishes payment retry from checking status. A successful provider
callback followed by a confirmation/network error disables payment until an
explicit status check succeeds. Reopening payment always performs server
recovery first. SDK failure closes the failed modal before a new attempt.
Script downloads share an in-flight promise, time out after 15 seconds, and
remove failed scripts so another attempt can download again.

Temporary checkout-restoration failures retain saved recovery details and block
new placement until recovery is retried. Unauthorized/missing-order responses
discard saved private details. Account changes prevent late responses from
rendering another customer's order. Uncertain place-order responses replay the
original saved request/key rather than creating a fresh attempt.

Deploy the matching backend and frontend together; the frontend requires the
new recovery endpoint. No database migration or payment-provider configuration
change is needed. Automated tests use mocks/sandbox payments only. Live provider
and browser acceptance should cover decline/retry, SDK network failure, refresh,
cross-tab status updates, delayed capture, expiry, and provider outage.

The same-order, server-side status-check approach follows Razorpay's
[Standard Checkout best practices](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/best-practices/).

## Verification — 2026-12-04

- The payment/checkout regression run passed 75 backend tests using disposable
  PostgreSQL/Redis and sandbox payments. The final isolated mock-only run passed
  25 tests, including one additional interrupted-setup case: 76 distinct backend
  tests across both runs. The disposable services were removed by the runner.
- All 67 distinct frontend tests passed across checkout, tracking, SDK loading,
  and order recovery. Coverage includes server `RETRY_REQUIRED`, reuse of the
  original checkout key/coupon, empty-cart recovery, temporary restoration
  failures, confirmation timeouts, SDK failure/timeout/retry, and late responses
  after leaving an order page.
- TypeScript/Vite production build, backend `bootJar`, scoped Spotless formatting,
  focused lint, and whitespace checks passed. Existing Sass notices and the
  existing confirmation/tracking effect lint warnings remain.
- Initial verification encountered a blocked Gradle sandbox connection and a
  frontend worker-start timeout. Backend verification used the approved local
  test runner; frontend verification passed with one thread and a longer test
  timeout. Regression fixtures were updated to distinguish explicit stock
  rejection from uncertain network outcomes and to require recovery before a
  changed checkout. An editing-time encoding issue was corrected before the
  successful builds.
- No live transaction, provider-setting change, browser acceptance, application
  restart, or deployment was performed. Restart the matching backend and refresh
  the frontend to use the new recovery endpoint.
