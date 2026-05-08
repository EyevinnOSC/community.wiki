# Claude Desktop Quickstart for Non-Developers

This guide gets you up and running with Eyevinn Open Source Cloud (OSC) through Claude Desktop. No terminal, no code — just Claude and the OSC web console.

By the end you will be able to ask Claude to create and manage cloud services on your behalf, all from a conversation.

## What You Can Do

Once connected, you can ask Claude things like:

- "Create a Valkey cache for me"
- "List my services"
- "Deploy a PostgreSQL database"
- "What services do I have running?"
- "How many tokens do I have left?"

Claude uses the OSC MCP integration to carry out these requests on your behalf. It will always ask for your confirmation before taking an action.

## Prerequisites

- A free Eyevinn Open Source Cloud account (see Step 1)
- [Claude for Desktop](https://claude.ai/download) installed on your Mac or Windows computer

## Step 1: Sign Up for an OSC Account

Go to [app.osaas.io](https://app.osaas.io) and create a free account. No credit card is required to get started.

Once signed in, you will see the OSC dashboard where your services will appear.

## Step 2: Get Your API Token

Your API token lets Claude authenticate with OSC on your behalf.

1. In the OSC dashboard, click **Settings** in the left navigation menu
2. Select the **API** tab at the top of the settings page
3. Your personal access token is shown on this page. Click the copy icon to copy it.

Keep this token private. Anyone with it can access your OSC account. If you think it has been exposed, return to this page and click **Regenerate**.

## Step 3: Add OSC to Claude Desktop

Claude Desktop reads a configuration file to know which MCP servers to connect to. You will paste a short block of JSON into that file.

### Find the Configuration File

The file is in a different location depending on your operating system:

**On macOS:**

```
~/Library/Application Support/Claude/claude_desktop_config.json
```

Open Finder, press **Cmd + Shift + G**, and paste the path above.

**On Windows:**

```
%APPDATA%\Claude\claude_desktop_config.json
```

Open File Explorer, click the address bar, type `%APPDATA%\Claude`, and press Enter.

### Edit the Configuration File

Open `claude_desktop_config.json` in any text editor (Notepad on Windows, TextEdit on Mac). If the file does not exist yet, create it.

Paste the following into the file, replacing `YOUR_TOKEN_HERE` with the token you copied in Step 2:

```json
{
  "mcpServers": {
    "osc": {
      "command": "npx",
      "args": ["-y", "@osaas/mcp-server"],
      "env": {
        "OSC_ACCESS_TOKEN": "YOUR_TOKEN_HERE"
      }
    }
  }
}
```

If the file already has content (for example, other MCP servers), add the `"osc"` block inside the existing `"mcpServers"` section rather than replacing the whole file.

Save the file and close it.

### Restart Claude Desktop

Quit Claude Desktop completely and reopen it. On macOS, right-click the Claude icon in the Dock and choose **Quit**. On Windows, right-click the Claude icon in the system tray and choose **Exit**.

After restarting, the OSC tools will be available in your conversations.

## Step 4: Ask Claude to Create a Service

Start a new conversation in Claude Desktop and try asking:

> "Create a Valkey instance for me"

Claude will confirm the details with you and then create the instance. You can watch it appear in your [OSC dashboard](https://app.osaas.io).

Here are more things to try:

- "List all my running services"
- "Create a PostgreSQL database called mydb"
- "What is the status of my Valkey instance?"
- "How much does it cost to run a PostgreSQL instance?"
- "Show me all available database services"

Claude will ask for your approval before making any changes to your account.

## Step 5: Verify in the Dashboard

After Claude creates a service, go to [app.osaas.io](https://app.osaas.io) to see it. Your new service will appear in the dashboard with its status and connection details.

## Troubleshooting

If Claude says it does not have OSC tools available, or you see authentication errors:

- Double-check that you replaced `YOUR_TOKEN_HERE` with your actual token in the config file
- Make sure you fully quit and restarted Claude Desktop after editing the config file
- Verify the JSON in the config file is valid (every `{` has a matching `}`, every key and value is in quotes)

For more detailed troubleshooting steps, see the [MCP Connection Troubleshooting](MCP-Connection-Troubleshooting) guide.

You can also get help from the community at [slack.osaas.io](https://slack.osaas.io).
