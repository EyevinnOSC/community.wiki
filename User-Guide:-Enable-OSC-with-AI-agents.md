The integration of Model Context Protocol (MCP) into Eyevinn Open Source Cloud (OSC) now enables anyone – regardless of technical expertise – to deploy and manage sophisticated web services simply by [describing their needs in plain language](https://web.player.eyevinn.technology/?manifest=https%3A%2F%2Feyevinn.ce.prod.osaas.io%2Fchannels%2Foscmcpdemos%2Fmaster.m3u8).

In this guide we describe how you enable this in your favorite AI agent.

# For Claude Desktop Users

Configure and extend your Claude for Desktop so that it can get access to all the tools provided by Open Source Cloud. Don't worry it will ask for your permissions before executing any actions.

## Step 1: Download Claude for Desktop

Start by downloading [Claude for Desktop](https://claude.ai/download), choosing either macOS or Windows.

Follow the installation instructions.

If you already have Claude for Desktop, make sure it’s on the latest version by clicking on the Claude menu on your computer and selecting “Check for Updates…“

## Step 2: Connect Claude with OSC

Open up the Claude menu on your computer and select "Settings...".

<img width="979" height="785" alt="Skärmavbild 2025-09-15 kl  14 27 27" src="https://github.com/user-attachments/assets/86cbe8db-b4d5-49e7-92d1-be191eeb0f40" />

Select the menu alternative on the left labelled "Connectors".

In the bottom of the list you find a button "Add custom connector"

<img width="811" height="184" alt="Skärmavbild 2025-09-15 kl  14 28 23" src="https://github.com/user-attachments/assets/c06eba55-ab56-4958-b6f7-80acb32d4d21" />

Click on it and give the connector a name, for example "OSC" and enter the URL `https://ai.svc.prod.osaas.io/mcp`.

<img width="532" height="457" alt="Skärmavbild 2025-09-15 kl  14 28 53" src="https://github.com/user-attachments/assets/dbf9b1b5-a010-4d5f-83a1-2cb4e687ec46" />

Then press Add.

Go to the connector and press the button "Connect". You are now prompted to authenticate with Open Source Cloud and allow access for Claude to access your OSC account on your behalf. Press the button "Allow" to allow this.

## Step 3: Try it out!

You can now talk to Claude to help you perform various tasks and it will complete the tasks using all the open source tools that Eyevinn Open Source Cloud are making available. 

Here are some things you might try to ask Claude:

- Can you help me setup a stream for live streaming?
- Can you create English subtitles in VTT format for my video file?
- Can you take my video file and turn it into a black and white movie?

As needed, Claude will call the relevant tools and seek your approval before taking an action.

# For Claude Code Users

In your terminal run the following command.

```
% Claude mcp add --transport http osc https://ai.svc.prod.osaas.io/mcp
Added HTTP MCP server osc with URL: https://ai.svc.prod.osaas.io/mcp to local config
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
 ⎿  Authentication successful. Reconnected to osc.
```
