---
# Synced from https://docs.zid.sa/push-notification-settings-2535270m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-push-notification-settings
title: "Push notification settings"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/push-notification-settings-2535270m0
tags: [from-docs-site, partner-docs]
language: en
---

> Push notification settings - Zid Docs
# Push notification settings

Read and save the store's OneSignal push-notification settings: the keys the platform uses to send push notifications through OneSignal. Sending notifications and other store settings are not part of this folder.

## What the resource is #

A list of settings in the `one_signal` namespace, each with a numeric `id`, a `key` and a `value`. The platform itself reads `app_id`, `app_key` and `one_signal_auth_key` when it sends push notifications; other keys can be saved and are returned, but nothing on the platform was found to read them.

The settings belong to the **store, not to your app**. The merchant and every app with the same scope read and overwrite the same keys, and nothing records which app wrote a value.

## Endpoints by job #

List OneSignal settings

Create or update OneSignal settings

## Order of calls #

1 .

List OneSignal settings to see what is saved, including values another app or the merchant set.

2 .

Create or update OneSignal settings with all your keys in one request.

## Rules across the folder #

**Scope.** Both endpoints need **OneSignal Notifications** (Read and Write); there is no read-only scope.

**Upsert by key.** A key that exists is overwritten in place and keeps its `id`; a new key is created. All items in a request are saved together or none is. The response lists only the settings you sent; keys you did not send are unchanged.

**No delete.** A saved key cannot be removed through the API.

**One request, not one per key.** Every successful save clears and rebuilds the store's caches.

**Do not send `code`.** The namespace is fixed; an item with `code` is rejected with 422.

**Encryption.** `is_encrypted: true` stores the value encrypted, and both endpoints then return the ciphertext. The list does not say which values are encrypted.

Do not encrypt the keys the platform reads

The platform reads `app_id`, `app_key` and `one_signal_auth_key` as stored, without decrypting them. Saved with `is_encrypted: true`, they stop push notifications from working.

## Behaviour to expect #

The list has no `is_encrypted` flag.

Sending the current values back unchanged (without `is_encrypted`) returns only the settings sent, and a list afterwards is identical, with the same `id`s.

## FAQ #

Can another app see the OneSignal keys my app saved?

How do I update one key without touching the others?

Should I set is_encrypted for the REST API key?

How do I remove a key I no longer need?

Previous

Set embedded app token

Next

Create or update OneSignal settings
