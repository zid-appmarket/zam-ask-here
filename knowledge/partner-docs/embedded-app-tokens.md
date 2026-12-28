---
# Synced from https://docs.zid.sa/embedded-app-tokens-2535269m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-embedded-app-tokens
title: "Embedded app tokens"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/embedded-app-tokens-2535269m0
tags: [from-docs-site, partner-docs]
language: en
---

> Embedded app tokens - Zid Docs
# Embedded app tokens

Store a token of your choosing for your app's installation on a store, so that your embedded app can recognise the store when the merchant opens it from the Zid dashboard, and clear it again. This is not the OAuth access token and has nothing to do with API authentication.

## What the resource is #

One value per installation of your app on a store. Zid does not generate or check it. When the merchant opens your embedded app from the dashboard, Zid appends the stored value to your app URL as the `token` query parameter, together with `language`. With no stored value, the URL has no `token` parameter.

## Endpoints by job #

Set embedded app token : store or replace the value.

Delete embedded app token : clear it.

For the full design (install, launch, sessions, rotation and uninstall, with a security checklist and troubleshooting), see Build a secure embedded app .

There is no endpoint that reads the stored value back. Keep your own record of what you set.

## Order of calls #

1 .

After the merchant installs your app and you have its access token, generate a random launch token for the store (32 random bytes as URL-safe text).

2 .

Set embedded app token with that value; once it answers 2xx, save a hash of it on your side.

3 .

When your embedded app is opened, match the `token` query parameter against your records.

4 .

To rotate, call Set embedded app token again; to stop passing a value, call Delete embedded app token .

## Rules across the folder #

**The app and store come from the request tokens.** Neither call takes an app or store ID. Your app can set or clear only its own value on the store behind the token. The app must be installed on the store.

**Scope.** Both calls need **Embedded Apps** (Read and Write).

**Status codes.** Delete embedded app token answers **201** with the message "Created successfully" on success. Treat any 2xx as success on both calls. Errors carry the integer `400` in `message.code`; the 400 means the app is not installed on the store. An empty body returns 422.

## Behaviour to expect #

Set answers 201, and sending the same value again also answers 201.

Delete answers 201 "Created successfully", including when no value is stored.

## FAQ #

Is this the token my app uses to call the API?

How do I read the token I stored?

My delete call returned 201 "Created successfully". Did it work?

What happens if I set the same token twice, or delete when none is stored?

Previous

Delete app script

Next

Delete embedded app token
