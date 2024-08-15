# Getting Started

The [Symphony Media Bridge](https://github.com/finos/SymphonyMediaBridge) (SMB) is a media server application that handles audio, video and screen sharing media streams in an RTC conference system. The SMB WHIP Gateway provides a WHIP endpoint for a Symphony Media Bridge and enables any WHIP compatible media client to push video to a Symphony Media Bridge. This tutorial walks you through how to setup this WHIP endpoint in Open Source Cloud.

## Prerequisites

- If you have not already done so, sign up for an OSC account.
- A Symphony Media Bridge instance running

## Step 1: Setup secrets

Create three service secrets in the Symphony Media Bridge WHIP gateway service in the OSC web user interface.

- `smburl=https://my-smb.example.org/`
- `smbapikey=mysecret`
- `apikey=guide`

## Step 2: Create gateway

Click on the button "Create gateway" in the web user interface.

![Skärmavbild 2024-08-15 kl  19 50 36](https://github.com/user-attachments/assets/b18e87e9-3de0-44f0-bb32-1c9ffa2c4744)

Then enter the following values in the create instance dialog.

![Skärmavbild 2024-08-15 kl  19 52 39](https://github.com/user-attachments/assets/d114c6ec-d02d-48e3-a039-ce71410d6b96)
