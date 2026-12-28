---
# Synced from https://docs.zid.sa/attributes-2535302m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-attributes
title: "Attributes"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/attributes-2535302m0
tags: [from-docs-site, partner-docs]
language: en
---

> Attributes - Zid Docs
# Attributes

An attribute is a named product property defined once for the store, such as "Color" or "Material". Presets are the reusable values of an attribute ("Red", "Blue"); a product value is the value one product actually has. This folder covers attributes, their presets, the values products hold, and the images used by icon-type values. Building variants from attributes is in Variants and options .

## Two kinds of attribute #

Kind `is_extra` Used for How to read it

Variant attribute `false` (default) Options that create variants, such as Size or Color Returned by the list and view endpoints as normal

Extra attribute `true` Product specifications shown on the product page, such as Material Only returned when `?is_extra=true` is sent to list, view, update and replace

The kind is chosen at creation and decides several behaviours below: deleting, preset updates and renaming all treat the two kinds differently.

## Endpoints by sub-folder #

### Attributes #

Job Endpoint

List the store's attributes with their presets (one kind per request) List attributes

Read one attribute View attribute

Create an attribute, optionally with presets Create attribute

Create or update several attributes and presets at once Bulk create or update attributes

Change some fields Update attribute

Full update (`name` required) Replace attribute

Delete an attribute Delete attribute

Rename a variant option value everywhere it is used Rename variant option value

### Presets #

Job Endpoint

List the presets of one attribute List presets

List every preset of the store, across attributes List all preset values

Read one preset View preset

Add a preset Create preset

Change some fields Update preset

Full update (`value` required) Replace preset

Delete a preset Delete preset

Upload an image for an icon preset Upload preset image

### Product attribute values #

The values products hold.

Job Endpoint

List the values products have for one attribute List product values of an attribute

Search values across all attributes List all product attribute values

Read one value View product attribute value

Give a product a value Add attribute value to product

Change some fields of one product's value Update product attribute value

Full update of one product's value Replace product attribute value

Remove a value from a product Remove attribute value from product

Upload an image for an icon value Upload attribute value image

## Order of calls #

**Add a product specification (extra attribute)**

1 .

Create attribute with `is_extra: true` and a `name` object, optionally with `presets`.

2 .

Keep the returned `id`. To find it again later, call List attributes with `is_extra=true`.

3 .

Add attribute value to product with the product ID as `product` and the text as `value`. The value is linked to the preset with the same value and type, if one exists.

**Add a colour swatch preset**

1 .

Create preset with `type: color` and a hex code in `type_value`.

2 .

For an icon instead, upload the image with Upload preset image and send its ID as `attribute_image_id` on Create preset with `type: icon`.

**Rename a size everywhere**

1 .

Find the preset ID with List presets .

2 .

Rename variant option value . The preset changes at once; the matching presets and product values, and the names of affected variants, change in the background.

3 .

Read the attribute again with View attribute to see the stored value.

## Rules across the folder #

**Headers:** `X-Manager-Token` and `Store-Id` on every call. Without `X-Manager-Token` the API returns 403 "Authentication credentials were not provided."; without `Store-Id` it returns 401 "No such user". `Authorization` is not checked.

**`Role: Manager`** returns translated fields (`name`, `value`, `type_value`) as `{"ar", "en"}` objects. Without it they come back as plain strings in the request language.

**Send translated fields as objects.** `name` and `type_value` sent as a plain string are stored under the request language only (for example `"#ff0000"` comes back as `{"en": "#ff0000"}`). A preset `value` sent as a plain string is not accepted by the preset endpoints; send `{"ar": …, "en": …}`.

**No app scope** is checked on any endpoint here; the token must be able to manage the store.

**Trailing slash:** paths end with `/`; without it the server redirects.

**Pagination:** List attributes and List presets are paginated (presets: 200 per page, also the maximum); List product values of an attribute allows 1000 per page. List all preset values and List all product attribute values are not paginated and return one array.

**Replacing presets through the attribute:** a non-empty `presets` list on Update attribute or Replace attribute deletes all presets and creates them again with new IDs. Use the preset endpoints to change one preset.

**Slug:** generated from the name at creation and not changed by a rename. Variant endpoints refer to attributes by slug.

**Order:** `display_order` on an attribute or preset moves it and shifts the items in between. Do not send it as `null`.

**Default-type values:** `type_value` of a `default` preset or value can come back as `null` or as `{"ar": "", "en": ""}`; treat both as not set.

## Behaviour to expect #

Write responses can show the wrong value

Update preset , Replace preset and Rename variant option value can return the sent translated field as `{"en": "{'ar': …, 'en': …}"}` (the object as text). The stored value is correct and a GET returns the proper object. Re-read the preset instead of using the response.

Deleting an attribute can leave its presets

Deleting a normal attribute leaves its presets in List all preset values with the deleted `attribute_id`. Deleting an extra attribute removes its presets and product values with it.

An extra attribute returns 404 from View attribute without `?is_extra=true` and 200 with it. Delete attribute finds it without the parameter.

List all product attribute values without a `values` filter can take longer than 90 seconds to answer; with `values=<text>` it answers in a few seconds.

Bulk create or update attributes returns 204 with no body; find the new attribute IDs with List attributes .

## FAQ #

Why does my attribute return 404 although I just created it?

Why is my Arabic text missing after I saved a value?

The preset update response shows a strange value. Did the update fail?

I deleted an attribute. Why are its presets still listed?

How do I find which products have a given value?

What is the difference between renaming a preset and updating it?

Did my bulk save work when it returned 400?

How do I use an image for an icon value?

Previous

List product stock by location

Next

Bulk create or update attributes
