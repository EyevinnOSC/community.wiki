# Getting Started
Browserhand is a browser automation service built for AI agents. It provides a stable HTTP API for controlling real browser sessions, using element references instead of brittle CSS selectors — making automation more reliable across page changes. Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/birme-browserhand).

## Prerequisites
* If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)

## Step 1: Create a Browserhand instance
Navigate to the [Browserhand service in the Eyevinn OSC web console](https://app.osaas.io/dashboard/service/birme-browserhand). Click "Create browserhand" and enter a name for your instance.

Optional configuration:
- **MaxConcurrentSessions** — maximum number of parallel browser sessions (defaults to a reasonable limit if not set)
- **SessionTimeoutMs** — how long an idle session is kept alive before being closed

Once the instance card shows status "running", click it to see the instance URL — this is your Browserhand endpoint.

## Step 2: Use the Browserhand API
The instance exposes a session-based REST API for controlling browser sessions. A typical flow is:

| Step | Call | Result |
|---|---|---|
| Create a session | `POST /v1/sessions` with body `{}` | `201`, returns `{"sessionId": "...", "status": "open", ...}` |
| Navigate | `POST /v1/sessions/{id}/navigate` with body `{"url": "https://example.com"}` | `200` |
| Take a snapshot | `GET /v1/sessions/{id}/snapshot` | `200`, returns an accessibility snapshot with stable element references |
| Act on an element | `POST /v1/sessions/{id}/click` with body `{"ref": "<element-ref>"}` | `200` |
| Read content | `GET /v1/sessions/{id}/content` | `200`, returns `{"title": "...", "text": "...", "truncated": false}` |
| Close the session | `DELETE /v1/sessions/{id}` | `200`, `{"closed": true}` |

Each interactive action has its own endpoint under `/v1/sessions/{id}/`, all taking a `ref` from the snapshot plus action-specific fields: `click`, `type` (also takes the text to type), `select`, `hover`, `press`, `scroll`, `wait`, and `upload`. The API also has endpoints for listing and inspecting sessions, screenshots, page history, console/network logs, downloads, and cookie/localStorage context; check the service's current OpenAPI spec for the full set.

> **No direct HTTP access:** The public ingress in front of every instance returns a bare HTTP 401 for any direct call, whether or not you send an auth header (a personal access token as `Authorization: Bearer`, `x-pat-jwt`, `x-jwt`, and `osc-access-token` all get the same 401). The only supported way to reach the API is the OSC MCP tool `call-service-endpoint`, which authenticates server-side so the caller needs no token of its own. See [My Agent Tasks: Verifying a Deployed Change with Browserhand](Feature:-My-Agent-Tasks#example-verifying-a-deployed-change-with-browserhand) for the full worked example, including how to run this from inside an agent task.

## CLI usage
```bash
osc create birme-browserhand myautomation \
  -o MaxConcurrentSessions="5" \
  -o SessionTimeoutMs="30000"
```

## Resources
- [Browserhand on OSC](https://app.osaas.io/dashboard/service/birme-browserhand)
