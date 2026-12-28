---
# Synced from https://docs.zid.sa/customers-2535275m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customers-5b0ca8
title: "Customers"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customers-2535275m0
tags: [from-docs-site, partner-docs]
language: en
---

> Customers - Zid Docs
# Customers

The Customers section covers the store's customer list (add, update, remove, look up, import), customer tags, customer wallets and cashback, and the customer referral program. Loyalty points are in the Marketing section; orders placed by a customer are in the Orders section.

## Choose where to start #

Task Start here The one boundary to know

Add, update, remove or find customers Customers A customer is a Zid-wide account linked to the store by mobile number. Adding a number that already has an account links that account; removing a customer only removes the link. See Customer accounts .

Import customers from a spreadsheet Customer import The import runs in the background and does not return customer IDs.

Tag a customer; list, rename or delete the store's tags Customer tags A customer has at most 10 tags, and a tag used in a customer group's filters cannot be deleted.

Read balances, credit or debit wallets, manage cashback rules Customer wallets Credits and debits are not idempotent: a repeated request moves money again. See Wallets and cashback .

Run a referral program and issue referral codes Customer referrals A new program is created inactive; activate it before issuing codes. See Referral program .

## Usual order of calls #

1 .

Find or create the customer: Find customer by phone number , then Add customer if there is no match. Keep the numeric customer `id` from the response.

2 .

Read the customer with View customer or, for the full picture, Get customer profile .

3 .

Use the same customer `id` in the other folders: tags ( Add customer tag ), the wallet ( Get customer wallet balance ) and referrals ( Get customer referral profile ).

4 .

For many customers at once, use Add bulk customers (up to 100 per request) or Import customers (a spreadsheet, processed in the background).

## Identity and relationships #

**Customer ID** is a number. It identifies the customer's Zid account, so it is the same ID in every folder of this section and on orders. The customer endpoints only answer for customers linked to the token's store; some wallet and referral reads do not check the link and return zeros for an ID that is not a customer of the store (see each folder overview).

**Mobile number** is how Zid matches a customer to an existing account. Send it with the country code. See Customer accounts .

**Tag IDs**, **cashback rule IDs**, **referral program and code IDs** are UUIDs and belong to one store.

**Order IDs** in wallet transactions, cashback records and referral orders are the numeric order ID, not the order code.

## Two kinds of endpoint #

The section is served by two services, and they differ in headers, errors and paging:

Customers, Customer import and Customer tags Wallets and Referrals

Headers needed `Authorization` only; without it, 401 `X-Manager-Token` and `Store-Id`; `Authorization` is not read. Without either, 403

Error body `{status, message: {...}}` envelope `{"detail": ...}` or a field map; some auth failures are an HTML 403 page

Paths No trailing slash End with a slash, as written on each page

Rate limit Per-app limit, 429 Not limited by the per-app limit

## Credentials and scopes #

Folder Scopes

Customers, Customer import, Customer tags **Customers** (Read) to read, **Customers** (Read and Write) to write

Customer wallets **Customer Wallet** (Read) to read, **Customer Wallet** (Read and Write) to write

Customer referrals **Customer Referrals** (Read) to read, **Customer Referrals** (Read and Write) to write

Other requirements:

**Customers, Customer import, Customer tags:** dashboard permissions on customers. Import customers needs **Customers** (Read and Write).

**Customer wallets:** the store's plan includes customer wallets, the store currency is SAR, AED, QAR, KWD, BHD or OMR, and the merchant user has the dashboard permission to view or manage wallets.

**Customer referrals:** the store's plan includes customer referrals, and the merchant user has the dashboard permission to view or manage referrals.

Which header each service checks, and what each failure looks like, is explained in Credentials and headers .

## Work that finishes later #

**Customer import** runs in the background; see Customer import . Import customers returns a job ID only: the API does not report progress, per-row results or the new customer IDs. Look the customers up afterwards.

**Wallet export** is queued by Export customer wallets and delivered through the store's exports in the dashboard. The API cannot fetch the file.

**Wallet analytics** are cached for up to 5 minutes.

## Related webhooks #

Webhook subscriptions accept the customer events `customer.create`, `customer.update`, `customer.login` and `customer.merchant.update`. Subscribe with Create webhook .

## FAQ #

Which headers do I send?

Is the customer ID in wallets and referrals the same as in the customer endpoints?

Why does a wallet or referral read return 403?

Why do I get an HTML page instead of JSON on a wallet call?

Can a referral reward be paid into the customer's wallet?

How do I get the IDs of customers I imported from a file?

Can I set a customer's wallet balance or loyalty points when importing?

Can my app manage customer groups?

Next

Customer accounts
