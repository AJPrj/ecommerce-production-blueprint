# Customer order confirmation email

Owner-approved on 2026-11-19. Each successfully placed order requests one customer
email in the checkout transaction. COD is confirmed at placement; online orders
receive an acknowledgement with payment pending. Placement does not prove payment
capture. This email is separate from admin placement alerts and invoice delivery.

## Confirmation-page guidance — 2026-11-20

The customer confirmation page shows the saved checkout email address with a
reminder to check for order and separate invoice emails, including spam/junk.
Pending/review payments use acknowledgement wording. Failed/expired/cancelled
orders omit this placement guidance. No confirmation-delivery claim is inferred
from saving an order; that email's outbox status is not part of the order API.
The invoice section uses its existing email metadata to distinguish waiting,
sending, delayed, sent, terminal failure and no email request, while retaining
the invoice download. Sent means SMTP acceptance, not proven inbox delivery.
No API, configuration, migration or email delivery behavior changes.

## Template

The branded HTML email and plain-text alternative include the customer's greeting,
order number/date in Asia/Kolkata, payment method/status, saved item/variant names,
quantities, unit prices, line amounts, subtotal, optional discount, delivery charge
or Free, GST and total, saved delivery address/phone, authenticated View order link,
and support contact. GST-inclusive snapshots label GST as included; exclusive
snapshots show GST separately. Item amounts are before the separately shown order
discount. No delivery estimate or shipment-email promise is invented.

Templates: `src/main/resources/notification/customer-order-email-body.*`.
Customer values are HTML-escaped and substitution is one pass. Links come only
from trusted backend configuration. The recipient is the saved checkout contact
email. Support is also Reply-To. Viewing the order requires the purchasing account;
no bearer token is included in the email.

## Reliability

V64 adds unique and ready indexes for `CUSTOMER_ORDER_PLACED` in the existing
outbox. Its immutable snapshot includes customer contact/address data. Restrict
database/diagnostic access and include payloads in deployment retention handling.
Replayed checkout does not enqueue or dispatch another message. Rollback removes
the email intent with the order. No email is requested while disabled; historical
orders are not backfilled. Disabling also stops processing existing requests.

After commit a bounded two-thread executor attempts the specific event immediately,
outside the checkout request thread. Its queue holds 64 tasks. Saturation or a
restart leaves durable work for the five-second scheduled worker. SMTP runs outside
database transactions. Claims use SKIP LOCKED, leases and claim tokens. Expired
leases recover; transient errors retry with exponential backoff/jitter up to eight
attempts by default. Invalid payloads, authentication/preparation failures and
exhaustion enter DEAD_LETTER. Delivery failure never rolls back a saved order.

SMTP delivery is at least once: a crash after provider acceptance but before
recording success can produce a duplicate. Retries use a stable event Message-ID.
No recipient, address, body or provider exception text is logged. Metrics:
`ecommerce.notifications.customer_order.deliveries` and `.runs` by outcome, plus
`.duration`. Dead letters require operator review and a deliberately selected
database recovery after correcting the cause; do not replay published messages.

## Enablement

Reuse the existing `SMTP_*` settings and a verified sender. Set on the backend
deployment, or in `java-ecommerce-app_latest.env` when using backend-start.ps1:

```dotenv
CUSTOMER_ORDER_EMAIL_ENABLED=true
CUSTOMER_ORDER_EMAIL_WEBSITE_URL=https://your-actual-storefront.example
CUSTOMER_ORDER_EMAIL_SUPPORT_EMAIL=support@eyeonbay.com
# Optional; otherwise inherits ADMIN_ORDER_EMAIL_FROM.
CUSTOMER_ORDER_EMAIL_FROM=your-verified-sender@example.com
```

The URL must point to the actual frontend, without credentials, query or fragment.
HTTPS is required except HTTP on localhost/127.0.0.1 for development. Default:
https://eyeonbay.com. Set it explicitly for staging or other deployed frontends.
Sender/support mailboxes, URL and worker limits are validated at enabled startup
without contacting SMTP. Existing finite SMTP timeouts apply.

The feature defaults off, independently of admin/invoice email. Rebuild/restart
to apply V64 and configuration. Live provider settings are not changed by this
implementation. Controlled tests do not establish actual provider/inbox delivery.
