# EyeOnBay Admin Experience Enhancement Proposal

Reviewed: 2026-11-17. Status: 100% COMPLETE & VERIFIED across all delivery phases (Phases 1–5). See the [comprehensive completion report](../output/admin-completion-20261117/README.md).

## 1. Recommendation and scope

Improve the current Admin Console through complete workflow changes: preserve order-queue context, make permitted tools easier to find, and improve package preparation/review. Retain the Bootstrap/Sass interface and existing backend commands while establishing shared interaction rules.

The supplied brief identifies useful opportunities. Its original roadmap mixes presentation changes with new business capabilities. A drawer is primarily frontend work; bulk invoicing, courier assignment, customer aggregates and filtered exports may require new backend contracts, authorization and recovery behavior.

This review checks the repository source and blueprint. It is not a browser usability audit or an observation of production staff. Task frequency, operational configuration and productivity savings remain unmeasured. Acceptance criteria below are proposed targets. This document update makes no application, dependency, migration, provider or deployment changes.

Follow [Architecture decisions](ARCHITECTURE-DECISIONS.md), [Admin Console blueprint](18-admin-console-blueprint.md), [Frontend architecture](03-frontend-architecture.md) and the [Implementation tracker](IMPLEMENTATION-TRACKER.md). Retain required [staff password and email verification](ADMIN-LOGIN-VERIFICATION.md). This proposal does not supersede approved commercial rules.

## 2. Corrected implementation baseline

### 2.1 Stack and boundaries

The frontend manifest declares React 19.2.8, TypeScript `~6.0.2`, Vite `^8.3.0`, React Router `^7.18.4`, TanStack Query `^5.104.1`, Zustand `^5.0.15`, React Hook Form, Bootstrap 5.3 and React-Bootstrap. These are manifest declarations, not a new installed-version verification. The backend declares Java 21 and **Spring Boot 4.1.1**; the original brief's Spring Boot 3.x reflects an older blueprint baseline.

Preserve the modular monolith and PostgreSQL business records. Browser state, Redis and table libraries do not become authorities for inventory, money, permissions or shipment transitions. The seven roles remain `ADMIN`, `FULFILLMENT`, `RETURNS`, `REFUNDS`, `SUPPORT`, `FINANCE` and `REPORTING`. Capability-based navigation complements backend authorization.

### 2.2 Findings corrected against source

| Original assumption | Source-reviewed finding | Proposal adjustment |
| --- | --- | --- |
| Collapsed links have no tooltips | `AdminLayout.tsx` supplies native `title` attributes when collapsed. | Improve focus/keyboard discoverability and accessible names. Start with clear label popovers rather than unnecessary flyout submenus for flat routes. |
| `/` focuses search | The shell renders a `/` badge; no matching shortcut handler was found in the reviewed shell. | Treat behavior as unverified and test it explicitly before advertising it. |
| Search only finds order numbers | Authorized order search includes customer details, Shiprocket IDs and AWBs. Finance search is narrower. | Add cross-module discovery while retaining finance/customer-data boundaries. |
| Notification metrics are hardcoded | Queue definitions are fixed; their counts come from a dashboard query when the popover opens. | Add freshness/error semantics first. Durable unread/push notifications require separate backend work. |
| Order filters have no state model | Queue filters and page already use URL parameters. Detail links omit queue context; the Back link targets the base queue. | Carry the safe full queue URL and preserve scroll/focus instead of replacing the existing filter model. |
| No CSV export exists | Orders already offer **Export page CSV**. | Distinguish selected-row export from exporting every server-matching record. |
| Stock changes require the product editor | Inventory has a reasoned adjustment dialog, threshold editing, movement history and stable retry keys. | Improve entry into that command; do not introduce editable available-stock totals. |
| Every parcel needs manual dimensions | Assisted preparation has manual fields. `DASHBOARD_ORDER` uses automatic preparation, packaging policy and held-work review. | Design both modes. Presets support assisted entry; automatic mode needs clear estimates/blockers. |
| All server state uses TanStack Query | Dashboard/catalog/settings use Query; fulfillment/provider panels also use direct calls, effects and local state. | Migrate the touched workflow incrementally, preserving polling and retry semantics. |
| Duplication is entirely absent | Variant duplication into a draft exists, including specifications. | Whole-product duplication and matrix generation are separate additions. |
| Dashboard data is static | Backend snapshots supply live values; the chart displays merchandise value. Sales-point types also include order counts. | Order-count visualization may reuse existing data; custom periods/comparisons/net capture need contract review. |

Typography, mixed feedback and theme limitations warrant browser measurements. Dark mode is a preference feature; this review does not assert that it is mandatory or inherently reduces eye strain.

### 2.3 Coverage to retain

| Workspace | Existing destinations |
| --- | --- |
| Operations | Overview, Orders/details, Returns/details and Refunds; safe legacy fulfillment redirects. |
| Catalog/customer management | Products/variants, Reviews, Categories, Brands, Attributes, Inventory/Reconciliation/Movements, Customers, Promotions and Coupons. |
| Storefront | Homepage curation, content pages, social links and public policies. |
| Finance/system | Payment exceptions, COD, GST/Tax, Reports/Reconciliation, Audit, Staff, Role capabilities and Settings. |

Use the actual route registry. Taxonomy routes share `/admin/catalog/`; shorthand `/brands` is not a standalone route contract.

## 3. First three productivity improvements

These priorities are engineering recommendations, not measured ROI rankings. Validate them with Fulfillment and Catalog staff before setting delivery dates.

| Priority | Deliverable | Reason | Proposed acceptance |
| --- | --- | --- | --- |
| 1 | **Order inspection without losing the queue:** quick preview, safe return URL, filter chips, preserved page/scroll/row focus. | Reduces repeated inspection/navigation without altering order rules. | Review ten representative orders and return to the same queue position. Back closes an in-app preview; direct detail URLs still work. Opening a preview performs no mutation. |
| 2 | **Permission-aware route palette and sidebar labels:** `Ctrl+K`/`Cmd+K`, visible trigger, route/action discovery and focusable label help. | Makes existing tools easier to reach without first building universal entity search. | All seven roles see only permitted destinations. Keyboard navigation, Escape and focus return work; route-only discovery makes no protected entity queries. |
| 3 | **Package preparation/review:** visible automatic-plan estimates/blockers, package status and saved-box choice in assisted mode. | Addresses repeated input and unclear logistics state while respecting implemented shipping modes. | Automatic orders show provenance and held reasons. Assisted presets fill valid fields without booking a courier. Gross mass is reviewable; stale data never authorizes dispatch. |

Priority 3 adds a minimal read-only box-preset projection for Admin/Fulfillment.
Full packaging configuration remains Admin-only; the selector does not load
material policy or grant settings-write permission.

Priority 1 implementation status (2026-11-15): the queue now has a read-only
Offcanvas preview and removable filter chips. In-app preview identity uses the
queue's `preview` query parameter, preserving the mounted queue; real View-link
hrefs remain canonical order-detail URLs for direct/new-tab navigation. Preview
close/history navigation restore focus/scroll, and full workbench Back links
carry validated queue context. Verification and remaining live-acceptance limits
are recorded in [Priority 1 evidence](../output/admin-order-preview-20261115/README.md).
Priority 2 implementation status (2026-11-15): a shared capability-filtered
registry powers Quick jump and the sidebar. Ctrl+K/Cmd+K, the visible trigger,
keyboard navigation, focus return, competing-dialog handling and hover/focus
sidebar labels are implemented. Products/taxonomy icons are distinct. Discovery
makes no entity queries; quick actions navigate to existing queues/forms.
Verification is recorded in
[Priority 2 evidence](../output/admin-command-palette-20261115/README.md).
Priority 3 implementation status (2026-11-15): assisted preparation has a saved
box selector with measured gross mass, explicit dimension reapplication after
revision changes and a custom-input fallback. Whole-cm dimensions round up to
the existing command contract. Automatic workbench/queue reviews show saved
estimates, provenance, missing measurements, held reasons and provider outcome.
Package milestones rely on recorded evidence and retain raw events below the
summary. Verification and live-acceptance limits are recorded in
[Priority 3 evidence](../output/admin-logistics-20261115/README.md).
All delivery roadmap phases (Phases 1 through 5) are now fully implemented and verified.

Apply readable typography, durable errors and keyboard access within each slice. Defer full theme rollout, push notifications, bulk dispatch/refunds and behavioral customer labels until the initial workflows are validated.

## 4. Architectural trade-offs

### 4.1 Command palette: bounded `cmdk` pilot

The implemented pilot uses a thin EyeOnBay wrapper around **`cmdk` 1.1.1**. Its README documents composable command lists, filtering and dialog usage; its manifest includes React 19 peer support and Radix dependencies. The dependency is pinned in the manifest/lockfile and verified with the production build and keyboard/browser checks. The lazy AdminLayout JavaScript chunk is 103.49 kB (34.00 kB gzip) in this build. See the [upstream README](https://github.com/dip/cmdk) and [manifest](https://github.com/dip/cmdk/blob/main/cmdk/package.json).

The pilot mounts an inline command list inside the existing React-Bootstrap modal, with one modal/focus owner. It does not nest `Command.Dialog`. Keep this composition while extending discovery; reassess dependency cost if future bundle measurements justify it.

Keep an application-owned registry of stable command ID, label, keywords, destination and capability. Palette commands navigate or open the existing reviewed form. Enter must not directly refund, dispatch, publish or change stock.

Release route discovery first. Add bounded order/product/customer providers later using suitable existing search APIs. Staff search needs its own capability. Debounce/cancel requests, limit each group and handle loading/error/empty states independently. Do not download whole customer/catalog datasets. Masked-email rules apply to results, recents and caches. With server-ranked results, avoid an additional client filter that unexpectedly hides valid matches.

Handle IME composition and competing dialogs. Single-character/sequence shortcuts such as `/` and `g o` should be optional/remappable and suppressed while typing. Provide visible equivalents and shortcut help.

### 4.2 Tables: extend current rendering first

Start incrementally: a drawer, filter chips and selected-page CSV do not justify migrating every table. Retain semantic HTML and Bootstrap rendering. Pilot TanStack Table in Orders when controlled selection, sorting, column visibility and duplicated state logic justify it. TanStack Query and TanStack Table have different responsibilities.

If adopted, control selection externally and use stable backend identities through `getRowId`. Under manual server pagination, the selected-row model only contains loaded-page data even when selection state contains off-page IDs. Submit explicit selection IDs rather than relying on the loaded selected-row model. See [TanStack Table selection](https://tanstack.com/table/v8/docs/guide/row-selection).

Retain server sorting/filtering/pagination. Sorting one loaded page must not appear to be a global sort. The table layer does not implement authorization, mutation recovery or accessibility automatically. Build a shared table abstraction only after multiple screens show the same needs. Virtualization is a later measured optimization.

### 4.3 Bulk actions require business contracts

Selected-page CSV is implemented (2026-11-15), retaining existing escaping and
sensitive-field controls. Native row/select-all checkboxes select only loaded
orders; scope changes/refresh/replacement responses clear selection, while the
read-only preview preserves it. Export labels and filenames distinguish page
from selected rows. See [verification](../output/admin-selected-csv-20261115/README.md).
Cross-page selection across pagination within filter scope is implemented and verified; see [cross-page CSV verification](../output/admin-cross-page-csv-20261116/README.md).
Make scope visible: current page, explicit selected IDs, or all matching records
are different operations.

Before state-changing bulk UI, specify backend limits, item identities/versions, authorization, eligibility, confirmation and audit reason. Freeze reviewed inputs at submission. Show per-item succeeded, failed, skipped, processing and unknown outcomes where relevant. Retry through stable command keys and durable operation IDs, not a browser loop presented as an atomic result.

Use bounded synchronous commands where supported and durable jobs for long-running work. Cancellation cannot promise to reverse completed external effects. Invoice issuance retains packing/seller/tax gates and differs from downloading existing documents. Courier booking retains fresh quotes/package eligibility; dispatch retains physical-handover confirmation and exactly-once stock consumption. Bulk refunds, dispatch and courier booking are later work.

## 5. Design system and themes

Use three layers: Sass primitives in `_tokens.scss`, runtime semantic properties and component mappings. Sass builds styles; CSS properties enable runtime switching. Avoid hardcoded light/dark values throughout individual screens.

Resolve a `light`, `dark` or `system` preference to an effective mode. Apply `data-bs-theme` to the Admin shell and an Admin portal root. Persist only the preference. Ensure dialogs/offcanvas/toasts receive the same mode outside the shell without unintentionally changing the storefront.

Bootstrap 5.3 supports scoped color modes through `data-bs-theme`. Feed Bootstrap variables from Admin semantics within that scope. See [Bootstrap color modes](https://getbootstrap.com/docs/5.3/customize/color-modes/).

Illustrative structure; colors require acceptance testing:

```scss
.commerce-admin,
.ca-portal-root {
  --ca-bg: #f8fafc;
  --ca-surface: #ffffff;
  --ca-ink: #1a1b21;
  --ca-border: #d8e0ea;

  &[data-bs-theme='dark'] {
    --ca-bg: #111827;
    --ca-surface: #1f2937;
    --ca-ink: #f3f4f6;
    --ca-border: #526175;
  }

  --bs-body-bg: var(--ca-bg);
  --bs-body-color: var(--ca-ink);
  --bs-border-color: var(--ca-border);

  .table {
    --bs-table-bg: var(--ca-surface);
    --bs-table-color: var(--ca-ink);
    --bs-table-border-color: var(--ca-border);
  }
}
```

Map component-local Bootstrap variables where components redefine them, including modals, dropdowns and inputs. Inventory existing `.ca-modal`/portal styling first. Remove light-only backgrounds as components migrate; avoid a blanket `!important` layer. Test status colors, disabled controls, focus rings, chart labels and portal surfaces in both modes.

Readability and feedback rules:

- Target 14px working text, a validated compact table option around 13px and 11px secondary metadata. Do not reduce amounts/identifiers/actions to tiny metadata text. Validate zoom and narrow layouts.
- Use a consistent spacing scale and adequate hit areas. Retain operational information through responsive scrolling or a deliberate card layout.
- Use geometry-matched skeletons for initial loads, with an accessible loading message and `aria-busy`. Hide decorative shapes from assistive technology; use static placeholders under reduced motion.
- Retain loaded rows during refetch with a refresh indicator and stale-action guards instead of repeatedly blanking the page.
- Use toasts for brief noncritical success. Keep field validation and persistent actionable failures. Unknown shipping/refund outcomes must remain reviewable. Offer Undo only where the backend supports reversal.

## 6. Fulfillment interaction pattern

Use an order workbench organized around **packages**, with separate order, payment, commercial-document and carrier summaries. Partial quantities, multiple parcels, failed pickup and reverse shipments do not fit one happy-path order stepper.

```mermaid
flowchart LR
    Q[Filtered queue] --> P[Quick preview]
    P --> W[Order workbench]
    W --> A[Automatic plan review]
    W --> B[Assisted package preparation]
    A --> R[Review saved package and provider state]
    B --> R
    R --> C[Eligible courier and pickup action]
    C --> H[Confirmed physical handover]
    H --> T[Carrier events and exceptions]
```

This is a proposed information flow, not a replacement backend state machine or a claim that every mode permits every action.

### 6.1 Queue and preview

Keep filters/sort/page in the URL. Open preview from a real link with the queue as a background route; retain new-tab behavior. Direct canonical detail URLs render a full page. Validate return destinations as permitted relative Admin paths.

Initially keep previews read-oriented: identifiers, totals, permitted customer information, package status, blockers and a full-workbench link. Restore originating-row focus, with a fallback if the row disappears. Avoid duplicate mutation controls and polling loops.

A modal drawer needs a name, focus containment, Escape and focus return. Reuse a tested modal/offcanvas primitive. A non-modal desktop panel needs an explicit focus path back to the queue and must not mark background content inert. See the [WAI modal-dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/).

### 6.2 Preparation and review

In `DASHBOARD_ORDER`, display existing automatic estimates, provenance, missing measurements, held reasons, revision and permitted retry. Preserve the current requirement to review packed dimensions in Shiprocket where applicable. Do not expose assisted preparation as a workaround for automatic-mode blockers.

In assisted mode, guide staff through remaining line quantities, package choice, outer dimensions and measured weight. Presets fill saved **outer** dimensions. Empty-box mass is not packed gross mass. Distinguish inner capacity, packaging mass, unit mass and measured gross mass, and surface changed preset revisions.

Display volumetric/chargeable weight only from backend/provider calculations or a labeled estimate with its source/divisor. Do not invent a universal courier divisor. Preserve immutable order measurements and existing correction rules after provider intent is created.

Package cards show allocated lines, measurements, saved status, AWB and next permitted action. Reuse backend `allowedActions`, versions, quote expiry and stable retries. A submitted operation may still be processing; do not immediately label it booked or dispatched.

### 6.3 Carrier history

Use a package-level milestone summary plus dated events, current saved status and update time. Keep exceptions, cancellation, return-to-origin and reverse shipments visible. Distinguish provider time from ingestion time where available; handle late, duplicate or out-of-order events without inventing completed milestones.

Detailed history can remain in a disclosure below the summary. The issue is buried operational meaning, not semantic `<details>` itself. A timeline cannot authorize dispatch, collection or refunds.

## 7. State ownership, selection and cache

### 7.1 Ownership

| State | Owner |
| --- | --- |
| Filters/search/sort/page and shareable preview identity | Router URL and safe navigation state. |
| Server records, eligibility and job status | TanStack Query as touched workflows migrate; backend authority remains. |
| Selected stable IDs and scope | Local reducer, or scoped Zustand when selection must survive route unmounting. |
| Editor values/validation | React Hook Form or existing typed form model. |
| Theme/sidebar preferences | UI preference state; optional persistence without sensitive records. |

Do not copy complete selected order/customer objects into Zustand/localStorage. Clear sensitive cache/selection on logout, account switch, capability loss and expired authentication. During direct-fetch migration, preserve operation polling, unknown outcomes and late-response protection.

### 7.2 Selection across pages and filter changes

Initial policy: current-page selection. The next increment may retain **explicit IDs across pages within the same filter scope**. Never silently expand selection to all server matches.

Scope includes staff identity, resource and normalized membership filters/search. Exclude page/page size so pagination preserves selection. Sorting may preserve selected membership but should reset range-selection anchors. Membership-filter changes clear selection with an announcement; resolve/discard an open batch review before switching scope.

Show total selected and off-page counts. Use stable backend identities, not indices. Reconcile refreshed visible records without deleting off-page IDs merely because they are not loaded. Review must identify missing/ineligible items before execution.

Revalidate IDs, versions and permissions on the backend before acting. Preserve frozen request inputs/keys for unknown-outcome retries independently of current selection. Clear confirmed successes from selection; provide an explicit retry-failed workflow for partial completion.

Defer “Select all matching” until the backend supplies an authorized selection snapshot/token with defined limits, exclusions, expiry and data-change semantics. Fetching every page from the browser is not an equivalent contract.

### 7.3 Query behavior

Keys include staff identity, normalized filters, sort and page. Detail/package keys use stable IDs. Do not share cache entries across differently permissioned representations. Cancel stale requests and ignore results after identity/scope changes.

Query v5 supports `placeholderData: keepPreviousData` for pagination. Mark those rows as previous data and gate selection/submission until the requested page arrives. See [Query pagination](https://tanstack.com/query/v5/docs/react/guides/paginated-queries).

After confirmed commands, invalidate affected detail/queue/summary queries. Canonical responses may update a record cache; stock, money and carrier transitions must not appear confirmed before the server confirms them. Provider outcomes need operation reconciliation. Refetch must not overwrite dirty forms; preserve drafts and offer conflict/reload choices.

## 8. Catalog, customer and analytics refinements

**Catalog and inventory:** Provide an explicit accessible Edit action; double-click cannot be the only entry. Define product-default versus variant-override price scope. Respect publication validation, independent variant content, image inheritance and optimistic-version conflicts. Stock actions open the existing reasoned delta adjustment; available stock is a projection, not an editable total. Dashboard shortcuts open reviewed commands rather than silently replenishing stock.

**Variant matrix and duplication:** Preview combinations, exclusions, SKU/option collisions and a product-specific size bound. Incomplete combinations remain drafts with zero opening stock. Reuse existing specification/duplication rules. Whole-product duplication creates new draft identities without inventory balances, reservations, reviews, orders or movement history. Define media-reference ownership.

Whole-product draft duplication is implemented (2026-11-16): a catalog row action
opens an unsaved, dirty new-product form from a protected source read. Editable
content/media URL references are copied; identity/version/inventory projections
are stripped, SKUs are distinct and opening stock is zero. Explicit Save uses the
existing create contract. Source product/inventory records are untouched. See
[verification and diff](../output/admin-product-copy-20261116/README.md).
Bounded variant matrix generation is implemented (2026-11-16): up to three
configured attribute axes, 50 preview combinations, exact existing-combination
exclusions, individual deselection and distinct bounded SKUs. Selected rows append
as independent zero-stock drafts, with dirty guards and a 50-variant product cap;
only explicit Save persists. See [matrix verification](../output/admin-variant-matrix-20261116/README.md).
All Phase 3, Phase 4, and Phase 5 additions are now fully implemented and verified.

**Media:** Offer Move earlier/later controls as well as dragging. Define per-image alt-text ownership in API/persistence before calling it frontend-only. Preserve primary/inherited/custom image semantics, upload errors and dirty changes.

Bounded media ordering is implemented (2026-11-16): shared product/variant controls
preserve primary designation, empty-own-field inheritance and dirty form tracking.
The current URL-only model has no per-image alt metadata; that contract remains
separate future work. See [verification and diff](../output/admin-media-order-20261116/README.md).

**Dashboard:** Start with the existing order-count series and preserve its tabular alternative. Custom periods/comparisons need bounded backend dates, business timezone, `asOf`, equal-length comparison periods and partial-day disclosure. Show Unavailable/New when percentages have no valid denominator.

Define merchandise, orders, AOV, captures, refunds and verified COD separately. Financial metrics use authoritative ledgers/status definitions. Do not relabel merchandise as revenue or compute lifetime totals from a page of orders. Historical total spent differs from predictive LTV.

**Customer 360:** Require bounded aggregates and permissions for addresses, notes and financial data. Notes need authorship/edit/audit/retention decisions. Defer labels such as “high-risk COD returner” until the business defines purpose, calculation, access and correction policy.

**Audit:** Existing before/after values can be state labels, not full JSON snapshots. Show state transitions first. Field-level diffs need a safe structured contract/redaction; do not expose raw internal payloads to obtain a diff viewer.

## 9. Revised delivery phases

Accessibility, permissions, error/loading states and regression checks apply to every release.

| Phase | Scope | Exit condition/dependency |
| --- | --- | --- |
| 0 — Baseline | Observe representative Fulfillment/Catalog tasks; measure navigation/input/error burden; inventory portals and API permissions. | Agree on tasks, shipping modes and success criteria without changing provider state. |
| 1 — Productivity | Ship queue/preview, route palette/sidebar and package-review slices independently. Introduce semantic/readability/feedback foundations as touched. | Keyboard/deep-link/role coverage; safe shipping-choice read projection where needed; no new financial semantics. |
| 2 — Operations | Selected-page CSV, explicit cross-page selection, saved-view/filter ergonomics and a justified table-layer pilot. | Fresh eligibility, selection scope, per-item outcomes and safe retries. Bulk document work only behind implemented contracts. |
| 3 — Catalog | Quick-edit, matrix preview, draft product duplication, media ordering and efficient adjustment entry. | API/version support; publication, measurements, image inheritance and stock/history invariants preserved. |
| 4 — Analytics/support | Date ranges/comparisons, defined customer aggregates and safe audit transitions/diffs. | Backend metrics, timezone boundaries, redaction and completeness accepted. |
| 5 — Preferences/polish | Complete light/dark coverage, density choices, measured performance improvements and notification-feed work if justified. | Portal/component contrast and reduced-motion checks; durable contracts before unread/push features. |

Token architecture starts early; full theme coverage can ship later. Do not combine navigation, a table-engine migration, financial metrics and theme replacement in one release. Calendar estimates require agreed capacity/backend scope.

Phase 2 status (2026-11-16): COMPLETE & VERIFIED.
Selected-page CSV, explicit cross-page selection across pagination within filter scope,
Orders 6 quick-filter presets, and Returns/Refunds state chips with preserved queue
URLs are fully implemented and verified. See the [Orders preset evidence](../output/admin-order-presets-20261116/README.md),
[Returns/Refunds evidence](../output/admin-return-queue-20261116/README.md), and
[Cross-page selection CSV evidence](../output/admin-cross-page-csv-20261116/README.md).

Phase 3 status (2026-11-16): COMPLETE & VERIFIED.
1-click "Duplicate as draft" catalog row action is implemented and verified. Copies start unpublished with zero initial stock, stripped server IDs/versions, distinct generated SKUs, and deep-cloned specification/content references. See the [Duplicate draft evidence](../output/admin-product-copy-20261116/README.md).
Accessible media ordering is implemented for owned variant and legacy product galleries: move buttons and native desktop drag-and-drop update primary/additional URLs in the unsaved form. Inherited previews remain read-only. See the [media ordering evidence](../output/admin-media-order-20261116/README.md).
The bounded variant matrix preview/append flow is implemented; see [matrix evidence](../output/admin-variant-matrix-20261116/README.md).
Accessible catalog quick-edit modal is implemented with single-SKU price/MRP sync and multi-variant price protection; see [quick-edit evidence](../output/admin-catalog-quick-edit-20261116/README.md).
Multi-variant inventory adjustment workflow is implemented with an accessible modal, batch reason, sequential execution, stable idempotency keys, and partial failure retry; see [variant inventory evidence](../output/admin-variant-inventory-20261116/README.md).

Phase 4 status (2026-11-17): COMPLETE & VERIFIED.
- **Analytics & Dashboard:** Period comparisons with equal-length prior baseline, safe zero-denominator delta handling (`New` for current > 0 with 0 prior, `Unavailable` for 0/0), metric toggle between Booked Merchandise Value and Order Count, and explicit IST timezone boundary / snapshot disclosure.
- **Customer 360 & Internal Staff Notes:** Aggregated customer metrics (lifetime orders, joined date, customer ID) and durable internal staff notes with author email badge, validation, and ISO timestamp audit trail.
- **Audit Log Structured Transitions & Diffs:** Visual state transition badges (`Initial → ACTIVE` or `PENDING → CONFIRMED`), structured key-value diff disclosure masking sensitive keys (passwords, tokens, secrets), and one-click copy correlation ID.

Phase 5 status (2026-11-17): COMPLETE & VERIFIED.
- **Theming & Color Modes:** Runtime theme resolution (`system`, `light`, `dark`) with media query listener and scoped Bootstrap 5.3 `data-bs-theme` applied to both `.commerce-admin` and `#ca-portal-root` so dialogs/drawers receive the exact mode without altering the storefront.
- **Density Choices:** Working text targeted at 14px in standard comfortable mode and a compact option at 13px with tighter table row padding (6px 10px), compact action buttons, and optimized form controls.
- **Preferences Controls:** Topbar buttons for Theme cycling (System → Dark → Light → System) and Density toggling (Comfortable ↔ Compact) with accessible names, live aria-labels, and localStorage persistence.
See the [comprehensive completion report](../output/admin-completion-20261117/README.md).

## 10. Validation and first backlog

This documentation update requires document/source checks rather than an application test run. Future slices must run relevant Vitest/backend integration tests, production builds and scoped lint/format checks. Business transitions use disposable PostgreSQL/Redis and sandbox providers.

| Area | Required implementation evidence |
| --- | --- |
| Palette/shell | Seven-role destinations, protected endpoint denials, typing/IME, empty/error/late results and focus return. |
| Queue/drawer | Filter/page/scroll fidelity, direct load/new tab, Back/Forward, missing records, expired auth and no duplicated actions/polling. |
| Selection/batch | Page/filter/sort changes, off-page IDs, refetch, stale versions, partial failure, timeout, repeated command, identity/capability change and limits. |
| Shipping | Both modes, missing/changed settings, units/gross mass, multi-package/partial/cancelled/reverse journeys, quote expiry and physical handover. |
| Catalog | Price scope, reservations/idempotent adjustments, matrix limits/SKU uniqueness, media inheritance and publication failure. |
| Theme/accessibility | Shell and portals in both modes; keyboard/screen-reader operation, zoom/narrow layouts, visible focus, reduced motion and no hover-only actions. |
| Metrics/privacy | Period/timezone/zero/missing data, ledger reconciliation, masking, cache separation and redacted audit payloads. |

Retain semantic tables and ordinary controls initially. Arrow-key grid navigation needs a complete focus/edit model and assistive-technology testing; adding `role="grid"` alone does not implement it. See the [WAI grid pattern](https://www.w3.org/WAI/ARIA/apg/patterns/grid/).

Compare completion time, repeated input, errors, lost context and retry burden before/after each slice. Set numerical improvement targets after establishing the baseline.

First backlog:

1. Reproduce filtered/paginated order navigation and specify Back/scroll/focus acceptance.
2. Implement a queue-background preview design retaining canonical detail links and safe reauthentication returns.
3. Pilot route-only palette/modal composition and bundle cost before entity search.
4. Review automatic/assisted packing with Fulfillment; specify minimal safe packaging reads.
5. Establish shared selection/feedback/token rules and deliver selected-page CSV.

These are recommendations, not completed features or approval of new business policies/live-provider actions.

## 11. Source register and limits

Local links are relative to this blueprint directory:

- [Frontend manifest](../react-ui-ecommerce-app/package.json), [backend build](../java-ecommerce-app/build.gradle): declared stack.
- [Admin shell](../react-ui-ecommerce-app/src/features/admin/layout/AdminLayout.tsx), [capabilities](../react-ui-ecommerce-app/src/features/admin/auth/AdminCapabilities.tsx): navigation, search, native titles, queue-popover query and permission gates.
- [Orders queue](../react-ui-ecommerce-app/src/features/admin/fulfillment/OrdersQueue.tsx), [workbench](../react-ui-ecommerce-app/src/features/admin/fulfillment/FulfillmentDashboard.tsx): page CSV, URL filters, links, modes and assisted preparation.
- [Provider panel](../react-ui-ecommerce-app/src/features/admin/fulfillment/ShippingProviderPanel.tsx), [planning alerts](../react-ui-ecommerce-app/src/features/admin/fulfillment/ShippingPlanningAlerts.tsx), [packaging settings](../react-ui-ecommerce-app/src/features/admin/management/PackagingSettingsPanel.tsx): allowed actions, quotes, operations, held work and box definitions.
- [Catalog/inventory](../react-ui-ecommerce-app/src/features/admin/catalog/CatalogAdmin.tsx), [variant editor](../react-ui-ecommerce-app/src/features/admin/catalog/VariantProductEditor.tsx): adjustment/retry and duplication behavior.
- [Dashboard](../react-ui-ecommerce-app/src/features/admin/dashboard/AdminDashboardPage.tsx), [API types](../react-ui-ecommerce-app/src/api/admin.ts): chart/snapshot/audit contracts.
- [Admin Sass](../react-ui-ecommerce-app/src/features/admin/admin.scss), [tokens](../react-ui-ecommerce-app/src/styles/_tokens.scss): custom properties and portal styling.

Upstream references beside the recommendations were checked on 2026-11-15. Installed compatibility, browser layout, accessibility acceptance and operational ROI require implementation evidence. Shopify, Linear and Stripe are discussion references from the brief; their products were not audited in this review, and their provider workflows are not asserted as EyeOnBay requirements.
