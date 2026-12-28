---
# Synced from https://docs.zid.sa/app-integration-2535266m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-app-integration
title: "App integration"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/app-integration-2535266m0
tags: [from-docs-site, partner-docs]
language: en
---

> App integration - Zid Docs
# App integration

The App integration section covers how your app plugs into a store it is installed on: the storefront script, the store's subscription to your app and its add-on purchases, the token passed to your embedded dashboard app, and the store's OneSignal push settings. Installing an app, OAuth and webhooks are covered elsewhere; see Manage webhooks for webhooks.

## Choose where to start #

Task Start here The one boundary to know

Load your JavaScript on the storefront, set event scripts App scripts One script per app per store. For an untrusted partner, every update takes the script off the storefront until Zid reviews it again.

Check a store's plan, bill usage, see add-on purchases App subscription The newest subscription is returned even when it has ended (`expire`). Charge refusals answer 401.

Recognise the store when your embedded app is opened from the dashboard Embedded app tokens The value is yours and cannot be read back.

Save the keys used for OneSignal push notifications Push notification settings The settings belong to the store and are shared with every app that has the scope.

## Usual order of calls #

Right after a merchant installs your app:

1 .

Get subscription details to learn the plan and whether it is active.

2 .

Set embedded app token if your app opens inside the Zid dashboard.

3 .

List app scripts , then Create app script if your app needs storefront code.

4 .

Create the webhooks you need with Create webhook .

## Identity and relationships #

**The app is always taken from the token.** No endpoint in this section takes an app ID. You see and change only your app's data on the store behind the token.

**Two exceptions are shared.** Event scripts belong to your app across all stores, so a change made on one store applies to every store. OneSignal settings belong to the store, so every app with the scope shares them.

**IDs.** App script `script_id` is numeric. Usage-based charges are UUIDs. Add-on purchases carry the add-on's ID.

## Credentials and scopes #

Which header each service checks, and what each failure looks like, is explained in Credentials and headers .

Every endpoint page lists `Authorization` and `X-Manager-Token`. Requests without `Authorization` return 401.

Folder Scope

App scripts **Extra Addons** (Read and Write), for reads too

App subscription **Subscriptions** (Read) for the two reads; **Subscriptions** (Read and Write) for charges

Embedded app tokens **Embedded Apps** (Read and Write)

Push notification settings **OneSignal Notifications** (Read and Write), for reads too

Several folders have no read-only scope: reading app scripts or OneSignal settings needs the same scope as writing them.

## Work that finishes later #

Work What the call returns How to confirm it

A script from an untrusted partner, created or updated The script with `status` `0` It is loaded only after Zid reviews it. Check `status` with List app scripts until it is `2`.

Event scripts sent for review `head_scripts.status` in the create or update response The response says whether they were applied, sent for review or refused.

A usage-based charge The charge The merchant is emailed and pays later. Read the pending and settled charges with Get subscription details .

## FAQ #

How do I know if a store is still paying for my app?

Can my app read or change another app's script or settings on the same store?

Why does a change on one store affect my app on every store?

Why does a 401 not always mean my token is bad?

Which calls in this section contact Zid staff or the merchant?

Can I tell when Zid has approved my script?

Next

Overview
