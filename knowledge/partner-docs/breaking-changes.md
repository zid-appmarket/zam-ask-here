---
# Synced from https://docs.zid.sa/breaking-changes-2536707m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-breaking-changes
title: "Breaking Changes"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/breaking-changes-2536707m0
tags: [from-docs-site, partner-docs]
language: en
---

> Breaking Changes - Zid Docs
# Breaking Changes

# Migration Notes: Syntax & Template Renames (Copyable Markdown) #

Syntax changes

For syntax differences between Twig and Jinja, see:

Twig to Jinja

Jinja Basics

## Templates Renamed #

Some template names were **standardized to use underscores** instead of dashes.

Old (Twig) New (Jinja)

`shipping-and-payment.twig` `shipping_payment.jinja`

`404.twig` `404_not_found.jinja`

`products-questions.twig` `questions.jinja`

Account templates

Zid's storefront provides the account pages. A theme can still override `account_profile.jinja`, `account_orders.jinja`, `account_wishlist.jinja`, `loyalty_program.jinja` and `address_form.jinja`: see Overridable Templates . `account_addresses.jinja` is a legacy template: see Legacy Templates .

## Templates renamed #

#### Some template names now use underscores instead of dashes #

`shipping-and-payment.twig` is now `shipping_payment.jinja`

`404.twig` was renamed to `404_not_found.jinja`

`account-addresses.twig` was renamed to `account_addresses.jinja`

`account-profile.twig` was renamed to `account_profile.jinja`

`account-orders.twig` was renamed to `account_orders.jinja`

`account-wishlist.twig` was renamed to `account_wishlist.jinja`

`products-questions.twig` was renamed to `questions.jinja`

### Global variables #

`window.zid.store` is deprecated. You can use `window.zid `instead.

Auth state has been simplified, now you can use `window.isAuthenticated` and `window.isGuest` to check the auth state of a user.

## Variables #

`product.unavailable` is deprecated. You can use `not product.in_stock` instead.

using `request.query` is deprecated. Use `session.query_params`.

Previous

Twig to Jinja

Next

Store Settings Mapping
