---
title: Connect GitHub, GitLab, Bitbucket, and Azure DevOps to GitKraken.dev
description: "Connect GitHub, GitLab, Bitbucket, Azure DevOps, or a self-hosted provider to GitKraken.dev to use Launchpad, Workspaces, and Cloud Patches."
post_date: "2024-07-23 20:03:31"
post_excerpt: "Connect GitHub, GitLab, Bitbucket, Azure DevOps, or a self-hosted provider to GitKraken.dev to use Launchpad, Workspaces, and Cloud Patches."
product: "GitKraken.dev"
content_type: "integration"
audience: "all"
plan_required: "all"
integrations: ["GitHub", "GitLab", "Bitbucket", "Azure DevOps"]
status: "GA"
last_verified: "2026-03"
feature: "Integrations"
git_hosts: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, bitbucket-data-center, azure-devops, azure-devops-server]
hosted_variant: cloud
role_required: [all]
llms_include: true
tags: [integrations, github, gitlab, bitbucket, azure-devops, personal-access-token, self-hosted, oauth]
taxonomy:
    category: gk-dev
custom_fields:
    nav_category: "gk-dev-integrations"
    home_group: "sections"
    home_order: 10
    card_icon: "plug-connected"
    card_color: "purple"
    card_description: "Connect GitHub, GitLab, Bitbucket, Azure DevOps and self-hosted providers"
    nav_label: "Connect Integrations"
    nav_order: 20
    nav_parent: ""
    page_type: "content"
    rank_math_description: "Connect GitHub, GitLab, Bitbucket, Azure DevOps, or a self-hosted provider to GitKraken.dev to use Launchpad, Workspaces, and Cloud Patches."
---

<kbd>Last updated: March 2026</kbd>

Connect integrations on GitKraken.dev to use features like Launchpad, Workspaces, and Cloud Patches. Supported integrations include GitHub, GitLab, Bitbucket, Azure DevOps, and self-hosted options. Connecting an integration is available on all plans and does not require an admin role.

***

## Quick Start

**For cloud providers (GitHub, GitLab.com, Bitbucket.org, Azure DevOps):**

1. Go to [gitkraken.dev/settings/integrations](https://gitkraken.dev/settings/integrations?source=help_center&product=gitkraken_dot_dev).
2. Under **Add Integration**, select your provider.
3. Authenticate with your provider account and approve access when prompted.

**For self-hosted or server-based providers (e.g., GitHub Enterprise):**

1. Under **Add Integration**, select your self-hosted service.
2. Enter the **Host Domain**.
3. Click **Generate a token on {service}** to open a pre-filled Personal Access Token (PAT) creation page on your provider.
4. Create the PAT, paste it into GitKraken.dev, and click **Connect**.

To access repositories owned by a GitHub organization, you must request organization approval from GitHub after connecting. Once connected, open Launchpad or create a Workspace to begin working with your repositories.

***

## Supported integrations

| Provider | Type | Auth Method | PAT Required |
|---|---|---|---|
| GitHub | Cloud | OAuth | No |
| GitLab.com | Cloud | OAuth | No |
| Bitbucket.org | Cloud | OAuth | No |
| Azure DevOps | Cloud | OAuth | No |
| GitHub Enterprise | Self-hosted | Personal Access Token | Yes |
| GitLab Self-Managed | Self-hosted | Personal Access Token | Yes |
| Bitbucket Data Center | Self-hosted | Personal Access Token | Yes |
| Azure DevOps Server | Self-hosted | Personal Access Token | Yes |

> **Use a cloud integration** when your repositories are hosted on the provider's cloud service (e.g., github.com, gitlab.com).
> **Use a self-hosted integration** when your organization runs its own server instance (e.g., GitHub Enterprise Server behind a firewall). Self-hosted integrations require an Advanced or higher plan.

***

## How to Connect an Integration

Go to the <a href="https://gitkraken.dev/settings/integrations?source=help_center&product=gitkraken_dot_dev" target="_blank">Integrations page</a> in GitKraken.dev. See the [Quick Start](#quick-start) for step-by-step instructions for both cloud and self-hosted providers.

<figure>
  <img src="/wp-content/uploads/gkd-integrations-20260317.png" class="center img-bordered help-center-img" alt="Connecting GitHub and GitLab integrations in GitKraken.dev">
  <figcaption style="color:#888;text-align:center">Integration settings page on GitKraken.dev</figcaption>
</figure>

> **Note:** To access repositories owned by a GitHub organization, organization approval is required. [Request organization approval](https://help.github.com/articles/requesting-organization-approval-for-your-authorized-applications/).

***

## What’s Next?

Once connected, you can:
- Use [Launchpad](/gk-dev/gk-dev-home/#launchpad-your-daily-git-dashboard) to track PRs and issues.
- Organize repos into [Workspaces](/gk-dev/gk-dev-home/#workspaces-organize-projects-by-team).
- Share [Cloud Patches](/gk-dev/gk-dev-home/#create-and-share-cloud-patches).

Return to the [GitKraken.dev Support Home](/gk-dev/gk-dev-home/) to explore more features.
