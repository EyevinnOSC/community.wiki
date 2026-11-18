---
description: Complete documentation for Eyevinn Open Source Cloud. Service guides, tutorials, developer documentation, and API reference.
---

# What is Eyevinn Open Source Cloud?

Eyevinn Open Source Cloud (OSC) reduces the barrier to get start with open source by reducing the barrier for an open source creator to offer their software as a service. Generated revenue is shared with the open source creator.

With Eyevinn Open Source Cloud you can reduce transcoding costs, run ad-supported television channels, build a streaming testbed for QA, run your own Minecraft server to give a few examples of what you can do with the open source components available in the platform today. All services are based on open source which means that you can at any time move the component over to your own infrastructure. You are not locked in to Eyevinn Open Source Cloud.

Our goal is to _not be evil_ and to provide the creators with an additional income stream for their projects. Read [Our Pledge to the community](https://docs.osaas.io/osaas.wiki/Our-Pledge.html).

Sign up and in only a few minutes you can set up a new linear test-channel (FAST), test your video client resiliency, or make a 360-validation of your DAI workflow. Leap forward on your journey to automatic regression testing or set up a complete carrier-grade cloud transcoding environment with advanced queue handling.

# 5 Step Quick Start Guide 
Quick start guide to set up a hosted OSC service includes the following steps:

 1. Create an Eyevinn Open Source Cloud portal account (=user)
 2. Create a workspace for you and your organization. You are now automatically assigned to the Basic plan with is for free.
 3. You can now browse to the desired service and click the service card to enter the detailed view.
 4. Create and start the OSC service, whether it is setting up a new FAST channel, starting a test tool, or setting up a transcoding queue. Each service has its own start process.
 5. On the Basic plan you get 100 tokens (one-time) to explore the full catalog of services. Tokens are consumed as services run. If you wish to get a daily token refill, upgrade to any of the paid plans. See the [Pricing](Pricing) page for details.

# User Guide

This guide provides instructions to create a new OSC account and subscribe to your first Eyevinn Open Source service.

## Accounts
Eyevinn Open Source Cloud is a multi-tenant environment where you can easily manage your own subscriptions and those of the organizations you are a part of. 

### User

A User is an individual that belongs to a team who can access and manage its services based on their role.

Account/User Creation:

User accounts are created at [https://app.osaas.io/](https://app.osaas.io/?utm_source=docs&utm_medium=cta&utm_campaign=getting-started) (or [https://app.se.osaas.io/](https://app.se.osaas.io/) for the Swedish region). You can sign in using any of the following methods:

- **Email (magic link)** — enter your email address and a one-time sign-in link is sent to you. The session is token-based and passwordless.
- **GitHub** — sign in with your GitHub account using OAuth.
- **Google** — sign in with your Google account using OAuth.
- **Apple** — sign in with your Apple ID using OAuth.

> **Note:** Each sign-in method creates a separate account, even if the same email address is used across multiple methods. If you sign up with Email and later try to sign in with Google using the same email, you will get a different account — they are not automatically linked. Choose your preferred sign-in method when you first create your account and use the same method consistently.

### Workspace

A Workspace represents a logical and isolated tenant for an organization. This concept provides a secure and structured environment where members of an organization can collaborate, manage services, and handle billing — all scoped to the specific workspace context.

Each workspace includes:

- **Users:** People who work together within the workspace. You can invite members and control who can do what.
- **Services:** All services are created and used within the workspace.
- **Billing:** Each workspace has its own billing setup. Usage and invoices are separated per workspace.

Everything inside a workspace is isolated, no one outside the workspace can access its services or data.

### Payment
Read more about the pricing under the [pricing](Pricing) section.

## Using Eyevinn Open Source Cloud
Using Eyevinn Open Source Cloud portal is very straightforward. Access OSC services from the left menu bar.  
 - “Dashboard” lists the components you are currently having active. 
 - “Browse” gives access to all OSaaS components available on the Eyevinn OSC portal. From here you can search for new components to subscribe to. 
 - “Management” for Workspace owners and administrators. Here you manage users and subscription plans.
 
![Skärmavbild 2024-11-12 kl  17 47 49](https://github.com/user-attachments/assets/4a8eb8d6-78d9-4995-84ec-bcc4a8a28e81)

_Fig 1: OSC Portal main view._

Each OSC service is highlighted in a separate card displaying its name, short description and a few genre boxes. Each card also has a heart icon which lets the user bookmark OSC service in the “Saved” list. 

For more information about an OSC service, or to subscribe to it, the detail view can be accessed by clicking the component card.
Once in the detailed view, there is more information about the OSC service such as the author and price. More information about the service can be found in the About and Docs section. 

![Skärmavbild 2024-11-12 kl  17 50 22](https://github.com/user-attachments/assets/12a0576e-8202-4996-a381-53349fff19b6)


_Fig 2: OSC service detailed view._

### Discovering Services

The dashboard home page offers several ways to discover services:

- **Explore by Category** — A grid of category cards (AI, Databases, Media, Storage, and more) shows all service categories with their service counts. Click a category card to jump directly to that category on the Browse page.
- **Trending Services** — Shows recently added services sorted by popularity, so you can quickly see what others are using.

On the Browse page, the **All** tab shows Most Subscribed services, followed by Trending (new services sorted by usage), a Solutions banner, and the full Available Services catalog.

## Requesting a service
Users with the "member" role now have the ability to request activation for services that have not yet been enabled. To submit a request, navigate to a service that has not been activated and click the "Request Activation" button located in the top right corner. A popup will appear prompting you to provide a reason for the request. Once a request is submitted, the workspace owner or an administrator will review the request and determine whether to approve or deny it. You will be notified of the decision. 


<img width="1443" alt="Screenshot 2025-03-24 at 16 58 52" src="https://github.com/user-attachments/assets/f91746d1-079d-4cf1-9dc6-fe76f14e71e7" />

## Model Context Protocol

We support Model Context Protocol (MCP) for integrating with AI assistants and agents that supports MCP. This enables your AI agent to administrate your web services in Eyevinn Open Source Cloud for you. For example:

- Creating an S3 bucket for storing files
- Setting up a parameter store for managing application configuration
- Deploying web applications
- Managing databases and services
- Creating live streaming channels

![Skärmavbild 2025-04-01 kl  21 14 59](https://github.com/user-attachments/assets/97b1c892-617e-475d-9bc7-1b43a1c90218)

Read this [user guide for instructions](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Enable-OSC-with-AI-agents.html) on how to enable Open Source Cloud with AI agents. Supported AI tools include Claude Desktop, Claude Code, VS Code, and Cursor.

The My Apps section also includes a built-in AI assistant for deploying, configuring, and troubleshooting applications using natural language. See the [AI-Assisted App Management](https://docs.osaas.io/osaas.wiki/User-Guide%3A-AI-Assisted-App-Management.html) guide to learn what it can do.

Apps running on Swedish infrastructure (Elastx) display a 🇸🇪 flag next to their name in the My Apps dashboard. This sovereignty indicator lets you quickly confirm where your application data is processed and hosted.

To move an app and its connected services from one workspace to another, see [Moving an App Between Workspaces](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Moving-an-App-Between-Workspaces.html).

To serve a CDN site from your own domain name, including wildcard domains and your own certificate, see [CDN Custom Domains](https://docs.osaas.io/osaas.wiki/User-Guide%3A-CDN-Custom-Domains.html). The feature is in beta.

## Service Status

You can check the current operational status of the Eyevinn Open Source Cloud platform and its services at [https://app.osaas.io/status](https://app.osaas.io/status). This page shows live uptime information for all OSC infrastructure components.

For a rolling summary of recent user-visible platform changes organized by feature area, see [Recent Platform Changes](Recent-Platform-Changes). For a complete date-ordered release history, see [Platform Changelog](Platform-Changelog).

# Developer Guides

Guides for developers building and deploying applications on Eyevinn Open Source Cloud.

- [Deploy a Go App](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Deploy-a-Go-App.html) — Deploy any Go HTTP server to OSC using My Apps
- [Hosting a Static Website](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Hosting-a-static-website.html) — Host static sites using MinIO-backed open web storage
- [Stream Videos](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Stream-videos.html) — Set up HLS/MPEG-DASH streaming
- [Transcode Video](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Transcode-Video.html) — Cloud transcoding with open source tools
- [Databases](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Databases.html) — Using OSC-hosted databases in your applications
- [Environment Variables](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Environment-Variables.html) — Reference for environment variables available in OSC deployments
- [Act on Behalf of a User (OAuth)](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Act-on-Behalf-of-a-User.html) — Build apps that authenticate OSC users and call platform APIs in their own workspace
- [OSC CLI in CI Pipelines](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-OSC-CLI-in-CI-Pipelines.html) — Authentication, environment selection, and full GitHub Actions examples for the OSC CLI in automated pipelines
- [TURN Relay](https://docs.osaas.io/osaas.wiki/TURN-Relay.html) — Use the shared OSC TURN server so WebRTC users behind UDP-blocking networks can connect

# Tutorials

Step-by-step tutorials for common use cases on Eyevinn Open Source Cloud.

- [Build Your Mobile App Backend in 15 Minutes](https://docs.osaas.io/osaas.wiki/Tutorial%3A-BaaS-Quickstart-PostgreSQL-Valkey-MinIO.html) — Deploy PostgreSQL, Valkey, and MinIO as a Firebase alternative for mobile apps

# Join the Conversation

There are a couple of ways for you to provide feedback or ask the community for help.

 - [GitHub Community Forum](https://github.com/EyevinnOSC/community/discussions): Connect with other users, share experiences, and find useful tips.
 - [Slack Channel](https://slack.osaas.io): Get real-time support and join discussions with our team and community members.

