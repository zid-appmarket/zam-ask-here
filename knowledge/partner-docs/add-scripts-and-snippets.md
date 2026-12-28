---
# Synced from https://docs.zid.sa/add-scripts-and-snippets-2566436m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-add-scripts-and-snippets
title: "Add scripts and snippets"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/add-scripts-and-snippets-2566436m0
tags: [from-docs-site, partner-docs]
language: en
---

> Add scripts and snippets - Zid Docs
# Add scripts and snippets

Add your app's code to merchants' storefronts with **Storefront snippets** in the Partner Dashboard, or with a script file through the Merchant API. What each one is: Overview .

## 1. Give your app the Extra Addons scope #

In the Partner Dashboard (https://partners.zid.sa), open your app from **Apps** → **All Apps**, go to its **General settings** tab, and under **Scopes** → **App addons** set **Extra Addons** to **Read and Write**. Save the scopes.

Without this scope (`third_js_write`) the **Storefront snippets** form stays disabled, Zid refuses snippet changes, and the App scripts endpoints answer with an error. Merchants see the scope on the install screen. Explain why you need it in **Why does your app need these scopes?**.

## 2. Add a snippet #

Scroll down the same **General settings** tab to **Storefront snippets** and click **Add snippet**.

Fill in the dialog:

Field What to enter

**Snippet name** A name for you, up to 100 characters. Merchants do not see it

**Location** Where the code runs (see below)

**store.id** Click it to insert `{{store.id}}` at the cursor. Zid replaces it with the store's ID (a UUID) on each store

**Snippet code** Up to 50,000 characters

Location Runs Code format

**Document head** In `<head>` of every page HTML: wrap JavaScript in `<script>` tags

**Document body** At the end of `<body>` of every page HTML: wrap JavaScript in `<script>` tags

**Purchase event**, **Start checkout event**, **Add to cart event**, **Remove from cart event**, **Add to wishlist event**, **Product details event** When that event happens, with its data Plain JavaScript, **no** `<script>` tags. The dashboard checks the syntax

What an event snippet receives, and the rules it must follow so it does not break other apps' snippets, are in Storefront events .

Click **Add snippet**. The snippet appears in the list as a draft:

## 3. Save #

Click **Save snippets**. Nothing is applied until you do. An app can have up to 10 snippets; to change or remove one, use its edit or delete button, then **Save snippets** again.

What happens next depends on whether your app is published:

Your app After you save

**Not published yet** (draft, in development) The snippets apply at once to the stores that have the app installed, such as your development stores. Zid reviews them with the app when you submit it

**Published or hidden** The change waits for review. Send it from the **Publish** tab with **Send changes for review**. Stores keep the current snippets until Zid approves. While it waits, the section shows **Changes under review** and you can **Withdraw changes**

You receive an email when Zid approves or rejects the change. A rejection also shows in the dashboard as **Your last changes were rejected**, with the reviewer's note.

## When a change appears on the storefront #

Stores do not pick up a change the moment it is saved or approved: store settings are cached. Allow up to 30 minutes on stores with Theme Market themes, and up to 24 hours on stores with older themes. Test on a development store after that time, with a fresh page load.

## A script file through the Merchant API #

To load a file you host on one store, call Create app script with that store's token and an `https://` URL. The rules are in App scripts ; in short:

One script per app per store, with a `status`: `0` waiting for Zid's review (not loaded), `2` published, `3` rejected. Scripts of some partners are published at once, without review. You are not emailed when the status changes: check it with List app scripts .

Zid adds `?v=<version>&store=<store id>&vitrin=true` to your URL on Theme Market themes, so give a URL **without** a query string of its own.

Update your file in place on your server; do not call Update app script after each deploy.

The script is loaded with `async`, so do not rely on it running before or after the theme's code.

The App scripts endpoints also accept event fields (`purchase_event` and the others). They write the same events as the dashboard's event snippets, and both run. Keep your event code in one place, preferably the dashboard.

## FAQ #

### The Storefront snippets form is greyed out. #

Your app does not have the Extra Addons scope. Set it to **Read and Write** under **Scopes** → **App addons** and save the scopes.

### The dashboard says my event snippet is not valid JavaScript. #

Remove the `<script>` tags: event locations take plain JavaScript. Only **Document head** and **Document body** take HTML.

### Can I use `{{customer.id}}` or other placeholders? #

Only `{{store.id}}` is supported. To know the shopper, read it in your code: see Store context in JavaScript .

### I saved my snippets but the store does not run them. #

See Troubleshooting .

Previous

Overview

Next

Storefront events
