# Getting Started

With the open web service [HLS Copy to S3](https://app.osaas.io/dashboard/service/eyevinn-hls-copy-s3) you can copy a complete HLS package (playlists and media chunks) to an S3 bucket without having to download all files first and then upload them to the S3 bucket. This tutorial helps you get started with this service.

## Prerequisites

- If you have not already done so, sign up for an OSC account.
- A destination S3 bucket.

## Step 1: Setup destination credentials

Navigate to the [HS Copy to S3 service in the Eyevinn Open Source Cloud web console](https://app.osaas.io/dashboard/service/eyevinn-hls-copy-s3) and select the tab titled "Service Secrets". Click on button "New Secret".

Enter the name of the secret and call it `destaccesskey` and enter the key id for the destination S3 bucket. Now create a secret called `destsecretkey` that will contain the secret credential for the destination S3 bucket. If the destination S3 bucket is on Eyevinn Open Source Cloud the `destaccesskey` and `destsecretkey` is the `RootUser` and `RootPassword` as specified when [creating the bucket in Eyevinn OSC](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html).

<img width="1042" alt="Skärmavbild 2025-01-13 kl  13 37 21" src="https://github.com/user-attachments/assets/ca7d7f7e-303e-4044-ad3c-eb70fc054cbe" />
