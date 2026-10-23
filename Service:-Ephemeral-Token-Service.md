# Getting Started

Ephemeral Token Service creates short-lived API tokens for the [OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime). It lets browser and mobile apps connect directly to OpenAI without shipping your permanent OpenAI API key to the client. Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/eyevinn-ephtoken-svc).

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)
- An OpenAI API key with access to the Realtime API

## Step 1: Store the OpenAI API key as a secret

Navigate to the [Ephemeral Token Service page](https://app.osaas.io/dashboard/service/eyevinn-ephtoken-svc) in the OSC web console and open the **Service Secrets** tab. Create a secret named `openaikey` and paste your OpenAI API key as the value.

## Step 2: Create the instance

Click **Create ephtoken-svc** and fill in:

- **Name**: a name for your instance (alphanumeric only, e.g. `mytokens`)
- **OpenAiApiKey**: `{{secrets.openaikey}}`

Click **Create** and wait for the status indicator to turn green.

## Step 3: Request an ephemeral token

The service has no default admin user and no web UI. Call the `/session` endpoint to get a token:

```bash
curl https://<tenant>-mytokens.eyevinn-ephtoken-svc.auto.prod-se.osaas.io/session
```

The response contains a `client_secret` with the token value and its expiry time (Unix timestamp):

```json
{
  "client_secret": {
    "value": "ek_...",
    "expires_at": 1761200000
  }
}
```

If OpenAI rejects the request, the service returns HTTP 500 with `{ "message": "..." }`. A `GET /` request returns a plain-text greeting and can be used as a health check.

## Usage example

Fetch a token from your own backend or directly from the browser, then use it as the credential when opening a Realtime session:

```typescript
const res = await fetch(`${tokenServiceUrl}/session`);
const { client_secret } = await res.json();

// Use client_secret.value as the bearer token towards the OpenAI Realtime API
const ephemeralKey = client_secret.value;
```

The token is short-lived, so request a new one each time a session starts.

## CLI usage

```bash
osc secret create eyevinn-ephtoken-svc openaikey --value "<your-openai-api-key>"
osc create eyevinn-ephtoken-svc mytokens -o OpenAiApiKey="{{secrets.openaikey}}"
```

## Notes

- The `/session` endpoint has no authentication of its own. Anyone who can reach the instance URL can request tokens that are billed to your OpenAI account, so restrict access to the instance if the URL is not meant to be public.
- Sessions are created with the model `gpt-4o-realtime-preview-2024-12-17` and the voice `verse`.

## Resources

- [Ephemeral Token Service on GitHub](https://github.com/Eyevinn/ephtoken-svc)
- [OpenAI Realtime API documentation](https://platform.openai.com/docs/guides/realtime)
