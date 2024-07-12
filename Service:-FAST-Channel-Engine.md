# Getting started

This tutorial walks you through how to setup linear TV channels for streaming in Open Source Cloud. Based on manifest-manipulation technology and reusing the already transcoded on-demand files no live encoding or transcoding is necessary. This enables you to create linear TV channels where the quality of the on-demand files are maintained.

Providing this service is the open source project [Channel Engine](https://app.osaas.io/dashboard/service/channel-engine) and it is available as a service in Open Source Cloud.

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





