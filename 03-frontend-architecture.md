# PART III — Frontend Architecture

## Implemented storefront incremental browsing — 2026-11-17

Category, All Products, collection and `/shop` listings show 16 products per
request. As of 2026-11-22, an IntersectionObserver appends the next batch when the
end of the list comes within 300px below the viewport. The Load more products
control remains available for keyboard use and browsers without that API.
Automatic loading waits for URL-depth restoration, stops at the server-reported
end, and pauses after an error until the customer explicitly retries. Observer
cleanup ignores queued callbacks from prior filters or completed batches. Existing cards
remain during subsequent requests and failures; retry requests the same batch.
Filter/sort/category/search scope changes reset the visible depth. The page-size
selector and templated promotional summary are removed; only existing collection
introductions remain because the public category DTO has no description field.

A dedicated public TanStack infinite-query cache isolates browsing from homepage
and Admin catalog state. Query keys cover the effective collection/category,
search, price cap and ordering; Axios consumes the query AbortSignal so late
responses cannot replace a new scope. Duplicate product IDs are collapsed while
retaining server order. Counts use the latest fetched batch's server totals.
Freshness is one minute and inactive entries expire after five minutes; checkout
and purchase validation remain authoritative.

`page=N` now records N visible fixed-size batches rather than one replacement
page. Direct visits/refresh reconstruct that depth until the server-reported end.
Legacy `size` parameters do not control requests and are discarded on subsequent
filter/navigation changes. Load more and view changes replace the current history
entry; `view=list` survives product navigation. Only scroll offsets keyed by
history-entry ID enter sessionStorage. The root scroll handler delegates these
routes to the listing, which restores after the requested batches render.

Category content expands to 1480px with a 240px sidebar. Grids use four columns
at 1400px+, three where laptop/tablet space permits, two on mobile or constrained
desktop widths, and one below 360px. Skeleton grids follow the same breakpoints.
Keyboard activation transfers focus to the first appended product; automatic
loading preserves focus. Status text announces progress. No backend/schema/
dependency/configuration changes are needed.

## Implemented whole-product draft copy — 2026-11-16

The catalog row Duplicate action navigates to `/admin/products/new` with only a
validated source product ID in link state. A transient query scopes the protected
source read by staff identity and roles, forwards an AbortSignal, does not refetch
on focus and is discarded on exit. A role/account change remounts the copy and
cannot reuse the prior representation or late response. Existing catalog routes
and backend authorization remain authoritative. Inventory does not expose this
action. No source record or inventory projection is stored in history/storage.

`productDraftCopy` builds an allowlisted ProductInput rather than spreading server
fields. It clears product/variant identity, versions and inventory projections,
sets product active=false and every variant DRAFT/initialStock=0, and preserves
editable classifications, descriptions, per-variant prices, specifications,
measurements and media URL references. The source primary variant is first so
new-form image inheritance and the legacy envelope stay coherent after IDs are
removed. Legacy shared content is converted through the existing variant editor
mapping; missing multi-SKU measurements are not fabricated. Mutable nested fields
are copied independently. Names retain the 255-character limit with “ (Copy)”;
100-character SKUs use a fresh UUID-based COPY suffix and per-variant ordinal.
Backend uniqueness/validation remains authoritative, and errors preserve drafts.

The existing form is reused with dirty state initialized against blank defaults,
so navigation/beforeunload guards apply immediately. The copy entry survives
query-driven tabs even when Router link state is replaced; a different copy
request at the same pathname is also guarded. Source query refresh cannot
overwrite edited fields. Category/brand/tax selects follow their form values as
asynchronous options arrive, and full SKU labels wrap within mobile cards.

Duplicate performs no mutation. Explicit Save uses the existing create API;
publication, archive/delete, stock adjustments and source records are unaffected.
No new backend/schema/configuration contract is introduced. See
[verification and increment patch](../output/admin-product-copy-20261116/README.md).

## Implemented Orders quick-filter presets — 2026-11-16

`OrdersQueue` defines six presets over the existing order status, payment status
and pickup-today filter fields. Active state is derived from exact equality of
all three effective URL-backed props, excluding page/search/date context. A
custom combination has no pressed preset. No local preset ID or browser storage
can diverge from the URL.

All orders clears those three fields; Awaiting fulfillment (confirmed) uses
`status=CONFIRMED`; Today's pickups uses `pickupToday=true`; COD due uses
`paymentStatus=COD_DUE`; Paid retains `PAID_OR_CAPTURED`; Cancelled uses
`status=CANCELLED`. Applying any preset replaces all three fields and resets
pagination/row selection while retaining search/dates. This deliberately changes
the former quick-filter behavior that preserved an independently combined pickup
flag: staff can still build that combination through detailed controls, but it
will be shown as custom rather than falsely matching a preset. Confirmed is not
an aggregate of processing/partly shipped orders, and payment PAID is not treated
as an order state. No new fulfillment/exception/collection contract is invented.

Native `aria-pressed` buttons remain in a labeled group. Left/Right wrap focus;
Home/End move to the first/last preset. Enter/Space apply separately, leaving
browser-modified shortcuts untouched. Buttons are disabled during a command.
The Sass strip has horizontal overflow containment, visible focus and 44px
minimum heights. Server queries remain authoritative and no mutation is added.
See [verification and review diff](../output/admin-order-presets-20261116/README.md).

## Implemented Returns/Refunds queue context — 2026-11-16

`returnStatus` remains the supported URL filter for both queues. Its active chip
uses the Orders chip style and a humanized label. Native button activation clears
that parameter and `page`, preserving other URL fields, then focuses the existing
Return state select with `preventScroll`. The chip is disabled during a command
and is not rendered in detail view.

Return-detail links keep canonical `/admin/returns/:id` hrefs and carry only the
originating pathname/query/hash in `returnQueueUrl` link state. Back restores that
exact Returns or Refunds queue URL, including pagination. Consuming state validates
the destination against the two canonical queue paths, rejecting external,
unrelated, detail, backslash and control-character destinations. Direct/new-tab
details without state retain the `/admin/returns` fallback. Navigation state is
not an authorization source or record cache; existing routes/capabilities and
protected reads remain authoritative. No queue search/status contract is added.

The dashboard selects the stable auth user object before deriving roles. This
avoids an unstable empty-array store snapshot when signed out; the existing access
gate renders without protected queue/detail requests. See
[verification](../output/admin-return-queue-20261116/README.md).

## Implemented Orders selected-page CSV — 2026-11-15

`OrdersQueue` tracks selected backend order IDs only for the loaded page. Its
selection scope includes staff identity/roles and every queue filter/page field;
a response replacement or loading transition also clears it. Guarded render-time
state adjustment prevents an old selection from surviving a scope change before
an effect runs. Filter/page/refresh actions clear immediately. Preview-only URL
changes leave the mounted queue and its selection intact. No selection is stored
in URL parameters or browser storage.

Native row/header checkboxes support keyboard use and a DOM indeterminate state.
Their labels have 44px minimum targets, with select-all still visible over mobile
cards. A contextual status announces loaded-page selection counts. Clear restores
focus to the persistent export control. Busy, unavailable and empty states disable
the relevant controls. Export always intersects selected IDs with loaded rows in
queue order; an empty selection exports the page. Filenames distinguish
`orders-page-N.csv` and `orders-selected-page-N.csv`. Existing CSV escaping,
formula neutralization, UTF-8 BOM, CRLF and authorized row-field projection remain.
Selection/export introduce no query, backend capability or mutation. Cross-page
selection and bulk commands still need separate contracts. See
[verification](../output/admin-selected-csv-20261115/README.md).

## Implemented Admin package preparation/review — 2026-11-15

Assisted preparation mounts `PackageMeasurements` only for Admin/Fulfillment.
It reads the minimal box-preset projection, scoped to staff identity and roles,
and fills rounded-up whole-cm outer dimensions. There are no fabricated default
measurements or automatic gross-mass values. The measured weight and quantity
drafts remain explicit inputs to the existing idempotent prepare command. Preset
refresh/revision changes never silently overwrite measurements; manual edits
switch to custom dimensions. Staff changes reset measurement drafts. Transient
preset failures permit custom measurements; authorization loss hides protected
workbench data through the existing error boundary.

Automatic workbench review queries jobs with an exact order-number filter and
also rejects unrelated returned plans. Existing queue review and permitted,
versioned/reasoned retry remain available. Saved estimates expose source, box
code where applicable, outer dimensions/mass and packaging revision. Missing
metadata is shown as unavailable. Provider queued/uncertain states do not imply
creation, AWB or handover. The assisted form stays hidden for DASHBOARD_ORDER.

`ShipmentMilestones` uses only saved shipment status, timestamps, applied events
and the existing provider read's explicit AWB. It does not infer skipped stages
or accept ignored events as evidence. Staff without provider-read controls see
AWB as unconfirmed here. Exceptions/cancellation and raw history remain visible;
the latest applied event is labeled as such, without inventing a sync/ingestion
time. The timeline issues no requests or commands. Existing provider controls,
invoice gates and stock transitions remain authoritative. See
[Priority 3 verification](../output/admin-logistics-20261115/README.md).

## Implemented Admin route discovery — 2026-11-15

The sidebar and Quick jump palette share `layout/adminNavigation.ts`, retaining
existing route/capability mappings. Quick actions enter existing forms or queues;
they never execute record commands. Both navigation surfaces use the active
capability projection, and palette selection checks the capability again. Backend
authorization remains authoritative. No protected entity search is introduced.

Pinned `cmdk` 1.1.1 supplies an inline combobox/list inside one React-Bootstrap
Modal; `Command.Dialog` is not mounted. Application filtering requires every
search token to occur in the label, path, group or explicit aliases, avoiding
irrelevant fuzzy results. Ctrl+K/Cmd+K and the visible topbar trigger open it;
arrow keys, Enter, Tab boundaries, Escape and focus restoration are supported.
Composition/repeated shortcuts and other open dialogs are respected. Route or
staff identity changes reset the palette. Existing order/finance search remains.

Collapsed links expose accessible names plus body-portaled, hoverable labels on
hover/focus, dismissible with Escape. Products and taxonomy destinations have
distinct SVGs. Narrow layouts keep the trigger accessible and the command list
scrollable with its footer visible. Existing Bootstrap/Sass styling is retained.
See [Priority 2 verification](../output/admin-command-palette-20261115/README.md).

## Implemented Admin order-queue preview — 2026-11-15

Queue View links retain canonical detail hrefs for direct/new-tab navigation and
intercept ordinary in-app activation to add `preview` to the queue query string.
The queue stays mounted while a read-only React-Bootstrap Offcanvas shows the
order snapshot. Closing/Back returns to the queue history entry; Forward reopens it.
Direct preview URLs close through a safe replacement. The preview has explicit
Tab boundaries, Escape/Close and originating-link focus/scroll restoration.
Full-workbench navigation carries validated relative queue context, with no
record payload or credentials in history/browser storage. Filter chips preserve
the existing URL filter model and reset only pagination plus the chosen filter.
Preview queries are scoped to staff identity/roles, cancelled on close and not
retained after use; no command or provider polling panel is mounted. See
[verification](../output/admin-order-preview-20261115/README.md).

## 1. Recommended architecture

Use React + TypeScript with a feature-oriented architecture.

Prefer a single frontend repository with clearly separated applications/routes:

```text
frontend/
  src/
    app/
    routes/
    features/
      auth/
      catalog/
      search/
      cart/
      checkout/
      orders/
      returns/
      wishlist/
      account/
      notifications/
      admin/
      inventory/
      payments/
      reports/
    components/
      ui/
      forms/
      tables/
      feedback/
    api/
    store/
    hooks/
    lib/
    styles/
    types/
```

The customer and admin areas should be independently code-split.

## 2. State management

Use Redux Toolkit or Zustand for true application state.

Use a server-state solution such as TanStack Query where appropriate instead of placing every API response into global state.

Separate:

- Server state
- UI state
- Form state
- Session state
- Cached reference data

Do not create a global store containing everything.

## 3. Routing

Use route guards for:

- Authenticated customer routes
- Admin routes
- Permission-specific admin routes

The frontend guard is only UX protection. Backend authorization remains mandatory.

## 4. API client

Create a single typed API client layer.

Responsibilities:

- Base URL
- Credentials
- Request IDs
- Idempotency headers
- Serialization
- Error normalization
- Refresh/session handling
- Retry policy
- Timeout
- Abort/cancellation

Do not scatter raw Axios/fetch calls throughout components.

## 5. Authentication

Preferred browser model:

- Secure, HttpOnly, SameSite cookies for session/refresh credentials where compatible with deployment.
- Short-lived access/session material.
- CSRF protection when cookie authentication is used.
- Never place long-lived sensitive tokens in localStorage.

The earlier source specified HttpOnly cookies; this blueprint retains the security goal while making CSRF and session rotation explicit. fileciteturn3file1L1124-L1146

## 6. Forms

Use React Hook Form plus a schema validation library.

Every form supports:

- Client validation
- Server validation
- Dirty tracking
- Submit state
- Field-level errors
- General error
- Successful save
- Unsaved-change warning

Never assume client validation is authoritative.

## 7. Component architecture

Create reusable primitives:

- Button
- Input
- Select
- CurrencyInput
- DateRange
- Modal
- Drawer
- Toast
- Alert
- Badge
- Table
- Pagination
- DataGrid
- EmptyState
- ErrorState
- Skeleton
- FileUploader
- ConfirmDialog
- StatusTimeline

Then compose domain components from these primitives.

## 8. API caching

Cache only data where stale data is acceptable.

Good candidates:

- Categories
- Product detail
- Product listing
- Shipping metadata
- Static configuration

Never blindly cache:

- Inventory availability during checkout
- Payment status
- Order authorization decisions

## 9. Optimistic updates

Use only where rollback is safe.

Good:

- Wishlist toggle
- Read/unread notification
- Local preference

Avoid optimistic mutation for:

- Payment
- Inventory reservation
- Order placement
- Refunds

## 10. File uploads

Use presigned object-storage URLs.

Flow:

1. Request upload authorization
2. Upload directly to object storage
3. Confirm upload with backend
4. Backend validates ownership/content metadata
5. Persist asset reference

Do not stream large images through the application server unnecessarily.

## 11. Frontend security

- Escape rendered user content
- Sanitize rich text at trust boundary
- Do not inject arbitrary HTML
- Never expose secrets
- Avoid sensitive data in URLs
- Use CSP-compatible code
- Prevent open redirects
- Validate file types and sizes
- Do not trust hidden UI fields for authorization

## 12. Performance

- Route-level code splitting
- Lazy admin bundle
- Image optimization
- Responsive image sizes
- Lazy loading below-fold content
- Virtualization for genuinely large lists
- Debounced search
- Abort stale requests
- Avoid unnecessary re-renders
- Analyze bundles in CI

## 13. SEO/customer storefront

Public product deep links now receive backend-generated HTML metadata through the frontend Nginx route, then boot the CSR application from the current Vite entry. This covers product share previews and structured data without changing admin rendering. Category pages remain CSR; use SSR/SSG or another server-visible strategy if category search indexing becomes a requirement. See [Product SEO](SEO.md).

The earlier specification explicitly called out SEO/speed for the storefront and CSR/code splitting for the admin application. fileciteturn3file1L1051-L1055

## 14. Error boundaries

The implemented root route boundary distinguishes router 404 responses from
unexpected failures. Unknown storefront URLs display `404 / Page not found`
with links to Home (`/`) and all products (`/category/all`), without a reload-only
loop. Unexpected failures retain Reload page and the same navigation links with
a safe generic explanation; raw exception messages and response bodies are not
rendered. Recovery does not depend on loading the storefront header/footer or
their API requests. Admin unknown child routes retain the protected Admin page.

Provide:

- Application-level boundary
- Route-level boundary
- Feature-level recovery where useful

Log correlation/request IDs, not sensitive user data.

## 15. Frontend observability

Capture:

- Route performance
- API latency
- JS errors
- Failed mutations
- Checkout abandonment signals
- Web vitals
- Client-side correlation ID

Avoid logging payment credentials, passwords, full addresses or unnecessary PII.
