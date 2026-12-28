---
# Synced from https://docs.zid.sa/orders-2535297m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-orders-a4138f
title: "Orders"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/orders-2535297m0
tags: [from-docs-site, partner-docs]
language: en
---

> Orders - Zid Docs
# Orders

Read the store's orders, move them through their statuses, tag and comment on them, and collect payment with payment links. Creating orders is in Create order and returns in Returns and refunds .

## What the resource is #

An **order** has a numeric `id`, a main status (one of nine built-in codes), an optional custom sub-status, a payment status (`pending`, `paid`, `partially_paid`, `refunded`, `voided`) and a `requires_shipping` flag. `display_status` is the sub-status when one is set and active, otherwise the main status.

**Custom sub-statuses** belong to one main status. Their `code` can be sent as a status to Change order status .

**Tags** are free names from a store-wide catalogue; an order carries at most 10.

**Comments** are entries in the order history.

**Payment links** are ZidPay links valid for 30 days.

## Endpoints by sub-folder #

### Orders #

**Read orders**

List orders : page or cursor mode, light objects unless `payload_type=default`.

View order : one order in full, including status history and returns.

Get orders highlights : how many orders reached delivery, and one of them.

List order fulfillment inventories : which location each item is picked from.

List order vouchers : digital codes delivered with orders.

**Status and history**

Change order status

Add order comment

### Tags and custom statuses #

**Custom sub-statuses**

List custom order statuses

Replace custom order statuses

**Tags**

List order tags

Add a tag to an order

### Payment links #

Create order payment link

Send order payment link

Not available through the API yet: setting the shipping status, changing the payment status, confirming or rejecting a bank transfer, and uploading a bank transfer slip.

## Order of calls #

**Sync orders**

1 .

List orders with `cursor` empty, then the `next_cursor` of each response, until it is null. Keep the other parameters the same between pages.

2 .

View order for the orders you need in full.

**Fulfil an order**

1 .

List order fulfillment inventories to know where to pick.

2 .

Change order status to `preparing` (or a sub-status code), then `ready` with the inventory location the order leaves from, then `indelivery` and `delivered`.

3 .

View order to read the current `display_status`.

**Collect an unpaid cash-on-delivery or bank-transfer order online**

1 .

Create order payment link . Nothing is sent yet.

2 .

Send order payment link by SMS, email or both.

The status rules are in Order status lifecycle .

## Rules across the folder #

Every order endpoint checks that the order belongs to the store of the token. The tag endpoints answer an unknown or foreign order with 400, not 404.

Paging: List orders refuses page mode past row 20,000; use cursor mode for full syncs. List order tags and List custom order statuses are not paginated.

Order tags must be in the store's plan; otherwise the tag endpoints return 403.

Payment-link messages are queued; a 200 means accepted, not delivered.

Replace custom order statuses overwrites the whole set

Replace custom order statuses replaces the whole set. Anything you leave out is removed. Read first, send everything back.

## Behaviour to expect #

The `display_status` returned by Change order status lags one call behind; View order shows the right value.

List order vouchers needs `Store-Id` and `X-Manager-Token`, not `Authorization`, needs the trailing slash (301 without), and can return an occasional 500 that does not repeat on the next call.

Adding the same tag twice returns 200 and the order keeps one copy.

Get orders highlights returns `order_index` 500 as the number 100.

## FAQ #

Why does Change order status return the old sub-status?

How do I set one of the store's own statuses, such as "Packaging"?

How do I add one custom sub-status without deleting the others?

How do I remove a tag?

Why does Create order payment link fail?

How do I fetch voucher codes for many orders at once?

Previous

Overview

Next

Order status lifecycle
