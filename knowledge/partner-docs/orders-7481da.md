---
# Synced from https://docs.zid.sa/orders-2535293m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-orders-7481da
title: "Orders"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/orders-2535293m0
tags: [from-docs-site, partner-docs]
language: en
---

> Orders - Zid Docs
# Orders

The Orders section lets an app read and work a store's orders: list and view them, move them through their statuses, tag and comment on them, send payment links, create orders on the store's behalf, run returns and refunds, and read and follow up abandoned carts. Shipments and couriers are in the Shipping section; inventory locations, which returns and status changes point to, are in Inventory .

Some order jobs are not available through the API yet: setting an order's shipping status, changing its payment status, confirming or rejecting a bank transfer, and uploading a bank transfer slip for an order. Editing an order's products is also not offered.

## Choose where to start #

Task Start here The one boundary to know

Read orders, change their status, tag them, send payment links Orders The payment status cannot be set through the API; it changes when the customer pays or the merchant marks it in the dashboard.

Create an order for a customer Create order A successful validate call does not guarantee Create order succeeds.

Return products, refund the customer, read return requests Returns and refunds A return accepts exactly one refund, and an automatic refund sends money back to the customer.

Read abandoned carts and remind customers Abandoned carts Carts come only from shoppers on the storefront; the API cannot create one.

Two concept pages cover rules that span many endpoints: Order status lifecycle and Return flow .

## Usual order of calls #

1 .

Read List custom order statuses once to learn the nine main statuses and the store's sub-statuses.

2 .

Page through List orders , then read single orders with View order .

3 .

Move orders forward with Change order status , then read the order again with View order : the response of the status change can show the previous sub-status.

4 .

For orders your app takes in from outside the store, call Validate order request and then Create order .

5 .

When a delivered order comes back, follow the Return flow .

## Identity and relationships #

**Order ID** is a number. The same value is the invoice number. Every order endpoint checks that the order belongs to the store of the token.

**Order line ID** (`order_product_id` on each product of the order) is what returns use, not the product ID. Get order details for return lists the lines that can still be returned.

**Return ID** is a UUID. It is in the response of Create return , and every return of an order is listed in `reverse_order_label_requests` on View order .

**Return request ID** is a number. Return requests are raised by shoppers on the storefront; the Merchant API reads them.

**Abandoned cart ID** is a UUID from the list's `id`, not the cart's `cart_id` or `session_id`.

**Custom sub-status code** (for example `packaging`) is accepted wherever a status code is accepted by Change order status .

**Customers** are matched by mobile number when an order is created; see Create order .

**Inventory location IDs** used by returns and by the `ready` status come from List locations .

## Credentials and scopes #

Which header each service checks, and what each failure looks like, is explained in Credentials and headers .

The order, create-order and abandoned-cart endpoints answer with only `Authorization`; `X-Manager-Token`, `Store-Id` and `Role` are not needed. List return reasons refuses the call without `X-Manager-Token` (401 `ERROR_SESSION_MISSING`). Send `Authorization` and `X-Manager-Token` on every call in this section.

List order vouchers is served by a different service. It needs `X-Manager-Token` (403 without) and `Store-Id` (401 without), did not need `Authorization`, and answers errors with a `detail` field.

Scopes:

Scope Used by

**Orders** (Read) Reading orders, tags, custom statuses, credit notes and return requests; also accepted by the tag and custom-status write endpoints

**Orders** (Read and Write) Change order status, add order comment, payment links

**Order Create** (Read and Write) Validate order request and Create order; no other scope is accepted there

**Reverse Orders** (Read) List return reasons

**Reverse Orders** (Read and Write) Returns, refunds, waybills, return reasons, calculate return totals

**Abandoned Carts** (Read) Every abandoned-cart endpoint, including the ones that send messages

## Work that finishes later #

**Automatic move to delivered.** On stores with this setting on, an order that needs no shipping is moved to `delivered` about two minutes after it is created or becomes paid. See Order status lifecycle .

**Messages** (payment links, abandoned-cart reminders, status notifications) are queued. A 200 means the request was accepted, not that the message was delivered.

**Automatic refunds** are sent to the payment provider; see Create refund for return .

## Related webhooks #

Subscribe with Create webhook . The order events are `order.create`, `order.status.update`, `order.payment_status.update`, `order.tagged` and `order.refund.create`; cart events are `abandoned_cart.created` and `abandoned_cart.completed`. Order webhooks accept conditions (for example a status) so they fire only for matching orders.

## FAQ #

Which orders does my app see?

Do point-of-sale sales come through the same API?

Can I mark an order as paid or confirm a bank transfer through the API?

Can I set the shipping status or tracking of an order?

Why did an order I was returning jump back to delivered and the return disappear?

Which webhook tells me an order changed status?

Can my app create an abandoned cart or a return request for testing?

Do I need X-Manager-Token on order calls?

Can my app edit the products or quantities of an existing order?

Next

Overview
