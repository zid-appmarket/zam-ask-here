---
# Synced from https://docs.zid.sa/customer-events-2566200m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customer-events
title: "Customer events"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customer-events-2566200m0
tags: [from-docs-site, partner-docs]
language: en
---

> Customer events - Zid Docs
# Customer events

`customer.create`, `customer.update`, `customer.merchant.update` and `customer.login`. All four send the same short customer object; read the full customer through Customers when you need more.

## When each event is sent #

Event Sent when

`customer.create` A customer joins the store for the first time: they create an account on the storefront, or the merchant adds them in the dashboard, at a point of sale or through the API.

`customer.update` The customer edits their own profile on the storefront.

`customer.merchant.update` The merchant edits a customer, in the dashboard, through the API, or from an order.

`customer.login` The customer signs in to the storefront. Sent on every sign-in.

Not sent when a customer's tags change, or when a customer who already belongs to the store is added again.

## Payload #

Key Type Meaning

`id` integer The customer ID.

`name` string or null The customer's name in this store.

`email` string or null Their email.

`telephone` string or null Their mobile number.

`gender` string or null Their gender.

`birth_date` string or null Their birth date, as a date and time.

`is_active` integer or null `1` when the customer is active in the store, `0` when not.

`store_id` integer The store's numeric ID (not its UUID).

## FAQ #

How do I get the customer's addresses or tags?

Previous

Category events

Next

Location events
