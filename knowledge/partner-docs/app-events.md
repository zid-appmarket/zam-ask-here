---
# Synced from https://docs.zid.sa/app-events-2566285m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-app-events
title: "App events"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/app-events-2566285m0
tags: [from-docs-site, partner-docs]
language: en
---

> App events - Zid Docs
# App events

App events tell your app what happens to it on a merchant's store: authorized, installed, uninstalled, rated, a subscription started, renewed or ended, a usage-based charge paid, an add-on bought. This page lists every app event, when it is sent and what it carries. To use them to keep your billing records right, see Track subscriptions .

**For OAuth apps.** Store events (orders, products, customers and others) are a separate system, subscribed per store through the Merchant API: see Webhooks . Shipping apps pick their events on the **Webhooks** step of the shipping app, from a different list: see Shipping and fulfillment apps .

## Subscribe #

1 .

In the Partner Dashboard (https://partners.zid.sa), open your app from **Apps** → **All Apps** and go to its **Webhooks** tab.

2 .

Click **Add webhook group**, enter your endpoint and pick the events to send to it.

3 .

Add a secret header of your own (for example `X-My-App-Secret`) and check it on every delivery (see Delivery below).

Subscribe to each event you need: subscribing to one does not subscribe you to the others, and an event you did not pick is simply not sent. One subscription covers every store that installs your app; each delivery is about one store.

Your endpoint must be an `https://` URL reachable from the internet. Zid connects to it when you save, so it must already answer over TLS 1.2 or later.

## Delivery #

App events are delivered differently from store events:

App events

Request `POST` to your endpoint, with the event's JSON as the body (no wrapper) and `Content-Type: application/json`

Headers `Accept: application/json` and the headers you added to the webhook group

Signature None. App events carry no `Authorization` or `X-Signature` header (store events have them only when created with credentials): check your own secret header

Success Any `2xx` answer within 30 seconds

Retries 5 attempts in total: again after about 1, 5, 15 and 60 minutes, when your endpoint does not answer, times out, or answers `429` or `5xx`

Not retried Any other `4xx` answer: the delivery is dropped

Deliveries are queued, so events can arrive a little late, more than once, or out of order. Answer first, then process, and make your handler safe to run twice with the same payload.

## All app events #

### Installation and app #

Event Sent when

`app.market.application.authorized` The merchant reaches your app's consent screen, **before** they approve. It can arrive several times, and also when the merchant then cancels: do not treat it as consent

`app.market.application.install` The merchant installs your app. **Also sent again each time your app gets a token from Zid, refreshes included**: treat a repeated `install` for a store you already have as a no-op

`app.market.application.uninstall` The merchant uninstalls your app, or the app is removed because the subscription expired. **Not sent** when the app is removed because a subscription payment was refunded: you get `refunded` instead

`app.market.application.rated` The merchant rates or reviews your app. The payload does not include the rating or the review

`app.market.private.plan.request` The merchant requests a private plan. The payload does not include the request's details

### Subscription #

Event Sent when

`app.market.subscription.active` A subscription starts: a plan bought, a free plan or a trial activated

`app.market.subscription.renew` **After** a subscription renewed or was extended. Also: a free public plan renewed automatically (up to 3 days before its end), a paused plan resumed after an offer, a usage-based charge paid

`app.market.subscription.upgrade` The merchant moved to another plan, including to a plan with an offer, even a cheaper one

`app.market.subscription.warning` Recurring plan: within 3 days before the subscription ends. Usage-based plan: 30 days after a charge is left unpaid

`app.market.subscription.suspended` Recurring plan: 1 day after the subscription ended. Not used for usage-based plans

`app.market.subscription.expired` Recurring plan: 5 days after the subscription ended. Usage-based plan: 30 days after a charge became overdue. The app is then uninstalled and you receive `uninstall`

`app.market.subscription.refunded` A subscription payment is refunded. The app is removed from the store without an `uninstall` event

`app.market.subscription.usage_based.payment_success` A usage-based charge is paid. Followed by `renew`, which carries the amount

`app.market.subscription.usage_based.payment_failure` A usage-based charge payment fails

Nothing is sent before a subscription renews: `warning` is your advance notice that one is ending. Free public plans renew on their own instead of getting `warning`, `suspended` and `expired`.

### Add-ons #

Event Sent when

`app.market.addon.purchased` A one-time add-on is bought, or the first month of a monthly add-on is paid. One event per purchase

`app.market.addon.renewed` A monthly add-on renews, automatically or by the merchant paying

`app.market.addon.payment_failed` An automatic monthly renewal payment fails. The add-on stays active for a 5-day grace period while the payment is retried; you can get this event up to three times

`app.market.addon.cancelled` A monthly add-on is cancelled by the merchant, or because the merchant uninstalled your app or your app's subscription expired. One-time add-ons are never cancelled

`app.market.addon.expired` A cancelled monthly add-on reaches the end of its paid period, or an unpaid one passes the grace period

`app.market.addon.refunded` An add-on payment is refunded

While your app's subscription is suspended, monthly add-ons do not renew and no add-on event is sent; renewals start again when the subscription does. An add-on still unrenewed 5 days after its `period_end` expires.

Each add-on event goes only to the app that sold the add-on.

## Plan offers #

When a merchant moves to a plan that has an offer, their current plan is paused, not cancelled, and resumes when the offer ends. How offers work is in Changing a plan ; the events are:

What happens Event Details

Merchant switches to an offer plan `upgrade` Even when the offer plan is cheaper. `plan_name` is the offer plan, `old_plan_name` the paused plan, `end_date` the offer's end

The offer ends and the paused plan resumes `renew` Within about 5 minutes. `amount_paid` is `0`, `plan_name` is the **resumed** (often cheaper) plan, `old_plan_name` the offer plan, `end_date` includes the paused days that were left

Merchant buys the same plan again or extends it `renew`

The offer is refunded `refunded` The app is removed without an `uninstall` event, and the paused plan does not resume

The partner's offer ends or is deleted None Existing subscriptions keep their dates

An ending offer with a paused plan behind it gets no `warning`, `suspended` or `expired`: the paused plan resumes instead.

## Payload: installation, app and subscription events #

All the installation, app and subscription events except the two usage-based payment events share one flat shape. Every key is always present.

```
` {
"app_id" : 1292 ,
"store_id" : 507530 ,
"store_uuid" : "d78468cd-4b44-4fee-a00d-76561f35787c" ,
"store_url" : "https://example.zid.store/" ,
"plan_name" : "Growth" ,
"plan_id" : 904 ,
"plan_type" : "Paid" ,
"status" : "active" ,
"start_date" : "2026-02-21T08:05:29.000000Z" ,
"end_date" : "2026-03-22T08:05:29.000000Z" ,
"amount_paid" : 79.01 ,
"old_plan_name" : null ,
"merchant_email" : "merchant@example.com" ,
"merchant_phone_no" : "966500000000" ,
"event_name" : "app.market.subscription.active" ,
"payment_date" : "2026-02-21T08:05:29.000000Z"
} `
```

Key Type Meaning

`event_name` string The event. **Branch on this**, not on `status`

`app_id` integer Your app

`store_id` integer The store's numeric ID

`store_uuid` string The store's UUID. Keep both IDs: the Subscription Details endpoint returns `store_id` only

`store_url` string or null The storefront URL

`plan_id` integer or null The plan. Key entitlements on this

`plan_name` string or null The plan's name, often in Arabic whatever your app's language. `null` when the store has no subscription

`plan_type` string `Paid`, `Free`, `Free Trial`, `Usage Based`, or `Free (Without Plan)` when there is no plan. `Free Trial` stays after the trial converts to paid

`status` string See below

`start_date`, `end_date` string or null ISO 8601 in UTC. `end_date` is always `null` on a usage-based plan

`amount_paid` number See below

`old_plan_name` string or null The previous plan, on `active`, `renew` and `upgrade` when there is one; otherwise `null`

`merchant_email`, `merchant_phone_no` string or null The merchant's contact details

`payment_date` string or null When a usage-based charge was paid; otherwise the subscription's start. Usually ISO 8601, but it can arrive as `YYYY-MM-DD HH:MM:SS`: accept both

**`amount_paid`** includes VAT and has no currency key. It is `0` on every event except `active`, `renew` and `upgrade` (and also `0` on those when nothing was paid: a free plan, a resumed plan, a payment not yet collected). On `upgrade` it includes the credit from the old plan, so it is not the amount charged. For exact charges, use the Subscription Details endpoint.

**`status`** is not a dependable way to tell events apart. It can be `inactive`, `active`, `warning`, `suspend`, `expire`, `renew`, `upgrade`, `cancel` or `refund` (note the short forms). On `authorized`, `install`, `uninstall`, `rated` and `private.plan.request` it is the store's current subscription status, or, when the store has none, the last part of the event name (`authorized`, `install`, `uninstall`, `rated`, `request`). A new subscription's `active` event often carries `inactive`: the status of the subscription it replaced.

## Payload: usage-based payment events #

`usage_based.payment_success` and `usage_based.payment_failure` use a different, wrapped shape:

```
` {
"action" : "usage_based_subscription_payment_success" ,
"envelope" : {
"store_id" : 12345 ,
"app" : { "app_id" : 67 , "app_name" : "My App" } ,
"subscription" : { "plan" : "Professional" , "plan_price" : 99.0 }
}
} `
```

Key Type Meaning

`action` string `usage_based_subscription_payment_success` or `usage_based_subscription_payment_failure`

`envelope.store_id` integer The store

`envelope.app.app_id`, `envelope.app.app_name` integer, string Your app

`envelope.subscription.plan` string The plan's name

`envelope.subscription.plan_price` number The plan's own price, **not** the amount charged

There is no `event_name`, no `store_uuid`, no charge ID and no amount. After a success, the `renew` event that follows carries the amount in `amount_paid`. After a failure, call the Subscription Details endpoint to see which charge failed.

## Payload: add-on events #

All six add-on events share one shape: the purchase as it is now, with the payment when there is one.

```
` {
"event_name" : "app.market.addon.purchased" ,
"addon_purchase_id" : "a2e2b610-fb3b-4fd1-8ae3-cfa9555b4e69" ,
"addon_id" : "a2e2b610-4637-4f98-a251-cb858c040d6b" ,
"app_id" : 6760 ,
"store_id" : 20863 ,
"store_uuid" : "ccec9997-4938-3b70-9043-7207fb2f9dd9" ,
"name" : { "ar" : "رسائل واتساب إضافية" , "en" : "Extra WhatsApp messages" } ,
"type" : "monthly" ,
"is_targeted" : false ,
"unit" : { "ar" : "رسالة" , "en" : "messages" } ,
"quantity" : 500 ,
"status" : "active" ,
"period_start" : "2026-10-02T13:00:08+00:00" ,
"period_end" : "2026-11-02T13:00:08+00:00" ,
"cancelled_at" : null ,
"expired_at" : null ,
"refunded_at" : null ,
"created_at" : "2026-10-02T13:00:08+00:00" ,
"payment" : {
"purchase_id" : "14c67bf2-ad4f-4e5b-980c-f942492fb7e3" ,
"kind" : "initial" ,
"amount_paid" : "22.98" ,
"currency" : "SAR" ,
"period_start" : "2026-10-02T13:00:08+00:00" ,
"period_end" : "2026-11-02T13:00:08+00:00" ,
"paid_at" : "2026-10-02T13:00:08+00:00" ,
"refunded_at" : null
}
} `
```

Key Type Meaning

`event_name` string The event

`addon_purchase_id` string (UUID) The purchase. Stays the same across monthly renewals

`addon_id` string (UUID) The add-on

`app_id`, `store_id`, `store_uuid` integer, integer, string Your app and the store

`name`, `unit` object `{ar, en}` The add-on's name and unit. `unit` can be `null`

`type` string `one_time` or `monthly`

`is_targeted` boolean Whether the add-on was offered to specific merchants only

`quantity` integer or null Quantity bought

`status` string `active`, `cancelled`, `expired` or `refunded`

`period_start`, `period_end` string or null The monthly billing period

`cancelled_at`, `expired_at`, `refunded_at`, `created_at` string or null ISO 8601 with offset

`payment` object or null The payment, on `purchased`, `renewed` and `refunded`; `null` on `cancelled`, `expired` and `payment_failed`

`payment.purchase_id` string (UUID) The payment. Use it to skip a payment you already processed

`payment.kind` string `initial` or `renewal`

`payment.amount_paid`, `payment.currency` string, string Amount paid, including VAT, as a decimal string (`"22.98"`)

`payment.period_start`, `payment.period_end`, `payment.paid_at`, `payment.refunded_at` string or null The paid period and dates

`next_attempt_at` string or null **Only on `payment_failed`**: when the payment is retried next; `null` when no retry is left. On the other add-on events the key is absent

## Test with a development store #

1 .

Install your app on one of your development stores .

2 .

Do what triggers the event: install, activate a plan, buy an add-on, uninstall.

3 .

Check your endpoint received it and answered `2xx`.

## FAQ #

### Why did I receive `install` for a store that already has my app? #

`install` is sent again each time your app gets a token for the store, refreshes included. Look the store up by `store_uuid` and do nothing when it is already installed.

### Can events arrive after a store uninstalled my app? #

Yes, for example the end of a subscription or an add-on. Check your own record of the store before acting.

### How do I know the request came from Zid? #

Add a secret header to the webhook group in the Partner Dashboard and reject any request without it. App events carry no signature.

### Which events does a paid app need? #

At least `uninstall` and `expired`, plus `active`, `renew` and `upgrade` to grant the right plan. See Track subscriptions .

Previous

Overview

Next

Overview
