# Getting Started

Symphony Media Bridge is an open source WebRTC Selective Forwarding Unit (SFU) that routes real-time media between participants without transcoding. By forwarding streams selectively rather than mixing them, it reduces server CPU usage while giving each participant control over which streams they receive. It is suited for multi-participant video conferencing, live production workflows, and WebRTC distribution applications. Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/eyevinn-docker-wrtc-sfu).

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)

## Step 1: Create a Symphony Media Bridge instance

Navigate to the [Symphony Media Bridge service in the Eyevinn OSC web console](https://app.osaas.io/dashboard/service/eyevinn-docker-wrtc-sfu). Click **Create docker-wrtc-sfu** and fill in:

| Field | Description |
|---|---|
| **Name** | Short alphanumeric name for your instance |
| **ApiKey** | API key for authenticating HTTP API requests. The default value is `eyevinn` — change this for any production deployment. |

Click the instance card once the status turns green and **running**.

> Store your ApiKey as an OSC Service Secret and reference it with `{{secrets.apikey}}` rather than entering it in plaintext. See [Working with Secrets](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html).

## Step 2: Verify the instance is running

The SFU health endpoint is at the root path:

```bash
curl https://<your-instance-url>/
```

A `200 OK` response confirms the bridge is ready.

## Step 3: Interact with the HTTP API

All management endpoints require the `X-APIkey` header. The `Authorization: Bearer <key>` header is also accepted as an alternative.

```bash
# List active conferences
curl https://<your-instance-url>/conferences \
  -H "X-APIkey: <your-api-key>"
```

```bash
# Create a conference
curl -X POST https://<your-instance-url>/conferences \
  -H "Content-Type: application/json" \
  -H "X-APIkey: <your-api-key>" \
  -d '{"last-n": 3}'
```

The response includes an `id` field identifying the new conference. Use this ID to add endpoints and manage participants.

> **Conference auto-expiry**: Conferences are automatically removed after 60 seconds of inactivity (no active endpoints). Design your signaling logic to recreate or rejoin conferences if participants reconnect after an idle period.

## Step 4: Connect participants

Participants connect via WebRTC using the SFU's signaling API. The typical flow:

1. Create a conference (Step 3)
2. Create an endpoint for each participant: `POST /conferences/{conferenceId}/endpoints`
3. Exchange SDP offer/answer through the endpoint API
4. The SFU forwards media streams between endpoints

See the [Symphony Media Bridge documentation](https://github.com/Eyevinn/docker-wrtc-sfu) for the full signaling protocol and SDP exchange details.

## CLI usage

```bash
osc create eyevinn-docker-wrtc-sfu mysfu -o ApiKey="mysecretkey"
```

## Resources

- [Symphony Media Bridge on GitHub](https://github.com/Eyevinn/docker-wrtc-sfu)
- [Symphony Media Bridge WHIP Gateway](https://docs.osaas.io/osaas.wiki/Service%3A-Symphony-Media-Bridge-WHIP-Gateway.html) — WHIP ingest companion service
- [Symphony Media Bridge WHEP Gateway](https://docs.osaas.io/osaas.wiki/Service%3A-Symphony-Media-Bridge-WHEP-Gateway.html) — WHEP egress companion service
- [Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/eyevinn-docker-wrtc-sfu)
