---
# Synced from https://docs.zid.sa/track-subscriptions-2566284m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-track-subscriptions
title: "Track subscriptions"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/track-subscriptions-2566284m0
tags: [from-docs-site, partner-docs]
language: en
---

> Track subscriptions - Zid Docs
# Track subscriptions

Keep your own record of each merchant's subscription right: who may use your app, on which plan, until when, and what they owe. This page explains how. Each event's timing and payload is in App events .

**This page applies to OAuth apps published in Zid App Market.** Shipping apps get no subscription events, and private apps are not sold through the market, so they have no subscriptions.

## Two ways to know a subscription #

Most apps need both.

App events (push) Subscription Details endpoint (pull)

Tells you That something changed , as it happens What is true right now

Setup Subscribe once per app on its **Webhooks** tab in the Partner Dashboard (https://partners.zid.sa) Request the `third_subscription_read` scope

Covers All your merchants, through one endpoint One merchant per call

Usage-based charge details Not included The 10 most recent charges: id, amount, status, overdue date, plus pending and settled totals

After a merchant uninstalls You still receive `app.market.application.uninstall` **Stops working**: the merchant's token is revoked

### Why events alone are not enough #

**They are a signal, not the record.** A delivery can fail while your endpoint is down. Before you grant or remove access, confirm the current state with the endpoint.

**Usage-based charge details live only in the endpoint.** The usage-based payment events carry no charge id and no amount paid.

### Why the endpoint alone is not enough #

**You cannot detect an uninstall by polling.** Uninstalling deletes the merchant's `X-Manager-Token` and revokes your access and refresh tokens for that store, so your next call fails, the same way a network problem or an expired token does. The `uninstall` event is the only reliable signal.

**Polling does not scale.** One merchant per call, against your rate limit.

**Polling misses the moment.** To act when a subscription activates or expires, you would have to poll often and compare with your own copy.

### The pattern #

1 .

Subscribe to the events you act on. At minimum `app.market.application.uninstall` and `app.market.subscription.expired`: they are how you learn to stop serving a merchant.

2 .

Treat each event as a prompt: call the Subscription Details endpoint and refresh your record from its answer.

3 .

Branch on `event_name`, never on `status`.

4 .

Answer the delivery first, then do the work, and make the handler safe to run twice with the same payload.

## Lifecycle at a glance #

What happened Event you receive What to do

Merchant granted your app its permissions `app.market.application.authorized` Nothing to grant yet; the app is not installed

App installed `app.market.application.install` Create the merchant's record

A plan was activated, a trial started or a payment went through `app.market.subscription.active` Grant access for the plan in `plan_name` until `end_date`

Renewal or extension completed `app.market.subscription.renew` Extend access to the new `end_date`. The plan can be a **cheaper** one: see Plan offers below

Merchant moved to another plan `app.market.subscription.upgrade` Switch entitlements to `plan_name`

Subscription about to end, ended, or gone `warning`, `suspended`, `expired` Remind, restrict, then stop serving. Timings in App events

Payment refunded `app.market.subscription.refunded` Re-check access with the endpoint

App uninstalled `app.market.application.uninstall` Stop serving the merchant and drop their tokens

`renew` always arrives **after** the renewal. Nothing is sent before a subscription renews; `warning` is your advance notice that one is ending.

## Plan offers #

When a merchant moves to a plan that has an offer, their current plan is paused (`frozen`), not cancelled, and comes back when the offer ends. You receive `upgrade` when they switch, even to a cheaper offer plan, and later `renew` carrying the **older** plan when it resumes. Your app must accept a `renew` that moves a merchant down a tier. How offers work, and every event they send, is in Changing a plan and App events .

## Free trials #

`plan_type: "Free Trial"` tells you the subscription **has** a trial, not that the trial is still running: the value stays after the trial converts to paid, and neither the events nor the endpoint give the trial end date. You set the trial length on the plan, so add it to `start_date`.

## Usage-based charges #

**Paid:** you receive `app.market.subscription.usage_based.payment_success` and `app.market.subscription.renew`. The amount and date are in the `renew` event (`amount_paid`, `payment_date`) and in the endpoint.

**Failed:** you receive only `app.market.subscription.usage_based.payment_failure`, which does not say which charge failed or for how much. Call the endpoint.

`end_date` is always `null` on a usage-based plan.

## Add-ons #

Add-on events (`app.market.addon.*`) carry the purchase itself, so you can act on them directly:

Event What to do

`purchased` Grant the add-on

`renewed` Extend access to the new `period_end`

`payment_failed` Keep access during the grace period while Zid retries the payment

`cancelled` Stop expecting renewals; keep access until the paid `period_end`

`expired` Remove access

`refunded` Re-check access for the refunded period (below)

Refunded payment What to do

One-time add-on Remove the entitlement

The current monthly period Remove access now

A period already completed Leave current access as it is

A future prepaid period Adjust access to the new `period_end`

Key each purchase on `addon_purchase_id` (it stays the same across monthly renewals) and each payment on `payment.purchase_id`. Events can arrive more than once or out of order: store the latest status and period, skip what you already processed, and reconcile with the Add-on Purchases API when you think you missed one.

## The Subscription Details endpoint #

**GET** `https://api.zid.sa/v1/market/app/subscription`, scope `third_subscription_read`. Send `Authorization: Bearer {your partner token}`, the merchant's `X-Manager-Token`, and optionally `Accept-Language` (`ar` or `en`, the language of `plan_name`). There are no parameters: your token identifies the app and the manager token the store.

```
` {
"status" : "object" ,
"subscription" : {
"app_id" : 2376 ,
"store_id" : 26520 ,
"store_url" : "https://example.zid.store/" ,
"plan_name" : "Pay as you go" ,
"subscription_status" : "active" ,
"start_date" : "2025-02-04T15:55:07.000000Z" ,
"end_date" : null ,
"merchant_phone_no" : "+9665XXXXXXX" ,
"merchant_email" : "merchant@example.com" ,
"is_usage_based" : 1 ,
"pending_charges" : 345.00 ,
"settled_charges" : 1200.00 ,
"charges" : [
{
"id" : "9eaac8b0-3530-4bdb-b2fb-34b4efe22179" ,
"subscription_id" : 333 ,
"amount" : 345.00 ,
"amount_details" : { "amount" : 34500 , "currency" : "SAR" , "formatted" : "ر.س‎ 345.00" } ,
"status" : "pending" ,
"overdue_at" : null ,
"created_at" : "2025-04-13T16:58:06.000000Z"
}
]
} ,
"message" : { "type" : "object" , "code" : null , "name" : null , "description" : "Store subscription details of the provided token" }
} `
```

Field Notes

`subscription_status` `inactive`, `active`, `warning`, `suspend`, `frozen`, `expire`, `renew`, `upgrade`, `cancel` or `refund`

`end_date` Always `null` for usage-based plans

`is_usage_based` `1` for a usage-based plan, `0` otherwise

`pending_charges`, `settled_charges`, `charges` **Usage-based plans only**; absent otherwise. Amounts in SAR

`charges[].id` The charge id the events do not give you

`charges[].amount` In **SAR** (`345.00`)

`charges[].amount_details.amount` The same amount in **halalas** (`34500`). `amount_details` is empty when the amount is zero

`charges[].status` `pending`, `paid`, `overdue` or `defaulted`

Things to know:

**It returns the most recent subscription, which may not be active.** Check `subscription_status`.

**`subscription` is an empty array (`[]`) until the merchant activates a plan.** Installing is not enough: a free plan, a trial or a payment creates the subscription. An app with no plans always gets `[]`.

**It returns less than the events.** No `plan_id`, no `plan_type`, no `store_uuid`: store `store_id` as well as `store_uuid` so you can match the two.

**It stops working once the merchant uninstalls.**

Errors: `401` when the credentials are missing, invalid or expired.

The full specification is in Subscription Details .

## FAQ #

### Which events must a paid app subscribe to? #

At least `uninstall` and `expired`, so you stop serving merchants who no longer pay. Most paid apps also need `active`, `renew` and `upgrade` to grant the right plan.

### I got `renew` with a cheaper plan. Is that a downgrade? #

No. A paused plan resumed after an offer ended. Switch the merchant to `plan_name` from the event. See Changing a plan .

### Why is `amount_paid` zero on `install`? #

Only `active`, `renew` and `upgrade` carry an amount, and only when something was paid. Read exact charges from the endpoint.

Previous

Changing a plan

Next

Overview
