---
# Synced from https://docs.zid.sa/products-variants-and-stock-2537237m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-products-variants-and-stock
title: "Products, variants and stock"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/products-variants-and-stock-2537237m0
tags: [from-docs-site, partner-docs]
language: en
---

> Products, variants and stock - Zid Docs
# Products, variants and stock

How Zid's catalogue maps onto ERP items: product types, variants, the stock model, configurable products, kits, and how to load and keep a catalogue in sync. The fields of each call are on the endpoint pages; the Products section overview covers headers and scopes.

**In short:** decide the ERP item-type mapping before the first load, map variants (never parents), keep one stock rule per product, and use the bulk endpoints: per-product sync of a large catalogue takes hours at 60 requests a minute.

## Product types are fixed at creation #

**The type cannot be changed.** Regular (standard), grouped product, dynamic bundle, voucher, downloadable, crowdfunding project, donation item and gifting product: the type is set in `product_class` on Create product , and an update with a different `product_class` is rejected. Choosing wrong means recreating the product with a new UUID and remapping every cross-reference. Decide the ERP item-type mapping before the first load; see Product types for what each type forces and needs.

**Digital types are non-stock service items, with one difference.** Both `downloadable` and `voucher` products drop `quantity` and never ship. A downloadable product is always saved with unlimited stock (`is_infinite: true`). A voucher product is not unlimited: `is_infinite: true` is rejected, and its stock is the number of its voucher codes with status `AVAILABLE`, so map it as a stock item whose quantity Zid computes from the codes.

## Variants #

**Variants are full pricing and inventory entities, not labels.** Each variant is a product with its own UUID (`structure: child`) and its own price, sale price, cost, weight, barcode and stock records.

**Create variants by selecting attributes.** Each new variant sends `attributes` as `[{slug, value}]`. The slugs come from the store's attributes and their presets ( List attributes , List presets ), so read or create those before you build the variant mapper. Combinations of values, SKUs and non-empty barcodes must be unique.

**Create, update and delete in one call.** In Add or update product variants an item without `id` creates a variant, an item with `id` updates it, and `is_deleted: true` removes it. Items without an error are saved even when the call answers 400, so read the product again before retrying.

**The first variant turns a standalone product into a parent.** It stays a parent while it has variants; deleting its last variant turns it back into a standalone product. Never map a parent product to an ERP item: only its variants carry meaningful price and stock.

## Stock #

**Stock is always held per inventory location.** A product or variant has at most one stock record per location. `quantity` and `is_infinite` on a product write are a shorthand for the store's default location, and they cannot be sent together with `stocks` (the per-location list) in the same request. Pick one way of writing stock per product and keep to it. With `is_infinite: true` any quantity is discarded. See Stock .

**Use the bulk paths for volume.** Update product stock for location sets many products at one location in one request, and saves nothing if any item fails validation. Product IDs it cannot find, parent products and dynamic bundles are skipped without an error, so read the stock afterwards. For all locations of one product, send `stocks` in Update product : locations you leave out are removed. Avoid one product update per item: product updates share a counter of 60 requests per 60 seconds per store, so per-product sync of a large catalogue takes hours.

**Decide available or on-hand.** Decide whether Zid receives the available or the on-hand quantity (sending on-hand oversells wherever the ERP holds reservations), and how unlimited stock is represented on the ERP side.

## Custom option and input fields #

**Two kinds, both priced.** Custom option fields let the buyer pick from a list of choices (checkboxes or a dropdown, up to 150 choices per field): Create custom option field . Custom input fields let the buyer type or upload a value (`TEXT`, `NUMBER`, `URL`, `FILE`, `IMAGE`, `DATE`, `TIME`): Create custom input field . Both can carry a price.

**Their money is `additions` on the order line.** A line's value is price plus additions, times quantity, less discount, plus tax. Map only price times quantity and every configured line silently understates.

**On create they are keyed by `label`,** not `name`.

**A choice is line metadata, not a product.** It has no SKU, no barcode and no stock record, and Zid never turns it into its own order line (see below).

## Names and descriptions #

Names and descriptions are language maps (`{"ar": "...", "en": "..."}`). Always send the map. A `description` that is a plain string is rejected. A `name` sent as a plain string is accepted but stored as one text for every language, and management reads return it under the request language only, so the storefront shows the same text in Arabic and English.

## Listing products #

**Paging.** List products returns 10 rows by default and at most 100 per page (a larger `page_size` returns 100 rows). When the list is answered from the search index (for example when you send `q` or `sku`), the default is 24. Always send `page_size`, follow the `next` and `previous` links rather than assuming a size, and deduplicate by product UUID while paging.

**Ordering.** Sort with `ordering` (a `-` prefix sorts descending); use `-updated_at` for delta sync.

**Sellable units.** A list returns parents and standalone products; send `is_purchasable=true` to get standalone products and variants instead.

**Two filters only work with `true`.** `is_purchasable=false` applies no filter, and `has_weight=false` returns the same as `has_weight=true` (products with a weight). Neither selects the inverse: fetch and filter locally.

## Writes and deletes #

Create product returns 201 with the product: persist the UUID immediately. Update product (PATCH) is partial.

No write takes an idempotency key: on an unknown outcome, read the product before repeating.

Delete product returns 204, soft-deletes the product, removes its stock records and deletes its variants in the background (a variant can still be readable for a while; delete any you still find with its own call).

Unpublish, rather than delete, products that must stay manageable, and mark the cross-reference row inactive rather than deleting it: historical orders still need the mapping.

For the initial catalogue load, Import products from a file or Start a products import (CSV or XLSX) and Update products in bulk are usually cheaper than paging the API product by product. An import returns no job ID and no row errors, so read the products afterwards.

## Selections, kits, promotions, recipes: four different things #

ERPs routinely collapse these into one idea ("the product has components"), and every mapping bug in this area starts there. They are four separate mechanisms with four different payload shapes.

Mechanism Where it appears on the order Own SKU and stock?

**Custom option or input field selection:** a choice the buyer makes on one product (cup size, crop, engraving text) Inside the same line, in `custom_fields[]`; money in `additions_price` No: no SKU, no barcode, no stock record

**Grouped product** (product type): a kit whose members the merchant preselected A kit line with its members nested in `group_products[]` Each member is a real product with its own SKU and stock

**Dynamic bundle** (product type): a kit whose members the buyer picks at checkout A kit line with its members nested in `bundle_products` Same: real products

**Bundle offer:** a marketing discount ("buy 3, 15% off one") No extra lines; `meta.bundle_offer` on the affected lines and a `products_discount` invoice line ( Discounts, coupons and bundle offers ) Not a thing: it is a price rule

Kit members are nested, not top-level

A grouped product or dynamic bundle stores its members as separate order rows, but the API does not return them in the top-level `products[]` array: they sit under `group_products[]` or `bundle_products` on the kit's own line. An ERP that reads only `products[]` posts the kit and silently drops everything inside it.

`group_products[]` holds full line objects, one per member.

`bundle_products` is an object keyed by selection group name; each value is a list of members with `id`, `name`, `sku`, `quantity` and `images` only (no prices).

Kit lines come first in `products[]`, before the other lines.

Decide per kit whether the ERP document carries the kit code, the members, or both, but read the nested members either way. See Order fields reference and View order .

**Zid has no bill-of-materials or recipe object.** There is no manufacturing BOM anywhere in the platform: no recipe entity, no component-consumption quantities, no raw-material explosion. Zid tells you what was sold and what the buyer chose; turning that into component consumption is your ERP's job. That leaves three ways to model a configurable product, and the right one depends on whether the choice must move stock or post revenue:

1 .

**Let the ERP resolve it.** Post one line carrying the product code plus the choice identifiers from `custom_fields[]`, and keep the recipe in the ERP, keyed on code plus choice. Simplest, and correct whenever the choice is free or its cost is already inside the parent's standard cost.

2 .

**Explode it yourself.** If the ERP must see stock movement or revenue per choice, your integration splits the line into extra ERP lines from a choice-to-item lookup you maintain. Zid will never do this for you: it sends one line no matter how many choices were made.

3 .

**Carry it as description.** Post the line and keep the choices as text when they are informational only. This fails the moment finance or inventory needs them, so choose it deliberately.

**The `custom_fields[]` entry shape.** Each selection carries `group_id` (the field's ID), `group_name` and `label` (the field's label), `name` and `value`, a `type` (`CHECKBOX` or `DROPDOWN` for option fields; `TEXT`, `NUMBER`, `URL`, `FILE`, `IMAGE`, `DATE` or `TIME` for input fields), `price_settings`, and its own `additions_price` with `net_` and `gross_` variants and `_string` forms.

For an option field, `name` is the chosen choice's label, `value` is a check mark, and the chosen choice's ID is the value under `group_id` in `price_settings`.

For an input field, `value` is what the buyer entered.

Labels and names come back in the request language.

Match on `group_id` plus the choice ID, never on a label: labels are merchant-editable and language-dependent.

File and image links expire after three days

For `FILE` and `IMAGE` inputs the readable value is `formatted_value`, a temporary URL that expires three days after the order is read. Fetch and re-host the file on ingest; never archive the link.

## Products and stock sync #

**In short:** the initial load and the delta sync are separate code paths. The load must be paced against the limits, checkpointed and resumable.

State the arithmetic to the business first: for example, 5,000 products at one request each take about 83 minutes at 60 requests a minute, before retries.

Page with `page_size` up to 100, follow `next` links, order by `-updated_at` for deltas, and deduplicate by UUID.

Write stock with Update product stock for location ; store a content hash and skip unchanged records.

For the very first load, consider a file import ( Import products from a file ) instead of thousands of API writes.

Reconcile from write responses and fresh reads, never by merging your request into cached data.

Product types, variants, options, and the write and delete rules above are the complete contract: reread them before coding the mapper.

## FAQ #

Should I map the parent product or its variants to ERP items?

How do I push stock for thousands of SKUs without hitting 429?

Why does my order line total not match price times quantity?

Where are the components of a kit on the order?

Can I change a regular product into a voucher or downloadable product?

Previous

Order fields reference

Next

Customers
