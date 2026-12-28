---
# Synced from https://docs.zid.sa/metafields-2535308m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-metafields
title: "Metafields"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/metafields-2535308m0
tags: [from-docs-site, partner-docs]
language: en
---

> Metafields - Zid Docs
# Metafields

Metafields are custom data fields a store defines for its products, categories or extra pages, such as "Ingredients" or "Care instructions". This folder covers the field definitions (create, read, change, activate, reorder, delete), saving values for one object, and uploading images or files to use as values.

## What the resource is #

A **metafield** (definition) has a UUID `id`, a `name`, a `slug`, a `reference_type` (`product`, `category` or `extra_page`), a `data_type` (`text`, `rich_text`, `number`, `date`, `time`, `image`, `file`, `table`, `json`) and `access_scopes` (`merchant_dashboard`, `storefront`).

A **value** belongs to one metafield and one object, identified by `reference_id`.

`access_scopes` decides where values are shown. `merchant_dashboard` is always added.

## Endpoints by job #

**Definitions**

List metafields : paginated by default, with the number of stored values.

Get metafield : `values_count` is always null here.

Create metafield

Update metafield : name, slug, access scopes and table column names.

Change metafield status : activate or deactivate.

Reorder metafields

Delete metafield

**Values**

Set metafield values : several metafields of one object in one call.

Upload metafield media : an image or file, returns a `key` to use as a value.

## Common jobs #

**Add a field to every product and fill it for one product**

1 .

Create metafield with `reference_type: product`, a `data_type` and `access_scopes` (add `storefront` to show it to customers). Keep the `id`.

2 .

Set metafield values with `reference_type: product`, `reference_id` set to the product's `id` exactly as the product endpoints return it, and the value per metafield.

3 .

Read it back in `metafields` of View product with `Role: Manager`.

**Store a PDF as a value**

1 .

Upload metafield media with `multipart/form-data`. Keep the `key`.

2 .

Set metafield values with that `key` as the value of a `file` metafield.

## Rules that hold across the folder #

**Plan feature.** The store's plan must include metafields. No app scope is checked.

**Headers.** `X-Manager-Token` and `Store-Id`: the API returns 403 without either (an HTML page without `Store-Id`). `Authorization` and `Role` are not needed. The trailing slash is optional.

**At most 300 metafields per store.** Deleted ones do not count, and their slugs can be reused.

**Slugs.** On create, a slug already used in the same reference type gets a numeric suffix; on update the same conflict is rejected.

**Fixed after creation:** `reference_type`, `data_type`, and the columns of a `table` metafield (only their names can change).

**Inactive metafields** keep their values, but the values cannot be written and are not returned until the metafield is active again.

**Saving values.** Only active metafields of the given reference type are written; an item for another metafield is skipped without an error. If any value is invalid, nothing is saved. Send `null` or an empty string to clear a value. `reference_id` is not checked: the object does not have to exist.

**Media limits.** Images up to 3 MB and 4096 x 4096 pixels; files up to 5 MB with an allowed extension. Uploading again with the same `key` replaces the earlier upload.

Create answers 200 (not 201); delete answers 200 with a body.

## FAQ #

Which ID do I send as reference_id for a product?

Why was my value not saved, though the call returned 200?

Can I change a metafield's data type?

What happens to values when I deactivate or delete a metafield?

Why did my new metafield get a slug ending in a number?

Previous

Delete library file

Next

Change metafield status
