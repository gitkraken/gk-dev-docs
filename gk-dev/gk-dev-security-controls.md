---
title: Security Controls & Cloud Patch Configuration in GitKraken.dev
description: "Security Controls in GitKraken.dev let your organization limit GitKraken AI features and providers, and keep Cloud Patches in your own AWS S3 bucket."
post_date: "2024-07-23 20:03:31"
post_excerpt: "Security Controls in GitKraken.dev let your organization limit GitKraken AI features and providers, and keep Cloud Patches in your own AWS S3 bucket."
product: "GitKraken.dev"
content_type: "security"
audience: "admin"
plan_required: "Advanced, Business, Enterprise"
role_required: "Owner, Admin, Billing Contact"
cloud_only: true
status: "GA"
last_verified: "2026-03"
feature: "Security Controls"
git_hosts: [n/a]
integrations: [anthropic, azure, deepseek, github-copilot, google, hugging-face, mistral, ollama, openai, openai-compatible, openrouter, xai, aws-s3]
llms_include: true
tags: [security-controls, ai-features, ai-providers, api-keys, cloud-patches, aws-s3, self-hosted]
taxonomy:
    category: gk-dev
custom_fields:
    nav_category: "gk-dev-security-controls"
    home_group: "sections"
    home_order: 40
    card_icon: "shield-lock"
    card_color: "red"
    card_description: "AI feature access, AI provider enforcement and self-hosted Cloud Patches"
    nav_label: "Security Controls & Cloud Patch Configuration"
    nav_order: 50
    nav_parent: ""
    page_type: "content"
    rank_math_description: "Security Controls in GitKraken.dev let your organization limit GitKraken AI features and providers, and keep Cloud Patches in your own AWS S3 bucket."
---

<kbd>Last updated: March 2026</kbd>

GitKraken.dev provides centralized security controls for organization Owners, Admins, and Billing Contacts to manage AI feature access, enforce AI provider restrictions, and configure Cloud Patch storage. These settings apply across all GitKraken products used by organization members.

***

## Quick Start

To manage AI features and provider access:

1. Sign in at [gitkraken.dev](https://gitkraken.dev?source=help_center&product=gitkraken_dot_dev) as an Owner, Admin, or Billing Contact.
2. Navigate to **Settings > Security Controls > AI Features** to enable or disable GitKraken AI features for all organization members. Requires an Advanced or higher plan.
3. To restrict which AI providers are permitted, go to **Settings > Security Controls > Enforce AI providers** (Business or higher plans required).
4. Enable the toggle, then configure each provider: allow it, block it, or enforce a specific API key and endpoint URL.

To self-host Cloud Patches on your own AWS S3 bucket:

1. Create an S3 bucket and apply the GitKraken-supplied bucket policy.
2. Enter your bucket name, access key ID, secret access key, and AWS region under **Settings > Security Controls > Cloud Patches**.
3. Test the connection and save.

***

## GitKraken AI Features

GitKraken AI features can suggest code or perform smart actions to improve your workflow. These features may require sending code snippets to GitKraken AI or third-party providers.

If these features don’t align with your organization's security policies, you can control access across your organization.

### Manage AI Feature Access

To enable or disable GitKraken AI features for all organization members:

- Go to **Settings > Security Controls > AI Features**
  - Requires [owner, admin, or billing contact](/gk-dev/gk-dev-organization/#roles)
  - Available on [Advanced or higher plans](https://www.gitkraken.com/pricing)

<figure>
  <img src="/wp-content/uploads/administration-and-security-controls.png" srcset="/wp-content/uploads/administration-and-security-controls@2x.png" alt="GitKraken AI feature toggle in Security Controls">
  <figcaption style="color:#888;text-align:center">Organization-level toggle for GitKraken AI features</figcaption>
</figure>

### Enforce AI Providers

Organizations on Business or higher plans can enforce restrictions on which AI providers are allowed across GitKraken products. This ensures compliance with your data policies.

To configure provider-level controls:

1. Go to **Settings > Security Controls > Enforce AI providers**.
2. Enable the toggle to display supported providers.
3. For each provider, you can:
   - Enable: Allow team members to use the provider’s models.
   - Disable: Block the provider completely.

For the following marked* providers, you can also:
   - Set an API Key: Enforce the use of your key.
   - Add a Custom URL (requires a key): Restrict access to a specific endpoint.

| Provider | Custom API Key | Custom URL | Notes |
|---|---|---|---|
| Anthropic | Yes | Yes | |
| Azure | Yes | Yes | |
| DeepSeek | No | No | Enable or disable only |
| GitHub Copilot | No | No | Enable or disable only |
| GitKraken AI | No | No | Enable or disable only |
| Google | Yes | Yes | |
| Hugging Face | Yes | Yes | |
| Mistral | Yes | Yes | |
| Ollama | Yes | Yes | |
| OpenAI | Yes | Yes | |
| OpenAI compatible | Yes | Yes | |
| OpenRouter | No | No | Enable or disable only |
| xAI | No | No | Enable or disable only |

<figure>
  <img src="/wp-content/uploads/enforce-ai-providers.png" srcset="/wp-content/uploads/enforce-ai-providers@2x.png" alt="AI provider settings showing API key and URL fields">
  <figcaption style="color:#888;text-align:center">Example of AI provider configuration fields</figcaption>
</figure>

> **Note:** Providers marked with an asterisk (\*) support setting a custom API key and URL.
>
> These settings apply across all GitKraken products used by your organization.

***

## Cloud Patches

Allow developers in your organization to create Cloud Patches that can be shared with others. Cloud Patches are encrypted Git patch files that GitKraken can store in GitKraken-managed or customer-managed storage. Security controls on this page are available for GitKraken cloud organizations only. On-Premise plans manage security settings locally.

> **Use GitKraken-managed storage** when your organization does not have specific data residency or compliance requirements for patch files.
> **Use customer-managed AWS S3** when your company policies require that patch data remain on infrastructure you control. Self-hosted Cloud Patches require a Business or Enterprise plan.

If this setup is not feasible, please contact our <a href="https://www.gitkraken.com/contact" target="_blank">customer success team</a>.

### Self-Host Cloud Patches with AWS S3

Configure your GitKraken organization to store Cloud Patches on your own infrastructure.

#### What you need to self-host Cloud Patches

- An AWS account with S3 access
- Admin permissions to apply bucket policies
- GitKraken Business or Enterprise plan

#### How to configure AWS S3 for Cloud Patches

1. **Create an S3 bucket** and give it a meaningful name (e.g., `gitkraken-cloud-patches`).
2. **Apply the GitKraken-supplied bucket policy** using the UI template.
3. **Enter your AWS credentials** into GitKraken:
   - Bucket name
   - Access key ID
   - Secret access key
   - AWS region
4. **Test the connection** and save your configuration.

<figure>
  <img src="/wp-content/uploads/gkd-self-hosted-bucket.png" class="img-bordered center help-center-img" alt="AWS S3 bucket permissions configuration">
  <figcaption style="color:#888;text-align:center">AWS S3 permissions screen for GitKraken Cloud Patches</figcaption>
</figure>

> **Warning:** GitKraken encrypts all Cloud Patches, even when self-hosted. Only users with access to the patch link and repository permissions can view contents.

***

## Next Steps

- [Learn how to use Cloud Patches](/gk-dev/gk-dev-home/#cloud-patches-pro)
- [Manage Org Roles](/gk-dev/gk-dev-organization/#roles)
- [Explore GitKraken.dev Support Home](/gk-dev/gk-dev-home/)
