# E-Commerce Implementation Tracker

### Footer policy documents — 2026-12-24

- The footer and site-directory links use the five owner-supplied Word document
  titles, retaining existing routes and aliases. Shipping, refund, privacy, terms
  and contact defaults now contain the supplied text, replacing placeholder copy.
- Extracted all 357 body paragraphs with Word list numbering and explicit line
  breaks preserved. The owner explicitly requested document-specific addresses
  and return periods: Terms retains 7 days; Refund retains 3 days; Privacy retains
  Pullaniparambath Building while the other documents retain their own addresses.
  No business-policy normalization or legal/compliance approval is implied.
- Existing system-seeded pages use the new document defaults in the frontend,
  including the admin editor. Pages saved by staff retain their custom content.
  This is a frontend default update; no database migration or server-side stored
  page mutation was performed. Staff saves still use the existing page API.
- Shared policy rendering preserves headings, ordered/unordered lists and address
  line breaks. Contact retains its support form; maintenance policy modals render
  the same formatted defaults. Existing checkout/refund business rules are unchanged.
- Verification: all 357 source paragraphs passed a verbatim-content comparison;
  35 focused tests, TypeScript/Vite production build, focused lint and changed-file
  Prettier checks passed. Existing Sass notices remain. The initial checks caught
  an ambiguous Privacy Policy query (newsletter consent has a second legitimate
  link) and unused old helpers; scoped navigation queries and helper cleanup fixed
  these. Changes are local; no deployment or GitHub push was performed.
- Local Chrome checks followed all five footer links at 1280px and 390px widths,
  confirming every source body paragraph, correct routes, policy/footer widths,
  preserved saved admin copy and the contact form. API data was mocked. Browser
  evidence is in `output/footer-policies-20261224/browser-results.json`; the width
  check is scoped to the changed policy content/footer, excluding existing header
  icon-font fallback overflow in the offline preview.

### Dedicated admin hostname — 2026-12-24

- Configured the production VPS for `https://admin.eyeonbay.com/`, redirecting
  the root to the existing `/admin/login` page. The existing frontend image,
  assets and same-origin API serve the subdomain. Owner refinement: storefront
  `/admin` and `/admin/...` requests now return 404 with no redirect on both HTTP
  and HTTPS, including `www`. Staff authentication APIs under
  `/api/v1/auth/admin/` are also blocked on the customer hostnames.
- The frontend root route loader returns not-found for customer-hostname admin
  paths, including internal SPA navigation, mixed-case and encoded paths. The
  customer maintenance page omits the staff sign-in link. Local development and
  admin-hostname routes retain their existing behavior.
- Issued a separate Let's Encrypt certificate with HTTP-01 renewal and a
  post-renewal Nginx reload. Added the exact admin CORS/Turnstile hostname and
  updated staff order-email links, retaining required Turnstile enforcement and
  host-only session cookies. Initial hostname setup recreated the existing backend
  image; the later customer-hostname correction recreated only the frontend.
- Built the frontend correction from the exact deployed source revision
  `9f24ae40861618820ec86a168f037134d398ce44`, excluding unrelated support-page work.
  Its static assets layer onto the existing pinned runtime without dependency
  changes. The VPS-local `admin-host-only-20261224` image is selected in
  `images.env`; no image or source was pushed. Include the saved local source
  guard in the next normal frontend release. Build inputs, activation/rollback
  script and browser evidence are in `output/admin-domain-only-20261224/`.
- Backed up the former site and private runtime environment on the VPS before
  activation. Deployment templates, an idempotent private-env helper and setup/
  rollback instructions are in `eyeonbay-deployment`.
- Verification passed Nginx validation, trusted HTTPS login (200), the admin root
  redirect, admin-origin CSRF (200), login CORS preflight (200), backend
  health and storefront availability (200). Local helper checks covered existing
  values, protection flags, idempotence and atomic duplicate-key rejection.
  The correction additionally passed 29 frontend tests across hostname routing,
  storefront availability and the admin console; TypeScript/Vite build, focused
  lint and whitespace checks passed. Existing Sass notices remain.
- Live checks confirmed 404 without Location headers for customer admin paths
  over HTTP/HTTPS and `www`, mixed-case/encoded paths and staff login POST API;
  customer home/CSRF and admin login remain 200. All four containers are healthy.
  A headless Chrome acceptance check confirmed the customer staff link is absent,
  internal SPA navigation shows Page not found with no login fields, and the admin
  hostname renders the login heading/email/password fields. The first browser
  attempt needed the installed Chrome channel; the next timed out waiting for
  challenge network activity to stop. The final page-readiness check passed.
  Full staff password/email-code sign-in remains unverified. No credentials were
  submitted or mail sent.

### SEO and newsletter availability review fixes — 2026-12-13

- Product deep links now return product-specific HTML metadata before JavaScript,
  then load the current Vite app assets. Existing slugs remain stable when names
  change. Sitemap URLs use the configured `STOREFRONT_PUBLIC_ORIGIN` instead of
  request Host. See [Product SEO](SEO.md).
- Newsletter confirmation and unsubscribe pages and POST APIs stay usable during
  maintenance and staff preview; signup remains gated.

### Newsletter subscriptions and campaigns — 2026-12-13

- Replaced footer-only scrolling and local success messages with `/newsletter`,
  a shared consent/signup form, backend persistence and queued confirmation email.
  Confirmation and unsubscribe pages clear bearer fragments and require explicit
  CSRF-protected actions. Guests can subscribe without a customer account.
- ADMIN-only Newsletter workspace provides subscriber counts/filtering/pagination,
  versioned drafts, explicit review/queue, frozen confirmed audiences, delivery
  counts and eligible terminal-failure retries. Queued content is immutable and
  send replay/concurrency cannot duplicate the audience.
- V78 adds subscriber consent states, campaigns, a leased delivery outbox and bounded
  hashed request budgets. Purpose-separated signed tokens are reconstructed from
  non-bearer generations without storing raw links. Current consent is rechecked
  before sending; unsubscribe suppresses waiting mail and requires fresh confirmed
  consent for later enrollment. Existing order/invoice/account email is unchanged.
- Reuses existing SMTP with disabled-by-default `NEWSLETTER_*` configuration. No
  live provider settings, environment files, production data or deployment changed.
  See [Newsletter](NEWSLETTER.md) for setup and remaining operational limits.
- Verification passed **42 distinct backend tests**: the first 38-case run covered
  newsletter (21), storefront pages/social links (7), security failures (8) and
  migration upgrade preservation (2). The final newsletter-only run passed 25
  cases, adding disabled-signup/continued-unsubscribe, disabled draft preparation
  and the full admin HTTP workflow. Both runs used fresh disposable PostgreSQL 16
  and Redis 7, mocked newsletter SMTP, disabled other providers and automatic
  container/volume cleanup. Java compilation, scoped Spotless and `bootJar` passed.
- **67 frontend tests across six suites** passed for newsletter signup/actions,
  footer routing, admin review/queue, promotional-popup exclusions, info pages and
  the admin console. A final two-case action-title/StrictMode check also passed.
  TypeScript/Vite production build, focused ESLint and whitespace checks passed;
  existing Sass deprecation notices remain. The first new admin tests exposed an
  ambiguous campaign-button accessible name; explicit labels fixed all four cases.
- Browser checks verified the local newsletter page at desktop and 390px phone
  sizes (no horizontal overflow), plus the standalone unsubscribe screen. Checks
  caught/fixed the missing storefront layout class and excluded newsletter routes
  from promotional popups. No live mailbox confirmation/campaign send was tested.
  The initial native PostgreSQL fallback could not connect; the successful runs
  used the repository's disposable Docker services instead.

### Staff session lifetime — 2026-12-05

- Added configurable 30-minute inactivity and 8-hour maximum authenticated
  staff-session defaults, enforced server-side using Redis session attributes.
  Ordinary API traffic/polling cannot move either authentication time or the
  explicit activity timestamp; only the authenticated CSRF-protected activity
  endpoint renews idle time. The maximum lifetime never renews.
- Frontend reports sampled trusted foreground interactions, with cancellation,
  bounded frequency and no timer-driven keepalive/retries. Existing staff
  sessions require reauthentication. Customer session policy is unchanged.
- No migration, new service or deployment. Matching frontend/all backend replicas
  must be rolled out together. See [staff sessions](ADMIN-SESSIONS.md).
- Verification: 13 focused backend and 21 frontend tests passed, along with
  backend packaging, frontend production build and focused frontend lint.
  Redis integration coverage was compiled but not run: Docker's engine was
  stopped. Existing sessions and coordinated rollout are documented.

### Authentication bot protection — 2026-12-04

- Added optional Turnstile to customer login/registration, staff password login,
  and customer forgot-password. Tokens travel in a dedicated header; backend
  method annotations fix the expected action. Server-side success, exact hostname,
  timestamp and action checks fail closed. Widget loading/expiry/errors, retries,
  proof reset, and required-but-missing configuration have explicit UI states.
- V75 adds bounded hashed verification budgets before external calls. Existing
  login/registration budgets remain; staff password attempts now share the
  account budget. Added explicit trusted proxy address resolution, configurable
  authentication limits and bounded SQL/transaction behavior. Corrected older
  throttle documentation that described controls not wired into this branch.
- Production activation requires approved hostnames, real Cloudflare keys, both
  required flags, and verified proxy/origin settings. No Cloudflare settings,
  hosting secrets, application restart, live provider calls, or deployment were
  performed. Setup and verification are recorded in [Turnstile](TURNSTILE.md).
- Verification passed 65 distinct backend and 56 frontend tests across the final
  regression runs, including dummy-key policy, malformed responses, repeated
  forwarding headers, and preserved staff email-code verification. Both builds,
  scoped Java formatting, focused frontend lint and whitespace checks passed.

### Customer payment retries and recovery — 2026-12-04

- Fixed checkout's retry eligibility to include the backend's `RETRY_REQUIRED`
  state. Failed SDK attempts close their modal and use application-controlled
  retries; script downloads share loading, have a bounded timeout, and remove
  failed downloads before retry.
- Added owner/CSRF-protected payment recovery on the existing order. Provider
  reconciliation precedes retry, with authorization/capture/unknown/review gates
  and active reservation expiry checks. Order confirmation/tracking link to
  checkout recovery, including empty-cart and missing-session-storage cases.
- Uncertain confirmation offers an explicit status check. Temporary restoration
  failures retain recovery data; uncertain place-order responses must replay the
  original request/key before new placement or coupon changes.
- Verification: 76 distinct backend payment/checkout tests and 67 focused frontend
  tests passed across the regression runs. Both production builds, scoped Java
  formatting, focused lint, and whitespace checks passed. Run details are
  recorded in [payment recovery](PAYMENT-RECOVERY.md). No migration, live payment,
  provider-setting change, restart, or deployment was performed.

### Block email-only staff recovery — 2026-12-03

- Supersedes the staff email-recovery behavior in the initial lifecycle entry
  below. Recovery requires an active CUSTOMER account with no other roles, checked
  both at token issuance and consumption under the account lock. Staff-only and
  mixed accounts cannot use old tokens, and queued requests cannot issue a token
  after staff access is granted. Public responses remain generic.
- Staff recovery screens explain independently verified manual recovery; legacy
  staff links clear their fragments and expose no password form. Authenticated
  current-password changes and mandatory initial-password replacement remain.
- No new migration, hosted change, or automated administrator recovery endpoint.
  All backend replicas must be updated to close the public recovery path. See
  [staff passwords](STAFF-PASSWORDS.md).
- Verification passed 45 backend integration tests: recovery (19), staff login
  verification (16) and customer accounts (10). Recovery regression cases cover
  all seven staff roles, both staff-only and mixed identities, real previously
  issued tokens with a current version, unchanged credentials/flags/audits after
  rejection, and a role grant between queueing and issuance. The repository runner
  used disposable PostgreSQL/Redis services, mocked SMTP, and removed its containers.
- All 39 frontend tests passed across recovery, staff password changes and the
  admin console. Final TypeScript/Vite build, focused lint and whitespace checks
  passed. Existing Sass deprecation notices remain. No live deployment, mailbox
  probe or provider change was performed.

### Staff password lifecycle — 2026-12-03

- Added own-password changes for every staff role, mandatory replacement of
  administrator-assigned passwords, server-enforced workspace restriction and
  staff email recovery. V74 flags existing staff and all newly created staff
  begin with the restriction. Session versions, recovery links and pending login
  challenges are revoked after changes/resets; email-code login stays required.
- Verification: 52 distinct backend integration tests passed across login
  verification (16), recovery (17), customer accounts (10) and staff administration
  (9). The first run passed 51 and exposed one staff-role fixture that assumed
  onboarding was complete; explicitly completing that fixture's onboarding made
  the final nine-test rerun pass. Runs used disposable PostgreSQL/Redis and mocked
  SMTP. Containers were removed by the repository runner. Backend compilation and
  Java formatting passed; an initially unquoted PowerShell formatter property was
  corrected, followed by formatting with an absolute path.
- Frontend verification: all 68 tests in five suites passed with one worker after
  the initial parallel run had one existing order-queue redirect timeout. The
  password form's five tests passed again after the final submission/visibility
  refinements. Final TypeScript/Vite production build and focused lint passed;
  existing Sass notices remain. No live browser or SMTP-delivery acceptance was
  performed.
- See [staff passwords](STAFF-PASSWORDS.md) for API contracts and coordinated
  backend/frontend rollout. No deployment or live-account change was performed.

Last updated: 2026-11-27

### Explicit GST category deletion — 2026-11-27

- Categories & Rates now offers a visible Delete button per category, with a
  confirmation naming the category, required deletion reason, pending-command
  guard, retryable errors and configuration/approval refresh after success.
- The ADMIN/CSRF-protected DELETE endpoint archives unused categories, including
  approved ones, while preserving rate/approval rows, audit history and existing
  order snapshots. All assigned products, including drafts and archived products,
  block deletion. Category locks serialize assignment and new rates with deletion.
- Reuses V68 archive markers, revision checks, category/rate locks and detailed
  audit records. Deleted categories/rates leave configuration and approval lists
  and effective lookup; codes stay reserved. No new migration is needed.
  This explicit deletion behavior supersedes the earlier approval-history blocker
  for category deletion. Individual rate removal policy remains unchanged.
- The corrected implementation targets `gemini-ui-imprvmnt` in both application
  repositories. Stash conflicts were resolved by retaining that branch's approval
  reviews and maintenance implementation; the duplicate `deleted_at` migration
  was removed. The UI captures a reviewed maintenance revision before deletion.
  Rebuild/restart the matching backend before using it. No live categories have
  been deleted.
- Verification on the corrected branch passed 34 backend tests across tax
  administration, maintenance and engine suites, 18 focused UI tests, scoped
  Java formatting, frontend lint, backend packaging and the frontend production
  build. Git reports no unresolved conflicts in either repository. Both stashes
  are retained. The running application was not restarted.

### Approval sources and change review — 2026-11-26

- Pending approvals now show their originating section, original change reason,
  author/time, exact revision and previous/new values. Filters separate tax
  categories, GST rates and business settings; tax requests are grouped by category.
- Business settings compare against the last approved policy and retain reasons
  from intervening saves. Tax changes retain the recorded approval baseline and
  subsequent edits, including category HSN changes affecting dependent rates.
  Approval reasons remain separate from the reasons for changing configuration.
- Category approval precedes dependent rate approval. Review dialogs retain their
  captured revision and disable approval if refreshed data has changed. Older
  backend contracts without review context disable approval until refreshed.
- Additive V69 records tax review snapshots. Historical values/reasons that were
  never recorded are explicitly unavailable; no invented history or automatic
  approvals are introduced. Restart the matching backend to apply V69 and expose
  the review contract. The running application service was left under owner control.
- Backend verification passed 34 tests across approval context, administration and
  maintenance, using disposable test services. All 21 focused UI tests passed on
  the single-worker rerun after one initial timeout under local load. Frontend
  production build, Java formatting and backend packaging passed.

### Settings approval guidance and checkout delivery visibility — 2026-11-26

- Verified the running public business-policy API returns free shipping enabled
  with a ₹5,000 threshold. The reported ₹2,299 cart is below that minimum; its
  summary was also waiting for delivery state/PIN, so no delivery quote existed.
- Corrected Settings help/save text: saving creates a policy revision and that
  revision needs GST approval before normal-profile checkout can use it. Added
  the GST & tax link and labelled the action Approve business policy, with scope
  and revision guidance. The existing approval rule is retained.
- Checkout now displays the configured delivery/free-shipping terms before quote
  calculation and asks for state/PIN explicitly. It still shows a numeric charge
  or FREE only from a server quote or an accepted order snapshot.
- Public policy refreshes on mounting, window focus and return from a background
  tab, with in-flight request deduplication and listener cleanup. A policy refresh
  triggers a fresh checkout quote without discarding entered delivery details.
- Verified 62 UI tests (settings, approval workspace, checkout, public-policy
  refresh and delivery offers), 20 existing backend delivery/GST integration tests,
  and the production build. Scoped lint has the existing settings form-effect
  warning and no errors. Live Chrome confirmed the Settings guidance and the
  ₹5,000 threshold in the checkout summary. No settings/approvals/orders were
  changed in the live application. No backend API, schema or service changes.

### Compact GST row actions — 2026-11-26

- Replaced stacked Edit / More actions / Add rate controls with one horizontal
  action group: Add rate, Review where needed and an accessible ellipsis menu.
  Edit, Deactivate and Remove live in the menu; blockers appear inside it.
- The menu renders outside the responsive table so it remains visible at the
  table boundaries. Desktop controls align at 38px and mobile targets use 44px.
- Verified the existing signed-in Chrome tab: aligned row actions, full popup
  contents and Escape dismissal. No configuration was saved or approved.
  Thirteen affected UI tests, production build and scoped lint passed.

### Tax maintenance and correction actions — 2026-11-26

- Added category editing with fixed codes, deactivation after product reassignment,
  atomic rate replacement and removal of unused, never-approved entries. Removal
  archives rows and preserves audit history. Previously approved rates/categories
  remain protected even when an HSN correction clears their current approvals.
- HSN edits reset category/rate approvals and retain the prior approval details.
  Rate changes retain the original end date, close the predecessor at the day
  before the replacement and require new approval. Removing an unused replacement
  restores the predecessor's interval, including same-day correction with products
  assigned when no orders used the pending replacement.
- V68 adds revisions, permanent approval provenance, archive markers, replacement
  links, audit detail storage and reference lookup indexes. Revision checks and
  category locks serialize edits, rate changes, approval and product assignment.
  Two competing replacement requests produce one accepted change and one conflict.
- Admin dialogs require reasons, show blockers and consequences, retain failed
  inputs, prevent duplicate saves and refresh configuration/approval metadata.
  Category retirement sits under More actions; rate correction/removal is in the
  rate history disclosure. No separate Reject/maker-checker workflow was added.
- Verified 63 backend tests across tax maintenance, existing GST, publication and
  catalog mutations; 16 UI tests; backend archive and frontend production builds;
  scoped frontend lint and diff checks. Formatter-only changes outside tax were
  discarded. Tests used disposable PostgreSQL/Redis services.
- Restarted only the verified workspace development backend with the unchanged
  local environment. V68 applied successfully to the local database and the
  application started. Live visual verification still reaches Admin sign-in; no
  tax values or approvals were changed through the running admin application.

### Simplified GST administration — 2026-11-26

- Replaced the stacked setup/approval/preview page with Categories & Rates,
  Pending Approvals and Test GST Calculation tabs. Category names lead the
  summary; current rates and approval status are visible, rate history is
  expandable, and creation forms open in dialogs.
- The calculator has one keyboard-accessible product combobox with bounded
  50-item backend search/pagination and loading, empty, error and retry states.
  Editing the search clears a previous selection (superseding the earlier
  separate search/select behavior below). Selection is always an explicit ID.
- Retained server GST calculations, audit approval reasons, policy revision
  checks and demo/inactive restrictions. Saving refreshes setup and approval
  queries without approving configuration. No backend/API/schema changes.
- Automated verification covers selection, paging, retries, pending-only review,
  policy approval revision, save failures, refresh and unavailable approval status.
  All 10 GST tests and 33 catalog tests passed, along with the production build,
  scoped GST lint and diff checks. Updated an outdated catalog test label to match
  the existing New attribute action. Broader route/catalog lint retains pre-existing
  warnings; the new GST components have no lint warnings.
  Live visual review requires admin login; documented development credentials
  were rejected by the local running application. No tax configuration was saved
  or approved during browser verification.

### GST preview product selection repair — 2026-11-25

- The preview requested 100 Admin products, exceeding the catalog's 50-item
  limit. The rejected request left an empty dropdown without an error message.
  It now uses 50-item pages, name/SKU search, explicit selection, loading/empty
  states and a visible retry action. Search and paging retain the selected
  product explicitly, including when it is outside the current result page.
- Preview uses the exact selected product ID, blocks missing selections and
  locks inputs during calculation. Changing inputs clears the previous result.
  Tax rates, calculation, approval, invoice and order behavior are unchanged.
- Verification: four focused UI tests, production build, scoped lint and diff
  checks passed. Live Chrome showed 134 products across three pages; searching
  for an existing product and selecting it enabled Generate preview. No tax
  approval or saved configuration was changed. No backend/API/schema changes.

### Simplified Settings workspace — 2026-11-25

- Applied the approved preview as four responsive tabs: Delivery & Returns,
  Business Details, Packaging and Store Policies. Query tabs and the existing
  policies hash link work; shipping work queues remain on Shipping preparation,
  whose Packaging rules link now opens the correct tab directly.
- Each editor retains its draft across tabs, with dirty indicators, scoped Save
  and Discard, navigation warnings and busy guards. Separate delivery/business
  forms preserve untouched policy values and the revision at draft creation so
  concurrent changes fail with a conflict rather than overwriting newer settings.
  Category names replace manual slug entry, preserving unavailable exclusions.
- Packaging puts per-item allowances first, groups calculations and box editors
  under expandable rows, and converts percentage allowance to the existing factor
  (20% to 1.2). Measured weights, density unit conversion, validation and API shape
  stay intact. Missing calculation inputs open automatically. Store policy titles
  and configuration revisions are expandable; readiness issues remain available.
- Store policy editing reads the protected Admin endpoint and requires server
  success to report a save. Failed saves retain edits without a browser-only
  fallback. Reset to default prepares a draft requiring explicit Save.
- Verification: 23 distinct tests passed across SettingsPage, StorePoliciesSettingsPanel
  and ShippingPlanning suites. Production build and scoped diff checks passed;
  scoped lint has zero errors and two form-initialization effect warnings.
  Live Chrome checks verified all four tabs, draft warning/preservation/discard,
  and the 375px layout; the viewport was restored. No settings were saved during
  browser verification. No API, schema, dependency or deployment changes.

### Removed unused supplier and scheduling inputs — 2026-11-25

- Removed Supplier & effectivity, supplier-name/reference inputs and the optional
  effective-time input from Business settings. Saves explicitly use the existing
  immediate-effect API behavior, with the required audit reason beside Save.
  Page/success wording now explains that new orders use the changes immediately.
- Existing supplier metadata remains in form defaults and save payloads. The
  backend contract, scheduled-version visibility and existing order snapshots are
  preserved; Packaging settings are unchanged. No migration or API change.
- Verification: all six SettingsPage tests, TypeScript/Vite production build,
  scoped lint and diff checks passed. The new save regression covers retained
  supplier metadata, immediate effect and the required audit reason. The in-app
  browser redirected to Admin sign-in, so signed-in visual verification was not
  performed. No business-policy settings were saved during verification.

### Shiprocket-only rules and pricing-control alignment - 2026-11-25

- Owner refinement: fixed delivery charges are removed completely from checkout,
  cart estimates, Admin/public policy contracts and storefront wording. Existing
  saved order amounts remain unchanged; historical policy fee/mode keys are ignored.
- Keep the Admin Delivery pricing dropdown. Its available options come from the
  backend rule registry; LOWEST is the only implemented rule. Future strategies
  can be added through that registry/selection switch without changing dropdown
  rendering. The owner's suggested median-rate rule remains future work.
- Place the explanatory text immediately below the selector, outside the returns
  grid. Verified the aligned dropdown and sole current option in the signed-in
  localhost Chrome settings page. No policy or integration setting was saved.
- Verification: 52 frontend tests and 81 distinct backend tests passed across
  focused runs; production build, scoped lint (one existing effect warning),
  Java formatting and diff checks passed. A shared invoice-prefix fixture
  collision was corrected; the final delivery/invoice/cart run passed 34 cases.
- See [current delivery contract](CHECKOUT-DELIVERY-PRICING.md).


### Shiprocket checkout delivery pricing - 2026-11-25

- Initial implementation (superseded by the refinement above) added effective-policy `FIXED`/`SHIPROCKET` pricing. Live mode calculates the
  least valid whole-cart courier rate using existing parcel planning and the
  backend adapter, without creating a provider order or AWB. Existing policies
  default to FIXED; Admin selects live pricing after deploying V66.
- Five-minute PostgreSQL quotes bind commercial inputs, PIN, payment, packaging,
  policy and account. Placement validates saved quotes without provider I/O under
  stock locks; no-service and temporary failures block checkout distinctly.
- New orders save courier quote metadata privately and use the existing saved
  shipping total and item allocations for payment, email, invoices and refunds.
  Customers see the amount only; Admin sees the checkout courier quote separately
  from the actual booked shipment. Customer tracking omits carrier identity.
- Verification: nine new database-backed delivery tests pass, including invoice
  and email amount reuse. The related policy (8), checkout-order (5), invoice
  (13) and Shiprocket adapter (11) tests passed. Frontend focused coverage totals
  73 passing cases across the main and final changed-file runs; production build,
  scoped lint (existing effect warnings only), Java formatting and diff checks
  pass. Broader tracking tests expose an unchanged HEAD SQL typo (`INSERT INTO c`)
  in ShippingTrackingInbox; it is recorded separately in the task verification.
- See [contract, activation and verification](CHECKOUT-DELIVERY-PRICING.md).


### Primary variant landing content and Admin cleanup — 2026-11-25

- Modern product pages initially show the primary published variant's description
  and full ordered gallery, falling back to the first published variant in saved
  order if the primary is draft, archived or absent. Variant galleries are no longer
  merged on initial load. The short introduction and Description tab stay aligned.
- Multiple published variants retain From pricing and explicit purchase selection.
  Selecting a variant switches its content/prices/stock; Clear selection restores
  initial content and purchase guards. The mobile purchase bar follows the same
  image and From-price behavior. Image inheritance and specifications selection
  remain unchanged.
- Removed Common overview from the supported Admin form and updated guidance.
  Existing text is preserved in defaults, payloads and storage without overwriting
  variant descriptions. Preview starts at Product landing page, follows published
  primary/fallback rules and supports explicit individual variant previews; an
  all-draft preview is clearly labelled as not visible in the store.
- Verification: 101 tests passed across ProductDetail, VariantDraftPreview,
  CatalogAdmin, VariantImages and CatalogPublication. One unrelated CatalogAdmin
  taxonomy test fails because it expects Add attribute while the current UI uses
  New attribute; the identical failure was reproduced with the committed baseline
  test. TypeScript/Vite production build and diff checks passed. Scoped lint has
  zero errors and the pre-existing ProductDetail effect warning. Live localhost
  inspection confirmed the simplified Admin form and Product landing page preview.
  No backend, schema, API,
  dependency, deployment or saved application-data changes.

### Promotion lifecycle controls — 2026-11-24

- The Promotions and Coupons lists now distinguish inactive, scheduled, active and
  expired rules based on the enabled flag and configured dates. An enabled rule
  can be deactivated directly from the list with a required reason; the existing
  version-checked audited update path is reused, and historical order discounts
  remain unchanged. Deletion remains unavailable to preserve usage and audit
  history.
- No API or database changes. Frontend production build passed; no tests were run.

### Sixteen-product storefront batches — 2026-11-22

- Category, All Products, collection and `/shop` listings now request 16 products
  initially and per automatic/manual append, giving four full rows at four
  columns. Loading skeletons share the same batch-size constant. The query cache
  key includes batch size so old 12-product pages cannot mix with new batches.
- Updated pagination, retry, focus, automatic-loading and restoration test
  expectations for 16-item batches, including a partial final batch. No backend,
  schema, dependency or configuration change.
- Verification: all 41 CategoryPage tests, TypeScript/Vite production build,
  scoped lint and diff checks passed. Existing Sass notices remain.

### Automatic storefront product loading — 2026-11-22

- Category, All Products, collection and `/shop` listings now append the next
  12 products automatically when the list end approaches within 300px below the
  viewport. The existing button remains available for keyboard/browser fallback
  and explicit retry. Loading preserves cards, scroll position and focus; errors
  pause automatic loading and the server-reported end stops requests.
- URL depth restoration completes before observation starts. Duplicate and queued
  observer callbacks cannot advance completed batches or prior filter scopes.
  Existing filters, pagination API, cache and Back restoration remain in use.
  No backend, schema, dependency or configuration change.
- Verification: all 41 CategoryPage tests passed, including seven new automatic
  loading cases. TypeScript/Vite production build, scoped lint and diff checks
  passed. Initial sandbox runs hit Windows Vite file-access restrictions; reruns
  outside the sandbox passed. Existing Sass notices remain. Live localhost
  browsing verified the count changing from 12 to 24 of 134 and `page=2` after
  scrolling, without clicking Load more products.

### Category deletion reference recovery — 2026-11-22

- Promotion-reference conflicts now identify up to 25 blocking rules, including
  inactive/expired rules, and their included/excluded category lists. The delete
  dialog links directly to the correct promotion or coupon editor.
- Promotion editors load the admin category taxonomy and show explicit removal
  buttons for all saved category IDs, including inactive or unlisted categories.
  Existing category selections open the eligibility section automatically.
- Existing deletion guards, transactional locking, promotion review/auditing and
  version checks remain authoritative. No migration or automatic data cleanup.
  See [API contract](05-rest-api-design.md#4-catalog).
- Verification: all 11 category-deletion integration tests passed with disposable
  PostgreSQL/Redis services; scoped Spotless checks passed. All 10 promotion UI
  tests and the new blocker-link test passed, as did the TypeScript/Vite build
  and scoped lint (four existing effect warnings). The broader frontend run
  passed 24 tests and failed 21 category drawer tests. Representative focus and
  multiple-dialog failures reproduced against the unchanged committed category
  component. Live browser inspection timed out; the application database was
  inspected read-only and still retains the inactive category's `Move guard`
  exclusion until an administrator reviews and saves its removal. Restart the
  backend to load the new conflict metadata; the editor uses an existing API.

### Product-focused brand and collection stories — 2026-11-21

- About Us now leads with the owner's blue gravel stone products. Our Collections
  (`/brands`) gives stone the leading full-width feature, followed by Ayurveda
  and Crafted Living. Three standalone `/discover/...` pages introduce product
  families and buying details, with links to existing server-filtered listings.
- Reused eight owner-supplied photos without image edits; new pages use none of
  the unfinished carousel artwork. Supporting collections have local SVG art.
  Journal, directory, footer and homepage banner destinations follow the same
  three-range direction. Existing carousel image files, catalog taxonomy, product
  records, prices, stock, service policies and backend APIs are unchanged.
- See [page contracts and content ownership](STOREFRONT-INFORMATION-PAGES.md).
- Production build and all 37 focused tests passed. Browser checks passed for
  six pages at 1440/768/390/360px (24 combinations), plus guide anchors below
  the sticky header and navigation into server-filtered catalog results.
  Scoped lint and diff checks passed; existing route/Sass warnings remain.
  Evidence: ../output/product-stories-20261121/README.md.

### Standalone footer information pages — 2026-11-21

- Removed the shared information/policy sidebar from all twelve footer topics.
  About Us now has a custom editorial story layout using local photography and
  the existing coastal blue/champagne palette. Other topics have a centered
  heading and readable single-column content; existing URLs/aliases remain.
- Brand/discovery pages are maintained in frontend code. Admin's Policies &
  Contact editor retains the seven service/legal topics and saved public text;
  Contact retains its support form. Old brand CMS records remain stored but no
  longer override code-owned pages. No API, schema or backend changes.
- See [content ownership and verification](STOREFRONT-INFORMATION-PAGES.md).
- Production build and 47 focused tests passed. Scoped lint passed with the
  existing editor state/effect warning; diff checks passed. Browser checks of all
  twelve topics at 1440/768/390/360px confirmed no page overflow or information
  sidebar. Screenshots and verification: ../output/footer-pages-20261121/README.md.

### Customer shipment reference alignment — 2026-11-21

- Shipment details use aligned Courier and Tracking number (AWB) fields, with
  labels above values and a 44px Copy button beside the tracking number. Fields
  stack below 600px and long values wrap within their column. Existing tracking
  links, copy behavior and unassigned placeholders remain.
- Production build and all 20 existing OrderTracking tests passed. Scoped lint
  and diff checks passed; existing React/Sass warnings remain. Browser previews
  using the built CSS verified desktop and 390px mobile layouts without overflow.
  No API, backend or shipment-state changes.

### Admin order cancellation history clarity — 2026-11-21

- Orders without cancellation records show a compact, neutral “No cancellations
  recorded” note instead of a prominent cancellation/refund heading. Existing
  records retain their status, history and authorized refund actions under
  “Cancellation history”. Item summaries omit zero cancelled/cancellable counts.
- Presentation only; no order-state, API or backend changes. Production build
  and 46 existing focused cancellation, order-preview and shipping tests passed.
  Scoped lint and diff checks passed with existing React/Sass warnings.

### Admin category navigation and filters — 2026-11-21

- Categories now has local search across name, slug and full path, parent and
  status filters, live result counts, expandable hierarchy rows and direct
  subcategory counts. Create/edit opens in a side drawer so the table keeps its
  width; Delete is visually secondary and retains the existing confirmation.
  The page uses one “+ New category” entry action; the drawer title and submit
  action use “Create category” without repeating the plus icon.
- Product usage counts are not displayed because the admin taxonomy projection
  does not provide them; the public summary omits inactive categories. No API,
  schema or backend changes. Tests/build were not run for this UI update.

### Compact customer directory — 2026-11-21

- Customers uses a compact directory card, explicit Search/Enter submission and
  Reset, page-scoped result count, audit notice, reusable initials avatars and
  account-status badges. Missing names show Name not provided / Profile incomplete;
  names are never inferred from contact details. Rows target 78px and retain one
  outlined View action. Long email values truncate with a title containing only
  the currently authorized server projection or explicitly revealed value.
- Retained existing customer API, capability boundaries, audited lookup and email
  reveal lifecycle. Search terms stay outside the page URL. Customer routes omit
  the duplicate global order-search form while retaining Quick jump. No new row
  mutations, unsupported filters or backend/API/schema changes.
- All 48 distinct tests across IdentityPages, CustomerNotes, AdminConsole and
  AdminCommandPalette passed across focused runs. Build, scoped lint and diff
  checks passed. Browser checks verified desktop and 390px mobile layout: 78px
  rows, clipped long emails, and a 740px table inside its 346px scroll container
  without page overflow. No customer records changed. Preview:
  ../output/customers-directory-20261121/desktop.png.

### Compact Orders filters — 2026-11-21

- Orders now defaults to page-scoped summary cards, existing preset tabs, one
  compact search/Filters/Reset bar and the queue table. Filters reveals dates,
  independent order/payment states, pickup checkbox and saved-schedule guidance.
  Collapsing the disclosure preserves filters and selection; active chips and
  a filter count remain visible. Page metrics and preset semantics are unchanged.
- Retained existing detail/preview navigation and safe CSV export. Selection now
  survives the loading/response cycle when paging within the same filter scope;
  filter, identity and same-page refresh resets remain. Table rows target 80px;
  mobile retains a horizontally scrollable table with nonwrapping actions.
- All 93 tests across OrdersQueue, orderQueueCsv and Operations passed. Build,
  scoped lint and diff checks passed. Browser checks verified both disclosure
  states and 390px containment (950px table inside its scroll container, 80px
  rows). No backend/API/schema change or order mutation. The list API does not
  include totals, so no Total column was fabricated. Visual evidence:
  ../output/orders-compact-20261121/collapsed.png and expanded.png.

### Inventory row Edit and overflow actions — 2026-11-21

- Applied the owner's requested product-row design to Inventory: outlined Edit
  plus a horizontal-ellipsis menu containing History, Adjust stock and optional
  Adjust variants (count). Shared the themed portal menu and responsive styles
  with Products; reduced the inventory action-column width to prevent stacked
  buttons. Menu IDs include variant identity for repeated product rows.
- Adjustment dialogs retain their existing validation, signed quantities, reasons,
  retry keys and backend commands. Both restore focus to the visible row trigger.
  Threshold editing and inventory projections are unchanged. No API, schema,
  dependency or backend changes.
- Verification: all 102 tests in six catalog/inventory suites passed, including
  per-variant adjustment retries, batch adjustment, dialog focus restoration and
  existing product actions. Production build, scoped diff checks and action
  component lint passed; pre-existing CatalogAdmin lint warnings remain. Checked
  desktop and 390px mobile menus and both dialogs on the local inventory page;
  dialogs were cancelled without saving stock changes. Preview:
  ../output/inventory-actions-20261121/preview.png.

### Product row Edit and overflow actions — 2026-11-21

- Replaced icon-only row actions and the action-display switch with the owner's
  second reference: outlined Edit and horizontal-ellipsis buttons. Edit opens
  the existing full editor; Quick edit, Duplicate, Archive and Delete use the
  portal menu. Archived products omit Archive. Quick edit restores focus to the
  visible overflow trigger after cancellation or save.
- Kept existing authorization, confirmations and inventory controls. Scoped Sass
  uses admin theme tokens and 44px action heights on mobile. No API, migration,
  dependency or backend changes.
- Verification: 95 distinct existing catalog tests passed across focused runs;
  the final 14-case archive rerun verifies Archive is absent inside the opened
  archived-product menu. Production build and scoped diff checks passed; scoped
  lint retains existing CatalogAdmin warnings. Synthetic desktop/mobile browser
  checks verified the layout, menu placement, Quick edit, Escape dismissal and
  focus restoration. Preview: ../output/product-actions-20261121/preview.png.

### Admin product listing design refresh — 2026-11-20

- Adapted the supplied layout reference into the existing React/Bootstrap admin
  theme. Added a matching-count badge, compact toolbar, publication filter
  buttons, aligned numeric columns, consistent rows and a result-range footer.
  Existing server filtering, URL pagination, price projection and stock values
  remain authoritative; no API, migration, dependency or backend change.
- Row actions switch between icons and a compact menu, retaining quick edit,
  editor navigation, duplication and guarded archive/delete behavior. Menus
  render through a portal outside the table's scroll container, keep admin theme
  inheritance and support keyboard navigation/Escape. Inventory retains its
  existing controls. Product-list-specific Sass uses the current colour tokens.
- Verification: **95 distinct existing catalog tests passed across the initial
  run and focused archive rerun**. The initial run passed 94/95; one selector
  confused the new Archived filter with an Archive action. Its selector now
  checks the action word and the 14-case archive suite passes. Production build,
  scoped lint and diff checks passed; existing lint/Sass warnings remain.
- Synthetic browser checks passed filtering, menu placement, keyboard dismissal,
  archive confirmation/cancellation and opening quick edit. Desktop, tablet and
  mobile previews used no real customer/product data and made zero write requests.
  At 320px, the existing topbar avatar still creates a 3px page overflow; listing
  controls fit and publication tabs scroll internally. No live data or deployment
  changed. Evidence: [preview notes](../output/admin-product-list-20261120/README.md).

### Confirmation-page email details — 2026-11-20

- Added an email information panel to customer order confirmation with the
  saved checkout email, separate order/invoice email timing, spam/junk reminder
  and the existing invoice download location. Pending/review payments use order
  acknowledgement wording; failed/expired/cancelled orders omit the panel.
  Placement alone makes no claim that the confirmation email was delivered.
- The shared customer invoice section explains its existing email metadata as
  waiting, sending, delayed, sent, unable to send or no email sent. Issuance,
  download, email transport and existing polling remain unchanged. No backend,
  API, migration or configuration change is required.
- Verification: **53 existing tests** across checkout, customer invoices and
  tracking passed; TypeScript/Vite production build and scoped diff checks
  passed. Scoped lint exited 0 with two existing state-in-effect warnings;
  existing Sass warnings remain. No live email was sent and no deployment
  was performed.

### Admin order tracking links — 2026-11-20

- Added **Track package** links to each eligible shipment in the full admin
  order workbench and order quick preview, including for staff with read-only
  order access. Both reuse the existing nullable `trackingUrl` and open the
  same Shiprocket page as customer tracking in a new tab. Missing/null URLs
  keep the package information visible without a link. No backend, migration,
  configuration or provider operation changed.
- Verification: **84 existing tests** across order quick preview, provider-panel
  integration and operations suites passed. Frontend production build and scoped
  diff checks passed. Scoped lint exited 0 with three existing ref/effect warnings
  in FulfillmentDashboard. Existing Sass deprecation warnings remain. No deployment
  was performed. See the admin follow-up in the
  [verification notes](../output/customer-tracking-20261120/README.md).

### Customer Shiprocket tracking links — 2026-11-20

- Shipment responses add nullable `trackingUrl`, derived from the active saved
  `LIVE` booking's validated AWB. Missing/invalid AWBs, mock bookings and
  cancelled bookings/shipments have no link. Reads use the existing batched
  shipment projection and customer ownership checks, without provider calls.
- Customer shipment details show a separate **Track package** link per package,
  opening Shiprocket in a new tab. Existing refresh exposes newly saved
  dashboard AWBs before the first scan without implying dispatch. Older
  responses retain tracking numbers and timeline behavior. No migration,
  configuration or provider-workflow change is required.
- Verification: **17 backend integration tests** passed against disposable
  PostgreSQL/Redis, with test-service cleanup; **20 frontend tracking tests**
  and production build passed. Scoped Java formatting and Git diff checks
  passed. Scoped frontend lint exited successfully with the pre-existing
  state-in-effect warning. Initial backend attempts hit cached-dependency
  permissions; a fresh Gradle process completed successfully. No deployment
  or live-provider shipment was performed. Evidence and commands:
  [verification notes](../output/customer-tracking-20261120/README.md).

### Independent primary variant and storefront order — 2026-11-19

- Added a primary-variant radio selection and keyboard/touch Move earlier /
  Move later controls in the Admin variant overview. Both remain unsaved form
  state until Save, with dirty navigation guards, announcements and focus
  preservation. Moving keeps the primary and selected workspace attached to
  their variant. Duplicate product drafts preserve primary and order separately.
- Added optional `primaryVariantSku` and complete `variantOrder` SKU-list write
  fields. The server resolves only owned/submitted variants, validates order
  membership/uniqueness and requires a product version for existing-product
  presentation commands. Stale versions are checked before primary-dependent
  validation. Invalid settings/publication roll back all changes together.
- V65 backfills previous primary/name/ID order and adds nullable nonnegative
  positions. Omitted fields retain saved settings. Shared catalog projections
  and detail responses respect positions; only published variants appear
  publicly, and customer choice remains required. Primary selection governs
  default presentation and dynamic image inheritance independently of position.
  The editor checks `variantPresentationVersion: 1` before writing new fields.
- Verification: **76 backend tests across seven suites passed** on disposable
  PostgreSQL 16.15/Redis services, removed by the runner. Migration preservation
  explicitly excludes the new presentation column while asserting its backfill;
  commercial/media snapshots remain checked. Scoped Spotless and bootJar passed.
  **207 distinct frontend cases across nine files passed** across focused and
  regression runs. Frontend production build, scoped lint and diff checks passed.
  Initial failures exposed keyboard focus at an endpoint, stale validation order
  and the migration test's whole-row comparison; these were corrected and rerun.
- Browser fixture checks passed primary/order independence, keyboard focus,
  unsaved navigation protection, explicit save and reload, at 1440x1000,
  390x844, 375x844, 320x844 and 844x390 with reduced motion. New controls fit all
  tested widths; the existing global topbar avatar extends 3px at 320px.
  Evidence: `output/variant-presentation-20261119/`. No application data,
  deployment or provider settings changed. Restart/deploy the backend with V65
  before using the updated frontend. See [variant content](VARIANT-CONTENT.md).

### Customer order confirmation email — 2026-11-19

- Implemented the owner-approved EyeOnBay HTML email with plain-text alternative,
  item/variant rows, saved commercial/address snapshots, IST placement date,
  optional discount, shipping/Free, GST-inclusive/exclusive labels, authenticated
  order link and configured support/Reply-To. COD confirms at placement; online
  placement acknowledges pending payment. No delivery estimate or shipping-email
  promise is invented. Customer values are escaped; URLs are server configured.
- V64 gives `CUSTOMER_ORDER_PLACED` event-specific uniqueness and ready indexes.
  Checkout records intent transactionally. A bounded executor attempts delivery
  immediately after commit; a leased worker retries durable work after outages,
  queue rejection or restart. Rollback/replay, bounded attempts, safe failure
  codes, dead letters and stable SMTP Message-ID preserve existing outbox behavior.
- Added independent customer-mail settings, inheriting the existing verified
  sender, and documented [setup and delivery guarantees](CUSTOMER-ORDER-EMAIL.md).
  The local launcher environment enables the feature with localhost:5173 order
  links, matching its password-reset page; existing SMTP settings were retained.
  Rebuild/restart is required to apply V64 and use the new configuration. Hosted
  deployments require their actual storefront URL and feature flag separately.
- Verification passed **74 tests across ten suites**, zero failures/errors/skips:
  customer email integration (9), template/configuration/MIME (9), existing admin
  notification integration/configuration/template/MIME (26), checkout integration
  (25) and checkout unit/parameterized cases (5). An initial run found only a new
  test's lowercase AM expectation; it was corrected and the complete run passed.
  Scoped Spotless, compilation and bootJar passed using disposable Docker
  PostgreSQL/Redis services, removed by the test runner. No live email was sent.
- Rendered the actual Java template into a synthetic preview and visually checked
  320px, 390px and 900px layouts with no horizontal overflow. Artifacts are in
  `output/customer-order-email-20261119/`. Actual provider/inbox delivery remains
  unverified; production deployment and provider configuration were not changed.

### Diagnose unavailable customer invoices — 2026-11-19

- Read-only local diagnosis confirmed both reported prepaid orders are captured,
  V63 is applied, and neither has an invoice request/document. The startup file
  enables invoice email but omits invoice issuance and confirmed tax scheme;
  there is no effective saved seller policy. No application data, enablement,
  seller identity, tax approval or invoice was fabricated or changed.
- Customer metadata now exposes safe `issuanceState`. Preparation wording is
  reserved for a real pending request; disabled/missing requests use neutral
  availability/support guidance. Polling requires an actual pending/retry request.
  Existing document status/download and staff contracts remain compatible.
- Verification: 17 backend cases including PostgreSQL invoice/API integration
  and worker tests, nine customer invoice UI tests, both builds and whitespace
  checks passed. Scoped UI lint has no errors and one existing effect warning.
  The separate PostgreSQL 13.8 test instance was stopped afterward. Real seller
  registration, numbering and tax-policy setup remain required before enabling
  issuance. Existing captured orders can then use the Admin issue action.

### Product delivery wording follows COD policy — 2026-11-19

- The PIN checker heading and result messages mention COD only when public
  `codEnabled` is explicitly true. Disabled, missing and loading/failed policy
  states show “Check Delivery Availability” and omit COD result wording.
- Verification: 51 delivery-checker/product-detail tests passed, including
  disabled/missing/null policy cases and enabled COD wording. Scoped UI lint
  passed without warnings. This is a frontend-only follow-up to optional COD.

### Automatic prepaid invoices after verified capture — 2026-11-19

- Verified capture now publishes a transaction-scoped event for confirmed or
  processing prepaid orders. With invoice issuance enabled, a unique durable
  outbox request commits alongside payment. Immediate after-commit processing
  issues the existing immutable invoice in a separate transaction; configuration
  or PDF failure preserves payment and retries from the durable request.
  Webhook, confirmation and reconciliation capture paths share this behavior.
- V63 adds request uniqueness/readiness indexes. The retry worker processes at
  most 20 candidates every five seconds; failed requests wait 30 seconds. Existing
  seller/GST approval, address, payment, quantities, cancellation, handover,
  numbering, archival and optional email checks remain. No historical scan is
  introduced. COD retains staff issuance; later adjustments require reviewed
  credit notes independently of refunds.
- Confirmation now includes the customer invoice panel, previously present only
  in tracking. Paid-order panels check every 1.5 seconds for up to ten checks,
  avoid overlapping metadata reads, stop after issuance/unmount, and retain
  manual retry/download with existing ownership checks.
- Verification: 37 backend cases in five suites passed, including 13 PostgreSQL
  invoice integration cases proving rollback, immediate issuance after commit,
  duplicate stability, archived downloads/customer API and retry recovery.
  The isolated PostgreSQL 13.8 instance on loopback port 55449 was stopped after
  testing; no application database or provider was used. PostgreSQL 16 and live
  provider/browser acceptance remain unverified. An initial test compile failure
  from a missing static import was corrected before the passing run.
- Frontend: 45 distinct tests across invoice/checkout/tracking suites passed
  (44-case initial run plus the new polling case in the five-case invoice rerun).
  Backend archive and frontend production builds passed. Scoped UI lint has zero
  errors and existing effect warnings; existing Sass notices remain. Reports:
  `../tmp/invoice-capture-build/test-results/test/`. Deploy matching frontend and
  backend with V63; existing invoice enablement/setup remains required. No
  application restart/deployment, real invoice issuance or email send was done.

### Optional Cash on Delivery — 2026-11-19

- Backend `COD_ENABLED` maps to `commerce.payment.cod.enabled`, default false.
  New COD placement returns 422 before stock/pricing/order writes when disabled.
  Accepted COD checkout retries still replay their original order; historical
  fulfillment, collection, cancellation and refund workflows remain supported.
- Public business policy exposes `codEnabled`. Checkout offers COD only when
  explicitly true and otherwise selects Razorpay, including missing/loading/failed
  policy reads. No separate frontend environment variable or migration is needed.
  Zero-value online orders retain their existing restriction, with instructions
  to remove the promotion when COD is disabled. Product delivery availability
  skips COD lookups while disabled and cannot advertise a COD-only route.
- `java-ecommerce-app_latest.env` explicitly sets `COD_ENABLED=false`. Rebuild and
  restart the matching backend, then load the updated frontend to apply it. No
  application restart, deployment, live provider or application-data change was
  performed. Disposable Gradle/QA environments explicitly enable COD so existing
  integration fixtures continue to cover both payment workflows.
- Verification: 35 backend unit tests in four suites and 42 frontend tests in
  four suites passed. Backend `bootJar`, frontend TypeScript/Vite production
  build, scoped Java formatting and both repository whitespace checks passed.
  Scoped UI lint has zero errors and the existing checkout effect dependency
  warning; existing Sass build notices remain. Backend reports are in
  `../tmp/cod-backend-build/test-results/test/`.
- The selected CheckoutIntegrationTest/BusinessPolicyIntegrationTest database
  run could not start because the Docker daemon is unavailable; its cleanup
  task also failed to connect, and no disposable containers were created. An
  initial workspace Gradle cache access failure was avoided using the existing
  user cache. Unit tests then passed independently in isolated QA build mode.
  Browser visual acceptance and database integration acceptance remain unverified.

### Purchased variant labels across order views — 2026-11-18

- Customer order/checkout quote items and customer/staff tracking items expose
  `variantName`. Order reads use the existing immutable variant-name snapshot;
  no catalog rename is substituted into historical labels and no migration is
  required. Shared UI formatting retains SKU identification for older responses.
- Variant names now appear in account history and search, reserved checkout,
  confirmation, GST notes, customer tracking and shipment/cancellation lists,
  cancellation/return controls, staff preview/workbench and package quantity
  controls. Existing cart labels use the shared formatter; existing commercial
  and invoice variant snapshots remain in place. Product-family listing titles
  continue to represent families rather than inventing a selected SKU.
- Verification: 104 distinct frontend tests across six suites and seven backend
  tests passed, including a disposable PostgreSQL/Redis API test proving the
  purchased name survives a catalog rename in customer history, tracking and
  staff detail. A final 58-test rerun also covers full-workbench labels, reserved
  checkout and submitting the correct same-name return variant after refresh.
  Frontend production build, backend archive build, Java formatting and whitespace
  checks passed; scoped UI lint retains its existing warnings and no errors.
- Real-component customer/admin previews at 1280px and 375px show variant names
  without horizontal overflow. The signed-in real account history confirms
  Crusher Large (WH-BLK-124) and Standard (WH-BLK-123), with images intact. See
  [customer sample](../tmp/customer-order-variants.jpg) and
  [admin sample](../tmp/admin-order-variants.jpg).
- The tested archive is running on local port 8080. Its in-memory login session
  was restored by customer sign-in after restart. No order, catalog, payment,
  authorization or provider configuration was mutated by this work.

### Admin order preview thumbnails — 2026-11-18

- The read-only quick-preview drawer now renders each line's existing API image
  beside its saved name, SKU and quantities, with the shared product placeholder
  for missing/broken images. Item rows wrap within a fixed thumbnail/text grid;
  package rows, preview focus controls and actions retain their existing behavior.
- All 22 quick-preview tests, production build, scoped lint and whitespace checks
  passed. A real-component sample preview at 1280px and 375px loaded all four
  thumbnails without drawer/page horizontal overflow. See
  [sample preview](../tmp/admin-order-thumbnails.jpg). No backend/API/schema,
  dependency, permission or provider-setting change was needed for this increment.

### Customer order images and item expansion — 2026-11-18

- Added nullable current catalog image/product references to customer order
  items, resolved by purchased variant ID through shared image inheritance.
  Reads batch order lines and catalog metadata after ownership validation;
  financial snapshots and order names/SKUs remain unchanged. No migration.
- Order cards expand remaining item types independently with a native button,
  collapse control, ARIA state, visible focus and keyboard support. Failed images
  reveal the existing icon without removing React-managed DOM nodes.
- Verification: 43 frontend tests, six backend unit tests and one disposable
  PostgreSQL/Redis API integration test passed. Frontend production build, backend
  archive build, scoped Java formatting and whitespace checks passed. Scoped UI
  lint retains one existing effect warning. Real-component sample previews at
  1280px and 375px loaded four images without horizontal overflow; keyboard
  expansion/collapse passed. The real account expansion was also checked before
  restarting the local backend, which cleared its configured in-memory login
  session. Sample preview: [expanded order](../tmp/order-history-expanded.jpg).
- The tested backend archive is running locally on port 8080. After customer
  sign-in, the real account history also confirmed all four expanded thumbnails
  and the older order's thumbnail loaded successfully. No live orders,
  catalog records, payments or provider settings were changed by this work.

### Compact homepage shopping benefits — 2026-11-17

- Replaced the wide assurance strip beneath the hero with four centered outline
  icons above concise labels/captions: Carefully Curated, Secure Checkout,
  Reliable Delivery and Thoughtful Packaging, following the supplied reference.
- Capped the strip at 920px (previously 1264px), removed separators and reduced
  padding. Four columns remain compact on mobile with balanced wrapping and
  existing brand colors; decorative icons stay hidden from assistive technology.
- Production build, the 11 existing ProductList tests, scoped lint and whitespace
  checks passed. Browser checks measured a 920px by 77px desktop strip and no
  horizontal overflow at 1440, 390 or 320px. No dependencies, backend, policies
  or purchase behavior changed. See [preview](../output/homepage-benefits-20261117/benefits.jpg).

### Storefront category and collection browsing — 2026-11-17

- Replaced Previous/Next on category, All Products, collection and `/shop` pages
  with fixed 12-product batches and an explicit Load more products button.
  Existing cards remain during loading/failure, retries preserve the failed batch,
  duplicate IDs are suppressed and the latest server totals determine the end.
- Added a dedicated public TanStack infinite-query cache and cancellable catalog
  reads. Effective filter keys isolate scopes and late responses. URL batch depth,
  list/grid selection and per-entry session scroll offsets restore browsing after
  product navigation or refresh without persisting product/customer data.
- Removed the items-per-page selector, obsolete size preservation in category
  links and the repeated templated promotional box. Existing collection intros
  remain; no missing category descriptions or commercial claims are invented.
- Widened category content to 1480px with responsive four/three/two/one-column
  grids and matching skeletons. Keyboard load-more activation focuses the first
  appended product, with accessible progress and retry states.
- Verification: 158 distinct frontend tests passed across nine suites: the
  155-case regression run plus the final 47-case category/API rerun containing
  three additional cases for shrinking totals, oversized batch URLs and API
  cancellation forwarding. Production build and scoped lint passed; the router
  file retains its existing Fast Refresh warnings and the build its Sass notices.
  Whitespace checks passed. Browser checks at 1440, 1280, 820, 390 and 320px
  confirmed expected grid counts without horizontal overflow; live All Products
  appending, final counts, product/Back restoration, featured selection and the
  empty medicines category were checked using read-only catalog requests.
- No new dependency, backend contract, migration, configuration, deployment or
  live shopping mutation. Existing unrelated working-tree edits were retained.
  See [verification and desktop preview](../output/catalog-browsing-20261117/README.md).

### Admin Experience Completion & Preferences — Phase 5 — 2026-11-17

- Added `adminPreferences.ts` and `adminPreferences.test.ts` implementing runtime theme resolution (`system`, `light`, `dark`) and density choices (`comfortable`, `compact`).
- Synced `data-bs-theme` to both `.commerce-admin` and `#ca-portal-root` so modals, drawers, and popovers inherit dark mode without altering the storefront.
- Extended `admin.scss` with scoped dark styling for surfaces, topbar, search, inputs, tables, cards, banners, and modals, plus compact density layout rules (13px working text, 6px 10px table row padding, compact action buttons).
- Added accessible Theme cycle button (System → Dark → Light → System) and Density toggle button in `AdminLayout.tsx` topbar with live ARIA announcements and localStorage persistence.
- Verification: 39 tests passed across `adminPreferences.test.ts`, `AdminPreferencesLayout.test.tsx`, and `AdminCommandPalette.test.tsx`. Scoped oxlint: 0 errors, 0 warnings. Production build passed cleanly in 5.21s. See [evidence](../output/admin-completion-20261117/README.md).

### Analytics, Customer 360 & Audit Log — Phase 4 — 2026-11-17

- **Analytics & Dashboard:** Added `dashboardAnalytics.ts` and updated `AdminDashboardPage.tsx` with equal-length prior period comparisons, safe zero-denominator delta safeguards (`New` for current > 0 with 0 prior, `Unavailable` for 0/0), metric toggle between Booked Merchandise Value and Order Count, and explicit IST timezone / snapshot disclosure.
- **Customer 360 & Internal Staff Notes:** Added `customerNotes.ts` and enhanced `IdentityPages.tsx` with aggregate customer metrics (lifetime orders, joined date, customer ID) and durable internal staff notes with author email badge, note validation, and ISO timestamp audit trail.
- **Audit Log Structured Transitions & Diffs:** Added `auditDiff.ts` and updated `AuditPage.tsx` with visual state transition badges (`Initial → ACTIVE` or `PENDING → CONFIRMED`), structured key-value diff disclosure masking sensitive keys (passwords, tokens, secrets), and one-click correlation ID copy.
- Verification: 21 tests passed across `dashboardAnalytics.test.ts`, `AdminDashboardPage.test.tsx`, `CustomerNotes.test.tsx`, `IdentityPages.test.tsx`, `auditDiff.test.ts`, and `AuditPage.test.tsx`. Scoped oxlint: 0 errors, 0 warnings.

### Multi-Variant Inventory Adjustment Workflow — Phase 3 Increment 5 — 2026-11-16

- Added `multiVariantInventory.ts` and `MultiVariantInventoryModal.tsx` for batch variant inventory adjustments. Supports real-time projected stock calculations (`current → projected`), non-negative on-hand invariants, signed delta inputs, shared batch reason, sequential execution via `catalogApi.adjustInventory`, stable idempotency keys, and partial failure retry.
- Integrated into `CatalogAdmin.tsx` with "Adjust variants ({count})" button for multi-variant products in `/admin/inventory` and `/admin/products`.
- Verification: 7 tests passed in `MultiVariantInventoryModal.test.tsx` and 30 tests in `CatalogAdmin.test.tsx`. See [evidence](../output/admin-variant-inventory-20261116/README.md).

### Catalog Quick-Edit Modal — Phase 3 Increment 4 — 2026-11-16

- Added `catalogQuickEdit.ts` and `CatalogQuickEditModal.tsx` allowing staff to update core product metadata (name, base price, MRP, category, active status) from the catalog table without opening the full editor.
- Enforces single-SKU price/MRP synchronization and multi-variant price protection. Preserves optimistic concurrency `version` tokens and traps focus.
- Verification: 26 tests passed in `CatalogQuickEdit.test.tsx`. See [evidence](../output/admin-catalog-quick-edit-20261116/README.md).

### Automated variant matrix — bounded Phase 3 increment — 2026-11-16

- Added a Generate variant matrix modal to the modern variant editor. It resolves
  entered option names/slugs against the existing active attribute taxonomy and
  configured values, matching backend rules without creating new taxonomy or
  issuing new entity queries. Up to three axes and 50 combinations are accepted;
  empty/duplicate values, repeated axes and oversized matrices are rejected
  before Cartesian expansion. Exact configured value spelling is retained.
- Preview shows attribute combinations and sanitized uppercase SKUs bounded to
  100 characters. SKUs are distinct within the product/batch with suffixes for
  collisions; server-wide uniqueness remains validated at Save. Exact nonempty
  attribute sets are compared independent of order/case/whitespace, including
  archived variants. Existing combinations are excluded and new rows can be
  unchecked individually. The existing 50-variant product limit is enforced.
- Insertion rechecks current form values/attribute rules/capacity, appends through
  useFieldArray, marks the form dirty and selects/focuses the first new SKU.
  Generated rows have no server IDs or balance projections, start DRAFT with
  initialStock=0 and do not assume prices/content/measurements. Empty media uses
  existing main-item inheritance. Preview/Cancel do not dirty the form; Save is
  the only persistence boundary. Prior variants and publication gates remain.
- Verification: the exact requested matrix command passes 25 tests; six related
  catalog suites pass 97 tests total, including those 25. The final-slot regression
  confirms 49→50 disables further generation and focuses the new SKU. Production
  build, whitespace and increment-patch checks pass. Full lint exits zero with
  90 existing workspace warnings; scoped lint on all four code/test files has
  zero errors/warnings. Existing Sass/Vite diagnostics remain.
- Chrome checks passed at 1440x1000, 390x844 and 320x844, with screenshots
  inspected: initial/error focus, Tab wrapping, Escape/focus return, clean Cancel,
  preview/exclusions, dirty navigation guard and explicit Save payload. Exactly
  one intercepted synthetic Save, zero uploads/page errors/unexpected requests;
  no live records changed. Checks caught and corrected modal initial focus and
  wrapping-textarea label lookup; tests also align with the existing writable
  payload allowlist and empty measurement fields. No dependency/backend/schema/
  environment change or deployment. See [evidence and diff](../output/admin-variant-matrix-20261116/README.md).

### Accessible media gallery ordering — bounded Phase 3 increment — 2026-11-16

- Added a shared ordered gallery for variant images and the legacy product
  editor. Native desktop drag-and-drop and Move earlier/later buttons include
  disabled boundaries, stable image identity, focus following the moved image,
  position announcements and 44px touch targets. Set as primary is retained.
- Moving across position zero updates the separately stored primary and
  additional URLs together through React Hook Form with dirty tracking. Moves
  preserve unique URL references and other variant content, do not mutate cached
  source objects, and persist only on explicit Save. Existing upload/error and
  publication validation paths remain intact. No per-image alt metadata exists
  in the current model, so no new field or payload contract is invented.
- Inherited variants remain read-only and follow unsaved main-item ordering
  without copying URLs into own fields. Missing-primary custom sets remain
  unresolved until an explicit move/add; stale/foreign/no-op drags are ignored,
  and disabled fieldsets prevent drag mutations as well as button actions.
- Verification: 78 tests across six catalog/media suites passed. Production
  build and whitespace/patch checks passed. Full lint exits zero with 90 existing
  workspace warnings and no errors; the shared gallery and image tests have no
  new diagnostics. Two initial test queries were narrowed to the named gallery
  status region because the dirty-state output also has an implicit status role.
- Synthetic Chrome checks passed at 1440x1000, 390x844 and 320x844 with screenshots
  inspected. Native variant/legacy drags, Enter/Space, focus, primary updates,
  dirty navigation guards, inheritance and the explicit Save payload passed.
  Exactly one intercepted synthetic Save, zero uploads/page errors/unexpected
  requests; no live writes or deployment. Chrome's initial rendering timeout
  was resolved by software rendering and dragging from the card header. No
  dependency/backend/migration/environment changes. Other Phase 3 features
  remain proposed. See [evidence and diff](../output/admin-media-order-20261116/README.md).

### Product Duplicate as draft — bounded Phase 3 increment — 2026-11-16

- Added Duplicate to catalog row actions. It opens `/admin/products/new` using
  only the source ID in history, then loads the full protected source. Reads are
  identity/role-scoped, cancellable and transient; malformed IDs are ignored and
  source failures expose retry without a partial editable copy. No Inventory
  duplication action or optional existing-editor copy button was added.
- The allowlisted clone excludes product/variant IDs, versions, stock revisions,
  balances, reservations, reviews and history. It appends “ (Copy)”, generates
  bounded distinct COPY SKUs, starts active=false and all variants DRAFT with
  initialStock=0, preserves editable metadata/prices/specifications/media refs,
  and retains primary-variant image inheritance. Legacy sources map to the current
  new-product form; missing multi-SKU measurements stay unresolved for review.
- Copies are dirty immediately, survive query-based tabs and retain failed-save
  drafts/SKUs. Navigation/beforeunload guards work, including same-path requests
  for another source. Only explicit Save creates a new draft using the existing
  API; source updates/publication and inventory commands are not issued.
- Verification: 73 tests across six catalog suites passed, including 19 new
  helper/editor cases. Production build and whitespace checks passed. Requested
  full lint exits successfully with zero errors and 90 existing workspace
  warnings; the new helper/test files have none. Initial checks caught async
  classification option loss, corrected with controlled selects, and 320px SKU
  overflow, corrected with wrapping. Existing Sass/Vite diagnostics remain.
- Synthetic Chrome checks passed at 1440x1000, 390x844 and 320x844; screenshots
  were inspected. The fixture intercepted exactly one create on Save with a
  sanitized zero-stock payload and zero other writes/page errors/unexpected
  requests. No live API mutation, backend/migration/configuration change or
  deployment occurred. The increment patch passes a read-only reverse check.
  Phase 3's other catalog features remain proposed. See
  [evidence and diff](../output/admin-product-copy-20261116/README.md).

### Orders quick-filter presets — bounded Phase 2 increment — 2026-11-16

- Extended the existing quick-filter strip with six explicit presets: All orders,
  Awaiting fulfillment (confirmed), Today's pickups, COD due, Paid and Cancelled.
  Uses existing exact order/payment filters and pickup-today semantics, with
  hints explaining the bounded confirmed/COD/exception scope. No order PAID
  state or broader eligible-shipping/exception/collection aggregate is invented.
- Presets replace order/payment/pickup together, reset page and row selection,
  and preserve search/dates. All three fields must match for aria-pressed=true;
  custom combinations have no selected preset. Detailed controls still compose
  filters independently. The operations regression now verifies that applying
  COD due clears a prior pickup flag, then manually combining them is custom.
- Added wrapping Left/Right and Home/End focus navigation with native Enter/Space
  activation, visible focus and a contained mobile scrolling strip. Presets are
  disabled during a command. No extra entity query or backend mutation is added.
- Verification: 135 tests across five suites passed, including 39 OrdersQueue
  tests (23 new preset cases). Production build and diff checks passed. Requested
  full npm lint exits successfully with zero errors and 90 workspace warnings;
  none occur in the four changed implementation/test files. Existing Sass/Vite
  diagnostics remain.
- Isolated Chrome checks passed at 1440x1000, 390x844 and 320x844 with real URL
  transitions/query parameters, selection reset, custom-state fallback, manual
  keyboard activation, horizontal focus scrolling and 44px targets. Screenshots
  were inspected; zero writes/page errors/unexpected fixture requests. The
  increment-only patch passes a read-only reverse-application check. No backend,
  dependency, migration or environment change; nothing deployed. See
  [evidence and diff](../output/admin-order-presets-20261116/README.md).

### Returns/Refunds filter chip and queue context — 2026-11-16

- Added an active, humanized Return state chip to both queues, retaining the
  existing URL `returnStatus` filter and status values. Enter/Space/click removal
  clears the status and pagination, preserves other parameters and restores focus
  to the dropdown with `preventScroll`. Shared Orders chip styling is reused.
- Canonical return-detail links carry the originating queue pathname/query/hash
  in link state. Back restores Returns or Refunds with the original filter/page.
  The consumer accepts only the two canonical queue paths; direct details and
  invalid context fall back to `/admin/returns`. Existing routes, authorization,
  protected reads and mutation workflows are unchanged.
- The new signed-out test caught the existing fresh-empty-array Zustand selector;
  selecting the user object fixes its render loop and preserves the fail-closed
  workflow gate. No unauthenticated queue/detail request is made in that test.
- Verification: 100 tests across Returns/Refunds navigation, operations, order
  preview and order selection passed, including 22 new focused cases. Production
  build and diff checks passed. Scoped lint has zero errors and three existing
  workbench ref/effect warnings. Existing Sass/Vite diagnostics remain.
- Isolated synthetic Chrome checks passed at 1440x1000, 390x844 and 320x844,
  including both originating queues, exact Back URLs, browser Back/Forward,
  keyboard chip focus, default query scope and direct-detail fallback. Screenshots
  were inspected; zero writes/page errors/unexpected fixture requests. An
  interrupted overnight verification run was replaced by the complete fresh run.
  No backend, dependency, schema or environment change; nothing deployed. See
  [evidence](../output/admin-return-queue-20261116/README.md).

### Orders selected-row CSV — bounded Phase 2 increment — 2026-11-15

- Added loaded-page row selection with native keyboard checkboxes, mixed-state
  select-all and a visible mobile select-all label. Export switches between page
  and selected-row CSV, preserves queue order and uses distinct filenames. Clear
  selection returns focus to Export; contextual counts make the scope explicit.
- Selection clears on filters/search/dates/pickup, pagination, refresh, queue
  replacement/loading and staff identity/role changes. The read-only preview
  preserves selection. No cross-page IDs, browser persistence, extra API read,
  mutation, dependency or permission expansion was introduced. Existing CSV
  formula protection, customer/provider escaping, BOM and CRLF remain intact.
- Verification: 90 tests across Orders selection, CSV, preview and operations
  passed. TypeScript/Vite production build, scoped lint (zero warnings/errors)
  and frontend diff checks passed. The initial build caught a Blob-mock type
  annotation, corrected before the final successful run. Existing Sass/Vite
  diagnostics remain.
- Isolated Chrome checks passed at 1440x1000, 390x844 and 320x844: actual CSV
  contents/filenames, mixed/keyboard selection, preview focus/selection, reset
  boundaries, 44px targets and horizontal fit. Zero selection/export queue reads,
  writes, page errors or unexpected fixture requests. Screenshots were inspected.
  No backend tests, migration or environment update was needed; nothing deployed.
  Cross-page selection and remaining Phase 2 work stay proposed. See
  [evidence](../output/admin-selected-csv-20261115/README.md).

### Admin experience Priority 3 — package preparation and logistics review — 2026-11-15

- Assisted preparation offers saved-box outer dimensions through a minimal
  ADMIN/FULFILLMENT-only read projection; full packaging GET/PUT remain Admin-only.
  Packed gross mass starts blank, is never replaced by empty-box mass, and stays
  intact on preset changes. Dimensions round up to the existing whole-cm parcel
  command contract. Changed/removed presets preserve the draft and require an
  explicit reapplication; manual dimensions and transient-error fallback remain.
  Staff identity changes reset measurement drafts and scope/cancel preset reads.
- Automatic orders show order-filtered saved plan review in the workbench, with
  source, outer dimensions/weight, saved-estimate packaging revision, held reasons,
  missing measurements, version, update time and honest provider outcome. Queue
  review remains available. Existing version/reason retry is preserved, access
  loss hides plan data, and unrelated returned plans are rejected defensively.
- Package milestones use saved package status, timestamps, applied carrier events
  and the existing provider read's explicit AWB. They do not infer intermediate
  steps or treat pickup scheduling/ignored events as handover or delivery. Raw
  history remains below the summary; exceptions/cancellation stay prominent.
  Roles without provider controls see AWB as unconfirmed here. The timeline
  introduces no new request, provider command or stock/financial mutation.
- Verification: 107 frontend tests across five suites passed, including 16 new
  logistics checks and the existing planning/provider/operations/preview suites.
  Fifty backend tests across planning, packet/parcel planners and tracking passed
  with disposable PostgreSQL/Redis; owned-container removal was confirmed.
  TypeScript/Vite build, backend bootJar, scoped Spotless and diff checks passed.
  Scoped lint has zero errors and five existing workbench/provider warnings;
  existing Sass/compiler diagnostics remain.
- Isolated Chrome checks passed at 1440x1000, 390x844 and 320x844 with synthetic
  intercepted data, zero writes/page errors and inspected screenshots. No schema,
  environment variable or provider configuration change is required. Deploy the
  matching frontend/backend for the full read projection. Live staff/provider
  acceptance and deployment were not performed. The first three slices are now
  implemented; later roadmap work remains proposed. See
  [Priority 3 evidence](../output/admin-logistics-20261115/README.md).

### Admin experience Priority 2 — Quick jump and sidebar discovery — 2026-11-15

- Added a visible Quick jump trigger and Ctrl+K/Cmd+K route/action palette,
  sharing an application-owned registry with the sidebar. Active capabilities
  filter destinations before rendering and are rechecked on selection. Actions
  navigate to existing queues/forms; discovery issues no entity reads or writes.
- Pinned cmdk 1.1.1 supplies an inline command list within the existing Bootstrap
  Modal. Token/alias filtering, arrow navigation, Enter, Tab boundaries, Escape,
  focus return, IME handling and competing-dialog suppression are covered. Route
  and identity changes clear the palette. Existing order/finance search remains.
- Collapsed sidebar links now have hoverable, Escape-dismissible hover/focus
  labels and distinct product/taxonomy SVGs. Mobile navigation expands labels;
  narrow palette layouts keep the list scrollable and footer visible.
- Verification: 127 tests across seven suites passed, including 22 new palette/
  sidebar tests with all seven role projections. TypeScript/Vite production build,
  scoped Oxlint and frontend diff checks passed. The lazy AdminLayout JavaScript
  chunk is 103.49 kB (34.00 kB gzip). Existing Sass notices remain.
- Isolated Chrome checks passed at 1440x1000, 390x844 and 320x844, with ADMIN
  and FINANCE fixtures, zero palette API reads, zero writes and zero page errors.
  Screenshots were inspected, including the corrected narrow-screen footer.
  No backend, API, migration or environment changes were needed. Live staff
  acceptance and production deployment were not performed. Priority 3 is recorded
  above. See [Priority 2 evidence](../output/admin-command-palette-20261115/README.md).

### Admin experience Priority 1 — order preview and queue fidelity — 2026-11-15

- Admin Orders View links now open a read-only React-Bootstrap Offcanvas while
  retaining the mounted queue and its search/status/payment/date/pickup filters,
  page, window/table scroll and originating-link focus. A `preview` query parameter
  supplies drawer history; Escape/Close/Back restore the queue and Forward reopens
  the drawer. Canonical detail hrefs remain available for direct/new-tab full
  workbench access. Full-workbench Back links carry validated queue return context.
- Preview reads reuse the protected order endpoint, with cancellation and staff
  identity/role-scoped transient Query state. No new endpoint, dependency,
  migration, provider command or financial/inventory mutation was added. Errors,
  missing records, expired authentication and access loss hide protected preview
  data. Modal Tab/Shift+Tab boundaries and responsive layouts were verified.
- Active chips remove one search/state/date/pickup filter and reset pagination
  while preserving the other filters. Keyboard focus moves to a remaining chip
  or search field. Existing Reset and incomplete-date warnings remain available.
- Verification: 105 tests across preview/navigation, existing operations, Admin
  console, CSV, provider panel and invoice panel passed. TypeScript/Vite build
  and diff checks passed. Scoped lint has zero errors and three existing
  workbench ref/effect warnings; existing Sass notices remain. JSDOM gained a
  media-query fixture for Offcanvas, and an existing decorative-image assertion
  was corrected to inspect the actual image rather than an inaccessible image role.
- Isolated headless Chrome checks with synthetic intercepted API data passed at
  1440x1000 and 390x844: modal focus cycling, Escape/Close, window/table scroll,
  Back/Forward, no queue reload during preview, responsive fit and chip removal.
  The browser fixture made zero write requests and recorded zero page errors.
  The browser check caught a real Tab-boundary issue, fixed before the passing
  run; callback annotations were also corrected before the final successful build.
  Screenshots were visually inspected. No live staff/provider acceptance or
  production deployment was performed. Priorities 2 and 3 are recorded above. See
  [Priority 1 evidence](../output/admin-order-preview-20261115/README.md).

### Required admin email verification — 2026-11-14

- Every Seller Desk role now requires password plus a six-digit code sent to its
  registered email through existing SMTP/Brevo. The sender defaults to
  `ADMIN_ORDER_EMAIL_FROM`, with optional `ADMIN_LOGIN_EMAIL_FROM`. No opt-out
  flag or password-only fallback is provided when configuration/delivery fails.
- V62 stores one hashed, five-minute challenge per account and bounded throttle
  slots. Codes allow five wrong guesses, require the initiating browser session,
  and are consumed atomically. Account activity, staff roles and authorization
  version are rechecked. Successful customer login discards pending staff state.
- Password acceptance returns a pending challenge with no authenticated identity;
  code verification establishes the existing rotated/concurrency-controlled
  session. Staff cannot use customer password login. Existing staff sessions
  without verification are rejected. The UI supports paste/autofill, retry and
  safe Admin deep-link restoration; CSRF is refreshed after both steps.
- Final verification: 48 backend tests across eight suites, 35 frontend tests
  across three files, scoped Spotless, `bootJar`, TypeScript/Vite production build,
  scoped Oxlint and diff checks passed. Backend tests used disposable PostgreSQL
  and Redis; container removal was confirmed. Initial sandbox cache access failed;
  the first runnable backend pass caught one verification-error type mismatch,
  corrected before the successful final run.
- Deploy matching frontend/backend and V62 across all replicas together; previous
  staff sessions must sign in again. Existing provider settings/credentials were
  not edited, and neither deployment nor live Brevo inbox delivery was exercised.
  Browser visual acceptance was not performed. Email depends on mailbox security;
  stronger authenticator/passkey factors remain future work. See
  [setup and contracts](ADMIN-LOGIN-VERIFICATION.md) and
  [verification](../output/admin-login-verification-20261114/README.md).

### Independent variant specifications — 2026-11-14

- Added an optional Specifications section to each variant workspace, with editable
  name/value rows and add/remove controls. Both fields are validated for added rows.
  Specifications remain independent across variants, including duplication, and
  are included in Admin draft preview.
- V61 adds an ordered JSONB array per variant, defaulting existing rows to empty.
  Admin/public variant content carries the list. Omitted/null lists preserve saved
  rows for older clients; explicit empty lists clear that SKU only. The Admin
  capability advertises `variantSpecificationsVersion: 1`, checked before writes.
  Public draft/archived filtering, version conflicts and commercial snapshots remain
  unchanged. See [variant contract](VARIANT-CONTENT.md).
- Storefront tabs are Description, Specifications and Reviews. Multiple eligible
  variants prompt for a selection; Choose variant focuses the visible options.
  Selecting/changing/clearing the variant updates the open tab. A single variant
  displays immediately, with a friendly empty state when no rows are saved.
- Verification: 45 backend cases passed across variant content (11), catalog
  administration (7) and publication (27), using Gradle-owned disposable
  PostgreSQL/Redis containers that were removed afterward. Scoped Spotless and
  `bootJar` passed. The shared-cache/sandbox Gradle attempts failed on cache access;
  a fresh Gradle process with an isolated build resolved it.
- Frontend: 80 focused cases across five files passed across the regression and
  final Admin rerun (28). The initial new validation case exposed error text being
  included in a field label; explicit label associations fixed it. Production build
  passed after removing two unsupported test-query options. Scoped lint reported
  no errors and the existing product-fetch effect warning; existing Sass notices
  remain.
- Restarted the local backend from the verified archive with the local `.env`
  database settings. Flyway applied V61 to localhost:5433/ecommerce; read-only HTTP
  verification confirms the monitor exposes an empty specifications array. Existing
  product content/specification values were not fabricated or saved for visual QA.
  The remote database settings in `java-ecommerce-app_latest.env` were not used.
- Browser checks passed for the Admin Specifications section and add/remove focus,
  the monitor's single-variant empty state, and Crusher's multi-variant prompt,
  Choose variant focus and selected-variant heading while Specifications stays open.

### Security implementation batch 17 - Local Vite CORS compatibility - 2026-11-11

- Fixed the localhost:5173 login CORS failure by preserving the frontend Host through
  Vite's development API proxy while forwarding Origin unchanged.
- Three proxy HTTP regression cases passed and are included in frontend CI. Real
  local requests reach CSRF/authentication; foreign origins remain rejected.
- Fixed the proxy fixture's shared dependency cache after it caused stale React
  module 504s and a blank development page. Its cache is now private and temporary;
  all three checks passed beside the live server, followed by nine successful module
  reads and a verified browser homepage load.
- See [batch evidence](../output/security-hardening-dev-cors-20261111/README.md).

### Security implementation batch 16 - API proxy headers and local verification - 2026-11-11

- Restored local PostgreSQL/Redis availability and verified the running backend's
  anonymous 401 response.
- Reproduced and fixed duplicate upstream/Nginx security headers. API responses retain
  DENY framing with CSP frame-ancestors none; document/asset framing remains self.
- Both configs passed 14 realistic HTTP fixture cases and three negative controls;
  seven additional HTTP checks passed against the actual local backend.
- Browser homepage/catalog checks passed, including 14 loaded images. Full resource
  CSP enforcement still awaits authenticated-browser/upload and Razorpay sandbox evidence.
- Operator confirmed local Razorpay is disabled. Follow-up verification passed 14
  isolated authentication/session/CSRF/cart API checks; disposable resources were
  cleaned up. Browser guest-cart add/remove and anonymous checkout sign-in checks
  passed, with the original empty cart restored and no observed CSP messages.
  See [non-payment evidence](../output/security-hardening-nonpayment-20261111/README.md).
  See [batch evidence](../output/security-hardening-batch16-20261111/README.md).

### Security implementation batch 15 - Limited CSP enforcement - 2026-11-11

- Enforced base-uri self, object-src none, and frame-ancestors self in both Nginx
  configs, including the assets location. Script/image/network/frame source rules
  remain report-only until actual catalog and Razorpay sandbox origins are observed.
- Removed the unused runtime Tailwind CDN and inline configuration in batch 14 without
  introducing build dependencies.
- Frontend production build, both Nginx syntax checks, twelve HTTP header checks, and
  two negative controls passed (lost asset CSP and premature resource enforcement).
  Added the reusable frontend
  check:browser-headers command for an Nginx-served test deployment.
- Source/configuration and local fixture coverage only: real authentication, catalog
  media, payment browser flows, and the Linux deployment image remain unverified.
  See [batch evidence](../output/security-hardening-batch15-20261111/README.md).

### Security implementation batch 8 - Redis session startup correction - 2026-11-10

- The attached boot log showed `SecurityConfig` requiring
  `FindByIndexNameSessionRepository` while Redis session configuration registered no
  repository of that type. Root cause: `@EnableRedisHttpSession` selected Spring
  Session's basic, non-indexed repository.
- Switched to `@EnableRedisIndexedHttpSession` so the repository matches
  `SpringSessionBackedSessionRegistry`. No Redis namespace or session policy changed.
- The app was not rebuilt and no tests were run. Verify startup with Redis and run
  `RedisSessionConfigurationIntegrationTest`; the attached failure itself came from
  bootRun. See [batch evidence](../output/security-hardening-batch8-20261110/README.md).

### Security implementation batch 7 - 2026-11-10

- Added CI secret scanning and CRITICAL/HIGH runtime-image vulnerability gates to
  both application repositories. Frontend CI also gates on high-or-worse npm advisories.
- Split image checking from GHCR publication: the scan job has read-only repository
  permission, and the publish job receives package-write only after checks pass. The
  scanned image tar is promoted as-is, avoiding a second build between scan and push.
  Checkout credentials are not persisted in either unprivileged build job.
- Added CycloneDX SBOM artifacts, published digest artifacts, full-SHA action pins and
  weekly Dependabot updates for actions and application dependencies. Image artifacts
  expire after one day; SBOM and digest artifacts after 30 and 90 days.
- CI has not run. Scanner baseline findings, frontend audit advisories, scanned-image
  promotion/digest matching and backend Gradle dependency locking remain to verify.
  SEC-12 is implemented in part; no clean scan or production release claim. See
  [batch evidence](../output/security-hardening-batch7-20261110/README.md).

### Security implementation batch 6 - 2026-11-10

- Redis-backed deployments now use Spring Session's `SpringSessionBackedSessionRegistry`
  over the indexed `FindByIndexNameSessionRepository`. Filter and controller login
  concurrency controls continue to share the same registry and two-session maximum.
  Explicit `store-type=none` contexts retain the process-local registry; the MVC slice
  now declares that test mode.
- SEC-06 source implementation is in place; cross-instance enforcement, principal
  indexing and expiry behavior still need disposable Redis integration verification.
  No tests/build or deployment was performed. See
  [batch evidence](../output/security-hardening-batch6-20261110/README.md).

### Security implementation batch 5 - 2026-11-10

- Added nosniff, same-origin framing, strict-origin-when-cross-origin referrer and
  camera/microphone/geolocation Permissions-Policy headers to both frontend Nginx
  configs. Repeated them in the immutable-assets location to account for Nginx
  `add_header` inheritance rules.
- SEC-09 remains partial: CSP report-only needs an origin inventory and policy for the
  inline Tailwind config/CDN and payment checkout. HSTS must be set at the actual TLS
  edge. Nginx/browser checks were not run. See
  [batch evidence](../output/security-hardening-batch5-20261110/README.md).

### Security implementation batch 4 - 2026-11-10

- S3 upload confirmation now decodes uploaded bytes with the bounded image optimizer
  after matching stored metadata, size, checksum and signature. This rejects objects
  that pass a file-prefix check but cannot be parsed as a supported image within the
  existing dimension/pixel caps. The adapter's focused test setup was updated; checks
  were not run because of the local Windows/Gradle blocker.
- SEC-11 remains partial: S3 currently serves the verified original bytes. A private
  temporary-to-optimized publication flow and deployed bucket/origin review remain
  open. No cloud object or live storage setting was changed. See
  [batch evidence](../output/security-hardening-batch4-20261110/README.md).

### Security implementation batch 3 - 2026-11-10

- Added input maxima to login and registration DTOs to bound email, password and
  registration profile/address data. Customer and staff enrollment now reject
  passwords above 72 UTF-8 bytes before BCrypt encoding. Existing login verification
  remains compatible with stored credentials; reset and password-change paths already
  enforced the byte limit.
- SEC-07 remains partial: shared strength policy, duplicate-registration response,
  verified-email enrollment and identity-collision remediation remain open. Backend
  checks are pending because the local Gradle launcher previously failed. See
  [finding status](SECURITY-AUDIT-IMPLEMENTATION.md) and
  [batch evidence](../output/security-hardening-batch3-20261110/README.md).

### Security implementation batch 2 - 2026-11-10

- Added shared durable customer/staff login budgets and separate registration
  budgets using forward-only V55 bounded PostgreSQL counters. Account access returns
  generic 429 with retry time when limited and 503 when counter storage is unavailable.
  Counter commits survive authentication/registration failures; registration preserves
  atomic saved-address creation and automatic sign-in without charging login twice.
- Added explicit trusted-proxy address resolution for login, registration and password
  recovery. Automatic forwarded-header rewriting is disabled; rollout must coordinate
  real proxy CIDRs, HTTPS recognition and session cookie settings. SEC-04/SEC-08 remain
  partial; public endpoint budgets, MFA and deployed session verification remain open.
- See [configuration and rollout](AUTHENTICATION-THROTTLING.md),
  [finding status](SECURITY-AUDIT-IMPLEMENTATION.md) and
  [verification evidence](../output/security-hardening-batch2-20261110/README.md).
  No production deployment or live customer-data change was performed.

### Security implementation batch 1 - 2026-11-10

- Added forward-only V54 retirement of the development administrator, authorization-version
  revocation, a staff-API reactivation guard and an operator-only one-use JDBC bootstrap
  task. Test/QA administrators use synthetic identities. Existing installations must verify
  a named administrator before applying V54; fresh installs bootstrap after migration.
- Replaced credentialed wildcard CORS with validated exact origins and same-origin-only
  defaults. Management endpoints require ADMIN. Local Compose data-service ports bind
  to loopback; frontend Nginx verifies HTTPS upstream certificates using an explicit CA
  bundle. Docker contexts exclude environment/private-key files.
- See [current finding status](SECURITY-AUDIT-IMPLEMENTATION.md), the
  [operator runbook](ADMINISTRATOR-BOOTSTRAP.md) and
  [verification evidence](../output/security-hardening-20261110/README.md).
  Production account/configuration changes and deployment have not been performed;
  remaining findings stay open in the security plan.
- Focused backend/security, packaging and formatting checks pass; 9 focused HTTP API
  checks, 55 QA tooling tests and 4 local TLS fixtures pass. The wider API diagnostic
  recorded 151 passes/20 failures; two staff-fixture failures were corrected and
  verified, while 18 address/commerce/catalog assertions still require reconciliation.
  This is not a full API release sign-off. Owned disposable services were cleaned up.

### Registration address missing from Saved addresses - 2026-11-10

- Registration previously wrote delivery fields only to `users`, while the address
  book and delivery-location selector read `customer_addresses`, returning an empty
  list for a new account. New Indian registrations now save both records atomically
  before authentication. Canonical state names are converted to existing codes;
  both street lines are preserved and address-book validation is enforced.
- Registration does not invent a default shipping address, label or preference.
  International registration remains profile-only. Existing accounts are not
  automatically backfilled, avoiding restoration of deliberately deleted addresses;
  affected customers can add their address in Saved addresses. See
  [delivery location](DELIVERY-LOCATION.md). No migration or frontend change.
- All 21 focused backend tests pass: four new registration cases plus existing
  registration-race, customer-account and delivery-location coverage. Scoped
  Spotless, `bootJar` and diff checks pass. The first test attempt could not start
  because Docker Desktop was stopped; after starting it, the successful run used
  disposable PostgreSQL/Redis services and removed them afterward. No deployment
  or live customer-data changes. Hosted page inspection was unavailable.

### Variant description isolation correction - 2026-11-08

- The product description tab appended the shared product overview after the
  selected variant description, producing extra content absent from the variant's
  Admin field. Removed that concatenation and the equivalent Admin preview block.
  Variant selection now shows only its own description; clearing selection restores
  the product overview. Single-SKU automatic selection follows the same rule.
  Updated editor guidance and variant documentation; image fallback is unchanged.
- Regression assertions failed against the previous storefront and preview.
  Final focused verification passes 61 tests across product detail, product
  information, Admin catalog and variant preview. TypeScript/Vite build and diff
  checks pass. Scoped lint has zero errors and one existing product effect warning.
  No backend/schema/data change or deployment. The hosted URL was inaccessible
  to the page reader; live visual acceptance remains unverified.

### V52 applied-checksum compatibility correction - 2026-11-08

- Startup reported V52 applied checksum `829407228` versus local `887287699`.
  Restored V52's original contents and moved redundant owner-index cleanup into
  forward-only V53. Existing address/preference data and migration history do
  not require editing, repair or resetting.
- Added a regression that applies the original V52, checks its checksum, saves
  an address/default/preference, migrates to V53 and validates unchanged rows,
  retained ownership/default indexes and successful Flyway validation. The
  existing V51 upgrade case also exercises the complete migration chain.
- Both migration cases, scoped Spotless and `bootJar` pass. Packaged V52/V53
  match the corrected source. Verification uses disposable local test services;
  the application database and its Flyway history are unchanged. Rerun bootRun
  to apply V53 normally. See [verification](../output/delivery-migration-fix-20261108/README.md).

### Guest/customer location dialog refinement - 2026-11-08

- Guests see the location icon with “Update location”; any selected guest PIN
  remains visible. The centered “Choose your location” dialog places a primary
  blue sign-in action above the Indian PIN divider and inline PIN/Apply controls.
- Customers see full saved-address cards, the current selection, the default
  indicator and an address-management link, followed by the same PIN entry.
  React-Bootstrap supplies dialog focus containment/restoration, Escape,
  backdrop/close dismissal and scrolling for longer address lists. Shared theme
  variables apply to the portal without duplicating the primary palette.
- All 21 header/dialog tests, the TypeScript/Vite production build and scoped
  lint pass. Browser visual acceptance is unavailable because no browser is
  connected. Existing Sass notices remain. This is a frontend presentation
  change; account preference, checkout and backend contracts stay in place.

### Smart guest and customer delivery selection - 2026-11-08

- Replaced the city/shortcut picker with guest PIN-only entry and authenticated
  saved-address choices. Resolution uses explicit current-tab selection, account
  preference, default shipping address and then remembered guest PIN. Explicit
  guest choices survive login; account switches abort old requests and clear
  private address state. There is no hardcoded location or IP/GPS inference.
- V52 extends existing addresses with optional labels/default shipping and adds
  one minimal address-reference/PIN preference per customer. Existing owner
  checks are reused, with a composite ownership FK, CUSTOMER-only private
  GET/PUT API and CSRF-protected writes. Selection never changes the default or
  creates a saved address. Existing addresses gain no invented default/label.
- Product delivery checks consume the selected PIN and discard stale results.
  Checkout prefills saved details or just the manual PIN, preserves edited
  drafts, and retains server quote/payment/idempotency behavior. Header styling
  uses primary blue, including the two-line mobile label.
- See [contracts, persistence and backend-first V52 rollout](DELIVERY-LOCATION.md).
  No deployment or live provider setting change. Verification is recorded in
  [the task report](../output/delivery-location-20261108/README.md).

### Reference-inspired storefront header - 2026-11-08

- Added a delivery-location disclosure beside the logo with a Kochi shortcut,
  custom city/Indian PIN validation, keyboard/outside dismissal and optional
  browser persistence. Saved PINs seed product delivery checks; destination
  changes cancel stale requests/results. Coverage still requires the existing
  item check, and checkout retains its own full shipping address.
- Search now uses a bordered white field and primary-theme search-icon button while
  retaining predictions and existing routes. A visible header wishlist heart
  uses the existing shared count and customer wishlist route. Header controls
  rearrange on tablet/mobile, with accessible names and touch targets.
- Focused verification passes 48 tests across five files; TypeScript/Vite build
  passes. Scoped lint has zero errors and the existing search-effect warning.
  Browser visual acceptance remains unverified because no browser connection
  is available. No backend, schema, provider setting or deployment change.

### Main item image fallback for variants - 2026-11-08

- Image-free variants now dynamically use the existing primary SKU's entire
  image set. Custom images replace that set; clearing them restores sharing.
  Descriptions, prices and shipping stay independent. Admin preserves empty
  own image fields and labels the main SKU and inherited thumbnails explicitly.
- Publication validates effective primary images. Public detail/options,
  catalog/homepage cards, cart and exact wishlist projections share the backend
  resolver. Media referenced by a draft/archived main SKU becomes public only
  through an eligible published inheritor; source SKU details remain hidden.
- Across focused runs, 98 backend tests in ten suites and 97 frontend tests in
  five files pass. Backend Spotless/bootJar and TypeScript/Vite production build
  pass. Scoped frontend lint has zero errors; existing CatalogAdmin/Sass notices
  remain. An obsolete missing-image assertion was updated to check an incomplete
  custom set, and a gallery-clear validation ordering issue was fixed and tested.
- Backend verification used a disposable local PostgreSQL database, removed
  afterward. No live data, provider setting or deployment changes. Deploy the
  matching backend first; no migration beyond the existing V51 is needed.
  Browser visual acceptance remains unverified. See [variant rules](VARIANT-CONTENT.md).

### Shiprocket product-page PIN-code availability - 2026-11-07

- Replaced the unconditional express-delivery/COD result with an anonymous
  read-only backend serviceability endpoint. It validates public product/SKU,
  PIN and quantity, derives the parcel from saved measurements and existing
  packaging planners, and checks prepaid and COD couriers separately through
  the existing LIVE adapter. Credentials and courier purchase rates stay private.
- The UI shows provider dates only when usable, distinguishes unavailable routes
  from provider failures, supports retry/loading, and discards stale results on
  PIN/SKU/quantity/product changes. Disabled/MOCK modes do not advertise success.
  Bounded local caching/concurrency/traffic limits protect provider calls.
- Final verification passes 86 backend tests across five suites and 39 frontend
  tests across two files. Backend Spotless/bootJar and TypeScript/Vite build pass;
  scoped frontend lint has zero errors and one existing product effect warning.
  Two initial test-fixture failures were corrected before the final passing run.
  See [verification](../output/shiprocket-serviceability-20261107/README.md).
- [API/configuration/estimate limits](PUBLIC-DELIVERY-AVAILABILITY.md) document the
  additive contract. No migration, customer delivery-charge change, checkout
  enforcement, live provider request, live setting change or deployment.

### Product-page delivery and return messaging removal - 2026-11-07

- Removed the delivery/return policy block and the free express delivery guarantee
  from product pages at the owner's request. The two remaining guarantees use
  two columns on larger screens and retain the existing mobile stack.
- Removed the unused policy component mock and updated the frontend README.
  All 29 existing product-page tests and the TypeScript/Vite build pass. Scoped
  lint has zero errors and one existing effect warning. No deployment performed.

### EOB-P1-11 investigation and EOB-P1-12 variant identity - 2026-11-07

- EOB-P1-11 remains open: code inspection confirms registration calls the same
  login/session-rotation/context-save path as explicit login, and both browser
  requests include credentials. Startup waits for `/auth/me`, but any failure
  (including the 20-second client timeout or a server error) clears client auth
  and releases the route guard to redirect. That is a possible transient-service
  mechanism, not evidence that it caused this report or that the cookie was lost.
  No additional customer creation, hosted reproduction or auth/config change was
  performed; another account requires separate owner authorization.
- EOB-P1-12: wishlist cards show the exact saved SKU beneath the product title;
  links, hearts and quantity/cart controls have distinct accessible names.
  This uses the existing compact response rather than adding per-card catalog
  reads or changing the API. Cart already shows variant name/SKU under EOB-P1-04.
  Checkout now carries that label, and confirmation displays the saved order SKU.
  Long identity text can wrap. Prices, quantities and exact-SKU commands retain
  their existing behavior.
- Focused frontend checks pass 95 tests across seven files: wishlist/cards/cart/
  checkout (73) plus mocked auth/API contracts (22). TypeScript/Vite build and
  diff checks pass; scoped lint has zero errors and two existing effect warnings.
  Existing Sass/build notices remain. No backend tests, schema change, setting,
  deployment or live browser acceptance. See the
  [investigation and verification record](../output/eob-p1-11-12-20261107/README.md).

### Empty-cart header delivery notice - 2026-11-07

- Navbar delivery terms now appear only when the shared cart item count is
  positive. Empty carts retain the brand message, including on mobile; cart
  changes update the notice through the existing store subscription.
- Existing header/delivery tests pass 18/18, TypeScript/Vite production build
  and diff checks pass. Scoped lint has zero errors and the existing search
  effect warning. No backend, delivery-rule or migration change.

### Backend clean-build formatting and promotion fixture - 2026-11-07

- Ran repository-wide Spotless formatting and explicitly set Java LF line
  endings in backend `.gitattributes`, keeping Windows and Linux checks aligned.
  The backend README documents formatting and clean-build commands.
- The zero-value online-order promotion test assumed an automatic free-delivery
  threshold. Under the approved optional-offer rule it instead owed INR 79.
  Its fixture now explicitly enables free delivery at INR 1,500, checks shipping
  is zero, and removes the temporary policy afterward. Existing rejection and
  order/stock/promotion-usage assertions remain. Production rules are unchanged.
- Focused verification passes all 13 promotion/invoice tests and Spotless.
  Final full clean build passes 706 tests in 90 suites, with zero failures,
  errors or skips; compilation, packaging, Spotless and diff checks pass.
  Verification uses a separate output directory to avoid concurrent clean-build
  interference. Temporary test services are removed after each completed run. See
  [verification](../output/gradle-format-build-20261107/README.md).

### EOB-P1-09 - consistent variant discount rounding - 2026-11-07

- Catalog cards and PDP now share a whole-percent discount helper that rounds
  down, matching the existing server merchandising rule. The selected Large
  variant at INR 200 against MRP 1,499 shows 86% off in both views. Integer-paise
  calculation preserves exact decimal boundaries; positive discounts below 1%
  retain price comparisons without a percentage badge. Explicit variant-choice
  guards, effective prices, MRP and cart/checkout calculations retain their rules.
- Baseline UI checks reproduce two PDP failures: the reported 87% claim and a
  0.5% discount advertised as 1%. Ten new parameterized component cases cover
  both views, fractional/exact decimal boundaries, sub-one-percent discounts
  and clearing selections. Final verification passes 72 tests in six files,
  TypeScript/Vite build and diff checks. Scoped lint has zero errors and the
  existing PDP effect warning; existing Sass/build notices remain.
- README, merchandising notes and CAT-015/016 document the display rule. This
  is frontend-only: no backend code/tests, migration, new setting or deployment.
  Live browser acceptance was not rerun. Refresh/rebuild the updated frontend.
  See [verification](../output/eob-p1-09-20261107/README.md).

### EOB-P1-07 - mobile cart horizontal reflow - 2026-11-07

- Reproduced the reported 385px document width at narrow phone widths in an
  isolated local Chrome/Chromium browser with actual storefront fonts. Later
  desktop row rules overrode earlier mobile columns, leaving product text almost
  zero width. Cart rows now use a thumbnail/detail grid with a separate wrapping
  quantity/price row on phones. Cart/summary tracks can shrink; names/SKUs and
  larger totals wrap. Tablet cart layout uses one column and a nonsticky summary.
- Removed the body-wide 320px minimum that exceeded the 305px content area of a
  320px viewport with a scrollbar. The footer newsletter input can also shrink,
  fixing the final 7px page overflow after the cart itself fit. Summary text,
  delivery meter and checkout button remain within their cards. Desktop row
  layout and quantity behavior are retained.
- Final browser verification passes 12 cases: normal/long-label carts at 320,
  360, 390, 400, 768 and 1280px with a 15px scrollbar gutter. Document widths equal
  available widths in every case (305/345/375px at the reported phone sizes).
  Cart bounds/content checks and quantity/checkout trial clicks pass; screenshots
  were visually reviewed. All API responses used synthetic read-only fixtures.
- Focused cart/delivery/checkout tests pass 36/36. Final TypeScript/Vite build and
  diff checks pass. Scoped lint has zero errors and the existing cart effect
  warning; existing Sass/build notices remain. No backend/schema/configuration
  change, live data mutation or deployment. Chrome extension was unavailable;
  the owner approved local automated Chromium verification. Temporary browser
  and local Vite services closed after each run. Frontend README and UX-006/007
  include the acceptance widths. See [verification](../output/eob-p1-07-20261107/README.md).

### EOB-P1-06 - recover from unknown storefront URLs - 2026-11-07

- Root route recovery now distinguishes router 404 responses from unexpected
  errors. Unknown storefront URLs show 404 / Page not found with Back to Home
  and Browse products links, replacing the reload-only loop. Unexpected failures
  retain Reload page and navigation with a safe generic explanation. Raw error
  messages/response bodies are not displayed or logged by this component.
- The recovery view uses existing Bootstrap/storefront styles and works without
  header/footer data requests. Router configuration, protected routes and the
  existing Admin unknown-child page retain their behavior. Eight regression
  cases cover direct/deep unknown URLs, both navigation links, revisiting the
  unknown path, genuine exceptions/503s and the Admin fallback. Seven failed
  against the old boundary; all eight pass with the fix.
- Final verification passes 62 tests across route recovery, Admin console,
  password recovery and category navigation. TypeScript/Vite production build,
  scoped lint (zero warnings/errors) and diff checks pass. Existing Sass/build
  notices remain. Frontend-only change; no backend tests, migration, new setting
  or deployment. Live browser/hosted acceptance was not performed. Refresh/rebuild
  the frontend to apply it. README, frontend architecture and UX-012 describe
  the behavior. See [verification](../output/eob-p1-06-20261107/README.md).

### EOB-P1-05 - consistent SKU quantity limits - 2026-11-07

- Owner confirmed the existing backend rule: 50 units per SKU across PDP, product
  cards and cart, limited by available stock. This supersedes the older ten-unit
  frontend picker limit. A shared frontend helper now bounds all three surfaces.
  PDP wording says up to 50 per variant in the cart, replacing the misleading
  per-order claim. Backend aggregate validation across repeated adds is unchanged.
- Cart typed input and plus controls now stop at 50 when stock exceeds 50;
  dropdown options use the same stock-limited maximum. Unavailable lines disable
  quantity controls while retaining removal. The reported stock15 case accepts
  11 from both PDP and cart, and the cart can be restored to 1.
- Final verification passes 80 tests across PDP, cards, cart, wishlist and checkout.
  TypeScript/Vite build, scoped lint and diff checks pass; lint retains two
  existing effect warnings and the build retains existing Sass notices. Baseline
  checks reproduce the cart cap mismatch and old PDP limit. A missing test-helper
  import and a remaining legacy ten-unit assertion were corrected during validation.
- Domain/API notes, the frontend README and CAT-017/CART-027 describe the confirmed
  rule. Frontend-only change: no backend code, migration, new setting or deployment.
  Backend tests and live browser acceptance were not rerun. Refresh/rebuild the
  frontend to apply it. See [verification](../output/eob-p1-05-20261107/README.md).

### EOB-P1-04 - identify chosen variants in the cart - 2026-11-07

- Cart response lines add `variantName` from the already batched SKU projection,
  alongside existing SKU and variant ID. Product names, independent quantities,
  prices and inventory rules retain their meanings. Cart page and drawer show
  the readable variant and SKU below each title; quantity/remove controls include
  the same identity in accessible labels. Missing variant names in older responses
  fall back to SKU. Drawer text wraps while preserving the price column.
- Five new frontend cases and a backend MVC response regression fail before the
  fix and pass afterward. Final verification passes 45 backend tests across cart
  and checkout and 32 frontend tests across cart, delivery offers and checkout.
  Scoped Spotless, `bootJar`, TypeScript/Vite build and diff checks pass. Scoped
  lint has zero errors and the existing cart state-in-effect warning; existing
  Sass/compiler notices remain. Disposable services were removed after both runs.
- API and application READMEs document the additive field and compatibility.
  No migration, new setting or deployment. Restart the matching backend and
  refresh the updated frontend. Live browser acceptance was not performed.
  See [verification](../output/eob-p1-04-20261107/README.md).

### EOB-P1-02 - price sorting matches displayed variant minimum - 2026-11-07

- Public catalog and collection price sorts now use the minimum effective variant
  price shown on an unselected card, rather than product base price. Null overrides
  inherit base price; selectable sold-out options remain part of the displayed
  minimum. Both directions use that minimum with ascending product ID for ties,
  in SQL before pagination. Existing available-SKU price filters and Admin
  base-price sorting retain their rules; choosing another variant does not reorder
  the page. API, merchandising and backend documentation describe the basis.
- All ten new PostgreSQL/MVC regressions failed against the original implementation
  and pass with the fix. Final verification passes 81 backend tests in five suites
  and 43 frontend category/card tests. Scoped Spotless, `bootJar` and diff checks
  pass. Both runs removed their owned disposable PostgreSQL/Redis resources.
  No migration, new configuration, production data change or deployment. Restart
  the updated backend to apply the fix. Live browser acceptance was not performed.
  See [verification](../output/eob-p1-02-20261107/README.md).

### Optional free delivery, disabled by default - 2026-11-07

- Owner-requested change replaces automatic threshold shipping with an explicit
  `freeShippingEnabled` opt-in. Fallback and older saved/request policy JSON
  without the flag default to false; a saved threshold alone grants no offer.
  Disabled policies may omit/null the threshold. Enabled policies require a
  validated nonnegative threshold. The configured delivery charge (fallback
  INR 79) applies to every positive subtotal while disabled; empty carts stay zero.
- Cart and checkout share the effective business policy. Admin hides the
  threshold field unless enabled. Navbar/footer, store features, product policy
  and both cart meters use the public policy, replacing inconsistent hardcoded
  offers. Drawer progress uses merchandise subtotal rather than grand total.
  Policy request sharing and unavailable-policy behavior are covered. Existing
  financial snapshots stay immutable; no migration or new environment setting.
- Final verification passes 107 backend tests in 17 suites and 63 frontend
  tests in six files. Scoped Spotless, backend `bootJar`, TypeScript/Vite build
  and scoped lint pass; lint retains three existing effect warnings and the
  frontend build retains existing Sass notices. Initial failures exposed strict
  JSON handling for an omitted primitive flag and two new test-fixture issues;
  corrected before the passing rerun. An initial frontend checkout timeout and
  cascading failure pass on rerun without checkout changes. Disposable backend
  service cleanup completed. No live provider changes or deployment. Rebuild/
  restart the matching backend and refresh the frontend to use this behavior.
  See [verification](../output/optional-delivery-20261107/README.md).

### Frontend captured-payment queue regression - 2026-11-07

- Reproduced the reported operations test failure: captured orders were missing
  from the current-page Awaiting shipment count. The Paid quick filter now uses
  the backend's `PAID_OR_CAPTURED` group; the dropdown offers Paid (all) and exact
  CAPTURED/PAID choices. Captured orders count alongside paid/COD orders in the
  existing unshipped states. Refunded payments and completed deliveries remain
  excluded. URL filtering, first-page reset and selected/pressed states are retained.
- The original regression passes with additional exact-filter selection and
  pressed-state assertions. Replaced its unsupported `getByRole` exact option
  with an anchored name matcher, resolving the TypeScript build error too.
- Focused workflow/CSV checks pass 43/43. Full frontend verification passes
  557/557 tests across 53 files with `--pool=forks`; production build and scoped
  Oxlint pass. An earlier full thread run was interrupted before results and is
  not counted. Existing Sass notices remain. No backend/schema/dependency change
  or deployment. See [verification](../output/test-failure-fix-20261107/frontend-paid-validation.md).

### Plain Gradle test isolation and operations failures - 2026-11-07

- Addressed the supplied 682-test/159-failure run: cached Spring contexts exhausted
  PostgreSQL connections and standalone Redis tests lacked isolated service settings.
  Plain `gradlew test` now owns disposable PostgreSQL 16/Redis 7 services, random
  loopback ports, sandbox configuration and failure/success cleanup. One test fork
  and a context cache of one bound datasource pools. The established QA runner
  keeps its own resource lifecycle; no dependency or schema change was added.
- Null quantities now return 400 at shipment/return/cancellation HTTP boundaries,
  with a controlled domain guard for internal callers. Corrected existing test
  expectations for 404 unknown return lines, empty carrier acknowledgements and
  opaque Redis cart identity after short mock-session ID rotation. Existing stock,
  financial, replay and no-write assertions remain. Four new validation cases pass.
- Implemented the existing paid-group queue contract in SQL: `PAID_OR_CAPTURED`
  matches captured and legacy paid orders before pagination; exact filters remain.
  The disposable database retains the established `ecommerce_qa_regression` name
  required by the deliberate connection-termination test, without weakening its guard.
- Full native Gradle regression completed 692 tests with 690 passing and two
  failures. After the final database-name and queue fixes, both affected suites
  pass 24/24, with zero errors/skips; scoped Spotless and `bootJar` pass. This is
  a full run plus a focused rerun, not a second full-suite pass. Original failed
  evidence is retained. Completed full and final focused runs leave zero owned
  Docker containers, volumes or networks. No production deployment or data change.
  See [verification](../output/test-failure-fix-20261107/README.md).

### EOB-P1-01 - available variant price filtering - 2026-11-07

- Read-only hosted verification reproduced `maxPrice=500` returning only
  Karpooradi Thailam while Daily Hydration Skincare Kit has available INR 500
  and INR 200 options. Product base-price predicates caused the omission.
- Catalog and collection price bounds now match one available SKU's effective
  override/base price, inclusively, before pagination. Both bounds apply to the
  same SKU; products are counted once and all variant options remain in responses.
  Unfiltered catalog sold-out visibility and base-price sorting are retained.
- All 81 catalog integration checks pass, including 13 new price-filter checks.
  Scoped Spotless and `bootJar` pass. The broader six-suite run passes 115/118:
  three operations checks fail for null/foreign return lines and a missing
  shipment status response. These are separate from the catalog filter change.
  An existing long-to-int test compilation error was corrected to permit testing.
- Disposable QA PostgreSQL/Redis resources were removed. No migration, new
  configuration, production data mutation or deployment was performed. API,
  collection and backend documentation now specify the filtering basis.
  See [verification details](../eyeonbay-qa/automation/artifacts/eob-p1-01-20261107.md).

### Catalog/admin atomic mutation coverage - 2026-11-06

- Seven new committed MVC/PostgreSQL tests verify catalog rollback, exact field
  boundaries, variant ownership/collection limits, configured attributes, existing
  stock/ledger conservation, omitted-SKU retention and version semantics. Focused
  verification passes 7/7 with owned cleanup; a new editor network-failure/delayed
  retry passes with 17/17 catalog component tests. Fresh full regression passes
  656/656 Java and 556/556 React, zero failures/errors/skips, with cleanup. The
  [consolidated review](../qa/automation/artifacts/ecommerce-review-20261106110556-a5a18367/REPORT.md) passes all 584 groups using
  retained API/browser/lifecycle and November 2 hosted evidence.
- AUTO-DEF-023 fixes valid 255-character product names producing overlong derived
  slugs. The readable prefix now reserves space for the existing identity suffix;
  names and existing rows remain intact. No schema/provider/deployment change.
- Thirty-five exact mappings bring coverage to 442 partial cases and 104 unmapped,
  with 3 unmapped P0 IDs. Seven backend and one frontend test are new; 27 mappings
  review existing bodies. The source has 584 assertion groups; full manual/provider/
  human acceptance is not inferred. See [validation](../qa/automation/VALIDATION.md).


### Fresh P0 commerce journeys - 2026-11-06

- Added three coherent MVC/PostgreSQL journeys for E2E-003/005/008/012: actual
  draft creation/publication and last-unit dispatch; captured payment with lost
  shipping-create response and lookup-only recovery; delivered prepaid return,
  reverse creation, physical receipt, explicit restock and signed refund replay.
- Focused disposable verification passes 3/3 and fresh full backend passes 649/649,
  zero failures/errors/skips, with cleanup. The [consolidated review](../qa/automation/artifacts/ecommerce-review-20261106103603-6a341c85/REPORT.md)
  passes all 549 groups using retained React/API/browser/lifecycle and November 2
  hosted evidence. Signed inventory movement sums,
  immutable commercial snapshots, one remote create/refund and once-only restock
  are asserted. No new application behavior, schema or provider activation.
- Mappings now cover 413 cases partially with 133 unmapped and three unmapped P0
  IDs (PAY-001/API-013/E2E-001). Browser/staff-login, actual provider HTTP transport,
  measured worker deadlines and human/provider acceptance are separate.
  Next prioritize catalog/administration, shipping/returns and full assertion gaps.
  See [validation](../qa/automation/VALIDATION.md) for execution dates and failures.


### Recovery, privacy and regression milestone - 2026-11-06

- Fresh Java 646/646, React 555/555 and API 171/171 pass with owned cleanup.
  Fresh Chromium 32/32, production frontend build, scoped lint and 55 runner
  self-tests also pass. The [consolidated evidence review](../qa/automation/artifacts/ecommerce-review-20261106100715-823a5748/REPORT.md)
  passes all 546 assertion groups across selected completed sources; hosted smoke
  is retained from November 2 and does not establish deployment of local fixes.
- Four actual process/peer-instance drills pass: same-cookie restart, concurrent
  Redis cart updates, expiry-worker interruption/controlled lease advance and
  cancellation/dispatch/inspected-COD-return ledger conservation across restart.
  The real 300-second lease is preserved; advancing its disposable timestamp is
  not a five-minute wall-clock recovery measurement or refund-worker acceptance.
- AUTO-DEF-021 fixes guarded logout navigation. AUTO-DEF-022 suppresses JDBC row
  details in two Hibernate loggers and retains a validated SQLState diagnostic
  through the conflict handler. Real HTTP conflict verification and Java regression
  pass. No migration, provider activation or deployment was performed.
- Reviewed mappings cover 409 manual cases partially, with 137 unmapped and seven
  unmapped P0 IDs. All 380 regression selectors match passing evidence; original
  manual statuses and separate human/provider/operational acceptance are unchanged.
  Next implement coherent P0 publish/sell/dispatch, last-unit dispatch, captured
  payment/shipping recovery and delivered prepaid return/refund journeys. These
  local engineering tasks are not classified as external acceptance blockers.
  See [current validation](../qa/automation/VALIDATION.md) for exact dates, failures,
  synthetic-provider limits and release gates.


### Critical commerce/session controls and reliability automation - 2026-11-04

- The owner authorized continuous local automation/stability milestones without
  routine batch approval. Exact manual outcomes, partial mappings and separate
  human/provider/operational acceptance remain distinct.
- Fixed fractional/null promotion preview validation; hidden draft/archived product
  purchase and public-read bypasses; concurrent native/Redis cart updates; custom
  controller login bypassing the two-session limit; cross-customer/product review
  drafts and delayed commands; coupon anonymous authentication entry points; missing
  Redis HTTP-session activation; and a confirmed coupon-create read overwriting the
  next draft. Redis failures return a generic503 without native-session fallback.
- Redis sessions explicitly use the existing versioned namespace and SESSION
  cookie. Previously issued JSESSIONID cookies require sign-in after rollout.
  Cart keys remain advisory and expire with session activity; durable stock/orders
  stay in PostgreSQL. The two-session registry remains local to one instance, so
  distributed enforcement is still a gap. No migration or provider activation.
- Fresh sequential regression passed646/646 Java and554/554 React tests, with zero
  failures/errors/skips and successful owned PostgreSQL16/Redis cleanup. Actual
  Redis serialization/key expiry and pre-commit PostgreSQL connection termination
  now have passing regression evidence. Earlier application and fixture failures
  remain preserved; see [validation](../qa/automation/VALIDATION.md) and the
  [defect observations](../qa/automation/artifacts/critical-controls-20261104-observations.md).
- Expanded real HTTP/browser checks and a separate-target binary-media backup
  restore drill are still under verification. Source planning maps359/546 cases
  partially with187 unmapped; this is not a final consolidated pass. Remaining
  work includes multi-worker/restart drills, coherent shipping/return/role journeys,
  remaining functional assertions and real-provider/business release gates.

### P0 GST and administration assertions - 2026-11-04

- Added 18 backend integration tests and 31 reviewed method mappings for all
  14 previously unmapped P0 GST IDs and 14 P0 administration IDs. Specific
  assertions cover dates/concurrency/arithmetic/approval, role/CSRF no-effects,
  catalog stale/publication guards, policy bounds and audit privacy/filtering.
  Existing deletion, hierarchy, identity and strict tax-gate methods were reviewed.
- The fresh disposable PostgreSQL16/Redis suite passed 601/601 with zero failures,
  errors or skips and successful cleanup. The first 596/601 execution is retained:
  five new-test failures were corrected for a required audit fixture field,
  JPA-to-JDBC flush visibility and V32's seeded policy approval. No application
  code, migration, provider configuration or deployment changed in this batch.
- The [current evidence review](../qa/automation/artifacts/ecommerce-review-20261104085350-fdcf091e/REPORT.md)
  passes 369 assertion groups and 275/546 partial case subsets, leaving 271
  unmapped. Separate 545 React/165 local API-browser/17 hosted executions are
  retained with their original dates; those layers were not rerun for this batch.
  All original manual statuses remain Not Run and external acceptance is empty.
- Clarified the explicit category/rate/current-policy approval workflow. V32
  SYSTEM/fallback approvals can satisfy runtime checks and need provenance review;
  they are not actual finance acceptance. The provisional SGST-remainder wording
  differs from TaxEngine/TAX-008's CGST odd-paise behavior. Neither calculation nor
  historical snapshots changed; the release checklist records business resolution.
- Next: remaining P0 authentication, cart, promotions and complete E2E journeys,
  plus the explicit browser/normal-profile-checkout and expected-outcome gaps in
  [QA validation](../qa/automation/VALIDATION.md) and
  [assertion gaps](../qa/automation/ASSERTION-GAPS.md). Earlier entries are historical.

### P0 return and inventory assertions - 2026-11-04

- AUTO-DEF-012: inventory adjustment JSON now validates bounded whole quantities
  before exact integer conversion. Fractional delta/stock can no longer silently
  truncate. Accepted whole-number commands retain their saved legacy Integer
  fingerprint; absolute targets preserve reservations and require current revision.
  No migration/provider setting changed and no deployment occurred.
- Added 15 tests and strengthened three existing return tests: transactional
  stock/audit rollback, idempotency/key/revision/bounds/concurrent adjustments,
  role/CSRF/variant denial, inspection replay and frozen pending-refund controls.
  Reviewed existing allocation, request-race, deletion and paise tests separately.
- The fresh disposable backend suite passed 583/583 with zero failures/errors/
  skips and successful PostgreSQL16/Redis cleanup. Before-fix standalone evidence
  retains one failed/one passed test; the first full run retains its 582/583 result
  caused by a missing required cancellation body in the new foreign-owner fixture.
  The corrected valid-body request preserves 404 and exact no-write assertions.
- The [current evidence review](../qa/automation/artifacts/ecommerce-review-20261104031537-394a49c5/REPORT.md)
  passes 338 assertion groups and 247/546 partial case subsets, leaving 299 unmapped.
  All 11 previously unmapped P0 returns and 10 P0 inventory IDs now have assertion
  mappings. Separate 545 React/165 API-browser/17 hosted executions are retained;
  they were not rerun for this backend-only correction. Human/provider/operational
  acceptance and original manual execution statuses remain unchanged.
- Process restart/replay, full browser/admin journeys and provider acceptance
  remain separate. A new support object reads the durable command from PostgreSQL;
  it does not simulate an application restart. Next: remaining unmapped P0 GST
  administration and general administration, plus complete expected-outcome review.
  See [QA validation](../qa/automation/VALIDATION.md) and
  [assertion gaps](../qa/automation/ASSERTION-GAPS.md) for exact scope.

### Closed-tab and payment-state recovery - 2026-11-04

- AUTO-DEF-011: checkout restoration now routes captured, expired, review-state
  and authorized orders to their current details and clears saved retry keys.
  Pay actions re-read the owned order before SDK load and check reference,
  currency and amount. Failed reads do not open payment; backend state checks
  still arbitrate races after the browser read. No Java/API/migration changed.
- Seven new component regressions failed before correction and passed afterward.
  The full React suite passed 545/545 on November 3; the November 4 disposable run
  passed 165/165 API/browser checks (143 API, 22 Chromium), including all five new
  recovery journeys on their first complete execution. Owned process and
  PostgreSQL16/Redis cleanup passed. Production build/type checks passed.
- Browser evidence covers same-tab online refresh, actual closed-tab/re-login/
  history recovery after signed sandbox capture, pre-payment state recheck,
  scheduler-driven expiry and another-customer replacement tab. Original money,
  reservation, movement and commercial snapshots remain explicit assertions.
- The [current review](../qa/automation/artifacts/ecommerce-review-20261104025003-f5525f0d/REPORT.md)
  passes 317 assertion groups. It combines this batch's 545 React/165 local checks
  with retained 568 Java/17 hosted executions. Coverage stays 226/546 partial and
  320 unmapped: this batch strengthens existing IDs. Human/provider/operational
  acceptance remains unrecorded; the adapter/signed webhook do not establish
  real Razorpay success/charges or HTTP-client transport. No deployment occurred.
- Next: unmapped P0 returns and inventory administration. Remaining provider
  acceptance and pending-payment history-resume gaps are explicit in
  [QA validation](../qa/automation/VALIDATION.md) and
  [assertion gaps](../qa/automation/ASSERTION-GAPS.md). Earlier entries retain
  their execution-time counts.

### Notification deduplication verification - 2026-11-03

- Added three PostgreSQL/MockMvc tests for concurrent checkout retries,
  ignored-response replay during delivery and immutable placement payload after
  capture. Assertions retain one order/event/reservation, the original delivery
  claim/lease, and no requeue after publication. Captured checkout rejects 409;
  the authenticated owned-order read reports the paid state.
- Strengthened disable/re-enable without backfill and malformed/healthy event
  isolation. Twenty reviewed method selectors add partial assertion mappings
  for all ten notification cases and strengthen checkout retry evidence.
- The fresh disposable PostgreSQL16/Redis suite passed 568/568 tests with zero
  failures/errors/skips and successful cleanup. The first run's two new-test
  expectation failures remain preserved; timestamp precision and paid-checkout
  expectations were corrected without changing application behavior.
- The [current evidence review](../qa/automation/artifacts/ecommerce-review-20261103150519-36a02191/REPORT.md)
  passes 305 assertion groups and 226/546 partial case subsets, leaving 320
  unmapped. Separate prior 538 React, 160 local API/browser and 17 hosted tests
  supply retained evidence. No complete manual case or human/provider/
  operational acceptance is claimed. No production code, schema or deployment
  changed. SMTP remains at least once; tests use controlled mail transport.
- Next: actual online/closed-tab recovery, followed by remaining P0 returns and
  inventory work. Details and separate browser/SMTP/crash acceptance gaps are
  in [QA validation](../qa/automation/VALIDATION.md) and
  [assertion gaps](../qa/automation/ASSERTION-GAPS.md). Historical entries below
  retain their execution-time counts.

### Checkout capture/expiry concurrency verification - 2026-11-03

- Added deterministic PostgreSQL transaction tests for capture-first and
  expiry-first outcomes, with observed database lock blocking before commit.
  Timely capture retains paid stock; late capture stays in order review without
  consuming released stock. Replay, next-sweep and immutable-snapshot assertions
  pass; captured-payment/pending-order inconsistency retains its safe issue.
- The complete disposable backend suite passed 565 tests with zero
  failures/errors/skips and successful cleanup. No application defect surfaced;
  no production code, migration, provider configuration or deployment changed.
- The [current evidence review](../qa/automation/artifacts/ecommerce-review-20261103143118-6fcdfbaf/REPORT.md)
  passes 285 assertion groups and partially maps 216/546 cases, leaving 330
  unmapped. All 31 checkout IDs now have assertion mappings, not complete
  manual-case passes. The review retains the separate 538 React, 160 local
  API/browser and 17 hosted executions; these layers were not rerun for this
  test-only change. HTTP/provider/browser acceptance remains separate.
- Details, exact source executions and remaining checkout clauses are in
  [QA validation](../qa/automation/VALIDATION.md) and
  [assertion gaps](../qa/automation/ASSERTION-GAPS.md). Historical entries below
  retain their counts at the time of execution.

### Discounted shipping correction - 2026-11-03

- Fixed double discounting in dashboard planning and provider subtotal mapping.
  Shared validation reconstructs gross goods from original net tax/discount
  shares and retains compatible legacy gross snapshots. 118 -10 +79 maps to 187;
  no customer, tax, payment or historical allocation snapshot is rewritten.
- A real coupon-checkout/loopback-client regression and discounted cancellation
  regression verify exact intended charges. Three corrupted fixtures must hold
  before shipment/provider intent. Incompatible historical odd-paise unit-price
  allocations remain held; no implicit repricing or entitlement repair is added.
- All 563 backend tests passed on disposable PostgreSQL16/Redis with zero
  failures/errors/skips and scoped cleanup passing. This includes the 56 focused
  shipping tests previously passed separately on a temporary PostgreSQL13 cluster.
  Docker startup was restored by the owner. QA runner self-tests passed 46;
  syntax, scoped formatting and diff checks passed.
- The [current evidence review](../qa/automation/artifacts/ecommerce-review-20261103085415-61051306/REPORT.md)
  passes all 260 assertion groups (92 local, 157 regression, 11 hosted). It combines
  the fresh backend run with prior 534 React, 144 local API/browser and 17 hosted
  executions. Coverage remains 196 partial cases/350 unmapped, with no full
  manual-case pass inferred. Earlier failed fixture and completed baseline
  evidence remain preserved in [validation results](../qa/automation/VALIDATION.md).
- Existing held work requires normal audited retry after running the updated
  backend. Existing immutable provider intents are retained. No migration,
  provider configuration change or deployment is included; external acceptance
  remains separate.

### Combined local and hosted QA - 2026-11-03

- Added a combined automation command and planning command under `qa/automation`.
  Local Java/React regressions and disposable HTTP/database/browser tests retain
  separate results from the read-only hosted Render smoke checks. Child reports
  are scoped to the combined run; missing/failed evidence cannot become a pass.
- Added local registration/security/profile/boundary/payment checks and reviewed
  exact Java method/React title and hosted assertion mappings. The inventory now
  has 252 assertion groups: 92 local, 149 regression and 11 hosted. These partially
  map 196 manual cases of 546; 350 remain unmapped, down from 450. Catalog sorting
  now maps a real sort/tie-breaking assertion rather than pagination validation. Full manual
  expectations, steps, verification and a per-module P0 backlog are preserved.
  No complete manual-case pass or completion of the whole suite is claimed.
- Verification across distinct completed runs: 555 Java, 534 React and 144 local
  API/browser checks passed, with no failures/skips in those executions.
  The final partial-refund edge-case regression passed; scoped cleanup also passed.
  Runner self-tests passed 46. Current API/browser outcomes and raw source links
  are recorded in [validation results](../qa/automation/VALIDATION.md). Earlier
  application failures and fixture/expectation failures remain preserved.
  Windows cleanup now stops owned process trees before removing disposable
  Docker resources, with a separate QA-process-cleanup stage.
  Two interrupted runs remain Blocked with recovered scoped cleanup passing.
  Mapping inventory is not execution evidence or completion of the original 96
  partial cases; [assertion gaps](../qa/automation/ASSERTION-GAPS.md) remain explicit.
- The latest hosted execution passed all 17 public read-only smoke checks.
  Earlier category-timeout/home503 failures remain in their original reports.
  This does not establish deployment of the local source fixes or provider acceptance.
- Fixed inventory expiry stranding sibling reservations (AUTO-DEF-001): release
  all active lines atomically after rechecking expiry; captured money retains
  stock for review. Fixed duplicate-registration races returning 401
  (AUTO-DEF-002) by flushing the user insert before authentication. Processed
  webhook IDs reused with changed signed content now durably record
  EVENT_ID_PAYLOAD_MISMATCH while retaining the original hash and payment evidence.
  Fixed a fourth defect: fractional cart JSON quantities were truncated to an
  integer, so PATCH 0.5 removed a line. Request DTOs now validate decimal quantities
  as whole numbers before exact integer conversion; fractions return 400 without
  changing the cart. Existing add 1–50 and update 0–50 limits are unchanged.
  No deployed historical-data repair, deployment or provider setting change was made.
- Fixed a fifth defect: multiple captured provider payment IDs now produce durable
  MULTIPLE_CAPTURED_PROVIDER_PAYMENTS review rather than silently selecting a charge.
  Competing callbacks serialize; both captured callback references remain recorded,
  balances/snapshots are preserved and retries cannot clear review. New ambiguous
  refunds conflict; an existing intent can recover against its saved charge/key
  without losing the warning. Reconciliation also flags unreported extra captures.
- Reviewed P0 commerce coverage includes payment/refund recovery and balance
  conservation, shipping leases/unknown outcomes/cancellation/tracking, and order
  cancellation/COD finance roles and evidence. Remaining unmapped P0 counts in
  those groups are 1, 0 and 0. Complete manual expectations still need review.
- New contract coverage includes credential/phone boundaries with durable security
  and profile evidence, missing/foreign CSRF tokens, logout cookie revocation,
  catalog sorting/pagination, variant repricing and actual stale quote rejection.
  A local browser failure/retry assertion supplies CART-025 recovery evidence;
  hosted empty-cart success alone is not treated as recovery coverage.
- Independent human/provider/operational acceptance records require reviewer,
  environment, scope, timestamp and validated, hashed evidence files. The register
  is empty; none of these acceptance results is claimed. A separate evidence-review
  command can combine explicitly selected completed runs while preserving failed
  source stages and identifying each execution. The manual execution CSV is unchanged.
- Evidence, initial harness corrections, coverage limits and remaining batches
  are in [QA validation](../qa/automation/VALIDATION.md) and the
  [automation expansion roadmap](../qa/automation/AUTOMATION-ROADMAP.md).

- Shipping/cancellation expansion adds specific partial mappings for all six remaining
  shipping/order P0 IDs: handover prerequisites, private bounded document transport,
  discounted commercial safe hold, reverse recovery/lease ownership, invalid
  cancellation and remainder replanning. Document MIME lookalikes and immediate
  transport failures were reproduced and fixed. The fresh 555-test backend run
  passed with zero failures/errors/skips and scoped cleanup passing. Other layers
  retain their separate prior completed evidence. Discounted dashboard booking
  remains held for commercial review and is still a release gap; no provider
  acceptance, deployment or full manual-case pass is inferred.

### B2C invoices and reviewed credit notes - 2026-10-31

- Added invoice preview and final packing issuance, authenticated customer/staff
  PDF downloads, immutable PostgreSQL snapshot/PDF/hash archives, Indian
  financial-year numbering and duplicate/concurrent issuance protection (V49).
  Documents use the supplied Eye on Bay artwork and an embedded OFL font.
- Added separate customer SMTP attachment delivery with durable transactional
  outbox claims, bounded retries, failure visibility and audited staff resend.
  Provider acceptance is not proof of inbox delivery. No live email was sent.
- Added Admin-reviewed source-linked cancellation/accepted-return credit notes,
  preserving original unit tax/price/delivery shares and independent refunds.
  New adjustments save unit offsets; ambiguous legacy sources fail closed.
  Customer credit-note downloads are supported; automatic credit-note email and
  GST return adjustment/reporting are outside this initial implementation.
- Enabled fulfillment requires the invoice before carrier handover and reviewed
  cancellation credits when issued quantities change. Later carrier scans do
  not create or backdate invoices. Operators must enforce the physical packing
  check in the Shiprocket dashboard workflow.
- React order confirmation/tracking and Admin order details expose availability,
  download, preview, issuance, email status/resend and reviewed credit notes.
  Billing defaults to saved delivery address; this version supports one regular
  GST seller and one final invoice per order, without B2B/export/composition or
  separate billing-address entry.
- Issuance defaults off (`INVOICE_ENABLED=false`, tax scheme `UNCONFIRMED`);
  invoice email defaults off separately. Real legal identity/GSTIN, approved
  samples/HSN/tax/shipping treatment, series opening, regulatory applicability,
  retention and provider/packing acceptance remain release gates. No deployment
  or live account/provider configuration was changed.
- Verification: **42 invoice tests across eight suites passed**, covering PDF
  output, saved amounts, zero-value COD, synthetic-HSN rejection, authorization,
  concurrency, immutable documents, adjustment ordinals, dispatch protections,
  MIME attachments, worker leases/retries and resends. **111 existing backend
  regression tests** passed for checkout, shipping/tracking, cancellation/COD,
  admin notification and migration upgrade. The initial broad run exposed four
  resend-fixture serial collisions with committed concurrency fixtures; the
  fixture now allocates a separate test-year series and the final invoice rerun
  passed with zero failures/errors. Scoped Spotless and `bootJar` passed.
- Frontend verification passed **106 distinct tests across eight suites** and
  the TypeScript/Vite production build. Scoped lint has zero errors and three
  async-effect warnings; existing Sass notices remain. Browser UI acceptance
  remains separate. The generated A4 sample was rendered and visually inspected;
  the delivered example is conspicuously marked SAMPLE NOT A TAX INVOICE.
  Tests used disposable local PostgreSQL databases and mocked email/provider
  effects; the databases were removed after verification.
- Setup, API roles, storage/retry behavior and operational limitations are in
  [Invoicing](INVOICING.md).

### Hosted recovery email diagnosis and safe delivery logs - 2026-10-31

- The owner reported an accepted forgot-password request without receiving email
  on the hosted Render storefront, confirmed a Free Java backend and a customer
  account, and supplied a configuration using SMTP port 587. Render documents
  that Free services block this port. Brevo documents alternate port 2525.
  The proposed deployment fix is `SMTP_PORT=2525` with existing required STARTTLS
  on the Java backend's Render environment, followed by save/redeploy. Hosted
  delivery remains unverified until the owner applies/tests that configuration.
  No provider, database, account or deployment settings were changed here.
- Read-only public checks confirmed the hosted forgot-password page and proxied
  auth/CSRF route return 200. No reset was submitted and no live mail was sent.
  Generic success means request acceptance; existing unknown/inactive/staff-only
  eligibility rules and the three-per-mailbox/30-minute suppression still apply.
- Recovery failure logs now include fixed stage/reason categories for connection
  timeout/failure, authentication, invalid email, provider rejection, database,
  send, queue and unknown failures. Existing delivery counters remain compatible;
  new bounded failure and aggregate skipped-outcome counters distinguish failure
  stages without provider exception text, addresses, credentials or reset links.
  Public responses and token lifecycle are unchanged. Backend README and
  [recovery troubleshooting](PASSWORD-RECOVERY.md#accepted-request-but-no-email)
  document the hosted settings and operational diagnosis.
- Verification passed **44 tests across six suites**: failure classifier (8),
  recovery integration/privacy (13), recovery configuration (5), account (9),
  security failures (8) and migration upgrade (1), with zero failures/errors/skips.
  Scoped formatting/check, compilation and `bootJar` passed. An initial compile
  exposed runtime-only mail-provider types in the classifier; using standard
  Jakarta/Spring exception types fixed compilation without adding dependencies.
  The disposable local database was removed after the run; mail was mocked and
  other providers disabled. No frontend, schema or dependency change was needed.

### Customer forgot-password and email recovery - 2026-10-31

- The customer sign-in dialog now exposes **Forgot password?**. Public
  `/forgot-password` and `/reset-password` pages cover generic request success,
  resend, validation, pending/error/retry, password confirmation, invalid links
  and successful return to sign-in. They reuse the storefront auth styling and
  shared CSRF client. Fragment tokens remain in component memory and are removed
  from the URL; replacement links clear the prior form, and successful recovery
  clears local authentication even after navigation away.
- Public CSRF-protected recovery APIs use active customer accounts, trusted reset
  URLs, bounded asynchronous SMTP, shared PostgreSQL abuse limits, cryptographic
  single-use 30-minute tokens stored only as hashes, row locking and
  `auth_version` session revocation. Snapshot checks prevent queued requests from
  issuing a usable link after another password/version change. Forward-only
  `V48` adds bounded throttle slots and at most one token per customer. Ordinary
  authenticated password changes also remove outstanding recovery credentials.
- Existing Brevo-compatible `SMTP_*` settings and the Admin sender are reused.
  Recovery defaults to disabled; set `PASSWORD_RESET_ENABLED=true` and the
  trusted `PASSWORD_RESET_URL`, optionally `PASSWORD_RESET_EMAIL_FROM`, in the
  backend environment. The workspace launcher reads
  `java-ecommerce-app_latest.env`. Restart the backend for V48/configuration and
  refresh the frontend. Live configuration and delivery were not changed or
  exercised.
- Recovery email is explicitly replaceable and non-durable: queue overload,
  restart or SMTP failure can require another request. Fixed failure metrics/log
  codes omit secrets and personal data. Commercial order-notification outbox
  behavior remains intact. The architecture decision, API/security/database
  notes, both READMEs and [recovery setup/contracts](PASSWORD-RECOVERY.md)
  document the behavior and delivery/proxy limitations.
- Frontend verification passed **66 tests across four suites**; the final
  recovery-form refactor passed all **22 recovery tests** again. Scoped auth/API
  lint has zero errors; the router retains existing Fast Refresh warnings. The
  TypeScript/Vite production build passed with existing Sass notices.
- Backend verification passed **36 tests across five suites**: recovery API,
  concurrency and failure scenarios (13), configuration/SMTP sender (5), existing
  customer account (9), security failures (8) and migration upgrade (1), with zero
  failures/errors/skips. Initial verification exposed two rate-limit failures
  caused by modifying Spring's read-only exception headers; returning explicit
  response headers fixed both, and the final run passed all cases without
  weakening assertions. Scoped Spotless, compilation and `bootJar` passed using
  isolated output/cache and a temporary local PostgreSQL database removed after
  verification. Application data and live provider settings were untouched.
- Browser visual acceptance and live Brevo delivery remain unverified because
  no browser is connected and automated tests use mocked mail delivery.

### Admin orders scheduled for pickup today - 2026-10-30

- `/admin/orders` adds **Shiprocket pickup today**, combined with search,
  order/payment states and placed-date filters. The selection persists as
  `pickupToday=true`, changing it resets pagination, and Reset filters clears it.
  Shipping summaries and the page CSV include the saved scheduled pickup date.
- The additive operations query selects pending pickups for today's date in
  `Asia/Kolkata` before SQL pagination. Active bookings on prepared shipments
  qualify; cancelled/completed shipments, cancelled/delivered orders and unknown
  dates do not. Historical shipping references remain visible without duplicating
  orders. Existing authorization remains in force.
- V47 adds nullable booking schedule dates/observation times, minimal tracking
  inbox evidence and an index. Verified explicit provider dates are captured from
  assisted responses, dashboard reads and authenticated callbacks; generated
  timestamps never substitute for a scheduled date. Stale callbacks and remote
  reads cannot overwrite newer observations. Schedule metadata cannot dispatch
  stock. Existing records await explicit provider evidence rather than a guessed
  historical backfill.
- Frontend verification passed **42 tests across two suites** covering operations
  workflows and page CSV, plus the TypeScript/Vite production build. Scoped lint
  has zero errors and three existing dashboard React warnings. The first sandbox
  test run failed to start one worker; the serial fork rerun passed outside the
  sandbox. Existing Sass notices remain. Browser visual verification was
  unavailable because no connected browser exists.
- Backend verification passed **67 distinct cases across six suites**. The initial
  complete run passed 58 tests for order filtering, Shiprocket HTTP/date parsing,
  tracking, provider workflows and migration upgrade. After the final worker
  observation fence, the affected provider workflow suite passed all 32 cases,
  including nine added response/recovery race and explicit/omitted-date checks,
  with zero failures/errors/skips. Scoped formatting/check, main/test compilation
  and `bootJar` passed. A full rerun was interrupted under host memory pressure;
  the final focused run used a bounded heap and one cached Spring context.
  Temporary databases from both completed and interrupted runs were removed.
  External providers/email stayed disabled outside deterministic test mocks.
- Both READMEs and Admin/shipping documentation describe the contract. Rebuild
  and restart the matching backend to apply V47, then refresh the frontend.
  No new environment settings or production deployment are required.

### Configurable homepage testimonials - 2026-10-30

- **Admin > Storefront > Homepage** now manages up to 40 ordered customer testimonials alongside existing product selections. Each story supports customer name, details/location, whole-number 1–5 rating, an optional Verified Buyer badge, comment, purchased item and an uploaded or linked avatar. Add/remove/up/down controls, field validation, upload progress/cancellation, unsaved-change warnings, preview and explicit save use the existing homepage workflow. Staff attest to the badge; editorial stories do not affect product review ratings.
- Public/configuration/preview responses add `testimonials`; supplied save/preview lists are validated as complete replacements, while omitted/null lists preserve saved stories for existing clients. Product selections and testimonials share optimistic version checking, transactional persistence and privileged audit. Stale saves cannot partially replace content. Unsaved previews publish no configuration or image references. Existing authorization, CSRF and no-store behavior remains in force.
- Forward-only **V46** adds ordered testimonial records and carries the four existing storefront cards into editable data without changing saved Featured/Special choices or their version. Existing validated database/S3 uploads are reused. Database avatars become public only through saved testimonial or existing active-product references. Safe same-origin and HTTP/HTTPS references are supported; broken/missing avatars show initials.
- The storefront uses the same homepage request and retains the responsive testimonial carousel styling. Individual ratings control filled stars, the Verified Buyer flag controls its tag, empty lists hide the section, and list changes cannot leave the viewport beyond the last slide. Keyboard focus and hover pause rotation; long text wraps and failed images fall back to initials. The editor reuses this component for preview. An older backend shows an editing-unavailable notice while product saves remain compatible.
- Final backend verification passed **37 PostgreSQL integration tests across four suites**: testimonials (9), existing homepage/collections (22), database media (5) and upgrade preservation (1), with zero failures/errors/skips. Scoped formatting/check, main/test compilation and `bootJar` passed for the final source. Tests used an isolated local database removed afterward, with external providers/email disabled; a read-only check confirmed no testimonial test databases remain.
- Verification passed **65 frontend tests across six suites**: storefront testimonials/homepage/catalog navigation (23), homepage administration (17), avatar uploads (6) and URL/field validation (19). The TypeScript/Vite production build passed. The default thread runner stalled and a first Admin run hit four five-second timeouts while typing long text; the documented fork runner and direct field-change simulation completed all checks without increasing timeouts or weakening assertions. Scoped lint has zero errors and four existing effect warnings. Existing Sass notices remain. Browser discovery found no available connection, so visual acceptance remains unverified. Read-only diff checks found no whitespace errors in either application.
- Both application READMEs and [Homepage merchandising](HOMEPAGE-MERCHANDISING.md) describe contracts and usage. Rebuild/restart the matching backend to apply V46, then refresh the frontend. No new environment settings, application-data migration execution or production deployment was performed during implementation.

### Complete Featured, Bestseller and Special collections - 2026-10-26

- Homepage sections retain their four-product previews and now provide mobile-visible **View all** links to `/collections/featured`, `/collections/bestsellers` and `/collections/special`. Each dedicated page uses the existing category layout with grid/list views, price filters, sorting, page sizes and pagination. Collections also appear in the shopping-category menu and category sidebar; Offers and footer Specials open Special Products. All Products and real category routes remain available separately.
- Additive public `GET /api/v1/catalog/collections/{collection}` returns the existing catalog page DTO with SQL-side search, price filtering, sorting, totals and bounded pagination. Featured/Special include all eligible saved choices in staff order; Bestsellers uses the same shared 90-day ranking SQL as the homepage and includes qualifying products beyond four. Current publication, deletion, variant stock and special discount rules apply before pagination. Unknown collections return 404, invalid pagination/prices return 400, and responses use `Cache-Control: no-store`.
- Frontend collection navigation clears previous products and ignores stale listing responses. Tests cover collection identity, active navigation, filter/page persistence and reset, unavailable/empty/loading/retry states, API serialization and switching back to real categories or All Products.
- Verification passed **114 distinct frontend tests across 12 suites**, the TypeScript/Vite production build and scoped lint with zero errors. One Admin catalog measurement test hit its five-second timeout during the parallel regression run; all 16 tests in that suite passed on an isolated rerun without code or timeout changes. Existing route Fast Refresh and Sass notices remain. Browser discovery found no available connection, so visual acceptance remains unverified.
- Backend verification passed **32 PostgreSQL integration tests in two suites** (homepage/collections 22, variant/catalog projection 10), with zero failures/errors/skips. Scoped Spotless, main/test compilation and `bootJar` passed. The isolated local database was removed after verification; external providers/email were disabled. No additional migration or environment setting is needed. Rebuild/restart the matching backend and refresh the frontend to use the new collection endpoint.

### Review status refresh after moderation - 2026-10-26

- The open Reviews panel now reloads public reviews, the product rating/count and the customer's review status when the browser window regains focus or its tab becomes visible. A Refresh reviews button supports an explicit check. Unsaved rating/title/body edits survive background checks, failed status checks retain the composer with retry, and older reads cannot overwrite a completed save/removal.
- Read-only checks of the reported monitor product confirmed the backend and Vite proxy both return one approved review and a 5.0 rating, with HTTP caching disabled. Pending/hidden reviews remain excluded under the existing moderation policy. No API, schema or backend changes are required.
- Verification passed **38 tests across four frontend suites**: customer reviews (12), product detail (22), description/tabs (2) and moderation (2). Coverage includes external approval/hiding, visible-tab/focus refresh, draft preservation, request races and header/tab count updates. TypeScript/Vite production build passed; scoped lint has zero errors and two existing effect warnings. Existing Sass notices remain. Browser visual verification was unavailable because no browser connection exists.

### Admin homepage selections and automatic bestsellers — 2026-10-26

- Admin **Storefront > Homepage** (`/admin/storefront/homepage`) manages independent ordered Featured and Special selections, with catalog search/pagination, add/remove/up/down controls, up to 40 choices per list, backups, current eligibility reasons and a server-calculated preview. Explicit save uses an optimistic version and transactional audit; concurrent stale edits return 409 without overwriting saved choices. New selections await server eligibility; multi-variant stock and discount checks do not assume the primary variant. Unsaved changes warn before closing/reloading the page.
- Public `GET /api/v1/catalog/homepage` supplies three independent lists across the whole catalog. Featured/Special display the first four eligible choices; active published products need at least one available variant, and Special also needs an explicit compare-at markdown on an available variant. The banner reflects the actual maximum whole-percent discount among displayed available options. Empty sections stay hidden with no unrelated filler. Overlap between sections is allowed. Product cards retain approved reviews, inline variant selection and existing purchase/wishlist rules.
- Bestsellers automatically ranks net paid delivered units over a rolling 90-day delivery window across all variants, subtracting accepted returns allocated to those same deliveries. Split deliveries qualify individually; online capture history and verified per-shipment COD collections establish payment evidence. Pending/rejected returns do not reduce units, refunds are not converted into quantities, and payment joins cannot multiply sales. Ties use distinct positive-net orders then product ID. Eligibility applies before the top-four limit.
- Additive **V45** stores initially empty ordered selections and a versioned configuration, plus a delivered-shipment window index. Existing catalog, order, payment, return and inventory data remain unchanged. Deleted selections remain visible as unavailable references and can be retained only in their saved section. The public endpoint, Admin configuration/save/preview, capability enforcement, CSRF, no-store responses and rollout are documented in [Homepage merchandising](HOMEPAGE-MERCHANDISING.md), relevant blueprint documents and both application READMEs.
- Backend verification passed **52 PostgreSQL integration tests in six suites**, zero failures/errors/skips: homepage (16), variant/catalog projection (10), product reviews (4), product deletion (9), wishlist (12) and migration upgrade preservation (1). The run used an isolated local **PostgreSQL 16.15** database, verified fresh migration and original-V33 upgrade through V45, and removed the database afterward. Scoped Spotless, Java compilation and `bootJar` passed. External providers/email were disabled.
- Frontend verification passed **65 tests across nine files**: storefront/catalog sections and homepage loading/order/empty/retry (23), Admin console/product-card/catalog API regressions (32), and homepage administration (10). Final TypeScript/Vite production build passed. Scoped lint completed with zero errors and React effect/Fast Refresh warnings; existing Sass notices remain. Read-only browser discovery found no available browser connection, so visual acceptance remains unverified.
- Rebuild/restart the matching backend to apply V45, refresh the frontend, then choose the initial Featured/Special lists in Admin. No application database migration, live provider action, production deployment or initial merchandising choices were performed by this change.

### Product descriptions and customer reviews — 2026-10-26

- Product detail now has keyboard-accessible Description and Reviews tabs, a short purchase-area introduction, a full description with paragraph/headings/bullets, and a factual catalog summary. Admin description authoring guidance and draft preview use the same escaped text format. Existing descriptions are preserved; no product claims or reference-merchant text are invented or copied.
- V44 persists one review per customer/product with an integer 1–5 rating, bounded title/body, PENDING/APPROVED/HIDDEN lifecycle and indexes. Signed-in customers can submit/edit/remove their own review. Edits return to approval. Admin > Product reviews exposes approve/hide queues with stale-content protection and audit events. Public readers see only approved reviews and author first names; private account details are omitted. Duplicate retries are stable, writes require CSRF and roles, and changed submissions have a ten-second per-account throttle. Approved rating/count aggregates are batched into existing catalog/detail/Admin/wishlist DTOs.
- Verification passed **36 PostgreSQL integration tests across five suites**: product reviews (4), variant/catalog projection (10), product deletion (9), wishlist (12), and migration upgrade preservation (1). The first run exposed anonymous review writes returning 403; adding a customer-only URL rule before the public catalog matcher corrected the response to 401, and the final regression passed. Scoped Spotless, compilation and bootJar passed. Isolated local databases were removed afterward; providers and email were disabled.
- Frontend verification passed **53 distinct tests across six files**: description/tabs (2), customer reviews (5), moderation (2), product detail (21), publication (7) and catalog editor (16). Final TypeScript/Vite production build passed. Scoped lint has zero errors; effect/library warnings and existing Sass notices remain. Browser visual acceptance is unverified because no browser connection is available.
- [Description/review contracts and usage](PRODUCT-DESCRIPTIONS-AND-REVIEWS.md), the API/domain blueprint and both application READMEs document the change. Rebuild/restart the backend to apply V44 before using reviews, then refresh the frontend. No new environment configuration, provider activation or production deployment was performed.

Business-policy answers are recorded in [COMMERCE-DECISIONS.md](COMMERCE-DECISIONS.md). Stage 0 decision work is **complete for development scope**; missing seller identity, privacy/retention policy, and production operations choices are explicit launch blockers. Stage 1 remains **in progress**: production tax approval, invoice output, and real-provider evidence are not complete. Backend API and React checkout flows have integration and user-level coverage for pre-order GST quotes, stale quote rejection, COD, stock conflicts, Razorpay success, decline/retry, refresh recovery, changed totals, and the Admin payment review queue.

This tracker records implementation evidence against [17-implementation-roadmap.md](17-implementation-roadmap.md). A feature is not marked complete solely because code exists; its acceptance evidence and business decisions must also be complete.

## Production-readiness priority order

Use this as the working order for the remaining gaps; the stage checklists below remain the detailed source of status and acceptance evidence.

1. **Close commercial decisions (Stage 0):** Development decisions are recorded: Kerala as the single v1 dispatch state, GST-inclusive prices, synthetic development tax data, shipping/rounding/invoice/credit-note defaults, and cancellation/return defaults. Production remains blocked until the seller/Admin validates real tax and invoice details and the business assigns hosting, secrets, notification, privacy, and operational owners.
2. **Prove checkout and payments (Stage 1):** classify/configure catalog tax data; complete finance validation; test PostgreSQL concurrency, duplicate/replayed/out-of-order provider events, reservation expiry and consumption, and real Razorpay Test Mode delivery/recovery.
3. **Implement live order operations (Stage 2):** build shipment/tracking and return/refund workflows, including admin authorization, audit, inventory disposition, and customer status updates. Connect exactly-once reservation consumption to fulfillment.
4. **Harden and operate production (Stage 3):** complete production security review (including removal/rotation of seeded development admin access and actuator exposure review), durable outbox workers with retries and failure visibility, monitoring/alerts/runbooks, production deployment and rollback evidence, and a tested backup restore against approved RPO/RTO.
5. **Complete release evidence:** reconcile the Spring Boot version used by the application with the blueprint baseline; pass backend and frontend CI, staging smoke/E2E, security/dependency scans, and load/recovery checks before launch.

## Stage 0 — Decisions and contracts

Status: **Complete for development decisions; production launch blocked**

- [x] Select Razorpay as the online payment provider; keep COD as a separate option.
- [x] Choose a configurable GST design that fails checkout for unclassified products.
- [x] Record seller/dispatch state and whether catalog prices include GST: v1 dispatches only from Kerala (GST state code `32`); catalog prices are GST-inclusive. Environment variables can override these application defaults.
- [x] Record development defaults for the existing ₹79 shipping charge/free-over-₹1,499 rule, inclusive GST, paise rounding, invoice/credit-note requirements, cancellation cutoff, and seven-day returns for eligible items. The Admin is the named approver; actual values and representative cases still need approval before production use.
- [x] Record legal seller name/address/GSTIN, invoice numbering, and sample invoice/credit-note output as seller/Admin-owned production launch blockers because the values have not been supplied.
- [x] Record production hosting, secret manager, notification provider, privacy/PII retention policy, and named operational owners as unresolved launch blockers; the business still needs to assign decision owners and select providers.
- [x] Record cancellation and return defaults; their workflows are Stage 2 implementation work, and final public eligibility and return-shipping terms remain pre-launch requirements.

## Stage 1 — Checkout, payments, inventory, and GST

Status: **In progress**

Implemented in the current tree:

- [x] Add forward-only payment, webhook, reservation, movement, tax-rule, and refund schema migrations (`V11`–`V13`).
- [x] Add authoritative GST calculation with effective-dated rules, local CGST/SGST versus interstate IGST, inclusive/exclusive pricing, and fail-closed classification/configuration checks.
- [x] Snapshot GST, HSN/SAC, place of supply, product/variant, price, address, and order totals at checkout.
- [x] Include seller-charged shipping in the GST calculation under the documented provisional composite-supply rule; migration `V16` stores the inclusive delivery allocation and taxable value/CGST/SGST/IGST per order line, preserving paise. This requires tax-owner validation before production use.
- [x] Reserve stock under inventory row locks; persist signed movement records; expire online reservations through a bounded scheduled job.
- [x] Use checkout idempotency and serialize duplicate requests by key; reject a reused key with a different request fingerprint.
- [x] Add Razorpay order creation, verified client confirmation, signed/deduplicated webhooks, amount/currency/reference checks, reconciliation, and idempotent admin refund commands.
- [x] Persist a signed webhook receipt before applying its business transition; serialize duplicate processing, leave transient failures retryable as `RECEIVED`, and durably record permanent failures with safe provider references and error codes using migration `V17`.
- [x] Expose a bounded, paginated, Admin-only payment review queue for reconciliation mismatches and failed webhook events; return safe references/error codes without raw webhook payloads. PostgreSQL API integration tests prove Admin access and customer denial.
- [x] Add migration `V18` to establish inventory movement opening balances; expose a paginated Admin reconciliation API that compares on-hand stock, active reservations, and movement totals without silently repairing differences.
- [x] Instrument the bounded reservation-expiry job with success/failure counts, expired-reservation count, and duration metrics; unit tests prove failures remain visible to the scheduler.
- [x] Protect provider-order creation with a database lease and recover an order by its unique receipt after a timeout.
- [x] Reconcile stale payment setup by receipt; reject provider-order creation when the local payment state is no longer payable.
- [x] Prevent reservation expiry from releasing stock after a concurrent payment capture; gate full-order consumption and make repeated consumption idempotent.
- [x] Add React checkout for COD/Razorpay, state selection, pending/review/expired messaging, refresh recovery, and line-level GST display.
- [x] Add authenticated `POST /api/v1/checkout/quote` backed by the same server pricing calculation as order creation. The quote returns product and delivery GST, totals, and a review hash without creating an order or reservation; order placement requires the hash, recalculates under stock locks, and rejects stale totals before order/reservation writes.
- [x] Add migration `V19` to persist the checkout cart fingerprint separately from the request fingerprint. Same-key retries can replay the saved order after the server clears the cart, while a changed nonempty cart under the same key is rejected.
- [x] Add an isolated `demo` Spring profile and separate local database with conspicuously synthetic GST categories/rates for checkout development; the demo migration is excluded from the normal migration path and is not production tax data.
- [x] Add unit/context coverage for GST cases, checkout idempotency/stock conflict, sandbox provider behavior, payment setup retry/recovery, expiry racing a completed payment, webhook signature/deduplication, and out-of-order capture/failure transitions.
- [x] Execute the database lease query against the migrated PostgreSQL database in an integration test.
- [x] Full backend test run on 2026-10-10 passed (47 tests, 0 failures/errors), including application startup and Flyway validation through `V19`, quote non-mutation, quote-required validation, stale quote rejection, and same-key replay after cart clearing.
- [x] PostgreSQL integration tests prove two customers competing for the final unit produce one order/reservation; simultaneous same-key checkout replays one order; concurrent payment setup converges on one persisted payment/provider order; webhook replay/out-of-order failure does not regress capture; unpaid reservation expiry releases stock; captured-payment expiry preserves stock for review; and repeated fulfillment consumption changes stock once.
- [x] MockMvc API integration tests cover COD checkout totals and cart clearing, customer order ownership, stock conflict handling, Razorpay sandbox checkout, signed payment confirmation, pending and captured order retrieval, and failed-attempt retry followed by capture.
- [x] PostgreSQL webhook integration tests prove amount/currency mismatches cannot capture funds and put the order into review; a signed unknown-order event remains recorded as failed with its provider reference, and duplicate delivery does not create another event. Admin queue tests verify both issue types are visible to admins and denied to customers.
- [x] PostgreSQL inventory reconciliation test proves an on-hand/movement mismatch is reported to an Admin and denied to a customer; the normal payment profile test proves the synthetic `DEMO-GST-*` fixtures are absent.
- [x] React Testing Library/Vitest checkout tests cover quote display/hash submission, COD, Razorpay confirmation, decline/retry without duplicate order placement, refresh recovery with changed server totals, changed-input idempotency, and stock-conflict messaging (6 tests passed on 2026-10-10).
- [x] React production build passed on 2026-10-10 after the quote flow update; Sass emits existing mixed-declaration deprecation warnings.

Still required before Stage 1 can be called complete:

- [ ] Admin/finance validate representative GST-inclusive outputs; real product classifications and effective-dated tax rates still need approved configuration before production checkout can succeed. The 5%, 12%, 18% rates and HSN/SAC strings in the separate demo DB are synthetic only.
- [x] Implement gated B2C invoice and reviewed source-linked credit-note document generation, immutable archives, downloads, delivery retries and associated tests (V49). Production seller identity, series opening, tax/finance-approved samples and operational handover acceptance remain required; checkout/order summaries are not tax invoices.
- [ ] Exercise a real Razorpay Test Mode account end to end, including configured webhook delivery and provider timeout/retry behavior. Test credentials/dashboard access are not available in the repository.
- [x] Connect reservation consumption to the Stage 2 dispatch command, with partial quantities and idempotent/concurrent dispatch coverage. Production carrier acceptance remains outstanding.
- [x] Add API and React flow tests for COD, online success, decline/retry, refresh recovery, stock conflicts, changed totals, and order confirmation. React tests exercise the customer components with mocked API/provider boundaries; real-provider delivery remains a separate gate.

## Stage 2 — Fulfillment, returns, and admin operations

Status: **In progress — development workflows implemented; verification and external acceptance tracked below**

Contracts, role matrix, recovery procedures, fixture expectations, and limitations are in [STAGE-2-OPERATIONS.md](STAGE-2-OPERATIONS.md).

- [x] Add shipment packages, line allocations, history, signed/deduplicated carrier events, split shipments and customer tracking. Local package preparation is separate from provider booking; real Shiprocket forward integration and its current package restrictions are recorded below.
- [x] Consume each dispatched package's reserved units exactly once; retain counters for the order's remaining reservation and reconcile those counters with movements.
- [x] Add customer return requests with ownership, original order policy snapshots, delivery windows per package, quantity limits and durable idempotency.
- [x] Add approval/rejection/cancellation, receipt into quarantine, inspection and exactly-once restocking; failed inspection blocks refund.
- [x] Route approved online return refunds through the Stage 1 service, preserve original order totals, retain refund amount/reason for retries and synchronize confirmed outcomes.
- [x] Replace the static fulfillment dashboard with API-backed order/return queues and actions; add customer tracking/returns and saved-address screens.
- [x] Add Fulfillment, Returns, Refunds, Support, Finance and Reporting roles with server authorization and staff login; add privileged audit and transactional outbox records.
- [x] Add a bounded financial reconciliation report based on durable payment/refund records, including mismatch visibility.
- [x] Record automated verification: on 2026-10-11, backend formatting and all 63 tests passed (13 suites, including 16 Stage 2 integration tests) against a fresh PostgreSQL database migrated through V22; all 11 React tests and the production build passed. Finance and operations acceptance remain separate unchecked gates below.
- [ ] Integrate and prove a real carrier's booking, label printing, reverse pickup, timeouts/retries and exception recovery.
- [x] Implement customer order cancellation/partial remainder refunds and COD collection/manual refund commands with durable evidence, role separation, audit and stable retries (V23). The 2026-10-14 backend run verifies the 19 cancellation/COD integration cases. Earlier fixtures incorrectly used `COD_PENDING`; they now use the actual `COD_DUE` contract without weakening fulfillment checks.
- [ ] Implement rejected-return disposal or return-to-customer operations after business/carrier acceptance.
- [x] Implement effective-dated Admin policy editing and public disclosure of category exclusions/return-shipping terms (V25); existing order return snapshots remain immutable. Final public policy values still require business approval.
- [ ] Obtain finance sign-off on reconciliation fixtures/refund allocation and operations sign-off on carrier exception/manual recovery procedures. Automated tests do not constitute those approvals.

## Dedicated web admin console — 2026-10-14

Status: **Administration modules implemented; automated verification passed; production and browser acceptance remain separate**

Implementation details and configuration are in [ADMIN-CONSOLE-IMPLEMENTATION.md](ADMIN-CONSOLE-IMPLEMENTATION.md). The supplied desktop reference now informs the actual `/admin` shell and overview, with independent storefront layout and lazy route pages. Every proposed navigation group has real backend-backed workflows: catalog/taxonomy/variants/publication/images, inventory/history/reconciliation, orders/fulfillment/returns/refunds/COD, payments/tax/reports, customers, promotions/coupons, settings, staff/roles and audit.

- Server capability projections control menus and page access; APIs independently enforce role grants and least-privilege data projections. Staff permission/status changes revoke versioned sessions. The Redis namespace upgrade requires users to sign in again.
- V24–V28 add catalog versions/publication/taxonomy/thresholds, effective policies/tax approvals, staff authorization versions, promotion usage and verified image receipts. Signed stock deltas replace stale available-stock edits; metadata saves cannot silently adjust stock. Review pagination no longer skips page-boundary records.
- New normal-profile GST approval gates fail closed; demo/payment-sandbox fixtures remain isolated development behavior. Dashboard reporting explicitly distinguishes booked merchandise, the selected order cohort's current online ledger, COD and current operational queues.
- S3-compatible signing and confirmation are implemented and tested against a local stub/known signature vector. Storage stays unavailable until configured; no real bucket/provider operation was performed. Promotion stacking and usage policy are documented in [ADMIN-PROMOTIONS.md](ADMIN-PROMOTIONS.md) and require business acceptance.
- Backend verification on 2026-10-14: `gradlew.bat --gradle-user-home .gradle --no-daemon spotlessApply test` passed **137 tests, 0 failures/errors, 22 suites** against the isolated local `ecommerce_admin_console_test_20261014` PostgreSQL database through V28. Coverage includes original commerce concurrency/replay workflows plus dashboard/identity/policy/catalog/promotion/upload safety.
- React verification on 2026-10-14: `npm.cmd run test -- --pool=forks` passed **50 tests across 7 files**; `npm.cmd run build` passed. This includes staff capability/deep-link behavior, authorized finance queue links, catalog/GST/upload, operations/review/denial, promotion and checkout flows. Forked workers avoid intermittent Windows thread startup timeouts; address-entry tests omit artificial typing delays while retaining workflow assertions. Lint completed with nonblocking React refresh/effect/ref and expression-style warnings; Sass still reports existing deprecation notices.
- Live browser/screenshot verification could not run because no Browser connection was available. Component/API tests do not constitute desktop user acceptance, a live carrier/Razorpay exercise, financial/tax approval or production release approval.

### Shiprocket forward integration — 2026-10-17

Status: **Real forward adapter/workflow implemented; full HLD and live acceptance remain in progress**. See [the HLD](Shiprocket-Integration-HLD.md) and [implementation progress](SHIPROCKET-IMPLEMENTATION.md).

- Added additive migrations `V29`–`V31`, local preparation, frozen provider intent, leased/fenced workers, quote snapshots and a verified tracking inbox. Mode defaults to DISABLED; LIVE uses the actual Shiprocket adapter with API credentials and registered origin, while MOCK is explicit development behavior.
- Implemented real authentication/token reuse and one-401 refresh, forward creation/exact lookup, serviceability, AWB, label/manifest, pickup, cancellation/read confirmation and tracking API contracts. Local HTTP stub tests cover transport/auth/error behavior without a real provider account.
- Extended existing admin package cards/commands with quote approval, separate carrier costs, private PDF access, pickup readiness, physical handover, persisted job recovery and safe cancellation. Booking/pickup changes no stock; explicit dispatch consumes once. Ambiguous creates/AWB operations reconcile by lookup, never blind replay.
- Added backend/UI eligibility for returns from delivered packages while other packages remain in transit, preserving saved windows and package-specific remaining quantities.
- Shiprocket callbacks use mandatory `x-api-key`, durable per-scan deduplication and account/mode/AWB validation, with bounded polling. Missing dispatch/unmapped/RTO evidence cannot fabricate delivery, financial collection, restock or refunds.
- Provider creation currently accepts only a complete prepaid package without adjustment history. Shared commercial quantity allocations, split/COD provider booking, checkout shipping choices, automatic cancellation orchestration, reverse-parcel workflows and rich RTO intake remain open. Reverse API primitives are implemented but not enabled as the business workflow.
- Full backend suite on 2026-10-17 passed **179 tests in 29 suites, 0 failures/errors**, using isolated `ecommerce_shiprocket_test_20261016` PostgreSQL through `V31`. After further account, timeout, audit and document-download hardening, the shipping suite passed **44 tests in 7 suites, 0 failures/errors** and shipping formatting checks passed. Final frontend shipping/operations checks passed **44 tests across 2 files**; production build passed with existing Sass warnings. Focused frontend lint passed with two nonblocking React warnings about the provider panel's clock initialization and initial loading effect. The original missing-handover-field regression was fixed without changing global JSON validation or weakening handover requirements.
- No real-account shipment, live wallet action, browser acceptance or production approval was performed.

### Shiprocket dashboard-managed standard orders — 2026-10-20

Status: **Implemented in the working tree; controlled account acceptance remains open.** The owner clarified one standard order containing all items, one parcel estimate and one AWB. The [standard-order HLD](Shiprocket-Integration-HLD.md) supersedes the earlier MPS interpretation; [runtime/recovery instructions](SHIPROCKET-IMPLEMENTATION.md) explain the opt-in rollout.

- Saved `DASHBOARD_ORDER` orders automatically queue accepted COD or verified prepaid capture once. Packing settings/product measurements, conservative single-carton estimation and actionable not-created alerts precede immutable real-provider intent.
- Staff ship through Shiprocket. Known-order polling discovers AWBs before local tracking exists; verified transport invokes shared exactly-once dispatch. Historical assisted records retain their original behavior.
- Before-AWB item cancellation has durable requested/review/rejected outcomes, fresh provider checks, confirmed old-order cancellation, shared quantity/financial allocations and remaining-item replacement. Unknown mutation recovery is lookup-only.
- Saved-policy-eligible returns automatically approve and create independent linked reverse orders. Reverse tracking cannot confirm warehouse receipt, restock units or initiate refunds. Existing receipt/QC/online-refund/COD payout gates remain in force.
- V33 retains the original gallery seed; V34 stores requested cancellation/attempt/lease evidence, V35 stores reverse identities/intent/recovery/tracking, and V36 stores workflow/settings/planning. Planning was moved to V36 to avoid the existing applied V33 gallery migration. Runtime mode changes do not backfill or reinterpret historical records.
- Verification: the final local backend regression run passed **219 tests across 34 suites**, including automatic COD creation, capture timing, missing packing data, role/CSRF/revision protection, AWB discovery, duplicate transport, cancellation/replacement, AWB races, unknown-cancel recovery, automatic reverse creation, original component conservation and exact remaining COD amounts after tax rounding. Scoped Spotless checks and the deployable `bootJar` build passed. The isolated local PostgreSQL server is version 13; PostgreSQL 16 CI and controlled live-account acceptance remain required.
- Frontend verification passed **154 tests across 22 files** and the TypeScript/Vite production build. The independent full rerun resolved the earlier checkout timeout during simultaneous backend work without relaxing the test timeout. Changed-file lint reported no errors and six existing warnings. That deployable JAR contained the initial shipping migrations and workers; rebuild with restored gallery V33 and shipping V34–V36 for the migration-number collision fix. No real provider mutation, deployment or production activation was performed.
- Remaining release work: operator-owned account/serviceability/wallet/permission acceptance, production-matching CI, tax/invoice/secret/privacy gates and deployment/rollback evidence. Standard/Express checkout, separate physical parcels and arbitrary dashboard item/financial edit reconciliation remain outside this release.

### Migration-number collision recovery — 2026-10-21

- The local application database had already applied `V33__seed_product_gallery_images.sql` with checksum `1105221108`. Restored that exact migration and moved the conflicting shipping planning migration to V36; V34/V35 remain unchanged. No repair or validation bypass is required for that gallery history.
- `MigrationUpgradeIntegrationTest` migrates an isolated schema to the original V33, verifies its applied checksum, upgrades through V36 and verifies existing catalog data survives. The complete backend run passed **220 tests across 35 suites, zero failures/errors/skips**, against a separate PostgreSQL **16.15** database. Scoped Spotless checks, a clean `bootJar` build and packaged-migration inspection passed. The existing application database was inspected read-only and left unchanged.
- This production-version local database check supplements the earlier PostgreSQL 13 evidence; CI, controlled live-provider acceptance and deployment approval remain separate requirements.

### Automatic parcel estimates — 2026-10-21

- The owner reported successful deployed Shiprocket order creation after correcting product measurements and packaging configuration. This is owner-reported creation evidence; the complete live tracking/cancellation/return lifecycle has not been accepted, and it does not prove the new estimator fallback.
- Approved refinement: optional final-box presets, product dimensions plus packing clearance, per-unit protection allowances/complete overrides, and exactly one outer-carton tare. Without a usable preset, a deterministic non-overlapping layout and configured cardboard area density/construction factor estimate the parcel; Admin sees a nonblocking review-before-AWB warning. Missing required inputs or unsupported dimensions/weight still hold preparation.
- Admin accepts material density in g/ft² or g/m² and saves canonical g/m². Existing settings/plan JSON is reused without a migration. Explicit retries resume corrected held jobs; existing immutable intents and created provider orders remain unchanged.
- Backend verification passed **230 tests across 35 suites, zero failures/errors/skips**, against isolated local PostgreSQL **16.15** database `ecommerce_migration_fix_test_20261021`; scoped Spotless and `bootJar` passed. An earlier full run had nine tracking-class loading failures and a missing Gradle binary report; an unchanged-code rerun with isolated temporary build output passed. The cause of the missing build files has not been established.
- Frontend verification passed **158 tests across 22 files**, including the **8 focused packaging tests**; changed-file lint and the TypeScript/Vite production build passed with existing Sass warnings. The final full run used one fork worker and standard timeouts; worker replacement was normal file isolation, and no cache/configuration changes were needed. This evidence does not constitute deployment or controlled live-account acceptance of the new estimator.

### Order customer search and shipping summaries — 2026-10-22

- `/admin/orders` and the shared operations queue show the ordering account's name, email and phone, plus saved Shiprocket order/shipment IDs, last provider status, booking state, AWB, courier and sync time. Search covers those customer fields, order numbers, provider references and tracking numbers, with a 254-character limit, literal wildcard handling and existing state/date filters. Matching several bookings still returns one order per page entry. Finance/Reporting keep their separate ledger-only access.
- Shipping summaries load in one batch for the current page and retain cancelled, replacement, split and local-only shipment records. V37 adds a verified provider-status sync timestamp and indexes for current tracking observations and booking history. Verified dashboard reads save status before AWB assignment; newer same-state carrier scans remain visible without accepting regressive scans. The page labels cached status explicitly; cancelled bookings can retain an older last provider status alongside their confirmed local cancellation state. Direct Shiprocket dashboard links are deferred at the owner's request.
- Backend verification passed **29 tests across 4 suites, zero failures/errors/skips**: order queue/search/projection/authorization/pagination, existing Admin filters/permissions, verified tracking/lease behavior and an upgrade from the original V33 through V37. Scoped Spotless checks and `bootJar` passed; the JAR includes the original V33 plus V34–V37. Tests used the separate `ecommerce_order_queue_test_20261022` database on local PostgreSQL **13.8**; its temporary server was stopped after verification. Production-version PostgreSQL 16 verification, live provider acceptance and deployment remain separate.
- Frontend focused verification passed **41 tests** (34 operations and 7 Admin console). The full forked single-worker run passed **169 of 170 tests across 22 files**; an unchanged promotions version-conflict test hit its default five-second timeout. Its isolated rerun passed **3/3 tests** with the same timeout and no source/configuration changes. Changed-file lint passed without errors and reported three existing React ref/effect warnings. Browser visual acceptance could not run because no browser is connected. Initial thread-worker startup failure was avoided using the project's established fork-worker option.
- Final TypeScript/Vite production build passed on **23 October 2026** after resuming verification, with existing Sass deprecation notices. No provider mutation or deployment was performed.

### Category deletion — 2026-10-23

- Added category-only Delete beside Edit, with a dialog naming the selected category and slug. Pending commands cannot be submitted twice or dismissed; failed deletion preserves the row and editor draft. Confirmed success updates Admin and storefront category caches. Brands and attributes retain their existing workflows.
- Added Admin-only, CSRF-protected `DELETE /api/v1/catalog/admin/taxonomy/categories/{id}` with expected name/slug checks, transactional deletion/audit, and 409 guidance for changed or referenced categories. All products (including draft/archived), child categories and included/excluded promotion references block removal. An absent category returns 204 without another audit event, allowing safe retries after a lost response. Unavailable endpoints remain errors in the UI.
- Promotion validation now runs under its existing configuration lock shared with category deletion, preventing concurrent promotion saves from retaining deleted category IDs. Taxonomy updates reject an affected-row count of zero after concurrent deletion. Existing business-policy and order snapshots are preserved. No schema migration or live category deletion is part of this change; the running backend must be restarted to load the new endpoint.
- Verification passed **24 backend tests across 3 suites** (10 deletion, 7 catalog administration, 7 promotions), with zero failures/errors/skips. Coverage includes authorization/CSRF, stale confirmation, reference guards, one audit across retries and deterministic promotion/edit races. Scoped Spotless checks, `bootJar`, packaged DTO inspection and diff checks passed. Tests used the separate `ecommerce_category_delete_test_20261023` database on PostgreSQL **13.8**; the temporary server was stopped and the existing backend on port 8080 was left running unchanged.
- Frontend verification passed **17 focused tests across 3 files**, the TypeScript/Vite production build and scoped lint with zero errors. Existing route fast-refresh warnings and Sass notices remain. Confirmation/cancellation, unavailable endpoints, lost-response retries, duplicate prevention, draft preservation, cache updates and other taxonomy pages are covered. Browser visual verification was unavailable because no browser is connected; no actual category was deleted through the user's running application.

### Draft archiving and category reassignment — 2026-10-24

- Draft and published products now expose Archive in both the product list and saved-product editor; new unsaved and already-archived products do not show it. Archiving is a separate confirmed command, so incomplete drafts can be archived without saving or publishing their fields. Pending commands cannot be duplicated. Cancel/error preserves unsaved edits; a successful confirmed archive discards them and returns to the list. Responses for an editor that has been closed or changed to another product refresh the original target's cache without redirecting the new page or replacing its draft.
- Archived product metadata saves preserve `ARCHIVED`, including category reassignment and omitted `active` inputs. The editor labels an unpublished archived save as Save changes. Blank descriptions are allowed for unpublished drafts, matching the backend DTO; published-field and GST gates remain in place. This fixes the observed incomplete fixture's reassignment path without adding a separate category-move API.
- Category deletion remains blocked by every linked product, including drafts and archived records. Its confirmation now explains that archiving retains the category link and offers View products to reassign in a new tab, filtered to the exact category across all publication states. Move products through Edit → Category → Save before deleting the unused category, or deactivate it to retain the links. Existing product inventory, reservations and historical order/policy snapshots are preserved. No migration or automatic fixture-data cleanup is introduced.
- Verification passed **22 backend integration tests across 3 suites** (5 archive, 7 catalog administration, 10 category deletion) with zero failures/errors/skips. Tests prove incomplete-draft archiving, authorization/CSRF, archived category reassignment and safe source deletion, inventory/reservation/order snapshot preservation, and unchanged GST/stale-version gates. Scoped Spotless checks and `bootJar` passed. The isolated PostgreSQL **13.8** test database was used; the temporary server is stopped and the existing application database was not modified.
- Final frontend verification passed **30 focused tests across 3 files** covering archive/list/editor workflows and category guidance. The TypeScript/Vite production build passed with existing Sass notices. Scoped lint passed with four existing library/effect/expression warnings and no errors. Browser visual verification remains unavailable because no browser is connected. Earlier verification runs interrupted before completion were replaced by this final focused run; a temporary Gradle build-directory mismatch was corrected without changing application behavior.

### Move products and delete a category — 2026-10-24

- The owner still could not delete a category containing an archived fixture. Added an optional combined flow to its confirmation: select Move products to another category, choose a different active replacement, then confirm Move products and delete. No replacement is preselected; the dialog explains changes to future category-based offers/return rules. Normal deletion without reassignment retains its existing protections.
- The existing Admin/CSRF-protected deletion contract accepts optional `replacementCategoryId`. Source identity checks, promotion configuration serialization, child-category/promotion checks and replacement locking precede the move. Product reassignment, per-product audits and category deletion commit together. Product versions increment so stale edits conflict. Publication state, stock, reservations, product details and historical commercial/policy snapshots remain unchanged. Missing/inactive replacements or remaining child/promotion references reject the whole operation. Retrying a deleted source remains a harmless 204; no migration is required.
- Confirmed frontend success refreshes category/product caches and updates loaded storefront category references. Failure preserves the choice, original records and editor draft; duplicate/pending commands remain blocked. No actual category or products in the running application were moved or deleted during implementation.
- Verification: all 33 backend integration tests across catalog administration, archive, category deletion and promotions passed against the isolated `ecommerce_category_move_test_20261024` database on the existing PostgreSQL 13.8 test server. Scoped Java formatting checks and the backend JAR build passed. All 16 focused frontend tests, the production build and scoped lint passed. The running application and its data were left unchanged; restart the Java backend to load the updated deletion contract. PostgreSQL 16 was not validated in this run.

### Product deletion that releases categories — 2026-10-24

- The owner clarified that moving or archiving unwanted products is insufficient. Added a separate confirmed Delete action in the product list for draft, published and archived products. It removes the product from catalog lists and releases its category link, allowing an otherwise unused category to be deleted without choosing a replacement.
- V38 introduces a retained deletion record with `deleted_at`, null category, disabled availability and an incremented version. Stock quantities, variant/SKU identity, inventory movements/audits and historical orders/reservations remain intact; deletion does not write off physical stock. All JPA catalog reads hide deleted products, including direct detail/edit/publication and checkout availability. Native promotion eligibility validation excludes deleted IDs; historical native queries retain their evidence. No restore/purge behavior is exposed.
- Admin and CSRF protections, displayed name/SKU/version validation, promotion configuration serialization and ordered inventory locking protect the command. Active reservations/reserved stock and included/excluded promotion references block it. Success and audit commit together; retries return 204 without a second audit. The dialog retains failed confirmations and prevents duplicate pending commands. No existing application product/category was deleted during development. The legacy DELETE-as-archive contract remains unchanged.
- Verification: the final backend run passed **71 tests** covering product/category deletion, archiving, catalog administration, promotions and checkout, with zero failures/errors/skips. It includes a database lock race, preserved historical/stock records, every publication state, safe retries, released category deletion, hidden direct/list reads, rejected edits/publication/inventory/checkout and deleted promotion eligibility. Scoped Spotless and `bootJar` passed; the JAR contains V38. Tests used isolated `ecommerce_product_delete_test_20261024` on the existing PostgreSQL 13.8 server, which was left running unchanged. PostgreSQL 16 was not validated in this run.
- All **35 focused frontend tests across four files** and the TypeScript/Vite production build passed. Scoped lint had no errors and four existing catalog React/expression warnings; existing Sass notices remain. Initial test runs caught an oversized audit state (fixed to the existing publication-state contract) and incomplete test requests (corrected without weakening business assertions). Final diff checks passed. No live browser acceptance, deployment, application-data deletion or provider mutation was performed. Restart the backend to apply V38, then refresh the frontend to use the Delete action.

### Unified Orders and Shipping / Fulfillment - 2026-10-24

- Orders is the single navigation entry for order/shipping work. Existing navigation and dashboard shortcuts point to Orders; the existing compatibility redirect from `/admin/fulfillment` preserves filters/anchors and its shipping permission gate. Canonical order pages retain `orders.read`; Admin/Fulfillment shipment/provider commands and backend authorization remain separate from read access.
- Adapted the owner's Orders PDF into a responsive queue with customer initials, colored status badges, All/Confirmed/COD due/Paid/Cancelled quick filters, search/date and detailed state filters, compact expandable shipping references, reset, refresh and page CSV export. Current-page counts are explicitly labeled; COD due counts orders rather than money. Today uses Asia/Kolkata. No global total is fabricated, and CSV is limited to loaded rows with quoting and spreadsheet-formula neutralization.
- Order details group overview/cancellations, Shipping / Fulfillment, and saved payment/commercial records with section links. Support keeps read-only shipping history without provider-command reads. Assisted orders retain package preparation; automatically prepared dashboard orders explain the Shiprocket workflow instead of offering manual preparation. Automatic preparation/recovery alerts remain available below the queue. No backend/API/schema changes or provider mutation were needed.
- Verification: all **69 focused tests across four files** passed (operations, provider panel, Admin console, CSV). Sandbox worker startup initially timed out before tests ran; the successful run used fork workers outside the sandbox. Scoped lint passed with zero errors and three pre-existing operations React ref/effect warnings. The final TypeScript/Vite production build passed with existing Sass notices. A TypeScript-only failure in new tests was corrected by removing an unsupported Testing Library option; all assertions are preserved. No browser is connected, so live desktop/mobile visual acceptance could not be performed.

### Customer email visibility and audited support access — 2026-10-24

- Owner-approved policy: Admin sees full customer email addresses in Customers list/detail. Support receives masked emails by default and can explicitly Reveal email / Hide email when granted `customers.email.reveal` under the existing Admin/Support role model. Phone masking remains unchanged; order-operation contact permissions retain their separate projection.
- The backend determines visibility from the authenticated principal and adds `emailMasked` to customer records. CSRF-protected `POST /api/v1/admin/customers/{id}/reveal-email` returns only the email after transactional `CUSTOMER_EMAIL_REVEALED` auditing. Actor, customer ID and safe states are retained without the customer's email; audit failure prevents disclosure. Unpermitted roles and non-customer/missing records are rejected. Customer list/detail/reveal responses use `Cache-Control: no-store`; no migration or provider setting is needed.
- The UI keeps revealed email only in local component memory, guards pending requests, supports failure/retry, and clears disclosure across customer, page/search, staff/role and reveal-permission changes. Query and render identities prevent a cached Admin response or a prior staff member's reveal from crossing sessions. The 12 new customer-email tests and 9 existing Admin-console tests passed, along with scoped lint and the TypeScript/Vite production build (existing Sass notices).
- Backend verification passed **20 tests across three suites**, with zero failures/errors/skips: Admin identity, Admin console and audit-failure handling. Tests used isolated `ecommerce_email_access_test_20261024` on PostgreSQL 16.15 with payment/shipping providers disabled. Scoped Spotless and `bootJar` passed. Initial runs were blocked by wrapper/cache access, then failed before behavioral assertions because application classes disappeared from shared Gradle build history; the successful run used a separate output directory and `--project-cache-dir ../tmp/customer-email-gradle-project-cache` outside the sandbox. No source/test assertion was weakened. No browser is connected, so live visual acceptance remains unverified. Restart the backend and refresh Customers to load the new projection and action.

### Admin email on order placement — 2026-10-24

- New orders placed with `ADMIN_ORDER_EMAIL_ENABLED=true` enqueue one `ADMIN_ORDER_PLACED` event in the order transaction; rollback removes the event, and checkout replay does not enqueue another. COD and pending online orders both notify at placement, with explicit order/payment states and a commercial summary. Email payloads exclude customer contacts, addresses and payment credentials.
- Migration `V39` adds attempts, retry time, leases, claim tokens, safe error codes and event-specific uniqueness/indexes to the outbox. A dedicated worker claims only new-order Admin email, sends after commit, retries with exponential backoff/jitter, recovers expired leases, and records dead letters and metrics. Other outbox event delivery remains open Stage 3 work.
- SMTP configuration, external plain-text templates, validation, finite timeouts, optional authenticated order links, and selected-event recovery are documented in the backend README. Notifications default to disabled. No live provider/account was configured or email sent; production provider/operational acceptance remains outstanding. SMTP is at least once, with a stable event-based Message-ID and possible duplicate after an uncertain accepted delivery.
- Verification: **45 tests across seven suites passed**, with zero failures/errors/skips: new-order email integration (11), notification configuration/template/SMTP unit tests (11), existing checkout integration (20), checkout unit tests (2), and migration upgrade preservation (1). Flyway applied and validated `V39` on isolated PostgreSQL 16.15 database `ecommerce_admin_order_email_test_20261024`. Scoped Spotless and `bootJar` passed. After gating mail health probes on notification enablement, two focused enabled/disabled startup and commit/delivery checks passed again and the package was rebuilt. A sandbox wrapper download failed before compilation; verification succeeded with the existing user Gradle cache outside the sandbox and separate build/project-cache directories. Live provider delivery remains unverified.

### Customer account self-service — 2026-10-24

- Replaced the read-only customer account page with a shared responsive account area: overview, personal details, password/security, saved addresses and searchable/filterable order history. The overview shows three recent orders plus total/active/delivered counts; order status shortcuts retain their selection in the URL, and the history pages eight results at a time using the existing customer-owned order response.
- Added customer-only `GET/PATCH /api/v1/customers/me` and `POST /api/v1/customers/me/password`. Profile mutations allow only trimmed first/last names and optional E.164 phone; sign-in email, roles, credentials and historical order/address snapshots remain protected. Password changes require the current password, the existing six-character minimum and bcrypt's 72-byte UTF-8 boundary, audit the security event, end the current session and invalidate other sessions through `auth_version`. No migration or configuration change is required.
- Saved addresses retain the existing backend ownership checks and twenty-address limit, with recipient/phone details, readable state names, add/edit validation, confirmed deletion, retry/success states, and preservation of unrelated drafts. Profile/password forms protect unsaved changes, refresh server-confirmed account state, and prevent late responses from changing a different or signed-out session. The header links to the new sections and respects draft protection before sign-out.
- Email changes, notification preferences and account erasure remain outside this implementation; verified email change and approved notification/privacy contracts are prerequisites for those capabilities. Existing order detail, tracking, cancellation and return workflows remain the order action entry points.
- Backend verification passed **26 integration tests** across customer account (9), security failures (8), and admin identity (9), with zero failures/errors/skips. Tests covered profile allowlisting, CSRF/role checks, password failures without mutation, the 72-byte UTF-8 boundary, current-session logout, revocation of another real login session, and successful fresh login only with the new password. Scoped Spotless, compilation and `bootJar` passed using isolated output. Temporary local PostgreSQL databases were removed; application data and live provider settings were untouched.
- Frontend verification passed the complete Vitest suite: **259 tests across 30 files**, including 22 account tests, 11 address tests, CSRF renewal after password change, header sign-out protection and existing storefront/admin workflows. The TypeScript/Vite production build passed. Scoped account/auth/header/API lint had zero errors and six nonblocking React ref/effect warnings; the build retained existing Sass deprecation warnings, and existing product deletion fixtures emitted empty-image warnings. Windows test workers required execution outside the sandbox after a worker-startup timeout. Browser desktop/mobile layout acceptance remains open because no browser connection was available in this session. Both application READMEs document the new routes and backend restart requirement.

### Product publication requirements and PostgreSQL image uploads — 2026-10-25

- The owner approved complete shipping/tax requirements at publication and PostgreSQL image storage for a small catalog on Railway or a VPS. Drafts retain core name/category/SKU/positive-price validation while allowing missing description, image, classification and shipping. Both the editor and server require a description, primary image, active GST classification with HSN/SAC and a currently effective rate, and positive whole-number unit weight/length/width/height before publishing or updating a published item. Zero stock is valid; fractional JSON measurements/stock are rejected instead of being truncated. Brands, list price, extra images, packaging override, shipping class and SEO remain optional. Existing records are not automatically unpublished or rewritten.
- The editor highlights missing fields with links to their sections and opens the first invalid section. Tax-rate availability has loading/error/retry feedback. If creation succeeds but publication fails, retry continues with that saved product/version. Drafts without images no longer emit empty image URLs in catalog lists. The existing product-level shipping model remains shared across variants; separate variant measurements and conditional pack-size fields are not introduced by this change.
- `CATALOG_STORAGE_MODE=AUTO` selects PostgreSQL only when all S3 settings are absent; partial configuration remains an explicit error, and `DATABASE`/`S3` allow an explicit selection. No provider request failure changes storage automatically. V40 creates a separate binary media table with source/content hashes, actor ownership and dimension/size constraints. Existing S3 and manually entered HTTP/HTTPS image URLs remain supported.
- Admin-only multipart database uploads require CSRF and a retry UUID, reject reference reuse by different actors/content, and add only server-confirmed URLs to the draft. JPEG/PNG/WebP sources have 5 MiB, 24-megapixel and 12,000-pixel-side limits. The WebP ImageIO reader dependency is pinned at 3.14.0. Database uploads decode/re-encode to JPEG/transparent PNG, resize the longest side to at most 1,600 pixels, and apply JPEG EXIF rotation/mirroring before stripping original metadata. The frontend proxy allows the bounded multipart body. Draft previews are private; public image reads require attachment to an active product and support ETags/304 with one-day caching. Database URLs remain readable after changing upload mode.
- Backend verification: the six core catalog/storage suites passed **50 tests**; a separate archive/deletion/media regression run passed **33 tests** (including five repeated media cases). After the JPEG orientation fix, all **15 optimizer tests** passed, including eight rotation/mirroring cases. These represent 86 distinct cases across the targeted runs. Scoped Spotless, compilation and `bootJar` passed; the deployable artifact contains V40 and the WebP reader. PostgreSQL integration evidence used fresh local PostgreSQL 16.15 databases, with external providers/email disabled. A sandbox native-library issue required using the existing Gradle cache outside the sandbox. No application database or live provider setting was changed.
- Frontend verification: the complete run exercised **269 tests across 32 files**, with 268 passes and one existing shipping cancellation test timing out at five seconds. The entire 21-test shipping suite then passed unchanged in isolation, including the timed-out case. Catalog publication/upload/archiving and multipart/CSRF coverage passed. The TypeScript/Vite production build passed; scoped lint had zero errors and six nonblocking React/library/effect warnings, and the build retained existing Sass deprecation warnings. After the draft-thumbnail fix, all 31 focused catalog/publication/archive/deletion checks passed again, and the final production bundle was rebuilt successfully.
- Both application READMEs and the admin architecture documents describe the storage modes, publication rules and restart/migration requirements. Database capacity and backups now include image bytes. Abandoned/replaced media is retained; automated media cleanup and migration to S3 remain separate work. Browser visual acceptance remains unverified because no browser connection was available.

### Customer wishlist — 2026-10-25

- Added PostgreSQL-backed customer wishlists in migration `V41`, with one wishlist per customer and unique saved variants. Customer-only `GET /api/v1/wishlist`, `POST /api/v1/wishlist/items` and `DELETE /api/v1/wishlist/items/{variantId}` derive ownership from the session, require CSRF for mutations and return private, server-confirmed snapshots. Adds/removals are idempotent; commands serialize per customer, and FK cascades remove references when a customer or variant is deleted.
- Saved products use the exact variant's current price and available stock. Published out-of-stock items can stay saved; draft, archived, inactive and deleted products are hidden and cannot be newly saved. Saving does not reserve stock or block admin product deletion. Adding a saved product to the existing cart keeps it saved.
- Connected product-card hearts to shared account state and added `/account/wishlist` with responsive cards, count, loading/empty/error/retry states, remove and cart controls. Sidebar, account menu and footer links reach the page. Guests sign in before saving; the intended product is preserved and an already-saved product is not removed after login. The sign-in dialog renders outside product-card clipping. Staff-only accounts receive an explicit customer-account message.
- Reads/writes serialize and duplicate pending actions are deduplicated. Logout/account changes clear the local cache, cancel old requests (including writes waiting for CSRF) and discard late responses/toasts. Same-account reauthentication also invalidates old requests. Guest storage and merging are outside this implementation.
- Backend verification passed **48 integration tests across six suites**, with zero failures/errors/skips: wishlist (12), catalog archive (9), product deletion (9), customer account (9), security failures (8) and migration upgrade preservation (1). Scoped Spotless, compilation and `bootJar` passed; the package includes V41 and wishlist classes. Verification used an isolated local PostgreSQL database, removed afterward, with external providers/email disabled. A sandbox native-library failure required execution outside the sandbox; application data and provider settings were untouched.
- Frontend verification exercised **316 tests across 36 files**: 315 passed initially and one wishlist removal test expected the old API arguments. After updating that assertion to include the cancellation signal, all six wishlist page tests passed on focused rerun. Wishlist state, heart, guest sign-in and real-Axios deferred-CSRF cancellation tests passed. The TypeScript/Vite production build passed. Scoped lint had zero errors, with existing route fast-refresh warnings; the build retained existing Sass deprecation warnings. Sandbox frontend workers stalled before results and were stopped; verification ran outside the sandbox.
- Both application READMEs and the API contract document the feature and backend rebuild/restart requirement for V41. No new configuration is needed. Browser visual acceptance remains unverified because no browser was connected.

### Product HSN visibility — 2026-10-25

- The product editor's General tab now exposes the selected active GST classification's HSN/SAC as a labeled read-only field, marked Required to publish, with a Choose/Change HSN/SAC shortcut to Tax. Changing or clearing classification updates the displayed code; missing/inactive classifications and blank HSN values show an unassigned state. The publication requirements explicitly name HSN/SAC.
- The existing `taxCategoryCode` remains authoritative. No product HSN override, backend/API/schema change, database backfill or tax-policy change is introduced. Incomplete drafts may omit classification; the existing client/server publication gates still require an active HSN-bearing classification and effective rate. Existing checkout HSN snapshots remain unchanged.
- The shortcut moves keyboard focus to the GST classification selector after opening Tax. Verification passed **21 frontend tests** across HSN visibility (8), catalog administration (6), and publication (7), including edit restoration, changed/cleared classification, missing/inactive/blank codes, save payloads and publication rejection. The initial combined run passed HSN/Admin but had a publication-worker startup timeout; the unchanged publication suite then passed alone. The final TypeScript/Vite production build and scoped lint passed; lint retains the existing date-in-render warning and the build retains existing Sass notices. No browser was connected, so live visual acceptance remains unverified. Backend integration tests were not rerun for this frontend-only change.
- Code review also identified a pre-existing production-policy discrepancy: normal migration `V32__seed_gst_tax_categories.sql` auto-approves generic classifications/rates and assigns every unclassified product `ELECTRONICS_18`/HSN `8471`. These assignments are not evidence of business tax approval. Review actual products and approvals individually; any remediation must use a forward change and preserve historical order snapshots. This UI change does not rewrite the applied migration or existing assignments.

### Category hierarchy — 2026-10-25

- Categories now support multiple nesting levels through optional nullable `parentId` on public/Admin category responses and Admin create/update requests. The existing `categories.parent_id` foreign key is reused; V42 adds a parent lookup index and a self-parent check for future writes without rewriting existing rows. Null or omitted parents create top-level categories; slugs remain globally unique. Brands and attributes stay flat.
- Admin Categories has a Parent category selector, top-level option, indented table and full paths. Parent choices exclude self and all descendants; failed saves retain the form, and an existing parent outside the loaded list is preserved during editing. Product category, filter and replacement choices show paths. Successful category commands refresh both reference queries and storefront categories.
- Storefront category navigation uses nested lists with separate links and accessible +/- buttons, ancestor breadcrumbs and selected-branch expansion. Manual collapse survives equivalent category refreshes. Parent category search and public product counts include all descendant assignments while preserving product visibility, filtering and pagination; Admin `categoryId` filters remain exact for reassignment workflows.
- Backend validation rejects unknown parents, self-parent links and descendant cycles. Hierarchy saves/deletes share a transaction advisory lock, with deletion taking the existing promotion lock first. PostgreSQL concurrency coverage proves opposing moves cannot commit a cycle. Existing child-reference deletion protection remains in place. Activation stays per category with no cascading product/child changes; active children of hidden parents appear as storefront roots. Promotion/return category targeting is unchanged.
- Verification passed **72 PostgreSQL integration tests across seven suites**: hierarchy (9), category deletion (10), catalog administration (7), archive (9), product deletion (9), publication (27) and migration upgrade preservation (1), with zero failures/errors/skips. The first run had two new assertions naming `totalElements` instead of the existing `totalItems` response field; these were corrected before the passing rerun. Scoped Spotless, compilation and `bootJar` passed. Tests used an isolated local database with external providers/email disabled; the database was removed afterward. Gradle required execution outside the sandbox to load its native library.
- Frontend verification passed **66 distinct tests across seven files** covering shared hierarchy helpers, category navigation, taxonomy authoring/deletion, product editing/filtering, catalog API, publication and HSN visibility. The first focused group passed 50 tests; after final parent-preservation and expansion refinements, the affected taxonomy/navigation suites plus publication/HSN passed 51 tests. Final TypeScript/Vite production build passed. Scoped lint had zero errors and six existing Admin/editor warnings; the build retains existing Sass notices. Browser visual acceptance remains unverified because no browser connection was available.
- API/admin documentation and both application READMEs describe the contract and usage. Rebuild/restart the backend to apply V42 and expose `parentId`, then refresh the updated frontend. Existing category assignments remain in place until an Admin chooses parents. No new environment settings or production deployment are required by this implementation.

### Customer product variant selection — 2026-10-25

- Product detail pages now expose **Choose variant** when multiple saved variants are returned by the existing public product API. The primary variant is initially selected even when another variant appears first. The selected variant controls selling price, applicable product-level MRP/discount, SKU, available stock and quantity limits. A null price override uses the product base price. Changing variants resets quantity to one and clears quantity errors; the existing ten-unit cap remains. Sold-out choices stay visible and selectable while purchase controls are disabled. Single-variant products and responses without variant details preserve their purchase flow.
- Both **Add to cart** and **Buy now** send the selected variant ID and quantity through the existing cart store/API. A shared pending-command guard prevents duplicate/opposing submissions, and variant/quantity controls are disabled while a purchase command runs. Failed commands retain the selection and quantity for retry; navigation to another product resets them. Fractional quantities are rejected, and quantities above the selected stock limit are visibly clamped rather than silently submitting a different quantity. Prices, stock, tax and checkout remain server-authoritative.
- Verification passed **46 frontend tests across five files**: product detail (18 tests, including 12 new variant cases), product-card actions, image gallery, checkout and catalog API. Coverage includes primary/default selection, non-default cart/checkout commands, override/base pricing, discount visibility, stock limits, sold-out primary/alternative choices, single/legacy responses, unavailable stock data, product navigation, duplicate commands and failed-request retry. TypeScript/Vite production build passed; scoped lint had zero errors and the existing product-fetch effect warning. The build retains existing Sass notices.
- Read-only local checks confirmed Crusher still returns Standard at INR 1,000 and Large at INR 2,000, and the running Vite server serves the selector, selected-variant purchase code and its stylesheet. No live cart/order/payment mutation was performed. Browser visual acceptance remains unverified because no browser connection was available. The frontend README documents the behavior. This is a frontend-only change: no backend/schema/configuration changes, database migration or backend test rerun were needed. Refresh the product page to use the updated development app.

### Required variant choice and variant shipping measurements — 2026-10-25

- Owner-requested change supersedes the automatic primary-variant selection above: multi-variant product pages start at **Select a variant**. Add to cart/Buy now show an accessible message and focus the selector without submitting until a choice is made. Clearing a choice cannot fall back to Standard. Before selection, the page shows a From price and prompts for availability; quantity is disabled. Catalog list/detail responses add `variantCount`, and multi-variant cards link to the chooser even when the primary SKU is out of stock. Single-variant products and purchases of an already saved exact variant remain compatible.
- Admin Variants adds **Use product shipping defaults** per SKU. Clear it to edit positive whole-number unit weight/length/width/height, optional complete packaging weight (zero preserved) and shipping class. Selecting defaults again sends `shipping: null`. Product defaults are required only for inheriting variants. Raw overrides are restored on edit and returned in `details.variants[]`; drafts may be incomplete, while publication validates every saved variant, including those omitted from an update, and reports affected SKUs. Overrides replace the whole set rather than mixing measurements from different sizes.
- Forward-only V43 adds nullable object-constrained JSONB `shipping_details` to variants and order items without changing existing rows. Checkout saves complete effective variant/product measurements on new lines. Forward and return planning prefer saved order measurements, then current variant overrides, then product defaults for historical/incomplete lines. Missing measurements retain the existing catalog correction/held-plan retry flow. Complete snapshots, created provider payloads, order totals, reservations, taxes and return/refund entitlement are preserved across later catalog edits.
- Backend verification passed **117 tests in ten suites**, with zero failures/errors/skips: variant shipping API (8), catalog publication (27), catalog administration (7), checkout integration (21), checkout unit (2), shipping planning (9), provider/return integration (23), packet planning (7), outer-parcel planning (12) and migration upgrade preservation (1). Coverage proves override persistence/clear, negative/fractional validation, per-SKU publication checks, stock/order/payment regressions, complete checkout snapshots/replay, default/variant/snapshot priority for forward and return plans, zero packaging override, held-plan recovery and unchanged carrier-return/refund gates. The initial backend regression passed 115 checks; added return-source cases passed in the final 117-check run. Scoped Spotless, compilation and `bootJar` passed. Runs used temporary local PostgreSQL databases removed afterward, real providers/email disabled, and no application-data or live provider mutation.
- Frontend verification passed **70 tests across seven files**, covering product detail (21), product cards (11), Admin product editing (12), publication (7), HSN visibility (8), checkout (8) and catalog API (3). The first group had one new test expectation omit the intentionally blank optional shipping class; the expected payload was corrected while preserving measurement/zero assertions, and the final run passed. TypeScript/Vite production build passed; scoped lint had zero errors and seven existing React/library/effect/expression warnings. Existing Sass notices remain. Read-only Vite checks confirm both required-choice and variant-measurement controls are served. Browser visual acceptance remains unverified because no browser connection is available.
- Both application READMEs, API/admin documentation, shipping HLD and architecture decisions describe the new contracts and fallback rules. Rebuild/restart the backend to apply V43 and expose variant overrides/counts, then refresh the frontend. Existing variants initially inherit the saved product defaults; enter their actual different measurements in Admin → Products → Variants. No new environment settings or live-provider activation were introduced.

### Separate shipping measurements for every variant - 2026-10-25

- Owner clarification supersedes the shared-default checkboxes described above. The Shipping tab now shows independent cards for each variant with name/SKU, weight, length/width/height, optional protection weight/class and a completeness indicator. The Variants tab links to shipping. Previous shared values can be copied explicitly into one SKU at a time after verification; nothing is silently copied into all sizes. Adding a variant to a new product also represents its primary SKU, and editing an extra SKU cannot overwrite that primary identity.
- Multi-variant publication validates each persisted SKU's own measurements, including variants omitted from the update. Shared product dimensions cannot satisfy a missing SKU. Checkout rejects missing/partial multi-variant measurements before creating an order or reserving stock. Complete measurements are frozen on accepted order items. Single-SKU products keep their existing product fallback for compatibility.
- Forward and return planning prefer saved order measurements. Unsnapshotted multi-variant lines use only their exact SKU's measurements; missing values hold preparation without creating provider intent. Existing snapshots/provider payloads remain unchanged. No additional migration or guessed backfill was added; the existing V43 supports these rules.
- Read-only inspection of the running Crusher API confirmed it still lacks both `variantCount` and variant `shipping` fields: the local backend is an older build. The editor blocks variant-shipping saves against that older response contract to avoid silently discarding measurements. Rebuild/restart the matching backend for V43, refresh the editor, then enter verified measurements for Large and Standard under Shipping. Application data and provider configuration were not changed.
- Verification: the first backend regression passed **119 tests across ten suites**. The added checkout rollback case and expanded multi-variant return coverage then passed **45 tests across the two changed suites** (checkout 22, provider/return 23), for **120 distinct backend cases** overall, with zero failures/errors/skips. Scoped Spotless, compilation and `bootJar` passed. Tests used temporary local PostgreSQL databases, removed afterward, with external providers/email disabled.
- Frontend verification passed **49 tests across five files** (catalog editor 16, publication 7, HSN 8, archive 9, deletion 9). TypeScript/Vite build passed. Scoped lint reported zero errors and six existing React/library/effect/expression warnings; existing Sass notices remain. Browser visual acceptance remains unverified because no browser connection is available. Both READMEs, API/admin documentation, shipping HLD and architecture decisions now describe the stricter rule.

### Inline variant selection on product cards - 2026-10-26

- Multi-variant cards now have a compact labeled dropdown with the option count, effective prices and sold-out labels. Nothing is chosen automatically. Before selection, known options show the lowest price with a From label; discount badges, crossed-out MRP and savings wait for a concrete choice. The Choose variant button focuses the selector and shows an accessible reminder instead of adding Standard. Choosing an option updates price, savings, stock and quantity limits, resets quantity to one and enables the exact-SKU cart action. Clearing a choice cannot fall back to the primary SKU. Controls lock during a cart request; failures preserve the choice for retry. The wishlist heart saves the chosen SKU. Narrow variant cards stack quantity/Add controls rather than squeezing them into one row.
- Public/Admin product projections add compact `variantOptions` with id, name, SKU, effective price and nonnegative available stock. Existing batched variant/inventory/category reads are reused; no per-card detail requests are introduced. Primary SKU is first, followed by stable name/ID ordering. Detail projections retain options through `withDetails`. Existing exact-variant wishlist projections retain their saved SKU and empty options, preserving their purchase behavior. Older responses can still route to product detail for selection. No schema, provider, tax, inventory or checkout business rule changes are introduced.
- Verification passed **38 backend integration tests in four suites**: variant/catalog projection (10), catalog administration (7), category hierarchy (9) and wishlist (12), with zero failures/errors/skips. Coverage checks effective/base price, reservations, sold-out stock, primary ordering, list/detail consistency and wishlist isolation. The initial new reservation fixture read stale JPA-managed inventory after JDBC updates; clearing the fixture persistence context fixed that test setup before the passing rerun. Scoped Spotless and `bootJar` passed. Tests used a temporary local PostgreSQL database, removed afterward, with external providers/email disabled.
- Frontend verification passed **45 distinct tests across six files**: an initial 43-case run covered cards, featured/bestseller/special sections, wishlist hearts and the account wishlist; two additional card cases passed in the final 20-case card suite. Selection, discounts, explicit-choice guards, sold-out recovery, correct IDs/quantities, pending-command locks, failure retry, exact wishlist SKU, stock refresh, product identity reset and distinct accessible selector IDs are covered. TypeScript/Vite build and scoped lint passed with zero lint errors/warnings; existing Sass notices remain. A redundant overlapping build was stopped while the verification runners were slow; the final build completed successfully.
- Read-only inspection confirmed the running Crusher API has two variants but no `variantOptions` field. Rebuild/restart the backend and refresh the frontend for the inline selector to appear. No new migration is required. Both READMEs, architecture decisions, API/admin notes and this tracker describe the contract. No live cart/order/payment/provider mutation was performed. Browser visual acceptance remains unverified because no browser connection is available.

### Shared product families and complete variant content - 2026-11-08

- Owner-approved model: shared product name/category/brand, optional common overview, GST classification, SEO and reviews; independently owned variant descriptions, primary/additional images, list/selling prices, inventory and shipping. A single sellable item uses the same model. Variant workspaces expose readiness, status, explicit copying, duplication with a fresh SKU/zero stock, per-variant preview and validation links.
- Additive V51 copies the existing presentation to variants without changing SKU IDs, stock, reservations, price overrides or commercial snapshots. Product adoption is explicit. Backend capability checks prevent modern writes from being silently accepted by an older service; older writers cannot overwrite adopted products. Variant-only saves advance the product version after validation succeeds.
- Draft/archived variants are excluded from public options, search, price calculations, homepage merchandising, cart additions, checkout and wishlist saves. Published variants need their own complete content, both prices and measurements. Draft addition does not interrupt an already live complete SKU. Public database media requires an eligible reference; cart/wishlist projections and selected storefront views use the exact variant's image and prices.
- Frontend verification: 141 distinct focused cases across eleven files passed across the regression and editor/API reruns. The initial broad run encountered worker startup/time-limit failures under local load; the editor/API rerun with a longer bounded timeout passed all 36 cases; a separate delayed-upload race check also passed. Production build passed. Scoped lint has no errors; the new workspace components have no warnings. Existing editor/effect/library lint and Sass notices remain.
- Backend verification: 196 distinct cases passed across the broad regression and focused follow-up. The 180-case run exposed one double-version increment; the final 69-case catalog/publication/archive/mutation/migration follow-up passed after the correction, including 16 additional archive/mutation cases. Scoped Spotless and bootJar passed. Earlier environmental Gradle cache/class-output problems and fixture stock/additive-schema comparisons were resolved. Tests used disposable local databases, removed afterward, and disabled external providers. Browser visual acceptance remains unverified because no browser connection is available. No deployment, application-data migration or provider/configuration change was performed.
- Both application READMEs, API/admin notes and architecture decision 17 describe the model and backend-first V51 rollout. See [Variant content](VARIANT-CONTENT.md).

## Stage 3 — Security, reliability, deployment, and disaster recovery

Status: **Not started**

- [ ] Complete production CORS/cookie/CSRF/header, rate-limit, privacy, dependency/security scan, and authorization review.
- [ ] Complete durable outbox processing, external dependency timeouts, alerts, runbooks, and failure drills.
- [ ] Add production-matching CI/CD, container images, infrastructure configuration, staging smoke tests, and rollback evidence.
- [ ] Demonstrate encrypted backup/PITR restore against approved RPO/RTO and record the DR drill.

## Launch blockers

- Admin/tax validation of GST calculations and real product classifications/rates remain unresolved. Synthetic demo fixtures and the generic, automatically approved normal-profile V32 seed mappings do not establish correct product HSN assignments or business approval.
- Real seller legal name/address/GSTIN and approved invoice numbering/sample outputs remain required before enabling document issuance. Automated sample generation does not establish production tax/finance acceptance.
- Shipping follows a provisional composite-supply rule with proportional line allocation. Confirm it against actual seller/carrier contracts before production use.
- Production hosting, secret management, notification provider, and operational owner are undecided.
- Privacy/PII retention, deletion requirements, and their accountable owner are not decided.
- Razorpay test/live credentials and dashboard webhook configuration are not supplied in this repository; no credentials or account/UPI details belong in the application database.
- Real-provider delivery/recovery and finance/tax approval remain Stage 1 gates; Stage 2 operations and Stage 3 production/DR gates also remain outstanding.
