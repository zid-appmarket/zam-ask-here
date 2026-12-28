---
# Synced from https://docs.zid.sa/payment-events-2566203m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-payment-events
title: "Payment events"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/payment-events-2566203m0
tags: [from-docs-site, partner-docs]
language: en
---

> Payment events - Zid Docs
# Payment events

`payment.failed`: sent when an online payment fails, so you can follow up with the shopper.

## When it is sent #

Payment Sent when `order_id`

Zid Pay at checkout The card or wallet payment fails. null

Zid Pay payment link The payment on an order's payment link fails. Not for a due-payment link. The order

Tamara Tamara approved the order but the authorization fails. The order

Tabby, Emkan, Madfu, MisPay The provider reports a failed payment. null

Other payment methods send no `payment.failed`.

## Payload #

Key Type Meaning

`event` string Always `payment.failed`.

`store_id` integer The store's numeric ID.

`payment_reference_id` string The payment provider's reference for the attempt.

`cart_session_id` string or null The cart the shopper was paying for. Null for a payment link.

`payment_method` string or null For Zid Pay the network, for example `mada`, `visa_mastercard`, `apple_pay` or `stc_pay`; otherwise `tamara`, `tabby`, `emkan`, `madfu` or `mispay`.

`order_id` integer or null Set only when the order already exists (see above).

`failure_reason` string or null The provider's reason.

`occurred_at` string When Zid recorded the failure, ISO 8601 in UTC.

## FAQ #

Can I find the order for a failed checkout payment?

Previous

Order events

Next

Product events
