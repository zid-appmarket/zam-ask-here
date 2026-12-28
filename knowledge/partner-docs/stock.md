---
# Synced from https://docs.zid.sa/stock-2535312m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-stock
title: "Stock"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/stock-2535312m0
tags: [from-docs-site, partner-docs]
language: en
---

> Stock - Zid Docs
# Stock

Stock is held per product and per inventory location. This folder covers a product's stock records (one per location), the list of items stocked at given locations, and an emailed export of all quantities. Creating and changing locations is in the Inventory section.

## What the resource is #

A **stock record** links one product, or one variant, to one inventory location. It has a UUID `id`, the `location`, and either an `available_quantity` or `is_infinite: true` (quantity not tracked, stored as null).

A product has at most one record per location.

Every store has one **default location**. Quantity updates that do not name a location write there.

A product with variants holds its stock on the variants: address each variant by its own ID.

## Endpoints by job #

**Read**

List product stock records : all records of one product or variant.

Retrieve product stock record : one record.

List product stock by location : the store's sellable items (standalone products and variants) stocked at the locations you name, with their stock there only.

**Change one product**

Create product stock record : stock at a location where the product has none yet.

Update product stock record : only the fields sent.

Replace product stock record : `location` required; can move the record to another location.

Delete product stock record

**Export**

Export stock quantities : a file of every quantity, link sent by email.

Related elsewhere: Update product stock for location (many products at one location, in Inventory).

## Common jobs #

**Put a product in stock at a second location**

1 .

List locations to get the location ID.

2 .

List product stock records for the product (or variant) to see where it already has stock.

3 .

Create product stock record with `location` and `available_quantity`.

**Sync quantities from another system**

1 .

List locations to get the location ID (the default location has `is_default: true`).

2 .

Update product stock for location with one item per product or variant, by `product_id`. Products it cannot find are skipped and the call still answers 204, so read the stock records afterwards to confirm.

**See what is stocked at a location**

List product stock by location with `location_ids`. Parent products are not returned, their variants are; products of a special class (vouchers, bundles, digital and similar) and drafts are left out.

**Change the quantity at one location**

Update product stock record with `available_quantity`. If the record is currently unlimited, send `is_infinite: false` in the same request.

## Rules that hold across the folder #

**Headers.** The stock record endpoints need `X-Manager-Token` and `Store-Id`: without either the API returns 403 (an HTML page when `Store-Id` is missing). `Authorization` and `Role` are not needed there.

**Scope.** The stock record endpoints check no app scope.

** List product stock by location ** needs `X-Manager-Token` and an integer `Store-Id` (403 otherwise) and `location_ids`; it checks no app scope.

**Trailing slash.** Call the stock record paths and List product stock by location with the trailing slash; Export stock quantities without it.

**Every PATCH needs a quantity or `is_infinite: true`.** Even a request that only changes `location` must include `available_quantity` (or `is_infinite: true`), otherwise 400 "You must define available_quantity if stock is not infinite".

**A quantity on an unlimited record is discarded** unless `is_infinite: false` is sent with it. On PUT, a missing `is_infinite` keeps its current value.

**Disabled locations.** A record at a disabled location cannot be read, changed or deleted (403), although List product stock records still returns it.

**Product types.** For a dynamic bundle the create, update and delete calls answer as if they succeeded but change nothing. A voucher product's stock follows its available codes. See Product types .

**Writing `stocks` on the product replaces the records.** Update product with `stocks` removes the records of locations you leave out.

Deletes are permanent and written to the stock history.

To hear about stock changes, subscribe to the `product.stock.create`, `product.stock.update` and `product.stock.delete` events with Create webhook .

## FAQ #

How do I move a product's stock from one location to another?

I sent a quantity and it was ignored. Why?

How do I read a variant's stock?

How do I get all quantities as a file?

Previous

Update product video

Next

Create product stock record
