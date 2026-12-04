---
title: Security Information for GitKraken.dev
description: "Check what data GitKraken.dev collects for each cloud service, where it is stored, how it is encrypted, and how to request a SOC 2 report."
post_date: "2024-09-20 00:56:35"
post_excerpt: "Check what data GitKraken.dev collects for each cloud service, where it is stored, how it is encrypted, and how to request a SOC 2 report."
product: "GitKraken.dev"
content_type: "security"
audience: "admin"
plan_required: [all]
cloud_only: true
status: "GA"
last_verified: "2026-03"
feature: "Security Information"
git_hosts: [n/a]
integrations: []
role_required: [all]
llms_include: true
tags: [security, encryption, data-collection, soc-2, tls, aes-256]
taxonomy:
    category: gk-dev
custom_fields:
    nav_category: "gkdev-accounts-and-licenses"
    nav_label: "Security Information"
    nav_order: 60
    nav_parent: "gkdev-accounts-and-licenses"
    page_type: "content"
    card_icon: "shield-lock"
    card_color: "red"
    card_description: "What GitKraken.dev collects and how it is encrypted and stored"
    rank_math_description: "Check what data GitKraken.dev collects for each cloud service, where it is stored, how it is encrypted, and how to request a SOC 2 report."
---

<kbd>Last updated: March 2026</kbd>

GitKraken.dev encrypts all data in transit (TLS) and at rest (AES-256). This applies to GitKraken cloud organizations only; On-Premise deployments manage data locally. SOC 2 reports are available for Business and Enterprise customers through the [Trust Center](https://trust.gitkraken.com/).

***

## What data does GitKraken.dev collect and how is it secured?


| Service | What information are we collecting | How is this information secured in the transfer| Where is this information stored | How is this information secured in storage |
| --- | --- | --- | --- | --- |
| Workspaces/Insights | Repo meta-data issues/PR’s | Encrypted with TLS | MongoDB Atlas | Encrypted at rest (AES-256) |
| Teams & Users | Repo-relative file paths, number of lines changed, name of branch currently checked out, first commit SHA of the repository | Encrypted with TLS | MongoDB Atlas | Encrypted at rest (AES-256) |
| Subscriptions | Billing info: lastFour, name, type (credit card, paypal, ach...), zip, country, creditCard type (mastercard, visa...) | Encrypted with TLS | MongoDB Atlas | Encrypted at rest (AES-256) |
| Launchpad | Storing meta-data for issues/pull-requests/URLs | Encrypted with TLS | Postgres (RDS) | Encrypted at rest (AES-256) |
| Cloud Patches | Info related to the patch (repo name/URL/provider/base branch name/etc.) + the patch content itself. | Encrypted with TLS | Patch info is stored in a Postgres database, patch content is stored in AWS S3. | SSE-S3, which uses 256-bit Advanced Encryption Standard (AES-256) |

## How to request a SOC 2 report
GitKraken and its tools are SOC 2 certified. To request a copy of the SOC 2 report, visit the [Trust Center](https://trust.gitkraken.com/) to start the request process. An MNDA (Mutual Non-Disclosure Agreement) is required before the report can be shared. Any member of a Business or Enterprise organization can initiate the request.

> **Note:** SOC 2 reports are only available for Business and Enterprise customers.
