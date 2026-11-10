# Service Access Tokens (SAT)

Every service instance in Eyevinn Open Source Cloud is protected by an ingress gate. The gate accepts a **Service Access Token (SAT)** that is scoped to the specific service. This page explains what SATs are, how to obtain one, and how to use them from scripts and applications.

> **Terminology.** A **service** is a catalog entry representing a type of software (for example, `eyevinn-test-adserver`). A **service instance** is a single running deployment of that service belonging to a tenant. When you request a SAT you identify the service by its catalog **serviceId**. The token is then accepted by all running instances of that service for your tenant account.

> **Looking for tokens that limit what a script can do in your workspace?** A SAT only opens one service instance and lasts 1 hour. A fine-grained access token is a different credential: it has a policy you can change later and it works across the OSC platform APIs. See [Access Tokens](./User-Guide:-Access-Tokens).

## How the Gate Works

The OSC ingress gate validates a SAT on every inbound request to a service instance. You can supply the SAT in two ways:

| Method | Format |
|---|---|
| HTTP header | `Authorization: Bearer <sat>` |
| Cookie | `<serviceId>.sat=<sat>` |

Validation is **stateless**: the gate performs a local HS256 HMAC check against a per-service shared secret and verifies the expiry claim. There is no per-request callback to the OSC platform on the hot path, so validation adds minimal latency and works even if the OSC control plane is momentarily unreachable.

There is **no JWKS endpoint or `.well-known/openid-configuration`** for SATs. They use HS256 with a secret provisioned automatically per service. Do not attempt out-of-band JWT verification; use the token as an opaque bearer credential.

SATs expire after **1 hour**. Headless clients must re-exchange a PAT for a fresh SAT periodically (for example, every 50 minutes or lazily on receiving a 401 response).

## Getting a PAT First

To obtain a SAT you first need an OSC Access Token, commonly called a **Personal Access Token (PAT)**. There are two ways to get one depending on your client type.

### Interactive applications (OAuth)

Browser-based apps should use the OAuth 2.0 authorization-code flow. This gives the user a 1-hour access token and a 30-day refresh token. See [Act on Behalf of a User (OAuth)](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Act-on-Behalf-of-a-User.html) for the full flow.

### Server-to-server / headless clients

Generate a long-lived PAT from the [API Access](https://app.osaas.io/dashboard/profile/api) page in the OSC console. See [Finding Your API Token](https://docs.osaas.io/osaas.wiki/MCP-Connection-Troubleshooting.html#finding-your-api-token) for the full steps.

Store the PAT in an environment variable or secret store. Never commit it to source control.

```bash
export OSC_ACCESS_TOKEN=<your-pat>
```

## Exchanging a PAT for a SAT

### Using the CLI

```bash
npx @osaas/cli service-access-token <service-id>
```

Example:

```bash
npx @osaas/cli service-access-token eyevinn-test-adserver
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXV...
```

The returned token is valid for 1 hour.

### Using the TypeScript SDK

```typescript
import { Context } from "@osaas/client-core";

const ctx = new Context(); // reads OSC_ACCESS_TOKEN from env
const sat = await ctx.getServiceAccessToken("eyevinn-test-adserver");
```

The `Context` object handles the exchange internally and the returned `sat` string is ready to use as a bearer token.

### Using the HTTP API directly

```
POST https://token.svc.prod.osaas.io/servicetoken
x-pat-jwt: Bearer <pat>
Content-Type: application/json

{ "serviceId": "<catalog-service-id>" }
```

Example with curl:

```bash
curl -s -X POST https://token.svc.prod.osaas.io/servicetoken \
  -H "x-pat-jwt: Bearer $OSC_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"serviceId":"eyevinn-test-adserver"}'
```

Response:

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXV..."
}
```

> **Field reference.** The `serviceId` field must be the catalog service ID (for example, `eyevinn-test-adserver`), not the name of a specific instance. A SAT issued for a given `serviceId` is accepted by all running instances of that service for the authenticated tenant. You can find the catalog service ID in the OSC console URL (`app.osaas.io/dashboard/service/<serviceId>`) or by running `npx @osaas/cli list`.

## Calling a Service Instance

Pass the SAT as a bearer token in the `Authorization` header:

```bash
curl -H "Authorization: Bearer <sat>" \
  https://<tenant>-<instance>.eyevinn-test-adserver.auto.prod-se.osaas.io/api/v1/ads
```

Alternatively, set the `<serviceId>.sat` cookie for browser-based requests. This is handled automatically by the web console.

## Refreshing SATs in Long-Running Processes

SATs expire after 1 hour. For server-side processes that run longer than that, re-exchange your PAT for a fresh SAT before the current one expires. A practical strategy is to refresh every 50 minutes or to catch any 401 response and retry once with a fresh token:

```typescript
import { Context } from "@osaas/client-core";

let sat: string | undefined;
let satExpiresAt = 0;

async function getSat(serviceId: string): Promise<string> {
  const now = Date.now();
  if (!sat || now >= satExpiresAt) {
    const ctx = new Context();
    sat = await ctx.getServiceAccessToken(serviceId);
    satExpiresAt = now + 50 * 60 * 1000; // refresh after 50 min
  }
  return sat;
}
```

## Summary

| Step | What to do |
|---|---|
| 1. Get a PAT | OAuth flow (interactive) or API Access page in the console (headless) |
| 2. Exchange for SAT | CLI, TypeScript SDK, or `POST /servicetoken` |
| 3. Call the service | `Authorization: Bearer <sat>` header |
| 4. Refresh | Re-exchange PAT every ~50 min or on 401 |
