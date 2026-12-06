# Open Live — Setup Guide

<div align="center">
  <img width="2188" alt="Open Live System Architecture" src="https://github.com/user-attachments/assets/36c21086-6284-4a48-9ce9-32cbd2b39ebb" />
</div>

This guide covers the different ways to run Open Live and Open Live Studio, and how to connect them to a Strom media pipeline instance.

---

## Open Live and Open Live Studio on OSC

Deploy the full stack on [Open Source Cloud (OSC)](https://www.osaas.io).

### 1. CouchDB

Open Live uses CouchDB as its document store.

1. In the OSC dashboard, go to **Services** and search for **CouchDB**. Click **Create CouchDB**, then **Advanced**.
2. Choose a name and password and create the instance. Note the password — you will need it later.

> **Important:** Use only alphanumeric characters in your password. Special characters like `@`, `:`, `/`, or `#` will break the database connection URL.

<div align="center">
  <img width="509" alt="CouchDB create instance" src="https://github.com/user-attachments/assets/7a6cb350-c8c4-44ec-9602-72540ea13e65" />
</div>

3. Once the instance is running, click **Open Application** and sign in with username `admin` and the password you set above.

<div align="center">
  <img width="774" alt="CouchDB sign in" src="https://github.com/user-attachments/assets/7ddf73e3-43bf-4f6e-a9d0-621207f2abb5" />
</div>

4. Click **Create Database** in the top right and name it `open-live`.

<div align="center">
  <img width="658" alt="CouchDB create database" src="https://github.com/user-attachments/assets/ed765f1e-3072-447b-9c75-225e385e1266" />
</div>

5. Back in OSC, copy the URL of your CouchDB instance and construct the connection string — you will use this in the next step:

```
https://admin:<password>@<your-couchdb-host>/open-live
```

Where `<your-couchdb-host>` is the hostname from OSC **without** the `https://` prefix.

<div align="center">
  <img width="690" alt="CouchDB connection URL" src="https://github.com/user-attachments/assets/4e5a7b22-33a3-4527-b545-146bfe5a55d3" />
</div>

### 2. Open Live

1. In the OSC dashboard, go to **Services** and search for **Open Live**. Click **Create open-live**.
2. Fill in the following fields:

| Field | Value |
| --- | --- |
| **Name** | A name for your instance |
| **DatabaseUrl** | The connection string from step 1 |
| **StromUrl** | Your Strom URL — see [Strom setup](#strom) below |
| **StromAccessToken** | Your Strom access token — see [Strom setup](#strom) below |

<div align="center">
  <img width="516" alt="Open Live environment variables" src="https://github.com/user-attachments/assets/20a6bac6-67af-4f20-a41b-889e6522cc2f" />
</div>

3. Click **Create** and wait for the service to start. Copy the generated service URL — you will need it in the next step.

### 3. Open Live Studio

1. In the OSC dashboard, go to **Services** and search for **Open Live Studio**. Click **Create open-live-studio**.
2. Fill in the following fields:

| Field | Value |
| --- | --- |
| **Name** | A name for this studio instance |
| **OpenLiveUrl** | Your Open Live service URL from the previous step |

<div align="center">
  <img width="489" alt="Open Live Studio environment variables" src="https://github.com/user-attachments/assets/5451cbba-8828-44e4-8fec-b26d4e9ca5f2" />
</div>

3. Click **Create** and wait for the service to start. Click on the instance card to open the production controller in your browser.

<!-- UNVALIDATED: code-read only, unreleased main (Open Live Studio cf05ba6), not seen on screen -->

**Moving from another instance?** From Open Live and Open Live Studio v0.10.0 you can save your sources, outputs and productions to a file on the old instance and restore them here. Secrets such as stream keys are not in the file and are entered again. See [Saving and restoring your setup](https://github.com/EyevinnOSC/community/wiki/User-Guide:-Open-Live-Studio#saving-and-restoring-your-setup) in the Studio guide.

---

## Open Live and Open Live Studio Locally

Run Open Live and Open Live Studio on your own machine.

1. Clone the repositories:
   - Open Live: https://github.com/Eyevinn/open-live
   - Open Live Studio: https://github.com/Eyevinn/open-live-studio

2. Set up the Open Live backend environment:

```bash
cd open-live
cp .env.example .env
```

Edit `.env`:

```env
PORT=8080
COUCHDB_URL=https://admin:<password>@<your-couchdb-host>
COUCHDB_NAME=open-live
STROM_URL=<your-strom-url>
STROM_TOKEN=<your-strom-access-token>
LOG_LEVEL=info
```

Create the `open-live` database inside your CouchDB instance before starting the backend.

3. Set up the Open Live Studio environment:

```bash
cd open-live-studio
cp .env.example .env
```

Edit `.env`:

```env
OPEN_LIVE_URL=http://localhost:8080
```

4. Start both services:

```bash
# Terminal 1 — backend
cd open-live && npm i && npm run dev

# Terminal 2 — frontend
cd open-live-studio && npm i && npm run dev
```

Open http://localhost:5173.

---

## Strom

Open Live connects to a Strom media pipeline instance for video mixing and audio routing. You can use the shared Eyevinn instance or run your own.

### Shared Instance

A shared Strom instance is available for development and testing. [Contact us](https://www.eyevinn.se/) to request access — we will provide you with the URL and access token.

SRT listener ports are assigned automatically when you save a source or output. Open Live shows the port it picked. Capacity on the shared instance is limited, so if it reports that it is waiting for a port range, or you cannot create more listener sources or outputs, [contact us](https://www.eyevinn.se/). If the instance's Strom reports an SRT relay, Studio also offers **Via relay (one public port)** for SRT sources and outputs, which does not use a listener port. See [Direction and address](https://github.com/EyevinnOSC/community/wiki/User-Guide:-Open-Live-Studio#direction-and-address) in the Studio guide.

### Locally

Run Strom on your own infrastructure. See the **[Strom Local Setup Guide](https://github.com/EyevinnOSC/community/wiki/User-Guide:-Strom-Local-Setup)** for a full walkthrough covering Docker, GPU setup, authentication, and networking. Media-plane ports are up to you: open whatever SRT, RTP, or WebRTC ports your flows use on the host firewall.

### Not supported: Strom as an OSC service

Strom is published in the OSC catalogue as `eyevinn-strom`, but an instance created there is **not a supported media backend for Open Live**. Use the shared instance or self-host.

---

## Companion Module

The Open Live Companion module lets you control productions from a Stream Deck or any other [Bitfocus Companion](https://bitfocus.io/companion) surface.

See the dedicated setup guide: **[Open Live Companion Module Setup](https://github.com/EyevinnOSC/community/wiki/User-Guide:-Open-Live-Companion-Module)**
