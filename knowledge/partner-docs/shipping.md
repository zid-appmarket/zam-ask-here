---
# Synced from https://docs.zid.sa/shipping-2535314m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-shipping
title: "Shipping"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/shipping-2535314m0
tags: [from-docs-site, partner-docs]
language: en
---

> Shipping - Zid Docs
# Shipping

The Shipping section lets an app read the store's shipping set-up: the countries and cities Zid knows, the store's delivery options, and the custom shipping methods and pickup options your app created. Every endpoint in this section is a read. Creating, changing, enabling, disabling or deleting shipping methods, tiers, delivery options or pickup options is not available through the API yet. Inventory locations, which pickup options point to, are in the Inventory section.

## Choose where to start #

Task Start here The one boundary to know

Look up country and city IDs Countries and cities The lists are the same for every store; they do not tell you where a store ships.

See every delivery option the store offers; read the custom shipping methods and pickup options your app created Shipping options Read only. Custom methods and pickup options are returned only when the calling app created them, and the delivery options list never includes pickup.

## Usual order of calls #

1 .

Read List countries once and keep the country IDs, then List cities for a country for the countries you need. Both lists change rarely and can be cached.

2 .

Read List delivery options to see what the store offers customers at checkout.

3 .

If your app owns custom shipping methods, read them with List custom shipping methods , then each method's tiers with List custom shipping method tiers .

4 .

If your app owns pickup options, read them with List pickup options .

## Identity and relationships #

**Country and city IDs** are integers shared by all stores. The same city ID is used in delivery option `select_cities`, in tier `cities` and in the custom-method filters.

**Shipping method IDs** are integers. A custom shipping method and a pickup option are both shipping methods, but each list returns only its own type. The custom-method and pickup endpoints look the ID up among the methods the calling app created in this store; anything else is 404.

**Tiers** belong to one custom shipping method. A city can be in only one tier of a method.

**Locations:** a pickup option points to an inventory location of the store. Location IDs are UUIDs; see Shipping options for the format the pickup endpoints use.

## Two kinds of store #

Stores manage shipping in one of two ways, and some lists answer differently:

Stores that manage shipping through shipping zones Other stores

List delivery options `select_cities` is always empty; only options attached to at least one zone are returned. `select_cities` lists the covered cities; only options covering at least one city are returned.

List pickup options Pickup options that are not linked to a zone are left out; this can include every option the app has created. All of the app's pickup options are returned.

The API has no field that names the store's kind. One sign: on stores that use shipping zones, every delivery option comes back with an empty `select_cities`.

## Credentials and scopes #

Which header each service checks, and what each failure looks like, is explained in Credentials and headers .

Every shipping endpoint answers with only `Authorization`; `X-Manager-Token`, `Store-Id` and `Role` are not needed.

Scopes: the countries and cities lists accept **Countries & Cities** (Read). Every other endpoint accepts **Delivery Options** (Read); List delivery options also accepts **Delivery Options** (Read and Write).

The custom-method and pickup endpoints accept only app tokens, and the merchant user behind the token must have the dashboard permission to manage shipping and delivery. The delivery options list needs one of: view shipping and delivery, view orders, or manage Mazeed.

Every endpoint except the countries and cities lists is rate limited per app (429).

## FAQ #

Can my app create or change shipping methods, tiers or pickup options through the API?

Why does the custom shipping methods list come back empty when the store clearly has shipping set up?

Which headers do I need on shipping calls?

Why do I get 403 on custom-method or pickup endpoints with a valid token?

How do I recognise "not found" errors on these endpoints?

Can I use any city from the country list in a custom shipping method's tiers?

Do the delivery options and custom methods lists show the same methods?

Next

Overview
