---
# Synced from https://docs.zid.sa/app-subscription-2535268m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-app-subscription
title: "App subscription"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/app-subscription-2535268m0
tags: [from-docs-site, partner-docs]
language: en
---

> App subscription - Zid Docs
# App subscription

Read a store's subscription to your app and the add-ons it bought from you, and bill the store for usage on a usage-based plan. Subscribing a store, changing its plan or cancelling is not available through the API.

## What the resource is #

A **subscription** is a store's subscription to one plan of your app, with a status, start and end dates and, for a usage-based plan, its charges. A store can have several subscription records over time; the newest one is returned.

A **usage-based charge** is an amount in SAR that your app bills the store under a usage-based plan. A charge is pending or overdue until the merchant pays it.

An **add-on purchase** is an add-on of your app that the store bought, with its payments.

## Endpoints by job #

Get subscription details : the store's most recent subscription to your app.

Create or update usage-based charge : bill usage.

List add-on purchases : what the store bought, newest first.

## Subscription status #

`subscription_status` is a code. The values the application writes are `active`, `inactive`, `warning`, `suspend`, `frozen`, `expire`, `renew`, `upgrade`, `cancel` and `refund`. Note `expire`, not `expired`: a subscription that has ended returns `"expire"`.

The newest record is returned whatever its status, so a store whose subscription ended still gets a subscription back. Check `subscription_status` before treating the store as subscribed. When the store has never subscribed to a plan of your app, `subscription` is an empty array `[]`, not an object or null.

## Order of calls: bill usage for the month #

1 .

Get subscription details . Go on only when `subscription_status` is `active` and `is_usage_based` is `1`. The pending and settled charges are in the same response.

2 .

Create or update usage-based charge with the **full** outstanding amount.

An unpaid charge is replaced, not added to

If the store already has an unpaid charge, a new call replaces its amount and description. Send the full outstanding amount each time.

## Rules across the folder #

**The app comes from the token.** Each endpoint returns or changes only your app's data on the store behind the token. Subscriptions and purchases from other apps are never included.

**Scopes.** Reading needs **Subscriptions** (Read); charging needs **Subscriptions** (Read and Write).

**Charge limits, per calendar month.** At most two charges count in a month: every charge still unpaid, however old, plus every charge paid during the current month. An unpaid charge can be replaced once per calendar month. The merchant is emailed when a charge is created or its amount changes.

**Refusals answer 401.** "No usage-based subscription" and both limit refusals return HTTP 401 with a null `message.code`. They are not authentication failures: read `message.description`, and do not refresh the token and retry.

**Personal data.** The subscription response includes the merchant's phone number and email.

**Add-on pagination.** List add-on purchases uses `page` and `per_page` (default 20, at most 100) and returns `total`, `current_page`, `last_page` and `per_page`.

## Behaviour to expect #

An ended subscription to a plan that is not usage-based returns `subscription_status` `"expire"`, `is_usage_based` as the integer `0`, dates in ISO 8601 with microseconds, and no charge fields.

List add-on purchases for a store with no purchases returns an empty list with `per_page` 20.

## FAQ #

How do I check whether a store is currently subscribed to my app?

I charged 50 SAR and then 30 SAR. Why is the bill 30 SAR?

Why does the charge endpoint return 401 with a valid token?

Can I bill in the store's currency?

How do I find add-ons a store bought while my webhook endpoint was down?

Previous

Overview

Next

Create or update usage-based charge
