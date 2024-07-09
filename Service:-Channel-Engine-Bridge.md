# Getting Started

While in most cases it is not a problem to have a CDN pull directly from a FAST Channel Engine in Open Source Cloud there are use cases where you need to push the channel to another live origin. This is what the open source project [Channel Engine Bridge](https://app.osaas.io/dashboard/service/eyevinn-channel-engine-bridge) aims to solve. This tutorial walks you through how you setup a Channel Engine Bridge in Open Source Cloud to push to either an AWS Media Package origin or an AWS S3 Bucket as origin.

![channel_engine_bridge](https://github.com/Eyevinn/osaas/assets/7220788/f59dfbb7-b395-4e74-90c3-22a5b923b869)

## Prerequisites

 - If you have not already done so, sign up for an OSC account.
 - AWS account
 - A FAST Engine channel

# Bridge to an AWS S3 Origin

In this example we will bridge a FAST Engine channel to an AWS S3 bucket as origin.

## Step 1: Setup secrets

Create the service secrets for the AWS S3 access.

 - `awsaccesskeyid=<aws-access-key-id>`
 - `awssecretaccesskey=<aws-secret-access-key>`

Replace `<aws-access-key-id>` and `<aws-secret-access-key>` with your credentials.
