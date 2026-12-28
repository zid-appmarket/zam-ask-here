---
# Synced from https://docs.zid.sa/profile-2535322m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-profile-512669
title: "Profile"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/profile-2535322m0
tags: [from-docs-site, partner-docs]
language: en
---

> Profile - Zid Docs
# Profile

Read-only endpoints that describe the merchant user behind a token and that user's store: identity, store details, branding, languages and currencies, operational settings, social links and business (KYC) data. Changing the store's images is in Branding ; nothing else in this folder can be changed through the API.

## What the resource is #

The **user** is the merchant user the token was issued for. For an app token this is the user who authorized the app, who may be a team member rather than the store owner.

The **store** is that user's store. It has a numeric `id` and a `uuid`.

The data is split into narrow reads, each opened by its own scope, plus one full profile that returns all of it under a single scope.

## Which read to use #

You need Use Scope

Which store a token belongs to: IDs, name, contact phone and email, storefront URL, timezone Get store core details Store Core Details (read or read & write)

Logo, cover and icon URLs, button colours, legacy theme Get store branding Store Core Details

Default and enabled languages and currencies Get store languages and currencies Store Core Details

Maintenance mode, login options, setup state, closing schedule Get store operational settings Store Core Details

Social media links Get store social links Store Core Details

Commercial registration, legal names, owner civil ID, certificate links Get store business details Store Business Details

Who authorized the app: name, email, mobile, language Get current user identity Account Identity

Everything above plus roles, permissions, subscription and balances, in one response Get full user and store profile Account

Scopes do not overlap: each scope opens only the endpoints in its row. The Account scope does not open the narrow reads, and holding all the narrow scopes does not open the full profile.

## Rules across the folder #

**Inputs.** None of these endpoints takes a parameter. `Accept-Language` changes translated names (currencies, countries, permissions).

**Envelope.** Every response is wrapped in the usual `status` / `message` envelope with one data key named after the resource (`user`, `store`, `branding`, `localization`, `operations`, `social`, `business`).

**Missing values.** Optional keys are left out when the merchant has saved nothing. In the business details, `store_business_data` holds only the keys that were saved and is `[]` when none were. In branding, `logos` is `[]` when there is no logo, `cover` is null when there is no cover, and `theme` is left out for stores that use only theme-market themes.

**Expired plans.** These reads skip the subscription check, so they still work when the store's plan has expired.

The full profile is sensitive

Get full user and store profile returns the owner's civil ID number and image, certificates, the commercial registration number, and values meant for Zid's own dashboard: a support-chat user hash, a signed support-chat token for the merchant user, an analytics dashboard token and a payment gateway public key. Do not log the response, store it whole, or show those fields to anyone. Ask for the narrow scopes instead when they cover your need. The full profile is also slow to build, and reading it can save default values on the store, so do not poll it.

## Behaviour to expect #

For an app token, Get current user identity returns the user who authorized the app, such as the store owner.

In Get store business details , `civil_id` and `maroof_number` come back as numbers and `commercial_registration_number_activation` as the string `"1"`.

Get store branding returns full image URLs, unlike the upload endpoints in Branding , which return only a file name.

## FAQ #

How do I find out which store an access token belongs to?

My app has the Account scope. Why does Get store core details return 401?

Is the user returned by Get current user identity the store owner?

Can I get the owner's commercial registration without the full profile?

Why is English missing from the store's languages?

Can I change the store's name, contact details or languages through the API?

Previous

Overview

Next

Get current user identity
