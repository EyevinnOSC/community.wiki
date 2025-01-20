# Getting Started

The open web service [Web Runner](https://app.osaas.io/dashboard/service/eyevinn-web-runner) takes you from localhost to https in seconds. Deploy your Node application from your public or private GitHub repository and make it instantly available. This tutorial walks you through how to get started deploying your web application with Eyevinn Open Source Cloud.


## Prerequisites

- If you have not already done so, sign up for an OSC account.

## Step 1: Create a GitHub personal access token

For access to you your GitHub repository you need to [create a GitHub Personal Access Token first](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic).

1. [Verify your email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/verifying-your-email-address), if it hasn't been verified yet.
2. In the upper-right corner of any page on GitHub, click your profile photo, then click Settings.
3. In the left sidebar, click  Developer settings.
4. In the left sidebar, under  Personal access tokens, click Tokens (classic).
5. Select Generate new token, then click Generate new token (classic).
6. In the "Note" field, give your token a descriptive name.
7. To give your token an expiration, select Expiration, then choose a default option or click Custom to enter a date.
8. Select the scopes you'd like to grant this token. To use your token to access repositories from the command line, select repo. A token with no assigned scopes can only access public information. For more information, see [Scopes for OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps#available-scopes).
9. Click Generate token and copy it to the clipboard.

## Step 2: Store token as a Service Secret

Now navigate to the [Web Runner service](https://app.osaas.io/dashboard/service/eyevinn-web-runner) in Eyevinn Open Source Cloud web console. Click on the tab "Service Secrets" and click on the button "New Secret". Give the secret a name and paste the GitHub token from your clipboard.

![Skärmavbild 2025-01-20 kl  17 13 14](https://github.com/user-attachments/assets/c9c80d9f-7e39-4004-abf6-dc3f3e0de7c3)

## Step 3: Create web runner

It is now time to launch an instance of your web application. Click on the tab "My web-runners" and then on the button "Create web-runner". Enter the GitHub URL for your web application code and enter a reference to the secret you created in step 2.

![Skärmavbild 2025-01-20 kl  17 15 00](https://github.com/user-attachments/assets/563fe0b3-31d6-467b-8145-b420229a059a)

Press create and you should now after a few minutes have an instance of your web application ready.

![Skärmavbild 2025-01-20 kl  17 16 56](https://github.com/user-attachments/assets/08572ce1-c9be-4f15-bb94-7cffd82a9dab)

To go to your web application just click on the instance card.

![Skärmavbild 2025-01-20 kl  17 17 56](https://github.com/user-attachments/assets/9e39a3ca-6fcb-4b0c-bbed-985db1ae375e)

Now you have deployed an instance of your web application that is available online and accessible with HTTPS.

