---
# Synced from https://docs.zid.sa/discount-rules-2535289m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-discount-rules
title: "Discount rules"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/discount-rules-2535289m0
tags: [from-docs-site, partner-docs]
language: en
---

> Discount rules - Zid Docs
# Discount rules

The older store-wide discounts: free shipping, paying online, and ordering from the mobile app. Bundle offers (buy X get Y, or a fixed price for a set) are in Bundle offers ; coupons, including automatic coupons, are in Coupons .

Discount rules no longer change carts

Zid's checkout now applies free shipping, online payment and mobile app discounts as **automatic coupons**, not as discount rules. These endpoints still store and return rules, but creating or changing a rule does not change what shoppers pay. To change one of these offers, find the store's automatic coupon for it with List coupons (its code starts with `FreeShipping-AutoDis`, `OnlinePayment-AutoDi` or `MobileApp-AutoDiscou`) and change it with Update coupon . On newer stores, creating or updating a `free_shipping` rule answers `422`.

## What the resource is #

A **discount rule** is applied to a cart when its `conditions` match, and gives its `actions`. Its kind is its `code`. The store-wide kinds are `free_shipping`, `online_payment` and `mobile_app`, and a store has at most one rule of each.

Rules have UUID IDs and are switched on and off with `enabled`.

A bundle offer is stored as a discount rule with `code` `bundle_offer`, but it has its own endpoints and scopes; manage it in Bundle offers .

## Endpoints by job #

List discount rules

View discount rule

Create discount rule : creates or overwrites the rule of that kind.

Update discount rule : only the fields sent.

## Common jobs #

**Change the store's free shipping, online payment or mobile app offer**

1 .

List coupons and find the store's automatic coupon for that offer (code starting with `FreeShipping-AutoDis`, `OnlinePayment-AutoDi` or `MobileApp-AutoDiscou`).

2 .

Update coupon with the new amount, limits or dates. These coupons cannot be deleted; switch one off instead.

**Read a store's older discount rules**

List discount rules and View discount rule return the rules as they were saved. They no longer affect the cart.

## Rules that hold across the folder #

**Scopes.** Discount rules use the coupon scopes (**Coupons** (Read), **Coupons** (Read and Write)).

**Create is an upsert.** A second create with the same `code` overwrites the existing rule. There is no delete for discount rules: switch a rule off with `enabled: false`.

**Use `enabled`, not `status`.** `status` is accepted in the body but has no effect.

**Updates are partial,** unlike coupons.

**Plan.** Each discount-rule kind needs its own plan feature, and List discount rules reports `enabled: false` for a kind the plan does not include.

**Pagination.** The list is paged with `page` and `per_page`.

### Behaviour to expect #

A discount rule created with a `code` that is not one of the known kinds is stored, hidden from the default list, and cannot be deleted. Only send the documented codes.

## FAQ #

Can I delete a discount rule?

I changed a discount rule. Why did the cart not change?

Why did my create call change the store's existing free-shipping rule?

My rule is switched on but the list shows enabled: false. Why?

Previous

View coupon

Next

Create discount rule
