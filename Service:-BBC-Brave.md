# Getting Started

Brave is the BBC's open-source live video mixer and routing engine. It lets you ingest multiple live video sources (RTMP, HLS, WebRTC, test patterns), mix or switch between them in real time, and output to RTMP or HLS destinations — all through a REST API or its browser-based editor. Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/bbc-brave).

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)
- A STUN server URL is required for WebRTC inputs/outputs. You can use the public Google STUN server (`stun:stun.l.google.com:19302`) for testing, but a dedicated TURN server is recommended for production.

## Step 1: Create a Brave instance

Navigate to the [Brave service in Eyevinn OSC](https://app.osaas.io/dashboard/service/bbc-brave), click **Create brave**, and fill in:

| Field | Value |
|-------|-------|
| **Name** | A short identifier, e.g. `mixer` |
| **StunServer** | STUN server URL, e.g. `stun:stun.l.google.com:19302` |
| **TurnServer** | *(Optional)* TURN server URL for NAT traversal |

Click **Create**. When the status indicator turns green, click the instance card to get the base URL.

## Step 2: Access the editor

Open `https://{instance-url}/` in a browser to reach the Brave web editor. From here you can add inputs, configure mixers, and set up outputs using a visual interface.

## Step 3: Add inputs and outputs via the REST API

Brave exposes a REST API at `https://{instance-url}/api/v1`.

**Add an RTMP input:**

```bash
curl -X POST https://{instance-url}/api/v1/inputs \
  -H 'Content-Type: application/json' \
  -d '{"type": "rtmp"}'
```

The response includes the RTMP ingest URL to push your stream to.

**Add an HLS output:**

```bash
curl -X POST https://{instance-url}/api/v1/outputs \
  -H 'Content-Type: application/json' \
  -d '{"type": "hls"}'
```

**List all sources:**

```bash
curl https://{instance-url}/api/v1/inputs
curl https://{instance-url}/api/v1/outputs
```

## CLI Usage

```bash
osc create bbc-brave mixer -o StunServer="stun:stun.l.google.com:19302"
```

## Resources

- [Brave documentation](https://github.com/bbc/brave/blob/master/docs/README.md)
- [GitHub — bbc/brave](https://github.com/bbc/brave)
