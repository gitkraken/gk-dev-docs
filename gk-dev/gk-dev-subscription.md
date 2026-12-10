---
title: Manage GitKraken Subscription and Billing
description: Purchase or cancel GitKraken subscriptions, create quotes for renewals and seat expansions, update billing info, and download past invoices.
post_date: "2024-07-18 18:29:00"
post_excerpt: "Purchase or cancel GitKraken subscriptions, create quotes for renewals and seat expansions, update billing info, and download past invoices."
product: "GitKraken.dev"
content_type: "how-to"
audience: "admin"
plan_required: "Pro, Advanced, Business, Enterprise"
role_required: "Owner, Admin, Billing Contact"
status: "GA"
last_verified: "2026-04"
feature: "Subscriptions and Billing"
git_hosts: [n/a]
integrations: []
hosted_variant: cloud
llms_include: true
tags: [subscription, billing, purchase, licenses, seats, quotes, invoices, cancel]
taxonomy:
    category: gk-dev
custom_fields:
    nav_category: "gkdev-accounts-and-licenses"
    home_group: "paths"
    home_order: 30
    entry_role: "Billing owner"
    entry_title: "Manage your subscription"
    entry_desc: "Plans, seats, trials and resellers"
    nav_label: "Subscriptions"
    nav_order: 30
    nav_parent: "gkdev-accounts-and-licenses"
    page_type: "content"
    card_icon: "credit-card"
    card_color: "blue"
    card_description: "Purchase, quotes, cancellation, billing and invoices"
    rank_math_description: "Purchase or cancel GitKraken subscriptions, create quotes for renewals and seat expansions, update billing info, and download past invoices."
---

<kbd>Last updated: April 2026</kbd>

Subscriptions in GitKraken.dev are tied directly to an [organization](/gk-dev/gk-dev-organization/), even if there is only one user.

All members of an organization share the same subscription, and each active member requires a license. Some [roles](/gk-dev/gk-dev-organization/#roles) do not consume a license.

***

## Quick Start

To purchase a new subscription:

1. Go to [gitkraken.dev](https://gitkraken.dev?source=help_center&product=gitkraken_dot_dev) and sign in.
2. Select your organization in the left panel and click **Purchase Subscription**.
3. Set the number of user seats and select a plan tier: Pro, Advanced, Business, or Enterprise.
4. Enter your organization name, contact details, and payment information, then click **Buy now**.

After purchase, navigate to [gitkraken.dev/users](https://gitkraken.dev/users?source=help_center&product=gitkraken_dot_dev) to assign licenses to organization members.

To add seats to an existing subscription, navigate to **Subscription** and click **Add Seats**. The additional cost is prorated against your current billing cycle. Only Owners, Admins, and Billing Contacts can purchase or modify subscriptions.

***

## How to choose a plan

Use the table below to compare plans and identify the right fit for your organization.

| | Community | Pro | Advanced | Business | Enterprise |
|---|---|---|---|---|---|
| Max seats | 1 | 2 | 10 | 100 | 100+ |
| Private repos | No | Yes | Yes | Yes | Yes |
| Team management | No | No | Yes | Yes | Yes |
| Self-hosted Git integrations | No | No | Yes | Yes | Yes |
| AI features | No | Basic | Org controls | Org-enforced providers | Full |
| Automations | No | No | Preview | Yes | Enterprise scale |
| SSO | No | No | Yes | Yes | Yes (includes LDAP) |
| Self-hosted Cloud Patches (S3) | No | No | No | Yes | Yes |
| Support response time | Community | 3 business days | 1 business day | 12 hours | 6 hours |

> **Use Community** when you are an individual developer working with local and public repositories only.
> **Use Pro** when you need private repository access and basic AI features for solo or very small team use (up to 2 seats).
> **Use Advanced** when your team needs self-hosted Git integrations, team management, SSO, and org-level AI controls (up to 10 seats).
> **Use Business** when your organization requires higher repo limits, org-enforced AI providers, automations, and customer-managed Cloud Patch storage (up to 100 seats).
> **Use Enterprise** for 100+ seats, self-hosted deployment options, LDAP/SSO, compliance readiness (HIPAA, GDPR, SOC 2, ISO 27001), and quote-based pricing.

***

## How to purchase

To purchase a subscription for the first time:

1. Visit [gitkraken.dev](https://gitkraken.dev?source=help_center&product=gitkraken_dot_dev).
2. Log in with your [GitKraken account](/gk-dev/gk-dev-account/) or create one.
3. Select your organization in the left panel, then click **Purchase Subscription**. You’ll need a [role](/gk-dev/gk-dev-organization/#roles) with billing permissions.
4. Set the number of user seats. Choose the subscription tier that best fits your organization (Pro, Advanced, Business, or Enterprise). Each tier includes a link to learn more.
5. Enter your organization name, first and last name, and your country or region. If you have a promo code, click **Have a promo code?** to enter it. Click **Payment details** to continue.
6. Select a payment method and complete the billing information. Then click **Review your order**.
7. Click the **Buy now** button to complete your purchase.
8. If you added more licenses than there are users to assign them to, you’ll be redirected to the **Add Users** screen.

> **Note:** If you encounter issues while purchasing and have verified your payment method, please [contact us](https://www.gitkraken.com/billing-issues) for support.

***

## Purchase additional licenses

To purchase additional licenses, you must be an **Admin**, **Owner**, or **Billing Contact** for your organization.

Follow these steps to add licenses to your GitKraken subscription:

1. **Go to your subscription page**  
   Navigate to [gitkraken.dev/subscription](https://gitkraken.dev/subscription?source=help_center&product=gitkraken_dot_dev).

2. **Click "Add Seats"**  

   <figure>
     <img src="/wp-content/uploads/gk-dev-subscription-add-seats-2025-B.png" srcset="/wp-content/uploads/gk-dev-subscription-add-seats-2025-B@2x.png" class="img-bordered center help-center-img" alt="Subscription page with Add Seats button highlighted" style="display: block; margin: 0 auto;">
     <figcaption style="color: #888; text-align: center;">The Add Seats button is in the subscription management area.</figcaption>
   </figure>

3. **Enter the number of licenses**  
   A modal appears. Enter how many licenses you want to add. A price preview updates automatically. The amount is **prorated** based on your renewal date.  
   *(Prorated means you pay only for the remaining time until your next renewal.)*

   <figure>
     <img src="/wp-content/uploads/gk-dev-purchase-licenses-2025-B.png" srcset="/wp-content/uploads/gk-dev-purchase-licenses-2025-B@2x.png" class="img-bordered center help-center-img" alt="Modal window for selecting license quantity and price preview" style="display: block; margin: 0 auto;">
     <figcaption style="color: #888; text-align: center;">The modal lets you select the license quantity and preview the price.</figcaption>
   </figure>

4. **Complete your purchase**  
   When ready, click **Purchase** to complete the transaction.

5. **Allocate new licenses**  
   After purchase, go to [gitkraken.dev/users](https://gitkraken.dev/users?source=help_center&product=gitkraken_dot_dev) to assign licenses to users.

For more information, see [Managing Roles, Users, Teams, SSO](https://help.gitkraken.com/gk-dev/gk-dev-organization/).


***

## How to create a quote

You can generate a formal quote for subscription renewals or mid-cycle upgrades (such as adding seats or changing plans) directly from the Edit Plan page. This is useful when your organization or reseller needs a quote document before approving a purchase.

Quotes are available to **Owners**, **Admins**, **Billing Contacts**, and **Resellers**.

> **Warning:** **Self-service quote limitations:** Quotes for more than 10 seats and quotes for mid-cycle plan upgrades cannot be generated through GitKraken.dev. For these requests, please contact our [Customer Success team](https://www.gitkraken.com/sales-inquiries) for hands-on assistance.

To create a quote:

1. **Go to the Edit Plan page**
   Navigate to [gitkraken.dev/subscription/edit](https://gitkraken.dev/subscription/edit?source=help_center&product=gitkraken_dot_dev).

2. **Configure the desired changes (optional, only if you want to modify the subscription)**
   Select a plan tier and adjust the number of seats as needed. The page will display a **Total due** (the immediate prorated charge) and a **Renewal preview** (the cost at your next renewal).

3. **Click "Create quote"**
   The **Create quote** button is located at the bottom-left of the Edit Plan page.

   <figure>
     <img src="/wp-content/uploads/gk-dev-subscription-create-quote-button.png" class="img-bordered center help-center-img" alt="Edit Plan page showing the Create quote button" style="display: block; margin: 0 auto;">
     <figcaption style="color: #888; text-align: center;">The Create quote button appears on the Edit Plan page after configuring your changes.</figcaption>
   </figure>

4. **Confirm the quote request**
   A dialog will ask you to confirm that you want to generate a quote for the currently selected prorated changes. Click **Confirm** to proceed.

   <figure>
     <img src="/wp-content/uploads/gk-dev-subscription-create-quote-confirm.png" class="img-bordered center help-center-img" alt="Confirmation dialog for creating a quote" style="display: block; margin: 0 auto;">
     <figcaption style="color: #888; text-align: center;">Confirm your quote request before it is generated.</figcaption>
   </figure>

5. **View your quotes**
   Once the quotes are ready, a dialog will display buttons to access each quote — for example, **View Renewal Quote** and **View Prorated Charges Quote**. Click a button to open the quote page where you can review, download, or print it.

   <figure>
     <img src="/wp-content/uploads/gk-dev-subscription-create-quote-success.png" class="img-bordered center help-center-img" alt="Quote created successfully with links to view quotes" style="display: block; margin: 0 auto;">
     <figcaption style="color: #888; text-align: center;">Links to your generated quotes are displayed after creation.</figcaption>
   </figure>

> **Note:** Creating a quote does not modify your subscription or trigger a charge. It only generates a quote document for review.

### What quotes are generated

The type of quote depends on the changes you configured:

- **Renewal quote** — Always generated. Shows the cost of your subscription at the next renewal date with the selected plan and seat count.
- **Prorated charges quote** — Additionally generated when the changes include a mid-cycle upgrade (such as adding seats or upgrading to a higher plan tier). Shows the immediate prorated amount due for the remainder of the current billing cycle.

Each quote document includes the organization name, plan, number of seats, unit price, total cost, renewal period (start and end dates), purchase terms, and a 30-day expiration date.

***

## Cancel

You can cancel your subscription at any time. To do so:

1. Log in to [gitkraken.dev](https://gitkraken.dev/?source=help_center&product=gitkraken_dot_dev)
2. Select your organization
3. Go to **Subscription** in the left panel
4. Click **Cancel** and follow the prompts to confirm cancellation

Once canceled, your subscription remains active until the end of the current billing period. After that, all members will lose access to the subscription.

Organizations with a pending cancellation will be labeled as **non-renewing**. Once fully expired, they will appear as **canceled**.

> **Note:** Only the Owner, Admins, and Billing Contacts can cancel subscriptions.

***

## How to reactivate a canceled subscription

You can reactivate a canceled subscription anytime:

1. Log in to [gitkraken.dev](https://gitkraken.dev/?source=help_center&product=gitkraken_dot_dev)
2. Select your organization
3. Go to **Subscription** in the left panel
4. Click **Keep GitKraken**

If the subscription is labeled **non-renewing** and still active, reactivation won’t trigger a charge until your next renewal or if you upgrade your plan.

***

## How to update your billing method

To update your billing method:

1. Visit [gitkraken.dev](https://gitkraken.dev/?source=help_center&product=gitkraken_dot_dev)
2. Select your organization
3. Go to **Subscription** in the left panel
4. Click **Update** to modify or switch payment methods

<figure>
  <img src="/wp-content/uploads/gk-dev-update-billing.png" srcset="/wp-content/uploads/gk-dev-update-billing@2x.png" class="img-bordered center help-center-img" alt="Edit billing details in GitKraken">
  <figcaption style="color:#888;text-align:center">Update or change your billing method</figcaption>
</figure>

***

## How to view and download invoices

You may view your billing history from [gitkraken.dev/subscription/history](https://gitkraken.dev/subscription/history?source=help_center&product=gitkraken_dot_dev) or by navigating to **Subscription > View Billing History**.

You can select **Download PDF** to retrieve past invoices. The Owner and Billing Contacts will also receive an invoice email at the end of each billing cycle.

<figure>
  <img src="/wp-content/uploads/gkdev-billing-history.png" srcset="/wp-content/uploads/gkdev-billing-history@2x.png" class="img-bordered center help-center-img" alt="Billing history view with download option">
  <figcaption style="color:#888;text-align:center">Access and download past invoices from your billing history</figcaption>
</figure>

***

## Next Steps

- [Assign licenses to users](/gk-dev/gk-dev-organization/#add-users)
- [Set up Single Sign-On (SSO)](/gk-dev/gk-dev-single-sign-on/)
- [Explore GitKraken.dev Home](/gk-dev/gk-dev-home/)