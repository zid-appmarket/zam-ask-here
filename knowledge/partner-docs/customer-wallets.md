---
# Synced from https://docs.zid.sa/customer-wallets-2535281m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customer-wallets
title: "Customer wallets"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customer-wallets-2535281m0
tags: [from-docs-site, partner-docs]
language: en
---

> Customer wallets - Zid Docs
# Customer wallets

A customer wallet holds store credit a customer can spend at checkout in this store, in the store's currency. Credit comes from manual credits and from cashback rules that reward qualifying orders. This folder reads wallets and their history, credits and debits them, manages cashback rules, and reports on the program. Wallets and cashback explains the settings, the balance fields, the rules and which credit and debit routes to use.

## Endpoints by sub-folder #

### Wallets and transactions #

**Read wallets**

List customer wallets : every wallet with balances, pending cashback and next expiry; filter by balance or expiry.

Get customer wallet balance : one customer's balances.

List customer wallet transactions : credits, debits, cashback, checkout redemptions and refunds.

List customer cashbacks : cashback earned on orders, in every status.

Export customer wallets : queue a spreadsheet for the dashboard.

**Move money**

Credit customer wallet and Debit customer wallet : one customer.

Bulk credit customer wallets and Bulk debit customer wallets : the same amount for up to 100 customers.

**Older paths.** Credit, debit, balance, transactions and pending cashbacks also answer under an older path with `/wallet/` in it (for example `/customers/{pk}/wallet/credit/`). They run the same code, are not documented and are due to be removed. Use the paths listed above.

### Cashback rules #

List cashback rules , Get cashback rule

Create cashback rule , Update cashback rule , Delete cashback rule

### Settings and analytics #

**Check whether the program is switched on**

Get customer wallet settings

**Analytics**

Get wallet analytics : store-wide totals.

Get wallet analytics by rule : totals per cashback rule.

## Common jobs #

**Give a customer store credit.** Read Get customer wallet balance , call Credit customer wallet once, and confirm the new entry in List customer wallet transactions . The wallet is created on the first credit.

**Take credit back.** Read the balance and never debit more than `balance`, then call Debit customer wallet .

**Find customers with credit about to expire.** Call List customer wallets with `expiring_in_days`, using the cursor: send `after=` (empty) first, then each `next_cursor`.

**Set up cashback.** Call Create cashback rule . An active automatic rule that overlaps another one is refused. See Wallets and cashback .

## Rules across the folder #

**Headers:** `X-Manager-Token` and `Store-Id`. `Authorization` is not read. Without `Store-Id` the API returns an HTML 403 page, not JSON.

**Scopes:** reads need **Customer Wallet** (Read), writes **Customer Wallet** (Read and Write). Export customer wallets needs **Customer Wallet** (Read) although it is a POST.

**Store requirements:** a plan that includes customer wallets, and a store currency of SAR, AED, QAR, KWD, BHD or OMR. The merchant user behind the token needs the dashboard permission to view or manage wallets.

**Trailing slash:** call every path with the trailing slash shown on its page.

**Customer IDs** are the numeric customer IDs from the Customers folder. The balance and cashback reads do not check that the ID is a customer of the store: an unknown ID returns zeros or an empty list, not 404.

**Not idempotent:** credits and debits take no idempotency key. A repeated request moves money again.

**Paging differs per list:** wallets by `page` / `page_size` (1-100) or by cursor `after`; transactions by `page` / `page_size` with a `total` and no links; cashbacks and cashback rules by cursor (`next` URL), fixed 20 per page.

**Amounts** are numbers in the balance response and decimal strings in the listings, rules and analytics.

## FAQ #

Should I use /customers/{pk}/credit/ or /customers/{pk}/wallet/credit/?

What happens if I debit more than the customer has?

My credit request timed out. Can I retry it?

Bulk credit returned 200. Did everyone get the credit?

Why does List customer wallets return 400 for after=0?

Why does "pending cashbacks" return credited and cancelled records?

How do I download the wallet export?

Why does Get customer wallet balance return zeros for a customer ID that does not exist?

Previous

Remove customer tag

Next

Wallets and cashback
