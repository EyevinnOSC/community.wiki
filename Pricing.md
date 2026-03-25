---
description: Open Source Cloud pricing plans, token consumption details, and cost comparison for deploying open source services.
---

The pricing model for Eyevinn Open Source Cloud is subscription based. A subscription depending on the plan grants you access to a number of active OSC services. An active OSC service is a service with one or more instances running.

* Each service instance uses 10–160 tokens per day, depending on the type of service.
* When you sign up and create a workspace, you immediately get 300 free tokens to try things out.
* If you upgrade to a paid plan, you get another 300 tokens right away.
* On paid plans, your workspace also receives a daily refill of tokens:
* * Personal plan: 20 tokens per day
* * Professional plan: 100 tokens per day
* * Business plan: 400 tokens per day
* If you run out of tokens, you can’t start new service instances until more tokens are available.

<img width="1212" height="564" alt="Screenshot 2025-08-19 at 05 36 20" src="https://github.com/user-attachments/assets/cf4aa0ec-28aa-4640-ad43-35b71582e51d" />

You can activate and deactivate services within the plan as much as you like. For example you can be running Test Adserver-instances and FAST Channel Engine-instances and you can choose to replace the Test Adserver-instances with Chaos Proxy-instances instead.

# What is included?

We have four level of subscription plans from 0 EUR per month to 199 EUR per month. On these plans your instances are running on a shared infrastructure. All plans includes a number of active services, and an active service is a service where you have 1 or more instances running. All paid plans also include a number of usage tokens added each day. All plans include 300 usage tokens at signup for free.

For the need of reserved and dedicated compute nodes we have the Enterprise plan where we tailor a solution that fits your need.

## Basic plan

On this plan you can browse through the large catalog of open web services and try them all out with the only limitation that you can only have 5 service active at a time. 

## Personal plan

The Personal plan costs only 15 EUR per month and includes 5 active services. With this plan you get 20 usage tokens added each day.

When you create a new workspace, you can opt in to a **14-day free trial** of the Personal plan. During sign-up you will see a "Start with Personal plan (14-day free trial)" option. If you select it, you are redirected to Stripe to enter your payment details. No charge is made until the trial ends, and you can cancel at any time.

This is the entry-level plan that is sufficient for personal projects where you only need at maximum 5 services active at a time. You can for example launch a Wordpress blog with an SQL database, create up to 50 virtual channels with a webhook provided by a Web Runner service.

## Professional plan

The Professional plan costs 69 EUR per month and includes 5 active services. With this plan you get 100 usage tokens added each day.

This plan is the entry-level to more professional use cases. On this plan you can for example setup a VOD processing pipeline including transcoding, packaging and storage.

## Business plan

The Business plan costs 199 EUR per month and includes 15 active services at a time. With this plan you get 400 usage tokens added each day.


This plan enables you to build larger solutions consisting of many open web services. For example a VOD processing pipeline combined with a virtual channel playout platform where the streams are continuously being monitored with the stream monitor service.

## Enterprise plan

All self-service plans are running instances on shared resources. If you wish to have reserved processing nodes contact us at osc@eyevinn.se and we will provide you with a quote for the Enterprise plan that is tailored to your needs.

# Estimating Token Costs

To estimate how many tokens different services consume and plan your usage, use the **Token Cost Calculator** on the [pricing page](https://www.osaas.io/pricing#token-calculator).

You can also access the calculator directly from the **Workspace Settings → Usage** page in the OSC dashboard — look for the "Estimate token costs per service" link below the Upgrade plan button.

# Usage Breakdown

The **Workspace Settings → Usage** page shows a detailed breakdown of your token consumption by service. For each active service, you can see how many instances are running and the daily token cost. The page also displays:

* **Consumption trend** — whether your token usage is increasing, stable, or decreasing compared to the previous period.
* **Days until zero** — an estimate of how many days your current token balance will last at your current usage rate, factoring in your daily refill.

Use this information to identify which services consume the most tokens and plan your capacity accordingly.

# Low Token Warning

The OSC dashboard displays a warning banner at the top when your token balance is projected to run out soon:

* **Yellow warning** — tokens projected to run out within **14 days**
* **Red danger banner** — tokens projected to run out within **7 days**

The banner takes into account your current token balance, your daily usage rate, and your daily token refill. You can dismiss it for the current session by clicking the ✕ button. It will reappear in new sessions until you upgrade your plan or your token situation improves.

To address a low token balance, click **Upgrade Plan** in the banner or navigate to **Workspace Settings → Pricing**. If you are on Stripe billing, the banner also shows a **Buy Token Pack** link to purchase a one-time top-up without changing your subscription.

# Token Packs

If you need extra tokens without changing your subscription plan, you can purchase a one-time **token pack**. Token packs are available for workspaces on Stripe billing and can be bought from **Workspace Settings → Usage**.

| Pack | Tokens | Price |
|------|--------|-------|
| **Starter** | 100 tokens | €9.90 |
| **Builder** | 300 tokens | €25.00 |

Token packs are a one-time purchase (not a recurring subscription) and expire after **12 months**. Active token packs are listed in the Budget Summary card on the Usage page, each showing its expiry date.

> **Tip:** If you run services regularly, a Personal subscription (20 tokens/day for €15/month) is more cost-effective than repeatedly buying token packs.

# AI Chat Usage Limits

The built-in AI assistant (available in My Apps and the dashboard) has a monthly message limit that varies by plan:

| Plan | Messages per Month |
|------|--------------------|
| Free | 10 |
| Personal | 50 |
| Professional | 200 |
| Business | Unlimited |
| Enterprise | Unlimited |

The **AI Chat Usage** widget on your dashboard home shows how many messages you have used this month, how many remain, and when the counter resets. The progress bar turns yellow when you are approaching the limit (80% used) and red when you have reached it.

When the monthly limit is reached, the AI assistant returns a "Monthly AI chat limit reached" error. To continue using AI chat, upgrade your plan from the [billing page](https://app.osaas.io/dashboard/billing).

# Downgrading Your Plan

When you downgrade from a paid plan to Free on a Stripe-billed team, your paid subscription remains **active until the end of the current billing period**. You continue to receive your daily token refill and all plan benefits until the period ends. After that, the plan switches to Free automatically.