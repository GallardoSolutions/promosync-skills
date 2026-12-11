# Changelog

All notable changes to the PromoSync skill. The version is the `version` field in
`.claude-plugin/plugin.json`; Claude Code only installs an update when that number changes, so every
release bumps it.

## 1.2.1 (2026-12-10)

### Fixed
- The Per Variant tier quantity, wrong since 1.1.0. Checkout matches every line of a variant on the
  largest quantity among the cart lines of that variant, not on each line's own quantity, and never adds
  lines of one variant together. The `tier_qty` Liquid now does the same, so the cart shows what checkout
  charges. This matters when two decorated products share a run-charge or rush variant: checkout prices both
  charge lines at the larger line's tier.
- The Volume Pricing Mode is named as merchants see it (**Per Variant** and **Per Product**, in Settings >
  Shop Settings), and the automatic discount as **PromoSync Volume Pricing**.
- Charge products are Active and visible to shoppers. New guidance on keeping them out of collections and
  search: a vendor condition on automated collections, a tag check in the theme's search and collection
  loops, `seo.hidden`, or Shopify's Unlisted status, and what each one can't do.

## 1.2.0 (2026-12-10)

### Added
- The `psrestful.ppc_decorations` product metafield: the supplier's full List decorated pricing (every
  location, decoration, charge and price break, as sent). Covers its shape, that it is opt-in (ask PromoSync
  support to turn it on), when it is absent, and when to read it instead of `location_decorations`. New
  pattern "Decoration details from `ppc_decorations`".
- Rush decorations, opt-in: the `<Method> Rush` charge products, `rushOptions` in
  `psrestful.location_decorations`, and how to offer an option and add it as a per-piece cart line at the
  product quantity, linked to the product line like the other charge lines. New `decoration-pricing.md`
  section 8 and pattern "Rush options", with a worked example from a supplier that publishes rush.
- Rush lines follow the product quantity in "Keep charge lines in step with the product line", and the
  Quantity Price Breaks Function discounts them the same way as run-charge lines.
- Show each rush option's own turnaround from its charge description, not `rushLeadTime`, which is one
  number per decoration.
- Troubleshooting rows and result-email messages for rush options and `ppc_decorations`.

## 1.1.0 (2026-10-29)

### Fixed
- Tier prices in the cart now follow the store's Volume Pricing **Mode** (Per variant or Combined by
  product) through a theme setting and a shared `tier_qty` computation, so the cart shows the same price
  checkout charges.
- Removed the advice to enforce decoration run-charge tiers with a cart transform (Shopify Plus only).
  PromoSync's Quantity Price Breaks Function already discounts run-charge lines on any plan when Volume
  Pricing is on.
- Extra-color and extra-location run charges are now one cart line per extra at the product quantity, and
  every charge line carries `_promosync_parent` and `_promosync_charge` so the cart can keep charges in step
  with the product line (new pattern "Keep charge lines in step with the product line").
- Prices render with Shopify's `money` filters instead of a hardcoded dollar sign, with multi-currency
  guidance.
- Documented the `setup_tier` charge kind and its `psrestful.setup_tier_array` metafield.
- The Blank and Sample checkout limitation is stated plainly wherever those modes are described.
- The color swatch snippet used a `push` filter that does not exist in Shopify Liquid; it now matches labels
  with a nested loop. The gallery fallback images carry width and height. Storefront queries use
  `product(handle:)` instead of the deprecated `productByHandle`.

### Changed
- Removed internal implementation details. PromoSync settings are named as merchants see them, supplier
  notes are neutral, and no app internals are referenced.
- SKILL.md keeps six core facts; specialized topics are pointers into the reference files.
- Design guidance is tool-neutral (Figma and Shopify's own tools first).
- Added `version` to the plugin manifest and this changelog.

## 1.0.0 (2026-10-28)

- First public release: metafield catalog, theme app blocks, integration patterns, decoration pricing,
  design coordination, theme workflow (theme choice, Shopify CLI, GitHub, rate limits), notification emails,
  MSRP and shipping weight.
