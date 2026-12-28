---
# Synced from https://docs.zid.sa/customers-2535283m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customers-26fa73
title: "Customers"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customers-2535283m0
tags: [from-docs-site, partner-docs]
language: en
---

> Customers - Zid Docs
# Customers

The store's customer list: add, update, remove and look up customers. A customer is a Zid-wide account linked to the store by mobile number; Customer accounts explains what each call does to the account and to the store's link. Tagging customers, and managing the store's tags, is in Customer tags ; importing customers from a spreadsheet is in Customer import .

## Endpoints by job #

**Find and read customers**

List customers : filters, sorting, page or cursor pagination, count fields.

List customers (primary data) : a lighter page without tags, city or counts.

Find customer by phone number : one customer by account mobile number.

View customer : one customer with order totals and the five latest orders.

Get customer profile : the full profile with groups, tags, addresses, latest orders in full and loyalty points.

**Add, change and remove**

Add customer : one customer, with business fields on stores that have them.

Add bulk customers : up to 100 customers, name and mobile only.

Update customer : full replacement of the store's details.

Delete customer : removes the customer from the store.

## Common jobs #

**Find or create one customer.** Call Find customer by phone number with the international number. On 404, call Add customer . Keep the returned `id`.

**Sync the whole customer list.** Page through List customers with `after` (cursor) until `next_cursor` is null, or with `page` until you have read `total_customers_count` customers. Never stop on a short page.

**Add many customers from a file.** Use the spreadsheet import, which runs in the background; see Customer import . Without a file, Add bulk customers takes up to 100 customers per request.

## Rules across the folder #

**Headers:** `Authorization` with the app token. These endpoints answer without `X-Manager-Token`, `Store-Id` and `Role`.

**Scopes:** reads accept **Customers** (Read) or **Customers** (Read and Write); every write needs **Customers** (Read and Write). The merchant user behind the token also needs the matching dashboard permission on customers.

**Customer ID** is numeric. A customer of another store is 404, except on Update customer (422 on `customer`). The tag endpoints that take a customer ID behave differently; see Customer tags .

**Mobile numbers** carry the country code; a leading `+` is optional. A local number such as `05…` is refused as invalid.

**Emails** are checked for a domain that accepts mail: `example.com` and similar test domains are rejected with 422.

**Pagination differs per list:** List customers has page and cursor modes and count fields; List customers (primary data) uses `perPage` (camel case, default 20) and has no counts.

## Behaviour to expect #

First page is one short

The first page of List customers (`page=1` or `after=0`) returns one fewer customer than `per_page`; later pages are full and nothing is skipped. Do not treat a short page as the end of the list.

A mobile number you expect to be unused can already have a Zid account; then Add customer links that existing account to the store.

`birth_date` sent as `1990-01-15` comes back as `1990-01-15T00:00:00.000000Z`.

Get customer profile returns the points keys spelt `available_poitns` and `used_poitns`.

Add bulk customers returns `points: null`, while Add customer returns a loyalty record object.

## FAQ #

Why did List customers return 24 customers when I asked for 25?

Why does per_page have no effect on List customers (primary data)?

Why did Add bulk customers return fewer customers than I sent?

Why did Update customer clear the customer's email?

Previous

Customer accounts

Next

Add bulk customers
