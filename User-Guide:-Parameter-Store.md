# Parameter Store Setup Guide

A parameter store provides a centralized way to manage configuration values for your applications running on Eyevinn Open Source Cloud. This guide shows you how to set up a parameter store using the App Config Service backed by Valkey.

> **Storing credentials?** See [Credentials and Secrets](./User-Guide:-Credentials-and-Secrets) to choose the right mechanism.

## What is a Parameter Store?

A parameter store is a key-value storage system for managing application configuration. It consists of two components:

1. **App Config Service** - A web UI and REST API for managing the configuration
2. **Valkey** - A Redis-compatible in-memory data store that holds the configuration values (provisioned automatically when using MCP or the web console)

## Why Use a Parameter Store?

- **Centralized Configuration** - Store all your application settings in one place
- **Easy Updates** - Change configuration values without redeploying your application
- **Environment Variables** - Automatically inject configuration as environment variables into Web Runner and WASM Runner instances
- **Feature Flags** - Toggle features on/off dynamically
- **Secrets Management** - Store API keys and sensitive configuration (combined with OSC Service Secrets for sensitive values)

## Naming Rules

Parameter store names must be **alphanumeric only** (letters and digits, no underscores, hyphens, or other special characters):

- ✅ Valid: `myconfig`, `myStore123`, `configprod`
- ❌ Invalid: `my_config`, `my-config`, `my.config`

The same name is used for both the Valkey instance and the App Config Service instance.

## Quick Setup via MCP (Recommended)

The fastest way to set up a parameter store is using the OSC MCP tools with an AI agent.

### Prerequisites

- An OSC account
- Claude Desktop, Claude Code, VS Code, or Cursor with MCP configured ([see setup guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Enable-OSC-with-AI-agents.html))

### Setup Command

Simply ask your AI agent:

> "Set up a parameter store for me"

Or be more specific:

> "Create a parameter store called myconfig"

The AI agent will use the `setup-parameter-store` MCP tool which kicks off provisioning and returns immediately. The tool response includes `{ ready: false, nextStep: "wait-for-parameter-store" }` so the agent knows to follow up automatically. The full sequence:

1. `setup-parameter-store` triggers creation of Valkey and App Config Service (provisioned together by the platform)
2. `wait-for-parameter-store` polls until both services are healthy (up to 120 seconds), then returns the `CONFIG_API_KEY`

The `CONFIG_API_KEY` is returned as soon as provisioning begins, which typically takes only a few seconds. The store may still be starting up in the background at that point; save the key immediately and treat the store as ready once `wait-for-parameter-store` confirms both services are healthy.

### Setting Multiple Parameters at Once

Instead of setting parameters one by one, you can use `bulk-set-parameters` to configure several keys in a single call:

> "Set the following parameters in my configstore: DATABASE_URL=postgres://..., SMTP_HOST=mail.example.com, APP_ENV=production"

The agent will call `bulk-set-parameters` which writes all keys in parallel and reports any that failed while continuing with the rest.

You can list the keys in a parameter store to check which parameters are configured:

> "List the parameters in my configstore"

The agent will call `list-parameters`, which returns each key name along with a presence indicator (`set` with a coarse size hint, or `empty`) — it does not return the stored values. To retrieve a specific value, ask:

> "Get the value of DATABASE_URL from my configstore"

To retrieve all values at once, use `bulk-get-parameters`:

> "Show me all parameters in my configstore"

Note that `bulk-get-parameters` returns plaintext values. Use it only when you need to inspect the actual stored values, not just confirm which keys exist.

### Finding a key across stores

If you have multiple parameter stores and need to know which one contains a specific key, use `find-parameter-key`:

> "Which parameter store contains the key DATABASE_URL?"

The agent calls `find-parameter-key`, which searches all your stores in parallel and returns a per-store result (`exists: true` or `false`) along with a summary:

```
"DATABASE_URL" found in: myapp-prod
Stores checked: 3 of 3
```

To limit the search to a subset of stores, use a prefix:

> "Find which myapp store has the key STRIPE_KEY"

The agent passes `storePrefix: "myapp"` and only checks stores whose names start with `myapp`. This is useful when you have per-environment stores (e.g. `myapp-prod`, `myapp-stage`) and want to narrow the search.

> **Note:** The tool checks up to 25 stores per call. If you have more than 25 stores, the response includes `truncated: true` — use a `storePrefix` to narrow the search.

### Two-step setup: `setup-parameter-store` + `wait-for-parameter-store`

For workflows where you want to kick off store creation and then check back when ready, use the two-step approach directly:

**Step 1 — start (fast, returns immediately):** Ask your agent to set up the store:

> "Set up a parameter store called myconfig"

The agent calls `setup-parameter-store`, which triggers Valkey and App Config Service provisioning and returns right away with `{ ready: false, nextStep: "wait-for-parameter-store" }`.

**Step 2 — wait (up to ~120 s):** Once you are ready to use the store, ask:

> "Wait for the parameter store myconfig to be ready"

The agent calls `wait-for-parameter-store`, which polls the platform status endpoint (up to 40 checks, 3 seconds apart) until both Valkey and App Config Service are healthy. Note that the `CONFIG_API_KEY` is already available from Step 1 — `wait-for-parameter-store` confirms the store is fully ready so you can begin using it. Save the key as an OSC Service Secret immediately; it is shown only once.

### Encrypted Secrets

When you create a parameter store via the `setup-parameter-store` or `create-parameter-store` MCP tool, encrypted secrets are enabled by default. Values marked as secrets are stored encrypted at rest, and a `CONFIG_API_KEY` is generated automatically. You do not need to pass any extra options.

To create a plaintext-only store (not recommended for production), explicitly opt out:

> "Set up a parameter store called myconfig without encrypted secrets"

The agent then calls `setup-parameter-store` with `enableSecrets: false`.

> Encrypted secrets can only be enabled at creation time. You cannot add encryption to an existing store — delete and recreate it to enable encryption.

### Unencrypted Secrets Warning

If your account has parameter stores whose key names look sensitive (containing words such as `KEY`, `SECRET`, `TOKEN`, `PASSWORD`, or `CREDENTIAL`) but were created without encryption enabled, the OSC dashboard shows a warning in two places:

- **Dashboard banner** — a yellow advisory bar at the top of any dashboard page, with a link directly to the parameter stores list. The banner is dismissible for the current browser session.
- **Parameter stores table chip** — a warning chip on the affected row in the My Apps → Stores tab.

To resolve the warning, recreate the affected stores with encryption enabled (encryption cannot be added to an existing store). See the [Encrypted Secrets](#encrypted-secrets) section above for the creation steps.

Ask your AI agent to create a store with encryption (the default):

> "Set up a parameter store called myconfig"

The agent calls `setup-parameter-store`, which:

1. Generates a `PARAMETER_ENCRYPTION_KEY` stored server-side in the App Config Service instance
2. Generates a `CONFIG_API_KEY` — **shown once, cannot be retrieved later**. Copy it before the conversation continues and store it as an OSC Service Secret.
3. Creates the App Config Service with both keys configured

Callers use `CONFIG_API_KEY` as a bearer token to read decrypted values:

```bash
curl https://myconfig.eyevinn-app-config-svc.auto.prod-se.osaas.io/api/v1/config/API_KEY \
  -H "Authorization: Bearer <CONFIG_API_KEY>"
```

Without the header, secret values are returned as `***`.

### What `***` means

`***` is not an error. It means the value is stored intact, encrypted at rest, and will be decrypted and injected correctly into your app at startup. The mask is a read-time guard applied when no `CONFIG_API_KEY` is present in the request.

When a Web Runner, WASM Runner, or Agent Task starts up, the platform connects to your parameter store **with** the `CONFIG_API_KEY`, decrypts every secret parameter, and injects each one as an environment variable before your code runs. Your code reads the real decrypted value via `process.env.MY_KEY` or `$MY_KEY` — the secret is never exposed in the task definition or conversation history.

If you need to verify that a secret was stored correctly, call `get-parameter` with your `configApiKey` from the chat or a separate API call — not from inside a running task. Once the task is running, trust the environment variable injected at startup rather than trying to re-read the store.

**Marking parameters as secrets**

Once your store has encrypted secrets enabled, mark individual values as secrets when writing them:

> "Set the parameter API_KEY to sk-abc123 as a secret in my configstore"

The agent calls `set-parameter` with `secret: true`. Secret values are stored encrypted and shown as `***` in the web UI.

To set multiple secrets at once:

> "Set DATABASE_URL, STRIPE_KEY, and WEBHOOK_SECRET in myconfig as secrets"

The agent calls `bulk-set-parameters` with those keys listed in `secretKeys`.

**Creating via the web console**

When creating a new parameter store from the My Apps dashboard, toggle **Enable Encrypted Secrets** before clicking **Create**. The modal shows the `CONFIG_API_KEY` within seconds, as soon as provisioning begins. You can:

- Click the **copy** icon to copy the key to your clipboard.
- Click the **download** icon to save the key as a `.env` file (e.g. `myconfig-config-api-key.env`) — useful as a backup before storing it in a secrets manager.

Before the **Done** button becomes active, you must check the **"I have saved this key securely"** acknowledgment checkbox. This ensures you have a record of the key before the modal closes. The key is never shown again.

While the store finishes starting up, it appears in the Parameter Stores list with a `Provisioning` state and its action buttons disabled. Once provisioning completes and the store reports ready, the buttons become active. App creation dialogs that ask you to select a parameter store will also wait until the chosen store is ready before allowing you to proceed.

### Regenerating Credentials

If your `CONFIG_API_KEY` is compromised, lost, or needs rotating as part of a security policy, you can regenerate it from the dashboard. The old key is invalidated immediately when a new one is issued.

**Via the web console:**

1. Go to [My Apps → Stores](https://app.osaas.io/dashboard/my-apps) and switch to the **Stores** tab.
2. Find the parameter store row and click the **key icon** (orange, labelled "Regenerate credentials").
3. Confirm the warning — the old key will stop working immediately.
4. The new `CONFIG_API_KEY` is displayed once. Use the **copy** icon to copy it, or the **download** icon to save it as a `.env` file.
5. Check **"I have saved this key securely"** — the **Done** button stays disabled until you confirm this.

> Update any services, scripts, or environment variables that use the old key before closing the dialog. Any caller still using the old key will receive 401 responses until updated.

**Via MCP (AI Agent):**

> "Rotate the API key for my parameter store called myconfig"

The agent uses the `rotate-parameter-store-key` MCP tool, which:

1. Generates a new `CONFIG_API_KEY` for the parameter store
2. Automatically updates all agent tasks that reference this store via `configService` — no manual task editing required
3. Automatically updates all custom apps (My Apps) that reference this store via `configService`
4. Returns a secure one-time download link for the new key — the key is never shown in plain text in the conversation

The response includes a summary of how many agent tasks and custom apps were updated. Any external services or scripts not managed by OSC must be updated manually using the downloaded key.

### Deleting a Parameter Store

To remove a parameter store and all its associated resources, ask your AI agent:

> "Delete the parameter store myconfig"

The agent calls `delete-parameter-store`, which removes the App Config Service instance, the Valkey instance, and the associated encryption secrets in a single operation. The deletion is best-effort and idempotent, so you can retry safely if a partial failure occurs.

> **Warning:** Deleting a parameter store is permanent. Any application that depends on the store will lose access to its configuration values.

### Fuzzy Store Name Resolution

If you mistype a store name, the AI agent automatically resolves it to the closest match. For example, if your store is called `altravoconf` and you ask for `altravo`, the agent will find the correct store via prefix match and note the correction in its response. Auto-resolve applies to read-only operations (`list-parameters`, `get-parameter`, `bulk-get-parameters`). Write operations (`set-parameter`, `delete-parameter`) require the exact store name to avoid accidental writes to the wrong store.

## Manual Setup via Web Console

If you prefer to set up manually:

### Step 1: Create a Valkey Instance

1. Navigate to the [Valkey service](https://app.osaas.io/dashboard/service/valkey-io-valkey)
2. Click **Create valkey**
3. Enter a name (e.g., `configstore`)
4. Click **Create**
5. Wait for the instance to be ready

### Step 2: Get Connection Details

1. Go to your active services dashboard
2. Click on your Valkey instance
3. Note the **External IP** and **External Port**
4. Construct the Redis URL: `redis://<external-ip>:<external-port>`

### Step 3: Create App Config Service

1. Navigate to the [App Config Service](https://app.osaas.io/dashboard/service/eyevinn-app-config-svc)
2. Click **Create app-config-svc**
3. Enter a name (e.g., `myconfig`)
4. In **RedisUrl**, enter the URL from Step 2
5. Click **Create**

### Step 4: Verify Setup

1. Click on your App Config Service instance
2. Click **Open** to access the web UI
3. Try adding a test configuration key/value pair

## Manual Setup via CLI

```bash
# Create Valkey instance
npx @osaas/cli create valkey-io-valkey configstore

# Get the Valkey instance details
npx @osaas/cli describe valkey-io-valkey configstore

# Extract IP and port from the output, then create App Config Service
npx @osaas/cli create eyevinn-app-config-svc myconfig \
  -o RedisUrl="redis://123.45.67.89:12345"
```

Replace `123.45.67.89:12345` with the actual external IP and port from the Valkey instance.

## Using Your Parameter Store

### Managing Configuration via Web UI

1. Open your App Config Service instance from the dashboard
2. Click **Open** to access the web UI
3. Add key-value pairs:
   - **Key**: `DATABASE_URL`
   - **Value**: `postgresql://user:pass@host:5432/db`
4. Values are immediately available via the API

### Using with Web Runner

When creating a Web Runner instance, specify your parameter store in the **ConfigService** field:

```bash
npx @osaas/cli create eyevinn-web-runner myapp \
  -o SourceUrl="https://github.com/yourusername/yourapp" \
  -o ConfigService="myconfig"
```

All configuration values will be loaded as environment variables when your app starts.

### Using with WASM Runner

Similarly for WASM Runner:

```bash
npx @osaas/cli create eyevinn-wasm-runner mywasm \
  -o WasmUrl="https://example.com/app.wasm" \
  -o ConfigService="myconfig"
```

### Accessing via API

#### Get a value

```bash
curl https://myconfig.eyevinn-app-config-svc.auto.prod-se.osaas.io/api/v1/config/DATABASE_URL
```

Response:

```json
{
  "key": "DATABASE_URL",
  "value": "postgresql://user:pass@host:5432/db"
}
```

#### Set a value

```bash
curl -X POST https://myconfig.eyevinn-app-config-svc.auto.prod-se.osaas.io/api/v1/config \
  -H "Content-Type: application/json" \
  -d '{"key":"API_KEY","value":"sk_live_abc123"}'
```

#### List all values

```bash
curl https://myconfig.eyevinn-app-config-svc.auto.prod-se.osaas.io/api/v1/config
```

### Using in Application Code

If your Web Runner application needs to fetch config at runtime:

```javascript
import { Context } from "@osaas/client-core";
import { getEyevinnAppConfigSvcInstance } from "@osaas/client-services";

async function getConfig(key) {
  const ctx = new Context();
  const configService = await getEyevinnAppConfigSvcInstance(ctx, 'myconfig');

  const response = await fetch(
    new URL(`/api/v1/config/${key}`, configService.url),
    { cache: 'no-store' }
  );

  if (response.ok) {
    const data = await response.json();
    return data.value;
  }
  return undefined;
}

// Usage
const apiKey = await getConfig('API_KEY');
```

## Best Practices

### Sensitive Values

For sensitive values like API keys and passwords, use **encrypted secrets** (the recommended approach):

1. Create the parameter store with `enableSecrets: true` (see [Encrypted Secrets](#encrypted-secrets-optional) above)
2. Mark sensitive parameters with `secret: true` when writing them

The values are stored encrypted at rest and masked in the UI. See the Encrypted Secrets section above for details.

Alternatively, you can combine plaintext parameter store values with OSC Service Secrets:

1. Store the sensitive value as a Service Secret
2. Reference it in your parameter store value using `{{secrets.secretname}}`
3. The secret value will be injected when the configuration is loaded

See [Credentials and Secrets](./User-Guide:-Credentials-and-Secrets) for the second approach.

### Configuration Naming

Use consistent naming conventions:

- **Environment-specific**: `PROD_DATABASE_URL`, `DEV_DATABASE_URL`
- **Service-specific**: `AUTH_SERVICE_URL`, `PAYMENT_SERVICE_URL`
- **Feature flags**: `FEATURE_NEW_DASHBOARD`, `ENABLE_BETA_FEATURES`

### Updating Configuration

- Configuration changes are immediate - no restart required for Web Runner or WASM Runner
- If your app caches config values, implement a refresh mechanism
- Use the web UI for manual updates, use the API for automated deployments

## Character Handling in Values

Parameter store values are stored via JSON and preserved faithfully in the parameter store itself. However, when values are **injected as environment variables** into your application at startup, shell metacharacters can cause problems.

### Shell Metacharacter Warning

⚠️ **Avoid shell metacharacters in parameter values** that will be injected as environment variables. The following characters may be silently corrupted or cause unexpected behaviour at runtime:

```
! $ # & * ? [ ] ( ) { } | ; < > `
```

**Safe characters** for environment variable values:
- Alphanumeric characters (`a-z`, `A-Z`, `0-9`)
- Hyphens (`-`), underscores (`_`), dots (`.`), slashes (`/`), colons (`:`), at-signs (`@`)
- Most printable characters **except** the shell metacharacters listed above

### Handling Special Characters in Passwords

If your password or secret must contain shell metacharacters (e.g., `Mypassword2024!`), use base64 encoding:

```bash
# Encode the value
echo -n 'Mypassword2024!' | base64
# Output: TXlwYXNzd29yZDIwMjQh

# Store the base64-encoded value in the parameter store
```

Then decode it in your application code:

```javascript
// Node.js example
const password = Buffer.from(process.env.MY_PASSWORD, 'base64').toString('utf-8');
```

This ensures the value is preserved faithfully through the environment variable injection.

## Troubleshooting

### App Config Service won't start

- Verify the Valkey instance is running and healthy
- Check the Redis URL format: `redis://<ip>:<port>` (no trailing slash)
- Ensure the external IP and port are correct

### Configuration values not loading in Web Runner

- Verify the ConfigService parameter matches the exact name of your App Config Service instance
- Check that the App Config Service instance is running
- Look at the Web Runner logs for connection errors
- If logs show `[CONFIG] ERROR` or `Authorization: command not found`, the config service token may have expired — recreate the app with `delete-my-app` + `create-my-app`

### Zero environment variables loaded

If logs show `[CONFIG] Loaded 0 environment variable(s)` or `[CONFIG] WARNING: Config service returned no valid environment variables`:

1. Verify the parameter store has keys set: use `list-parameters` MCP tool or the App Config web UI. The tool shows each key name with a presence indicator (`set` or `empty`) so you can quickly check whether values have been written without exposing the raw values.
2. Check if the config service authentication failed (look for error messages in the logs)
3. If auth failed, rebuild the app (`restart-my-app` with `rebuild=true`) to migrate to a long-lived refresh token
4. **Monorepo apps (subPath):** If your app uses both `subPath` and `configService`, the workspace's start command may bypass the root-level config loading. See [Monorepo Apps with subPath and configService](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Managing-Custom-Apps.html#monorepo-apps-with-subpath-and-configservice) for details

### Can't access the web UI

- Ensure the App Config Service instance is in "Running" state
- Try refreshing the instance URL
- Check the service status page for any platform issues

## Related Resources

- [Service: App Config Svc](https://docs.osaas.io/osaas.wiki/Service%3A-App-Config-Svc.html) - Detailed App Config Service documentation
- [Service: Valkey](https://docs.osaas.io/osaas.wiki/Service%3A-Valkey.html) - Redis-compatible data store
- [Service: Web Runner](https://docs.osaas.io/osaas.wiki/Service%3A-Web-Runner.html) - Using parameter store with Web Runner
- [Service: WASM Runner](https://docs.osaas.io/osaas.wiki/Service%3A-WASM-Runner.html) - Using parameter store with WASM Runner
- [User Guide: Credentials and Secrets](./User-Guide:-Credentials-and-Secrets) - Service secrets, OSC access token, git credentials, and AI credentials
- [User Guide: Enable OSC with AI agents](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Enable-OSC-with-AI-agents.html) - MCP setup for automated parameter store creation
- [Developer Guide: Overview](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Overview.html) - Example code using parameter store

## Pricing

Both Valkey and App Config Service are billed separately based on runtime. See [Pricing](https://docs.osaas.io/osaas.wiki/Pricing.html) for details.
