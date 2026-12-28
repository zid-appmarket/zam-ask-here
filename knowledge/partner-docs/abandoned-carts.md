---
# Synced from https://docs.zid.sa/abandoned-carts-2535294m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-abandoned-carts
title: "Abandoned carts"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/abandoned-carts-2535294m0
tags: [from-docs-site, partner-docs]
language: en
---

> Abandoned carts - Zid Docs
# Abandoned carts

Read the carts shoppers left at checkout and send them reminders. Carts are created only by shoppers on the storefront; the API cannot create or delete one.

## What the resource is #

An **abandoned cart** has a UUID `id`, the customer (or guest) details, the products, a total, a `reminders_count`, a `url` that reopens the cart in checkout, and a `history` of what happened to it. It appears once it is at least 10 minutes old.

A cart later turned into an order stays in the list with `order_id` set.

A **reminder** is a one-off message by email, SMS or WhatsApp. The definition is sent with the call; nothing is saved as a reusable setting.

## Endpoints by job #

**Read carts**

List abandoned carts

View abandoned cart

**Remind customers**

Send test abandoned cart messages : preview a reminder on recipients you choose.

Send abandoned cart reminder : message the customers of the given carts.

## Order of calls #

**Remind through Zid**

1 .

List abandoned carts with `page`, `page_size` and `is_completed` to leave out converted carts.

2 .

Send test abandoned cart messages to the merchant's own address to check the text.

3 .

Send abandoned cart reminder with the cart `id`s.

4 .

View abandoned cart later to see the reminder in `history`.

**Remind through your own channel**

1 .

List abandoned carts and use each cart's `url` in your message.

## Rules across the folder #

Every endpoint takes the scope **Abandoned Carts** (Read), including the two that send messages.

The store's plan must include abandoned-cart details for the list. Reminding one cart needs the reminder feature; reminding several in one call needs the group reminder feature. SMS needs an approved sender name and SMS balance, and goes only to Gulf (GCC) numbers. WhatsApp uses the store's approved template and reaches only customers who agreed to WhatsApp messages.

Messages are queued and go out about a minute later. The send endpoints answer 200 even when nothing was sent.

`count_per_phase` in the list is always 0 for app requests.

## Behaviour to expect #

Without `page` and `page_size` the list returns 422, and `filter_sort_by` accepts only lower case (`desc`, not `DESC`).

An unknown or malformed cart ID on View abandoned cart returns 422, not 404.

Draft orders that fail at checkout do not show up as abandoned carts, at least not within about 15 minutes.

A 200 does not mean a message went out

The send endpoints, including Send test abandoned cart messages , return 200 with the same text whether or not a message was sent.

## FAQ #

Which ID do I pass to View abandoned cart?

Why is my reminder call 200 but nobody got a message?

Can I test reminders without messaging real customers?

How do I know a cart turned into an order?

Why does a cart I just abandoned not appear yet?

Previous

List return reasons

Next

List abandoned carts
