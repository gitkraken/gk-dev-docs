---
title: GitKraken.dev Support Home
description: "Use GitKraken.dev in your browser to track pull requests and issues in Launchpad, group repos in Workspaces, and review Cloud Patches and code suggestions."
post_date: "2024-01-12 00:32:56"
post_excerpt: "Use GitKraken.dev in your browser to track pull requests and issues in Launchpad, group repos in Workspaces, and review Cloud Patches and code suggestions."
product: "GitKraken.dev"
content_type: "home"
audience: "all"
plan_required: [Pro]
status: "GA"
last_verified: "2026-03"
feature: "Help Center Home"
git_hosts: [github, gitlab, bitbucket, azure-devops]
integrations: []
hosted_variant: cloud
role_required: [all]
llms_include: true
tags: [launchpad, workspaces, cloud-patches, code-suggest, pull-requests, issues]
taxonomy:
    category: gk-dev
custom_fields:
    nav_category: "gk-dev-home"
    nav_label: "GitKraken.dev Support Home"
    nav_order: 10
    nav_parent: ""
    page_type: "main-index"
    rank_math_description: "Use GitKraken.dev in your browser to track pull requests and issues in Launchpad, group repos in Workspaces, and review Cloud Patches and code suggestions."
---

<kbd>Last updated: March 2026</kbd>

GitKraken.dev is a browser-based Git project management app for tracking pull requests, organizing repositories, and sharing code changes across teams. It works alongside GitKraken Desktop, GitLens, and GitKraken CLI. Launchpad, Workspaces, Cloud Patches, and Code Suggest require a Pro or higher plan.

<figure>
  <img src="/wp-content/uploads/gkd-main-0-20260227.png" class="img-responsive center img-bordered help-center-img" alt="GitKraken.dev dashboard overview">
  <figcaption style="color:#888;text-align:center">Overview of the GitKraken.dev dashboard</figcaption>
</figure>

***

## Quick Start

To begin using GitKraken.dev, connect a Git provider integration and use Launchpad to track pull requests and issues across repositories.

1. Go to [gitkraken.dev](https://gitkraken.dev) and sign in with your GitKraken account.
2. Navigate to **Settings > Integrations** and connect a Git provider: GitHub, GitLab, Bitbucket, or Azure DevOps. Self-hosted providers require a Personal Access Token (PAT).
3. Open **Launchpad** from the left sidebar. Launchpad aggregates pull requests and issues from connected providers in real time.
4. Use the actions column to open branches in GitKraken Desktop or VS Code, merge or close pull requests, and access code suggestions.
5. Filter by service, status (assigned, created, or mentioned), or Workspace to narrow the view.
6. To organize repositories for a team, select **Workspaces** and create a new Workspace linked to your provider.

Cloud Patches and Code Suggest require a Pro or higher plan. For Azure DevOps, enable **Third-party application access via OAuth** in your Azure Organization Settings before connecting.

***

## Feature overview

| Feature | Plan Required | Available In | Purpose |
|---|---|---|---|
| Launchpad | Pro or higher | GitKraken.dev, GitKraken Desktop, GitLens | Real-time PR and issue triage across repos |
| Workspaces | Pro or higher | GitKraken.dev, GitKraken Desktop, GitLens, GitKraken CLI | Group repositories by team or project |
| Cloud Patches | Pro or higher | GitKraken Desktop, GitLens, GitKraken CLI | Share uncommitted changes without creating a PR |
| Code Suggest | Pro or higher | GitKraken.dev, GitKraken Desktop, GitLens | Suggest code edits across entire files in a PR |

> **Use Launchpad** for daily triage: reviewing, merging, and managing pull requests and issues across all connected providers.
> **Use Workspaces** to organize repositories into team- or project-scoped groups that persist across GitKraken tools.
> **Use Cloud Patches** to share work-in-progress changes with teammates before committing or opening a pull request.
> **Use Code Suggest** to propose code edits across a full codebase (not just changed lines) directly within a pull request.

***

## Launchpad: Your Daily Git Dashboard

The Launchpad offers a real-time summary of pull requests and issues based on your filters, helping you take action faster without context-switching.

Connect an [integration](/gk-dev/gk-dev-integrations/) to begin.

> **Warning:** This feature is only available on Pro or higher plans. [See pricing options](https://www.gitkraken.com/pricing?source=help_center&product=gitkraken_dot_dev).

### Take Quick Actions from Launchpad

Use the actions column to update fields, open branches in GitKraken Desktop or VS Code, merge or close pull requests, and open [code suggestions](/gk-dev/gk-dev-home/#code-suggest-pro).

<figure>
  <img src="/wp-content/uploads/gkd-take-action-20260227.png" class="img-bordered help-center-img" alt="Launchpad action options for PRs and issues">
  <figcaption style="color:#888;text-align:center">Quick actions available for pull requests and issues</figcaption>
</figure>

### Refine Results with Filters

Filter the Launchpad by services, statuses (assigned/created/mentioned), or [workspaces](/gk-dev/gk-dev-home/#workspaces).

<figure>
  <img src="/wp-content/uploads/gkd-launchpad-filter-20260227.png" class="img-responsive center img-bordered help-center-img" alt="Launchpad filter options to refine visible items">
  <figcaption style="color:#888;text-align:center">Use filters to narrow down visible tasks</figcaption>
</figure>

Pin items for priority or snooze them to hide under the SNOOZED section. Return to the SNOOZED section to unsnooze.

<figure>
  <img src="/wp-content/uploads/gkd-pin-or-snooze-20260227.gif" class="img-responsive center img-bordered help-center-img" alt="GIF showing pinning and snoozing actions in Launchpad">
  <figcaption style="color:#888;text-align:center">Pin or snooze tasks for focused attention</figcaption>
</figure>

***

## Cloud Patches `Pro`

Cloud Patches let you securely store and share Git patches without a pull request. Create them using GitKraken Desktop, GitLens, or the GitKraken CLI. Store them on GitKraken servers or your own [AWS S3 bucket](/gk-dev/gk-dev-security-controls/#self-hosted).

> **Warning:** This feature is only available on Pro or higher plans. [See pricing options](https://www.gitkraken.com/pricing?source=help_center&product=gitkraken_dot_dev).

### Create and Share Cloud Patches

Initiate patches from [GitKraken Desktop](/gitkraken-client/experimental-features/#cloud-patches), [GitLens](/gitlens/gl-features-pull-requests-and-collaboration/#cloud-patches-preview), or [GitKraken CLI](/cli/cli-home/#cloud-patches). Manage shared Cloud Patches from gitkraken.dev.

<figure>
  <img src="/wp-content/uploads/gkd-cloud-patch-view-20260227.png" class="img-responsive center img-bordered help-center-img" alt="List of cloud patches in GitKraken.dev">
  <figcaption style="color:#888;text-align:center">View and manage shared Cloud Patches</figcaption>
</figure>

### Apply and Review Patches

Select `Open` to view patch contents. Open patches in GitKraken Desktop or GitLens to apply them.

<figure>
  <img src="/wp-content/uploads/gkd-open-cloud-patch-20260227.png" class="img-responsive center img-bordered help-center-img" alt="Open and review contents of a Cloud Patch">
  <figcaption style="color:#888;text-align:center">Review patch details before applying</figcaption>
</figure>

***

## Workspaces: Organize Projects by Team

Use Workspaces to group repositories for teams or organizations using GitKraken.dev, GitKraken Desktop, GitLens, or GitKraken CLI.

<figure>
  <img src="/wp-content/uploads/gkd-workspaces-view-20260227.png" class="img-bordered help-center-img" alt="Workspace list showing multiple repo groups">
  <figcaption style="color:#888;text-align:center">Group repositories under shared Workspaces</figcaption>
</figure>

### Set Up a New Workspace

Connect a [service integration](/gk-dev/gk-dev-integrations/), select `Create Workspace`, name it, choose a provider, and set sharing preferences.

<figure>
  <img src="/wp-content/uploads/gkd-create-workspace-20260317.png" class="img-bordered help-center-img" style="max-height:600px;" alt="Create a new workspace modal">
  <figcaption style="color:#888;text-align:center">Customize your Workspace with settings and visuals</figcaption>
</figure>

### Use Workspaces Across Tools

Click `Open Launchpad` to focus on that Workspace’s repositories. Perform Git actions in your preferred GitKraken tool.

<figure>
  <img src="/wp-content/uploads/gkd-open-workspace-20260317.png" class="img-bordered help-center-img" alt="Open workspace to view associated repositories">
  <figcaption style="color:#888;text-align:center">Work across repositories from a single Workspace</figcaption>
</figure>

### Azure Configuration for Workspaces & Insights

To use Workspaces or [Insights](/gk-dev/gk-dev-insights) with Azure DevOps, enable `Third-party application access via OAuth` in Azure’s Organization Settings. [Learn more from Microsoft](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/change-application-access-policies?view=azure-devops).

***

## Code Suggest `Pro`

Suggest code edits across your codebase—not just changed lines—using GitKraken.dev, GitLens, or GitKraken Desktop. Suggestions appear in the pull request for review.

<figure>
  <img src="/wp-content/uploads/gkd-code-suggest.png" class="img-bordered help-center-img" alt="Suggesting code changes within a pull request">
  <figcaption style="color:#888;text-align:center">Post suggested edits across your project</figcaption>
</figure>

> **Warning:** This feature is only available on Pro or higher plans. [See pricing options](https://www.gitkraken.com/pricing?source=help_center&product=gitkraken_dot_dev).

### Working with Code Suggestions

Create suggestions in [GitKraken Desktop](/gitkraken-client/pull-requests/#review-code-and-suggest-changes) or [GitLens](/gitlens/gl-features-pull-requests-and-collaboration/#code-suggest).

Once submitted, the pull request includes a comment with links to open the suggestion in GitKraken.dev or on your machine.

<figure>
  <img src="/wp-content/uploads/gl-code-suggest-comment.png" class="img-bordered help-center-img" alt="PR comment with code suggestion options">
  <figcaption style="color:#888;text-align:center">Choose where to review code suggestions</figcaption>
</figure>

Select _Code Suggestion for #PR_ to open in GitKraken.dev and review the changes. Accepting adds a commit to the remote branch.

<figure>
  <img src="/wp-content/uploads/gl-accept-code-suggestion.gif" class="img-bordered help-center-img" alt="GIF showing how to accept a code suggestion">
  <figcaption style="color:#888;text-align:center">Review and accept code suggestions in GitKraken.dev</figcaption>
</figure>

***

## Next Steps

Explore more GitKraken.dev documentation:
- [Integrations](/gk-dev/gk-dev-integrations/)
- [Organization Management](/gk-dev/gk-dev-organization/)
- [Security Controls](/gk-dev/gk-dev-security-controls/)
- [Insights](/gk-dev/gk-dev-insights/)
