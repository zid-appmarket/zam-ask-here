---
# Synced from https://docs.zid.sa/abandoned-cart-events-2566198m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-abandoned-cart-events
title: "Abandoned cart events"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/abandoned-cart-events-2566198m0
tags: [from-docs-site, partner-docs]
language: en
---

> Abandoned cart events - Zid Docs
# Abandoned cart events

`abandoned_cart.created` and `abandoned_cart.completed`. See Abandoned carts for reading carts through the API.

## When each event is sent #

Event Sent when

`abandoned_cart.created` A signed-in customer leaves a cart without ordering. Sent about 10 minutes after the cart was first tracked, once per cart.

`abandoned_cart.completed` A cart that was announced as abandoned turns into an order, at least an hour after it was recorded as abandoned. When the order follows sooner, the cart stops counting as abandoned and nothing is sent.

Carts are tracked only for signed-in customers. No event is sent for guest carts, empty carts, draft orders, reseller carts or Apple Pay quick checkouts.

## Payload #

Both events send the same object.

Key Type Meaning

`id` string (UUID) The abandoned cart.

`url` string The link that takes the customer back to the cart.

`store_id` string (UUID) The store's UUID (customer events send the numeric ID instead).

`session_id`, `cart_id` string The cart. Both hold the same value.

`order_id` integer or null The order made from the cart; null on `abandoned_cart.created`.

`phase` string How far the customer got: `new`, `login`, `shipping_address`, `shipping_method`, `payment_method`, `verification`, `completed`.

`customer_id` integer The customer.

`customer_name`, `customer_email`, `customer_mobile` string or null The customer's contact details.

`city_id` integer or null The shipping city, when chosen.

`products_count` integer Lines in the cart.

`reminders_count` integer Reminders sent so far.

`cart_total` number The cart total, in the cart's currency.

`cart_total_string` string The total formatted with its currency.

`created_at`, `updated_at` string UTC, `YYYY-MM-DD HH:MM:SS`.

## FAQ #

Do I get abandoned_cart.created for every cart?

Previous

Overview

Next

Category events
