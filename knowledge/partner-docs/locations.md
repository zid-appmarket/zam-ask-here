---
# Synced from https://docs.zid.sa/locations-2535285m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-locations
title: "Locations"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/locations-2535285m0
tags: [from-docs-site, partner-docs]
language: en
---

> Locations - Zid Docs
# Locations

An inventory location is a place where the store holds stock: a warehouse, a branch or a pickup point. Each location has a city, coordinates and sales channels. One location is always the store's default. This folder covers the locations and setting stock at a location.

## Endpoints by sub-folder

### Locations

**The locations themselves**

Job Endpoint

List locations, with the plan's active-location count and limit List locations

Read one location View location

Add a location Create location

Change some fields, disable, make default, reorder Update location

**Stock**

Job Endpoint

Set the stock of many products at one location Update product stock for location

## Order of calls

**Open a new location**

- Create location with `name`, `city`, `coordinates`, `is_default`, `is_private` and `is_enabled`. A city in Saudi Arabia also needs `short_address`.

- Update product stock for location . The location must be enabled.

**Close a location**

- If it is the default, make another enabled location the default with Update location (`is_default: true` on the other location).

- Disable it with Update location : `is_enabled: false`, plus `new_location_id` if it has stock (`has_stocks: true`). The stock is moved to that location in the background.

## Rules across the folder

- **Headers:** `X-Manager-Token` and `Store-Id` on every call. Without `X-Manager-Token`: 403 JSON "Authentication credentials were not provided."; without `Store-Id` a 403 HTML page. `Authorization` and `Role` are not needed.

- **No app scope** is checked on any endpoint here. Demo stores are refused on most writes.

- **Trailing slash:** every path ends with `/`; without it the server redirects.

- **IDs:** location IDs are dashed UUIDs. Pickup options in the Shipping section need the same ID without dashes. Product IDs in stock requests must be lowercase UUIDs.

- **Pagination:** List locations defaults to 100 items and allows up to 200. The `next` link of the locations list can come back as an `http://` URL; switch it to `https` or build the page URL yourself.

- **Plan limits:** enabling a location beyond the plan's active-location limit is refused (400); `fulfillment_priority` needs a plan that includes fulfilment priorities (403).

- **Default location:** a store always has one. It cannot be disabled, and `is_default: false` on it is silently ignored; make another location the default instead.

- **Enabled location required** for setting stock.

## Behaviour to expect

- Disabling a location that still has stock without `new_location_id` returns 400 `{"is_enabled": ["You must pass new_location_id when disabling an inventory location that has stocks"]}`.

- Update product stock for location returns 400 "You must provide a list." for a JSON object body instead of an array, and 400 "Invalid UUID" for an uppercase UUID.

WARNING

Skipped stock items still return 204

Update product stock for location returns 204 for an unknown product ID, also on a disabled location. Skipped items give no signal, so confirm the result by reading the stock back.

## FAQ

Items are skipped without an error when the product ID is not a simple product or variant of the store (unknown IDs, parent products with variants, calculated bundles), or when the values equal the current stock. Confirm with List product stock records . See Update product stock for location .

No. It replaces it. To switch from unlimited to a quantity, send `is_infinite: false` together with `available_quantity`. See Update product stock for location .

Previous

Overview

Next

Create location
