# Eyevinn Crowdcast

Crowdcast is a solution that enables viewers or a crowd to participate in a TV production by just using the cameras on their phone. It based on the following open source projects made available as services:

- [Symphony Media Bridge](https://app.osaas.io/browse/eyevinn-docker-wrtc-sfu) - a high performance WebRTC SFU
- [Symphony Media Bridge WHIP Gateway](https://app.osaas.io/browse/eyevinn-smb-whip-bridge) - provides a standardized WebRTC ingest interface to Symphony Media Bridge
- [Symphony Media Bridge WHEP Gateway](https://app.osaas.io/browse/eyevinn-wrtc-egress) - provides a standardized WebRTC playback interface to Symphony Media Bridge
- [Join Live](https://app.osaas.io/browse/eyevinn-join-live) - the web application for the crowd and editor

<img width="1290" height="653" alt="crowdcast" src="https://github.com/user-attachments/assets/5acff446-fc40-4e15-9dcb-2519398812da" />

## Prerequisites

- If you have not already done so, sign up for an OSC account, you can create on on [osaas.io](https://www.osaas.io/).

## Getting Started

The easiest and quickest way to get started is to deploy the Crowdcast solution in Open Source Cloud. It will create the necessary instances and you are immediately up and running.

Navigate to the [Solutions](https://app.osaas.io/dashboard/solutions) section in the OSC web console. Click on the solution card called Crowdcast.

<img width="563" height="486" alt="Skärmavbild 2025-10-03 kl  18 08 12" src="https://github.com/user-attachments/assets/7f61d8c5-0846-4e16-9cb8-390b6cd930cd" />

Fill in the form:

 - **crowdcast_name**: the name of the Crowdcast solution.
 - **smb_api_key**: set an API key for the Symphony Media Bridge.
 - **whip_key**: set a key for clients sending media into your solution.

<img width="770" height="666" alt="Skärmavbild 2025-10-03 kl  18 08 41" src="https://github.com/user-attachments/assets/bec6904f-3067-4b03-b407-2d9c70070005" />

Then press the button Deploy.

When the deployment is completed navigate to the [Join Live](https://app.osaas.io/browse/eyevinn-join-live) service and click on the instance card with the same name as your solution.

<img width="1234" height="693" alt="Skärmavbild 2025-10-03 kl  18 12 15" src="https://github.com/user-attachments/assets/7f897ae0-a60f-4336-846b-ba8b7fe0c290" />

Then you are presented with the editor view.

<img width="1519" height="968" alt="Skärmavbild 2025-10-03 kl  18 12 43" src="https://github.com/user-attachments/assets/5fd0e3cf-328a-4d57-bd0c-dce94dded949" />

Click on the "QR Code" button to open the window with the QR code your viewers will use. This window you can use as a browser source in OBS to present it to the viewers.

<img width="1516" height="917" alt="Skärmavbild 2025-10-03 kl  18 13 56" src="https://github.com/user-attachments/assets/cb94ddc7-7536-4a89-b165-39648ff68212" />

