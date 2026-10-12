# Getting Started

SRT to WHEP application ingests MPEG-TS over SRT stream and outputs to WebRTC using WHEP signaling protocol. Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/eyevinn-srt-whep) to quickly get you started.

One use case of this bridge is for a reporter or commentator on the field to be able to watch the program output without having any particular hardware or software. Should be noted that the bridge is just a bridge and not a service for distributing to a large audience.
In combination with [Open Source Cloud Intercom](https://app.osaas.io/dashboard/service/eyevinn-intercom-manager) you would have both four-wire communication and program output using only a standard web browser.

![srt_to_whep_bridge](https://github.com/user-attachments/assets/d36a786e-7277-42a1-81f8-426b070d7871)

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)

## Step 1: Create a bridge

Navigate to the [SRT WHEP Bridge service](https://app.osaas.io/dashboard/service/eyevinn-srt-whep) in Eyevinn Open Source Cloud web console. Press the button "Create bridge".

<img width="494" alt="Skärmavbild 2025-02-26 kl  16 45 04" src="https://github.com/user-attachments/assets/178ebfd7-cc54-4f88-8cc1-aee227c360f0" />

Enter the following details:

 - `Name`: the name of the bridge
 - `SourceIp`: the IP address to your SRT stream. The SRT stream needs to be in listener mode.
 - `SourcePort`: the port to your SRT stream.

## Step 2: Play SRT stream in browser

When the bridge is up and running you can use a WebRTC player that implements the WHEP protocol, for example the [WebRTC player](https://github.com/Eyevinn/webrtc-player) here: https://webrtc.player.eyevinn.technology/ (which is by the way also open source).

Enter the URL to the SRT WHEP bridge followed by the path `/channel` in the WebRTC player for playback to start. You find the URL to the bridge on the instance card. In this example it is `https://eyevinnlab-guide.eyevinn-srt-whep.auto.prod-se.osaas.io` so for the player we provide the URL `https://eyevinnlab-guide.eyevinn-srt-whep.auto.prod-se.osaas.io/channel`.

Startup time may vary depending on your location but you will find that the latency is very low. The bridge does not transcode any video.

<img width="887" alt="Skärmavbild 2025-02-26 kl  16 49 19" src="https://github.com/user-attachments/assets/e8d75c72-5f4c-41ec-883c-2dac19b1d7fc" />

In the above screenshot you find an example where the SRT source is a test stream with time burned in to the video.

## Using the CLI

To create a bridge using the CLI you run:

```bash
% osc create eyevinn-srt-whep test \
  -o SourceIp="srt.osaas-testsrc" \
  -o SourcePort=9234
```

In this example, `srt.osaas-testsrc` is the internal DNS name (a ClusterIP Service named `srt` in the `osaas-testsrc` namespace) of a shared, always-on SRT test source provided for trying out the bridge. Internal DNS names like this only resolve within the same Kubernetes cluster, so they only work here because the test source and the bridge run in the same cluster. If you point `SourceIp` at your own SRT source instead, use its public IP or hostname rather than an internal DNS name from a different service/cluster.

and to remove it:

```bash
% osc remove eyevinn-srt-whep test
```