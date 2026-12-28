---
# Synced from https://docs.zid.sa/loyalty-program-2535292m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-loyalty-program
title: "Loyalty program"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/loyalty-program-2535292m0
tags: [from-docs-site, partner-docs]
language: en
---

> Loyalty program - Zid Docs
# Loyalty program

The store's loyalty points program: switching it on, how customers earn points (collection rules), how they spend them (redemption methods), how long points last, program totals, and each customer's balance and history. How the parts fit together is explained in Loyalty points . Customer wallets and cashback are in the Customers section.

## What the resource is #

One **program** per store, switched on or off. The first activation sets it up.

**Collection rules** say how many points a customer earns per amount spent. A store has an online rule and a point-of-sale rule.

**Redemption methods** say how many points buy which discount (percentage or fixed amount). Up to 10 per store.

A **points expiry period**, in days, for the whole store.

Per customer: a **balance** (available, pending, used) and a **points history**.

## Endpoints by sub-folder #

### Program #

**Status and setup**

Get loyalty program status : a cheap on/off check.

Activate or deactivate the loyalty program

Get loyalty program settings : rules, methods, expiry, trial flags.

Get loyalty program info page : the merchant's explanation text for customers.

Set points expiration period

**Totals**

Get loyalty program analytics : totals with a date range.

Get loyalty program details : settings plus all-time totals; deprecated.

### Points rules #

**Earning points**

Update points collection rule

**Spending points**

Create points redemption method

Update points redemption method

Update redemption method status

Delete points redemption method

### Customer points #

Get customer loyalty summary : balances plus full history.

List customer points history : history only.

Adjust customer points : manual add or remove.

## Common jobs #

**Set up the program for a store**

1 .

Get loyalty program status . `false` means the plan lacks the program or the merchant has not switched it on.

2 .

Activate or deactivate the loyalty program with `activate: true`. On the first call the expiry period is set to 360 days and a default redemption method is queued.

3 .

Get loyalty program settings to read the collection rule IDs and the redemption methods.

4 .

Update points collection rule and the redemption method endpoints to set the rates.

**Show a customer's points**

1 .

Take the customer ID from List customers .

2 .

Get customer loyalty summary for balances and history, or List customer points history for history only.

## Rules that hold across the folder #

**Scopes.** Reads need **Loyalty** (Read); writes need **Loyalty** (Read and Write).

**Plan.** Every endpoint except the status check and the info page returns 403 when the store's plan lacks the loyalty program. Redemption methods and the configurable expiry period are separate plan features.

**Some reads create records.** The first read of the settings or details inserts the store's default collection rules, and the customer summary creates a loyalty record for a customer who has none. Nothing visible changes for the merchant.

**IDs.** Collection rules and redemption methods have UUIDs, sent in the body (`ruleId`, `redemptionRuleUuid`). Delete and update of redemption methods are `POST` routes with the ID in the body.

**Field names are misspelled in the API** and must be used as returned: `expiration_peroid`, `available_poitns`, `used_poitns`, `total_redemed_points`, `total_customers_with_redemed_points`.

**Not available through the API yet:** editing the info page text, changing the sort order of redemption methods, and switching a collection rule on or off.

## FAQ #

How do I know whether a store can use the loyalty program at all?

Should I use the details endpoint or settings plus analytics?

Why do analytics not change right after an order?

What should I watch for when adjusting a customer's points?

Can I page or filter a customer's points history?

Can I change the text of the loyalty info page or the order of redemption methods?

Previous

View bundle offer

Next

Loyalty points
