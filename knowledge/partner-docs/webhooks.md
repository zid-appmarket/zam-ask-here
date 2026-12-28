---
# Synced from https://docs.zid.sa/webhooks-2566195m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-webhooks
title: "Webhooks"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/webhooks-2566195m0
tags: [from-docs-site, partner-docs]
language: en
---

> Webhooks - Zid Docs
# Webhooks

Webhooks let Zid tell your app when something changes in a store: a new order, a status change, a product update, a new customer. You subscribe per store through the Merchant API, and Zid sends an HTTPS request to your endpoint each time the event happens. Events about your app itself (installs, subscriptions, add-ons) are subscribed in the Partner Dashboard instead; see Store events and app events below, and the full list in App events .

## Choose where to start #

Task Start here The one thing to know

See which events exist and what each one sends Events Order webhooks carry the full order, as View order returns it.

Subscribe a store to an event, list or delete subscriptions Manage webhooks Your `target_url` is checked live when you subscribe, so it must already answer.

Build the endpoint that receives deliveries Receive webhooks Answer `200`, `201`, `202` or `204` within 10 seconds; anything else is a failed delivery.

Find out why deliveries stopped Manage webhooks After 30 failed deliveries within an hour a webhook is `broken` and gets nothing until you recover it.

## The usual order of calls #

1 .

The merchant installs your app and you receive the store's tokens.

2 .

Create webhook for each event you need, with your HTTPS `target_url`, an `original_id` of your choice and, to have deliveries signed, a `username` and `password`. Add `conditions` to receive only some orders.

3 .

Receive deliveries: verify the signature, record the event, answer `200`, then process. See Receive webhooks .

4 .

Check health now and then with Get webhook health summary , and recover broken webhooks once your endpoint works again.

5 .

When the merchant uninstalls your app, Zid deletes the webhooks your app created on that store and revokes your tokens. You have nothing to clean up on Zid's side: delete the store's data on your side.

## Store events and app events #

Store events App events

**What they tell you** Something changed in the store: orders, products, stock, locations, categories, customers, abandoned carts, failed payments Something changed about your app on a store: installed, uninstalled, authorized, rated, a subscription or add-on changed

**Where you subscribe** This section: Create webhook , once per store Your app's **Webhooks** tab in the Partner Dashboard, once for the app

**Reference** Events App events in the Apps tab

## Credentials and scopes #

Create webhook and Delete webhook need **Webhooks** (Read and Write). The other calls in Manage webhooks accept **Webhooks** (Read) or **Webhooks** (Read and Write). A webhook belongs to the app that created it: other apps on the same store cannot see or delete it.

## FAQ #

Can I subscribe once for every store that installs my app?

Can I receive only some orders?

Does Zid resend events my endpoint missed?

Next

Receive webhooks
