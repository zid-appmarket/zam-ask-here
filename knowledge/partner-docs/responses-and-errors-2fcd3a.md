---
# Synced from https://docs.zid.sa/responses-and-errors-2537306m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-responses-and-errors-2fcd3a
title: "Responses and errors"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/responses-and-errors-2537306m0
tags: [from-docs-site, partner-docs]
language: en
---

> Responses and errors - Zid Docs
# Responses and errors

Two services sit behind the Merchant API, and each formats its responses its own way. This page shows both formats, how lists are paged, and what each status code means. Each endpoint page documents its own response and error bodies; this page is for writing one client that reads them all.

## Which format an endpoint uses #

Endpoints Format

Paths under `/v1/managers/` (orders, customers, marketing, shipping, store, app, webhooks) Zid envelope: `status` and `message`

Products, inventory, categories, blogs, customer wallets and referrals Plain bodies; errors as `detail` or as field errors

Credentials and headers lists the two families endpoint by endpoint.

## Zid envelope (`/v1/managers/…`) #

A successful read returns `"status": "object"` with the data under a named key, plus a `message` object:

```
` {
"status" : "object" ,
"order" : { "id" : 12345 , "..." : "..." } ,
"message" : { "type" : "object" , "code" : null , "name" : null , "description" : null }
} `
```

An action that returns no record answers `"status": "success"`. An error answers `"status": "error"` with the reason in `message`:

```
` {
"status" : "error" ,
"message" : {
"type" : "error" ,
"code" : "APP_PERMISSIONS_PENDING_APPROVAL" ,
"name" : "AppInstallConsentPending" ,
"description" : "Permissions pending merchant approval."
}
} `
```

Validation errors return `422`. Most use `"status": "validation_error"` and list the fields in `message.validations`; some endpoints use a second shape, `{"code": "validation_errors", "message": "...", "payload": [...]}`. Both list each field with its messages:

```
` {
"status" : "validation_error" ,
"message" : {
"type" : "validation_errors" ,
"code" : "..." ,
"name" : "..." ,
"description" : "..." ,
"validations" : [ { "field" : "email" , "errors" : [ "The email must be a valid email address." ] } ]
}
} `
```

Each endpoint page shows which validation shape it uses. `code` and `name` are stable; `description` and the field messages follow `Accept-Language`, so show them to people but do not branch on them.

## Plain bodies (products and similar) #

Successful responses are the record or list itself, with no envelope. Errors come in three shapes:

**`{"detail": "..."}`** for authentication, permission, not-found and rate-limit errors. The text follows `Accept-Language`.

**Field errors** for validation, with status `400` (not `422`): an object keyed by field name, each with a list of messages, for example `{"price": ["..."], "variants.0.sku": ["..."]}`. Errors that belong to no single field are under `non_field_errors`. A few endpoints return a plain list of messages instead.

**An HTML page** for some `403` refusals that happen before the API runs, usually a missing or wrong `X-Manager-Token` or `Store-Id`. Treat any `403` that is not JSON that way.

## Lists and paging #

Each list endpoint states its paging parameters, defaults and maximum page size; they differ between endpoints. The common patterns:

Pattern Request How to know you are done

Numbered pages (`/v1/managers/…`) `page` and `per_page` Stop when you have read the total the response reports, or a page comes back empty. A short page does not always mean the end

Numbered pages (products and similar) `page` and `page_size` (default 10, maximum 100 unless the page says otherwise) `next` is null. A page past the end returns `404`

Cursor First call without a cursor, then the cursor or `next` URL from each response The cursor or `next` is null

Follow the endpoint page's stop rule rather than counting on full pages.

## Status codes #

Status Meaning What to do

`200`, `201`, `204` Success Read the body the endpoint page documents

`301` Path called without its final `/` (products and similar) Fix the path; do not follow the redirect for writes

`400` Validation (products and similar), or the action is not allowed in the record's current state Read the field errors or the message; read the record's state

`401` Token missing, expired or revoked, or a required scope missing (`/v1/managers/…`) Check the message: refresh only for an expired token. See Scopes and permissions

`403` Not allowed: scope not approved, plan feature, inactive subscription, dashboard permission, or a missing manager token Do not retry; see Scopes and permissions

`404` The record does not exist in this store, or a page past the end Check `Store-Id` and the ID

`409` Duplicate, where the endpoint page says so Read the existing record

`422` Validation (`/v1/managers/…`) Fix the fields listed; do not resend unchanged

`429` Rate limit Wait; see Rate limits

`5xx` Error on Zid's side Retry reads later. For a write the outcome is unknown: read the record before sending again

Branch on status and code, never on text

Messages are translated and can change. Decide what to do from the HTTP status, then `message.code` on `/v1/managers/…` endpoints, and use the text only for logs and people.

## FAQ #

Why do product endpoints return 400 for a bad field when orders return 422?

My product call failed with 400 but detail is empty. Where is the error?

Why did I get a 200 HTML page instead of a JSON error?

Can I get error messages in English?

Previous

Rate limits

Next

Scopes and permissions
