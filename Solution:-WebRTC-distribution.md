# Getting Started

This tutorial walks you through using Open Source Cloud for WebRTC based distribution in a standardized way. The solution is based on a single or multi-node distribution network of [Symphony Media Bridges](https://github.com/finos/SymphonyMediaBridge) (SMB). SMB is an open source media server application that handles audio, video and screen sharing media streams in an RTC conference system. In combination with the SMB WHIP and SMB WHEP gateways available in Open Source Cloud the solution offers a standardized way for ingest and playback. Enabling the use of clients that is not tied to a specific media server.

<img width="960" alt="Bild2" src="https://github.com/user-attachments/assets/cd47d742-6b49-4ebe-b1f5-94a45cf3e712">

The SMB distribution network is either hosted by yourself or managed by us a managed service. Contact our [sales](mailto:sales@eyevinn.se) for more details on this option.

This solution is based on the following open source projects made available as a service:

- [Symphony Media Bridge WHIP gateway](https://app.osaas.io/dashboard/service/eyevinn-smb-whip-bridge)
- [Symphony Media Bridge WHEP gateway](https://app.osaas.io/dashboard/service/eyevinn-wrtc-egress)

And in this example we will use a [Web WHIP client](https://web.whip.eyevinn.technology/) and [Web WHEP player](https://webrtc.player.eyevinn.technology/) based on open source libraries developed by Eyevinn. For simplicity this example is also limited to a single-node distribution network.

<img width="960" alt="Bild1" src="https://github.com/user-attachments/assets/01e70227-efe7-4ebd-8082-a18ea5d22436">

