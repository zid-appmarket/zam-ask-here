---
# Synced from https://docs.zid.sa/marketing-2535286m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-marketing
title: "Marketing"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/marketing-2535286m0
tags: [from-docs-site, partner-docs]
language: en
---

> Marketing - Zid Docs
# Marketing

The Marketing section covers the store's promotions and customer rewards: coupons, automatic discount rules, bundle offers and the loyalty points program. Customer wallets and cashback rules are in the Customers section; bank-card discounts are not available through the API yet.

## Choose where to start #

Task Start here The one boundary to know

Give customers a discount code, or a discount that applies on its own within dates and limits, tiered (progressive) discounts included Coupons Update coupon is a full replacement: a field you leave out, dates and status included, is reset.

Switch on or tune the store-wide automatic discounts: free shipping, paying online, ordering from the mobile app Discount rules A store has one rule of each kind. Create overwrites the existing rule with the same `code`, and there is no delete.

Sell products together: buy X get Y, or a fixed price for a set Bundle offers Bundle offers have their own endpoints and their own scope; do not create them through the discount-rule endpoints.

Let customers earn points on purchases and spend them on discounts, read balances and history Loyalty program Changing the points rate applies to every collection rule of the store, point of sale included. See Loyalty points .

### Coupons, discount rules or bundle offers? #

Coupons Discount rules Bundle offers

How it reaches the cart Customer enters the code (`CODE`), or applied without a code (`AUTOMATIC`) Applied automatically when the conditions match Applied automatically when the cart holds the offer's products

How many Any number; 2 to 200 at a time with bulk generation At most one per kind: `free_shipping`, `online_payment`, `mobile_app`. No longer applied to carts: these offers are automatic coupons now Any number

Typical use Campaign codes, influencer codes, one-off codes for customers, tiered spend discounts "Free shipping above X", "discount for paying online", "discount in the app" "Buy 2 get 1 free", "3 items for 100"

Sales channels Online store, Mazeed, point of sale and mobile app, each switched separately Store-wide Store-wide

Loyalty points are not a discount you configure per campaign: the loyalty program is one program per store with its own rules.

## Usual order of calls #

1 .

Check what the store's plan allows. Coupon creation, bulk generation, bulk update, duplication, deletion, bundle offers and the loyalty program are plan features; a missing feature returns 403 on the write (List bundle offers returns an empty page instead, and Get loyalty program status returns `false`).

2 .

Read the current state before changing it: List coupons , List discount rules , List bundle offers , Get loyalty program settings .

3 .

Create or change the promotion. For anything that replaces a whole object, such as Update coupon, send back the full object you read with your changes.

4 .

Read it back to confirm, especially after the routes that return no ID or work in the background (see below).

## Identity and relationships #

Everything here belongs to one store. Coupons have numeric IDs; discount rules and bundle offers share one UUID ID space (a bundle offer is a discount rule with `code` `bundle_offer`); loyalty rules and redemption methods have UUIDs.

Loyalty endpoints take the customer ID from the Customers section ( List customers ).

Bundle offers and coupons limited to products or categories take product and category IDs from the Products section. Bundle offers do not check those IDs against the store, and overlapping offers are not rejected.

A cashback rule with codes (Customers section) creates a coupon for each code. Those coupons appear in List coupons with `purpose` `cashback` and cannot be updated, deleted, duplicated or switched through the coupon endpoints.

## Credentials and scopes #

Folder Scopes Headers needed

Coupons **Coupons** (Read) for reads, **Coupons** (Read and Write) for changes `Authorization`

Discount rules **Coupons** (Read) for reads, **Coupons** (Read and Write) for changes `Authorization`

Bundle offers **Bundle Offers** (Read) for reads, **Bundle Offers** (Read and Write) for changes `Authorization`

Loyalty program **Loyalty** (Read) for reads, **Loyalty** (Read and Write) for changes `Authorization`

Which header each service checks, and what each failure looks like, is explained in Credentials and headers . For coupons, discount rules, bundle offers and loyalty, the API returns 401 without `Authorization` and still succeeds without `X-Manager-Token`, `Store-Id` or `Role`; send the headers each endpoint page lists. Write routes also check the merchant user's dashboard permissions (for example "manage coupons", "manage loyalty") and return 403 when they are missing.

## Work that finishes later #

Work What the call returns How to confirm it

Generate coupons in bulk A confirmation, no codes, no job ID Search List coupons for the prefix; the test coupons appeared within about 8 seconds.

Duplicate coupons in bulk A confirmation, no IDs Search List coupons for `Copy`; the test copy appeared within about 30 seconds.

First call to Activate or deactivate the loyalty program The program status The default redemption method is created in the background; read Get loyalty program settings .

Get loyalty program analytics Cached figures Point totals can be up to 6 hours old, customer counts up to 24 hours.

## FAQ #

Should I use a coupon or a discount rule for free shipping?

Should I use a discount rule or a bundle offer?

Why can't I change some coupons the merchant did not create?

Can I apply a coupon to an order my app creates?

Can I manage bank-card discounts, or import and export coupons?

What happens when the store's plan does not include a feature?

Next

Overview
