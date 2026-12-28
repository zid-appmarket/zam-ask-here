---
# Synced from https://docs.zid.sa/delivery-area-2537158m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-delivery-area
title: "Delivery area"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/delivery-area-2537158m0
tags: [from-docs-site, partner-docs]
language: en
---

> Delivery area - Zid Docs
# Delivery area

The Delivery area section is for the delivery-location picker and address helpers: the places the store delivers to, saving the shopper's chosen location, the branches that serve it, and Saudi national address lookup. Delivery addresses, shipping and payment are chosen in the store's checkout page, not here.

## Choose where to start #

Task Start here The one thing to know

Fill the delivery-location picker List shipping destinations Only places this store delivers to.

Save the shopper's choice Set delivery location Kept in cookies of the shared cookie store.

Check coverage before saving Get delivery zone Reads only; saves nothing.

Find the branch that delivers, or pickup branches List shipping inventories `delivery` needs a map point.

Fill a Saudi address from a code or map point Get Saudi national address Saudi Arabia only.

Country and city pickers in a form List countries , List cities of a country Every place Zid knows, not the store's.

## Usual order of calls #

1 .

Read how the store wants the location chosen in Get store settings : `settings.products.filter_by_city`, and `settings.zones` (`selection_enabled`, `selection_mode`, `precision`). If neither city filtering nor delivery zones are on, your app does not need a location picker.

2 .

`selection_mode` says when to ask: `required_on_store_visit` when the app opens, `required_on_add_to_cart` before the first item goes into the cart, `automatic` otherwise.

3 .

Fill the picker from List shipping destinations ; `default_cities` gives a city to preselect for each country.

4 .

When `settings.zones.precision` is `coordinates`, also take a map point. In Saudi Arabia, Get Saudi national address can turn a short address code into an address with its `zid_city_id`.

5 .

Optionally, Get delivery zone to tell the shopper whether the store delivers there and whether quick delivery or pickup is offered.

6 .

Set delivery location with the `city_id` (and the point). Then load the catalog and cart: they follow the saved location.

For pickup, list the branches with List shipping inventories and `fulfillment_type=pickup`, nearest first when you send a point or by city with `city_id`.

## Rules across the section #

**No login needed.** Every call works for guests and logged-in shoppers alike.

**One city ID.** The city `id` from List shipping destinations or List cities of a country , and the `zid_city_id` from Get Saudi national address , are what the other calls take as `city_id`. The national address's own `city_id` is Saudi Post's, not Zid's.

**Coordinates come in pairs.** Wherever a call takes `latitude` and `longitude`, send both or neither.

**Caching.** Countries and cities may be cached for up to a day; shipping destinations and national addresses for five minutes, per shopper.

The saved location lives in cookies

Set delivery location sets `destination_city` and `destination_coordinates` for 30 days, beside the `session` cookie. Keep them in the same cookie store as your WebViews (see Requests and sessions ) so product lists, the theme's home sections, cart stock and the checkout page all see the same location. It does not change the language, market or currency, which follow `Accept-Language`.

## FAQ #

Which list should I use for the delivery-location picker?

Do I have to send a map point, or is a city enough?

Does the delivery location change what the shopper sees?

How do I tell the shopper the store does not deliver to their location?

Can I look up addresses outside Saudi Arabia?

Previous

List my reviews of a product

Next

Get delivery zone
