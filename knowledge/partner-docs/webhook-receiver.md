---
# Synced from https://docs.zid.sa/webhook-receiver-2537244m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-webhook-receiver
title: "Webhook receiver"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/webhook-receiver-2537244m0
tags: [from-docs-site, partner-docs]
language: en
---

> Webhook receiver - Zid Docs
# Webhook receiver

How to receive Zid webhooks safely in an ERP integration: what each delivery carries, how to verify it, what counts as acknowledged, how retries work, and why idempotency is yours end to end. Which events exist and what each sends is in Webhook events ; managing subscriptions is in Manage webhooks .

**In short:** verify the signature over the raw body bytes, record the receipt durably, acknowledge with `200`, `201`, `202` or `204`, then process. Missed events are never replayed.

## Subscribing #

Subscribe with Create webhook : `event`, an HTTPS `target_url`, `original_id`, optional `conditions` (order events only), and an optional `username` and `password` for Basic credentials and signing. List webhooks , Get webhook health summary , List broken webhooks , Recover broken webhooks and the delete endpoints ( Delete webhook , Delete webhooks by subscriber ) complete the set. Recovery replaces registrations without replaying missed events, so your reconciliation must cover outages.

A `status` condition of `new` misses point-of-sale sales, which mostly arrive already delivered and paid. See Point-of-sale orders for which events a POS sale sends.

Always set both `username` and `password`: without both, deliveries are neither authenticated nor signed.

## Delivery rules #

Every delivery follows the same rules for every integration, and they are on one page: Receive webhooks . It covers the headers, the signature check with code in Node, PHP and Python, which status codes acknowledge, the 10-second timeout and the three attempts, and idempotency.

For an ERP, three of those rules matter most:

**Record, acknowledge, then post.** Write the receipt durably, answer `200`, and only then post to the ledger. Posting before answering passes the 10-second timeout on busy days, and an event that fails three attempts is gone.

**Know which of your own writes come back.** Changing an order with your app's own access token does not send that order event to your app's webhooks: take the result from the API response. Order changes made any other way (by the merchant, another app, or Zid) do arrive. Product, stock and customer changes you make do come back; if your records already show the change, there is nothing to do.

**Reconcile after outages.** Zid never replays missed events. Re-read the orders, products and customers changed during the outage, with narrow `updated_at` windows behind a watermark.

## FAQ #

Can I ask Zid to resend events I missed?

Previous

Returns, credit notes and refunds

Next

Errors, limits and silent gaps
