# Managing Custom Apps

After deploying a custom application via [My Apps](https://app.osaas.io/dashboard/my-apps), you can manage it with restart, rebuild, high-availability, and custom domain features. This guide covers the operational features available for deployed apps.

## Restart vs Rebuild

When your application needs updating, you have two options:

### Restart

A restart pulls the latest code from GitHub and restarts the application container. It reuses the existing dependency cache (node_modules) if the lockfile has not changed.

Use restart when:
- You pushed new code to your repository
- You changed configuration values in the parameter store
- The application is stuck or unresponsive

### Rebuild

A rebuild fully recreates the application instance from scratch. It deletes the running instance and creates a new one, clearing all caches and rebuilding from the latest source code and container image.

Use rebuild when:
- You changed `package.json` dependencies and the cached node_modules are stale
- You need to pick up a new base image or runtime version
- A restart did not resolve your issue

### How to Restart or Rebuild

**Via the Web Console:**

1. Go to [My Apps](https://app.osaas.io/dashboard/my-apps)
2. Click the update (refresh) icon on your application card
3. Choose **Restart** or **Rebuild** in the dialog
4. Click **Confirm**

**Via MCP (AI Agent):**

> "Restart my app called myapp"

> "Rebuild my app called myapp"

The MCP `create-my-app` tool and CLI support both operations.

## High Availability (HA) Mode

HA mode provides zero-downtime deployments by running two instances of your application in a blue-green configuration.

### How HA Works

When HA is enabled, OSC maintains two copies of your application:
- **Active (a-side)** — the instance currently serving traffic
- **Standby (b-side)** — a warm standby ready to take over

When you restart or rebuild with HA enabled, only the standby is updated first. Once the standby passes health checks, traffic is switched to it. This means your application stays available throughout the update process with no downtime.

The update flow:
1. The standby instance is restarted (or rebuilt)
2. OSC polls the standby's `/healthz` endpoint until it responds with HTTP 200
3. The proxy switches traffic from the active to the standby
4. The previously active instance becomes the new standby

### Enabling HA

**Via the Web Console:**

1. Go to [My Apps](https://app.osaas.io/dashboard/my-apps)
2. Find your application card
3. Toggle the **HA** switch to enable it
4. The standby instance is created automatically with the same configuration as your active instance

**Via MCP (AI Agent):**

> "Enable HA for my app called myapp"

### Disabling HA

**Via the Web Console:**

1. Go to [My Apps](https://app.osaas.io/dashboard/my-apps)
2. Toggle the **HA** switch off
3. The standby instance is removed

**Via MCP (AI Agent):**

> "Disable HA for my app called myapp"

### Requirements

- Your application must expose a `/healthz` endpoint that returns HTTP 200 when the app is healthy. OSC uses this to determine when the standby is ready to receive traffic.
- HA mode creates a second instance, which counts as an additional service instance for billing purposes.

### What Gets Copied to the Standby?

When HA is enabled, the standby instance receives an exact copy of the active instance's configuration, including:
- GitHub repository URL
- GitHub token (for private repos)
- Parameter store (ConfigService) configuration
- OSC access token
- Sub-path (for monorepo deployments)

Any future configuration changes should be applied by updating the active instance and then restarting (which triggers the blue-green update flow).

## Custom Domains

You can assign a custom domain to your application so users access it at your own URL instead of the default `*.auto.prod.osaas.io` address. See [Custom Domains](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Custom-Domains.html) for the full setup guide.

## Viewing Logs

Application logs can be viewed via the MCP tools:

> "Show me the logs for my app called myapp"

Or via CLI:

```bash
npx @osaas/cli logs eyevinn-web-runner myapp
```

## Configuration with Parameter Store

To manage environment variables for your application, use a [Parameter Store](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Parameter-Store.html). Values in the parameter store are injected as environment variables when your application starts.

Changes to the parameter store take effect on the next restart or rebuild.

## Decision Matrix for AI Agents

When a user asks about managing their app, use this guide:

| User wants to... | Recommended action |
|---|---|
| Deploy latest code changes | Restart |
| Fix dependency or cache issues | Rebuild |
| Achieve zero-downtime updates | Enable HA, then restart |
| Use a custom domain | See [Custom Domains guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Custom-Domains.html) |
| Change environment variables | Update parameter store, then restart |

## Related Resources

- [Deploy or Publish Your Application](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Deploy-or-Publish-Your-Application.html) — How to deploy apps on OSC
- [Custom Domains](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Custom-Domains.html) — Setting up custom domain names
- [Parameter Store](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Parameter-Store.html) — Managing application configuration
- [Service: Web Runner](https://docs.osaas.io/osaas.wiki/Service%3A-Web-Runner.html) — Web Runner service documentation
