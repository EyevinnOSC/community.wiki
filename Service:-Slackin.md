# Getting Started

[Slackin](https://app.osaas.io/dashboard/service/emedvedev-slackin-extended) makes it easy to invite people to your public Slack organization. Available as an open web service you can enable this for your Slack workspace with a few click of a button. This tutorial will guide you through the process.

## Prerequisites

- If you have not already done so, sign up for free for an [Eyevinn OSC account](https://app.osaas.io/).

## Step 1: Create a Slack app to access API

In order to be able to access Slack API you need to first create a Slack application that you connect with your workspace.
 
![Skärmavbild 2025-03-03 kl  22 57 27](https://github.com/user-attachments/assets/cab0ca8b-ab49-4e27-9d81-e0b44bd95399)

Once the app is created you need to create an OAuth token with the following scope.

![Skärmavbild 2025-03-03 kl  22 58 46](https://github.com/user-attachments/assets/bd5826d8-f408-46f6-b1ac-392bda34f3b1)

Copy the Bot User OAuth token to the clipboard.

![Skärmavbild 2025-03-03 kl  22 59 16](https://github.com/user-attachments/assets/60247114-475d-4a2d-a6a0-b6b4c8321bf8)

## Step 2: Store token as a secret

Now navigate to the [Slackin open web service](https://app.osaas.io/dashboard/service/emedvedev-slackin-extended) and select the tab "Service Secrets". Create a new secret where you will store the Bot User OAuth token.

![Skärmavbild 2025-03-03 kl  23 00 56](https://github.com/user-attachments/assets/11185c1b-cbe6-4ac0-a0c6-cccb880a28e2)

## Step 3: Create a Slackin instance

Now it is time to create the Slackin instance. Go to the tab "My slackins" and click the button "Create slackin".

<img width="456" alt="Skärmavbild 2025-03-04 kl  13 04 09" src="https://github.com/user-attachments/assets/9b3eb1f5-ecd4-4e98-b8fc-a9b4a15cb247" />

- `Name`: the name of your instance
- `SlackWorkspaceId`: the id of your workspace, e.g. <workspace>.slack.com
- `SlackApiToken`: a reference to the secret you created in step 2.
- `SlackInviteUrl`: if your Slack app does not have authority to send invitations you can provide a [Slack invitation URL](https://slack.com/help/articles/201330256-Invite-new-members-to-your-workspace) as a fallback.

When the instance is up and running you can click on the instance card and the Slackin application for your Slack workspace is now online.

![Skärmavbild 2025-03-03 kl  23 03 50](https://github.com/user-attachments/assets/125f28ff-4859-4c22-b43c-c71ac0467b4a)

