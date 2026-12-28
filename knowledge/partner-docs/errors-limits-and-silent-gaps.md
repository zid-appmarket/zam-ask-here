---
# Synced from https://docs.zid.sa/errors-limits-and-silent-gaps-2537245m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-errors-limits-and-silent-gaps
title: "Errors, limits and silent gaps"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/errors-limits-and-silent-gaps-2537245m0
tags: [from-docs-site, partner-docs]
language: en
---

> Errors, limits and silent gaps - Zid Docs
# Errors, limits and silent gaps

The rate limits an ERP sync has to fit inside, how errors look in each API family and what to do with each status, and the responses that return `200` while leaving something out. Error bodies of each call are on its endpoint page.

**In short:** branch on the HTTP status plus the error code, never on localized text, and assume some failures return `200`: build completeness checks into reconciliation.

## Limits #

Each app gets 60 requests per minute on each store, counted separately for `/v1/managers/…` and product endpoints, and List order credit notes also allows only 10 requests per order per 5 minutes. The full rules and the `429` handling are on Rate limits . For an ERP sync that means:

Spread a full sync over time rather than bursting, and plan your polling inside the budget (see Overview for which objects you must poll).

The per-order credit-note limit counts every caller of that order, not only your app. Read credit notes when an order changes, not on every sync pass, and keep what you read.

Drain post-outage backlogs at a controlled rate, and count your own calls: no rate-limit headers are sent.

## Errors #

The two error formats and what each status means are on Responses and errors . For a sync:

Branch on HTTP status plus the error code, never on the text, which is translated.

On a `401`, check the message first: an expired token needs a refresh, a missing scope needs a scope change ( Scopes and permissions ). Then refresh once, and reauthorize if that fails ( Credentials, scopes and the install journey ).

On a `404`, check the store context (`Store-Id`, which store the token belongs to) before treating the record as deleted.

A `5xx` on a write leaves the outcome unknown: search for the record before resending.

Product endpoints report validation errors as an object keyed by field name, not as `detail`; code that reads only `detail` logs an empty reason for every `400` there.

## Silent incompleteness #

All of these return `200` with no error:

List orders returns light orders without products by default; read View order for lines.

`inventory_allocations` on order products is on View order, not on the list.

An order's update history is empty when the store's plan does not include it.

On `/v1/managers/…` lists, a page past the last one returns an empty array, not an error. (On Products-family lists it returns `404` with `{"detail": "Invalid page."}`.)

Addresses whose city could not be resolved can be left out.

Add bulk customers returns only the customers it created; ones whose mobile number already exists are skipped without an error.

An import's `job_id` (for example from Import customers ) means the file was accepted, not that the import finished; poll its status.

Monitor on clean days too

Build completeness assertions into reconciliation and report on clean days: a monitor that is silent when healthy is indistinguishable from a dead one.

## FAQ #

My sync finished without errors. How do I know nothing was left out?

A write timed out. Should I send it again?

Previous

Webhook receiver

Next

Invoicing and e-invoicing
