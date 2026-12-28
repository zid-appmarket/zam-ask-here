---
# Synced from https://docs.zid.sa/reviews-and-questions-2537165m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-reviews-and-questions
title: "Reviews and questions"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/reviews-and-questions-2537165m0
tags: [from-docs-site, partner-docs]
language: en
---

> Reviews and questions - Zid Docs
# Reviews and questions

This section covers what shoppers say about a product: reading its approved reviews and answered questions, and letting a logged-in shopper write, edit or delete a review and ask a question. The product's average rating is not here; it is `rating` on Get product .

## Choose where to start #

Task Start here The one thing to know

Show reviews on the product page List product reviews Only approved reviews; a variant's id returns its parent's reviews.

Show questions and answers List product questions A question is listed once the merchant publishes or answers it.

Show "your review" and decide what to offer List my reviews of a product A guest gets `200` with `{}`, not `401`.

Let the shopper write a review Create product review It waits for the merchant's approval unless the store auto-approves that rating.

Let the shopper edit or delete a review Update product review , Delete product review Only when the store allows editing, and only within its editing period.

Let the shopper ask a question Ask a product question The new question is not public until the merchant publishes or answers it.

## Usual order of calls #

1 .

On the product page, read the first page of reviews and questions with Get product and `includes=reviews&includes=questions`, or with List product reviews and List product questions . Use these two for the next pages.

2 .

When the shopper is logged in ( Get login status ), call List my reviews of a product to show their own reviews in any state, and use `can_be_edited` to show or hide edit and delete.

3 .

To write a review, send Create product review . The response does not include the review: read it back with List my reviews of a product .

4 .

To change or remove it, use Update product review or Delete product review with the review `id` from step 2.

5 .

To ask a question, send Ask a product question and tell the shopper the question was sent to the store.

## Rules across the section #

**Login.** Reading reviews and questions needs no login. Writing, editing and deleting a review and asking a question need a logged-in shopper; a guest, including one who used Continue as guest , gets `401`. The shopper logs in in the store's login page: see Mobile apps .

**Purchase not required.** A shopper can review a product without having bought it. When one of their delivered orders contains the product, the review is linked to that order and marked `bought_this_item`.

**Product IDs.** Send the product's id; only List product questions also takes a slug. Reviews belong to the parent product: the review calls accept a variant's id and use its parent.

**Request bodies.** Creating and editing a review are `multipart/form-data` (they carry photos); asking a question is form data, not JSON.

**Pagination.** The two public lists are paged with `page` and `page_size` (up to 100 per page), as in Responses and errors . The shopper's own reviews are up to 20, not paged.

Moderation and store settings

New reviews, edited reviews and new questions are not public until the merchant approves, publishes or answers them. A store can auto-approve reviews at or above a rating it sets. Editing and deleting a review work only when the store allows review editing, and only for a set number of days after the review was written; otherwise they return `400`.

## FAQ #

Why does a review the shopper just wrote not appear on the product?

Can a guest write a review or ask a question?

Should I show an edit button on every review the shopper wrote?

What happens to an approved review when the shopper edits it?

Where do I get the product's average rating?

Previous

Submit a return request

Next

Ask a product question
