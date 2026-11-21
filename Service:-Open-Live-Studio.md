# Open Live Studio

[Open Live Studio](https://app.osaas.io/dashboard/service/eyevinn-open-live-studio) (serviceId `eyevinn-open-live-studio`) is the browser-based production controller of the Open Live platform. It is the frontend of the Open Live stack and connects to an [Open Live](https://docs.osaas.io/osaas.wiki/Service%3A-Open-Live.html) backend instance, which must be deployed as a separate service. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance. License: MIT. For a walkthrough that deploys all components in the right order, see the [Open Live Setup Guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Open-Live-Setup.html).

## What it can do
* View and activate live productions.
* Switch video sources and control transitions (PGM/PVW bus, T-bar, FTB, DSK).
* Mix and monitor audio with per-channel faders, aux sends, groups and metering.
* Configure Picture-in-Picture (PiP) slots and zones.
* Set a program start time and monitor on-air elapsed time.
* Let several producers work on the same backend at once.

## Creating an instance
Create and start the Open Live backend first (serviceId `eyevinn-open-live`; it needs CouchDB and Strom, see its page) and confirm it is running. Read its URL with `describe-service-instance`; it looks like `https://<name>.eyevinn-open-live.auto.prod-se.osaas.io`.

Then call `create-service-instance` with `serviceId: "eyevinn-open-live-studio"`; the instance name must be alphanumeric and at most 20 characters.

```json
{ "name": "mystudio", "OpenLiveUrl": "https://myprod.eyevinn-open-live.auto.prod-se.osaas.io" }
```

Verify with `wait-for-service-ready` or `get-instance-status`; `describe-service-instance` returns the studio URL to open in the browser.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric, at most 20 characters. |
| OpenLiveUrl | Yes | string | URL of the Open Live backend API that the studio connects to for managing sources and productions. In OSC it is associated with an Open Live instance (`eyevinn-open-live`). The backend must be running; all state is persisted through its REST API. The URL is read at start, so a change takes effect after a restart. |
| OscAccessToken | No | string, sensitive | OSC personal access token. The catalog does not describe its use further. Store it as a service secret and pass it as `{{secrets.NAME}}`. |

A `{{secrets.NAME}}` reference only works as the entire field value; overwriting a secret does not restart a running instance.

## Open Live options
The backend service `eyevinn-open-live` has its own options. They are summarized here; see the [Open Live](https://docs.osaas.io/osaas.wiki/Service%3A-Open-Live.html) page for full creation steps.

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. |
| DatabaseUrl | Yes | string, sensitive | Complete CouchDB connection URL with credentials and database name (`COUCHDB_URL`), used to store productions, sources and templates. Associated with a CouchDB instance (`apache-couchdb`). |
| StromUrl | Yes | string | Base URL of the Strom pipeline engine that handles video and audio flows when productions are activated. |
| StromAuthMode | No | string | How the Strom token is used. `osc` (default) exchanges an OSC personal access token for a short-lived Service Access Token; `direct` sends the token as a Bearer key (self-hosted Strom). |
| StromAccessToken | No | string, sensitive | OSC personal access token for an OSC-hosted Strom instance behind OSC authentication. Leave unset for a Strom without authentication. |
| OscAccessToken | No | string, sensitive | OSC personal access token. The catalog does not document how it differs from `StromAccessToken`. |
| CorsOrigin | No | string | Allowed CORS origin(s): a single origin, a comma-separated list, or `*`. When unset, cross-origin requests are disabled. Set it to the URL of the studio. |

## Using the instance
Open the studio URL in a browser to reach the production controller. The studio itself is stateless; all state lives in the Open Live backend.

Production limits:

| Resource | Maximum |
|----------|---------|
| Sources (video inputs) | 16 |
| Outputs | 8 |
| AUX buses | 8 |
| Group buses | 8 |
| PiP slots | 4 |

## Limitations
* The studio needs a running Open Live backend; without it nothing can be managed.
* The backend's `CorsOrigin` must be set to the studio URL, otherwise the browser cannot call the API.

## Resources
* [Open Live Setup Guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Open-Live-Setup.html)
* [Open Live Companion Module](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Open-Live-Companion-Module.html) (control productions from a Stream Deck via Bitfocus Companion)
* [Open Live](https://docs.osaas.io/osaas.wiki/Service%3A-Open-Live.html)
* [Open Live Studio on GitHub](https://github.com/Eyevinn/open-live-studio)
