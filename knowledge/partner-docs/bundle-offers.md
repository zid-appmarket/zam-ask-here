---
# Synced from https://docs.zid.sa/bundle-offers-2535287m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-bundle-offers
title: "Bundle offers"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/bundle-offers-2535287m0
tags: [from-docs-site, partner-docs]
language: en
---

> Bundle offers - Zid Docs
# Bundle offers

Automatic offers that apply when the cart holds the offer's products: buy X get Y, or a fixed price for a set. The store-wide automatic discounts (free shipping, paying online, the mobile app) are in Discount rules ; coupons are in Coupons .

## What the resource is #

A **bundle offer** is a discount rule with `code` `bundle_offer`, with a UUID ID. A store can have any number. The type of its first action decides what kind of offer it is:

**Buy X, get Y** (`percentage`, `free` or `fixed`): 1 to 3 conditions, and actions that give a discount on a quantity of products.

**Set price** (`set_price`): exactly one action whose `value` is the price of the complete set; 1 to 3 conditions, one per group of the set, each `products_quantity` `>=`.

Bundle offers point at products (`product_ids`) or categories (`category_ids`). Product IDs are stored and returned without hyphens.

Offers are switched on and off with `enabled`.

## Endpoints by job #

**Read**

List bundle offers : conditions and actions with IDs only.

View bundle offer : also carries the matching products and categories.

**Create and change**

Create bundle offer

Update bundle offer : only the fields sent.

**Delete**

Delete bundle offer

Bulk delete bundle offers

## Common jobs #

**Create a bundle offer**

1 .

Pick the products from the Products section.

2 .

Create bundle offer . Keep the UUID from the response.

3 .

View bundle offer to check the stored conditions and actions.

**Change or end a bundle offer**

Change: Update bundle offer with only the fields to change. `conditions` and `actions` are replaced as a whole when sent.

Pause: update with `enabled: false`. End: Delete bundle offer .

## Rules that hold across the folder #

**Scopes.** **Bundle Offers** (Read) for reads and **Bundle Offers** (Read and Write) for changes. These are not the coupon scopes the discount rules use.

**Use `enabled`, not `status`.** `status` is accepted in the body but has no effect.

**Updates are partial,** unlike coupons.

**Not checked:** product and category IDs on a bundle offer are not checked against the store, and offers that share products with another offer are not rejected.

**Plan.** Creating a bundle offer needs bundle offers in the store's plan (403 otherwise). Without it, List bundle offers returns an empty page.

**Pagination.** The list is paged with `page` and `per_page`.

### Behaviour to expect #

Delete bundle offer returns 204 for a non-bundle rule and deletes nothing.

## FAQ #

Should I use "buy X get Y" or "set price"?

Does Delete bundle offer tell me when nothing was deleted?

Why does List bundle offers return nothing?

How do I get the products of an offer?

Previous

View discount rule

Next

Bulk delete bundle offers
