---
# Synced from https://docs.zid.sa/app-scripts-2535267m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-app-scripts
title: "App scripts"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/app-scripts-2535267m0
tags: [from-docs-site, partner-docs]
language: en
---

> App scripts - Zid Docs
# App scripts

Register your app's JavaScript file on a store's storefront, keep it up to date, remove it, and manage your app's event scripts. The script file itself is hosted by you; Zid only loads it.

For how scripts and snippets run on the storefront, the event data your code receives, and troubleshooting, see Storefront scripts and events . Most apps add their code with Storefront snippets in the Partner Dashboard instead.

## What the resource is #

An **app script** is a URL of a JavaScript file, served over HTTPS, that the storefront loads. An app can have **one script per store**. Each script has a numeric `script_id`, a `status` and a `version`.

**Status.** `2` is published and loaded on the storefront. `0` is waiting for Zid's review and is not loaded. Scripts from partners Zid has marked as trusted are published at once; everyone else's wait at `0` until Zid reviews them.

**Event scripts** (`purchase_event` and the other `*_event` fields) belong to your app, not to a store. A change made with any store's token applies to every store that has the app.

## Endpoints by job #

**Script on this store**

List app scripts

Create app script

Update app script

Delete app script

## Order of calls #

**Add your script to a store**

1 .

List app scripts . If it is empty, go on; if your script is there, you are done or need to replace it.

2 .

Create app script with `url`. Keep `script_id`.

3 .

Read `status` in the response: `2` means it is live; `0` means it waits for Zid's review.

**Point the store at a new script URL**

1 .

List app scripts to get `script_id`.

2 .

Delete app script .

3 .

Create app script with the new `url`.

Update app script does not change the URL, even when you send one.

## Rules across the folder #

**The app comes from the token.** No call names an app or store. Your app sees and changes only its own script on the store behind the token; scripts other apps registered on the same store are never listed and cannot be touched.

**Scope.** Every route needs **Extra Addons** (Read and Write), including the list: there is no read-only scope.

Updating is not a refresh

For a partner that is not trusted, every successful Update app script , even one with an empty body, puts the script back to `status` `0`, which takes it off the storefront, and sends a review request email to Zid's app review team. The script is not loaded again until Zid publishes it.

For trusted partners an update publishes the script and raises `version` by one.

**Event scripts.** On Create app script the events you send are merged with the saved ones. On Update app script , sending at least one `*_event` field replaces all of them: events you leave out are removed. Sending none leaves them alone. In both cases `head_scripts.status` in the response says whether they were applied, sent for review or refused. Do not send event fields from a development store unless you mean to change them for every store.

**Response shapes.** Create and update return the script object itself, without the usual `status` / `message` wrapper. Create answers 200, not 201. Errors put the integer `400` in `message.code`. In the create response `version` is null; the list returns it as a string such as `"1.000"`.

**Deletes always succeed.** Delete app script answers 200 with the same message whether or not a script was removed, including for a wrong ID. List the scripts afterwards to confirm. Event scripts are not affected by a delete.

## Behaviour to expect #

A new script from an untrusted partner is created with `status` `0`, `version` null and `head_scripts` null. The list then shows it with `version` `"1.000"`.

A second create on the same store returns 400 "The store is already associated with a script from this app".

Deleting returns 200 and empties the list; deleting the same ID again also returns 200.

Update app script returns 422 for a non-HTTPS `url`, and 400 when the store has no script from your app.

## FAQ #

My script was created but does not load on the storefront. Why?

How do I change the URL of my script?

Should I call Update app script after each deploy of my JavaScript?

I changed purchase_event with one store's token. Why did other stores change too?

Can I register two scripts for my app on one store?

Previous

List add-on purchases

Next

Create app script
