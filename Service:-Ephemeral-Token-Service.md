# Getting Started

Ephemeral Token Service generates short-lived API tokens for the [OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime). Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/eyevinn-ephtoken-svc), it lets browser and mobile apps call the OpenAI Realtime API directly without exposing your main OpenAI API key.

The flow is: your app requests an ephemeral token from this service, uses it to open a Realtime session, and the token expires automatically once the session ends.

## Prerequisites

* If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)
* An [OpenAI API key](https://platform.openai.com/api-keys) with Realtime API access

## Step 1: Store your OpenAI API key as a secret

Navigate to the [Ephemeral Token Service in the Eyevinn OSC web console](https://app.osaas.io/dashboard/service/eyevinn-ephtoken-svc). Go to the "Service Secrets" tab and click "New Secret".

Create the following secret:

* `openaikey` with your OpenAI API key

## Step 2: Create the Ephemeral Token Service instance

Go to the "My ephtoken-svc" tab and click "Create ephtoken-svc". Fill in:

* **Name**: a name for your instance (alphanumeric only)
* **OpenAiApiKey**: `{{secrets.openaikey}}`

Click on the instance card when the status is green and "running". Copy the service URL.

## Step 3: Request an ephemeral token

Your backend or frontend requests a token from the service. The token is returned and used directly with the OpenAI Realtime API.

```bash
# Request an ephemeral token
curl -X POST https://<your-instance-url>/token \
  -H "Content-Type: application/json" \
  --output token.json

# The response contains a short-lived token for the Realtime API
cat token.json
```

Use the returned token in your client app to connect to the OpenAI Realtime WebSocket endpoint.

## Using the CLI

```bash
npx @osaas/cli create eyevinn-ephtoken-svc my-ephtoken \
  -o OpenAiApiKey="{{secrets.openaikey}}"
```

## Configuration Options

| Option | Required | Description |
|--------|----------|-------------|
| `name` | Yes | Name of the ephtoken-svc instance. Alphanumeric only. |
| `OpenAiApiKey` | Yes | Your OpenAI API key. Store as a secret and reference with `{{secrets.name}}`. |

## Resources

* [OpenAI Realtime API Documentation](https://platform.openai.com/docs/guides/realtime)
* [GitHub Repository](https://github.com/Eyevinn/ephtoken-svc)
