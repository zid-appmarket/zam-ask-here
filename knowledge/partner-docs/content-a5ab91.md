---
# Synced from https://docs.zid.sa/content-2537157m0
# Do not hand-edit: scripts/sync_docs.py overwrites this file.
# Correct the upstream page instead, then re-run the sync.
id: pd-content-a5ab91
title: "Content"
product: zam
audience: all
status: verified
updated: 2026-12-28
source_url: https://docs.zid.sa/content-2537157m0
tags: [from-docs-site, partner-docs]
language: en
---

> Content - Zid Docs
# Content

The Content section returns what the merchant wrote for shoppers to read: store pages such as "about us", the policy pages, the FAQ, and the blog. It only reads; it does not cover product descriptions or the theme's home sections.

## Choose where to start #

Task Start here The one thing to know

About us, policies, FAQ Get page `faqs` and the policy slugs are special.

Blog categories for a menu or tabs List blog categories The default "all posts" category comes first.

A list of posts, by category or tag List blog posts 404 when the blog is off.

One post with related posts and products Get blog post Takes the post's `slug` or its ID.

## Usual order of calls #

**Pages.** Open a page from the store's menus (in Get store settings ) or from fixed links in your app, then call Get page with its slug:

`faqs` (lower case) returns the store's questions and answers as a list in `content`.

`terms-and-conditions`, `privacy-policy`, `refund-exchange-policy`, `license`, `complaints-and-suggestions` and `loyalty-program-info` return the policies set in the store settings.

Any other value is the slug or ID of a page the merchant wrote.

**Blog.**

1 .

Check `settings.blog.is_enabled` in Get store settings . If it is not `true`, hide the blog.

2 .

List blog categories for the category tabs.

3 .

List blog posts , with `category` set to a category's `slug` for its tab, or `tags` for a tag screen.

4 .

Get blog post with the post's `slug` when the shopper opens it.

## Rules across the section #

**No login needed.** Every call works for guests and logged-in shoppers alike, with the shared `session` cookie; see Requests and sessions .

**Language.** Titles and content come in the language of `Accept-Language`. Product prices in a post's `related_products` come in the currency of the requested market.

**HTML content.** Page and post content is HTML: render it in a web view or an HTML-capable text view. Policy content is cleaned to a safe set of tags.

**Blog switch.** The three blog calls return 404 with a `{"detail": "..."}` body when the merchant has not turned the blog on. Get page does not depend on the blog.

**Blog paging.** The blog lists take `page` and `page_size` (1 to 100, default 24) and return the usual paged shape. Unlike most lists, a `page` or `page_size` that is not a valid number answers `422` instead of falling back to the default; see Responses and errors .

## FAQ #

How do I show the store's FAQ, terms or privacy policy?

Why do the blog calls return 404?

How do I show the posts of one category?

Can a blog post link to products?

Previous

Set delivery location

Next

Get blog post
