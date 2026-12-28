---
# Synced from https://docs.zid.sa/orders-and-returns-2537164m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-orders-and-returns
title: "Orders and returns"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/orders-and-returns-2537164m0
tags: [from-docs-site, partner-docs]
language: en
---

> Orders and returns - Zid Docs
# Orders and returns

The Orders and returns section covers one order after it is placed: its details, the shopper's reviews of it, buying it again, and return requests. Placing the order happens in the store's checkout page in a WebView; the shopper's order list is in List my orders .

## Choose where to start #

Task Start here The one thing to know

Show an order after checkout or from the list Get order Takes the order `code`; every other call here takes the order `id`.

Show which products the shopper reviewed List my reviews of an order Without a login it returns `200` with `{}`, not an error.

Buy an order again Reorder The store must have re-ordering on, and an order to ship must be delivered.

Start a return Get return options for an order Offer it only when Get order shows `can_request_return`.

Follow a return Get return request What to show depends on `status.code`.

## The endpoints #

### Orders #

Get order : one order by its code, with `can_request_return` and the latest `return_request`.

List my reviews of an order : the shopper's reviews of the order's products, with the merchant's reply.

Reorder : puts the order's products in the current cart.

### Return requests #

Get return options for an order : products and whether each can be returned, reasons, return policy and fee.

Calculate a return summary : value and fee of the current selection; saves nothing.

Submit a return request .

Update return request and Cancel return request , while it is `pending_approval`.

Get return request and List return requests of an order (newest first, without products).

## Usual order of calls #

After checkout:

1 .

When the checkout WebView reaches `/order-completed/<order_code>/invoice`, read the code and call Get order . See Mobile apps .

2 .

Later, from List my orders , open an order with Get order by its `code`. In the list, `can_request_return` is always `false` and `return_request` is always `null`; read them from Get order.

3 .

Keep the order's `id` from Get order for the calls that follow: reviews, reorder and returns.

To buy again: Reorder , then Get cart , then open checkout in the WebView.

## How a return works #

1 .

Get return options for an order when Get order shows `can_request_return`.

2 .

Calculate a return summary each time the shopper changes the products, quantities or pickup address. Send the full selection every time.

3 .

Submit a return request : each product needs a reason and 1 to 5 photos (JPEG or PNG, up to 2 MB each); the pickup address is one of the shopper's saved addresses . The request starts as `pending_approval`.

4 .

While it is `pending_approval`, the shopper can update or cancel it.

5 .

The merchant accepts or rejects each product. Follow the request with Get return request .

`status.code` Meaning What the app shows

`pending_approval` Submitted; waiting for the merchant Update and Cancel

`awaiting_payment` Products accepted; return fee to pay Open `payment.payment_link_url`

`approved` Accepted (fee paid, if any) Waiting for the merchant to start

`in_progress` Return started; pickup arranged `shipment` and its `tracking_url`

`completed` The order was returned Final state

`rejected` Every product rejected `merchant_note`

`cancelled` Cancelled by the shopper or automatically The order can get a new request

A request is cancelled automatically when the order changes before the return starts (edited, no longer delivered, or returned another way) or is cancelled during the return. Refunds are handled by the merchant and are not part of the return request.

One open return request per order

Submitting while the order has an open request returns `409` `active_return_request_exists` with the open request's `return_request_id`. After the merchant decides, update and cancel return `409` `return_request_not_editable`.

## Rules across the section #

**Login.** Every call except Get order and List my reviews of an order needs a logged-in shopper and answers `401` without one. An order placed as a guest (`is_guest_customer` is `true`) can be read with Get order by its code without logging in.

**The shopper's own orders.** The return calls take only the shopper's orders and requests; another order gives `404` (`ERROR_POPUP_BACK` for an order, `NOT_FOUND` for a return request).

**Store switches.** Returns need the store's return requests switched on; when they are off, or the order is not delivered, was already returned or has an open request, the return calls answer `422` `order_not_eligible`. Reorder needs re-ordering on (`settings.checkout.reorder_enabled` in Get store settings ).

**Return refusals** use `422` with a `code`: `product_not_returnable` (with `order_product_id` and `not_returnable_reason`), `invalid_quantity`, `invalid_reason`, `images_required`, `invalid_address`, or `ERROR_POPUP_OK` with `validations` for malformed fields.

## FAQ #

Why does Get order take a code but the return calls take an ID?

How does the shopper pay the return shipping fee?

Can the shopper change a return after submitting it?

Where does the refund show?

Why does Reorder fail with ERROR_POPUP_OK?

Previous

Update B2B profile

Next

Get order
