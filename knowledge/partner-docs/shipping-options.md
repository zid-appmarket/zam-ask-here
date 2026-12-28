---
# Synced from https://docs.zid.sa/shipping-options-2535316m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-shipping-options
title: "Shipping options"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/shipping-options-2535316m0
tags: [from-docs-site, partner-docs]
language: en
---

> Shipping options - Zid Docs
# Shipping options

The ways a store gets orders to customers, read-only. **Delivery options** are every way the store delivers, carrier-based and custom. **Custom shipping methods** are delivery options with no Zid-integrated carrier behind them, created by your app. **Pickup options** let customers collect an order from one of the store's inventory locations. Creating or changing any of them is not available through the API yet.

## What the resources are #

A **delivery option** is one way the store delivers, with the cities it covers. Pickup options are never among them.

A **custom shipping method** has a name, a status and a list of tiers. Each **tier** is a set of cities with one price rule and a cash-on-delivery setting, and the method is offered at checkout only to customers in a city covered by an enabled tier.

A **pickup option** is tied to one inventory location and is free of charge for the customer.

## Endpoints by sub-folder #

### Delivery options #

Job Endpoint

List the store's delivery options and the cities each covers List delivery options

### Custom shipping methods #

Job Endpoint

List the methods your app created, with status and price summary List custom shipping methods

Read every tier of one method, enabled or disabled List custom shipping method tiers

See which countries a method's tiers can draw cities from List countries available for tiers

See which cities a method's tiers can use, and which are already taken List cities available for tiers

### Pickup options #

Job Endpoint

List the pickup options your app created List pickup options

## Order of calls #

**Read your app's custom methods and their coverage**

1 .

List custom shipping methods to get each method's `shipping_method_id` and `status`.

2 .

List custom shipping method tiers with that ID to read the cities and prices.

3 .

To see the coverage still open for a method: List countries available for tiers , then List cities available for tiers filtered with `countries[]`. Cities with `available: false` are already in one of the method's tiers.

## Rules across the folder #

**Headers:** only `Authorization` is needed in all three sub-folders. Requests are rate limited per app.

**Stores that use shipping zones** behave differently from other stores in the delivery and pickup lists; see the rules for each below. One sign of such a store is an empty `select_cities` on every item of List delivery options .

### Delivery options #

**Not paginated, no filters.** One call returns every option.

**No pickup.** Pickup options are never included.

**Arabic name.** `name` is always the Arabic name, whatever `Accept-Language` is.

**Stores that use shipping zones** return an empty `select_cities` for every option and list only options attached to at least one zone. Other stores list only options that cover at least one city. On a shipping-zones store, custom options created by the app can be missing from the list.

**Scope and permission:** the scope is **Delivery Options** (Read) (or **Delivery Options** (Read and Write)). The merchant user behind the token needs one of the dashboard permissions: view shipping and delivery, view orders, or manage Mazeed.

### Custom shipping methods #

**Your app's methods only.** Every endpoint looks the method up among the custom methods the calling app created in this store. A method created by the merchant, by another app, a carrier method, a pickup option or a deleted method returns 404.

**App tokens only.** A token that does not belong to an app gets 403, as does an app token whose merchant user lacks the dashboard permission to manage shipping and delivery.

**Scope:** **Delivery Options** (Read); no other scope is accepted.

**404 body:** `message.code` is `ERROR_POPUP_OK` with the description "Shipping option not found". Match on the HTTP status.

**Status:** `active`, `activation_pending` (never enabled, or left with no enabled tier) or `disabled`. The methods list orders by status, then by name.

**Pagination:** only the methods list is paginated (`per_page`, default 5, and `page`). On the last page `next_page` equals the current page, so stop when `page` reaches `last_page`. The other three endpoints return everything in one response.

**One city, one tier.** A city can be in only one tier of a method, enabled or disabled.

**Tier cities are not the country city list.** The cities a tier can use are those in List cities available for tiers ; this is not the same set as List cities for a country , and some city IDs from the country list are not allowed in tiers.

### Pickup options #

**Your app's options only.** Options created by the merchant or by other apps are never returned, and options whose location has been deleted are left out.

**Stores that use shipping zones:** pickup options that are not linked to a shipping zone are not listed (see the note below).

**Location IDs, dashed and undashed.** The locations endpoints return location IDs as dashed UUIDs. Pickup options store the location ID as 32 hexadecimal characters without dashes, so strip the dashes from a location ID before using it with the pickup options endpoints, including the `inventory_location_id` filter.

**Pagination:** `per_page` defaults to 5. On the last page `next_page` equals the current page.

**App tokens only;** the scope is **Delivery Options** (Read), and the merchant user behind the token needs the dashboard permission to manage shipping and delivery.

Your pickup options can be missing on shipping-zones stores

On stores that use shipping zones, a pickup option the app has created can be left out of the list, whether active or disabled, with or without filters. Do not rely on this list to discover your own options on those stores.

## FAQ #

Can I create a method, add a tier or change a price through the API?

How do I get the English name of a delivery option?

Why is select_cities empty for every delivery option?

Why is a custom method my app owns missing from the delivery options list?

Does the delivery options list show only active options?

Why is my custom shipping methods list empty?

How do I find which methods deliver to a given city?

What does delivery_cost in the methods list mean?

Why does a method show activation_pending although it has tiers?

Which city IDs can a tier contain?

Why do I get every city in the world from the available-cities endpoint?

Is the method's description returned anywhere?

Why does the list return no pickup options although my app created some?

How do I list the pickup options for one location?

Does the pickup list include the merchant's own pickup points?

What does a pickup option cost the customer?

Previous

Overview

Next

List delivery options
