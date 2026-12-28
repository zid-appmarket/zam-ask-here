---
# Synced from https://docs.zid.sa/location-events-2566201m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-location-events
title: "Location events"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/location-events-2566201m0
tags: [from-docs-site, partner-docs]
language: en
---

> Location events - Zid Docs
# Location events

`location.create`, `location.update` and `location.delete` for the store's inventory locations, and `location.shipping-zone.attach` and `location.shipping-zone.detach` for the shipping zones a location serves. See Locations .

## When each event is sent #

Event Sent when

`location.create` A location is created.

`location.update` A location is saved, whether or not a field changed. Also when Zid disables locations above the store's plan limit after a plan change.

`location.delete` A location is deleted (only a disabled location that is not the default can be).

`location.shipping-zone.attach` A shipping zone is added to a location.

`location.shipping-zone.detach` A shipping zone is removed from a location.

## Payload: create and update #

The location as View location returns it, plus `linked_users`:

Key Type Meaning

`id` string (UUID) The location.

`name` object `{ar, en}` Its name in each language.

`type` string `PHYSICAL`, `DIGITAL` or `FULFILLMENT_SERVICE`.

`city` object `id`, `name`, `ar_name`, `country` and `country_code`.

`coordinates` object or null `{latitude, longitude}`.

`full_address`, `short_address`, `district`, `street` string or null The address.

`fulfillment_priority` integer or null The order in which stock is taken from locations.

`is_default`, `is_private`, `is_enabled` boolean Settings.

`channels` array of strings Sale channels.

`meta` object or null Extra settings, for example a delivery distance.

`has_stocks` boolean Always `false` in this event. Use the API to know whether the location holds stock.

`linked_users` array Staff linked to the location: `user_uuid`, `full_name`.

## Payload: delete #

Key Type Meaning

`location_id` string (UUID) The deleted location.

`deleted_at` string UTC date and time, in the form `YYYY-MM-DD HH:MM:SS.ffffff+00:00`.

## Payload: shipping zone attached #

Key Type Meaning

`id` string (UUID) The link between the location and the zone.

`shipping_method_zone` integer The shipping zone.

The payload does not say which location the zone was added to. Keep the `id`, or list each location's shipping zones through the API to find it.

## Payload: shipping zone detached #

Key Type Meaning

`location_shipping_zone_id` string (UUID) The removed link, the `id` from the attach event.

`deleted_at` string When it was removed. It has no time zone offset.

## FAQ #

How do I find the location of an attached shipping zone?

Previous

Customer events

Next

Order events
