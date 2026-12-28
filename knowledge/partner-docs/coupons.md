---
# Synced from https://docs.zid.sa/coupons-2535288m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-coupons
title: "Coupons"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/coupons-2535288m0
tags: [from-docs-site, partner-docs]
language: en
---

> Coupons - Zid Docs
# Coupons

Coupons give a discount, free shipping or free cash on delivery to carts that meet their conditions, within a date range and usage limits. This folder covers creating, reading, changing, duplicating and deleting coupons, one at a time and in bulk. Store-wide automatic discounts are in Discount rules ; bundle offers are in Bundle offers . Coupon import and export are not available through the API yet.

## What the resource is #

A **coupon** has a numeric ID, a name, a `code` (unique in the store, up to 20 characters) and a discount: `discount_type` `f` (fixed amount), `p` (percentage) or `n` (no discount, for example free shipping only).

`applying_method` `CODE` means the customer enters the code; `AUTOMATIC` applies it without a code. A **progressive** coupon (`discount_strategy` `progressive`) is a tiered automatic discount; only one active progressive coupon may cover a period.

A coupon is switched on or off **per sales channel**: the online store (`status` / `coupon_status`), Mazeed, the point of sale (two flags: active and listed) and the mobile app.

`apply_to` with `apply_to_array` limits the coupon to products or categories, or excludes them.

Coupons with a `purpose` are managed by Zid: `cashback` codes belong to a cashback rule in the Customers section, `affiliate` codes to an affiliate, `store_program` codes to a store program. They cannot be changed or deleted here; the API answers "This offer is managed by the system and cannot be changed." (or the cashback or affiliate wording).

## Endpoints by job #

**Read**

List coupons : short form, with counts of active, inactive and expired coupons.

View coupon : full form with note, products or categories and usage figures.

**Create**

Create coupon

Generate coupons in bulk : 2 to 200 coupons with random codes, in the background.

Duplicate coupon

Duplicate coupons in bulk : in the background.

**Change**

Update coupon : full replacement.

Update coupons in bulk : only the fields sent.

Update coupon status : all channels at once.

Update coupons status in bulk : online store on; everything off.

Update coupon note : the merchant's internal note.

**Delete**

Delete coupon

Delete coupons in bulk

## Common jobs #

**Create a coupon that customers can use now**

1 .

Create coupon with `status: true`, the channel flags you want set to true, and `date_start` / `date_end`. Keep the numeric `id` from the response.

2 .

View coupon to check `status_code` and `is_active`.

**Change one setting of a coupon**

1 .

View coupon to get the full coupon.

2 .

Update coupon with the full coupon and your change, including dates, `status`, channel flags, `apply_to` / `apply_to_array`, `free_shipping` and `free_cod`.

**Give each customer a unique code**

1 .

Generate coupons in bulk with a `code` prefix.

2 .

After a few seconds, List coupons with `search_term` set to the prefix or the name, and page through the results to collect the codes and IDs.

## Rules that hold across the folder #

**Defaults are off.** A coupon created without `status` is off on the online store, and Mazeed, point of sale and mobile app are off unless sent as true. Without dates it runs from the server's current date (UTC, which can be the day before the date in Riyadh) for one month.

**Update coupon replaces everything.** A field you leave out is reset to its default, not kept: `apply_to` `all` with the product or category list removed, dates reset to today and one month from today, point-of-sale, Mazeed and mobile app flags off. Only `status`, `conditions_criteria`, `discount_strategy` and `progressive_config` keep their stored value. The note is never changed by Update coupon.

**Switching on with Update coupon status turns on every channel.** `true` sets the online store, Mazeed, both point-of-sale flags and the mobile app on; `false` sets them all off (progressive coupons excepted). To control channels separately, use Update coupon.

**The bulk status route behaves differently.** `true` turns on the online store only; `false` turns off every channel. Coupons whose end date is today or earlier are skipped in both directions, with HTTP 200 and a message saying some coupons were expired.

**`max_weight` depends on the request content type.** It is meant in kilograms. A form-encoded body converts it to grams; a JSON body stores the number as sent with the fraction dropped (1.5 becomes 1). The limit is only applied to free-shipping coupons. Bulk update cannot change it.

**Bulk routes return no coupons.** Generate, duplicate (single and bulk) and the bulk updates return a confirmation only. Find the results with List coupons and `search_term`: copies are named `Copy <n> of <name>` with code `<code>-copy-<n>`.

**Copies keep the original's status and channels**, so a copy of an active coupon is live as soon as it exists.

**All-or-nothing on foreign IDs.** Bulk update, bulk status and bulk delete reject the whole request when any ID is not a coupon of this store. Bulk duplicate skips such IDs instead.

**Plan features.** Single creation, bulk generation, bulk update, duplication and deletion are separate plan features; a missing one returns 403.

## FAQ #

I created a coupon but customers can't use it. Why?

I updated only the discount and the coupon changed in other ways. What happened?

How do I switch a coupon on only for the online store?

How do I get the IDs of coupons I generated or duplicated?

What unit is max_weight in?

Why does a bulk delete or bulk status change fail with 403?

Can I deactivate an expired coupon?

Can some coupons not be deleted?

Previous

Overview

Next

Create coupon
