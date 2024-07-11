# Getting Started

This tutorial walks you through using Open Source Cloud for live transcoding and the different options available for streaming and distributing live content.

## Prerequisites

 - If you have not already done so, sign up for an [OSC account](https://app.osaas.io).
 - Be on a paid subscription plan
 - OSC command line tool [installed](https://docs.osaas.io/osaas-api-docs/docs/cli/usage.html). You need version v0.14.2 or higher.

For best guaranteed performance we recommend purchasing a reservation for at least 1 single premium node (200 EUR per month) but not required to getting started.

## Live Transcoding and CDN pull stream

In this scenario the CDN pulls the stream from the encoder instance in Open Source Cloud. We strongly recommend to place a CDN origin shield between the CDN distribution nodes and the encoder instance acting as origin.

![live_encoding_cdn_pull](https://github.com/Eyevinn/osaas/assets/7220788/ed706d5c-452a-4988-a309-275acca62d44)

### Step 1: Setup secrets

Go to the [web user interface](https://app.osaas.io/) and in the navigation menu on the left choose Settings. Click on the tab API and copy the Personal access token to the clipboard. Store this token in your terminal’s environment. Replace <personal-access-token> below with your token in the clipboard.

```bash
% export OSC_ACCESS_TOKEN=<personal-access-token>
```

Go back to the web user interface and navigate to the service called [Eyevinn Live Encoding](https://app.osaas.io/dashboard/service/eyevinn-live-encoding). Click on the tab Service Secrets and the button New Secret.

![Skärmavbild 2024-07-11 kl  07 39 00](https://github.com/Eyevinn/osaas/assets/7220788/5e6676fd-5894-46ed-82eb-20aba009e52a)

Create a secret called `streamkeya` containing `mysecretkey`. This will be the stream key the live production software will need to be able to push the stream to the encoder.

### Step 2: Create encoder instance

In the web user interface click on the button "Create encoder +" and enter the following in the instance creation dialog.

![Skärmavbild 2024-07-11 kl  07 41 57](https://github.com/Eyevinn/osaas/assets/7220788/11886ffa-82f8-4f3b-9656-1ff794eecce5)

 - Name: `guide`
 - HlsOnly: `true`
 - StreamKey: `{{secrets.streamkeya}}`

### Step 3: Start encoder

Once the instance is up and running you can use the REST API it provides to start and stop the encoder. API documentation is available at `https://<instance-url>/api/docs` for example https://demo-guide.eyevinn-live-encoding.auto.prod.osaas.io/api/docs
