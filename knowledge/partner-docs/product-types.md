---
# Synced from https://docs.zid.sa/product-types-2535301m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-product-types
title: "Product types"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/product-types-2535301m0
tags: [from-docs-site, partner-docs]
language: en
---

> Product types - Zid Docs
# Product types

Every product has a type, set in `product_class` when it is created. The type decides which fields the product accepts, which values Zid forces, and which other folders you need to make the product sellable. This page covers the types and their rules; the fields themselves are on Create product and Update product .

## The types #

Type `product_class` Plan feature needed

Regular (standard) `null` (or leave it out) none

Downloadable `downloadable` Downloadable products

Voucher `voucher` Voucher products

Grouped product `grouped_product` Grouped products

Dynamic bundle `dynamic_bundle` Dynamic bundles

Crowdfunding project `crowdfunding_project` none checked by the product endpoints

Donation item `donation_item` none checked by the product endpoints

Gifting product `gifting_product` Gifting products

A missing plan feature returns 403. A rule that a type rejects returns 400.

## What each type forces and needs #

Type What Zid forces What you must send

Regular (standard) nothing `name` and `price`

Downloadable Unlimited stock (`is_infinite: true`), no shipping; `quantity` is dropped Nothing beyond a regular product. `meta.download_limit` and `meta.expiration_period` (each at least 1) are optional.

Voucher No shipping; `quantity` is dropped; stock follows the voucher codes Nothing at creation; add codes afterwards

Grouped product Weight is cleared (taken from the members) `group_products` (members and quantities) and `stocks` with at least one location, unless the product is a draft

Dynamic bundle Weight is cleared; `quantity`, `is_infinite` and `stocks` are dropped `meta.location_id`; at least one selection group before any later update

Crowdfunding project `price` is always 1; no shipping; `quantity` and `stocks` are dropped and the stock is computed from the goal `meta.project_goal_amount` (at least 1), unless `meta.is_open_donation` is true

Donation item No shipping; `quantity` and `stocks` are dropped and the stock is computed from the unit total `meta.total_units` (at least 1), unless `meta.is_open_donation` is true

Gifting product nothing Must not have variants

## Rules per type #

**Regular.** Accepts everything on the create and update pages: variants, `quantity` or `is_infinite` for the default location, or `stocks` per location, custom fields, a badge and a brand.

**Downloadable.**

Stock is never tracked: the product is saved as unlimited whatever you send.

Sending `requires_shipping: true` is rejected.

Attach the files with the downloadable endpoints in Digital products : request an upload URL with Generate upload URL , upload the file, then Add product downloadable . A product has a plan limit on the number of files and their total size.

**Voucher.**

`is_infinite: true` and `requires_shipping: true` are rejected; `quantity` is ignored, and `stocks` is ignored on update.

Stock is the number of the product's voucher codes with status `AVAILABLE`, recalculated whenever codes are added, changed or deleted with Create voucher , Import vouchers and the other voucher endpoints.

A full product read carries `vouchers_count`.

Variants can be added, but not once the product has voucher codes ( Add or update product variants ).

**Grouped product.**

`group_products` lists members by `item_id` and `item_quantity` (at least 1). Members must be regular products of the same store without variants of their own (a standalone product or a single variant); another typed product or a parent product is rejected.

`stocks` must name at least one location, and every location must be able to supply all members.

An empty `group_products` is rejected unless the product is a draft. On update, sending `group_products` replaces the members.

**Dynamic bundle.**

`meta.location_id` (a location UUID) is required.

The customer picks items from selection groups, managed in Variants and options , for example with Save selection groups in bulk . Once the product exists, an update that is not a draft is rejected while the bundle has no selection group.

Stock is not set on the bundle: the stock record endpoints answer as if they succeeded but change nothing ( Create product stock record , Update product stock record ).

**Crowdfunding project.** The quantity is the number of 1-unit shares still open.

`price` other than 1, any `sale_price`, `is_infinite: true` and `requires_shipping: true` are rejected.

`meta.project_goal_amount` sets the goal; `meta.project_external_collected_amount` records money collected outside the store and is subtracted from the open amount. A new goal cannot be lower than what has already been collected.

With `meta.is_open_donation: true` there is no goal, and the goal cannot be changed while open donation stays on.

The response's `meta` adds computed progress fields (collected and remaining amounts, percentage).

**Donation item.** Like a crowdfunding project, but with a merchant-set price per unit.

`sale_price`, `is_infinite: true` and `requires_shipping: true` are rejected.

`meta.total_units` sets how many units are needed; `meta.external_purchased_units` records units bought outside the store. A new total cannot be lower than the units already bought.

`meta.is_open_donation` works as for crowdfunding projects.

**Gifting product.** An add-on product sold alongside others (for example gift wrapping). Sending `attributes`, or updating a product that already has variants, is rejected.

## What each type is left out of #

List product stock by location leaves out all typed products.

Add or update product variants works only for regular and voucher products.

Filter a list by type with `product_class` on List products (use `default` for regular products). That filter is ignored when the list is answered from the search index, for example when `q` or `sku` is also sent.

## Worked sequence: a downloadable product #

1 .

Create product with `Role: Manager`, `product_class: "downloadable"`, `name`, `price` and optionally `meta: {"download_limit": 3}`. Keep the `id`.

2 .

Generate upload URL for that product and upload the file to the returned URL with the returned form fields.

3 .

Add product downloadable with the returned storage key as `file`.

4 .

View product : `is_infinite` is true and `requires_shipping` is false.

## What cannot be changed later #

**The type.** An update whose `product_class` differs from the stored one is rejected with "Changing product_class is not allowed! please delete the product and create a new one." Delete the product and create it again with the right type.

The values a type forces are re-applied on every update, so sending a quantity to a downloadable, voucher, bundle or donation product has no effect.

## FAQ #

Can I turn a regular product into a voucher or downloadable product?

Why does my voucher product show a stock quantity I did not set?

Why did creating a product return 403?

How do I set the stock of a grouped product or a bundle?

Why was the price of my crowdfunding project set to 1?

Can a downloadable or voucher product be shipped?

Previous

Overview

Next

Overview
