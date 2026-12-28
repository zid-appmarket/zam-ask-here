---
# Synced from https://docs.zid.sa/products-2535300m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-products-21eef1
title: "Products"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/products-2535300m0
tags: [from-docs-site, partner-docs]
language: en
---

> Products - Zid Docs
# Products

The Products section covers the store's catalogue: products and their variants, options and custom fields, attributes, stock per inventory location, images and videos, categories, brands, badges, metafields, digital products (downloadable files and voucher codes), product questions, reviews and back-in-stock notifications. Inventory locations themselves are in the Inventory section.

## Choose where to start #

Task Start here The one boundary to know

Create, read, update and delete products; import and export; product settings; manual sort order Products Send `Role: Manager`. Without it the storefront view answers: unpublished products are not found and price, stock, cost and publication fields in a write are ignored.

Understand product types (downloadable, voucher, grouped, bundle, donation) Product types The type is fixed at creation and cannot be changed later.

Add variants, define options, add custom input or option fields, fill bundle selection groups, set complementary products Variants and options Variants can be added only to regular products and voucher products.

Manage attributes (for example size, colour, material) and their preset values Attributes A non-empty `presets` list on an attribute update replaces all of its presets, which get new IDs.

Read or change stock per inventory location; list what is stocked at given locations Stock Stock is set per location. For many products at one location use Update product stock for location in Inventory.

Upload images, add YouTube videos, reorder media Images and videos Images and videos share one position sequence per product.

Create and arrange categories; put products in categories Categories Two route families with different headers, scopes and errors. Assign products with the product category endpoints.

Create brands and assign them to products; list the badge texts a product can show Brands and badges Brands need the store's plan and, for writes, the merchant user's "manage brands" permission. Badges are read only; the badge itself is set on the product.

Define custom data fields and store values for products, categories and pages Metafields The store's plan must include metafields; at most 300 per store.

Attach files to downloadable products; manage voucher codes Digital products Voucher responses carry codes and PINs in clear text.

Read and answer customers' product questions Questions and answers Some answer endpoints check **Products** (Read) or **Products** (Read and Write) even though most of the section checks none.

Read product reviews and count them by status Reviews Read only: replying to, approving or deleting reviews is not available through the API yet.

Read back-in-stock requests, change their settings, send the email Availability notifications Reading the settings needs **Product Availability Notifications** (Read and Write).

## Usual order of calls #

To add a product and get it ready for sale:

1 .

Collect the IDs you will reference: categories from List categories , brands from List brands , inventory locations from List locations .

2 .

Create product with `Role: Manager`. Only `name` and `price` are required. Set `product_class` here if the product is not a regular one (see Product types ). Keep the product `id` from the response.

3 .

Add variants with Add or update product variants , or let Zid generate them from options with Set product options .

4 .

Set stock per location with Create product stock record (use the variant's ID for a variant's stock).

5 .

Upload images with Upload product image .

6 .

Put the product in categories with Add product to several categories .

7 .

Store custom data with Set metafield values .

8 .

Read the result with View product .

## Identity and relationships #

**Product ID** is a UUID, returned with hyphens. A variant is a product too, with its own UUID (its `structure` is `child`); use the variant's ID wherever you address one sellable unit, for example stock records, quantity updates and images. The `/v1/products/{id}` paths also accept the product's legacy numeric ID or its slug.

**Product ID on the store category routes** (`/v1/managers/store/categories/...`) is the same UUID, accepted with or without hyphens. See Categories .

**Category ID** is a number. The store category routes return it as an integer; the product category routes (`/v1/products/{id}/categories`) return it as a string.

**Location IDs** are UUIDs from List locations .

**Brand, metafield and stock record IDs** are UUIDs and belong to one store.

Everything here is store-scoped: the store is the one in `Store-Id`.

## Headers #

The section is served by more than one service, and the headers each folder really needs differ. This is how one read in each folder answers when a header is left out:

**Products** ( View product settings ): without `X-Manager-Token` 403; without `Store-Id` 401 `No such user`; without `Role: Manager` 200 here (product reads and writes need it, see the boundary above); without `Authorization` 200.

**Stock** ( List product stock records ): without `X-Manager-Token` 403; without `Store-Id` 403 HTML page; without `Role: Manager` 200; without `Authorization` 200.

**Images and videos** ( List product images ): without `X-Manager-Token` 404 on an unpublished product; without `Store-Id` 401 `No such user`; without `Role: Manager` 404 on an unpublished product; without `Authorization` 200.

**Categories, store routes** ( List categories ): need `X-Manager-Token` and `Store-Id` (the store the token belongs to); without `X-Manager-Token` 403 HTML page; `Role` and `Authorization` are not read.

**Brands and badges, brands** ( List brands ): without `X-Manager-Token` 403; without `Store-Id` 403; without `Role: Manager` 200; without `Authorization` 200.

**Brands and badges, badges** ( List badges ): without `X-Manager-Token` 403; without `Store-Id` 401 `No such user`; without `Role: Manager` 500; without `Authorization` 200.

**Metafields** ( List metafields ): without `X-Manager-Token` 403; without `Store-Id` 403 HTML page; without `Role: Manager` 200; without `Authorization` 200.

**Reviews** ( Count reviews by status ): without `X-Manager-Token` 403; without `Store-Id` 403 HTML page; without `Role: Manager` 200; without `Authorization` 200.

In practice: send `X-Manager-Token`, `Store-Id` and `Role: Manager` on every call in this section. With these headers, every folder answers 200.

## Credentials and scopes #

Which header each service checks, and what each failure looks like, is explained in Credentials and headers .

Most of the section checks **no app scope**: any manager token for the store is accepted. The exceptions:

Endpoints Scope an app token needs

Store category routes in Categories **Categories** (Read) for reads (**Categories** (Read and Write) is also accepted), **Categories** (Read and Write) for writes

List product reviews , Count reviews by status **Products** (Read)

Some endpoints in Questions and answers **Products** (Read) or **Products** (Read and Write), as each page says

Availability notifications **Product Availability Notifications** (Read) / `_write`, as each page says

Other requirements that return 403:

**Plan features:** brands, metafields, product export and selected export, duplication, manual sort order, exporting all stock quantities, some product types (see Product types ) and some product settings.

**Merchant user permissions:** managing brands (also when a product body contains `brand_id`), and editing market products for prices and listings.

**Rate limits.** `/v1/products` endpoints use the per-app rate limit. Product updates ( Update product ) also share one counter per store across every caller, by default 60 requests per 60 seconds. The `/v2/products` endpoints and the stock record endpoints are not rate limited.

## Work that finishes later #

Work What the call returns How to confirm it

Product import ( Import products from a file , Start a products import ) 201, empty body, no job ID Not trackable through the API. Read the products afterwards. Every import first gives new SKUs to existing products that share a SKU.

Product export without a selection ( Export products ) 204 Download link emailed to `email` or the store's first user. With `products_ids` the link is in the response instead.

Export stock quantities 204 Link emailed.

Update products in bulk Waits up to 30 seconds Failed items are listed in a 400; the others are saved.

Delete brand 204 Products lose the brand shortly afterwards.

## Related webhooks #

Webhook subscriptions accept the product events `product.create`, `product.update`, `product.delete`, `product.publish`, `product.stock.create`, `product.stock.update` and `product.stock.delete`, and the category events `category.create`, `category.update` and `category.delete`. An app can hold one webhook per `product.*` event per store by default. Subscribe with Create webhook .

## FAQ #

Which headers do I send?

Why does my product come back 404, or why was the price I sent ignored?

Does my app need a products scope?

Which endpoint do I use to change a stock quantity?

Is a variant's ID a product ID?

Why do I get 429 when updating products?

Can I change a product's type after creating it?

Which events tell me a product changed?

Next

Product types
