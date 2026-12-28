---
# Synced from https://docs.zid.sa/customer-accounts-2535628m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-customer-accounts
title: "Customer accounts"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/customer-accounts-2535628m0
tags: [from-docs-site, partner-docs]
language: en
---

> Customer accounts - Zid Docs
# Customer accounts

A Zid customer is one account shared by every Zid store, identified by mobile number. A store does not own the account; it holds a link to it, with its own copy of the customer's details. This page explains what each customer endpoint does to the account and to the store's link, and how guest and business customers fit in.

## Account and store link #

Zid account Store link

Identified by Customer `id` (numeric), mobile number The same customer `id`, within one store

Shared with other stores Yes No

Holds The account's mobile number and the customer's own details The name, email, mobile, city, gender, birth date, type and business fields this store keeps, plus the customer's tags in this store

Created through the API by Add customer, Add bulk customers or Import customers, when no account has that mobile number Add customer, Add bulk customers or Import customers

Removed by Not possible through the API Delete customer

## What each endpoint does #

Endpoint Zid account Store link

Add customer Reused if an account already has this mobile number; otherwise created. Created. 409 if the number is already linked to the store.

Add bulk customers Same as Add customer, per item. Created per item. Numbers already in the store are skipped silently; 409 only when every item was skipped. Always `individual`.

Import customers Same as Add customer, per row. Created per row. A row whose number is already in the store fails, or updates the existing link when `override` is true.

Update customer Gender and birth date are copied to the account. The name is copied only when the account has no name yet. Replaced in full: omitted `email`, `gender` and `birth_date` are cleared. 409 if the new mobile belongs to another customer of the store.

Delete customer Kept. Removed. The customer then returns 404 on View customer, Find customer by phone number and a second Delete.

## Worked sequence #

1 .

Find customer by phone number with the full international number. A 404 means the number is not linked to this store, not that no Zid account has it.

2 .

If not found, Add customer . The response's `id` may be an account that already existed in other stores; its account email may appear in `email` even if you sent none.

3 .

Change the store's details with Update customer , sending the whole record each time.

4 .

To stop treating the person as a customer of this store, Delete customer . Adding the same number again later creates a fresh link to the same account; the store details from before are not restored.

## Guest customers #

Zid keeps built-in system "guest" customers that stand in for shoppers without an account. They are never returned by List customers or List customers (primary data) , but the list's count fields include them. This is the likely reason the first page of List customers comes back one row short.

## Business and individual customers #

Whether a store can have business (B2B) customers depends on its plan.

Stores whose plan includes business customers Other stores

Add customer `type` is required and validated; `business_name` and `commercial_registration` are required for `business`. `type: business` is refused with 403; the customer is saved as `individual` and the tax and registration numbers are ignored. Send `type` anyway.

Add bulk customers Always `individual`. Always `individual`.

Import customers The file must have a `Type` column. `Name` and `Phone` columns are enough.

Update customer Business fields are saved, and cleared when omitted. Business fields are not saved.

List customers Business customers are listed. Business customers are not listed.

The API has no field that says which kind of store it is. One sign: an import file without a `Type` column is refused with 400 "Uploaded file doesn't match file import sample" on stores that have business customers.

## What cannot be changed later #

The account itself: the API cannot delete a Zid account or change its login mobile number. Update customer changes the number the store holds, but Find customer by phone number still matches the account's number.

## FAQ #

I added a new customer and got back someone with an email I never sent. What happened?

Does deleting a customer delete their Zid account?

Why does Find customer by phone number not find a customer whose number I just changed?

Why does the referrers list still show the customer's old name after I updated it?

Can I add a business customer on any store?

Why is email an empty string instead of null?

Previous

Overview

Next

Overview
