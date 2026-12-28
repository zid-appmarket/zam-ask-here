---
# Synced from https://docs.zid.sa/events-2566197m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-events-83f8e9
title: "Events"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/events-2566197m0
tags: [from-docs-site, partner-docs]
language: en
---

> Events - Zid Docs
# Events

Every store event you can subscribe to with Create webhook , when it is sent, and where its payload is described. Events about your app itself (installs, subscriptions, add-ons) are subscribed in the Partner Dashboard and described on the Apps tab.

The body of each delivery is the payload itself, with the event name in the `Webhook-Event` header. See Receive webhooks .

## Orders #

Payload: Order events .

Event Sent when

`order.create` An order is placed, and again when the merchant confirms an edit of it

`order.status.update` The order's main status changes

`order.payment_status.update` The order's payment status changes after it was placed

`order.refund.create` A refund is recorded on the order

`order.address.update` The order's shipping address changes after it was placed

`order.tagged` Not sent at the moment

Order events accept `conditions` (status, payment method, shipping method). No other event does.

## Products and stock #

Payloads: Product events and Stock events .

Event Sent when

`product.create` A product or variant is created

`product.update` A product or variant is saved, even with no change

`product.publish` A product is published

`product.delete` A product or variant is deleted

`product.stock.create` A product gets stock at a location

`product.stock.update` A stock quantity is edited (not by orders)

`product.stock.delete` A product's stock at a location is removed

## Categories #

Payload: Category events .

Event Sent when

`category.create` A category is created

`category.update` A category is edited, or products are added to or removed from it

`category.delete` A category is deleted

## Inventory locations #

Payloads: Location events .

Event Sent when

`location.create` A location is created

`location.update` A location is saved

`location.delete` A location is deleted

`location.shipping-zone.attach` A shipping zone is added to a location

`location.shipping-zone.detach` A shipping zone is removed from a location

## Customers #

Payload: Customer events .

Event Sent when

`customer.create` A customer joins the store

`customer.update` The customer edits their profile

`customer.merchant.update` The merchant edits the customer

`customer.login` The customer signs in

## Carts and payments #

Payloads: Abandoned cart events and Payment events .

Event Sent when

`abandoned_cart.created` A signed-in customer leaves a cart

`abandoned_cart.completed` An abandoned cart becomes an order

`payment.failed` An online payment fails

## FAQ #

Is there an event for something not listed here?

Do IDs look the same in every event?

Previous

Recover broken webhooks

Next

Abandoned cart events
