# Agentic SDLC

Agentic SDLC is a feature that attaches an AI agent to a [My Apps](https://app.osaas.io/dashboard/my-apps) custom application. Once enabled, the agent bootstraps a `CLAUDE.md` (or equivalent context file) in your repository and then runs on a regular schedule to perform autonomous software development lifecycle tasks — reviewing code, creating PRs, triaging issues, and keeping the project moving between human sessions.

## What It Does

When you enable Agentic SDLC for a My App, OSC:

1. Runs a **bootstrap task** that clones your repository, writes a context file (`CLAUDE.md`), and pushes it back to the repository via git.
2. Creates a **scheduled agent task** that runs the agent on a recurring basis (e.g. daily) with access to your source code and OSC services via MCP.

You can monitor both tasks from the [My Agent Tasks](https://app.osaas.io/dashboard/agent-tasks) page.

## Prerequisites

- An OSC account on a paid plan (Personal, Professional, or Business)
- A [My Apps](https://app.osaas.io/dashboard/my-apps) custom application with a **Source URL** pointing to a git repository
- A **git token** with write access to that repository (needed for the bootstrap commit and subsequent PR creation)
- Agent credentials configured in [My Agent Tasks](https://app.osaas.io/dashboard/agent-tasks) (an Anthropic API key or Claude OAuth token)

## Enable from My Apps

1. Go to [My Apps](https://app.osaas.io/dashboard/my-apps) and click on your application to open the detail panel.
2. Locate the **Agentic SDLC** column (or cell) in the app row. If agent credentials are not yet configured, the toggle switch appears **disabled** with a tooltip: "Configure agent credentials first". Click the disabled switch to open the enable dialog, which will guide you through setting up credentials as a first step.
3. Once credentials are configured, the toggle is enabled. Click it to open the **Enable Agentic SDLC** dialog.
4. A dialog appears asking for a **git token** with write access to your repository. Enter the token and click **Enable**.
5. The cell changes to **Setting up…** with a spinner while the bootstrap task runs. Once the bootstrap task completes successfully, the status changes to **Active**.

> If the bootstrap task fails, the cell shows a **Failed** chip. You can re-enable after fixing the underlying issue (typically a missing or invalid git token, or a git push failure).

## Enable via MCP

If you have an AI agent connected to OSC via MCP, you can enable Agentic SDLC with a natural language request:

```
Enable Agentic SDLC for my app called myapp
```

Or use the `enable-agentic-sdlc` tool directly:

```
Enable Agentic SDLC for app ID myapp-abc123 using source URL https://github.com/myorg/myapp
```

The agent accepts an optional `gitToken` when the repository is private or the app's stored credentials lack write access.

## Check Status

```
What is the Agentic SDLC status for my app called myapp?
```

The `get-agentic-sdlc-status` tool returns:

| Field | Description |
|---|---|
| `status` | `initializing`, `active`, `failed`, or `disabled` |
| `initTaskId` | ID of the bootstrap agent task |
| `scheduleTaskId` | ID of the recurring scheduled agent task |
| `enabledAt` | Timestamp when Agentic SDLC was enabled |
| Bootstrap run status | Status of the most recent bootstrap run |
| Last weekly run status | Status of the most recent scheduled run |

## Disable

To stop autonomous SDLC activity for an app, toggle the switch off in the My Apps detail panel, or use MCP:

```
Disable Agentic SDLC for my app called myapp
```

Disabling removes both the bootstrap task and the scheduled task. The `CLAUDE.md` (or `AGENTS.md`) that was written to your repository is not removed — it stays in the repo as a useful context file for future manual or automated agent sessions.

## Available MCP Tools

| Tool | Description |
|---|---|
| `enable-agentic-sdlc` | Enable autonomous SDLC for a My App; accepts `appId`, optional `sourceUrl`, `gitToken`, `agentType`, and `model` |
| `disable-agentic-sdlc` | Disable Agentic SDLC and remove the associated agent tasks |
| `get-agentic-sdlc-status` | Get current status, task IDs, and last-run results for a given app |

## Status Reference

| Status | Meaning |
|---|---|
| `initializing` | Bootstrap task is running; CLAUDE.md is being written and pushed |
| `active` | Bootstrap completed; scheduled agent runs are active |
| `failed` | Bootstrap task failed; check logs in My Agent Tasks |
| `disabled` | Agentic SDLC is not enabled for this app |

## Related Resources

- [My Agent Tasks](Feature:-My-Agent-Tasks) — Create and manage AI agent tasks
- [Managing Custom Apps](User-Guide:-Managing-Custom-Apps) — Restart, rebuild, HA, and domain settings
- [AI-Assisted App Management](User-Guide:-AI-Assisted-App-Management) — Full list of AI capabilities for My Apps
- [Deploy or Publish Your Application](User-Guide:-Deploy-or-Publish-Your-Application) — Getting started with My Apps
