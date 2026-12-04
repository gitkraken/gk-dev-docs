---
title: GitKraken Accounts and Licenses FAQ
description: "Get answers about GitKraken trials, account ownership transfers, invoices, payment options, and what happens when a subscription expires."
post_date: "2024-09-20 00:56:35"
post_excerpt: "Get answers about GitKraken trials, account ownership transfers, invoices, payment options, and what happens when a subscription expires."
product: "GitKraken.dev"
content_type: "faq"
audience: "all"
plan_required: "all"
status: "GA"
last_verified: "2026-04"
feature: "Accounts and Licenses"
git_hosts: [n/a]
integrations: []
hosted_variant: cloud
role_required: [all]
llms_include: true
tags: [faq, licenses, billing, ownership, invoices, purchase-order, student-pack, ai-credits]
taxonomy:
    category: gk-dev
custom_fields:
    nav_category: "gkdev-accounts-and-licenses"
    home_group: "paths"
    home_order: 40
    entry_role: "Questions"
    entry_title: "Accounts and licenses FAQ"
    entry_desc: "Answers about licenses, billing, ownership and AI credits"
    nav_label: "FAQ"
    nav_order: 80
    nav_parent: "gkdev-accounts-and-licenses"
    page_type: "content"
    card_icon: "help-circle"
    card_color: "blue"
    card_description: "Common questions about accounts, licenses and billing"
    rank_math_description: "Get answers about GitKraken trials, account ownership transfers, invoices, payment options, and what happens when a subscription expires."
---

<kbd>Last updated: April 2026</kbd>

GitKraken accounts are email-based and apply across GitKraken Desktop, GitLens, GitKraken CLI, and GitKraken.dev. For organization and role management, see [Organization Management](/gk-dev/gk-dev-organization/).

***

## GitKraken automatically put me in a trial. Is there a way to use the app without the trial?

All new GitKraken accounts automatically begin a 14-day trial of all paid features.

If you plan to use the free version, simply let the trial expire—GitKraken will revert to the free plan.

If you have questions, please [contact our sales team](https://www.gitkraken.com/sales-inquiries).

***

## I just subscribed but I still see FREE in the lower right corner.

First, navigate to [gk.dev](gitkraken.dev), then select the dropdown in the top left and select your licensed organization.

<figure>
  <img src="/wp-content/uploads/gk-dev-org-select.png" class="help-center-img center img-bordered">
  <figcaption style="text-align: center; color: #888;">Select your default organization on gk.dev</figcaption>
</figure>

Then sign out, and back in to the GitKraken Desktop client.

To do so, navigate to:
<em class='context-menu'><i class="fa fa-bars"> </i>  <i class='fa fa-caret-right'></i> Sign into a different account</em>

***

## Can I transfer account ownership?

Yes. If you're the `Owner` of a <strong>Paid</strong> subscription, you can [transfer ownership](/gk-dev/gk-dev-organization/#transfer-ownership) to another user from [gitkraken.dev/settings/organization](https://gitkraken.dev/settings/?source=help_center&product=gitkraken_dot_dev).

<figure>
  <img src="/wp-content/uploads/gk-dev-transfer-owner.gif" class="help-center-img center img-bordered">
  <figcaption style="text-align: center; color: #888;">Transfer ownership screen in GitKraken.dev</figcaption>
</figure>

***

## How do I transfer ownership if I only have a single license?

First, add the new user as a [Billing Contact](/gk-dev/gk-dev-organization/#roles)—this doesn’t consume a license. Then transfer ownership.

***

## Do I need a license to manage users?

Licensed <kbd>Owner</kbd> or <kbd>Admin</kbd> users can manage others. An unlicensed <kbd>Billing Contact</kbd> can view, add, or remove general users.

The <kbd>User</kbd> role does not have permissions to edit users.

***

## Can I pay using a Purchase Order?

For GitKraken Pro, Advanced, and Business plans, we accept only credit card payments. Purchase orders are accepted for [GitKraken On-Premise or On-Premise Serverless](https://gitkraken.com/pricing). [Contact our sales team](https://www.gitkraken.com/sales-inquiries) for more info.

***

## When are invoices sent?

Invoice copies are emailed immediately to the purchaser (Owner or Billing Contact) from `accounting@gitkraken.com`. You can also download them from your [Billing History](https://gitkraken.dev/subscription/history?source=help_center&product=gitkraken_dot_dev).

***

## I'm a single-user. What should I enter in the Organization/Company field?

Use a value of your choice—common options include "Personal" or "Self".

***

## Where is my license key?

Your license is email-based. There is no key. All licenses are managed at [gitkraken.dev](https://gitkraken.dev/?source=help_center&product=gitkraken_dot_dev). Any added users receive an activation email.

***

## Can I use GitKraken Pro on multiple computers?

Yes! Your license is tied to your email address, not to a specific device.

***

## What happens when my subscription expires?

Your GitKraken Desktop will revert to the free version. You won’t lose any data, but private repos will be inaccessible, and you’ll have access to only one [profile](/gitkraken-desktop/profiles/).

If you're using the Serverless client, the app locks upon expiration until a new license file is applied.

***

## I need my credit card info removed after purchase.

Please [contact our accounting team](https://www.gitkraken.com/billing-issues?source=help_center&product=gitkraken_dot_dev). Most requests are completed within one business day.

***

## I've consumed all my weekly tokens in 1 commit message generation, why?

AI credits are consumed based on the size of the content sent to the AI provider, not the number of actions you take. A single commit message generation against a large diff — many modified files, or very large files — can consume a significant portion of your weekly allotment in one request.

To reduce consumption:

- Generate commit messages on smaller, more focused changesets.
- Avoid re-running generation on the same diff; each attempt counts against your allotment.
- If you regularly work on large changesets, [upgrade your plan](https://gitkraken.dev/subscription?source=help_center&product=gitkraken_dot_dev) to increase your weekly credit allotment.

You can review your remaining credits, the per-feature breakdown, and the reset date at [gitkraken.dev/account#ai-usage](/gk-dev/gk-dev-account/#view-your-ai-usage).

***

## My Student Plan is not activating. 

Please follow these instructions exactly, [Student Pack Activation](https://help.gitkraken.com/gk-dev/gk-dev-student-pack/). Skipping a step or not activating the account as outlined can fail to attach the benefits. 

## I have reached out to Support regarding my Student Benefits and have not received a response. 

While we try to get to everyone who reaches out, a response is not guaranteed to all users. This includes any users who are on Student and Community plans. We encourage all users to engage in our community and utilize our self service resources.