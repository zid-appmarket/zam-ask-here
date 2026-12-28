---
# Synced from https://docs.zid.sa/returns-and-refunds-2535298m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-returns-and-refunds
title: "Returns and refunds"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/returns-and-refunds-2535298m0
tags: [from-docs-site, partner-docs]
language: en
---

> Returns and refunds - Zid Docs
# Returns and refunds

Return products of a delivered order, record what came back, refund the customer, and read the return requests shoppers raise on the storefront. The step-by-step rules are in Return flow ; this page lists the endpoints and the rules they share.

## What the resource is #

A **return** (reverse order) belongs to one order. It holds the returned lines, the collection address, the inventory location the items go back to, the reasons, an optional waybill and at most one refund. Its ID is a UUID.

A **return reason** is either global (provided by Zid, can only be hidden from the store's customers) or created by the store.

A **return request** is a shopper's request to return products, raised on the storefront. An approved request can become a return.

A **credit note** is issued for returned products, and a **debit note** for items that never came back, when the order qualifies for these documents.

## Endpoints by sub-folder #

### Returns #

**Prepare a return**

Get order details for return : lines and quantities still returnable.

Calculate return totals : totals of a selection, nothing saved.

**Run the return**

Create return

Create return waybill : ZidShip only.

Update return products : record received, not received and damaged items.

**Refund and documents**

Create refund for return

Upload bank transfer receipt

List order credit notes

### Return requests #

Requests raised by shoppers.

List return requests

Get return request

### Return reasons #

List return reasons

Add return reason

## Order of calls #

**Merchant-started return**

1 .

Get order details for return for the order.

2 .

List return reasons to pick reason IDs.

3 .

Create return , full or partial. The order moves to `reverse_in_progress`.

4 .

Optionally Create return waybill .

5 .

When the items arrive, Update return products with every line.

6 .

Create refund for return once, for the full amount.

**From a shopper's return request**

1 .

List return requests with status `pending_approval`.

2 .

Get return request to see the products, reasons and photos.

3 .

When the request is `approved`, Create return with `return_request_id`, then continue from step 4 above.

## Rules across the folder #

Scopes differ by endpoint: returns, refunds, waybills, reasons and Calculate return totals need **Reverse Orders** (Read and Write); List return reasons needs **Reverse Orders** (Read); the return request reads, Get order details for return and List order credit notes take **Orders** (Read).

List return reasons refuses calls without `X-Manager-Token`.

Create return , Create return waybill and Update return products expect a JSON body with real JSON numbers for integer fields.

Totals from Get order details for return and Calculate return totals cover products only, never shipping, and are not the refund limit.

List order credit notes has its own limit of 10 requests per 5 minutes per order, shared with View order for the same order.

## Behaviour to expect #

A new return can be lost on orders that need no shipping

On a paid order that needs no shipping, the background job that completes such orders can move the order back to `delivered` right after a return is created. The return is then gone ( Update return products answers 404) and a second return is accepted. Wait until the order shows `delivered` before you create the return.

The `reason` item shape to send is `[{"id": "<reason uuid>", "name": "..."}]`.

Adding a reason with an existing name returns the existing reason without applying `is_shown_to_customers`.

## FAQ #

Where do I get the return ID after creating a return?

Where do I get inventory_location_id for Create return?

Can my app create a return request for testing?

Why does Calculate return totals reject an order that already has a return?

Does creating a waybill work with any courier?

Previous

Validate order request

Next

Return flow
