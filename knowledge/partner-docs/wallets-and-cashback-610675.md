---
# Synced from https://docs.zid.sa/wallets-and-cashback-2535282m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-wallets-and-cashback-610675
title: "Wallets and cashback"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/wallets-and-cashback-2535282m0
tags: [from-docs-site, partner-docs]
language: en
---

> Wallets and cashback - Zid Docs
# Wallets and cashback

How the customer wallet program fits together: the store-wide switch, what the balance fields mean, how cashback rules earn credit and when they clash, how to credit and debit wallets safely, and how fresh the analytics are. Endpoint details are on the pages linked from the Customer wallets overview .

## The store switch #

Setting Cashback rules Manual credit and debit

On (also the value for a store that never changed it) Can be created and updated; active rules earn cashback. Allowed.

Off Every active rule is deactivated when you switch off, and code-rule coupons are disabled. Rules cannot be created or updated, but can be deleted. Credit still works.

Switching back on does **not** reactivate rules: update each rule with `is_active: true`.

If the store has no cashback rule at all, Create cashback rule switches wallets on. If the store already has rules and wallets are off, creating one fails with 400.

Read the switch with Get customer wallet settings . Apps cannot change it through the API.

## Balance and cashback #

Get customer wallet balance returns:

Field Meaning

`balance` Available to spend now. The most you can debit.

`held_balance` On hold.

`total_balance` `balance` plus `held_balance`.

`pending_cashback` Cashback earned on orders but not yet credited to the wallet. Not part of the three balances.

Each earned cashback is a record in List customer cashbacks with a status: `pending` (earned, not yet credited), `credited` or `cancelled`. Once credited it appears as a wallet transaction.

List customer wallet transactions shows credits, debits, cashback, checkout redemptions and refunds, each with `type` `CREDIT` or `DEBIT` and a status. Voided transactions are never returned. A credit can carry an `expires_at`; List customer wallets shows each customer's next expiry and can filter on it.

## Cashback rules #

`automatic` rule `code` rule

Who earns Every qualifying order Only orders that use one of the rule's codes (up to 20)

Behind the scenes — A coupon is created per code; a code already used by another offer or coupon is refused

Overlap check Yes, when the rule is active Never

Can switch to the other method later No No

Every rule pays either a fixed `cashback_amount` or a `cashback_percentage` (optionally capped by `max_cashback_amount`), never both. It can be limited by minimum order amount, sales channels (`catalog`, `pos`, `mobile_app`), a start and end date, and `apply_to`: all products, listed products, all except listed products, listed categories, or all except listed categories.

**Overlap.** Two active automatic rules whose dates and sales channels overlap cannot both be store-wide, share a product, or share a category. Such a rule is refused on create, update or activation.

Rules created with `is_active: false` are not checked until they are activated.

**Updating.** Update cashback rule is a `PUT` that changes only the fields you send. Setting `cashback_amount` clears the percentage and cap; setting `cashback_percentage` clears the amount. Send `apply_to` and `apply_to_array` together to change the products or categories.

## Crediting and debiting #

Credit Debit

One customer Credit customer wallet Debit customer wallet

Up to 100 customers, same amount Bulk credit customer wallets Bulk debit customer wallets

Limit More than 0, at most the equivalent of 50,000 SAR per customer per request More than 0, at most the available `balance`

Wallet missing Created on the first credit Cannot be debited

Customer notified May get an email No

Refused for everyone Invalid body, over the limit, or wallets under maintenance during a store currency change Invalid body, or wallets under maintenance

**Two route families.** Credit, debit, balance, transactions and cashbacks each have a newer path (`/v1/customer-wallets/customers/{pk}/credit/`) and an older one with `/wallet/` in it (`/v1/customer-wallets/customers/{pk}/wallet/credit/`). Both run the same code. Use the newer path; the older one is not documented and is due to be removed.

**Single or bulk.** The single routes answer for one customer with an error status when it fails. The bulk routes process each customer independently, always answer 200, and list each customer under `succeeded` or `failed`: read `failed_count` every time. A debit the wallet cannot cover is reported per customer in bulk; the single debit has no dedicated error for it, so check the balance first.

**No idempotency.** No route accepts an idempotency key, and each request gets a new transaction number (`CR-…` for credits, `DB-…` for debits). After a timeout or a 5xx, look for the transaction in List customer wallet transactions before sending again. Every manual change is recorded in the merchant's activity log with the app that made it.

## Analytics and caching #

Endpoint What Freshness

Get wallet analytics Store-wide totals since the program started: balance held by customers, cashback credited, wallet amount spent, return on cashback Cached up to 5 minutes

Get wallet analytics by rule Per-rule totals for the IDs in `rule_ids`, in the order sent Cached up to 5 minutes per rule

Neither has a date filter. Because of the cache, a rule deleted in the last 5 minutes can still be returned by the per-rule endpoint, and a fresh credit may not show in the totals yet.

## Worked sequence #

1 .

Get customer wallet settings ; switch on if needed.

2 .

Create cashback rule . Keep the rule `id`.

3 .

After orders come in, read List customer cashbacks per customer and Get wallet analytics by rule with `rule_ids` set to the rule's ID.

4 .

To end the promotion, update the rule with `is_active: false` or delete it .

## What cannot be changed later #

A rule's `application_method` (`automatic` or `code`).

A transaction: there is no route to reverse or void one. Correct a mistaken credit with a debit of the same amount, and the other way round.

## FAQ #

I switched wallets off and on again. Why is no cashback being earned?

Why did creating a cashback rule switch customer wallets on?

Why did cashback_amount come back as "1" on create and "1.00" afterwards?

Can I credit a wallet while customer wallets are switched off?

Why do wallet endpoints return 403 on a store that has wallets in its plan?

My per-rule analytics still show a rule I deleted. Is the delete broken?

Previous

Overview

Next

Bulk credit customer wallets
