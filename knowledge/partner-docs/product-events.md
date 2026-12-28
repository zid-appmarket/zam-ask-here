---
# Synced from https://docs.zid.sa/product-events-2566204m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-product-events
title: "Product events"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/product-events-2566204m0
tags: [from-docs-site, partner-docs]
language: en
---

> Product events - Zid Docs
# Product events

`product.create`, `product.update`, `product.publish` and `product.delete`: sent when a product or one of its variants is created, saved, published or deleted. Stock changes have their own events; see Stock events .

**In short:** `product.update` arrives on every save, even when nothing changed, and every variant sends its own events. Key on `id` (or `product_id` on delete) and compare with what you already hold.

## When each event is sent #

Event Sent when

`product.create` A product with a name is created, through the API, the dashboard or an import. Also once for each new variant.

`product.update` A product is saved: any edit through the API, the dashboard or an import, a bulk edit, an image added, changed, reordered or removed, a brand assigned in bulk, or a scheduled sale price starting or ending. Sent on every save, whether or not a field changed. Also once for each changed variant.

`product.publish` A product is created already published, or goes from unpublished to published. Sent together with `product.create` or `product.update`.

`product.delete` A product or a variant is deleted, one event each.

Not sent:

for a product created without a name (the dashboard creates one when the merchant opens Add product ; the first real save then sends `product.create`);

when a product is unpublished: there is no unpublish event, only `product.update` with `is_published: false`;

when a deleted product is restored;

when stock changes because of an order or a cart: see Stock events ;

when products are added to or removed from a category: see Category events .

Drafts are not excluded: a draft with a name sends the same events, with `is_draft: true`.

You can have one webhook per product event on a store (see Create webhook ).

## Payload: create, update, publish #

The body is the product object, built like View product returns it for the store's own app, with these differences:

**Added:** `is_published`, `cost`, and `event_extra_data`:

`{"old_slug": "<previous slug>"}` when the slug changed;

`{"changed_fields": ["images"]}` when the event comes from adding, changing, reordering or removing images;

otherwise empty. An empty value can arrive as `{}` or `[]`; treat both as empty.

**Not in the event:** `waiting_customers_count`, `is_low_stock`, `next_product`, `previous_product`, `return_setting`.

**Always empty in the event:** `metafields` (`[]`), `related_products` (`[]`) and `sold_products_count` (`null`). Read them from View product when you need them.

**Custom fields:** `custom_user_input_fields` and `custom_option_fields` hold the published fields only, and `has_fields` is `true` only when a published field exists.

**Prices** are the stored values, without tax or currency conversion. The display strings `formatted_price` and `formatted_sale_price` are formatted in Arabic.

**Variants:** a parent's `variants` lists its current variants, each with its `stocks`, `cost` and `is_published`.

The main keys:

Key Type Meaning

`id` string (UUID) The product or variant ID.

`parent_id` string or null The parent's ID, for a variant.

`structure` string `standalone`, `parent` or `child`.

`product_class` string or null For example `grouped_product` or `dynamic_bundle`.

`name`, `description`, `short_description` object `{ar, en}` Text in each language.

`sku`, `barcode` string Identifiers. `barcode` can be null.

`hs_code` string Customs code. An empty string when none is set; a variant always has its parent's.

`slug`, `html_url` string The storefront slug and full URL.

`price`, `sale_price`, `cost` number Stored prices. `sale_price` and `cost` can be null.

`quantity`, `is_infinite` integer or null, boolean Total stock; `quantity` is null when any location has unlimited stock.

`stocks` array Stock per location: `id`, `location` (`id`, `name`, `type`, `full_address`), `available_quantity`, `is_infinite`.

`is_published`, `is_draft` boolean Status.

`categories` array `id`, `name`, `slug`, `description`, `image`, `cover_image`, `display_order`, `meta`. A variant carries its parent's.

`brand` object or null `id`, `name`, `display_name`, `slug`, `logo`, `url`.

`images`, `videos` array Media, in display order.

`attributes`, `options`, `variants` array Variant options and the variants themselves.

`weight` object or null `{value, unit}`.

`keywords` array of strings Search keywords.

`requires_shipping`, `is_taxable` boolean

`purchase_restrictions` object Cart minimum and maximum, availability and sale periods. A variant uses its parent's.

`created_at`, `updated_at` string ISO 8601 date and time.

`event_extra_data` object See above.

## Payload: delete #

Key Type Meaning

`product_id` string (UUID) The deleted product or variant.

`slug` string Its slug when it was deleted.

`deleted_at` string UTC date and time, in the form `YYYY-MM-DD HH:MM:SS.ffffff+00:00` (a space, not `T`).

`event_extra_data` object Always empty.

## FAQ #

Why do I get product.update when nothing changed?

How do I know a product was unpublished?

A product has 20 variants. How many events does one edit send?

Previous

Payment events

Next

Stock events
