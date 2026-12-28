---
# Synced from https://docs.zid.sa/variants-and-options-2535313m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-variants-and-options
title: "Variants and options"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/variants-and-options-2535313m0
tags: [from-docs-site, partner-docs]
language: en
---

> Variants and options - Zid Docs
# Variants and options

This folder covers everything that shapes what a customer chooses when buying a product: options and the variants they generate, custom input and option fields filled in at checkout, the selection groups of a dynamic bundle, and the manual list of complementary products. The attributes and presets that options are built from are in Attributes ; which product types accept variants or selection groups is in Product types .

## Endpoints by sub-folder #

### Options and variants #

Job Endpoint

See the options and values a product's variants use List product options

Define the full set of options and regenerate every combination Set product options

Add, update or delete individual variants (`/v1`, waits for every batch) Add or update product variants

### Custom fields #

**Custom input fields** (free input such as text, number, date or file)

Job Endpoint

List a product's input fields List custom input fields

Read one Get custom input field

Add one Create custom input field

Change some settings Partially update custom input field

Replace the settings Update custom input field

Delete one Delete custom input field

**Custom option fields** (checkboxes or a dropdown of choices)

Job Endpoint

List a product's option fields List custom option fields

Read one Get custom option field

Add one Create custom option field

Change some settings Partially update custom option field

Replace the settings Update custom option field

Delete one Delete custom option field

Upload an image for a choice Upload custom option choice image

### Bundle selection groups #

The selection groups of a dynamic bundle.

Job Endpoint

Create, update and delete groups with their items in one call Save selection groups in bulk

List a bundle's groups with items and stock List selection groups

Read one group Get selection group

Change one group's fields, add or update items Update selection group

Same, with `required_selection_count` required Replace selection group

Remove items from a group Remove items from selection group

Delete a group with its items Delete selection group

Save one group (prefer the bulk endpoint) Create selection group

### Complementary products #

Job Endpoint

List the manual recommendations of a product List complementary products

Replace the whole manual list and its heading Set complementary products

Clear the list and return to automatic recommendations Remove all complementary products

## Order of calls #

**Give a simple product variants by option**

1 .

Make sure each attribute exists with List attributes and note its `slug`.

2 .

Set product options with every option and all its choices. One variant is generated per combination, with generated SKUs; the choices are also saved as presets of the attribute.

3 .

Read the variants with View product , which returns the product with its variants, and set prices, SKUs and stock with Add or update product variants .

**Add or remove single variants**

1 .

Add or update product variants : an item without `id` creates a variant for the given attribute values (by attribute `slug`); an item with `id` updates it, or deletes it with `is_deleted: true`.

2 .

The 201 body is the whole product; read the new variant IDs from its variants list.

**Build a dynamic bundle**

1 .

Create the product with `product_class: dynamic_bundle` ( Create product ). The store's plan must include dynamic bundles.

2 .

Pick an inventory location where every item product has stock ( List locations ).

3 .

Save selection groups in bulk with `location_id` and the groups, each with `name`, `required_selection_count` and its items. It answers 201 and saves all or nothing.

4 .

Check the result with List selection groups ; each item shows the stock available in that location.

**Set manual recommendations**

1 .

Set complementary products with up to 14 product IDs in display order, and an optional `title`.

2 .

To go back to automatic recommendations, call Remove all complementary products .

## Rules across the folder #

**Headers:** `X-Manager-Token` and `Store-Id`, plus `Role: Manager` on every write. Live: without `Store-Id` 401 "No such user". `Authorization` is not checked.

**`Role: Manager` changes behaviour, not only the shape.** Without it, variant and option endpoints find only published products; custom field writes silently ignore `price`, `is_published` and (option fields) `choices`; selection group writes that include items need it. Reads without it return the storefront shape: texts in one language, prices with tax in the request currency.

**Public reads:** Get custom option field answered 200 without `X-Manager-Token` (storefront shape, `Store-Id` only), and unpublished custom fields are returned to such callers too.

**No app scope** is checked on any endpoint here; the token must be able to manage the store.

**Not for every product type:** options and variants are refused for donation, crowdfunding and grouped products and for products that have vouchers. Selection groups need a dynamic bundle (400 "Product is not of type Dynamic Bundle." otherwise).

**Partial saves:** Add or update product variants saves the items that had no error even when it answers 400; a SKU that already exists rejects the whole batch of 20 it belongs to. Read the variants before retrying.

**Replace-all calls:** Set product options deletes variants (and their stock) whose combination is not in the request; Set complementary products replaces the whole list; `choices` on an option field update replaces the whole list, so send the `id` of every choice to keep.

**Visibility conditions** between custom fields cannot be set here; use Create product or Update product .

**Selection group limits:** at most 16 groups and 50 items per bundle; every item needs stock in the bundle's location. Only the bulk endpoint applies these checks.

**Trailing slash:** paths end with `/`.

## Behaviour to expect #

Values are matched to presets by value and type

Sending "Red" with type `default` creates a new default preset "Red" even when a colour preset "Red" exists. Send the type of the preset you mean.

Deleting a parent can leave variants

After a parent product is deleted, its variants can still be readable. Delete each remaining variant by its own ID.

A failed group create leaves an empty group

A new group cannot be created and filled with Create selection group in one call: it answers 400 "A selection group must have at least 1 item." and still leaves an empty group behind.

Set product options sets the parent `price` to 0.0 in its response, and plain-string choices are stored under the request language only.

A duplicated dynamic bundle starts with no selection groups; create them with Save selection groups in bulk .

Item `quantity` in a selection group is the stock in the bundle's location (for example 43), not the product's total stock (for example 50).

Partially update custom option field without `choices` returns 500; with `choices` it returns 200.

`hint` of a custom field is `null` in the create response and `{"ar": "", "en": ""}` in later reads.

## FAQ #

Should I use Set product options or Add or update product variants?

Why did adding a variant create a duplicate value on my attribute?

My variant call returned 400. Was anything saved?

Why are my custom field price changes ignored?

How do I build the groups of a dynamic bundle?

Why did all of my bundle's groups disappear?

Can I edit or remove one complementary product?

Why does my product still show automatic recommendations after I set a list?

Previous

View product settings

Next

Add or update product variants
