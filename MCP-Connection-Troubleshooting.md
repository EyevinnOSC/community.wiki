# MCP Connection Troubleshooting

This guide covers common issues when connecting to Eyevinn Open Source Cloud via MCP (Model Context Protocol) in Claude Desktop or other MCP clients.

## Client Compatibility

The OSC MCP server (`mcp.osaas.io`) uses Streamable HTTP transport with OAuth 2.1/PKCE. Not all AI clients support connecting to third-party remote MCP servers.

| Client | Supported |
|---|---|
| Claude Desktop | Yes |
| Claude Code | Yes |
| Cursor | Yes |
| VS Code (Copilot) | Yes |
| Windsurf | Yes |
| Cline | Yes |
| Warp | Yes |
| JetBrains AI Assistant | Yes |
| ChatGPT Desktop | Yes |
| Amazon Q CLI | Yes |
| Codex CLI | Yes |
| Claude.ai web (browser) | No |

**Claude.ai web sessions cannot connect to third-party remote MCP servers.** This is a platform limitation in the Claude.ai web product, not a bug in the OSC MCP server. Anthropic currently restricts remote MCP access in the web product to servers listed in the Claude.ai integrations registry, and `mcp.osaas.io` is not yet listed there.

If you are trying to use OSC tools from a Claude.ai browser session, use Claude Desktop or Cursor instead. See the [AI agents guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Enable-OSC-with-AI-agents.html) for setup instructions. This limitation may change when Anthropic opens third-party MCP server support to the Claude.ai web product.

## Verify Your Connection

Once you have connected your AI assistant to OSC via MCP, run a quick sanity check before doing anything else.

Ask your AI assistant:

> "List all available OSC services"

If the connection is working, you will see a list of services available on the platform (databases, media tools, storage services, and more). If you get an error or the assistant says it does not have any tools available, work through the troubleshooting steps below.

## Finding Your API Token

Several troubleshooting steps and manual configuration options require your personal access token. Here is how to create one:

1. Sign in at [app.osaas.io](https://app.osaas.io)
2. Click your avatar/email in the top-right corner and select **API Access**, or go directly to [app.osaas.io/dashboard/profile/api](https://app.osaas.io/dashboard/profile/api)
3. In **Access Tokens**, click **Create New Token**
4. Enter a **Token Name** (Description and Purpose are optional), pick an expiry date, and click **Create Token**
5. Copy the token immediately, you will not be able to see it again

> Keep your token private. Anyone with this token can access your OSC account. If you suspect it has been exposed, revoke it and create a new one on the API Access page.

## Troubleshooting Common Issues

### Invalid or Expired Token

**Symptom:** Tools stop responding, or you see authentication errors like `401 Unauthorized`.

**Fix:**
1. Go to [API Access](https://app.osaas.io/dashboard/profile/api) in the OSC web console
2. If your token has expired, revoke it and click **Create New Token** to create a new one
3. Update your MCP client configuration with the new token (see the client-specific setup guides for where to paste it)
4. For Claude Desktop, remove the MCP connector and re-add it to trigger a fresh OAuth flow

### Wrong MCP Endpoint

**Symptom:** The connection cannot be established, or you see a "server not found" error.

**Fix:** Use the correct MCP endpoint for your environment:

| Environment | MCP URL |
|---|---|
| Production (global) | `https://mcp.osaas.io/mcp` |
| Production (Sweden) | `https://mcp.svc.prod-se.osaas.io/mcp` |

Make sure the URL ends in `/mcp`, not `/sse` or just `/`.

### Node.js Not Installed (Claude Code)

**Symptom:** The `claude mcp add` command fails with "node: command not found" or similar.

**Fix:** Claude Code requires Node.js 18 or later. Install it from [nodejs.org](https://nodejs.org/) or via your package manager:

```bash
# macOS with Homebrew
brew install node

# Ubuntu / Debian
sudo apt install nodejs npm

# Windows: download the LTS installer from https://nodejs.org/
```

After installing Node.js, run the MCP connection command again from the [Settings/MCP](https://app.osaas.io/dashboard/profile/mcp) page in the OSC web console.

### Firewall or Proxy Environments

**Symptom:** Connection times out, or authentication redirects never complete in corporate environments.

**Fix:**
1. Ensure outbound HTTPS (port 443) is allowed to `mcp.osaas.io`
2. If your proxy intercepts HTTPS traffic, add `mcp.osaas.io` and `app.osaas.io` to your proxy bypass list
3. Try disconnecting from your VPN temporarily to confirm whether it is blocking the connection
4. If the OAuth browser flow is blocked, use a personal access token for direct authentication instead (see the manual configuration instructions in the [AI agents guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Enable-OSC-with-AI-agents.html))

## Auth Window Doesn't Open

When you add the OSC MCP server to Claude Desktop and the OAuth authentication window doesn't appear:

### Windows
1. **Check default browser**: Ensure a default browser is set in Windows Settings → Apps → Default apps
2. **Try opening the auth URL manually**: Copy and paste `https://mcp.osaas.io/auth` into your browser
3. **Check firewall/proxy**: Corporate firewalls or VPNs may block the OAuth redirect. Try disconnecting from VPN temporarily
4. **Restart Claude Desktop**: Close Claude Desktop completely (check system tray) and reopen it
5. **Update Claude Desktop**: Ensure you're running the latest version — older versions may have OAuth compatibility issues

### macOS
1. **Check default browser**: System Settings → Desktop & Dock → Default web browser
2. **Try opening the auth URL manually**: Visit `https://mcp.osaas.io/auth` in your browser
3. **Check if browser handles https:// links**: Open Terminal and run `open https://mcp.osaas.io/auth`
4. **Restart Claude Desktop**: Quit from the menu bar and reopen

### Manual Auth Fallback
If the automatic OAuth flow doesn't work, you can authenticate manually:
1. Open `https://mcp.osaas.io/auth` directly in your browser
2. Complete the sign-in process
3. After successful authentication, return to Claude Desktop
4. The MCP connection should now be established

## Connected But No Tools Appear

If Claude Desktop shows the MCP server as connected but no tools are available:
1. **Verify the MCP URL**: Use `https://mcp.osaas.io/mcp` (not `/sse` or other paths)
2. **Re-open Claude Desktop**: Close and reopen Claude Desktop after connecting
3. **Check your plan**: Some tools require a paid plan. Use the chat to ask about your current plan

## Authentication Expired

MCP authentication tokens expire periodically. If tools stop working:
1. Remove the MCP server from Claude Desktop settings
2. Re-add it with the URL `https://mcp.osaas.io/mcp`
3. Complete the OAuth flow again

## Using OSC MCP Tools in Spawned Subagents (Claude Code)

When you use the OSC MCP tools inside a Claude Code session that spawns subagents (via the `Agent` tool), those subagents do **not** inherit the parent session's MCP connection. Each spawned agent runs as an independent Claude API call with no MCP servers configured by default.

### Giving a subagent OSC MCP access

Use the `get-mcp-config` MCP tool in your parent session to retrieve a ready-to-paste `.claude/settings.json` block containing your current authentication token and the correct MCP endpoint:

```
Ask your AI assistant: "Use get-mcp-config to get the settings block for subagents"
```

The tool returns a JSON snippet like:

```json
{
  "mcpServers": {
    "osc": {
      "type": "http",
      "url": "https://mcp.osaas.io/mcp",
      "headers": {
        "Authorization": "Bearer <your-token>"
      }
    }
  }
}
```

You can then give the subagent OSC access in one of two ways:

1. **Write the file before spawning**: Save the JSON to `.claude/settings.json` in the subagent's working directory, then spawn the subagent.
2. **Include in the agent prompt**: Paste the JSON into the agent prompt and instruct the subagent to write it to `.claude/settings.json` as its first step.

> The `Authorization` header contains your personal access token. Treat the resulting `.claude/settings.json` file as a secret — do not commit it to version control.

### Scoped tool sets for subagents

By default `get-mcp-config` returns the full OSC tool surface. For subagents that only need a subset of tools — reducing context size and cost — you can request a scoped URL with the optional `surface` argument:

| Surface | URL suffix | Use case |
|---|---|---|
| *(none)* | `/mcp` | Operator toolset (default; explicit `?mode=` params override this) |
| `all` | `/mcp/all` | Full tool set (~180+ tools) |
| `operator` | `/mcp/operator` | Service and instance management |
| `compact` | `/mcp/compact` | Smaller tool set, lower context cost |
| `read-only` | `/mcp/read-only` | Read-only queries, no writes |

Example:

```
get-mcp-config
  surface: "operator"
```

This returns the same JSON structure as above but with the URL set to `https://mcp.osaas.io/mcp/operator`. Use the resulting snippet the same way — write it to `.claude/settings.json` before spawning the subagent.

## Calling the OSC Chat API Directly (Developers)

If you are calling the OSC chat API directly (rather than via the Claude Desktop / Cursor MCP connector), you can enable MCP tools in the session with two requirements:

1. **Omit `?disableMcp=true`** from your request URL. Requests to the chat endpoint that include this query parameter run without any MCP tools.
2. **Include a valid `x-pat-jwt` header** containing your personal access token. The session needs a valid identity to authorize tool calls against your account.

Example request with MCP tools enabled:

```
POST https://app.osaas.io/api/chat
x-pat-jwt: <your-personal-access-token>
Content-Type: application/json

{ "message": "List all my running service instances" }
```

Without the `x-pat-jwt` header the API falls back to a read-only mode with no account-specific tool access. If you only need general platform information (documentation, concepts, how-to guidance) and do not need live account data, you can call the endpoint without authentication — but you will get documentation-grounded answers rather than live platform state.

## Still Having Issues?

Join the community Slack at https://slack.osaas.io for help from the OSC team.
