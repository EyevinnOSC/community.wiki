# AI-Assisted App Management

The My Apps section includes a built-in AI assistant that lets you deploy, configure, and troubleshoot applications using natural language. Instead of navigating menus and filling out forms, you describe what you want and the assistant handles the steps.

## What It Is

The AI assistant in My Apps is powered by the OSC MCP integration and understands the full lifecycle of a custom application — from initial deployment through configuration, monitoring, and debugging. It has access to your apps, parameter stores, databases, domains, and logs.

You interact with it through a prompt bar at the top of the [My Apps](https://app.osaas.io/dashboard/my-apps) page. Suggestion chips appear below the prompt bar with common actions you can take in one click. When one of your apps has a problem, a health banner appears at the top of the page to alert you and offer diagnostic options.

If your account has conversation saving enabled, a history icon appears in the top-right corner of the chat card. Click it to open the conversation history panel, which lists all your past conversations with a short preview and timestamp. Selecting a past conversation shows it in read-only mode so you can review what was done. To start a new conversation from inside the history view, click "New conversation".

## What the AI Can Do

### Deploy Apps

Deploy an application directly from a git repository:

```
Deploy my app from https://github.com/youruser/yourrepo
```

The assistant will ask for the app name and runtime type (Node.js, Python, Go, .NET, or WebAssembly) if you have not specified them. After the app is created, the assistant automatically waits for it to become ready and returns the live URL once it is serving traffic — you do not need to poll manually. If the repository is private, it will ask for an access token. It will also warn you about common issues before deploying:

- If your app reads `PORT`, it must use `8080` — the assistant will remind you of this if it detects a Node.js app
- If your Next.js app uses `NEXT_PUBLIC_*` variables, those must be committed to the repo in `.env.production` rather than supplied via the parameter store, because they are baked in at build time

### Set Up Configuration

Create a parameter store and bind it to your app in a single request:

```
Set up a parameter store for myapp with DATABASE_URL and SMTP_HOST
```

The assistant will provision a Valkey instance, create an App Config Service, add the keys you specified, and bind the parameter store to your app. You can also change or remove a parameter store binding on an existing app:

```
Bind the parameter store called myconfig to my app called myapp
```

```
Remove the parameter store binding from myapp
```

See [Parameter Store](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Parameter-Store.html) for more on managing configuration values.

### Diagnose Failing Apps

When an app shows a "Build failed" status, ask the assistant to investigate:

```
Diagnose why myapp is failing
```

The assistant will fetch recent logs and probe the app's `/healthz` endpoint to check dependency health. If `/healthz` returns a non-200 status, the diagnostic output includes a "Dependency Health" section that pinpoints which backing service (database, cache, external API) is failing — useful when the app process is running but unable to connect to its dependencies. Common causes identified include missing dependencies, build errors, wrong `PORT` value, and failing downstream services. After diagnosis, the assistant suggests a fix. You can also ask it to filter logs directly:

```
Show me the last 50 lines of logs for myapp
```

```
Show me errors in the logs for myapp since 2026-03-01T00:00:00Z
```

### Manage Custom Domains

Map a custom or platform-managed domain to an app:

```
Set up a custom domain api.example.com for myapp
```

```
Give myapp a managed subdomain
```

For custom domains, the assistant will walk you through the required DNS configuration. See [Custom Domains](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Custom-Domains.html) for the full guide.

### Create and Connect Databases

Create a database and wire it to your app in a single conversation:

```
Create a PostgreSQL database for myapp and add the connection URL to its config
```

The assistant will create the database instance, retrieve the connection URL, and either create or update a parameter store with the `DATABASE_URL` value, then bind it to your app.

### Set Up Analytics

Add web analytics to a My App with a single request:

```
Set up analytics for my app called myapp
```

The assistant will provision a PostgreSQL database, create a Umami analytics instance, change the default admin credentials, and bind the analytics instance to your app. It reports progress at each step (setting up the database, waiting for it to start, creating the Umami instance, waiting for Umami to start, securing the admin account), so you can see where things stand rather than watching a single long wait. If a step takes longer than expected, the assistant shows a specific message describing the current state and what to do next. The tracking script is returned at the end — add it to the `<head>` of your HTML.

You can also bind analytics when creating an app:

```
Deploy my app from https://github.com/youruser/myrepo as a Node.js app called myapp and set up analytics for it
```

To bind or unbind analytics on an existing app:

```
Bind analytics called myanalytics to my app called myapp
```

When you bind analytics to an existing app, the assistant calls `update-my-app-analytics`, which also registers your app's URL as a website in Umami automatically. The tracking script is returned in the response — add it to the `<head>` of your HTML to start collecting data immediately.

```
Remove analytics from my app called myapp
```

To retrieve your Umami dashboard credentials at any time:

```
Show me the analytics credentials for my app called myapp
```

The assistant uses the `setup-analytics`, `update-my-app-analytics`, and `get-analytics-credentials` MCP tools. You can also view credentials directly in the web console by clicking the analytics icon on your app row in [My Apps](https://app.osaas.io/dashboard/my-apps).

### Back Up and Restore Databases

Trigger a manual backup or restore a database instance from a previous snapshot:

```
Back up my PostgreSQL database called mydb
```

```
List backups for my CouchDB instance called nosql
```

```
Restore my database called mydb from the most recent backup
```

The assistant uses the `create-backup`, `list-backups`, and `restore-backup` MCP tools. Backups require a paid plan. See [Database Backups](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Database-Backups.html) for the full guide.

### Update a GitHub Token

If your app was built from a private repository and the access token has expired, builds fail with a "Source repository is not reachable (404)" error. Ask the assistant to update the token:

```
Update the GitHub token for my app called myapp
```

The assistant will preserve all existing settings and recreate the app with the new token. The app will be briefly offline during the update.

### Roll Back to a Previous Version

If a release causes problems, revert production to a previous version without touching any other state:

```
Roll back myapp to the previous version
```

```
Roll back myapp to v1.1.0
```

You can also inspect which versions have been released and which is currently live:

```
List available versions for my app myapp
```

The assistant uses the `rollback-myapp-prod` and `get-myapp-versions` MCP tools. These tools require the [stage/prod pipeline](User-Guide:-Agentic-SDLC#stageprod-pipeline) to be active for the app. See [Rollback and Versions](User-Guide:-Rollback-and-Versions) for the full guide.

### Restart and Rebuild

Restart your app to pick up new commits, or rebuild to clear caches:

```
Restart myapp
```

```
Rebuild myapp
```

The assistant performs the restart and then checks whether the app has been restarted multiple times recently. If it detects three or more restarts within the past hour, it appends a crash loop warning and recommends running a diagnostic before trying again:

```
Diagnose why myapp keeps crashing
```

See [Managing Custom Apps](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Managing-Custom-Apps.html) for when to use restart versus rebuild.

### Repoint to a Different Branch or Tag

Switch a running app to a different git branch, tag, or commit SHA without deleting and recreating it:

```
Repoint myapp to the feature/new-api branch
```

```
Pin myapp to the v2.0.1 release tag
```

```
Unpin myapp from its current branch and track HEAD again
```

The assistant updates the source reference and triggers a rolling restart automatically. The app stays running throughout — there is no downtime from deleting and recreating it. If a build is already in progress when you ask, the assistant will tell you to wait for it to finish first.

The assistant uses the `update-my-app-source-ref` MCP tool. Pass a branch name, tag, or commit SHA to pin the app to a specific revision, or `null` to unpin and track HEAD. After the update, you can confirm the restart completed by asking the assistant to check whether the app is ready.

## Example Conversations

### Deploying a new app with a database

```
Deploy my app from https://github.com/youruser/myapi as a Node.js app called myapi,
then create a PostgreSQL database and add the connection URL to its config
```

The assistant will:
1. Deploy the app from the git repository
2. Create a PostgreSQL service instance
3. Retrieve the connection URL
4. Create a parameter store with `DATABASE_URL`
5. Bind the parameter store to the app and restart it

### Diagnosing a build failure

```
My app called frontend is showing "Build failed". What went wrong?
```

The assistant will fetch the build logs, explain the error, and suggest what to fix. Common causes it can identify include missing `package.json` scripts, incorrect `PORT` usage, failed `npm install` steps, and syntax errors.

### Switching to a new parameter store

```
I created a new parameter store called prodconfig.
Switch myapp to use that one instead of devconfig.
```

The assistant will update the parameter store binding on `myapp` and trigger a rolling restart so the new configuration takes effect without downtime.

## Tips for Effective Prompts

**Be specific about app names.** The assistant manages all apps in your team, so saying "my app" without a name may lead to a clarifying question. Use the exact name you gave the app when deploying it.

**Mention the runtime if it is not obvious.** If you say "deploy from https://github.com/youruser/myrepo", the assistant will ask whether it is Node.js, Python, Go, .NET, or WebAssembly. Include it upfront to skip that step: "deploy as a Node.js app".

**Ask the assistant to confirm before destructive actions.** For operations like rebuild or deleting a parameter store binding, you can ask it to describe what it is about to do before proceeding: "Tell me what steps you will take before doing anything."

**Chain related tasks together.** The assistant handles multi-step workflows in a single request. You do not need to issue separate commands for "create database", "get connection URL", and "add to config" — describe the outcome you want and it will work through the steps.

**Use the health banner.** When an app has a problem, the health banner at the top of My Apps provides a one-click path to start a diagnostic conversation with the context of your specific app already loaded.

## Manage Workspace Members

You can list, invite, and remove workspace members using natural language with the AI assistant:

```
Who are the members of my workspace?
```

```
Invite alice@example.com to my workspace
```

```
Remove bob@example.com from my workspace
```

```
Make alice@example.com an admin
```

The AI uses the `list-workspace-members`, `invite-member`, `remove-member`, and `update-member-role` MCP tools. Inviting a member requires the invitee to have an existing OSC account — the platform will return an error if the email is not associated with an account. Admin or owner role is required to invite or remove members.

Available roles are `viewer`, `member`, `admin`, and `owner`. Role changes take effect immediately.

## Agentic SDLC

You can attach a persistent AI agent to any My App that has a git source URL. The agent bootstraps a `CLAUDE.md` context file in your repository and then runs on a regular schedule to perform autonomous software development lifecycle tasks.

```
Enable Agentic SDLC for my app called myapp
```

See [Agentic SDLC](User-Guide:-Agentic-SDLC) for the full guide, including how to enable from the My Apps UI and how to monitor bootstrap and scheduled runs.

## Related Resources

- [Deploy or Publish Your Application](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Deploy-or-Publish-Your-Application.html) — How to deploy apps on OSC
- [Managing Custom Apps](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Managing-Custom-Apps.html) — Restart, rebuild, HA mode, and custom domains
- [Agentic SDLC](User-Guide:-Agentic-SDLC) — AI-powered autonomous development lifecycle for My Apps
- [Rollback and Versions](User-Guide:-Rollback-and-Versions) — Roll back production to a previous version using rollback-myapp-prod and get-myapp-versions
- [AI Builder Safety Net Walkthrough](User-Guide:-AI-Builder-Safety-Net-Walkthrough) — End-to-end guide from deploy through HA, SDLC, and rollback
- [Database Backups](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Database-Backups.html) — Managing database backups and restores
- [Parameter Store](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Parameter-Store.html) — Managing application configuration
- [Custom Domains](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Custom-Domains.html) — Setting up domain names for your apps
- [Enable OSC with AI Agents](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Enable-OSC-with-AI-agents.html) — Connect Claude Desktop, Claude Code, VS Code, or Cursor to OSC
