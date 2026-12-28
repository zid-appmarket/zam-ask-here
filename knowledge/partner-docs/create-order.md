---
# Synced from https://docs.zid.sa/create-order-2535295m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-create-order
title: "Create order"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/create-order-2535295m0
tags: [from-docs-site, partner-docs]
language: en
---

> Create order - Zid Docs
# Create order

Create an order for the store in one call, for example from a sales channel your app connects. Two endpoints: one checks a payload, the other creates the order. Changing an order after it is created is in Orders .

## What the resource is

Create order builds a cart from the products, attaches the customer, the address, the shipping method and the payment method, and confirms the checkout. The result is a normal store order with source `api`.

- **Products** are given by SKU and must be enabled products of the store.

- **Customer** is matched by mobile number; a new customer is created when none has that number.

- **Shipping method and address** are applied only when at least one product requires shipping.

- **Payment method** must be one of the store's methods of type prepaid, payment link, bank transfer or direct (cash on delivery counts as direct).

## Endpoints by job

- Validate order request : checks field rules, mobile numbers, SKUs and stock, and that the shipping and payment methods belong to the store. Creates nothing.

- Create order : runs every check, including the cart and checkout rules, and creates the order.

## Order of calls

- Read the IDs you will send: payment methods with List payment methods , delivery options with List delivery options .

- Validate order request with the exact body you will send. It always needs `shipping_method`, even for a cart with nothing to ship.

- Create order with the same body. Keep the order `id` from the response.

- View order when you need the order again.

## Rules across the folder

- Scope: **Order Create** (Read and Write), and no other scope is accepted on either endpoint.

- The validate call works with only the `Authorization` header.

- For app tokens the order's source is always `api`, whatever you send.

- A 200 from validate is not a promise: currency, coupon, city name, inventory location, payment-link options and the cart and checkout rules are checked only by Create order.

WARNING

A failed Create order can still create a customer

The customer is matched or created before checkout runs, so a Create order call that fails can still have linked or created a customer.

## Behaviour to expect

- Cash on delivery (`zid_cod`) passes validate, but Create order refuses it with 400 "Please choose the payment method." when nothing in the cart needs shipping.

- A courier shipping method with no zone for the address passes validate and fails at create with 400 "No zone service entry for shipping method ".

- Both endpoints refuse a UK test-range mobile number as not valid.

- `customer_comment` comes back in both the order's `customer_note` and `customer.note`.

## FAQ

Validate checks only part of the rules. Shipping zones, cash-on-delivery rules, currency, coupons and the checkout itself are checked only by Create order . Treat validate as an early check for field and catalogue errors.

No. Checkout refuses cash on delivery when no product in the order requires shipping. Use a bank transfer, payment link or prepaid method instead. See Create order .

Use a payment-link payment method and send `payment_method.payment_link_configs` with `expiryDateTime`. The order is created with a pending payment and the link is sent to the customer. For an order that already exists, use Create order payment link .

No order is created, but the customer may already have been created or linked by mobile number, because that happens before checkout. Retrying with the same mobile number reuses that customer. See Create order .

Only through the mobile number: the customer with that number is used, or a new one is created. There is no customer ID input. See Create order .

On stores with that setting on, an order that needs no shipping and is paid is moved to `delivered` about two minutes after it is created. See Order status lifecycle .

Previous

Send order payment link

Next

Create order
