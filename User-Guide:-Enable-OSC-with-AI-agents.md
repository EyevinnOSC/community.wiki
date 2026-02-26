# Connect AI Agents with OSC

The integration of Model Context Protocol (MCP) into Eyevinn Open Source Cloud (OSC) now enables anyone – regardless of technical expertise – to deploy and manage sophisticated web services simply by [describing their needs in plain language](https://web.player.eyevinn.technology/?manifest=https%3A%2F%2Feyevinn.ce.prod.osaas.io%2Fchannels%2Foscmcpdemos%2Fmaster.m3u8).

In this guide we describe how you enable this in your favorite AI agent.

## For Claude Desktop Users

Configure and extend your Claude for Desktop so that it can get access to all the tools provided by Open Source Cloud. Don't worry it will ask for your permissions before executing any actions.

### Step 1: Download Claude for Desktop

Start by downloading [Claude for Desktop](https://claude.ai/download), choosing either macOS or Windows.

Follow the installation instructions.

If you already have Claude for Desktop, make sure it's on the latest version by clicking on the Claude menu on your computer and selecting "Check for Updates…"

### Step 2: Connect Claude with OSC

Open up the Claude menu on your computer and select "Settings...".

<img width="979" height="785" alt="Skärmavbild 2025-09-15 kl  14 27 27" src="https://github.com/user-attachments/assets/86cbe8db-b4d5-49e7-92d1-be191eeb0f40" />

Select the menu alternative on the left labelled "Connectors".

In the bottom of the list you find a button "Add custom connector"

<img width="811" height="184" alt="Skärmavbild 2025-09-15 kl  14 28 23" src="https://github.com/user-attachments/assets/c06eba55-ab56-4958-b6f7-80acb32d4d21" />

Click on it and give the connector a name, for example "OSC" and enter the URL `https://mcp.osaas.io/mcp`.

<img width="532" height="457" alt="Skärmavbild 2025-09-15 kl  14 28 53" src="https://github.com/user-attachments/assets/dbf9b1b5-a010-4d5f-83a1-2cb4e687ec46" />

Then press Add.

Go to the connector and press the button "Connect". You are now prompted to authenticate with Open Source Cloud and allow access for Claude to access your OSC account on your behalf. Press the button "Allow" to allow this.

### Step 3: Try it out!

You can now talk to Claude to help you perform various tasks and it will complete the tasks using all the open source tools that Eyevinn Open Source Cloud are making available.

Here are some things you might try to ask Claude:

- Can you help me setup a stream for live streaming?
- Can you create English subtitles in VTT format for my video file?
- Can you take my video file and turn it into a black and white movie?
- Can you create a team mailbox for me? (Professional/Business plans only)
- Can you check the status of my team email?
- What is the status of my eyevinn-test-adserver instance?
- Restart my eyevinn-subtitle-generator instance called mysubs
- Create a service token for eyevinn-test-adserver so I can call its API
- Create a delegate token for my service instance so I can share temporary access with a colleague

As needed, Claude will call the relevant tools and seek your approval before taking an action.

## For Claude Code Users

In your terminal run the following command.

```
% Claude mcp add --transport http osc https://mcp.osaas.io/mcp
Added HTTP MCP server osc with URL: https://mcp.osaas.io/mcp to local config
```

Then start Claude Code

```
% claude
╭───────────────────────────────────────────────────╮
│ ✻ Welcome to Claude Code!                         │
│                                                   │
│   /help for help, /status for your current setup  │
│                                                   │
│   cwd: /Users/birme/Code/eyevinn/infra-osaas      │
╰───────────────────────────────────────────────────╯

 Tips for getting started:

  Run /init to create a CLAUDE.md file with instructions for Claude
  Use Claude to help with file analysis, editing, bash commands and git
  Be as specific as you would with another engineer for the best results
  ✔ Run /terminal-setup to set up terminal integration
```

Now connect with OSC by entering this command.

```
> /mcp osc
 ⎿  Authentication successful. Reconnected to osc.
```

### Build a Full-Stack App with Claude Code and OSC

Want to see a complete example? The [Build & Deploy a Full-Stack App with Claude Code](https://www.osaas.io/tutorials/claude-code-fullstack-deploy) tutorial walks through a 5-step workflow — from project setup to a live production deployment — using Claude Code with the OSC MCP integration.

### Troubleshooting

If no web browser opens up you can use your personal access token instead. Navigate to Settings/API in the Open Source Cloud web console, and add this to your Claude configuration file `~/.claude.json`. Replace `<personal-access-token>` below with the token you find on the settings page.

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

1. Navigate to [Settings/API](https://app.osaas.io/dashboard/settings/api) in the OSC web console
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
