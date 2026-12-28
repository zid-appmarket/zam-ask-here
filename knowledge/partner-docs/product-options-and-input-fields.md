---
# Synced from https://docs.zid.sa/product-options-and-input-fields-2542218m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-product-options-and-input-fields
title: "Product options and input fields"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/product-options-and-input-fields-2542218m0
tags: [from-docs-site, partner-docs]
language: en
---

> Product options and input fields - Zid Docs
# Product options and input fields

How the product screen turns the shopper's choices into a cart line: picking a variant (size, colour ...), ticking paid extras, filling in text or attaching a file, and adding the result to the cart. Build-your-own bundles are a separate task: see List product selection groups and `sub_items` in Add cart item .

## Three kinds of choice #

Get product returns everything the screen needs. A product can have any mix of the three:

Kind Read from How it reaches the cart

Variant attributes (size, colour) `options` and `variants` The chosen variant's ID is the `product_id`

Extra options (`CHECKBOX`, `DROPDOWN`) `custom_option_fields` One entry per chosen choice in `custom_fields`

Input fields (`TEXT`, `NUMBER`, `URL`, `DATE`, `TIME`, `FILE`, `IMAGE`) `custom_user_input_fields` One entry per filled-in field in `custom_fields`

A choice of an extra option can carry an image (`image_url`, `null` when the merchant set none). Show it next to the choice name, for example as a picture swatch; a choice without one is a plain text choice. The image is for display only: the cart entry is the same with or without it.

`structure` tells you whether the product has variants: `parent` has them, `standalone` has none. Extra options and input fields belong to the parent product; every variant uses the same fields with the same IDs. `is_required` marks the fields the shopper must fill in.

## The sequence #

1 .

**Get the product.** Call Get product with the product's slug or ID. Show one picker per entry of `options` (its `name` and `choices`), and preselect `selected_variant`.

2 .

**Find the variant.** Each variant in `variants` lists its values in `attributes`: the variant whose `attribute_id` / `value` pairs equal every pick (`options[].id` / the chosen string from `choices`) is the shopper's variant. Compare values exactly as returned.

3 .

**Update the price.** Each time a pick changes, call Calculate product option prices on the parent with `attributes` (`options[].id` to the chosen value), `option_fields` (option field ID to the chosen choice IDs) and `input_fields` (IDs of the input fields filled in). The response is the matching variant with the extras' cost included in `price` and `sale_price`. If its `id` is the parent's and `quantity` is `0`, no variant has that combination: show it as unavailable.

4 .

**Upload files.** For each filled-in `FILE` or `IMAGE` field, call Upload a file for a cart item with `file_type` `file` or `image`, and keep the returned `path`.

5 .

**Add to the cart.** Call Add cart item with the variant's `id` as `product_id` (the product's own `id` when it is `standalone`), the `quantity`, and the `custom_fields` built as below.

Send the variant's ID, not the parent's

The parent of a product with variants is not something a shopper can buy. Use the `id` of the variant from step 2 or of the step 3 response, never the ID you used in step 1.

## Building custom_fields #

Send one entry per filled-in input field and one per chosen choice; leave out fields the shopper left empty. Every entry has `group_id` (the field's `id`), `type` (the field's `type`) and `price_settings`:

Field type `price_settings` `value`

`TEXT`, `NUMBER`, `URL` The field's `id` What the shopper entered

`DATE`, `TIME` The field's `id` `YYYY-MM-DD`, or `HH:MM`

`FILE`, `IMAGE` The field's `id` The `path` from step 4

`DROPDOWN` `{"<field id>": "<choice id>"}` `"✔"`

`CHECKBOX` `{"<field id>": "<choice id>"}`, one entry per ticked choice `"✔"`

For an extra option, the choice is read from `price_settings`; Zid's own product page sends `"✔"` as the `value`. Send numbers with Western digits (`0`-`9`).

```
` {
"product_id" : "4fbda7c9-3cd1-4cec-8155-352adc994caf" ,
"quantity" : 1 ,
"custom_fields" : [
{ "group_id" : "<text field id>" , "price_settings" : "<text field id>" , "type" : "TEXT" , "value" : "Sara" } ,
{ "group_id" : "<image field id>" , "price_settings" : "<image field id>" , "type" : "IMAGE" , "value" : "<path>" } ,
{ "group_id" : "<dropdown id>" , "price_settings" : { "<dropdown id>" : "<choice id>" } , "type" : "DROPDOWN" , "value" : "✔" }
]
} `
```

price_settings is required

Add cart item finds the field and the chosen choice through `price_settings`. Without it a `DROPDOWN` or `CHECKBOX` entry fails with a server error, and a required input field counts as missing.

## When Add cart item refuses #

Answer Meaning

`400`, code `ERROR_POPUP_OK`, "fill in all required fields" A required field or option is missing, or an entry names a field that is not on the product

`400`, code `ERROR_CART_PRODUCT_QTY_NOT_ENOUGH` The variant is out of stock

Show the message's `description` to the shopper and keep them on the product screen. Check `is_required` in the app before the call, so the shopper sees which field is missing.

## FAQ #

Do I have to call Calculate product option prices, or can I pick the variant myself?

Does each variant have its own input fields?

Should I upload the file before or after adding the product?

The shopper wants to change what they typed. Can I edit the cart line?

Previous

Login, guest and logout

Next

Tracking and storefront events
