---
# Synced from https://docs.zid.sa/store-2535317m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-store-1becee
title: "Store"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/store-2535317m0
tags: [from-docs-site, partner-docs]
language: en
---

> Store - Zid Docs
# Store

The Store section covers the store itself and the merchant user behind a token: profile and store details, the store's images, the enabled payment methods and the VAT configuration. Products, orders, shipping methods and the theme are in their own sections.

## Choose where to start #

Task Start here The one boundary to know

Identify the store and user behind a token; read store details, branding, languages and currencies, operations, social links or business (KYC) data Profile Each read accepts only its own scope. The full profile returns sensitive data; prefer the narrow reads.

Replace the cover or icon, remove a logo Branding Uploads return a file name, not a URL; read the URL from Get store branding . Uploading a logo is not available through the API yet.

See how customers can pay; read the VAT rate and switches Payments and tax Read only. In the payment options list one ID can appear several times, and VAT percentages are fractions (`0.15`).

## Usual order of calls #

1 .

Right after installation, call Get store core details to learn the store's numeric `id` and `uuid`, and Get store languages and currencies for its default language and currency.

2 .

Read only what your app needs from the other narrow reads in Profile .

## Identity and relationships #

A token belongs to one merchant user and one store. For an app token, the user is the one who authorized the app, who may be a team member. Nothing in this section takes a store or user ID as input.

The store has a numeric `id` and a `uuid`. Image URLs use the UUID: `https://media.zid.store/<store uuid>/<file name>`.

Payment method IDs are numeric and also appear in the payment options list, once per option.

## Credentials and scopes #

Which header each service checks, and what each failure looks like, is explained in Credentials and headers .

Folder Headers the pages require What happens without them Scope

Profile, Branding, Payments and tax `Authorization` and `X-Manager-Token` Without `Authorization`: 401. Per endpoint: Account Identity, Account, Store Core Details (read or read & write), Store Business Details, Payments, Vats

Store Core Details read & write is needed for every Branding write; the read scope opens only the reads. The merchant user also needs permission to manage the store identity.

A missing scope on the account reads returns 401.

The account and profile reads skip the subscription check, so they work on a store whose plan has expired.

## Work that finishes later #

Everything in this section takes effect in the same call.

## FAQ #

Which call tells me what store I am connected to?

Where does my app read the store's currency?

Do I need the full profile to get the store's logo and contact details?

What store settings can my app change through this section?

Are there webhooks for changes in this section?

Next

Overview
