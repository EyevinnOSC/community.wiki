# Getting Started

[PDS Admin](https://app.osaas.io/dashboard/service/eyevinn-pds-admin) is a web-based administration interface for managing a [Bluesky Personal Data Server (PDS)](https://docs.osaas.io/osaas.wiki/Service%3A-Bluesky-Personal-Data-Server.html). It provides a graphical UI for tasks that would otherwise require raw HTTP API calls — such as creating invite codes, managing accounts, and reviewing server health.

You must have a running PDS instance before deploying PDS Admin. See [Service: Bluesky Personal Data Server](https://docs.osaas.io/osaas.wiki/Service%3A-Bluesky-Personal-Data-Server.html) for instructions on setting one up.

## Prerequisites

- An [Eyevinn Open Source Cloud](https://www.osaas.io/) account
- A running Bluesky PDS instance (its URL is required during setup)

## Step-by-step guide

### Step 1: Get the URL of your PDS instance

Navigate to [My Active Services](https://app.osaas.io/dashboard) and click on your PDS instance card. Copy the instance URL — it looks like `https://myname.bluesky-social-pds.auto.prod-se.osaas.io`.

### Step 2: Create a PDS Admin instance

Navigate to [PDS Admin](https://app.osaas.io/dashboard/service/eyevinn-pds-admin) and click **Create pds-admin**.

| Field | Description |
|---|---|
| **Name** | A short alphanumeric name for this admin instance |
| **PdsUrl** | The full URL of the PDS instance you want to manage |

Click **Create** and wait for the instance to turn green.

### Step 3: Open the admin UI

Click **Open** on the instance card. The PDS Admin interface connects to your PDS and lets you manage it through the browser.

## Usage example

Once the admin UI is open you can:

- **Create invite codes** — generate codes for new users to join your PDS
- **List accounts** — see all accounts registered on your PDS
- **Review server status** — check the health of the underlying PDS process

## CLI usage

```bash
npx -y @osaas/cli create eyevinn-pds-admin myadmin \
  -o PdsUrl="https://myname.bluesky-social-pds.auto.prod-se.osaas.io"
```

## Resources

- [Bluesky PDS documentation](https://github.com/bluesky-social/pds)
- [AT Protocol overview](https://atproto.com/guides/overview)
- [Service: Bluesky Personal Data Server](https://docs.osaas.io/osaas.wiki/Service%3A-Bluesky-Personal-Data-Server.html)
