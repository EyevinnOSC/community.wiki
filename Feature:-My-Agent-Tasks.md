# My Agent Tasks

My Agent Tasks is a feature in the OSC web console that lets you create and schedule automated AI agent tasks that run on your behalf. Instead of having your own machine running an AI agent on a schedule, OSC handles the execution for you in the cloud.

## What You Can Do

- Create tasks with a natural language prompt that the agent will execute
- Choose between two agent runtimes: Claude Code (Anthropic) or Codex (OpenAI)
- Schedule tasks to run automatically (every 15 minutes, hourly, daily, weekdays, weekly)
- Optionally point tasks at a Git repository so the agent has access to your code
- Trigger tasks manually at any time with "Run Now"
- Manage tasks via the web console or MCP tools

## Prerequisites

- An OSC account on a paid plan (Personal, Professional, or Business)
- An API key for your chosen runtime (Anthropic or OpenAI)

## Agent Runtimes

OSC supports two agent runtimes. You select the runtime when configuring credentials and creating tasks.

### Claude Runner (`birme-claude-runner`)

The original OSC agent runtime. Runs tasks using [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) from Anthropic.

**Supported credentials (choose one):**

| Credential type | Secret name | Description |
|---|---|---|
| Anthropic API Key | `anthropicapikey` | An `sk-ant-...` key from [console.anthropic.com](https://console.anthropic.com) |
| Claude OAuth Token | `claudeoauthtoken` | A token obtained via Claude's OAuth flow |

**Best suited for:** Tasks that benefit from Claude's reasoning, code generation, and OSC platform integration via MCP.

### Codex Runner (`birme-codex-runner`)

A newer runtime that runs tasks using [OpenAI Codex CLI](https://github.com/openai/codex).

**Supported credentials:**

| Credential type | Secret name | Description |
|---|---|---|
| OpenAI API Key | `openaikey` | An `sk-...` key from [platform.openai.com](https://platform.openai.com) |

**Best suited for:** Tasks where you prefer OpenAI models (such as `o3`, `gpt-4.1`), or workflows already built around the Codex CLI and `AGENTS.md` conventions.

### Runtime comparison

| Feature | Claude Runner | Codex Runner |
|---|---|---|
| AI provider | Anthropic | OpenAI |
| CLI | Claude Code | Codex CLI |
| Context file | `CLAUDE.md` | `AGENTS.md` |
| Default model | `claude-sonnet-4-5` | `codex-mini-latest` |
| Custom models | Yes (`Model` field) | Yes (`Model` field, e.g. `o3-mini`, `gpt-4.1`) |
| OSC MCP integration | Yes | Yes (via `OscAccessToken`) |
| Sandbox control | Via allowed/disallowed tools | Via `Sandbox` option |
| Credential types | Anthropic API key or Claude OAuth token | OpenAI API key only |

## Getting Started

### Step 1: Navigate to My Agent Tasks

Go to [My Agent Tasks](https://app.osaas.io/dashboard/agent-tasks) in the OSC web console.

The page includes an **AI prompt bar** at the top. You can type a natural language question or request (e.g. "Create a daily task that posts a Slack summary") and the inline AI assistant will help you manage your tasks without leaving the page. Suggested prompts based on your existing tasks are shown as clickable chips below the input.

### Step 2: Configure Credentials

The first time you open the page you are prompted to configure your agent credentials. The page shows an **onboarding hero** with starter template cards below the setup form, so you can pick a common task type before you even enter your credentials.

**For Claude Runner**, choose one of:

- **Anthropic API Key** — an `sk-ant-...` key from [console.anthropic.com](https://console.anthropic.com)
- **Claude OAuth Token** — a token obtained via Claude's OAuth flow

> **Personal use only:** Per [Anthropic's Consumer Terms](https://www.anthropic.com/legal/consumer-terms), Claude subscription (OAuth) tokens are for personal use only. For automated or business agent tasks, use an Anthropic API Key instead.

**For Codex Runner**, provide:

- **OpenAI API Key** — an `sk-...` key from [platform.openai.com](https://platform.openai.com)

Enter the credential and click **Save**. The credentials are stored securely and used to run your tasks.

When you paste a credential value into the field, the type is detected automatically from the key prefix (for example, `sk-ant-api03-...` is identified as an Anthropic API key and `sk-...` as an OpenAI API key). If the detected type matches the currently selected runtime, the credential type selector updates automatically. If the pasted value appears to belong to a different runtime, a warning is shown so you can confirm you have selected the correct one before saving.

Once credentials are configured, a status bar at the top of the page shows the credential type. From there you can:

- **Reconfigure** — click to expand the setup form inline and enter new credentials
- **Remove** — opens a confirmation modal to delete stored credentials

### Step 3: Create a Task

**Starter templates:** When you have no tasks yet, the page shows four built-in starter template cards. Click any card to open the Create Task modal with the prompt field pre-filled:

| Template | What it does |
|---|---|
| **Code review assistant** | Reviews open pull requests and flags issues with best practices, potential bugs, and security concerns |
| **Dependency updater** | Scans for outdated packages and opens update PRs after verifying tests pass |
| **Test writer** | Generates unit tests for recently changed code, covering happy path, edge cases, and error conditions |
| **Documentation generator** | Keeps README and API docs up to date with the current implementation |

You can edit the pre-filled prompt before saving. Starter templates appear until you have created at least one task.

Click **Create Task** and fill in:

| Field | Description |
|---|---|
| **Name** | Short identifier for the task |
| **Description** | What the task does (optional, for your reference) |
| **Prompt** | The instruction the agent will execute |
| **Agent Type** | Runtime to use: `birme-claude-runner` (default) or `birme-codex-runner` |
| **Source URL** | Git repository URL to give the agent code context (optional) |
| **Git Token** | Personal access token for private repositories (optional, write-only). Mutually exclusive with Git Credential. |
| **Git Credential** | Name of a saved workspace git credential (e.g. `my-github-token`). The token is resolved from secure storage — the raw value never appears in MCP arguments. Mutually exclusive with Git Token. See [My Apps: Git Credentials](Feature:-My-Apps-Git-Credentials). |
| **OSC Access Token** | OSC API token for tasks that call OSC services via MCP. Choose from three modes: **Managed** (default) — OSC mints and stores a scoped token on your behalf; **Paste** — enter a token manually; **Reference** — select from your workspace secrets or runner service secrets. Managed is recommended for most users. |
| **Notification Email** | Email address to notify when the task completes or fails (optional) |
| **Schedule** | When to run the task (choose a preset or enter a cron expression) |

**OSC Access Token — Reference mode:**

When you select **Reference**, the selector shows two groups of secrets:

| Label | Source | When to use |
|---|---|---|
| `[Workspace]` | Workspace secrets stored in your OSC account (user.* keys) | Share an existing OSC token or API key across multiple tasks without re-entering it |
| `[Runner]` | Secrets stored directly in the agent runner service | Secrets created specifically for the runner (e.g. via `create-service-secret`) |

When you select a workspace secret, OSC copies its value into the runner's secure secret store and generates a `{{secrets.NAME}}` reference. The raw credential value is never exposed in the task definition or MCP arguments.

**Advanced Settings** (click "Advanced Settings" to expand):

| Field | Description |
|---|---|
| **Model** | Model to use (e.g. `claude-sonnet-4-5-20250514` for Claude Runner, `o3-mini` or `gpt-4.1` for Codex Runner) |
| **Max Turns** | Maximum agent turns per run (default: `25`, Claude Runner only) |
| **Allowed Tools** | Comma-separated tool allowlist (e.g., `Read,Write,Edit`, Claude Runner only) |
| **Disallowed Tools** | Comma-separated tool blocklist (e.g., `Bash`, Claude Runner only) |
| **Sub Path** | Subdirectory within the source repository to use as the working directory |
| **Parameter Store** | Name of a Parameter Store service instance to inject env vars into the task. The field shows an autocomplete list of your existing Parameter Store instances. You can also type a name directly. (optional) |
| **Parameter store API key** | The `CONFIG_API_KEY` for an encrypted parameter store. Appears only when a Parameter Store is selected. This field is write-only — it is never pre-filled when editing an existing task. If the store was set up using the `setup-parameter-store` MCP tool, the key is retrieved automatically and this field can be left blank. Required if you set up the store manually or need to override the cached key. |

**Schedule type:**

Tasks have two scheduling modes, controlled by the **Schedule Type** field:

| Schedule Type | Behaviour |
|---|---|
| **Cron** (default) | Fired automatically by the scheduler according to the cron expression |
| **Manual** | Never auto-fired. Run it on demand using **Run Now** or the `run-agent-task` MCP tool |

Use the **Manual** type for tasks that should only run when explicitly triggered — for example, one-off data migrations, on-demand reports, or tasks that need human review before each run.

**Schedule presets (cron tasks):**

| Preset | UTC cron expression |
|---|---|
| Every 15 minutes | `*/15 * * * *` |
| Hourly | `0 * * * *` |
| Daily at 9am UTC | `0 9 * * *` |
| Weekdays at 9am UTC | `0 9 * * 1-5` |
| Weekly Mon at 9am UTC | `0 9 * * 1` |

Schedule times are stored in UTC but displayed in your local timezone. When you select a preset or enter a custom cron expression, the modal shows a live preview of the human-readable schedule and the next scheduled run time in your local timezone.

Click **Create** to save the task.

> **Scheduling note:** New cron tasks do not fire immediately on creation. The first execution occurs at the first scheduled cron slot that falls *after* the task was created. For example, a task created at 9:05 UTC with a daily `0 9 * * *` schedule will first run the following day at 9:00 UTC.

#### Overlapping runs

Each task has at most one active run at a time. Different tasks run independently of each other.

1. **Manual runs are rejected while a run is active.** If you click **Run Now**, call `run-agent-task`, or call the run endpoint while the task's previous run is still running, the request fails with HTTP 409 `Task is already running (job: <jobName>)`. The UI shows "This task is already running — check the logs for progress." No second run starts, nothing is queued, and the active run is not aborted.
2. **Scheduled runs are skipped, not queued.** If a cron slot comes due while the previous run is still running, that slot is skipped. A task becomes due when the next cron slot after the start time of its last run has passed, so if one or more slots pass during a long run, exactly one catch-up run starts after the active run finishes, not one per missed slot.
3. **Manual tasks never start on their own.** Tasks with schedule type Manual only run when you trigger them.
4. **A manual run counts as the last run.** The next scheduled run is the first cron slot after the manual run started.
5. **How the block is released.** The active run reaches a terminal state (Completed or Failed), or you cancel it with `stop-agent-task-run`.
6. **Choosing a schedule.** Because runs cannot overlap, pick a cron interval longer than the expected run duration, or accept that an overlapping slot is skipped and followed by a single catch-up run.

### Step 4: Run or Monitor Tasks

Tasks run automatically on their schedule. You can also:

- Click the **Refresh** button at the top of the tasks table to reload the task list and see the latest run statuses
- Click the **Run Now** button on any task to trigger it immediately
- Check the **Last Run** and **Next Run** timestamps in the task table
- Click the **Last Run** status chip to open the run history for that task
- Edit or delete a task from the actions column

**Credentials column:** The task table includes a **Credentials** column (visible on medium and wider screens) showing the health of each task's credentials at a glance:

| Credential | Statuses |
|---|---|
| OSC Access Token | **Active** (green) — token is valid; **Expired** (red) — token has expired, tasks will fail until rotated |
| Git Token | **OK** (green) — rotated within 90 days; **Rotate Soon** (yellow) — 90–179 days since last rotation; **Rotate Recommended** (red) — 180+ days since last rotation |

> The Git Token age estimate is based on time since last rotation and cannot verify the token's actual validity. On narrow screens (mobile), tasks with a credential issue show a small alert icon next to the task name instead of the full column.

**Token expiry warning banner:** A banner appears at the top of the Agent Tasks page when any task's OSC Access Token needs attention. The banner shows two separate rows depending on the state:

- **Red row (expired):** "OSC Access Token expired. The token used by [task name(s)] has expired — these tasks will fail until you rotate it." Click **Rotate token now** to go to your API settings.
- **Yellow row (expiring soon):** "OSC Access Token expiring soon. The token used by [task name(s)] expires within 14 days. Rotate it to keep your agent tasks running." Click **Rotate token** before it expires.

Both rows list up to 3 task names, with a count of additional affected tasks if there are more.

The home dashboard shows a warning indicator on the **Agent Tasks** stat tile when one or more tasks have a failed last run status. The badge displays the count of failing tasks and links directly to the Agent Tasks page so you can investigate quickly.

> **Auto-disable on repeated failures:** If a task fails 5 times in a row, OSC automatically disables it to prevent runaway costs. The task shows an **Auto-disabled** reason in the table. To resume it, edit the task and re-enable it (which also resets the failure counter).

### Step 5: View Run History and Logs

To see the execution history for a task, open the actions menu and click **View Runs**. Alternatively, click the **Last Run** status chip in the task table.

The run history modal shows each recorded execution with:

- **Status** (Completed, Failed, Running, or Cancelled)
- **Started At** timestamp in your local timezone
- A **View Logs** button for each run
- A **Cancel** button for runs that are currently Running — click Cancel to stop the agent mid-execution. A confirmation dialog appears before the run is cancelled.

OSC stores up to **50 run history entries** per task. Older entries are pruned automatically when the limit is reached.

Clicking **View Logs** opens the log viewer for that run. Logs are paginated and can be downloaded as a plain text file. Run logs are kept for 7 days after a run ends, including runs whose pod has been removed. After 7 days the log viewer tells you the logs are no longer available.

**Live mode:** When you open the log viewer for a run that is currently in progress, live mode is enabled automatically — the viewer fetches new log entries every 3 seconds and scrolls to the bottom as they arrive. A red pulsing **LIVE** indicator shows when live mode is active. Click **Stop live** to pause and browse earlier entries at your own pace. For completed or failed runs, live mode is off by default; click **Live** to re-enable it if logs are still streaming.

**Authentication failure callout:** If a run failed because the OSC Access Token could not authenticate (e.g. it expired or was rotated without updating the task), the log viewer shows a warning banner above the raw logs:

> OSC Access Token expired or invalid. This run failed because the OSC Access Token could not be authenticated. Rotate the token to fix future runs. [Manage tokens]

Click **Manage tokens** to go directly to your API settings page and rotate the token.

## Importing an App from GitHub

The **Import** button on the [My Apps](https://app.osaas.io/dashboard/my-apps) page lets you bring an existing GitHub repository into OSC as a managed My App. The import runs an AI agent that inspects the repository, creates a managed Gitea repository in your OSC workspace, pushes the code there, and then deploys the app.

### How to Import

1. Go to [My Apps](https://app.osaas.io/dashboard/my-apps).
2. Click **Import** in the top-right corner of the page.
   - If you have not yet configured agent credentials, clicking Import opens a setup modal so you can enter your Anthropic or OpenAI API key before proceeding. Once saved, the Import dialog opens automatically.
3. Enter the **GitHub Repository URL** (e.g. `https://github.com/owner/repo`).
4. Optionally provide a **GitHub Token** if the repository is private.
5. If you have credentials configured for both Claude and Codex, select the **Runner** to use.
6. Click **Import**. OSC creates an agent task and triggers it immediately.

After the import starts, a success banner with a "View progress" link appears. Click it to open the [My Agent Tasks](https://app.osaas.io/dashboard/agent-tasks) page where you can follow the run logs.

### What the Import Agent Does

1. Inspects the repository to determine the runtime (Node.js, Python, Go, or WASM).
2. Creates a managed Gitea repository in your OSC workspace.
3. Pushes the source code to that Gitea repository.
4. Deploys the app from the Gitea URL (not from GitHub directly) using `create-my-app`.
5. Reports the public URL and Gitea repository link when complete.

After a successful import, all future code changes and Agentic SDLC activity flow through your OSC-managed Gitea repository, not the original GitHub source.

## Using MCP Tools

If you have an AI agent connected to OSC via MCP, you can manage agent tasks using natural language.

### Setting up credentials

For Claude Runner:

```
Set up my agent credentials using my Anthropic API key sk-ant-...
```

For Codex Runner:

```
Set up my agent credentials using my OpenAI API key sk-... for the codex runner
```

The `setup-agent` MCP tool accepts an `agentType` parameter to target the correct runtime. When you specify an OpenAI key the tool sets `agentType` to `birme-codex-runner` automatically. When you specify an Anthropic key it uses `birme-claude-runner`.

### Creating tasks

Create a task that runs with the default Claude Runner:

```
Create a daily task called "sync-report" that runs every weekday at 9am.
The prompt should be: Review the GitHub issues in my repo and post a summary to Slack.
Use https://github.com/myorg/myrepo as the source URL.
```

Create a task that uses a saved git credential instead of a raw token:

```
Create a daily task called "pr-reviewer" that runs every weekday at 8am.
The prompt should be: Review open pull requests in the repo and add triage comments.
Use https://github.com/myorg/private-repo as the source URL.
Use my saved git credential "my-github-token".
```

The `gitCredential` parameter takes the friendly name from your saved credentials (see `list-git-credentials`). It is mutually exclusive with `gitToken` — use one or the other. Using a saved credential means the raw PAT never appears in MCP arguments or conversation history.

Create a task that runs with Codex Runner:

```
Create a weekly task called "code-review" that runs every Monday at 8am using the Codex runner.
The prompt should be: Review open pull requests in the repo and add triage comments.
Use https://github.com/myorg/myrepo as the source URL.
Set agentType to birme-codex-runner.
```

Create a manual (on-demand) task:

```
Create a manual task called "data-migration" that I can trigger myself.
The prompt should be: Run the database migration script in scripts/migrate.js.
Use https://github.com/myorg/myrepo as the source URL.
Set scheduleType to manual.
```

### OSC API access for tasks (oscAccessToken)

Each task can carry an `oscAccessToken` that lets the running agent call OSC APIs and MCP tools on your behalf — for example to create service instances, read or write parameter store secrets, or restart a My App.

- **"Managed (auto)"** means OSC mints and stores this token for you, with a 90-day lifetime. What it is depends on the token you create the task with:
  - **Fine-grained token:** the task gets its own fine-grained token, minted from your token and bounded by its policy. It is never a full workspace PAT. OSC renews it for you (see below).
  - **Classic personal access token (PAT) or a signed-in session:** the task keeps the non-expiring, full workspace PAT it has always had.
  - **A token you supply as `oscAccessToken`:** OSC stores it as given and you renew it yourself.
- **Omitting `oscAccessToken`** is also supported: the agent then starts with no OSC token and no MCP/OSC API access at all. Choose this for tasks that only need to work within their Git repository checkout (for example, reading and committing code) and never call an OSC or MCP tool.

### Creating and managing tasks with a fine-grained token

A fine-grained token can create and manage agent tasks when its policy allows it. Each route needs one action:

| Route | Action | Resource |
|---|---|---|
| Create a task, import a task | `myagents:update` | `myagents/*` |
| Save the agent setup (runner credential) | `myagents:update` | `myagents/setup` |
| Read the setup | `myagents:read` | `myagents/setup` |
| Delete the setup | `myagents:delete` | `myagents/setup` |
| List tasks | `myagents:read` | `myagents/*` |
| Read, list runs, read run logs | `myagents:read` | `myagents/<taskId>` |
| Update a task | `myagents:update` | `myagents/<taskId>` |
| Delete a task | `myagents:delete` | `myagents/<taskId>` |
| Run a task, cancel a run | `myagents:invoke` | `myagents/<taskId>` |
| Request a GitHub token for a task, renew the task token | `myagents:token` | `myagents/<taskId>` |

Creating a task without `oscAccessToken` also needs `tokens:create` on `tokens/new`, because OSC mints the task token from your token. The task token cannot be broader than your token: a request that exceeds your policy is refused with 403 `insufficient_scope`.

By default the task token uses the `agent-runner` template. To give a task a different policy, for example one that may update an app, send the optional `tokenPolicy` field when you create the task. It must be within your own policy.

### The task token and its renewal

- A platform-minted task token lives 90 days. OSC renews it in its last 14 days without anyone being signed in. This also applies to a manual task and a disabled task. Renewal continues until you delete the task, or the token is revoked or disabled.
- The renewed token has exactly the policy of the one it replaces. If the token has been revoked or disabled, OSC does not renew it.
- Platform-minted task tokens count toward the 100 tokens per workspace described in [Access Tokens](User-Guide:-Access-Tokens).
- Deleting a task deletes its token.
- `POST /myagents/tasks/{taskId}/renew-token` called with a fine-grained token on a task whose token you supplied yourself answers 403 `insufficient_scope`. The reason says to renew it with a classic personal access token (for example from the MCP tool `create-personal-access-token`) or a signed-in session.
- If creating a task times out, a token named `agent-task <taskId>` can remain in your token list without a task. You can delete it from the token list.

### What a fine-grained token cannot do

A few operations still need a classic PAT or an OAuth session, and answer 403 `insufficient_scope` to a fine-grained token:

- Stage and production provisioning and release for My Apps.
- Backup verification.

Scheduled My Jobs, backup schedules and the Agentic SDLC security audit and auto-deploy routes accept a fine-grained token. See [Scheduled work with a fine-grained token](User-Guide:-Access-Tokens#scheduled-work-with-a-fine-grained-token) for the grants each one needs and for what OSC stores.

### Agentic SDLC and task import with a fine-grained token

These two routes accept a fine-grained token when it holds the grants below:

| Route | Action | Resource | Also needs |
|---|---|---|---|
| `PATCH /myapps/{appId}/agentic-sdlc/security-audit` with `enabled: true` | `myapps:update` | `myapps/<appId>` | `tokens:create` on `tokens/new` |
| `PATCH /myapps/{appId}/agentic-sdlc/auto-deploy` with `enabled: true` | `myapps:update` | `myapps/<appId>` | `tokens:create` on `tokens/new` |

For the security audit and the auto-deploy task, OSC mints a task token from your token, bounded by your policy and limited to the one app. The audit task gets `myapps:read` and `myapps:update` on that app. The auto-deploy task also gets `myapps:restart`. A token without `tokens:create` gets 403 `insufficient_scope` that names the missing action, and nothing is created. A 403 `tenant_suspended`, a 409 or a 429 from the token service is passed through with its reason, and a token service that does not answer within 5 seconds gives 503 and stores nothing. OSC renews these task tokens the same way as the ones above.

`POST /myapps/{appId}/agentic-sdlc/enable` and `POST /myagents/tasks/import` answer as before for a fine-grained token, with the same status codes and body. They differ only in what is stored:

- **Your token holds `tokens:create`.** Each task gets its own platform-renewed task token.
- **Your token does not hold `tokens:create`, or the token service refuses.** The task stores your own fine-grained token. It expires when your token expires and nothing renews it.
- **A transient failure at enable** (a 409, a 429, a timeout or a 5xx from the token service): the task stores your token for now and OSC retries the mint on each scheduler tick while your token is still valid. A 403 is not retried, and neither is a token that has expired. The retry applies to enable only. A transient failure on `POST /myagents/tasks/import` leaves your own token on the imported task until it expires.
- **You send `oscAccessToken` in the request.** OSC stores it as given and mints nothing.

If the task is left with your own expiring token, give it a new one with `PATCH /myapps/{appId}/agentic-sdlc/settings` and a new `oscAccessToken`, or disable the Agentic SDLC and enable it again. Enabling a second time without disabling first answers 409.

For the Agentic SDLC triage, implementation and fix runs, a workspace whose agent setup was saved with a fine-grained token and that has no stored agent PAT runs them anyway. The run credential is the init task's token, or the `oscAccessToken` in the SDLC settings while it has not expired. If neither is usable the run is skipped and the log names `PATCH .../agentic-sdlc/settings`.

Stage and production provisioning and release still refuse a fine-grained token, as listed above. Use a classic personal access token or a signed-in session for them.

Creating a CDN site with a service-instance origin works with a fine-grained token since osaas-deploy-manager#2504 was fixed.

### Tokens in the console and over MCP

The MCP tool `create-personal-access-token` creates a classic named token of 1 to 90 days through `POST /api/user/tokens`. The Liivo console form at **Connections > Tokens > New** creates fine-grained tokens only. The MCP tool gate for the agent task tools (`create-agent-task`, `setup-agent`, `update-agent-task` and others) uses the same actions as the routes in the table above.

### Managing tasks

```
List my agent tasks and show me which ones ran today.
```

```
Run my "sync-report" task now.
```

```
Delete the agent task called "old-task".
```

```
Update the "sync-report" task to run every Monday at 9am instead of every weekday.
```

To inspect all settings of a specific task before editing it:

```
Get the full definition of task task-abc123.
```

The `get-agent-task` tool returns the complete task definition including prompt, schedule, model, allowed tools, and credential status. This is especially useful before calling `update-agent-task` so you can read, merge your changes, and write back safely.

### Cancelling a running task

To stop a task that is currently executing, call `stop-agent-task-run` with the task ID and run ID:

```
Cancel run run-abc456 of task task-123.
```

The tool only affects runs in the `Running` state. If the run has already completed, failed, or been cancelled, the tool returns a non-error `ALREADY_TERMINAL` status so you do not need to guard against race conditions. Use `get-agent-task-runs` first to confirm the run is still active.

You can also cancel a running task from the web console: open the run history modal for the task and click **Cancel** next to the active run.

### Triggering tasks from CI/CD pipelines

You can trigger a manual or on-demand task run directly from a CI/CD pipeline using a plain HTTP POST, without going through the MCP layer:

```bash
curl -X POST \
  https://deploy.svc.prod.osaas.io/myagents/tasks/{taskId}/run \
  -H "Authorization: Bearer {personal-access-token}"
```

Replace `{taskId}` with the task ID from `list-agent-tasks` and `{personal-access-token}` with a valid OSC personal access token. For GitHub Actions, store the token as a repository secret and reference it with `${{ secrets.OSC_PAT }}`.

### Viewing run history and logs

```
Show me the recent runs for my "sync-report" task.
```

```
Get the logs from the latest run of my "daily-report" task.
```

```
Show me the logs for run run-abc123 of task task-xyz.
```

The `get-agent-task-logs` tool automatically fetches the most recent run if you omit the `runId`. Logs are truncated to the last 200 lines for very long outputs, with a note indicating how many lines were omitted. Logs are kept for 7 days after a run ends; after that the tool returns a message saying the logs are no longer available.

### Available MCP tools

| Tool | Description |
|---|---|
| `setup-agent` | Store agent credentials; accepts `agentType` (`birme-claude-runner` or `birme-codex-runner`) |
| `create-agent-task` | Create a scheduled agent task; accepts `agentType` to select the runtime, `scheduleType` (`cron` or `manual`), optional `notificationEmail`, and `gitCredential` (name of a saved credential, mutually exclusive with `gitToken`). If `gitCredential` is provided, OSC validates the credential exists before creating the task and returns an error listing the available names if not. |
| `list-agent-tasks` | List all tasks with schedule and last/next run timestamps |
| `get-agent-task` | Return the full definition of a single task by ID. Use this before `update-agent-task` to read current settings, merge changes, and write back — enables a safe read-modify-write flow. |
| `run-agent-task` | Manually trigger an immediate task run |
| `stop-agent-task-run` | Cancel a currently-running agent task run; only affects runs in `Running` state. Returns a non-error result for already-terminal runs so callers do not retry. |
| `update-agent-task` | Update fields of an existing task (prompt, schedule, agentType, scheduleType, notificationEmail, `gitCredential`, etc.). If `gitCredential` is provided, OSC validates the credential exists before applying the update. |
| `delete-agent-task` | Permanently remove a task |
| `get-agent-task-runs` | List all recorded runs for a task with status and start time |
| `get-agent-task-logs` | Retrieve log output for a specific run (or the most recent run if `runId` is omitted) |

## Example: Verifying a Deployed Change with Browserhand

A common use for an agent task is having the agent actually load a web page and check that a change is live, rather than trusting that a deploy succeeded. [Browserhand](Service:-Browserhand) gives the agent a real browser session it can navigate and read, which makes it well suited to this from inside a task.

### Authentication: always use `call-service-endpoint`

Every Browserhand instance sits behind the standard OSC ingress, and that ingress returns a bare HTTP 401 (nginx's default error page, with no `WWW-Authenticate` header) for any direct call, with or without an auth header. This includes `Authorization: Bearer <PAT>`, `x-pat-jwt`, `x-jwt`, and `osc-access-token`; none of these authenticate a plain HTTP client against a Browserhand instance directly.

The only mechanism that works is the MCP tool `call-service-endpoint`. It authenticates server-side on OSC's infrastructure, so the calling agent never needs a token of its own:

```
call-service-endpoint(serviceId="birme-browserhand", instanceName="myinstance", endpoint="/v1/sessions", method="POST", body="{}")
→ 201 Created
```

If a task's prompt tries `curl` or `fetch` directly against the instance URL, it will get a 401 with no explanation. Instruct the agent to call the Browserhand API via `call-service-endpoint` instead of calling the instance URL directly.

### Run the task in Managed mode

To get access to `call-service-endpoint`, the task's **OSC Access Token** field must be left on **Managed** (the default, described in the field table under [Step 3](#step-3-create-a-task) above). Managed mode connects the task to `mcp.osaas.io` and exposes 140+ platform tools prefixed `mcp__OSC__`, including `call-service-endpoint`.

Reaching Browserhand requires no credential at all in Managed mode, which is different from the Parameter Store integration described under [Advanced Settings](#step-3-create-a-task) above; that mechanism exists for tasks that need an actual application secret injected as an environment variable.

### Creating the Browserhand instance

Create the instance first, the same as for any other service (see [Browserhand: Step 1](Service:-Browserhand#step-1-create-a-browserhand-instance)). Always pass explicit, non-empty values for both `MaxConcurrentSessions` and `SessionTimeoutMs`; there is a known issue ([birme/browserhand#1](https://github.com/birme/browserhand/issues/1)) where an empty string from the orchestrator bypasses the service's default, leaving the instance misconfigured if either field is omitted. For example, via MCP:

```
create-service-instance(serviceId="birme-browserhand", config={"name":"myinstance","MaxConcurrentSessions":"5","SessionTimeoutMs":"30000"})
```

### Verified call sequence

Once the instance is running, the agent drives a session entirely through `call-service-endpoint`:

| Step | Call | Result |
|---|---|---|
| Create a session | `POST /v1/sessions` with body `{}` | `201`, returns `{"sessionId": "...", "status": "open", ...}` |
| Navigate | `POST /v1/sessions/{id}/navigate` with body `{"url": "..."}` | `200` |
| Read content | `GET /v1/sessions/{id}/content` | `200`, returns `{"title": "...", "text": "...", "truncated": false}` |
| Close the session | `DELETE /v1/sessions/{id}` | `200`, `{"closed": true}` |

Reading `/v1/sessions/{id}/content` and checking the returned `text` field for the string you expect is the core of this verification pattern. Browserhand also exposes snapshot, click, type, and other action endpoints for more interactive checks (for example, filling in a form and confirming the result). Have the agent call `get-service-endpoints` for the full, current list rather than hardcoding every path.

### Worked example

A task with a prompt like the one below, run once in Managed mode, verifies that a wiki page is live and contains expected text:

```
Create a Browserhand session, navigate to https://docs.osaas.io/osaas.wiki/Home.html,
read the page content, and confirm the text "Eyevinn Open Source Cloud" is present.
Report whether the check passed, then close the session.
```

> **Note:** Some static sites require the full file path rather than a clean URL. `docs.osaas.io/osaas.wiki/Home.html` loads correctly, while the bare path `docs.osaas.io/osaas.wiki/Home` returns a 403 (S3-style `AccessDenied`) on this particular site. This is specific to how that site is hosted as a static export, not a Browserhand limitation; if a navigate call 403s unexpectedly, try the target page's full file path.

For a one-off check like this, create the task with `scheduleType` set to `manual` and trigger it with `run-agent-task` whenever you need it.

## Prompt Tips

Write prompts as clear task descriptions. The agent runs non-interactively, so treat the prompt as a complete, self-contained instruction.

**Claude Runner prompts:**

- "Review open GitHub issues labeled 'bug' in myorg/myrepo and add a comment with a suggested fix approach."
- "Check the health of my OSC services and send a Slack message to #ops if any are unhealthy."
- "Fetch yesterday's analytics data from my Plausible instance and append a row to the Google Sheet at ..."
- "Generate a daily standup summary from my Jira board and post it to #team-standup."

**Codex Runner prompts** (works best with an `AGENTS.md` in the repository):

- "Run the daily report task described in AGENTS.md."
- "Review the code in src/ for potential bugs and write a summary to review.md."
- "Run the test suite and report any failures with suggested fixes."

For tasks that interact with code, set **Source URL** to the relevant repository so the agent can read and modify files in context.

## Context Files

Each runtime uses a different conventions file to understand the project:

- **Claude Runner** reads `CLAUDE.md` at the repository root (or in parent directories).
- **Codex Runner** reads `AGENTS.md` at the repository root.

If you switch a repository between runtimes, add the corresponding context file so the agent has the project background it needs.

## Resources

- [GitHub Connection](Feature:-GitHub-Connection): give a task short-lived, repository-scoped GitHub access instead of a personal access token
- [My Agent Tasks dashboard](https://app.osaas.io/dashboard/agent-tasks)
- [Codex Runner service page](Service:-Codex-Runner)
- [Connect AI Agents with OSC](User-Guide:-Enable-OSC-with-AI-agents)
- [User Guide: Credentials and Secrets](./User-Guide:-Credentials-and-Secrets) — when to use Anthropic API key vs Claude OAuth token vs OpenAI API key
