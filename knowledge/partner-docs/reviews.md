---
# Synced from https://docs.zid.sa/reviews-2535311m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-reviews
title: "Reviews"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/reviews-2535311m0
tags: [from-docs-site, partner-docs]
language: en
---

> Reviews - Zid Docs
# Reviews

Customers rate and review the products they bought, and the merchant moderates and replies to the reviews. Through the API this folder is read only: list the store's product reviews and count them by status. Replying to, approving, rejecting, deleting, importing or exporting reviews, and the review notification settings, are not available through the API yet. Product questions are in Questions and answers .

## What the resource is #

A **review** belongs to one product and one customer, with a rating, a text, a `status` (`pending`, `approved`, `rejected` or `spam`), the merchant's reply if any, and a pending customer edit if the customer asked to change it.

Deleted reviews are not returned or counted.

## Endpoints #

List product reviews : every status, newest first by default, with the product, the customer, the reply and any pending edit; paginated.

Count reviews by status : the number of reviews with one status.

## Common jobs #

**Show the merchant what needs moderation**

1 .

Count reviews by status with `pending`.

2 .

List product reviews with `status=pending` (if the store's plan includes review filtering), or `edit_requested=true` for reviews with a customer edit awaiting a decision.

**Collect the reviews of some products**

List product reviews with `product_ids`, paging until the last page. On a plan without review filtering, `product_ids` is ignored: filter the results yourself.

## Rules that hold across the folder #

**Scope.** An app token needs **Products** (Read). A merchant's own manager token needs none.

**Headers.** `X-Manager-Token` and `Store-Id`: the API returns 403 without either (an HTML page without `Store-Id`). `Authorization` and `Role` are not needed.

**Filters depend on the plan.** On a plan without review filtering, `status`, `search_term`, `date_from`, `date_to` and `product_ids` are dropped without an error and the full list is returned. `customer_id` and `edit_requested` always apply. Invalid values are still rejected with 400 first.

**Unknown status counts as 0.** Count reviews by status does not validate the status: a misspelt value returns a count of 0 rather than an error.

**Anonymous reviews still carry the customer's first name** in `customer.name`, for the merchant's eyes. Do not show it publicly for reviews marked anonymous.

## FAQ #

Can my app reply to or approve reviews?

Why does status=approved return reviews of every status?

Which scope does my app need to read reviews?

Why did Count reviews by status return 0?

Previous

Upload metafield media

Next

Count reviews by status
