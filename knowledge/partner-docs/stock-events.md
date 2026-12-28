---
# Synced from https://docs.zid.sa/stock-events-2566205m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-stock-events
title: "Stock events"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/stock-events-2566205m0
tags: [from-docs-site, partner-docs]
language: en
---

> Stock events - Zid Docs
# Stock events

`product.stock.create`, `product.stock.update` and `product.stock.delete`: sent when a product's stock record at a location is created, changed or removed by the merchant or an app. One event is sent for each stock record.

**In short:** these events follow edits to stock, not sales. Stock that goes down because of orders sends no event, so read stock through the API when you need the live quantity.

## When each event is sent #

Event Sent when

`product.stock.create` A product gets stock at a location for the first time: through the product, stock or location stock endpoints, the dashboard, or a stock import.

`product.stock.update` A stock record's quantity or unlimited setting changes: a stock edit, a manual adjustment, a change of availability mode, an import, or a bundle's stock being recalculated. Not sent when the quantity and the unlimited setting stay the same.

`product.stock.delete` A product's stock at a location is removed, for example when a stock update replaces the product's locations, or when variants are deleted.

Not sent:

when stock goes down or back up because of an order or a cart;

when variants are dropped because the product's options changed.

## Payload: create and update #

Key Type Meaning

`id` string (UUID) The stock record.

`product_id` string (UUID) The product or variant.

`location` string (UUID) The location.

`available_quantity` integer or null The quantity. Null when stock is unlimited.

`is_infinite` boolean Whether stock is unlimited.

`sale_channels` array of strings The location's sale channels, for example `online_store` or `pos`.

It matches a stock record as List product stock records returns it, plus `product_id` and `sale_channels`.

## Payload: delete #

Key Type Meaning

`stock_id` string (UUID) The removed stock record.

`product_id` string (UUID) The product or variant.

`location` string (UUID) The location.

`sale_channels` array of strings The location's sale channels.

`deleted_at` string or null When it was removed, as a date and time. It usually has no time zone offset.

## FAQ #

How do I keep my stock in step with sales?

Previous

Product events
