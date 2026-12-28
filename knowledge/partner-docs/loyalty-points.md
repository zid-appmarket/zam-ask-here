---
# Synced from https://docs.zid.sa/loyalty-points-2535629m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-loyalty-points
title: "Loyalty points"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/loyalty-points-2535629m0
tags: [from-docs-site, partner-docs]
language: en
---

> Loyalty points - Zid Docs
# Loyalty points

How a store's loyalty program works through the API: the program's states, how customers earn points (collection rules), how they spend them (redemption methods), how long points last, and what a customer's balance and history contain. The list of endpoints is in the Loyalty program overview .

## Program states #

State How to recognise it What happens

Not in the plan Get loyalty program status returns `false`; other loyalty endpoints return 403 Nothing can be configured.

Never set up Get loyalty program settings : `is_active` false, `redemption_rules` empty, `expiration_peroid` 360, one placeholder collection rule with `id` `fake-id` All totals are 0. Set points expiration period fails until the program has been activated once.

On Status `true`; settings `is_active` true Customers earn points on purchases and spend them with the active redemption methods.

Off Status `false`; settings `is_active` false Rules, methods, balances and history are kept and come back when the program is switched on again.

Activate or deactivate the loyalty program moves between On and Off. The **first** call for a store, whatever `activate` says, also sets the program up: the expiry period becomes 360 days and a default redemption method (1000 points for a fixed discount of 50) is queued for creation.

## Collection rules: earning points #

A collection rule says `points_rewarded` points for every `amount_to_spend` of the store currency paid. A set-up store has two: one for online orders and one for point-of-sale orders (its `external_id` is `pos`).

Update points collection rule takes one `ruleId` and the new `config.points` / `config.money`, but **applies them to every collection rule of the store**: updating one rule changes both the online and the point-of-sale rule. The store therefore has one earning rate for all channels.

The update does not change whether a rule is on. Switching a collection rule on or off is not available through the API yet.

Rule IDs come from `cashback_rules` in Get loyalty program settings . The `fake-id` placeholder of a store that was never set up is not a real rule.

## Redemption methods: spending points #

A redemption method says `points_to_redeem` points buy a discount: `percentage_discount_settings` (the value is a percentage) or `fixed_rate_settings` (an amount in the store currency).

Action Endpoint Rule

Create Create points redemption method **Active immediately**: customers can use it as soon as it exists. At most 10 methods per store, counting switched-off ones.

Change type, discount or points Update points redemption method All three `config` fields are required every time. The on/off state is kept. The method's `name` is set to the points value.

Switch on or off Update redemption method status Switching off clears `external_id`; switching on gives it a new value. Refer to methods by `id`.

Delete Delete points redemption method Frees a place under the limit of 10. Nothing stops deleting or switching off the last method.

Methods are listed in `redemption_rules` of the settings, sorted by points in the direction of `redemption_sort_direction`. Changing that direction is not available through the API yet.

## Expiry period #

Set points expiration period sets, for the whole store, how many days (1 to 1000) points stay valid after they are added. It needs the program to have been activated at least once and a plan that includes configurable points expiry. Points added by Adjust customer points expire after the period in force when they are added; removed points have no expiry.

## Customer balances and history #

Get customer loyalty summary returns, for one customer in this store:

Field Meaning

`points_balance` (and the same value in `available_poitns`) Points the customer can use now.

`pending_points_balance` Points earned but not yet usable.

`pending_negative_points_balance` Pending deductions.

`used_poitns` Points ever deducted.

`total_positive_points` Points ever added.

`history` Every transaction, newest first, not paginated.

Each history entry has a `direction` (`+` or `-`), a `type` saying what caused it (`reward`, `redemption`, `refund`, `manual`, `expiry`, `cancel`, `migration`, `customer_referral_reward`) and, for most types, a `point_status_code` (`active`, `pending`, `blocked`, `expired`, `failed`, `refunded`, `canceled`). Entries tied to an order carry `order_number` and `order_code`. List customer points history returns the same history without the balances.

## Worked sequence #

1 .

Get loyalty program status : `false`? Check the plan with the merchant before going further.

2 .

Activate or deactivate the loyalty program with `activate: true`.

3 .

Get loyalty program settings : note a collection rule `id` and the default redemption method once it has been created.

4 .

Update points collection rule : for example 1 point per 10 of the store currency, applied to online and point of sale alike.

5 .

Create points redemption method for each reward. If the merchant is not ready to offer one yet, switch it off straight away with Update redemption method status .

6 .

Set points expiration period if 360 days is not wanted.

7 .

Later, read customers with Get customer loyalty summary and the program with Get loyalty program analytics .

## What cannot be changed later #

Separate earning rates for online and point-of-sale orders: one update sets both.

A redemption method's `external_id`: it is replaced every time the method is switched back on.

Through the API: a collection rule's on/off state, the redemption sort direction and the loyalty info page text.

## FAQ #

Can I give point-of-sale orders a different earning rate from online orders?

Is a new redemption method visible to customers straight away?

Why does the store have a redemption method my app did not create?

Why can't I create another redemption method?

Why did a redemption method's external_id change?

What happens to customers' points when the merchant switches the program off?

Which history fields should my code read?

Previous

Overview

Next

Activate or deactivate the loyalty program
