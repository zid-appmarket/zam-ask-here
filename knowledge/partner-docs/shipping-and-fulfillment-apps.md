---
# Synced from https://docs.zid.sa/shipping-and-fulfillment-apps-2567255m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-shipping-and-fulfillment-apps
title: "Shipping and fulfillment apps"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/shipping-and-fulfillment-apps-2567255m0
tags: [from-docs-site, partner-docs]
language: en
---

> Shipping and fulfillment apps - Zid Docs
# Shipping and fulfillment apps

A shipping app connects a shipping company or a fulfillment warehouse to Zid stores. Merchants activate it as one of their shipping options, shoppers pick it at checkout, and your app receives the orders that use it and reports their progress back. This page covers what you build: the app types, scopes, events, the activation flow and how to update orders. Creating the app in the Partner Dashboard, the commercial agreement and payouts are in the Partner help centre.

## Last-mile or fulfillment #

You choose the type when you create the app in the Partner Dashboard (**Apps** → **Shipping Apps**). It decides which scopes your app gets, which events it can receive, and which orders it may change.

Last-mile app Fulfillment app

What it does Delivers the orders that use its shipping method Stores the merchant's stock, prepares orders and hands them to a courier

Orders it hears about Only orders that use its shipping method Its own orders, and, when the merchant turns on order sync, every order of the store that needs shipping

Orders it may change Only its own Its own; and, when order sync is on, other couriers' `new` or `preparing` orders, to `preparing` or `ready` (not the store's local delivery, pickup or manual delivery orders)

Product events No Yes, when the merchant turns on product sync

Merchant settings when activating None **Sync products**, **Sync orders**, and **Own orders only**

## Scopes #

A shipping app's scopes are set by Zid from its type, not chosen by you:

Type Scopes

Both `third_account_read`, `third_account_identity_read`, `third_store_details_read`, `third_store_business_read`, `third_order_read`, `third_order_write`, `third_order_reverse_read`, `third_order_reverse_write`, `third_inventory_read`, `third_countries_read`, `third_webhook_read`, `third_webhook_write`

Fulfillment, in addition `third_product_read`, `third_product_write`, `third_product_quantity_write`, `third_categories_read`, `third_categories_write`

## Coverage and prices #

You do not create shipping methods through the API. The cities you cover, your prices (fixed or by weight) and whether you accept cash on delivery, with its cost, are set in the Partner Dashboard. When a merchant activates your app, Zid creates a shipping method on their store with those settings; stores that manage shipping by zones use the merchant's own zones and prices instead. Zid does not call your server for live rates: the price the shopper sees comes from these settings.

## Activation: how your app gets a store #

A merchant does not install a shipping app from the App Market: they activate it from their store's shipping settings. Activation is the install:

1 .

The merchant activates your app (and, for a fulfillment app, chooses its sync settings). Zid creates your shipping method on the store, waiting for activation.

2 .

Zid sends the merchant to your app's consent screen, the same OAuth flow as any app: see Authorization . Your redirect URL and callback URL are the ones you entered when creating the app.

3 .

When your app exchanges the code for tokens, the shipping method becomes active, Zid sends you `app.market.application.install`, and subscribes the store to the events you picked.

Keep the store's tokens from step 3: they are what your app calls the Merchant API with. As for every app, `install` is sent again each time your app gets a token, refreshes included. To check the tokens, call Get full user and store profile .

## Events #

Pick the events in the Partner Dashboard, on your shipping app's **Webhooks** step. Zid then subscribes each store that activates your app. They arrive in two ways:

### App events #

Event Sent when

`app.market.application.install` The merchant activates your app (see above)

`app.market.application.uninstall` The merchant removes your app

`app.market.sync_product.activate`, `app.market.sync_product.deactivate` A fulfillment app's **Sync products** setting is turned on or off

`app.market.dispatch_orders.activate`, `app.market.dispatch_orders.deactivate` A fulfillment app's **Sync orders** setting is turned on or off

These are delivered like all App events (retries, timeout, no signature), but the payload of a shipping app is shorter:

```
` {
"app_id" : 1234 ,
"store_id" : 56789 ,
"store_url" : "https://example.com/" ,
"event" : "app.market.dispatch_orders.activate" ,
"merchant_email" : "owner@example.com" ,
"merchant_phone_no" : "966500000000"
} `
```

The sync events are also sent right after `install` when the setting was already on at activation. `app.market.application.authorized` is not sent to shipping apps.

### Order and product events #

These are store events: each delivery is a POST of the order (or product) as the Merchant API returns it, delivered like the store's webhooks . They carry no `X-Signature`, and the shipping app's **Webhooks** step has no custom headers: put a hard-to-guess token in your endpoint's path, and confirm each order by reading it with View order .

You pick Arrives as Sent for

`order.ready` `order.status.update`, with `order_status.code` `ready` Orders that use your shipping method, when they become **Ready**

`order.canceled` `order.status.update`, with `order_status.code` `cancelled` Orders that use your shipping method, when they are cancelled, whether or not they were ready

`order.create` `order.create` Fulfillment apps with **Sync orders** on: every new order that needs shipping, or only your own with **Own orders only**

`order.address.update` `order.address.update` The same orders as `order.create`, when the shipping address changes

`product.create`, `product.update`, `product.delete`, `product.publish` The same names Fulfillment apps with **Sync products** on: the store's product changes. Payloads are in Product events

Match on the name your endpoint receives: `order.ready` and `order.canceled` arrive as `order.status.update`, so read `order_status.code` to tell them apart. Payloads are in Order events . Last-mile apps cannot pick `order.create` or `order.address.update`, and do not get product events.

Turning **Sync orders** off stops `order.create` and `order.address.update`; turning **Sync products** off stops the product events. `order.ready` and `order.canceled` keep coming for your own orders.

Before acting on an order event, read the order with View order using the store's token: it gives you the current state, and the delivery may be late, repeated or out of order.

## Report progress #

Update the order with Change order status , using the store's token:

Move the order through `indelivery` and `delivered` (or `cancelled`). The allowed moves are in Order status lifecycle .

Send `tracking_number`, with `tracking_url` and `waybill_url`, to show the shipment's tracking and label on the order. They are saved only when your app is the order's shipping method.

`inventory_address_id` (the warehouse the order ships from) is optional.

An order that is not yours, or a move your app may not make (see the table at the top), returns `403`.

Returned orders follow the return flow, not a status change on the delivered order: see Order status lifecycle .

## Test on a development store #

Activate your app on a development store , place an order with your shipping method, and move it to **Ready** in the store's dashboard. You should receive `order.status.update` for it. For a fulfillment app, turn on **Sync orders** and **Sync products** and check that `order.create` and the product events arrive.

## FAQ #

### I subscribed to `order.ready` but my handler never matches. #

The delivery is named `order.status.update`. Match on that name and check `order_status.code`.

### I receive no order events. #

Check that the order uses your shipping method (last-mile apps hear only about those), that the store activated your app after you picked the events, and that your endpoint answered `2xx` in time. For `order.create`, check that the merchant turned on **Sync orders**.

### Change order status returns 403. #

The order uses another shipping method (for a fulfillment app: the store's local delivery, pickup or manual delivery), or a fulfillment app tried a move other than `new` or `preparing` to `preparing` or `ready`, or the merchant has not turned on **Sync orders**.

### Can I add or remove scopes? #

No. Zid sets a shipping app's scopes from its type.

### Does Zid send me the shipment when an order is ready? #

Zid sends the `order.status.update` event with the whole order. Read what you need from it, or from View order. You do not receive `order.status.update` for status changes your own app made.

Previous

Zid AI Agent Skill

Next

Create your First App
