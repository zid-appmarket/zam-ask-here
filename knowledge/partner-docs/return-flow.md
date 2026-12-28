---
# Synced from https://docs.zid.sa/return-flow-2535299m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-return-flow
title: "Return flow"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/return-flow-2535299m0
tags: [from-docs-site, partner-docs]
language: en
---

> Return flow - Zid Docs
# Return flow

How a delivered order is returned through the API: choosing reasons and lines, creating a full or partial return, booking the return shipment, recording what arrived, refunding the customer, and answering the return requests shoppers raise. The order statuses involved are described in Order status lifecycle .

## Ways to start a return #

Mode Call What is returned Inputs that are used

Full Create return without `is_partial` Every quantity not returned yet Collection address, inventory location, `reason`

Partial Create return with `is_partial: true` and `products` The lines and quantities sent As for full, plus `products` (`order_product_id`, `quantity`)

From a return request Create return with `return_request_id` The accepted products of the approved request `order_id`, inventory location; lines, reasons and address come from the request

In every mode the order must be `delivered` or `partially_reversed` and not already fully returned. The response's `is_partial` is decided by the server by comparing the returned lines with the lines not returned yet: a return that takes everything still left on the order is full, even after earlier partial returns. Orders that may only be returned in full (see Create return ) can therefore still return what is left after an earlier partial return.

## Steps and what each one does #

Step Endpoint Order status after Money, documents and stock

Pick reasons List return reasons , Add return reason unchanged –

See what can be returned Get order details for return unchanged –

Price a selection Calculate return totals unchanged nothing saved

Create the return Create return `reverse_in_progress` credit note when the order qualifies; no refund

Book the shipment Create return waybill unchanged (see failure below) –

Record arrivals Update return products `reversed` or `partially_reversed` `refund_total` recalculated from received and damaged items; debit note for items not received, when the order qualifies; received items restocked at the return's location

Refund Create refund for return unchanged refund recorded, and sent to the provider for automatic methods

Attach a receipt Upload bank transfer receipt unchanged receipt replaced

Read documents List order credit notes unchanged confirmed credit and debit notes

## Rules per step #

**Reasons.** Global reasons come from Zid, and the store can add its own with Add return reason . Send reasons on Create return as `[{"id": "<reason uuid>", "name": "..."}]`.

**Lines.** Returns use the order line ID `order_product_id`, not the product ID. For an order that already has a return, Calculate return totals needs `is_partial: true` with the remaining lines.

**Totals.** The totals of Get order details for return and Calculate return totals cover products only, never shipping.

**Waybill.** Create return waybill works only with ZidShip, for the latest return of the order, once per return. If ZidShip rejects it and the return has no shipping method stored, the return is deleted and the order goes back to `delivered`, unless you send `is_standalone_zidship_waybill: true`. When return waybills are switched off for the store, the call succeeds without a waybill.

**Recording arrivals.** Update return products runs once per return, because it moves the order out of `reverse_in_progress`. Send every line in that call. For each line the received, not received and damaged quantities must add up to the line's `reversed_quantity`. Use the return line `products[].id`, and send the parent line for grouped products and bundles.

**Refund.** A return accepts exactly one refund.

Method Values What happens Accepted for

Automatic `zidpay`, `payment_link.zidpay`, `tabby`, `tamara` Refund sent to the payment provider Orders paid with that method

Manual `credit_card`, `zid_bank_transfer`, `bank_transfer`, `cash`, `zid_cod` Only recorded; the merchant pays the customer outside Zid Any order

The amount can be from 0.01 up to the order total minus everything already refunded on the order, including shipping. `refund_total` on the return is a suggestion, not a limit. The order status and the received quantities are not checked, so a refund can be made before the items arrive.

## Return requests from shoppers #

Shoppers raise return requests on the storefront; the API cannot create one. The merchant decides each product of a request once.

Status Meaning Next

`pending_approval` Waiting for the merchant Read it with Get return request

`rejected` Every product rejected Nothing

`awaiting_payment` Products accepted; the customer owes a return fee. A payment link valid 30 days was created. Becomes `approved` when the customer pays

`approved` Products accepted, no fee outstanding Create return with `return_request_id`

`in_progress` The merchant started the return Continue the steps above

`completed` The order was returned –

`cancelled` Cancelled by the customer, or because the order changed –

## Worked sequence #

A store returns one of two items of a delivered order, refunded by bank transfer.

1 .

Get order details for return : note the `order_product_id` of the item.

2 .

List return reasons : pick a reason `id`.

3 .

List locations : pick the location the item goes back to.

4 .

Create return with `is_partial: true`, `products` (`order_product_id`, `quantity` 1), `reason`, the collection address and `inventory_location_id`. Keep `order_reverse.id`. The order is `reverse_in_progress`.

5 .

When the item arrives, Update return products with the return line `id` and `received_quantity` 1. The order is `partially_reversed`; the item is back in stock.

6 .

Create refund for return with `order_reverse_id`, the amount and `payment_method: zid_bank_transfer`, with the receipt attached or added later through Upload bank transfer receipt .

7 .

List order credit notes to read the credit note.

## What cannot be undone #

**The refund.** One per return, no top-up or correction. An automatic refund sends money back to the customer through the provider.

**Recorded arrivals.** After Update return products the order is `reversed` or `partially_reversed`; it cannot be sent back to `delivered` or cancelled, and a `reversed` order cannot change status at all.

Before arrivals are recorded, a return in progress can be dropped by moving the order back to `delivered`; see Order status lifecycle . The same happens by itself when the automatic move to `delivered` of a paid order that needs no shipping runs after the return was created.

## FAQ #

Does Create return refund the customer?

Can I refund the shipping fee too?

I refunded too little. Can I add a second refund?

Do the items have to arrive before I refund?

What happens to items that arrive damaged?

Can I return the rest of an order later?

Can I refund with Tabby or Tamara if the customer paid by card?

Previous

Overview

Next

Calculate return totals
