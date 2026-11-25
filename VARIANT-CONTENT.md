# Shared products and complete sellable variants

Owner-approved implementation, 2026-11-07. Supersedes the shared content and
price-override authoring model for products saved through the new editor.

## Ownership and Admin workflow

The product owns name, category, brand, GST
classification, SEO, reviews and overall publication. Each variant owns its SKU,
option attributes, description, primary image, ordered additional images, selling
price, list price, stock and shipping measurements. A product with one sellable
item uses the same model with one variant; there is no separate parent SKU form.

Owner-approved simplification (2026-11-25): Common overview is removed from the
supported Admin form. Existing top-level description text remains in form defaults,
save payloads and storage for compatibility; it is not copied into variant content
or displayed on modern product pages. Legacy products/editors retain their shared
description behavior. No schema or API contract changes are required.

Admin navigation is Product details, Sellable item/Variants, SEO and Publication.
The variant overview shows image, name, SKU, price, availability, status and
missing fields. Its selected workspace contains Details, Images, Pricing,
Inventory and Shipping. Images can be uploaded, reused explicitly, promoted to
primary, reordered or removed. Description copying is explicit. Duplicating a
variant copies content/attributes/measurements into independent fields, clears
its identity and SKU, resets stock to zero and starts in DRAFT. Existing SKU stock
is adjusted only through the audited Inventory workflow.

The bounded Admin matrix generator (2026-11-16) accepts up to three existing,
active attribute axes and 50 combinations per preview. Enter names or slugs and
comma/newline-separated values; configured allowed values are still enforced.
Empty/duplicate values and repeated axes are rejected. The preview excludes
exact existing nonempty attribute sets, including archived variants, and allows
individual checkbox exclusions. All rows count toward the existing 50-variant
product limit. Generated names and SKUs fit current contracts; SKU collisions
within the product/batch receive bounded suffixes. Cross-product uniqueness is
validated on Save by the backend.

Appending creates independent DRAFT variants with zero opening stock, no server
identity/balances and no assumed prices/content/measurements. Empty media follows
the established main-item image fallback. The new rows are dirty form state,
remain editable across tabs and do not persist until explicit Save. Preview and
Cancel do not dirty the form. Current form attributes, SKU collisions, configured
choices and remaining capacity are rechecked before insertion. See
[matrix verification](../output/admin-variant-matrix-20261116/README.md).

Variant statuses are DRAFT, PUBLISHED and ARCHIVED. PUBLISHED means eligible for
sale only while the parent product is also published. Drafts require a name and
unique SKU, but can omit content, prices and measurements. A PUBLISHED variant
requires its own description, an effective primary image, positive selling price, list price
at least selling price, and complete positive unit measurements. Additional
images are optional. At least one PUBLISHED variant is needed to publish the
family. A new incomplete DRAFT does not block an already complete live SKU.

### Primary variant and customer display order (owner approved, 2026-11-19)

The variant overview has a primary-variant radio selection and Move earlier /
Move later controls. The primary supplies the product's default presentation and
the shared image source. Display order is independent: moving a variant does not
change the primary, and selecting a primary does not move it. Both are dirty
draft changes requiring Save. Selection follows SKU identity while editing,
renaming and moving; duplicate product drafts preserve both settings.

Only published variants appear publicly, in their saved relative order, across
product details, quick-add selectors and shared catalog/homepage projections.
Multi-variant products continue to require an explicit customer choice. When the
primary is unavailable for publication, the first published variant in display
order represents the family. Changing the primary changes dynamically inherited
images; custom images remain owned. A new primary must supply its own images
when published variants depend on it. Existing publication validation applies.

Modern saves accept optional `primaryVariantSku` and `variantOrder` (a complete,
unique ordered list of the submitted product's SKUs). SKU strings are resolved
within that product after variant edits, so new variants and renamed SKUs work
in the same transaction. Existing-product presentation commands require the
product version. Foreign/duplicate/missing order members and invalid primaries
are rejected atomically. Omitting either setting preserves its stored value.
The compatibility envelope continues to address the previous primary during
the save; the explicit selection controls the primary after all rows are saved.

V65 adds nullable, nonnegative `product_variants.display_order` and backfills
existing rows in the previous primary-first/name/ID order. Older writers retain
saved positions, with unpositioned additions sorted last. The backend advertises
`variantPresentationVersion: 1`; the editor checks it before writing either
setting to avoid silent loss on older services. Deploy the backend and V65 before
the updated frontend. Orders, reservations and variant inventory are unchanged.

### Main item image fallback (owner approved, 2026-11-08)

The selected primary SKU is the main item and is labelled as the shared image
source in Admin. For a new product the first variant is initially the main item. A variant
with both an empty primary image and an empty gallery automatically uses the
main item's entire image set. Its stored image fields remain empty; future edits
to the main item images take effect immediately. Any custom images replace the
entire inherited set; a partial custom set never inherits individual missing
images. Removing all custom images restores inheritance. A published variant
must have a primary image in its effective set, including when the product is
saved inactive. The main item cannot inherit from another variant.

The editor shows "Using main item images", read-only inherited thumbnails and
an "Add variant images" action. "Use main item images" clears the custom set.
Readiness, preview, public details/options, product cards, homepage, cart and
wishlist use the same effective image rule. Admin detail responses retain raw
image fields so editing does not turn inheritance into a fixed copy. Description,
prices, inventory and shipping remain independent.

A draft/archived main SKU can supply images to a published inheriting SKU without
exposing the source SKU or its other content. Database media is public only while
an eligible published SKU uses it directly or through inheritance. Once the last
eligible reference disappears, draft-only media becomes private again. This
change requires a backend-first rollout but adds no database migration beyond
the existing V51 variant-content migration.

## Additive contracts and rollout

### Independent variant specifications (owner approved, 2026-11-14)

Every variant owns an ordered, optional list of `{key, value}` specifications,
independent of every other variant and the shared product. Admin adds/removes
rows under the variant's Specifications section. Both fields are required for
an added row (name up to 100 characters, value up to 2,000); there is no fixed
row-count limit. Duplicating a variant copies the list into independent fields.
Specifications do not inherit from the primary SKU, including when images do.

Flyway V61 adds `product_variants.specifications` as a non-null JSONB array,
defaulting existing variants to an empty list. Admin/public variant content
responses include `specifications`; modern writes accept it under
`variants[].content.specifications`. Omission/null preserves the stored list for
older clients, while an explicit `[]` clears only that variant's list. Product
version/conflict checks and transactional writes remain in effect. Published
public variant filtering also applies to specifications.

The Admin capability response advertises `variantSpecificationsVersion: 1`.
The new editor verifies support before saving specifications, including empty
lists, so older backends cannot silently discard them. Deploy/restart the backend
and apply V61 before using the updated editor.

The storefront provides Description, Specifications and Reviews tabs. Multiple
eligible variants require an explicit selection to show specifications; the
prompt's Choose variant action scrolls to and focuses the visible variant picker.
Selection changes the specifications without closing the tab; clearing the
selection restores the prompt. Single variants display immediately, and an
empty list has a friendly empty state. Values render as escaped plain text in
ordered table rows. Admin draft preview uses the same table.

Flyway V51 adds variant content/media/list-price/status columns and a product
`variant_content_enabled` flag. Existing SKU IDs, price overrides, inventory,
reservations, shipping and order/payment snapshots are unchanged. Shared
description, primary image, gallery and list price are copied to existing
variants, without inventing differences. Existing variants retain PUBLISHED
status; the parent continues to govern overall visibility. Their actual images,
descriptions, prices and measurements must be reviewed in Admin.

`details.variantContentVersion: 1` advertises backend support. The frontend uses
the new workspace for supported responses and retains the existing editor for
older backend responses. Modern writes first verify the Admin-only `/api/v1/catalog/admin/capabilities`
response, preserving the draft without a write if support cannot be confirmed.
They then send `variantContentEnabled: true` and
`variants[].content` containing `description`, `image`, `images`, `mrp`, `status`.
`variants[].priceOverride` remains the wire/storage name for each explicit
selling price. It is presented as Selling price in Admin. The legacy top-level
SKU/price/image envelope mirrors the primary variant for compatibility and is
not the source of another variant's selling price. Empty draft prices use a
positive compatibility envelope value; draft variants are never purchasable.

Legacy clients continue to edit products that have not adopted the new model.
Once adopted, writes omitting the enabled flag are rejected with a reload
conflict to prevent an older client from discarding variant ownership. Every
save, including a variant-only change, advances the product edit version.

Deploy the matching backend (applying V51) before the frontend, and retire old
backend instances before enabling the model on products. Older backend binaries
do not understand individual variant status; this is an additive schema rollout,
not authorization to route modern products through older backend binaries.

## Public and commercial behavior

Public detail/options, search results and prices, homepage eligibility and collections use
only PUBLISHED variants. An archived primary SKU does not prevent another
published SKU from representing the family. Multi-variant products still require
an explicit customer choice. Selection changes gallery, description, both prices,
discount, SKU and stock together. Before selection, the primary published variant's
description and entire ordered gallery (primary plus additional images) appear.
If the primary is draft/archived or absent from the public projection, the first
published variant in saved display order supplies that content. Galleries are not
combined across variants. The short introduction and Description tab use the same
description, without appending retained common text. Legacy products retain their
shared description behavior.

This initial presentation does not select a purchase variant. Multiple published
variants still show Select a variant, a From price based on the lowest published
variant price, and no MRP/discount or exact availability before selection. Choosing
a variant reveals its exact commercial details and specifications. Clear selection
restores initial content, the From price and the purchase-choice requirement; the
mobile purchase bar follows the same price/image rules. Specifications continue
to require a choice for multi-variant products. Image inheritance remains independent
of descriptions, and reviews remain shared.

Admin preview starts at Product landing page, matching the published primary or
first-published fallback and From pricing. Individual draft/archived variants remain
explicitly previewable. With no published variants, it labels the primary draft
preview as not visible in the store; nothing is automatically published.

Cart additions, checkout and wishlist saves reject draft/archived variants. Exact
SKU wishlist and cart projections use the variant image and price. Homepage
discount eligibility and percentage calculations use each variant's own list
price. Database media becomes public only through eligible references; a media
reference solely belonging to a draft/archived variant does not grant public
access. Existing order financial and shipping snapshots remain immutable.

## Verification

Focused integration coverage exercises independent content/prices, draft addition
to a live family, unavailable-SKU purchase guards, media visibility, archived
primary fallback, validation rollback and edit-version/legacy-writer conflicts.
Frontend coverage exercises independent edits, image promotion, duplication,
draft saving, required-field navigation, publication/GST retry, variant switching
and exact chosen-variant discounts. A delayed-upload check verifies that manual
image edits made while an upload is in flight are retained. Execution results and remaining visual
acceptance are recorded in IMPLEMENTATION-TRACKER.md.
