---
# Synced from https://docs.zid.sa/order-events-2566202m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-order-events
title: "Order events"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/order-events-2566202m0
tags: [from-docs-site, partner-docs]
language: en
---

> Order events - Zid Docs
# Order events

The six order events and what each one sends. Every order event carries the whole order, built the way View order returns it, so you rarely need to call the API after one arrives.

**In short:** key on the order `id`, expect the same order more than once, and read the status from the payload rather than from the order of arrival.

## When each event is sent #

Event Sent when Not sent when

`order.create` An order is placed: on the storefront, at a point of sale, from a connected marketplace (once it is confirmed), or by a reseller. Also sent **again for the same order** when the merchant edits the order and confirms the edit. The order was imported. A marketplace order is still pending.

`order.status.update` The order's main status changes, through the dashboard, the API or the system (for example a late SADAD payment that brings a cancelled order back to `new`). Only the custom sub-status changes. The new status is the same as the old one.

`order.payment_status.update` The order's payment status changes after the order was placed: the merchant marks it paid or unpaid, a bank transfer is confirmed, a payment link or SADAD bill is paid, a due payment is collected. The payment status is set when the order is placed (point of sale, marketplace and imported orders included). A refund is made: refunds do not change the payment status.

`order.refund.create` A refund is recorded on the order: a return's refund, a direct Zid Pay refund, or a point-of-sale exchange that pays money back. The same refund is recorded again.

`order.address.update` The order's shipping address changes after it was placed: the shopper completes a national address, a gift recipient completes their address, the merchant edits the order, or a marketplace updates it. The address did not change, or only contact or billing details changed.

`order.tagged` Not sent at the moment. The event can still be subscribed to.

**Changes your app makes are not sent back to it.** When your app changes an order with its own access token (for example through Change order status ), the resulting order event is not sent to the webhooks your app created on that store. Other apps subscribed to the event still receive it. Order changes made any other way, by the merchant, another app or Zid (such as a payment confirmed after your app creates the order), reach your app as usual.

Shipping apps receive order events only for orders on their own shipping method; `order.create` and `order.address.update` only as fulfillment apps with "sync orders" on. See Create webhook .

## Payload #

The body is the order object itself, not wrapped in `{"order": ...}`. It has the same keys as View order , including `histories`, `refunds`, `payments` and `payment_summary`, with these differences:

View order Order event

Wrapper `{"order": {...}}` The order object at the top level

Language of labels (status names, `source`) The request's language Always Arabic. Use the codes, not the names.

`invoice_settings`, `previous_order`, `next_order` Included Not included

`histories` Empty on plans without order history Always complete

Legacy automatic coupons in `coupons` Included Not included

`customer.orders_count`, `customer.order_total_payments` On request Not included

The order is read when the event is processed, a moment after the change. If the order changes again in between, the payload shows the newer state.

Field by field, see the Order fields reference (column W).

### Keys added by some events #

**`order.status.update`** sets `order_status` to `{name, code}` of the status this change moved the order to.

**`order.payment_status.update`** adds `payment_status_change`: `{old, new}`, each `paid` or `unpaid`. Anything not paid (pending, partially paid, refunded, voided) is `unpaid`, so `old` and `new` can be the same.

**`order.refund.create`** adds nothing: the new refund is not named. Find it in `refunds`, for example the one with the latest `created_at`.

## Receive only some orders #

Order events accept `conditions` when you subscribe; other events ignore them. The webhook fires only when the order matches every condition you set.

Condition Values

`status` `new`, `preparing`, `ready`, `indelivery`, `delivered`, `cancelled` (lowercase)

`payment_method` `Cash On Delivery`, `Bank Transfer`, `Credit/Debit Card`

`shipping_method_id` A shipping method ID of the store (`delivery_option_id` is accepted as an older name)

```
` {
"event" : "order.status.update" ,
"target_url" : "https://example.com/zid/orders" ,
"original_id" : "orders-delivered" ,
"conditions" : { "status" : "delivered" , "payment_method" : "Cash On Delivery" }
} `
```

A `status` condition is compared with the order's status when the event is processed. If the order moves on quickly (for example from `ready` to `indelivery`), a webhook with `status: ready` can miss that change. A `status: new` condition misses most point-of-sale sales, which are placed already delivered and paid.

## FAQ #

Why did I receive order.create twice for the same order?

I received order.status.update but the order is still cancelled. Why?

Which refund does order.refund.create mean?

Can I rely on the order of events?

Previous

Location events

Next

Payment events
