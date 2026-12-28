---
# Synced from https://docs.zid.sa/order-status-lifecycle-2535630m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-order-status-lifecycle
title: "Order status lifecycle"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/order-status-lifecycle-2535630m0
tags: [from-docs-site, partner-docs]
language: en
---

> Order status lifecycle - Zid Docs
# Order status lifecycle

How an order moves between its nine main statuses and the store's custom sub-statuses, which moves Change order status refuses, what Zid changes on its own, and what each change sets off. The payment status is separate and is not covered here.

## Main statuses #

Code Meaning How an order gets here

`new` Placed, not yet worked on Order creation; reopening a cancelled order

`preparing` Being prepared Change order status

`ready` Ready to leave; sent to the integrated shipping company if there is one Change order status

`indelivery` With the courier Change order status , the shipping company. Only for orders that require shipping.

`delivered` Completed Change order status , the shipping company, the automatic move below

`cancelled` Cancelled Change order status

`reverse_in_progress` A return is open Create return only

`partially_reversed` Part of the order was returned Update return products

`reversed` The whole order was returned Update return products

## Custom sub-statuses #

Each main status can have sub-statuses the store defines, read with List custom order statuses and set with Replace custom order statuses .

Send a sub-status `code` as `order_status` to Change order status : the order moves to the sub-status's main status and the sub-status is set.

Sending a built-in code moves the main status and clears the sub-status.

Sending a sub-status of the main status the order already has changes only the sub-status.

`display_status` shows the sub-status when it is set and active, otherwise the main status. Read it from View order ; the status-change response can lag one call behind.

## Moves Change order status refuses #

Moves among `new`, `preparing`, `ready`, `indelivery` and `delivered` are not restricted by status, except for the rows below. Refused moves return 400.

From Refused

any `reverse_in_progress` (set only by the returns flow)

any except `reverse_in_progress` `reversed`, `partially_reversed`

`reverse_in_progress` anything except `reversed`, `partially_reversed`, `delivered`

`partially_reversed` anything except `reversed`

`reversed` everything

`delivered` `cancelled` (point-of-sale orders excepted)

`cancelled` anything except `new`; a cancelled point-of-sale order cannot change at all

any, order needs no shipping `indelivery` (point-of-sale orders excepted)

`new`, merchant must still choose a shipping method anything except `cancelled`

any, active Zid Ship shipment anything except `indelivery`, `delivered` and return statuses, until the shipment is cancelled

Further limits depend on the caller and the order: marketplace orders shipped by the marketplace or still pending cannot be changed, Mazeed marketplace orders cannot be cancelled, and shipping and fulfillment apps may change only the orders they are allowed to (403 otherwise). The full list is on Change order status .

When you send `reversed` or `partially_reversed` from `reverse_in_progress`, the platform stores the one that matches whether the whole order was returned.

## Changes Zid makes on its own #

Change When

to `delivered` On stores with this setting on: about two minutes after an order that needs no shipping is created or becomes paid, if it was then `new`, `preparing`, `ready` or `indelivery`. The job does not check the order again when it runs.

any status the courier reports Integrated shipping companies and shipping apps update the orders they ship.

`reverse_in_progress` to `delivered` A ZidShip return waybill is rejected and the return had no shipping method stored (see Create return waybill ).

The two-minute move can delete a return

The automatic move to `delivered` does not look at the order again, so it also moves an order that has since gone to `reverse_in_progress`, which deletes the open return. Before you start a return or other status work on a paid order that needs no shipping, wait until View order shows `delivered`.

## What a status change sets off #

Change Effect

Any change of main status History entry (with `comment` if sent); status notification to the customer (not for marketplace orders); `order.status.update` webhook

Sub-status only Sub-status recorded and its notification sent; no `order.status.update` webhook

Same built-in status sent again Main status unchanged; any sub-status is cleared; no notification or webhook

to `ready` (and `preparing` on some stores) Order sent to the integrated shipping company, from the inventory location you pass. Orders shipped by an app are not sent.

to `delivered` Delivery time recorded

to `cancelled` Shipment cancelled at the integrated shipping company; stock returned when the store restocks cancelled orders; a credit note for the whole order (products, shipping and fees) issued when the order qualifies. No money is refunded: a paid Tabby or Tamara order is not refunded at the provider, and payment status stays as it was

`cancelled` to `new` Unpaid order: reopened, and stock taken again when the store restocks cancelled orders. Paid or partially paid order: copied into a new order, see Reopening a paid cancelled order

`reverse_in_progress` to `delivered` The open return and its credit note are deleted

to `reversed` / `partially_reversed` (via Update return products ) Received items restocked at the return's location

`tracking_number`, `tracking_url` and `waybill_url` sent with a status change save tracking data on the order.

## Cancelling #

Send `cancelled` from `new`, `preparing`, `ready` or `indelivery`. A `delivered` order cannot be cancelled; return it instead with the Return flow .

A marketplace order needs `marketplace_cancellation_reason`.

Cancelling cannot be undone except by sending `new`, which reopens the order.

## Reopening a paid cancelled order #

Sending `new` for a cancelled order that is paid or partially paid does not reopen it. Zid copies it into a new order instead:

The new order has its own `id`, the same `code`, status `new` and the same payment status. It gets its own tax invoice.

The original order stays `cancelled`, and its `is_reactivated` becomes `true`. Later status changes sent for it are ignored.

You receive `order.status.update` for the original order, but the order in that webhook is still `cancelled`. No `order.create` is sent for the copy.

When `order.status.update` arrives for a cancelled order with `is_reactivated: true`, find the copy with List orders : it is the newest order with the same `code`. Sync the copy as a new order, and keep the original as cancelled.

An unpaid cancelled order goes back to `new` as it is. An unpaid order that already has a credit note is neither reopened nor copied: it stays `cancelled`.

## Tags and comments #

Tags and comments do not change the status. Add order comment writes a history entry under the current status; comments cannot be edited or removed. Tags are added with Add a tag to an order , which does not send the `order.tagged` webhook.

## Worked sequence #

1 .

Change order status with `packaging` (a sub-status of `preparing`). The order is `preparing` with sub-status `packaging`.

2 .

Change order status with `ready` and `inventory_location_id`. The sub-status is cleared; an order shipped by an integrated company is sent to it.

3 .

View order : `display_status` is `ready`.

4 .

Change order status with `delivered`.

5 .

Later the customer returns everything: Create return (`reverse_in_progress`), then Update return products (`reversed`). The order can no longer change status.

## What cannot be changed later #

A `reversed` order cannot move to any status.

A `delivered` order cannot be cancelled.

Comments stay in the history.

## FAQ #

Why do I get 400 "Changing order status disallowed" when setting indelivery?

How do I reopen a cancelled order?

Does cancelling put the stock back?

Can I set reversed on an order to mark it as returned?

How do I abandon a return that is in progress?

Will the customer be notified when I set a custom sub-status?

Why does my shipping app get 403 on Change order status?

Previous

Overview

Next

Add order comment
