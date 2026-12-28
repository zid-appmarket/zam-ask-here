---
# Synced from https://docs.zid.sa/referral-program-2535279m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-referral-program
title: "Referral program"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/referral-program-2535279m0
tags: [from-docs-site, partner-docs]
language: en
---

> Referral program - Zid Docs
# Referral program

A store can run one customer referral program: customers share a referral code or link, and when a new customer orders with it, the referrer, the new customer or both are rewarded. This page covers the program's lifecycle, how referral codes are issued and revoked, the difference between referrals and referrers, and how to read the referral on an order.

## Program lifecycle #

State How you get there What works

No program Initial state, or after delete Get referral program and Get referral program statistics return 404. Create referral program works.

Inactive Create referral program (always inactive, whatever `is_active` you send), or Update referral program with `is_active: false` Settings can be changed. Issuing codes returns 400 "The referral program is inactive." Delete referral program works.

Active Update referral program with `is_active: true` Codes can be issued and referral orders are rewarded. Delete returns 400 "Deactivate the program before deleting."

**Activation checks.** Activating fails with 400 when a reward is paid in `loyalty_points` and the store's loyalty program is off, or in `wallet_cashback` and customer wallets are off. The referrer reward's type is checked even when that reward is disabled.

**Changes.** Update referral program applies only the keys you send, but a reward or discount block you send replaces the stored block entirely. Changes apply to orders confirmed from then on; Get order referral shows the settings that applied to each order. Do not send `null` for a field you want to keep: omit it.

**Delete.** Deleting needs an inactive program. After deletion a new program can be created. Customers' code records are still listed by List referrers (status `revoked`) after the program is deleted.

## Program settings at a glance #

Setting Meaning

`referrer_reward` Reward for the customer who shared the code: loyalty points or wallet cashback, fixed or percentage. Must be sent on create (send `{"enabled": false}` to turn it off).

`referee_reward` Reward for the new customer, same types.

`referee_discount` Discount for the new customer on the referred order.

`min_order_value`, `first_order_only` Which orders qualify.

`cooling_period_days`, `release_policy`, `reward_expiry_days` When rewards are released and how long they last.

`code_redemption_methods` `link`, `promotional_code`, or both. At least one.

`code_prefix` Prefix of generated codes.

On create, at least one of the three reward or discount blocks must be enabled. Update does not repeat that check.

## Referral codes #

Each customer has at most one active code in the store. A code is created in one of three ways, shown in the code's `meta.code_generation_method`:

Method Created by

`manual_merchant` Create customer referral code (this API, or the merchant)

`auto_order_completed` Zid, automatically, from the customer's completed order

`auto_storefront_access` Zid, automatically, from the storefront

Create customer referral code returns the customer's active code if there is one (still 201) and creates one otherwise. It needs an active program and a customer of the store. A new code triggers an email notification request to the customer.

Revoke customer referral code removes the active code. After that, Zid does not create a code for the customer automatically; only Create customer referral code can issue one, and it is a **new, different** code.

Get customer referral code returns the active code with its link and lifetime totals, or 404 when there is none.

## Referrals and referrers #

List referrers List referrals

One row per Customer who has, or had, a code (their most recent code) Order placed with a referral code

Includes Revoked codes, with `status: revoked` Rejected and voided orders, with the reason for a rejection

Useful for Leaderboards, totals per referrer Following each referred order and its rewards

Filters Ordering by date, successful referrals, revenue or rewards `referrer_customer_id`, `state`; ordering by date or state

A referral order's status is `pending` (being evaluated or in the cooling period), `released`, `rewarded`, `rejected` or `voided`.

For one customer, Get customer referral profile combines both sides: their own code and totals, how many people they invited and how many joined, what they earned, and who referred them. For the store, Get referral program statistics gives all-time totals.

## Order referral #

Get order referral takes the numeric order ID and returns who referred the customer, the code used, the reward on each side, the status and a snapshot of the program settings at confirmation. It returns 404 when the order was not placed with a referral code.

## Worked sequence #

1 .

Create referral program with the rewards and redemption methods.

2 .

If a reward uses wallet cashback, make sure wallets are on ( Get customer wallet settings ).

3 .

Update referral program with `is_active: true`.

4 .

Create customer referral code for the customers you want to invite, and share the returned `link_url` or `code`.

5 .

Follow results with List referrals and Get referral program statistics .

6 .

To end the program: update with `is_active: false`, then Delete referral program if you no longer need it.

## What cannot be changed later #

A revoked code cannot be restored; a new code is always different.

A program's past orders keep the settings that applied when they were confirmed.

## FAQ #

I created the program with is_active: true. Why is it inactive?

Why does activating the program return 400?

Why can't I delete the program?

Is it safe to call Create customer referral code more than once?

I revoked a code by mistake. Can I get it back?

Why does Update referral program let me disable every reward?

Why are totals "0" right after creating a code and "0.0000" later?

Previous

Overview

Next

Create customer referral code
