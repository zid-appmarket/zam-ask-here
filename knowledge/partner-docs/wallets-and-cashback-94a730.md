---
# Synced from https://docs.zid.sa/wallets-and-cashback-2537240m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-wallets-and-cashback-94a730
title: "Wallets and cashback"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/wallets-and-cashback-2537240m0
tags: [from-docs-site, partner-docs]
language: en
---

> Wallets and cashback - Zid Docs
# Wallets and cashback

How customer wallet funds and cashback reach an ERP, and what an integration that credits or debits wallets must get right. The program itself (settings, cashback rules, analytics) is explained in Wallets and cashback in the Customers section.

**In short:** Zid is the system of record for wallet funds. Post movements as journal entries, never mirror a balance, and never blindly retry a credit or debit.

## Two different things #

Store credit is a real, API-manageable balance on Zid, and it reaches an ERP as two very different things. Keep them apart:

**Wallet management:** crediting and debiting a customer's balance, reading balances and transactions, and configuring cashback rules, through the Customer wallets endpoints.

**Wallet redemption at checkout** is a cart mechanism. It reaches you as the `wallet_redemption` line of `payment.invoice[]` and, on orders placed since mid-October 2026, as a `customer_wallet` entry in each line's `discounts`, spread across the lines before VAT. Older orders may have no line entry, so their line totals do not add up to the order total: the invoice breakdown is authoritative; see Discounts, coupons and bundle offers .

**Headers and scopes.** Send `X-Manager-Token` and `Store-Id`; `Role` is not needed (see Credentials, scopes and the install journey ). Reads need **Customer Wallet** (Read), writes **Customer Wallet** (Read and Write).

## Endpoints #

All paths are under `https://api.zid.sa/v1/customer-wallets/`.

`GET customers/`: List customer wallets

`GET customers/{customer_id}/balance/`: Get customer wallet balance

`POST customers/{customer_id}/credit/`: Credit customer wallet

`POST customers/{customer_id}/debit/`: Debit customer wallet

`POST customers/bulk-credit/` and `POST customers/bulk-debit/`: Bulk credit customer wallets , Bulk debit customer wallets

`GET customers/{customer_id}/transactions/`: List customer wallet transactions

`GET customers/{customer_id}/pending-cashbacks/`: List customer cashbacks (cashback in every status: pending, credited, cancelled)

`POST customers/export/`: Export customer wallets

`GET` and `POST cashback-rules/`, `GET`, `PUT` and `DELETE cashback-rules/{id}/`: List cashback rules , Create cashback rule , Get cashback rule , Update cashback rule , Delete cashback rule

`GET analytics/` and `GET analytics/by-rule/`: Get wallet analytics , Get wallet analytics by rule

`GET settings/`: Get customer wallet settings

## What an ERP integration has to get right #

**Four balance figures, not one.** A balance response carries `total_balance` (including funds on hold), `balance` (available to spend), `held_balance`, `currency`, and `pending_cashback` (earned but not yet credited). Decide which one your general ledger posts and which one your support screens show: the same distinction as available and on-hand stock in Products, variants and stock .

**Credits can expire.** A credit accepts an optional `expires_at`. Expiring store credit is a liability with a date on it; if your ERP has no concept of expiry, record the date anyway so the write-back is auditable.

**`amount` comes back as a string while you write it as a number.** The credit and debit responses return `amount` as a string, and the listings, rules and analytics return decimal strings; only the balance response uses numbers. Parse to decimal at the boundary, as with refunds in Returns, credit notes and refunds .

**Bulk adjustments cap at 100 customers per call** and are applied per customer, so a bulk call can partially succeed. It answers 200 with each customer under `succeeded` or `failed`: reconcile from the response (`failed_count`), never from your request.

**A debit cannot exceed `balance`.** Read the balance first. The single debit has no dedicated error for an amount the wallet cannot cover; the bulk debit lists such a customer under `failed`.

**Do not mirror balances.** Zid is the system of record for wallet funds. Post movements (credits, debits, redemptions seen on invoices) as journal entries; never run a parallel balance that can drift. Correct a mistaken credit with a debit of the same amount, and the other way round: there is no route to reverse a transaction.

Credit and debit are not idempotent

`amount` must be greater than zero, and the response returns a `transaction_id`. A credit can be saved even when the response is a timeout or a `5xx`: read the balance and List customer wallet transactions before retrying, or the customer is credited twice. Store the `transaction_id` against your ERP document.

403 that is not a scope problem

Two store requirements also return 403: the store's plan must include customer wallets, and the store's currency must be a GCC currency (`SAR`, `AED`, `QAR`, `KWD`, `BHD`, `OMR`). A correctly scoped app on a store outside these is refused. Detect this at install and disable the feature in your UI rather than retrying.

**Older paths.** Older `customers/{id}/wallet/<action>/` paths still answer for backward compatibility but are due to be removed. Build only on the paths above.

## FAQ #

Which balance should my ERP post?

My credit request timed out. Can I send it again?

Where do I see the wallet amount a customer spent on an order?

Why does every wallet call return 403 on one merchant's store?

Previous

Discounts, coupons and bundle offers

Next

Marketplace orders
