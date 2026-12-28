---
# Synced from https://docs.zid.sa/brands-and-badges-2535304m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-brands-and-badges
title: "Brands and badges"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/brands-and-badges-2535304m0
tags: [from-docs-site, partner-docs]
language: en
---

> Brands and badges - Zid Docs
# Brands and badges

Two labels a store shows on its products. A **brand** is a manufacturer or label the store can filter by; the brand endpoints create, read, change and delete brands, upload a brand logo, and set the brand of many products at once. A **badge** is a short text such as "New" or "20% Discount"; the badge endpoint lists the badge texts available to the store. A single product's brand and badge are also set through the product itself, with `brand_id` and `badge` on Create product and Update product .

## What the resources are #

A **brand** has a UUID `id`, a `name`, a `slug` unique in the store, an optional `display_name`, `description`, SEO texts per language, a `logo` URL and `is_active`. `products_count` is the number of **published** products that have the brand.

A product has at most one brand. Variants cannot have a brand of their own.

A **badge text** has a `body` per language. It may contain the placeholders `{discount_percent}` and `{discount_value}`.

The badge list holds Zid's built-in example badges (`is_example: true`) first, then the store's own badges, newest first. An example is left out when the store already has a badge with the same Arabic and English text.

A product carries at most one badge.

## Endpoints by sub-folder #

### Brands #

**Read**

List brands : one page at a time; inactive brands included unless filtered with `is_active`.

Get brand

**Create and change**

Create brand

Update brand : only the fields sent.

Upload brand logo : `multipart/form-data`, field `file`.

Delete brand

**Assign**

Assign brand to products : up to 100 products per call, or `brand_id: null` to remove the brand.

### Badges #

List badges : not paginated.

## Common jobs #

**Create a brand with a logo and use it**

1 .

Create brand with `name` (and `slug` if you want a specific one). Keep the `id`.

2 .

Upload brand logo with the image file.

3 .

Assign brand to products with the product IDs.

**Remove a brand from products without deleting it**

Assign brand to products with `brand_id: null` and the product IDs.

**Put a badge on a product**

1 .

List badges with `Role: Manager` to offer the merchant the available texts.

2 .

Update product with `badge: {"body": {"ar": "...", "en": "..."}}`. After the placeholders are filled in, each text must be at most 30 characters.

3 .

To remove it, send `badge: null` (or a badge without text) with Update product .

## Rules for brands #

**Plan and permission.** The store's plan must include brands (403 otherwise, also on reads). Every write also needs the merchant user behind the token to have the "manage brands" dashboard permission. The same permission is checked when a product create or update body contains `brand_id`.

**Scopes.** Reads need **Products** (Read); creating, changing, deleting, assigning and uploading a logo need **Products** (Read and Write). A missing scope answers 403. These endpoints are not rate limited.

**Headers.** `X-Manager-Token` and `Store-Id`; the API returns 403 without either. `Authorization` and `Role` are not needed.

**Slugs.** Without `slug`, one is generated from `name` and gets a short random suffix when taken. A `slug` you send that another brand already uses is rejected with 400, on create and update.

**Logo.** Set it with the upload endpoint. A full URL sent as `logo` is cut to its path and then served from Zid's media domain, so an externally hosted logo URL ends up as a broken link.

**Assigning skips what it cannot change.** Unknown IDs, other stores' products and variant IDs are returned in `invalid_product_ids`; the other products are still updated. Products that already had the brand are not counted in `updated`.

**Deleting** frees the slug immediately and removes the brand from its products in the background, shortly after the response.

## Rules for badges #

**Send `Role: Manager`.** Without it, a store that has badges of its own gets 500 instead of a list.

**Headers.** `X-Manager-Token` and `Store-Id` as well: without `X-Manager-Token` the API returns 403, without `Store-Id` 401. `Authorization` is not needed.

**Scope.** The endpoint names **Products** (Read), but any token that can manage the store is accepted whatever its scopes.

**Placeholders are filled when the product is saved**, from the price and sale price in that request; the filled-in text is what is stored.

A store badge may have text in one language only.

## FAQ #

How do I set the brand of many products at once?

Why does a product still show a brand I deleted?

Why does Create brand or Assign brand return 403?

Can I use a logo hosted on my own server?

Why is products_count lower than the number of products with the brand?

Why does List badges return 500?

Does {discount_percent} update when I change the product's price?

Can I create a store badge through the API?

Why does a store badge have only an Arabic or only an English text?

Previous

Upload preset image

Next

Assign brand to products
