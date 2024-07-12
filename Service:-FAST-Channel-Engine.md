# Getting started

This tutorial walks you through how to setup linear TV channels for streaming in Open Source Cloud. Based on manifest-manipulation technology and reusing the already transcoded on-demand files no live encoding or transcoding is necessary. This enables you to create linear TV channels where the quality of the on-demand files are maintained.

Providing this service is the open source project [Channel Engine](https://app.osaas.io/dashboard/service/channel-engine) and it is available as a service in Open Source Cloud.

## Prerequisites

 - If you have not already done so, sign up for an [OSC account](https://app.osaas.io).
 - Video files transcoded to VOD files. This [documentation](https://docs.osaas.io/osaas.wiki/Solution%3A-VOD-Transcoding.html) describes how you can create these VOD files with Open Source Cloud services.

## Limitations

 - Only VOD files of HLS streaming format is supported. If you need to output a channel in both HLS and MPEG-DASH we recommend using a [Channel Engine Bridge](https://docs.osaas.io/osaas.wiki/Service%3A-Channel-Engine-Bridge.html) to a repackager origin.

## Linear channel from looping a VOD

The most basic example is to create a linear TV channel by looping a single VOD.
