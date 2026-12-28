---
# Synced from https://docs.zid.sa/manage-webhooks-2535323m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-manage-webhooks
title: "Manage webhooks"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/manage-webhooks-2535323m0
tags: [from-docs-site, partner-docs]
language: en
---

> Manage webhooks - Zid Docs
# Manage webhooks

Subscribe your app to store events, list and delete its subscriptions, watch their delivery health, and replace webhooks that broke. What each event sends is in Events .

## What the resource is #

A **webhook** is your app's subscription to one event on one store: an `event`, a `target_url`, an `original_id` of your choice, optional `conditions` and optional credentials. Each has a numeric `id`.

**`original_id`** is free text you choose. It does not have to be unique, and it is the key that Delete webhook deletes by. Use it to group webhooks you want to remove together.

**`subscriber`** marks the owner. For webhooks your app creates through the API it is the MD5 hash of your app ID, as lowercase hex. It is derived from the token; you do not send it.

**Health.** A webhook is `healthy`, `degraded` after 10 failed deliveries within an hour, or `broken` after 30. Answers with HTTP 429 are not counted as failures. A successful delivery returns a degraded webhook to `healthy`. A broken webhook gets no more deliveries.

## Endpoints by job #

**Subscribe and look**

Create webhook

List webhooks

**Health**

Get webhook health summary

List broken webhooks

Recover broken webhooks

**Delete**

Delete webhook : by `original_id`.

Delete webhooks by subscriber : every webhook of your app on the store.

## Order of calls #

**Subscribe after installation**

1 .

Create webhook for each event, with an `original_id` you will remember. Your `target_url` must be reachable: it is checked live during the call.

2 .

List webhooks to confirm.

**Check and repair delivery**

1 .

Get webhook health summary . If `broken` is above 0, go on.

2 .

List broken webhooks to get their `id`s.

3 .

Fix your endpoint, then Recover broken webhooks with each `id` and the URL to use (the same URL is allowed).

4 .

Read `data.recovered` and `data.failed` in the response: the call answers 200 even when items fail.

**Remove everything to start over**

Delete webhooks by subscriber with the MD5 hash of your app ID. You do not need it on uninstall: Zid deletes your app's webhooks on the store itself, and your tokens stop working.

## Rules across the folder #

**Your app only.** Every endpoint works on your app's webhooks on the store behind the token. Other apps' webhooks on the same store are never listed, counted, recovered or deleted.

**Scopes.** Create webhook and Delete webhook need **Webhooks** (Read and Write). The other five accept **Webhooks** (Read) too, including Delete webhooks by subscriber and Recover broken webhooks .

**Create is idempotent and answers 200.** A new webhook and a repeat of an identical one (same event, URL, `original_id` and conditions) both return 200 with the webhook. The repeat returns the existing webhook and creates no duplicate. Credentials sent on a repeat are ignored unless the existing webhook was inactive.

**Product events are limited.** Each `product.*` event allows one webhook per app and store by default. Reaching the limit returns 400; inactive and broken webhooks count, deleted ones do not. The limit is checked before the duplicate check, so repeating an identical `product.*` create returns 400 instead of the existing webhook.

**Conditions** apply to order events only; a webhook with conditions fires only when the order matches all of them. Shipping and fulfillment apps have extra rules for `order.*` events; see Create webhook .

**What each read covers.**

Endpoint Includes

List webhooks Active webhooks that are not broken. Not paginated.

List broken webhooks Broken webhooks only. Not paginated.

Get webhook health summary Counts of healthy, degraded and broken, inactive webhooks included.

**Delete by `original_id` versus by subscriber.**

Delete webhook Delete webhooks by subscriber

Selects Your webhooks with the given `original_id`, any event, any state Every webhook of your app on the store stored under the subscriber value you pass

Typical use Remove one subscription or one group Remove all your webhooks to start over (Zid already removes them on uninstall)

Value to pass The `original_id` you chose The MD5 hash of your app ID for webhooks created through the API; the plain app ID matches only webhooks stored under it

Matches nothing 200 with the success message 200 with the success message

There is no delete by webhook `id`.

Deleting drops pending events

Deleting drops events still waiting for delivery to that webhook, unless another of your webhooks has the same event and URL.

**Recovery replaces, it does not repair.** Recover broken webhooks deletes each broken webhook and creates a new one with the same event, `original_id`, conditions and credentials, a new `id` and status `healthy`.

Recovery discards pending events

Events that were waiting for the broken webhook are discarded, not re-sent.

If any item fails validation the whole request returns 422; after that, items succeed or fail one by one, and an ID that is not one of your broken webhooks comes back under `failed`.

## Behaviour to expect #

Create returns 200 for a new webhook, with `health_status` and `consecutive_failures` null. List webhooks then shows `healthy` and `0`. An identical second create returns the same `id`.

The health summary counts a new webhook as healthy at once.

Delete webhooks by subscriber : the MD5 form deletes the webhook; the plain app ID returns 200 and leaves it in place; a value that is not your app returns 403 "This action is unauthorized."

Recovering a healthy webhook returns 200 with it under `failed` ("Broken webhook not found or not accessible.").

## Email when webhooks break #

When webhooks of your app become `broken`, Zid emails your partner account with the subject "Action Required: Your webhook endpoints are failing". The email links to a CSV report of the broken webhooks (store, event, target URL, failure count and dates); the link works for one week. Zid checks every 30 minutes, and each broken webhook is reported once until you recover it.

## FAQ #

Why did creating a webhook return 200 instead of 201?

Why does creating a second product.update webhook return 400?

My webhook disappeared from List webhooks. Was it deleted?

Will I get the events I missed while my webhook was broken?

How do I delete one webhook?

Delete webhooks by subscriber returned 200 but my webhooks are still there. Why?

How do I find my subscriber value?

Previous

Receive webhooks

Next

Create webhook
