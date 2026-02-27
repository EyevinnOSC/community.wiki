# Open Intercom

[Open Source Intercom](https://app.osaas.io/dashboard/service/eyevinn-intercom-manager) is a low-latency, browser-based voice intercom built on WebRTC for broadcast and media production environments. It provides real-time audio communication organized into **productions** and **lines**, with support for push-to-talk, hotkeys, WHIP/WHEP ingress and egress, and external sharing.

This guide walks you through deploying Open Intercom on [Eyevinn Open Source Cloud](https://www.osaas.io) and making your first call.

> **Key concepts:**
> - A **production** is a communication session — typically one per show or event
> - A **line** is an audio channel within a production — participants on the same line hear each other
> - An **Audio Feed** line is a listen-only monitoring channel (e.g., program output from a mixer)

## Prerequisites

- An [Eyevinn OSC account](https://app.osaas.io). If you have not already signed up, the free trial gives you 15 days of access
- 2 available service slots in your plan. For continued usage, see the [paid-plan alternatives](https://www.osaas.io/pricing)
- A supported browser: **Chrome 115+**, **Edge 115+**, **Firefox 113+**, **Safari 16.4+**, or **Opera 101+**
- A microphone (built-in or external) — the app will request microphone permission on first visit

## Step 1: Create a database for the Intercom system

The Intercom system stores production and session data in a CouchDB database. You need to create both a CouchDB **instance** (the server) and a **database** inside it.

Navigate to the [CouchDB open web service](https://app.osaas.io/dashboard/service/apache-couchdb) and click **Create couchdb**.

<img width="458" alt="Create CouchDB instance" src="https://github.com/user-attachments/assets/240ddb63-fea2-4b3f-916e-b88844d3d86f" />

Give the instance the name `intercom` and choose an admin password.

> **Important:** Use only alphanumeric characters in your password. Special characters like `@`, `:`, `/`, or `#` will break the database connection URL later.

When the instance is running, click on its card to see the URL. Take note of this URL — you will need it in Step 2.

<img width="425" alt="CouchDB instance card with URL" src="https://github.com/user-attachments/assets/3fc9450a-997d-4600-b0f0-851bce340420" />

Click the URL to open the CouchDB admin panel (Fauxton). Log in with the admin password you set.

<img width="728" alt="CouchDB Fauxton login" src="https://github.com/user-attachments/assets/04953521-294f-43af-9145-e01058d41e61" />

Click **Create Database** in the top-right corner. Name the database `intercom` and press Create.

<img width="614" alt="Create intercom database in Fauxton" src="https://github.com/user-attachments/assets/bf9d2499-9a1a-4882-aa63-8ab17a5d6c3f" />

## Step 2: Create the Intercom system

Go back to the OSC web console and navigate to the [Intercom open web service](https://app.osaas.io/dashboard/service/eyevinn-intercom-manager). Click **Create system**.

<img width="467" alt="Create Intercom system form" src="https://github.com/user-attachments/assets/75b70cee-de38-4d78-8940-627dae86fe20" />

Fill in the following values:

| Field | Value | Description |
|-------|-------|-------------|
| **Name** | `tutorial` | A friendly name for your intercom instance |
| **SmbUrl** | `https://sfu02-se-sto.node.osaas.io` | The Symphony Media Bridge URL (see note below) |
| **SmbApiKey** | `ZRTdTVS3rJ` | The API key for the SMB above |
| **DbUrl** | `https://admin:<password>@<url>/intercom` | Your CouchDB URL including credentials and database name |
| **OscAccessToken** | *(your PAT)* | Personal access token for sharing lines with external users |

**About the SMB:** The URL and API key above point to a shared demo/test server. For production use, you need a dedicated SMB instance. Contact [osc@eyevinn.se](mailto:osc@eyevinn.se) for assistance.

**About DbUrl:** The URL should follow this format: `https://admin:<password>@<tenant>-intercom.apache-couchdb.auto.prod.osaas.io/intercom`. For example: `https://admin:secret@eyevinnlab-intercom.apache-couchdb.auto.prod.osaas.io/intercom`.

**About OscAccessToken:** This is needed to share production lines with external users (Step 5). You can store the token in a [secret](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html) called `osctoken` for security. You can leave it empty for now, but sharing will not work without it.

### Troubleshooting

If the instance does not start correctly, check the following:

- **Database URL format** — Verify the URL includes credentials, hostname, and database name: `https://admin:<password>@<hostname>/<database-name>`
- **Database exists** — Verify the database named `intercom` was created inside the CouchDB instance (Step 1)
- **SMB reachable** — Verify the SmbUrl is accessible and the API key matches
- **Secrets** — If using [secrets](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html) for any fields, make sure they exist in this service's scope

## Step 3: Access the application

When the instance is up and running, click on its card to open the Intercom application.

Your browser will ask for **microphone permission**. Click **Allow** to proceed.

> **Accidentally blocked?** Click the lock icon in your browser's address bar, reset the microphone permission to "Ask" or "Allow", and reload the page.

You will see the **User Settings** page. Enter a display name — this is the name other participants will see — then select your audio input and output devices, and press **Next**.

<img width="639" alt="User settings page with username and device selection" src="01-user-settings.png" />

## Step 4: Create a production

Click the **Create** button in the top-right corner of the productions list page.

Enter a **Production Name** and a name for your first **line**. You can add additional lines by clicking **+ Add Line**.

<img width="605" alt="Create production form with two lines" src="03-create-production.png" />

Each line has an **Audio Feed** checkbox. Check this for listen-only monitoring lines (e.g., a program output feed from a mixer). In an Audio Feed line, listeners cannot talk — only the audio source is heard.

<img width="605" alt="Create production with Audio Feed line" src="04-create-production-audio-feed.png" />

Click **Create Production** when ready.

> **Example setup for a live broadcast:**
> - "Director" line — director and camera operators
> - "Talent" line — on-air presenters
> - "Program Feed" line (Audio Feed ✓) — listen-only broadcast output

## Step 5: Join a line

After creating a production, click the back arrow to return to the production list. Your new production appears as a card showing the production name and participant count.

Click the card to expand it and see all lines with their current participants. Click **Join** on any line to enter the call.

<img width="605" alt="Production list with expanded lines and Join buttons" src="05-production-list-expanded.png" />

Once joined, you will see the call view with:
- Participant list showing who is on the line
- **Push-to-talk** — hold to speak (configured via hotkeys)
- **Mute/unmute** controls
- **Hotkey configuration** for keyboard shortcuts (mute, speaker, PTT, volume)
- A **kebab menu** (⋮) for sharing the line or viewing WHIP/WHEP URLs

## Step 6: Invite others to the production

### Team members (logged-in users)

Invite users to your OSC tenant (team) and ask them to navigate to the Intercom service. They click on the instance card you created and will see the same productions. Only users logged in and part of your team have access.

### External users (single-use links)

If you want to share a line with someone **not logged in** to OSC, you can generate single-use invite URLs.

**From the production list:** Click the share icon (🔗) on any production card. This shows unique URLs for all lines in that production.

<p align="center">
 <img src="https://github.com/user-attachments/assets/1fb52f9f-b0cc-402b-9993-9758513862a7" width="800" alt="Share button on production card">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7fcc5346-b135-40ca-85fd-50464aefa8d5" width="800" alt="Share URLs for all production lines">
</p>

**From inside a call:** Click the kebab menu (⋮) and select **Share Line** to generate a URL for the current line.

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/2883568f-40dc-4b99-a319-d0f8623268ce" width="500" alt="Kebab menu with Share Line option">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/221991ed-8cba-4ef2-90d4-1ca6648bc2d2" width="300" alt="Call view showing participants">
    </td>
  </tr>
</table>

> **Note:** Each generated URL can only be used **once**. Generate a new URL for each recipient. External sharing requires the `OscAccessToken` to be set (Step 2).

## Additional features

### Push-to-talk and hotkeys

Each line supports configurable keyboard shortcuts for:
- **Mute/unmute** your microphone
- **Push-to-talk** (hold to speak, release to mute)
- **Speaker on/off** (mute incoming audio)
- **Volume up/down**
- **Global mute** (press `P` to mute all lines)

Access hotkey configuration from the kebab menu (⋮) inside a call.

### WHIP/WHEP integration

Lines support external audio sources via **WHIP** (WebRTC-HTTP Ingestion Protocol) and external listeners via **WHEP** (WebRTC-HTTP Egress Protocol). This lets you:
- Push audio from OBS, hardware encoders, or other WebRTC sources into a line
- Pull audio from a line into external players or recording systems

Generate WHIP/WHEP URLs from the kebab menu (⋮) inside a call.

### Managing productions

Click the **Manage** button on the production list to:
- Rename productions
- Add or remove lines from existing productions
- Delete productions

## Troubleshooting

| Problem | Possible cause | Solution |
|---------|---------------|----------|
| **No audio** | Microphone blocked | Click the lock icon in the address bar, allow microphone, reload |
| **No audio** | Wrong input device | Click your username (top-right) to reopen settings, select correct device |
| **"Browser not supported"** | Outdated browser | Update to Chrome 115+, Firefox 113+, Safari 16.4+, or Edge 115+ |
| **Cannot create instance** | Database URL wrong | Verify format: `https://admin:<password>@<host>/<database>` |
| **Sharing doesn't work** | Missing OscAccessToken | Set the `OscAccessToken` field on your intercom instance (Step 2) |
| **Echo or feedback** | Multiple tabs open | Only join a line from one browser tab at a time |
| **Connection drops** | Restrictive network/firewall | WebRTC needs UDP access; contact your network admin about STUN/TURN |

## Resources

- **GitHub**: [intercom-manager](https://github.com/Eyevinn/intercom-manager) (backend) · [intercom-frontend](https://github.com/Eyevinn/intercom-frontend) (frontend)
- **API documentation**: Available at `/api/docs/` on your running intercom instance (Swagger UI)
- **Stream Deck integration**: [companion-module-eyevinn-intercom](https://github.com/Eyevinn/companion-module-eyevinn-intercom) for Bitfocus Companion
- **Support**: [osc@eyevinn.se](mailto:osc@eyevinn.se)
