# Connect AI Agents with OSC

The integration of Model Context Protocol (MCP) into Eyevinn Open Source Cloud (OSC) now enables anyone – regardless of technical expertise – to deploy and manage sophisticated web services simply by [describing their needs in plain language](https://web.player.eyevinn.technology/?manifest=https%3A%2F%2Feyevinn.ce.prod.osaas.io%2Fchannels%2Foscmcpdemos%2Fmaster.m3u8).

In this guide we describe how you enable this in your favorite AI agent.

> **Want OSC to run your agent tasks automatically?** Check out [My Agent Tasks](Feature:-My-Agent-Tasks) to schedule Claude Code tasks that run in the cloud on your behalf — no local machine required.

## For Claude Desktop Users

Configure and extend your Claude for Desktop so that it can get access to all the tools provided by Open Source Cloud. Don't worry it will ask for your permissions before executing any actions.

### Step 1: Download Claude for Desktop

Start by downloading [Claude for Desktop](https://claude.ai/download), choosing either macOS or Windows.

Follow the installation instructions.

If you already have Claude for Desktop, make sure it's on the latest version by clicking on the Claude menu on your computer and selecting "Check for Updates…"

### Step 2: Connect Claude with OSC

Open Claude Desktop and go to Customize > Connectors. Click "+ Add" and choose "Add custom connector".

Give the connector a name, for example "OSC", and enter the URL `https://mcp.osaas.io/mcp`. Click Continue and keep the sign-in settings Claude suggests, then click Add.

Claude then asks you to sign in to Open Source Cloud and allow access for Claude to use your OSC account on your behalf. If the connector shows a "Connect" button, click it to start the sign-in. Press the button "Allow" when asked.

### Step 3: Try it out!

You can now talk to Claude to help you perform various tasks and it will complete the tasks using all the open source tools that Eyevinn Open Source Cloud are making available.

Here are some things you might try to ask Claude:

- Can you help me setup a stream for live streaming?
- Can you create English subtitles in VTT format for my video file?
- Can you take my video file and turn it into a black and white movie?
- Can you create a workspace mailbox for me? (Personal plans and above)
- Can you check the status of my workspace email?
- What is the status of my eyevinn-test-adserver instance?
- Restart my eyevinn-subtitle-generator instance called mysubs
- Pause my eyevinn-test-adserver instance called myadserver (or: suspend, stop, shut down, turn off, disable — all treated as a reversible pause)
- Update the configuration of my eyevinn-test-adserver instance called myadserver (changes are merged with the existing config; unspecified settings are preserved; if the service does not support configuration updates the agent reports this clearly instead of failing silently)
- Estimate the cost of running eyevinn-test-adserver before I deploy it
- Create a service token for eyevinn-test-adserver so I can call its API
- Create a delegate token for my service instance so I can share temporary access with a colleague
- Set the IP allowlist on my eyevinn-test-adserver instance called myadserver to 203.0.113.0/24 (restrict access to a specific network)
- Clear the IP allowlist on my myadserver instance so it is reachable from any IP
- What service categories are available on OSC?
- List all services in the database category
- List my static sites (uses `list-my-pages` — shows all My Page sites with their public URL and status)
- Create a static site called my-docs and publish these files to it (uses `create-my-page`, `upload-my-page-files`, `publish-my-page`)
- Delete my static site called my-docs (uses `delete-my-page`)
- What OSC tools and capabilities are available? (uses `list-osc-capabilities`)
- What's my current token usage and which services are consuming the most?
- How long will my tokens last at my current usage rate?
- Upgrade my plan to Professional
- Create a personal access token called "ci-pipeline" for CI use, valid for 30 days
- List all my personal access tokens
- Revoke my personal access token with ID pat-abc123
- Wait for my myadserver instance to become ready (uses `wait-for-service-ready` — the agent calls this automatically after creating an instance, polling every 10 seconds until it reports healthy or times out after 5 minutes)
- Which workspace am I connected to right now? (uses `refresh-workspace` — re-reads which workspace your current token maps to; useful if the agent appears to be managing the wrong workspace after you reconnect or switch sub-workspaces)

When you ask about your plan or token usage, the AI agent provides a per-service breakdown showing which services consume the most tokens, your consumption trend, and an estimate of how long your balance will last. If you ask to upgrade your plan, the agent can generate a direct Stripe Checkout link — useful when working in a terminal-based agent like Claude Code.

### Managing Personal Access Tokens via AI Agent

You can create, list, and revoke Personal Access Tokens (PATs) directly from your AI agent. This is useful for provisioning automation credentials without opening the web console.

**Create a PAT for a CI pipeline:**

> "Create a personal access token named 'ci-deploy' with purpose 'github-actions', expiring in 30 days"

The agent returns the token value and its metadata. **The raw token is shown only once — copy it immediately and store it in your secrets manager.**

The expiry is capped at the remaining lifetime of the PAT you used to authenticate the MCP session, so you cannot mint tokens that outlive your own.

**List existing tokens:**

> "List all my personal access tokens"

**Revoke a token:**

> "Revoke my personal access token with ID pat-abc123"

### Waiting for Service Instances to Start

After creating a service instance, the agent automatically calls `wait-for-service-ready` to poll the instance until it reports healthy. You do not need to ask for this explicitly — the agent handles it after every `create-service-instance` call.

The tool polls every 10 seconds and returns as soon as the instance is running (up to a maximum of 5 minutes). If the instance fails to start within that window, the agent tells you and suggests checking the logs.

If you ever want to wait for an existing instance that is already starting, you can ask directly:

> "Wait for my myadserver instance to be ready"

### Calling a Service's HTTP API

Once a service instance is running you can call its HTTP API directly through the AI agent using two tools:

- **`get-service-api`** — discovers the API surface of a running instance by fetching its OpenAPI spec. Returns a compact list of `METHOD /path — summary` lines (up to 100 paths). Use this before making POST, PUT, or PATCH calls to find valid endpoints and required fields.
- **`call-service-endpoint`** — executes an HTTP request against a running instance using your OSC credentials. Supports GET, POST, PUT, PATCH, and DELETE.

The recommended workflow for unfamiliar APIs is:

1. Get the instance URL from `list-service-instances`
2. Ask the agent to discover the API: *"What endpoints does my Open Videocore instance expose?"*
3. Then call an endpoint: *"Create a channel called 'my-stream' on my Open Videocore instance"*

The agent automatically calls `get-service-api` before POST/PUT/PATCH requests to unfamiliar paths, so you often do not need to trigger discovery explicitly.

> **Note:** `call-service-endpoint` is annotated as potentially destructive (`destructiveHint: true`) even for GET requests, because the HTTP method is a runtime argument rather than part of the tool schema. The tool itself does not ask for confirmation, but some MCP clients may ask you before they make a call.

### Reconnecting and Switching Workspaces

If you reconnect the OSC MCP connector or switch to a different sub-workspace while Claude is running, subsequent tool calls may still target your previous workspace. To force Claude to re-read which workspace the current token maps to, ask:

> "Which workspace am I connected to right now?"

The agent calls `refresh-workspace`, which returns the workspace ID decoded live from your current authentication token along with a timestamp confirming this is a fresh read (not a cached value). If the returned workspace ID differs from what you expected, update your MCP connector with the correct token and ask again to confirm the switch.

### Discovering All Capabilities

The default MCP connection exposes a curated set of essential tools. To discover the full capability surface, ask the agent to run `list-osc-capabilities`. It returns all available tool categories and workflow skills (prompts).

You can also scope which MCP tools are exposed by appending `?filter=<category>` to your MCP server URL. This keeps the tool list focused on a single domain — useful for agents that only need a subset of OSC capabilities.

| Filter | Tools exposed |
|---|---|
| `instances` | Service instance management (create, delete, describe, restart, backup, suspend) |
| `apps` | My Apps deployment, Agentic SDLC, Git credentials |
| `databases` | Database creation and management |
| `storage` | Object storage buckets |
| `domains` | Custom domain mappings |
| `mailboxes` | Email and mailbox tools |
| `analytics` | Analytics setup |
| `billing` | Plan, subscription, and cost tools |
| `admin` | Tokens, audit logs, cache, feedback admin, consent |
| `agent-tasks` | Agent task CRUD |
| `pages` | My Page static site hosting on `*.pages.osaas.io` |

For example, to expose only database tools, configure your MCP client with `https://mcp.osaas.io/mcp?filter=databases`.

### MCP URL Modes

In addition to category filters, the OSC MCP server supports scoped modes accessible via path segments or query parameters.

| Mode | Path (OAuth clients) | Query param | Description |
|---|---|---|---|
| Read-only | `/mcp/read-only` | `?mode=readonly` | Exposes only tools that do not modify state (list, describe, get). Useful for monitoring and audit agents that should never create or delete resources. |
| Operator | `/mcp/operator` | `?mode=operator` | Exposes three meta-tools for marketplace embedding: `osc_search_tools`, `osc_call_tool`, and `ask-osc-architect`. Use this when building a product that embeds OSC into its own AI assistant. |

OAuth-based MCP clients (Claude.ai connectors, ChatGPT) must use the path form — each scoped path is a distinct RFC 9728 protected resource with its own metadata document at `/.well-known/oauth-protected-resource{path}`. Query parameters are equivalent for static-token clients and remain fully supported.

Category filters also have path equivalents: `/mcp/category/{name}` (e.g. `/mcp/category/databases`).

Example path URL: `https://mcp.osaas.io/mcp/read-only`
Example query URL: `https://mcp.osaas.io/mcp?mode=readonly`

#### Embedding OSC in Your Own AI Product (Operator Mode)

If you are building a product with an embedded AI assistant and want to give it access to OSC capabilities without exposing the full tool surface, use operator mode. Your assistant gets three tools:

- **`osc_search_tools`** — returns a lightweight catalog of OSC tool names and descriptions (no schemas). Use this to let your assistant discover which OSC operation to call next. Optionally filter by category or a free-text query.
- **`osc_call_tool`** — dispatches a call to any OSC tool by name, passing the required arguments. The tool executes with normal user-scoped permissions.
- **`ask-osc-architect`** — answers platform design and architecture questions without requiring a full tool surface. Accepts either a `question` or a `requirements` field (both are equivalent aliases — use whichever fits your agent's prompting style).

On the full tool surface, the `reset-architect-conversation` tool clears your stored `ask-osc-architect` conversation history so the next question starts with a fresh context. Use it when the architect starts repeating itself or reports that the context window is exceeded.

This minimal surface keeps your assistant's context window lean and avoids exposing the full OSC schema to an external AI client.

Configure your embedded assistant with:

```
https://mcp.osaas.io/mcp/operator
```

The `?mode=operator` query parameter is equivalent for static-token clients. Your users still authenticate with their own OSC account — operator mode affects which tools are visible, not who the actions run as.

When you ask the agent to estimate the cost of a service before deploying it, the agent checks your current token balance, daily refill rate, and burn rate to project how many days your balance will last after adding the new service. It will suggest upgrading your plan if you are running low.

You can also estimate the cost of a full stack of services in one go by listing them together:

> "Estimate the total cost of running a PostgreSQL database, a Ghost blog, and a Plausible Analytics instance"

The agent calls `estimate-service-cost` with a `services` array and returns a single aggregate verdict with a per-service breakdown table showing the daily token cost and projected runway for the combined stack.

As needed, Claude will call the relevant tools and seek your approval before taking an action.

## For Claude Code Users

Visit [Settings → MCP](https://app.osaas.io/dashboard/profile/mcp) in the OSC web console and copy the connection command from there. The command includes your personal MCP URL with authentication pre-configured. Paste and run it in your terminal, then start Claude Code:

```
% claude
```

Claude Code is now connected to OSC and ready to use.

### Build a Full-Stack App with Claude Code and OSC

Want to see a complete example? The [Build & Deploy a Full-Stack App with Claude Code](https://www.osaas.io/tutorials/claude-code-fullstack-deploy) tutorial walks through a 5-step workflow — from project setup to a live production deployment — using Claude Code with the OSC MCP integration.

### Manage Services from a Service Page

When you have active instances of a service, an **"Manage with AI Agent"** chip appears on the service's dashboard page. Clicking it opens the AI Agent panel with a pre-filled prompt to list your instances of that service — a quick way to jump into AI-assisted management.

### Spawning Subagents with OSC MCP Access

When Claude Code spawns a subagent using the `Agent` tool, the subagent does **not** inherit the parent session's MCP connections. If your subagent needs to call OSC tools, you must pass the MCP configuration to it explicitly.

The `get-mcp-config` OSC tool returns a `.claude/settings.json` template. It never returns your own token: the `Authorization` header holds the placeholder `Bearer <OSC_PAT>`, and you replace it with a dedicated token that you create for the subagent.

1. Ask Claude Code: **"Give me the OSC MCP config for a subagent"** (or call `get-mcp-config` directly)
2. Claude returns a JSON snippet with the placeholder `Bearer <OSC_PAT>`
3. Ask Claude to create a dedicated token for the subagent with `create-personal-access-token` (or `create-access-token` if your session uses a fine-grained token that holds `tokens:create`). It returns a one-time download link
4. Download the token from that link and substitute it for `<OSC_PAT>` in the file with a command that does not print it, for example `TOKEN=$(curl -fsS "<download-link>") && sed -i.bak "s|<OSC_PAT>|$TOKEN|" .claude/settings.json && rm .claude/settings.json.bak && unset TOKEN`
5. Write the snippet to `.claude/settings.json` in the subagent's working directory before spawning it, or put the placeholder block and the one-time download link in the subagent's prompt so it can write the file and substitute the token itself. Never paste a token into a prompt or chat

(Plain English: the block you get back is a template. The real token is something you create separately and put into the file yourself.)

The returned template looks like this:

```json
{
  "mcpServers": {
    "osc": {
      "type": "http",
      "url": "https://mcp.osaas.io/mcp",
      "headers": {
        "Authorization": "Bearer <OSC_PAT>"
      }
    }
  }
}
```

This is especially useful when you use [My Agent Tasks](Feature:-My-Agent-Tasks) to run orchestrator tasks that spawn their own specialist subagents — each subagent needs this configuration to call OSC tools independently.

### Project-specific OSC workspace connection in Claude Code

Use this when a project works against a different OSC workspace than the one
your claude.ai "OSC" connector is signed in to.

#### Set up

1. Go to the project directory. The connection is tied to the directory you
   run the command in.

   ```bash
   cd /path/to/project
   ```

2. Add the OSC MCP server with a name that says which workspace it is for.

   ```bash
   claude mcp add --transport http osc-<workspace> https://mcp.osaas.io/mcp
   ```

   This uses local scope: it is stored in your own `~/.claude.json`, only
   applies to this project, and nothing is written to the repo.

3. Sign in. `claude mcp add` does not prompt for this. Start Claude Code in a
   terminal from the project directory, type `/mcp`, pick the server and choose
   Authenticate. Select the workspace in the browser sign-in.

   ```bash
   claude
   ```

4. Check the status. It should say `✔ Connected`.

   ```bash
   claude mcp list
   ```

5. Start a new Claude Code session in the project. Sessions that were already
   open do not pick up the new server.

#### Verify the workspace

Ask Claude to call `list-access-tokens` through the new server (via
`osc_call_tool`). Every record carries a `tenantId`, which is the workspace.

#### Good to know

- The local server replaces the claude.ai "OSC" connector in this project,
  because both point at the same URL. Other projects keep the claude.ai one.
- Do not use `--scope project`: that writes a `.mcp.json` meant to be committed.
  Use `--scope user` only if you want the workspace in every project.
- The sign-in is personal. Each person repeats steps 1 to 3 on their machine.

#### Remove

```bash
claude mcp remove osc-<workspace> -s local
```

### Troubleshooting

If the command above does not work, you can configure the connection manually by editing your Claude configuration file `~/.claude.json`. Replace `<personal-access-token>` with the token from [API Access](https://app.osaas.io/dashboard/profile/api):

```
"mcpServers": {
  "osc": {
    "type": "http",
    "url": "https://mcp.osaas.io/mcp",
    "headers": {
      "Authorization": "Bearer <personal-access-token>"
  }
},
```

## For VS Code Users

Click on View and Command Palette menu item.

<img width="319" height="136" alt="Skärmavbild 2025-09-15 kl  20 50 36" src="https://github.com/user-attachments/assets/fa45a836-fafc-4541-a779-0e2ac7b80708" />

Start typing "MCP" and choose Add server.

<img width="658" height="202" alt="Skärmavbild 2025-09-15 kl  20 51 30" src="https://github.com/user-attachments/assets/1aba3d3f-a0bc-4752-a1c9-1218752c2271" />

Choose HTTP.

<img width="623" height="195" alt="Skärmavbild 2025-09-15 kl  20 52 14" src="https://github.com/user-attachments/assets/9dda8d69-a3f2-464e-85fe-ba396040b8c8" />

Enter the following URL: `https://mcp.osaas.io/mcp`

Give it a name, for example "Open Source Cloud".

Choose whether it should be globally available or only the current workspace. Then choose Allow when asked for allowing authentication.

<img width="386" height="295" alt="Skärmavbild 2025-09-15 kl  20 53 53" src="https://github.com/user-attachments/assets/22742330-1889-4c6e-979f-4b1ecdd58425" />

Authenticate in Open Source Cloud and give VS Code access to your account. Once authenticated you should have the tools available for your agent.

<img width="612" height="194" alt="Skärmavbild 2025-09-15 kl  20 55 20" src="https://github.com/user-attachments/assets/a2a75c20-b796-404a-a18a-e705711427d4" />

### Alternative: Bearer token via .vscode/mcp.json

If the OAuth flow does not work or you prefer direct token authentication, you can use a project-level configuration file instead.

1. Get your Bearer token from [API Access](https://app.osaas.io/dashboard/profile/api) in the OSC web console.
2. Create `.vscode/mcp.json` in your project root and add:

```json
{
  "servers": {
    "osc": {
      "type": "http",
      "url": "https://mcp.osaas.io/mcp",
      "headers": { "Authorization": "Bearer <your-token>" }
    }
  }
}
```

Replace `<your-token>` with your actual token. Do not commit this file to version control — it contains your personal access token.

## For Cursor Users

Cursor supports MCP through a configuration file.

### Step 1: Create or Edit the MCP Configuration File

Create or edit the file at `~/.cursor/mcp.json` with the following content:

```json
{
  "mcpServers": {
    "osc": {
      "type": "http",
      "url": "https://mcp.osaas.io/mcp"
    }
  }
}
```

### Step 2: Restart Cursor

Close and reopen Cursor for the configuration to take effect.

### Step 3: Authenticate

When you first interact with your AI agent in Cursor, it will prompt you to authenticate with OSC. Click the authentication link and grant access.

### Troubleshooting

If authentication via browser doesn't work, you can use your personal access token:

1. Navigate to [API Access](https://app.osaas.io/dashboard/profile/api) in the OSC web console
2. Copy your personal access token
3. Update `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "osc": {
      "type": "http",
      "url": "https://mcp.osaas.io/mcp",
      "headers": {
        "Authorization": "Bearer <your-personal-access-token>"
      }
    }
  }
}
```

Replace `<your-personal-access-token>` with your actual token.

## For Windsurf Users

Windsurf supports MCP through a JSON configuration file.

### Step 1: Create or Edit the MCP Configuration File

Create or edit the file at `~/.codeium/windsurf/mcp_config.json` with the following content:

```json
{
  "mcpServers": {
    "osc": {
      "serverUrl": "https://mcp.osaas.io/mcp",
      "headers": {
        "Authorization": "Bearer <your-personal-access-token>"
      }
    }
  }
}
```

Replace `<your-personal-access-token>` with the token from [API Access](https://app.osaas.io/dashboard/profile/api) in the OSC web console.

### Step 2: Restart Windsurf

Close and reopen Windsurf for the configuration to take effect.

## For Codex Users

Codex is OpenAI's CLI agent with MCP support.

### Option A: Connect via prompt (easiest)

Visit [Settings → MCP](https://app.osaas.io/dashboard/profile/mcp) in the OSC console. Find the Codex card and copy the connection prompt. Open Codex, start a new chat, paste the prompt, and follow the authentication steps. Open a fresh chat when done — OSC tools are now available.

### Option B: Config file

Create or edit `~/.codex/config.toml` and add:

```toml
[mcp_servers.osc]
url = "https://mcp.osaas.io/mcp"
bearer_token_env_var = "OSC_ACCESS_TOKEN"
```

Get your personal access token from [API Access](https://app.osaas.io/dashboard/profile/api) in the OSC web console and export it as `OSC_ACCESS_TOKEN` in the shell where you start Codex. Codex reads the token from that variable, so it is not stored in the file. If the variable is not set, Codex connects without authentication and the OSC tools will not work.

Prefer to sign in with your browser instead? Skip the token and run `codex mcp add osc --url https://mcp.osaas.io/mcp`, then `codex mcp login osc`.

## For ChatGPT Desktop Users

ChatGPT Desktop connects to OSC through its built-in Codex mode rather than the native Connectors UI. You use your own ChatGPT/OpenAI subscription with OSC — if you need more AI usage, upgrade your plan directly with OpenAI.

1. Download and install [ChatGPT Desktop](https://openai.com/chatgpt/download/) (macOS or Windows).
2. Open ChatGPT and click the arrow next to the ChatGPT logo, then switch to **Codex**.
3. Visit [Settings → MCP](https://app.osaas.io/dashboard/profile/mcp) in the OSC console, find the ChatGPT card, and copy the connection prompt (`Add this MCP as a Streamable HTTP connection: https://mcp.osaas.io/mcp and complete the authentication.`).
4. Paste the prompt into the Codex chat and follow the connect/authentication prompt.
5. Create a new chat for the connection to take effect. OSC tools are now available in your conversations.

For more information, see the [OpenAI MCP documentation](https://platform.openai.com/docs/mcp).

## For Amazon Q CLI Users

Amazon Q CLI supports MCP servers through a JSON configuration file.

### Step 1: Install Amazon Q CLI

```bash
brew install amazon-q
```

### Step 2: Configure the MCP Server

Create or edit `~/.aws/amazonq/mcp.json` and add:

```json
{
  "mcpServers": {
    "osc": {
      "command": "npx",
      "args": ["-y", "@osaas/mcp-server"],
      "env": { "OSC_ACCESS_TOKEN": "<replace_with_your_personal_access_token>" }
    }
  }
}
```

Replace `<replace_with_your_personal_access_token>` with the token from [API Access](https://app.osaas.io/dashboard/profile/api).

### Step 3: Use Amazon Q with OSC

Start a chat session with `q chat` and try: "list services on OSC".

For more information, see the [Amazon Q MCP documentation](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/q-in-IDE-mcp.html).

## For JetBrains Users

JetBrains IDEs (IntelliJ, WebStorm, GoLand, and others) support MCP through the AI Assistant settings.

1. Open your JetBrains IDE and go to **Settings > Tools > AI Assistant > Model Context Protocol**.
2. Click the **+** button to add a new MCP server.
3. Set the type to **Streamable HTTP**, name it **osc**, and paste `https://mcp.osaas.io/mcp` as the URL.
4. Click **OK** and restart the AI assistant. OSC tools appear in the AI chat.

You can also add the server manually by editing `~/.config/JetBrains/mcp.json`:

```json
{
  "mcpServers": {
    "osc": {
      "url": "https://mcp.osaas.io/mcp",
      "transportType": "streamable-http"
    }
  }
}
```

For more information, see the [JetBrains AI Assistant documentation](https://www.jetbrains.com/help/idea/ai-assistant.html).

## For Cline Users

Cline is an autonomous coding agent extension for VS Code.

1. Install the Cline extension from the VS Code marketplace.
2. Open the Cline sidebar and click the **MCP servers** icon (grid icon) at the top.
3. Click **Add MCP Server** and choose **Streamable HTTP**.
4. Name it **osc** and paste `https://mcp.osaas.io/mcp` as the URL.
5. Save. Cline lists connected tools automatically in each new task.

For more information, see the [Cline MCP documentation](https://docs.cline.bot/mcp-servers/connecting-to-a-remote-server).

## For Warp Users

Warp is an AI-native terminal that supports MCP agent actions.

1. Open Warp and click the **AI** icon in the toolbar to open Warp AI.
2. Go to **Settings > AI > MCP Servers**.
3. Click **Add MCP Server**.
4. Set transport to **Streamable HTTP**, name it **osc**, and paste `https://mcp.osaas.io/mcp` as the URL.
5. Save. Warp AI now has access to all OSC tools in agent sessions.

For more information, see the [Warp MCP documentation](https://docs.warp.dev/features/warp-ai/mcp).
