# Standalone storefront information pages

Owner-approved direction, 2026-11-21: footer information links open individual
pages without an information/policy sidebar. Keep the normal store header and
footer. Existing URLs and aliases remain valid.

## Presentation and content ownership

- About Us uses `src/features/info/AboutStory.tsx` and `about-story.scss`: an
  stone-led image hero, introduction, three collection entries, a stone-product
  feature and collection CTA. It uses the owner's supplied blue gravel stone
  product photos and the coastal blue/champagne storefront palette.
  Copy describes the brand purpose without adding unverified founding dates,
  certifications, sourcing relationships, leadership or sales figures.
- About, Journal, Brands & Artisans, Gift Certificates and Store Directory are
  maintained in frontend code. `infoContent.tsx` contains their definitions.
  Previously stored CMS overrides for these topics are no longer displayed or
  fetched by their public pages; existing database records are retained.
- Contact, Shipping, Returns, Return & Refund, Store Policy, Privacy and Terms
  retain the existing public page API, cached content and built-in fallback.
  Admin's **Policies & Contact** screen edits these seven pages. The Contact
  page always retains the support-ticket form, including when saved text exists.
- All remaining topics use a centered page heading and a constrained reading
  column. Existing policy content, tables and service rules are unchanged.
  The separate terms/privacy settings integration remains intact.

This is a frontend presentation/content-ownership change. No schema migration,
record deletion, new API, backend policy change or deployment is required.

## Product-focused collection stories — 2026-11-21

The owner identified three areas: stone products first, Ayurveda second and
crafted home items third. `/brands` now introduces these as **Our Collections**;
the existing URL/aliases remain valid. About, Journal and Store Directory use
the same product direction. Footer and existing homepage banner destinations
link into the three standalone pages:

- `/discover/stone-essentials`: blue gravel Ammikallu grinders, mortar/pestle
  sets, rollers, oval bowls, foot-cleaning stones and stone platforms/stands.
- `/discover/ayurveda`: Asavam, Arishtam, Choornam, Ayurvedic chappals, plant
  products and oils, with label/manufacturer/pack information to consider.
- `/discover/crafted-living`: decorative mirrors, clay idols and showcase pieces.

`brandCollections.ts` owns presentation copy, product-family search terms and
guides. Links use the supported `/category/all?q=...` listing and its existing
server-side filtering/empty/loading/error behavior. No taxonomy IDs, live prices,
stock or medical benefits are invented. These are editorial product groupings;
they do not reorganize database categories or import marketplace inventory.
Journal guide links preserve their `#buying-guide` targets after lazy loading.

The owner explicitly said the carousel artwork is not final and corrected the
stone material from a marble-like appearance to **blue gravel stone**. New pages
do not use the carousel images. Eight supplied JPGs are copied unchanged into
`public/images/collections/`; stone product families use those photos with
`object-fit: contain`. Ayurveda and Crafted Living use neutral, local SVG
illustrations without invented medicine packaging or third-party branding.
Existing homepage carousel image files are untouched; its links now open the
relevant collection pages.

Research included public EyeOnBay Ammikallu/mortar and decorative-mirror listings
on Flipkart. Amazon's full brand listing could not be read reliably, so the
owner's category directions and supplied photos take precedence over incomplete
marketplace search results.

## Verification

Focused component tests cover all twelve standalone topics, legacy About aliases,
ignored old brand overrides, saved contact content and form, footer destinations,
and policy/contact editor selection, preview and save behavior. Browser checks
use mocked APIs; evidence is in `output/footer-pages-20261121/`.
