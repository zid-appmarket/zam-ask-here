---
# Synced from https://docs.zid.sa/customer-portal-tickets-2535277m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customer-portal-tickets
title: "Customer portal tickets"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customer-portal-tickets-2535277m0
tags: [from-docs-site, partner-docs]
language: en
---

> Customer portal tickets - Zid Docs
# Customer portal tickets

Support tickets that customers raise about their orders from the customer portal: a cancellation, return or exchange request, an order edit, an issue or a suggestion, with the customer's text and an optional image. This folder only reads tickets. Creating, answering, changing the status of or closing a ticket is not available through the API.

## Endpoints #

List customer portal tickets : the store's tickets, newest first, optionally filtered by status.

Get customer portal ticket : one ticket by its UUID.

## Common jobs #

**Pull new tickets into a help desk.** Page through List customer portal tickets with `status=open`, following `next` until it is null. Store each ticket's `id` and compare on the next run.

**Show a ticket with its order and customer.** Read the ticket, then use its numeric `order_id` and `customer_id` with the order endpoints and View customer .

## Rules across the folder #

**Headers:** `X-Manager-Token` and `Store-Id`. `Authorization` is not read; without either header the response is 403.

**Scopes:** there is no scope to request for this folder; the store's manager token is what the endpoints need. Tickets carry the customer's name and phone number: store and show them only as your app's purpose needs.

**IDs:** ticket IDs are UUIDs. A value that is not a UUID, or a ticket of another store, gives 404.

**Status values:** `open`, `in_progress`, `resolved`, `closed`. Any other `status` filter value returns 400 listing the allowed values.

**Types:** `cancel`, `return_exchange`, `edit_order`, `issue`, `suggestion`.

**Paging:** `page` and `page_size` (default 20, maximum 100); the response has `count`, `next`, `previous` and `results`.

**Attachments:** `attachment_url` is a temporary signed link, generated on each response and valid for 7 days.

## FAQ #

Can my app reply to a ticket or close it?

Which scope do I request for tickets?

The next link starts with http://. Should I follow it as is?

Can I store the attachment link?

What does status=bogus return?

Previous

List referrers

Next

Get customer portal ticket
