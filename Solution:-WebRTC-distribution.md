# Getting Started

This tutorial walks you through using Open Source Cloud for WebRTC based distribution in a standardized way. The solution is based on a single or multi-node distribution network of [Symphony Media Bridges](https://github.com/finos/SymphonyMediaBridge) (SMB). SMB is an open source media server application that handles audio, video and screen sharing media streams in an RTC conference system. In combination with the SMB WHIP and SMB WHEP gateways available in Open Source Cloud the solution offers a standardized way for ingest and playback. Enabling the use of clients that is not tied to a specific media server.

<img width="960" alt="Bild2" src="https://github.com/user-attachments/assets/cd47d742-6b49-4ebe-b1f5-94a45cf3e712">

The SMB distribution network is either hosted by yourself or managed by us a managed service. Contact our [sales](mailto:sales@eyevinn.se) for more details on this option.

This solution is based on the following open source projects made available as a service:

- [Symphony Media Bridge WHIP gateway](https://app.osaas.io/dashboard/service/eyevinn-smb-whip-bridge)
- [Symphony Media Bridge WHEP gateway](https://app.osaas.io/dashboard/service/eyevinn-wrtc-egress)

And in this example we will use a [Web WHIP client](https://web.whip.eyevinn.technology/) and [Web WHEP player](https://webrtc.player.eyevinn.technology/) based on open source libraries developed by Eyevinn. For simplicity this example is also limited to a single-node distribution network.

<img width="960" alt="Bild1" src="https://github.com/user-attachments/assets/01e70227-efe7-4ebd-8082-a18ea5d22436">

## Prerequisites

- If you have not already done so, sign up for an OSC account.
- 2 remaining services on your subscription plan or individually purchased the services included in this solution.
- Symphony Media Bridge SFU node online

## Step 1: Create WHEP gateway

We will start by creating the WHEP gateway and before launching an instance we will create the secrets we need. Create two service secrets in the Symphony Media Bridge WHEP gateway service in the OSC web user interface.

- `smburl=https://smb-node1.example.org/`
- `smbapikey=mysecret`

Then we will create the WHEP gateway by clicking on the button "Create gateway" in the web user interface.

![Skärmavbild 2024-08-22 kl  00 26 42](https://github.com/user-attachments/assets/7a62009c-2b97-4c27-95ce-6133010fa354)

Then enter the following values in the create instance dialog.

![Skärmavbild 2024-08-22 kl  00 28 12](https://github.com/user-attachments/assets/fa70dc63-fd74-4ca8-89eb-c4aef43de749)

Press the button Create and wait for the instance to be in status Running.

![Skärmavbild 2024-08-22 kl  00 29 09](https://github.com/user-attachments/assets/e66bf7e7-3f83-448d-9aef-3ed4b6f57be6)

Copy to clipboard the URL to the instance.

## Step 2: Create WHIP gateway

Next step is to create the WHIP gateway and first we need to create two service secrets in the Symphony Media Bridge WHIP gateway service in the OSC web user interface.

- `smburl=https://smb-node1.example.org/`
- `smbapikey=mysecret`

Then we will create the WHIP gateway by clicking on the button "Create gateway" in the web user interface. Then enter the following values in the create instance dialog.

![Skärmavbild 2024-08-22 kl  00 33 17](https://github.com/user-attachments/assets/228b85de-9a96-4d95-b1e3-eab9a38e699f)

As `WhepEndpointUrl` we enter the address to the WHEP gateway that we copied to the clipboard.

## Step 3: Send media

Now that we have a WHIP gateway up and running we can use a WHIP compatible client to send media to Symphony Media Bridge. An example of a web browser based WHIP client is available at https://web.whip.eyevinn.technology/ that we can use.

Enter the address https://demo-guide.eyevinn-smb-whip-bridge.auto.prod-se.osaas.io/api/v2/whip/sfu-broadcaster as WHIP URL in the client. Replace `demo` with the name of your tenant. Enter the api-key guide that we chosen in the Authorization field. Then press the button Camera and you will receive a WHIP resource URL if everything is correctly working.

![Skärmavbild 2024-08-22 kl  00 37 06](https://github.com/user-attachments/assets/3ed4ed68-699a-4399-9a17-92f1c632e2bd)

Scroll down the page and find the Resources section and you will find the id of the channel. In this case it starts with `26ef7e3...`

![Skärmavbild 2024-08-22 kl  00 37 38](https://github.com/user-attachments/assets/5f0f64bc-7a09-4760-ba4f-75853ada7904)

## Step 4: Playback media

To playback the media we can now go to a WHEP compatible web player. In this example we will use the open source [Eyevinn Web Player](https://web.player.eyevinn.technology/?manifest=https%3A%2F%2Fdemo-guide.eyevinn-wrtc-egress.auto.prod-se.osaas.io%2Fwhep%2Fchannel%2F26ef7e3f-0540-41f0-bd33-b4939f956ffd) that has inbuilt support for WHEP. In the example from the screenshot we will point the player to the WHEP URL at [https://demo-guide.eyevinn-wrtc-egress.auto.prod-se.osaas.io/whep/channel/26ef7e3f-0540-41f0-bd33-b4939f956ffd](https://web.player.eyevinn.technology/?manifest=https%3A%2F%2Fdemo-guide.eyevinn-wrtc-egress.auto.prod-se.osaas.io%2Fwhep%2Fchannel%2F26ef7e3f-0540-41f0-bd33-b4939f956ffd).

![Skärmavbild 2024-08-22 kl  00 39 38](https://github.com/user-attachments/assets/242a03cf-dcec-4a1b-8309-02a25a236a8e)

Now you have successfully distributed a WebRTC stream from a web client to a web player over a Symphony Media Bridge powered distribution network.