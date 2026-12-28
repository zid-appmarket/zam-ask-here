---
# Synced from https://docs.zid.sa/receive-webhooks-2566196m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-receive-webhooks
title: "Receive webhooks"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/receive-webhooks-2566196m0
tags: [from-docs-site, partner-docs]
language: en
---

> Receive webhooks - Zid Docs
# Receive webhooks

What every webhook delivery carries, how to verify it, what counts as acknowledged, how retries work, and why your receiver must be idempotent. The same rules hold for every store event. Which events exist and what each one sends is in Events ; subscribing and repairing subscriptions is in Manage webhooks .

**In short:** verify the signature over the raw body bytes, record the receipt durably, acknowledge with `200`, `201`, `202` or `204`, then process. Missed events are never replayed.

## Request contract #

**Route on `Webhook-Event`.** Each delivery carries `Webhook-Event` with the exact event name (`order.status.update`); route and allowlist on it. `Webhook-Resource` is the event name minus its last segment (`order.status`) and is metadata only.

**Credentials and signature.** With both credentials configured you receive `Authorization: Basic <base64(username:password)>` and `X-Signature`: the lowercase hex HMAC-SHA256 of the request body, keyed with the webhook's `password`. Verify it over the exact raw body bytes before parsing JSON, in constant time. Re-serializing the parsed object (with any encoder) changes escaping and fails verification. Without both credentials neither header is sent, and their absence proves nothing.

**Acknowledge with exactly `200`, `201`, `202` or `204`**, after durably recording the receipt and before downstream work. Anything else counts as a failed delivery: `4xx` and `5xx` are retried; other `2xx` codes (such as `206`) are not retried but still count against the webhook's health. A redirect is followed only to a safe public address. A `429` is retried and is not counted against health, but load-shedding with `429` still delays events by minutes.

**Delivery.** A 10-second request timeout and up to three attempts in total: the second roughly five minutes after the first failure, the third roughly fifteen minutes after that. After the third failure the event is dropped. There is no ordering guarantee, no exactly-once delivery and no published delivery-time commitment. A broken webhook (30 failed deliveries within an hour) gets neither new deliveries nor retries; see Manage webhooks for health states.

**TLS and duplicates.** Your endpoint must accept TLS 1.2 or later. If the same event would be sent again with an identical payload while the first is still waiting to be delivered, the two are merged into one delivery.

**Empty objects.** An empty JSON object in a payload can arrive as an empty array (`[]` instead of `{}`). Treat both as empty.

**Test deliveries.** The webhook test in the Partner Dashboard sends your payload with `X-Webhook-Test: true`, Basic credentials and a signature, at most 10 tests per 60 seconds. It proves reachability and signature handling only.

**Your own order changes do not come back.** An order change your app makes with its own access token (for example changing an order's status) does not send that order event to the webhooks your app created on the store. Other apps subscribed to the event still receive it, and so do you for changes made any other way: by the merchant, by another app, or later by Zid itself (such as a payment being confirmed after you create an order). Use the API response as the result of your write, never a webhook.

**Other own writes still come back.** Product, stock, location, category and customer events are sent for your own changes too. Recognise the echo by comparing the event with the state you already recorded.

## Verifying the signature #

Capture the raw body before any JSON middleware touches it.

```
``
```

```
``
```

```
``
```

Answering slowly loses events

A receiver that does its work before answering will pass the 10-second timeout on busy days. The attempt counts as failed, and after three attempts the event is gone. Record, acknowledge, then process.

## Idempotency is yours, end to end #

No event carries a platform delivery ID and no write takes an idempotency key (tag assignment and reason creation are the find-or-create exceptions). Reserve your own key with the durable receipt, make business writes conditional on current state, read before irreversible actions (refunds, wallet adjustments, postings, stock moves), and define per operation how to find a possibly-created record before resending.

Retries and parallel delivery

The same event can arrive more than once, and a retried event can arrive after a newer one for the same order. Compare against the record's current state (for example `updated_at`) rather than applying events in arrival order.

For objects without events, poll narrow `updated_at` windows with slight overlap (idempotency absorbs the repeats) behind a watermark: gapless beats exactly-once.

## FAQ #

Why does my signature check fail on every delivery?

I receive no X-Signature header. Is signing switched off?

Can I ask Zid to resend events I missed?

Should I answer 429 when my queue is full?

Will I get a webhook for an order status I changed myself?

Previous

Overview

Next

Overview
