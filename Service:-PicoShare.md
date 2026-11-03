# Getting Started

PicoShare is a minimalist service for sharing images and other files. Available as an [open web service](https://app.osaas.io/dashboard/service/mtlynch-picoshare) you can quickly get started. This guide describes how.

**Storage:** up to 10 GiB per instance.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/).

## Step 1: Store access key as a secret

First determine a secret access key and store it as a service secret. For instructions on how to work with secrets in Open Source Cloud read this [guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html). Store the password in a secret called `mysharedsecret`.

<img alt="Skärmavbild 2025-07-21 kl  23 46 33" src="https://github.com/user-attachments/assets/d01ae80c-6194-4997-84aa-f3995a4a347e" />

## Step 2: Create a PicoShare instance

Now it is time to create your PicoShare instance. Navigate to its [service page in OSC](https://app.osaas.io/dashboard/service/mtlynch-picoshare). Click on the button "Create picoshare" and enter the following parameters:

- **Name**: `guide`
- **SharedSecret**: `{{secrets.mysharedsecret}}`

<img width="473" height="346" alt="Skärmavbild 2025-07-21 kl  23 51 22" src="https://github.com/user-attachments/assets/c22826c7-21aa-4c17-bab0-0c43e7fcd37c" />

## Step 3: Upload file and share link

When the instance is ready and running you can click on the instance card. Click on the button Log In and enter the access key you decided for in step 1.

<img width="1209" height="572" alt="Skärmavbild 2025-07-21 kl  23 53 29" src="https://github.com/user-attachments/assets/7b0825aa-3829-4ed9-827e-26ea666eaa44" />

Now drag the file you want to share and drop it in the window.

<img width="1288" height="662" alt="Skärmavbild 2025-07-21 kl  23 54 10" src="https://github.com/user-attachments/assets/33872f3a-9c08-4632-b9e8-000b4be78221" />

When the upload is completed you will be presented with a link that you can share with the one you want to be able to download the file.

<img width="1267" height="635" alt="Skärmavbild 2025-07-21 kl  23 54 47" src="https://github.com/user-attachments/assets/efb3ab93-c3c9-4e9f-b13e-55f86ca28f43" />

