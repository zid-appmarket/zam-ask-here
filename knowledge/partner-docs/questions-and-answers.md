---
# Synced from https://docs.zid.sa/questions-and-answers-2535310m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-questions-and-answers
title: "Questions and answers"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/questions-and-answers-2535310m0
tags: [from-docs-site, partner-docs]
language: en
---

> Questions and answers - Zid Docs
# Questions and answers

Shoppers can ask questions about a product, and the merchant answers them on the product page. This folder covers listing and moderating questions across the store or for one product, and writing, editing and deleting answers. Product reviews are a separate resource in Reviews .

## Endpoints #

**Questions**

Job Endpoint

List questions across all products, published and unpublished List store product questions

List the questions of one product List product questions

Read one question with its answers Get product question

Add a question (as the merchant), optionally with answers Create product question

Change some fields, for example publish or unpublish Update product question

Replace a question (omitted fields are reset) Replace product question

Delete a question and its answers Delete product question

**Answers**

Job Endpoint

List the answers of a question List question answers

Read one answer Get question answer

Answer a question Create question answer

Edit an answer and republish Update question answer

Edit an answer quietly Replace question answer

Delete an answer Delete question answer

## Order of calls #

**Answer new questions**

1 .

List store product questions with `is_new=true` to find unanswered questions; each item carries the product ID.

2 .

Create question answer . This publishes the question, clears its "new" flag and, for a question from a customer, emails the customer when the plan includes automatic question messages and the merchant has not turned them off.

**Hide a question without deleting it**

1 .

Update product question with `is_published: false` and `Role: Manager`.

## Rules across the folder #

**Headers:** `X-Manager-Token` and `Store-Id`. Live: without `X-Manager-Token` 403 "Authentication credentials were not provided."; without `Store-Id` 401 "No such user". `Authorization` is not checked.

**`Role: Manager` matters for questions under a product:** without it, List product questions returns only published questions, and get, update, replace and delete return 404 for an unpublished question. List store product questions always returns both, and the answer endpoints ignore `Role`.

**Scopes differ:** the question endpoints under a product check no app scope. List store product questions and reading answers need **Products** (Read); writing answers needs **Products** (Read and Write).

**The product ID in answer paths is not checked;** the question ID decides.

**Merchant-written questions:** created with a manager token, a question defaults to `is_owner: true` and published. No email goes out for merchant questions.

**JSON bodies only.**

**Trailing slash:** paths end with `/`.

## Behaviour to expect #

The answer's `user` comes back as an integer (for example `3`) from create, PATCH and PUT, and as a string (`"3"`) from GET, the answer list and the answers nested in List store product questions .

After answering, the question's `is_new` turns `false`.

## FAQ #

Why does List product questions miss questions I can see in the dashboard?

How do I answer without emailing the customer?

Can I answer a question but keep it unpublished?

Why did PUT on a question clear the customer's name?

Why does an answer's user change type, or change to my app's user?

Does deleting the last answer unpublish the question?

Why do the is_published and is_new filters return odd results?

Previous

List product reviews

Next

Create product question
