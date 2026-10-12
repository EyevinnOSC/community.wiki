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

You will create one encoder instance for each live stream you want to distribute.

### Step 3: Start encoder

Once the instance is up and running you can use the REST API it provides to start and stop the encoder. API documentation is available at `https://<instance-url>/api/docs` for example https://demo-guide.eyevinn-live-encoding.auto.prod-se.osaas.io/api/docs

You can also use the OSC command line tool to start and stop the encoder.

```bash
% osc live start-multi guide
Start streaming to rtmp://203.0.113.10:10500/live/mysecretkey and watch at https://demo-guide.eyevinn-live-encoding.auto.prod-se.osaas.io/origin/hls/index.m3u8
```

In the above example `guide` is the name of the encoder instance.

Now you can configure your live production software (for example OBS) to send the RTMP stream to, in this example,  `rtmp://203.0.113.10:10500/live/mysecretkey`.

### Step 4: Watch the stream

You can play the HLS stream directly from the origin by opening an HLS capable video player to the address returned by the OSC tool. In this example it was `https://demo-guide.eyevinn-live-encoding.auto.prod-se.osaas.io/origin/hls/index.m3u8`.

![Skärmavbild 2024-07-11 kl  07 47 36](https://github.com/Eyevinn/osaas/assets/7220788/d4eaab16-b2b9-49f4-8e52-56852ecb78f0)

### Step 5: Stop the stream

To stop the stream you can use the OSC command line tool and run the following command in your terminal.

```bash
% osc live stop-multi guide
```

### Step 6: Configure CDN

Configure your CDN and CDN origin shield to fetch the stream from the URL that you tested with your video player.

## Live Transcoding and push to WebDAV origin

In this scenario the live encoder push the stream to a WebDAV compatible origin that can receive HLS for example AWS Media Package.

![live_encoding_cdn_push](https://github.com/Eyevinn/osaas/assets/7220788/f1052ce9-af5c-4340-9660-eebdaec810f6)

### Step 1: Setup origin

In this example we will create an AWS Media Package origin. Create a channel in the AWS user interface.

![Skärmavbild 2024-07-09 kl  22 08 02](https://github.com/Eyevinn/osaas/assets/7220788/cad8e4d1-f022-4152-b4c4-f2c97abb59a6)

Note down the URL, username and password for one of the HLS ingest endpoints.

### Step 2: Setup secrets

Create a secret called `streamkeya` containing `mysecretkey`. This will be the stream key the live production software will need to be able to push the stream to the encoder.

Create a secret for the HLS ingest endpoint to push to.

- `mediapackageingest=https://<username>:<password>@<URL>`

where <URL> is in the format xxxxx.mediapackage.xxxxxx.amazonaws.com/in/v2/146950c8d69d45c7a20f2995803d622e/146950c8d69d45c7a20f2995803d622e/channel

### Step 2: Create encoder instance

In the web user interface click on the button "Create encoder +" and enter the following in the instance creation dialog.

![Skärmavbild 2024-07-11 kl  09 37 07](https://github.com/Eyevinn/osaas/assets/7220788/8c2be64d-7420-4669-a483-2431dfe9452e)

 - Name: `guide`
 - HlsOnly: `true`
 - StreamKey: `{{secrets.streamkeya}}`
 - OutputUrl: `{{secrets.mediapackageinget}}`

You will create one encoder instance for each live stream you want to distribute.

### Step 3: Start encoder

Once the instance is up and running you can use the REST API it provides to start and stop the encoder. API documentation is available at `https://<instance-url>/api/docs` for example https://demo-guide.eyevinn-live-encoding.auto.prod-se.osaas.io/api/docs

You can also use the OSC command line tool to start and stop the encoder.

```bash
% osc live start-multi guide
Start streaming to rtmp://203.0.113.10:10500/live/mysecretkey and watch at https://demo-guide.eyevinn-live-encoding.auto.prod-se.osaas.io/origin/hls/index.m3u8
```
In the above example `guide` is the name of the encoder instance.

Now you can configure your live production software (for example OBS) to send the RTMP stream to, in this example,  `rtmp://203.0.113.10:10500/live/mysecretkey`.

### Step 4: Setup origin endpoints

Create two origin endpoints in AWS Media Package channel. One for HLS and one for MPEG-DASH

![Skärmavbild 2024-07-11 kl  09 56 20](https://github.com/Eyevinn/osaas/assets/7220788/33486df4-d720-463e-b70d-f8e9fde9ce2e)

Copy the playback URLs for HLS and MPEG-DASH and provide it to the video player. In the screenshot below we are using the DASH-IF reference MPEG-DASH player.

![Skärmavbild 2024-07-11 kl  09 55 58](https://github.com/Eyevinn/osaas/assets/7220788/0c55575c-ac92-4df4-9bfd-385e083080fb)

With AWS Media Package you have the option to encrypt the stream and apply DRM protection.