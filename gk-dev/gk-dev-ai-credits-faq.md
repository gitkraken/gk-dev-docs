---
title: GitKraken AI Credits FAQ
description: "Find out how GitKraken AI credits work, what the individual and organization credit limits cover, and when your organization needs credit add-ons."
post_date: "2026-06-11 14:31:05"
post_excerpt: "Find out how GitKraken AI credits work, what the individual and organization credit limits cover, and when your organization needs credit add-ons."
product: "GitKraken.dev"
content_type: "faq"
audience: "all"
plan_required: "all"
status: "GA"
last_verified: "2026-12"
feature: "AI Credits"
git_hosts: [n/a]
integrations: []
hosted_variant: cloud
role_required: [all]
llms_include: true
tags: [ai-credits, ai-usage, credit-add-ons, byok, pricing, faq]
taxonomy:
    category: gk-dev
custom_fields:
    nav_category: "gk-dev-ai-credits-faq"
    home_group: "sections"
    home_order: 60
    card_icon: "coins"
    card_color: "blue"
    card_description: "How AI credits, limits and credit add-ons work"
    nav_label: "GitKraken AI Credits FAQ"
    nav_order: 70
    nav_parent: ""
    page_type: "content"
    rank_math_description: "Find out how GitKraken AI credits work, what the individual and organization credit limits cover, and when your organization needs credit add-ons."
---

<kbd>Last updated: December 2026</kbd>

GitKraken AI features use credits, drawn from your individual AI credit limit or your organization's AI credit limit. When both run out, your organization can purchase more credits as credit add-ons. For organization and role management, see [Organization Management](/gk-dev/gk-dev-organization/).

***
## Why are we switching from tokens to credits?

Credits are a single, customer-facing unit that reflects the value of the work performed. Tokens were a technical artifact that forced customers to think in model internals to predict cost. With newer AI features that vary widely in compute (agent runs, long-running operations), a credit-based view is both simpler to understand and more accurately tied to what we deliver.
---

## What exactly is a credit?

A credit is a unit of work. Its size depends on the model used, the length of the request, the complexity of the operation, and how much context the feature pulled in.
---

## How many credits equal one old token?

There is no fixed conversion. The relationship between tokens and credits depends on several factors that change by request — model, length, operation type, context size. Any single number would be misleading.
---

## Is there a formula for how many credits an action uses?

No single formula applies. The credits an action uses depend on the model, the type of operation, and the context size, and GitKraken adjusts these rates as models and features change. To see what you have used, open [AI usage](https://gitkraken.dev/account#ai-usage) in GitKraken.dev.

---

## Will my usage change month-to-month?

Yes, more visibly than before. Credits track usage, and usage varies. You’ll see your credit consumption move with how you use AI features, and the type of usage.
---

## What Models are being used?

We route different operations to different models based on what’s best suited to the task.
---

## What is an individual AI credit limit?

The individual AI credit limit is used for user-specific AI actions, like composing commits, explaining changes, and other AI functions generally used by individual users.
---

## What is an Organization AI credit limit?

The organization AI credit limit is used for non-user-specific AI actions, like automations. In some cases, this limit may be used to cover user actions by users that have exhausted their personal credit limit.
---

## What if I run out of AI credits mid-cycle?
If your personal credit limit runs out before your next refresh, Gitkraken will start pulling from the organization’s overall available credit limit. If that limit is exhausted, then additional credits can be purchased by your organization as credit add-ons.
---

## What are credit add-ons?
Credit add-ons are additional AI credits your organization can purchase on top of its plan allotment. They’re useful when your team consistently reaches its credit limit before the next refresh. Add-on credits are pooled into the organization’s overall available credit limit and are drawn on once the plan’s included credits are exhausted. Add-on credits can only be purchased by Owners, Admins, or Billing Contacts.
---

## Will the credit cost of a given action change later?
Yes, the cost of specific operations may be adjusted as the underlying models and features evolve.
---

## How much do credits cost.
For a breakdown of pricing for credits, please see our [Pricing page](https://www.gitkraken.com/pricing) for details.
---

## Why do features cost credits in addition to the AI model?

Some AI features have an additional cost added aside from the AI cost due to value added as part of the feature functionality 
---

## Why do my GK-provided credits get utilized when I am using my own BYOK provider/model?

While the processing of requests is handled directly by your provider when using BYOK, GitKraken still utilizes a smaller amount of GK Credits for using our built-in AI features (eg: commit message generation, conflict resolution) due to the value of the feature-functionality we are providing. We are not charging for any token or processing usage, but rather for utilizing the functional IP we've built.

> **Note:** GitKraken does not intercept or receive any sensitive information as part of this process. We receive basic function telemetry that we use to determine how many GK Credits to utilize for each instance of usage.

---