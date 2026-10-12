# Open Intercom

[Open Source Intercom](https://app.osaas.io/dashboard/service/eyevinn-intercom-manager) is a low-latency, browser-based voice intercom built on WebRTC for broadcast and media production environments. It provides real-time audio communication organized into **productions** and **lines**, with support for push-to-talk, hotkeys, WHIP/WHEP ingress and egress, and external sharing.

This guide walks you through deploying Open Intercom on [Eyevinn Open Source Cloud](https://www.osaas.io) and making your first call.

> **Key concepts:**
>
> - A **production** is a communication session — typically one per show or event
> - A **line** is an audio channel within a production — participants on the same line hear each other
> - An **Audio Feed** line is a listen-only monitoring channel (e.g., program output from a mixer)
> - A **Saved Configuration** is a named set of lines you can rejoin with a single click, optionally with a Bitfocus Companion address

## Prerequisites

- An [Eyevinn OSC account](https://app.osaas.io). If you have not already signed up, the Free plan gives you 100 one-time tokens to explore the platform, no credit card required
- 3 available service slots for the manual setup (SMB + CouchDB + Intercom). For continued usage, see the [paid-plan alternatives](https://www.osaas.io/pricing)
- A supported browser: **Chrome 115+**, **Edge 115+**, **Firefox 113+**, **Safari 16.4+**, or **Opera 101+**
- A microphone (built-in or external) — the app will request microphone permission on first visit

## Easy Install (Recommended)

The fastest way to get started is the **dedicated Intercom portal** at [intercom.apps.osaas.io](https://intercom.apps.osaas.io). It handles all backend setup (database, media bridge) automatically — you just pick a name and go.

1. Go to [intercom.apps.osaas.io](https://intercom.apps.osaas.io) and sign in with your OSC account (or sign up for the **Free plan**)
2. Click **Create New Site**
3. Enter a **site name** — lowercase letters and numbers only (e.g. `myintercom`)
4. Click **Create** and wait for deployment (usually about 2 minutes)
5. When the site is ready, click **Open** to launch the Intercom application

That's it — you can now skip ahead to [Step 4: Access the application](#step-4-access-the-application) to set up your display name and start making calls.

> **When to use the manual setup instead:** The easy install uses shared infrastructure with sensible defaults. If you need a **dedicated Symphony Media Bridge**, a **custom database configuration**, or want to **self-host** any component, follow the manual Steps 1–3 below.

## Step 1: Create a Symphony Media Bridge (Manual)

The Intercom system uses [Symphony Media Bridge](https://github.com/finos/SymphonyMediaBridge) (SMB) as its WebRTC media server to handle real-time audio between participants.

Navigate to the [Symphony Media Bridge open web service](https://app.osaas.io/dashboard/service/eyevinn-docker-wrtc-sfu) and click **Create docker-wrtc-sfu**.

<p align="center">
  <img width="573" alt="Create Symphony Media Bridge form" src="https://github.com/user-attachments/assets/34e9b4e1-95b4-466b-a3c7-94b580a90198" />
</p>

Fill in the following values:

| Field      | Value                   | Description                                                           |
| ---------- | ----------------------- | --------------------------------------------------------------------- |
| **Name**   | `intercom`              | A name for your SMB instance                                          |
| **ApiKey** | _(choose a secure key)_ | The API key for accessing the SMB. You will need this again in Step 3 |

When the instance is running, click on its card to see the URL. Take note of both the **URL** and the **API key** you chose — you will need them in Step 3.

<p align="center"> 
  <img width="501" alt="Running SMB instance card with URL" src="https://github.com/user-attachments/assets/5ef63415-aba5-4ef8-bab2-e1fe17475bfe" />
</p>

## Step 2: Create a database for the Intercom system (Manual)

The Intercom system stores production and session data in a CouchDB database. You need to create both a CouchDB **instance** (the server) and a **database** inside it.

Navigate to the [CouchDB open web service](https://app.osaas.io/dashboard/service/apache-couchdb) and click **Create couchdb**.

<p align="center"> 
  <img width="458" alt="Create CouchDB instance" src="https://github.com/user-attachments/assets/240ddb63-fea2-4b3f-916e-b88844d3d86f" />
</p>

Give the instance the name `intercom` and choose an admin password.

> **Important:** Use only alphanumeric characters in your password. Special characters like `@`, `:`, `/`, or `#` will break the database connection URL later.

> **Each Intercom instance requires its own dedicated database.** Do not share a CouchDB host and database name (`/dbname`) across multiple Intercom instances — this causes data collisions and unpredictable behaviour. Either create a separate CouchDB instance per Intercom, or create additional databases inside the same CouchDB instance with distinct names (e.g. `/intercom-show1` and `/intercom-show2`).

When the instance is running, click on its card to see the URL. Take note of this URL — you will need it in Step 3.

<p align="center"> 
  <img width="425" alt="CouchDB instance card with URL" src="https://github.com/user-attachments/assets/3fc9450a-997d-4600-b0f0-851bce340420" />
</p>

Click the URL to open the CouchDB admin panel (Fauxton). Log in with the admin password you set.

<p align="center">
  <img width="728" alt="CouchDB Fauxton login" src="https://github.com/user-attachments/assets/04953521-294f-43af-9145-e01058d41e61" />
</p>
Click **Create Database** in the top-right corner. Name the database `intercom` and press Create.

<p align="center">
  <img width="614" alt="Create intercom database in Fauxton" src="https://github.com/user-attachments/assets/bf9d2499-9a1a-4882-aa63-8ab17a5d6c3f" />
</p>
## Step 3: Create the Intercom system (Manual)

Go back to the OSC web console and navigate to the [Intercom open web service](https://app.osaas.io/dashboard/service/eyevinn-intercom-manager). Click **Create system**.

<p align="center"> 
  <img width="467" alt="Create Intercom system form" src="https://github.com/user-attachments/assets/75b70cee-de38-4d78-8940-627dae86fe20" />
</p>

Fill in the following values:

| Field              | Value                                     | Description                                                            |
| ------------------ | ----------------------------------------- | ---------------------------------------------------------------------- |
| **Name**           | `tutorial`                                | A friendly name for your intercom instance                             |
| **SmbUrl**         | _(your SMB URL from Step 1)_              | The Symphony Media Bridge URL                                          |
| **SmbApiKey**      | _(the API key you chose in Step 1)_       | The API key for the SMB                                                |
| **DbUrl**          | `https://admin:<password>@<url>/intercom` | Your CouchDB URL including credentials and database name (from Step 2) |
| **OscAccessToken** | _(your PAT)_                              | Personal access token for sharing lines with external users            |

**About DbUrl:** The URL should follow this format: `https://admin:<password>@<tenant>-intercom.apache-couchdb.auto.prod-se.osaas.io/intercom`. For example: `https://admin:secret@eyevinnlab-intercom.apache-couchdb.auto.prod-se.osaas.io/intercom`.

**About OscAccessToken:** This is needed to share production lines with external users (Step 8). You can store the token in a [secret](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html) called `osctoken` for security. You can leave it empty for now, but sharing will not work without it.

### Troubleshooting

If the instance does not start correctly, check the following:

- **Database URL format** — Verify the URL includes credentials, hostname, and database name: `https://admin:<password>@<hostname>/<database-name>`
- **Database exists** — Verify the database named `intercom` was created inside the CouchDB instance (Step 2)
- **SMB reachable** — Verify the SmbUrl is accessible and the API key matches (Step 1)
- **Secrets** — If using [secrets](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html) for any fields, make sure they exist in this service's scope

## Step 4: Access the application

When the instance is up and running, click on its card to open the Intercom application.

Your browser will ask for **microphone permission**. Click **Allow** to proceed.

> **Accidentally blocked?** Click the lock icon in your browser's address bar, reset the microphone permission to "Ask" or "Allow", and reload the page.

You will see the **User Settings** page. Enter a display name — this is the name other participants will see — then select your audio input and output devices, and press **Next**.

<p align="center"> 
  <img width="1911" alt="User settings page with username and device selection" src="https://github.com/user-attachments/assets/16cd699a-5092-481a-9304-6351b45b48e1" />
</p>

## Step 5: Create a production

Click the **Create** button in the top-right corner of the productions list page.

Enter a **Production Name** and a name for your first **line**. You can add additional lines by clicking **+ Add Line**.

<p align="center"> 
  <img width="673" alt="Image" src="https://github.com/user-attachments/assets/3aa281c6-399f-4bc4-a3da-c47ed3f648ec" />
</p>

Each line has an **Audio Feed** checkbox. Check this for listen-only monitoring lines (e.g., a program output feed from a mixer). In an Audio Feed line, listeners cannot talk — only the audio source is heard.

<p align="center"> 
  <img width="696" alt="Create production with Audio Feed line" src="https://github.com/user-attachments/assets/d143f4c0-260f-4dcf-aab4-dc12dc7d2c0a" />
</p>

Click **Create Production** when ready.

> **Example setup for a live broadcast:**
>
> - "Director" line — director and camera operators
> - "Talent" line — on-air presenters
> - "Program Feed" line (Audio Feed ✓) — listen-only broadcast output

## Step 6: Manage productions

Click the **Manage** button on the production list page to open the management view. Here you can modify your existing productions.

<p align="center"> 
  <img width="486" alt="Manage productions page with expanded productio" src="https://github.com/user-attachments/assets/a7280f7f-fb81-496c-af93-4a520c724ebb" />
</p>

From the management view you can:

- **Rename** a production or line by clicking the edit icon (✏️) next to its name
- **Delete a line** by clicking the red **Delete** button next to it (only available when the line has no active participants)
- **Delete a production** by clicking **Delete Production** at the bottom of the expanded card (only available when no lines have active participants)
- **Add a new line** by clicking **Add Line**, entering a name, and optionally checking **Audio Feed**

<p align="center"> 
  <img width="487" alt="Add line form with line name and Audio Feed checkbox" src="https://github.com/user-attachments/assets/9b3e76fc-d710-4fb6-bc47-719156c1760a" />
</p>

> **Note:** You can only delete lines or productions that have no active participants. If participants are connected, the delete buttons will be disabled.

## Step 7: Join a line

After creating a production, click the back arrow to return to the production list. Your new production appears as a card showing the production name and participant count.

Click the card to expand it and see all lines with their current participants. Click **Join** on any line to enter the call.

<p align="center"> 
  <img width="488" alt="Production list with expanded lines and Join buttons" src="https://github.com/user-attachments/assets/84b0bb28-a5fe-4fad-bf82-9d3ab9d1e185" />
</p>

Once joined, you will see the call view with:

- Participant list showing who is on the line
- **Push-to-talk** — hold to speak (configured via hotkeys)
- **Mute/unmute** controls
- **Hotkey configuration** for keyboard shortcuts (mute, speaker, PTT, volume)
- A **kebab menu** (⋮) for sharing the line or viewing WHIP/WHEP URLs

<p align="center"> 
  <img width="481" alt="Call view with participants and controls" src="https://github.com/user-attachments/assets/495e0992-a95d-44b4-8c7b-0c0962d3174e" />
</p>

## Step 8: Invite others to the production

### Team members (logged-in users)

Invite users to your OSC tenant (team) and ask them to navigate to the Intercom service. They click on the instance card you created and will see the same productions. Only users logged in and part of your team have access.

### External users (single-use links)

If you want to share a line with someone **not logged in** to OSC, you can generate single-use invite URLs. Send the URL to the recipient via email, chat, or any other channel — they click it and join directly in their browser, no account required.

**From the production list:** Click the share icon (🔗) on any production card. This shows unique URLs for all lines in that production.
**From inside a call:** Click the kebab menu (⋮) and select **Share Line** to generate a URL for the current line.

<p align="center"> 
  <img width="1912" alt="Image" src="https://github.com/user-attachments/assets/20752752-f1e0-4797-8cad-9840257bf6e5" />
</p>

> **Note:** Each generated URL can only be used **once**. Generate a new URL for each recipient. If you used the manual setup, external sharing requires the `OscAccessToken` to be set (Step 3).

### Sharing your current setup

If you are already in calls and want to invite someone to join the same set of lines, simply click on the share icon next to "Lines" at the top left of your screen. Alternatively, save your current configuration (see [Step 9](#step-9-save-and-reuse-your-configuration)) and click **Share** on it from the landing page. This generates a URL that opens all the same lines at once — useful for handing off a full communication setup to a colleague or a remote contributor.

## Step 9: Save and reuse your configuration

Once you have joined the lines you need, you can save that configuration so you can rejoin everything with a single click next time.

While in one or more calls, click **Save Configuration**. Give it a name and choose a storage type:

- **Public** — stored on the server, visible to all users on the same Intercom instance
- **Local** — stored in your browser only, not shared with others

Optionally enter a **Companion address** (`host:port`) to have Bitfocus Companion connect automatically whenever the configuration is loaded.

For any program output (Audio Feed) lines in your calls, the configuration records your chosen role — listener or audio feed source — so you rejoin in the same role automatically, without being prompted again.

<p align="center"> 
  <img width="1914" alt="Image" src="https://github.com/user-attachments/assets/a021d438-b9aa-44eb-b709-b69c77dfdc5d" />
</p>
<p align="center"> 
  <img width="487" height="604" alt="Image" src="https://github.com/user-attachments/assets/eca2733a-5505-4729-8f9f-19c07ed09ba9" />
</p>

**Using a configuration:** On the landing page, the Configurations section lists all available configurations. Click **Join** to re-enter all saved lines at once.

**Sharing a configuration:** Click **Share** on any configuration to get a URL. Anyone with the link can load the same configuration, including line roles for program output lines.

**Managing configurations:** Edit or delete configurations from the landing page management view.

<p align="center"> 
  <img width="489" alt="Manage Your Configuration" src="https://github.com/user-attachments/assets/e03ef6ce-bf2c-4a08-ae7b-98a23ba9b74f" />
</p>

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

## Troubleshooting

| Problem                     | Possible cause               | Solution                                                                  |
| --------------------------- | ---------------------------- | ------------------------------------------------------------------------- |
| **No audio**                | Microphone blocked           | Click the lock icon in the address bar, allow microphone, reload          |
| **No audio**                | Wrong input device           | Click your username (top-right) to reopen settings, select correct device |
| **"Browser not supported"** | Outdated browser             | Update to Chrome 115+, Firefox 113+, Safari 16.4+, or Edge 115+           |
| **Cannot create instance**  | Database URL wrong           | Verify format: `https://admin:<password>@<host>/<database>`               |
| **Sharing doesn't work**    | Missing OscAccessToken       | Set the `OscAccessToken` field on your intercom instance (Step 3)         |
| **Echo or feedback**        | Multiple tabs open           | Only join a line from one browser tab at a time                           |
| **Connection drops**        | Restrictive network/firewall | WebRTC needs UDP access; contact your network admin about STUN/TURN       |

## Resources

- **GitHub**: [intercom-manager](https://github.com/Eyevinn/intercom-manager) (backend) · [intercom-frontend](https://github.com/Eyevinn/intercom-frontend) (frontend)
- **API documentation**: Available at `/api/docs/` on your running intercom instance (Swagger UI)
- **Stream Deck integration**: [companion-module-eyevinn-intercom](https://github.com/Eyevinn/companion-module-eyevinn-intercom) for Bitfocus Companion
- **Support**: [osc@eyevinn.se](mailto:osc@eyevinn.se)
