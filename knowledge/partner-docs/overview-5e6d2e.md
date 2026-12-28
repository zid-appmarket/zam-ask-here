---
# Synced from https://docs.zid.sa/overview-2566435m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-overview-5e6d2e
title: "Overview"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/overview-2566435m0
tags: [from-docs-site, partner-docs]
language: en
---

> Overview - Zid Docs
# Overview

Your app can run its own code on the storefront of every store that installs it: to add a tracking pixel, show a widget, or react when a shopper views a product, adds to cart or buys. This section explains how, what your code receives, and what to check when it does not run.

## Three ways to run code on the storefront #

Head or body snippet Event snippet Script file

**What it is** HTML (usually a `<script>` tag) printed into every page JavaScript that runs when a storefront event happens, with that event's data One JavaScript file you host, loaded on every page

**Where you set it** Partner Dashboard: your app's **General settings** → **Storefront snippets** Partner Dashboard, same place Merchant API: Create app script , with each store's token

**Applies to** Every store with your app Every store with your app The one store whose token you used

**Use it for** Loading your library, a pixel base code, a widget Sending product views, cart changes, checkouts and purchases to your service A file you change often without a new review, per store

Most tracking apps use both kinds of snippet: a **Document head** snippet loads their library, and event snippets send each event to it.

## Before you start: the Extra Addons scope #

Your app must have the **Extra Addons** scope (`third_js_write`), **Read and Write**, to add snippets or script files. In your app's **General settings**, under **Scopes** → **App addons**, set **Extra Addons** to **Read and Write** and save. Without it, the **Storefront snippets** form is disabled and the App scripts endpoints are refused. You cannot remove the scope while your app still has snippets.

## Where your code runs #

**Pages:** every page of the store's theme, and Zid's own checkout and order confirmation (thank-you) pages.

**Stores:** every store that has your app installed. Before your app is published, that means the stores you installed it on, such as your development stores .

**Themes:** stores on Theme Market themes and stores on older themes both run your snippets, with small differences noted on each page. The wishlist event, for example, exists only on Theme Market themes.

**Not in mobile apps' native screens.** A store's mobile app shows its own screens; see Tracking and storefront events for how apps reproduce the events there.

## Review #

While your app is not yet published, saved snippets apply straight away and are reviewed with the app. Once it is published, every change goes to Zid's review first, and stores keep the current version until it is approved. Details, and how long a change takes to appear, are in Add scripts and snippets .

## In this section #

Page Read it to

Add scripts and snippets Add, change and remove snippets in the Partner Dashboard, or a script file through the API

Storefront events Know when each event fires and exactly what your snippet receives

Store context in JavaScript Read the shopper, the store, the language, country and currency, and the page type, without parsing the address

Troubleshooting Find out why a snippet or script does not run, or an event is missing

## FAQ #

### Can I add a snippet to only one store? #

No. Snippets belong to your app and apply to every store that has it. For per-store code, use a script file through the Merchant API, or read the store in your code (see Store context in JavaScript ).

### Can my snippet react to a category page view or a product tap in a list? #

No. Only the six events in Storefront events have snippet locations.

### Do I need a script file if I use snippets? #

No. A **Document head** snippet can load your library from your own server, and it applies to every store at once.

Previous

App events

Next

Add scripts and snippets
