# Getting started

This tutorial walks you through how to setup linear TV channels for streaming in Open Source Cloud. Based on manifest-manipulation technology and reusing the already transcoded on-demand files no live encoding or transcoding is necessary. This enables you to create linear TV channels where the quality of the on-demand files are maintained.

Providing this service is the open source project [Channel Engine](https://app.osaas.io/dashboard/service/channel-engine) and it is available as a service in Open Source Cloud.

## What is FAST Channel Engine?
The FAST Channel Engine is a sustainable system for generating linear streaming channels from VOD content. Based on VOD2Live technology and the Eyevinn Channel Engine library, it enables organizations to create numerous FAST channels with significantly lower energy consumption compared to traditional live-transcoded FAST channels.

The system employs a flexible plugin architecture that enables various content sourcing mechanisms, ranging from simple looping of a single video to complex, scheduled programming with dynamic ad insertion capabilities.

## Key Benefits of the FAST Channel Engine
* Energy-efficient VOD2Live technology that eliminates redundant transcoding and packaging, consuming a fraction of the energy compared to traditional live-transcoded FAST channels.
* Multiple plugin options for different channel creation needs
* Ad insertion capabilities with preroll support across all plugins
* Passthrough of ad opportunity markers and proven integration with Server-Side Ad Insertion providers

The FAST Channel Engine is built on the open-source Eyevinn Channel Engine library and uses VOD2Live technology to create live-like channels from VOD content. The key differentiator from traditional FAST solutions is the elimination of live transcoding, which significantly reduces resource usage and energy consumption.

The system is designed to be highly configurable through environment variables and supports various deployment options from simple single-channel setups to complex multi-channel deployments with scheduling capabilities.

## Prerequisites

 - If you have not already done so, sign up for an [OSC account](https://app.osaas.io).
 - Video files transcoded to VOD files. This [documentation](https://docs.osaas.io/osaas.wiki/Solution%3A-VOD-Transcoding.html) describes how you can create these VOD files with Open Source Cloud services.

## Limitations

 - Only VOD files of HLS streaming format is supported. If you need to output a channel in both HLS and MPEG-DASH we recommend using a [Channel Engine Bridge](https://docs.osaas.io/osaas.wiki/Service%3A-Channel-Engine-Bridge.html) to a repackager origin.

## Linear channel from looping a VOD

The most basic example is to create a linear TV channel by looping a single VOD. In this example we will create a channel by looping the Channel Engine [promotion video here](https://lab.cdn.eyevinn.technology/Channel-Engine-Promo-Mar-2023-PnA8E-jw5x.mp4/manifest.m3u8): 

### Step 1: Create channel

Navigate to the [FAST Channel Engine service](https://app.osaas.io/dashboard/service/channel-engine) in OSC web user interface.

Click on button "Create channel +".

Enter the following values in the channel creation dialog.

 - Name: `guide`
 - Type: `Loop`
 - URL: `https://lab.cdn.eyevinn.technology/Channel-Engine-Promo-Mar-2023-PnA8E-jw5x.mp4/manifest.m3u8`
 - Demuxed audio: `false`
 - VTT Subtitles: `false`

Our VOD does not have demuxed audio (audio separated from video segments) and no VTT subtitles.

![Skärmavbild 2024-07-12 kl  14 21 44](https://github.com/user-attachments/assets/0b6fbfb8-7595-4993-8e1d-3bb44f5e2cb7)

Now press Create.

![Skärmavbild 2024-07-12 kl  14 23 23](https://github.com/user-attachments/assets/469d6b69-ada9-40c1-b744-45473c250cd6)

You can also create a channel using the [OSC command line tool](https://docs.osaas.io/osaas-api-docs/docs/cli/usage.html). Run the following command to create the channel.

```bash
% osc create channel-engine guide \
  -o type=Loop \
  -o url=https://lab.cdn.eyevinn.technology/Channel-Engine-Promo-Mar-2023-PnA8E-jw5x.mp4/manifest.m3u8 \
  -o opts.useDemuxedAudio=false \
  -o opts.useVttSubtitles=false

Instance created:
{
  id: 'demo-guide',
  name: 'guide',
  type: 'Loop',
  url: 'https://lab.cdn.eyevinn.technology/Channel-Engine-Promo-Mar-2023-PnA8E-jw5x.mp4/manifest.m3u8',
  opts: { useDemuxedAudio: false, useVttSubtitles: false },
  playback: 'https://demo.ce.prod.osaas.io/channels/guide/master.m3u8'
}
```

### Step 2: Watch channel

Provide the HLS capable video player with the HLS playback URL that you received and available in the instance card.

[![Skärmavbild 2024-07-12 kl  14 25 53](https://github.com/user-attachments/assets/677a8129-e2b7-4ad2-8b29-3f3707571f48)](https://hlsjs.video-dev.org/demo/?src=https%3A%2F%2Fdemo.ce.prod.osaas.io%2Fchannels%2Fguide%2Fmaster.m3u8&demoConfig=eyJlbmFibGVTdHJlYW1pbmciOnRydWUsImF1dG9SZWNvdmVyRXJyb3IiOnRydWUsInN0b3BPblN0YWxsIjpmYWxzZSwiZHVtcGZNUDQiOmZhbHNlLCJsZXZlbENhcHBpbmciOi0xLCJsaW1pdE1ldHJpY3MiOi0xfQ==)

## Linear channel from looping a playlist of VODs

In this example we will create a channel from looping a playlist of the following VOD files:

```
https://lab.cdn.eyevinn.technology/stswetvplus-promo-2023-5GBm231Mkz.mov/manifest.m3u8
https://lab.cdn.eyevinn.technology/Channel-Engine-Promo-Mar-2023-PnA8E-jw5x.mp4/manifest.m3u8
https://lab.cdn.eyevinn.technology/eyevinn-reel-feb-2023-_2Y7i4eOAi.mp4/manifest.m3u8
```

### Step 1: Create playlist

The playlist is a text file with a list of VOD URLs separated with newlines. You provide the engine with a URL to this playlist so it needs to be public accessible. There are many ways but for the purpose of this guide we will be using a Gist on GitHub.

1. Go to https://gist.github.com
2. Enter a name of the playlist in Filename (e.g. playlist.txt)
3. Enter a list of URL to a VOD (one per line)
4. Press Create public gist (green button)
5. Press "Raw" on your created playlist file
6. Copy the URL to the created playlist file e.g. `https://gist.githubusercontent.com/birme/bc8854436a2b3cdbc891efdaa960b528/raw/52fcdfba0cf05ca8c13185b27e6767d6ebdd8a7f/gistfile1.txt`

### Step 2: Create channel

Navigate to the [FAST Channel Engine service](https://app.osaas.io/dashboard/service/channel-engine) in OSC web user interface.

Click on button "Create channel +".

Enter the following values in the channel creation dialog.

 - Name: `guide`
 - Type: `Playlist`
 - URL: `https://gist.githubusercontent.com/birme/bc8854436a2b3cdbc891efdaa960b528/raw/52fcdfba0cf05ca8c13185b27e6767d6ebdd8a7f/gistfile1.txt`
 - Demuxed audio: `false`
 - VTT Subtitles: `false`

Our VOD files does not have demuxed audio (audio separated from video segments) and no VTT subtitles.

![Skärmavbild 2024-07-12 kl  14 46 47](https://github.com/user-attachments/assets/16244d6a-df2d-4ee6-8c25-58fd3c8e93b9)

Now press Create.

You can also create a channel using the [OSC command line tool](https://docs.osaas.io/osaas-api-docs/docs/cli/usage.html). Run the following command to create the channel.

```bash
% osc create channel-engine guide \
  -o type=Playlist \
  -o url=https://gist.githubusercontent.com/birme/bc8854436a2b3cdbc891efdaa960b528/raw/52fcdfba0cf05ca8c13185b27e6767d6ebdd8a7f/gistfile1.txt \
  -o opts.useDemuxedAudio=false \
  -o opts.useVttSubtitles=false

Instance created:
{
  id: 'demo-guide',
  name: 'guide',
  type: 'Playlist',
  url: 'https://gist.githubusercontent.com/birme/bc8854436a2b3cdbc891efdaa960b528/raw/52fcdfba0cf05ca8c13185b27e6767d6ebdd8a7f/gistfile1.txt',
  opts: { useDemuxedAudio: false, useVttSubtitles: false },
  playback: 'https://demo.ce.prod.osaas.io/channels/guide/master.m3u8'
}
```

### Step 2: Watch channel

Provide the HLS capable video player with the HLS playback URL that you received and available in the instance card.

## Linear channel using a WebHook

In this example we will configure the engine to call a webhook that responds with a VOD URL of what to play next. This enables a more dynamic channel where decision of what to play can be taken just in time. We will use the [Birme Lambda](https://docs.osaas.io/osaas.wiki/Service%3A-Birme-Lambda.html) service for this example webhook.

### Step 1: Lambda code for the webhook

We will develop a basic webhook in Javascript that picks a random VOD from a list for VODs and inserts a pre-roll house ad in the beginning.

```
const { randomUUID } = require('crypto');

exports.handler = async (event) => {
  const channelId = event.query.channelId;
  console.log(`Requesting next VOD for channel ${channelId}`);

  const vods = [
    'https://lab.cdn.eyevinn.technology/stswetvplus-promo-2023-5GBm231Mkz.mov/manifest.m3u8',
    'https://lab.cdn.eyevinn.technology/Channel-Engine-Promo-Mar-2023-PnA8E-jw5x.mp4/manifest.m3u8',
    'https://lab.cdn.eyevinn.technology/eyevinn-reel-feb-2023-_2Y7i4eOAi.mp4/manifest.m3u8'
  ];
  return {
    body: {
      id: randomUUID(),
      title: 'Example',
      hlsUrl: vods[Math.floor(Math.random() * vods.length)],
      prerollUrl: 'https://maitv-vod.lab.eyevinn.technology/VINN.mp4/master.m3u8',
      prerollDurationMs: 105000
    }
  };
};
```

We save this code to a file we call `index.js`

### Step 2: Bundle the code

We need to bundle this code in a zip file so we can upload it to a Birme Lambda instance.

```
zip bundle.zip index.js
```

### Step 3: Create Lambda and upload code

We will create a Lambda instance in the [web user interface](https://app.osaas.io/dashboard/service/birme-lambda) that we call `webhook`.

![Skärmavbild 2024-09-20 kl  23 19 57](https://github.com/user-attachments/assets/00defa0c-baf8-46c5-a7f3-3703e014f709)

The URL to the Lambda is then `https://eyevinn-webhook.birme-lambda.auto.prod.osaas.io` (replace `eyevinn` with your tenant id).

We upload the file using `curl` but other tools can be used as well.

```
curl -v -H 'Authorization: Bearer <SAT>' -F upload=@bundle.zip https://eyevinn-webhook.birme-lambda.auto.prod.osaas.io/upload
```

Replace `<SAT>` with the Service Access Token that you have acquired. Example on how to acquire a service access token is found [here](https://docs.osaas.io/osaas-api-docs/docs/index.html#example-acquire-an-sat-for-fast-engine-as-a-service).

### Step 4: Create channel

When we now create the channel we choose the plugin `WebHook` and the URL to the Lambda event request endpoint, which in this case is `https://eyevinn-webhook.birme-lambda.auto.prod.osaas.io/event`

![Skärmavbild 2024-09-20 kl  23 24 40](https://github.com/user-attachments/assets/60a6f152-1f71-4f17-add1-21d6e07ec5d7)

### Step 5: Watch

Provide the HLS capable video player with the HLS playback URL that you received and available in the instance card.

## Insertion of mid-roll ad opportunities

We are now going to describe how to insert ad opportunities in the stream to enable monetization with in-stream ads. The way this works is that we will insert a "house ad" in the source VOD that is played out by the engine. This house ad gives an opportunity to be replaced using a server-side ad inserter (Yospace, AWS MediaTailor, Nowtilus, to mention a few). The server-side ad inserter is connected to the ad  server who takes decision on what ads to serve for a particular user or session.

![1*H0zjpw60Ya31dEElKBwoaA](https://github.com/user-attachments/assets/32f14ae6-7f5e-4668-a1ae-add29df0002e)

The diagram above illustrates how a setup can look and in this case using the open source [Test Adserver](https://app.osaas.io/dashboard/service/eyevinn-test-adserver) to emulate a real ad server.

To insert house ad in the source VOD we can use the [HLS VOD Stitcher](https://docs.osaas.io/osaas.wiki/Service%3A-HLS-VOD-Stitcher.html) available in Open Source Cloud.

### Step 1: Create stitcher

Launch an HLS VOD Stitcher instance.

<img width="664" alt="Skärmavbild 2024-09-23 kl  23 33 06" src="https://github.com/user-attachments/assets/8029bacd-f76d-421c-89c6-591385585f7c">

This stitcher instance is a proxy between the original source VOD and the engine and will insert another VOD at the instructed position. We instruct the proxy the location of the source VOD, location of the VOD to insert and at what position to insert it by constructing a payload that is passed to the proxy as a query parameter.

### Step 2: Generate payload for stitcher

The payload is a base64 encoded JSON and can look like this.

```json
{
  "uri": "https://maitv-vod.lab.eyevinn.technology/UNHINGED_Trailer_2020.mp4/master.m3u8",
  "breaks": [
    { "pos": 20000, "duration": 15000, "url": "https://maitv-vod.lab.eyevinn.technology/VINN.mp4/master.m3u8" }
  ]
}
```

When you base64 encode the above JSON you get:

```
ewogICJ1cmkiOiAiaHR0cHM6Ly9tYWl0di12b2QubGFiLmV5ZXZpbm4udGVjaG5vbG9neS9VTkhJTkdFRF9UcmFpbGVyXzIwMjAubXA0L21hc3Rlci5tM3U4IiwKICAiYnJlYWtzIjogWwogICAgeyAicG9zIjogMjAwMDAsICJkdXJhdGlvbiI6IDE1MDAwLCAidXJsIjogImh0dHBzOi8vbWFpdHYtdm9kLmxhYi5leWV2aW5uLnRlY2hub2xvZ3kvVklOTi5tcDQvbWFzdGVyLm0zdTgiIH0KICBdCn0=
```

### Step 3: Test the payload

We can test this payload by providing it to the stitcher we created. Open up the following URL in an HLS video player:

```
https://eyevinn-guide.eyevinn-lambda-stitch.auto.prod.osaas.io/stitch/master.m3u8?payload=ewogICJ1cmkiOiAiaHR0cHM6Ly9tYWl0di12b2QubGFiLmV5ZXZpbm4udGVjaG5vbG9neS9VTkhJTkdFRF9UcmFpbGVyXzIwMjAubXA0L21hc3Rlci5tM3U4IiwKICAiYnJlYWtzIjogWwogICAgeyAicG9zIjogMjAwMDAsICJkdXJhdGlvbiI6IDE1MDAwLCAidXJsIjogImh0dHBzOi8vbWFpdHYtdm9kLmxhYi5leWV2aW5uLnRlY2hub2xvZ3kvVklOTi5tcDQvbWFzdGVyLm0zdTgiIH0KICBdCn0=
```

When playing this you will see that around 20 seconds in the VOD you see the house ad.

### Step 4: Use the stitched VOD as source

As an example we will create channel where we use the stitched VOD as the source VOD. Create a playlist containing the URL above:

```
https://eyevinn-guide.eyevinn-lambda-stitch.auto.prod.osaas.io/stitch/master.m3u8?payload=ewogICJ1cmkiOiAiaHR0cHM6Ly9tYWl0di12b2QubGFiLmV5ZXZpbm4udGVjaG5vbG9neS9VTkhJTkdFRF9UcmFpbGVyXzIwMjAubXA0L21hc3Rlci5tM3U4IiwKICAiYnJlYWtzIjogWwogICAgeyAicG9zIjogMjAwMDAsICJkdXJhdGlvbiI6IDE1MDAwLCAidXJsIjogImh0dHBzOi8vbWFpdHYtdm9kLmxhYi5leWV2aW5uLnRlY2hub2xvZ3kvVklOTi5tcDQvbWFzdGVyLm0zdTgiIH0KICBdCn0=
```

Provide this playlist when creating the channel.

<img width="548" alt="Skärmavbild 2024-09-23 kl  23 50 44" src="https://github.com/user-attachments/assets/f2d3238d-7065-46b7-b90f-80b13a28700f">

If using a WebHook you would provide the stitch VOD as the next VOD to play in the response. For example given this webhook:

```
const { randomUUID } = require('crypto');

exports.handler = async (event) => {
  const channelId = event.query.channelId;
  console.log(`Requesting next VOD for channel ${channelId}`);

  const vods = [
    'https://lab.cdn.eyevinn.technology/stswetvplus-promo-2023-5GBm231Mkz.mov/manifest.m3u8',
    'https://lab.cdn.eyevinn.technology/Channel-Engine-Promo-Mar-2023-PnA8E-jw5x.mp4/manifest.m3u8',
    'https://lab.cdn.eyevinn.technology/eyevinn-reel-feb-2023-_2Y7i4eOAi.mp4/manifest.m3u8'
  ];
  const vod = vods[Math.floor(Math.random() * vods.length)];
  const payload = {
    "uri": vod,
    "breaks": [
      { "pos": 20000, "duration": 15000, "url": "https://maitv-vod.lab.eyevinn.technology/VINN.mp4/master.m3u8" }
    ]
  };
  const encodedPayload = Buffer.from(JSON.stringify(payload)).toString('base64');
  return {
    body: {
      id: randomUUID(),
      title: 'Example',
      hlsUrl: 'https://eyevinn-guide.eyevinn-lambda-stitch.auto.prod.osaas.io/stitch/master.m3u8?payload=' + encodedPayload
    }
  };
};
```

### Step 5: Watch channel

Now when playing the channel we created you will find that 20 seconds into the VOD there will be house ad inserted. When this channel is passed to an server-side ad inserter this house ad will be replaced with ad decided by the ad server. This is outside the scope of this guide.

<img width="416" alt="Skärmavbild 2024-09-23 kl  23 55 57" src="https://github.com/user-attachments/assets/30b9356b-f111-4163-a0d8-8daa5b47c22d">

