---
# Synced from https://docs.zid.sa/customer-referrals-2535278m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customer-referrals
title: "Customer referrals"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customer-referrals-2535278m0
tags: [from-docs-site, partner-docs]
language: en
---

> Customer referrals - Zid Docs
# Customer referrals

The store's customer referral program: its settings, the referral codes customers share, the referred orders and the rewards they earn. Referral program explains the program's lifecycle, how codes are issued and revoked, and how referrals differ from referrers.

## Endpoints by job #

**Program**

Get referral program

Create referral program : created inactive.

Update referral program : change settings, activate or deactivate.

Delete referral program : only when inactive.

Get referral program statistics : all-time totals.

**A customer's code**

Create customer referral code : returns the active code or issues one.

Get customer referral code

Revoke customer referral code

Get customer referral profile : code, totals and who referred the customer.

**Activity**

List referrers : one row per customer with a code.

List referrals : one row per order placed with a code.

Get order referral : the referral on one order.

## Common jobs #

**Launch a program.** Create it, activate it with Update (`is_active: true`), then issue codes. See the worked sequence in Referral program .

**Give a customer their code.** Call Create customer referral code with the customer's numeric ID and share `link_url` or `code`. The call is safe to repeat.

**Report on a referrer.** Read Get customer referral profile , then List referrals with `referrer_customer_id` for the individual orders.

## Rules across the folder #

**Headers:** `X-Manager-Token` and `Store-Id`. `Authorization` is not read.

**Scopes:** reads need **Customer Referrals** (Read), writes need **Customer Referrals** (Read and Write).

**Store requirements:** a plan that includes customer referrals, and a merchant user with the dashboard permission to view (reads) or manage (writes) referrals.

**IDs:** `customer_id` is the numeric customer ID from the Customers folder; `order_id` is the numeric order ID, not the order code. A non-numeric ID matches no route and returns an HTML 404.

**Errors** are `{"detail": "..."}` or a map of field names to messages, all with HTTP 400 for validation.

**Decimals** (rates, money totals) are JSON strings.

**Paging:** the two lists use `page` and `page_size` and return `count`, `next`, `previous` and `results`.

**Trailing slash:** call the paths with the trailing slash shown on each page.

## FAQ #

Why does Get referral program return 404?

Why does Get customer referral profile return zeros for a customer who is not in the store?

Why does Create customer referral code return 404?

Is a row in List referrals one referred customer?

Get order referral returns 404 for an order that exists. Why?

Can I get statistics for a date range?

Will the customer be told when I create their code?

Previous

Get wallet analytics

Next

Referral program
