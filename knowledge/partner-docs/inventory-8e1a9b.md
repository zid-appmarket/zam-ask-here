---
# Synced from https://docs.zid.sa/inventory-2535284m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-inventory-8e1a9b
title: "Inventory"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/inventory-2535284m0
tags: [from-docs-site, partner-docs]
language: en
---

> Inventory - Zid Docs
# Inventory

The Inventory section manages the store's inventory locations (warehouses, branches and other places stock is held): the locations themselves and stock quantities per location. Reading or changing a single product's stock records is in the Products section's stock pages; shipping methods are in Shipping .

## Choose where to start #

Task Start here The one boundary to know

Create, change or disable locations; set stock at a location Locations A location with stock cannot be disabled without `new_location_id`.

## Usual order of calls #

1 .

Read List locations . The response also reports how many locations are active and how many the store's plan allows.

2 .

Create a location with Create location if needed.

3 .

Put stock there with Update product stock for location and check it with List product stock records .

## Identity and relationships #

**Location IDs** are UUIDs, returned with dashes. The pickup options in the Shipping section store the same ID without dashes; see Shipping options .

**Product IDs** used with locations are product or variant UUIDs from the Products section, in lowercase.

**Stock** is held per product and location. The store always has one default location; quantity updates that do not name a location write to it.

## Credentials and scopes #

Which header each service checks, and what each failure looks like, is explained in Credentials and headers .

Send `X-Manager-Token` and `Store-Id` on every call. A request without `X-Manager-Token` returns 403 JSON "Authentication credentials were not provided.", and one without `Store-Id` returns a 403 HTML page. `Authorization` and `Role` are not needed.

No app scope is checked on these endpoints: any manager token for the store can call them, including the stock writes.

Paths end with a slash (`/v1/locations/`). Call them with the trailing slash; without it the server answers with a redirect.

Plan limits apply: the number of enabled locations and fulfilment priorities.

## Work that finishes later #

Work What the call returns How to confirm it

Moving stock when a location is disabled with `new_location_id` 200 with the location The move runs in the background. Read the products' stock records at the target location.

Product re-indexing after location or stock changes The normal response Storefront search and filters catch up shortly afterwards; there is nothing to poll.

## FAQ #

Which headers does my app need for locations?

Does my app need an inventory scope?

How do I know how many locations the store may enable?

Should I set stock per location here or through the Products section?

Why does a pickup option refuse my location ID?

What is not possible through the API?

Next

Overview
