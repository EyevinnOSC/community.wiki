# Recent Platform Changes

This page is a rolling changelog of user-visible OSC platform changes, organized by feature area and updated weekly. Entries are ISO-dated and link to the merged PR or release. For a date-ordered view of all deployed releases, see the [Platform Changelog](Platform-Changelog). For repo-level release notes, see the respective GitHub releases pages.

## My Apps

- 2026-11-10: GitHub connection: connect a GitHub account or organization through the OSC GitHub App and use it from My Apps, My Jobs and My Agent Tasks instead of a personal access token. See [GitHub Connection](Feature:-GitHub-Connection).
- 2026-10-02: `setup-git-repo` no longer prints the Gitea push token. Push instructions show a `<GITEA_PUSH_TOKEN>` placeholder and the token is delivered through a one-time download link (valid 60 minutes, up to 3 downloads). For repeat deploys, register a named credential once and use `gitCredential` in `create-my-app`; `commit-files-to-repo` works without local git. See [My Apps: Git Credentials](Feature:-My-Apps-Git-Credentials) and [osaas-ai#2221](https://github.com/Eyevinn/osaas-ai/pull/2221).
- 2026-08-04: Web Runner (`eyevinn-web-runner`) default Node.js version bumped from 22 to 24; apps can now select Node 18, 20, or 22 via `engines.node` in `package.json`, and opt in to pnpm or yarn via a Corepack `packageManager` field. Apps without either field are unaffected other than now running on Node 24. See [Eyevinn/web-runner#50](https://github.com/Eyevinn/web-runner/pull/50).
- 2026-07-25: MyJob manual trigger now updates `lastRunStatus` once the run completes, matching scheduled-run behavior. See [osaas-deploy-manager#1186](https://github.com/Eyevinn/osaas-deploy-manager/pull/1186).
- 2026-07-23: Edit job modal added — scheduled My Jobs can now be updated in place (cron schedule, source URL, worker command, parameter store binding) from the web console without deleting and recreating the job. See [osaas-app#4943](https://github.com/Eyevinn/osaas-app/pull/4943).
- 2026-07-22: Generate non-expiring scheduler PAT for MyJob runs — previously short-lived tokens caused auth expiry on long-running or delayed job executions. See [osaas-deploy-manager#1167](https://github.com/Eyevinn/osaas-deploy-manager/pull/1167).
- 2026-07-22: Store MyJobs credentials as K8s service secrets with Elastx fan-out — jobs running on Elastx now reliably receive their access token and config API key at trigger time. See [osaas-deploy-manager#1170](https://github.com/Eyevinn/osaas-deploy-manager/pull/1170).
- 2026-09-05: OAuth client registration now accepts custom URI schemes (e.g. `claude://callback`, `myapp://auth`) as valid redirect URIs per RFC 8252, enabling native desktop apps and headless MCP clients to register without requiring an HTTPS redirect endpoint. See [osaas-app#5582](https://github.com/Eyevinn/osaas-app/pull/5582).
- 2026-07-21: OAuth token endpoint now returns RFC 6749 JSON on all authorization code grant error paths — headless OAuth clients receive structured errors instead of HTML redirects. See [osaas-app#4937](https://github.com/Eyevinn/osaas-app/pull/4937).
- 2026-07-20: PAT expiry reminders now fan out to all sub-workspace admins, not just the primary account holder. See [osaas-app#4929](https://github.com/Eyevinn/osaas-app/pull/4929).
- 2026-07-16: Workspace secrets are now selectable as an OSC access token source when creating agent tasks. See [osaas-app#4902](https://github.com/Eyevinn/osaas-app/pull/4902).
- 2026-07-16: MyApp creation modal now detects crash-at-startup: shows "Startup failed" status and a log prompt when an app stays in a building state for more than 2 minutes. See [osaas-app#4855](https://github.com/Eyevinn/osaas-app/pull/4855).
- 2026-07-11: Add personal-use-only note for Claude OAuth token in agent task setup — warns users that subscription tokens are for personal use and recommends an API key for automated tasks. See [osaas-app#4858](https://github.com/Eyevinn/osaas-app/pull/4858).
- 2026-07-11: Jobs tab moved to second position in the My Apps navigation. See [osaas-app#4838](https://github.com/Eyevinn/osaas-app/pull/4838).
- 2026-07-10: Replace env vars field in Create Job modal with a parameter store selector — jobs now bind to a parameter store instance for configuration instead of inline key/value pairs. See [osaas-app#4840](https://github.com/Eyevinn/osaas-app/pull/4840).
- 2026-07-10: Add parameter store API key field to MyJobs create modal, allowing encrypted parameter stores to be bound to jobs. See [osaas-app#4856](https://github.com/Eyevinn/osaas-app/pull/4856).
- 2026-07-09: Agent task credential type is now auto-detected from the pasted value — no need to manually select the token type when adding an OSC access token. See [osaas-app#4839](https://github.com/Eyevinn/osaas-app/pull/4839).
- 2026-07-07: My Jobs API introduced — create, list, run, suspend, resume, and delete cron-scheduled background jobs running on ephemeral Python job runners. See [osaas-deploy-manager#1110](https://github.com/Eyevinn/osaas-deploy-manager/pull/1110).

## Databases (PostgreSQL, MongoDB, ClickHouse)

- 2026-07-08: Added `eyevinn-db-backuper` supported-services documentation and a modal in the catalog, clarifying which databases and storage backends are supported. See [osaas-catalog-manager#266](https://github.com/Eyevinn/osaas-catalog-manager/pull/266).
- 2026-07-07: Backup scheduler failures now emit Prometheus metrics and Slack failure alerts — admins are notified when a scheduled backup does not complete. See [osaas-deploy-manager#1094](https://github.com/Eyevinn/osaas-deploy-manager/pull/1094).
- 2026-07-08: Backup credential lookups for Elastx-hosted instances now route through the correct secondary orchestrator domain, fixing credential fetch failures on migrated databases. See [osaas-deploy-manager#1125](https://github.com/Eyevinn/osaas-deploy-manager/pull/1125).

## Parameter Stores (Valkey / app-config-svc)

- 2026-07-15: Parameter store creation now supports an `enableSecrets` flag — stores can be created with encryption enabled from the start rather than requiring a separate key-rotation step. See [osaas-deploy-manager#1145](https://github.com/Eyevinn/osaas-deploy-manager/pull/1145).
- 2026-07-13: Parameter store API key and access token for MyJobs are now stored as K8s service secrets, replacing inline environment variable injection for improved security. See [osaas-deploy-manager#1134](https://github.com/Eyevinn/osaas-deploy-manager/pull/1134).
- 2026-07-06: Corrected Valkey service description — data IS persisted via PVC; the previous description incorrectly implied data loss on restart. See [osaas-catalog-manager#261](https://github.com/Eyevinn/osaas-catalog-manager/pull/261).
- 2026-07-04: Valkey instances now provisioned with a password for the default user, improving out-of-the-box security for new parameter store deployments. See [osaas-deploy-manager#1092](https://github.com/Eyevinn/osaas-deploy-manager/pull/1092).

## Custom Domains

- 2026-07-05: Custom domains now support an optional `originPath` — requests to the domain root are forwarded to the instance at the specified sub-path, enabling path-prefix routing for services like MinIO. See [osaas-deploy-manager#1100](https://github.com/Eyevinn/osaas-deploy-manager/pull/1100).

## Deploy Pipeline

- 2026-07-25: Agentic SDLC auto-merge is now blocked when a CRITICAL security finding is open — blocked PRs receive an explanatory comment. See [osaas-deploy-manager#1176](https://github.com/Eyevinn/osaas-deploy-manager/pull/1176).
- 2026-07-16: Agentic SDLC bootstrap source ref is now pinned to a commit SHA so the configuration survives branch deletion. See [osaas-deploy-manager#1154](https://github.com/Eyevinn/osaas-deploy-manager/pull/1154).
- 2026-07-10: Fan out git credential updates to all associated app K8s secrets when a credential is rotated, so apps that share a credential stay in sync. See [osaas-deploy-manager#1133](https://github.com/Eyevinn/osaas-deploy-manager/pull/1133).
- 2026-07-10: Add retry-with-backoff to MyApp rebuild POST to prevent permanent deletion on transient orchestrator errors. See [osaas-deploy-manager#1129](https://github.com/Eyevinn/osaas-deploy-manager/pull/1129).
- 2026-07-05: Build status detection improved to prevent a false "ready" state when apps are still showing loading or building placeholder pages. See [osaas-deploy-manager#1097](https://github.com/Eyevinn/osaas-deploy-manager/pull/1097).
- 2026-07-03: Added repository sub-path field to the My Apps create form, enabling monorepo deployments where the app lives in a subdirectory. See [osaas-app#4747](https://github.com/Eyevinn/osaas-app/pull/4747).

## Skills & Prompts

- 2026-07-27: Edit and delete skills from the Builders dashboard — each skill card now has a pencil icon (edit) and a trash icon (delete). Editing opens a pre-populated modal; deletion requires confirmation. See [osaas-app#4981](https://github.com/Eyevinn/osaas-app/pull/4981).
- 2026-07-27: Public skill page added — every published skill is accessible at `https://app.osaas.io/skills/{tenantId}/{skillName}` without login. OG meta tags enable social link previews; LinkedIn, X, and Bluesky share buttons are shown in skill cards and the post-contribute modal. See [osaas-app#4980](https://github.com/Eyevinn/osaas-app/pull/4980).

## MCP / Architect

- 2026-09-05: `suspend-service-instance` tool description now explicitly documents suspend semantics: suspended records have no expiry, compute billing stops but charges for external services the instance points at (MinIO buckets, external databases, third-party APIs) continue independently, and any on-disk PVC data is not restored on resume — the instance is re-provisioned with a fresh PVC. Typical safe use case is stateless batch processors (Encore, ffmpeg workers, renderers) between jobs. See [osaas-ai#1867](https://github.com/Eyevinn/osaas-ai/pull/1867).
- 2026-09-05: Service instance name field in the web console now enforces a 20-character maximum with a hint "Up to 20 characters, lowercase alphanumeric only" shown below the input — complements the backend-level enforcement added in [osaas-ai#1321](https://github.com/Eyevinn/osaas-ai/pull/1321). See [osaas-app#5590](https://github.com/Eyevinn/osaas-app/pull/5590).
- 2026-07-27: `list-available-services` with no `category` argument now returns a completeness signal (`COMPLETE CATALOG — N services across M categories`) with an explicit directive not to re-enumerate per category — reduces redundant MCP calls in multi-step agent sessions. See [osaas-ai#1404](https://github.com/Eyevinn/osaas-ai/pull/1404).
- 2026-07-25: Add `update-published-skill` and `delete-published-skill` MCP tools — AI agents can now update or delete skills that have been published to the community library. See [osaas-ai#1388](https://github.com/Eyevinn/osaas-ai/pull/1388).
- 2026-07-25: Add public `GET /skills/:id` endpoint for unauthenticated preview of published skills, enabling social sharing without authentication. See [osaas-ai#1387](https://github.com/Eyevinn/osaas-ai/pull/1387).
- 2026-07-25: Recency-awareness clause added to the `ask-osc-architect` system prompt — the architect now cites dated sources and acknowledges its RAG knowledge cutoff when answering questions about recent changes. See [osaas-ai#1392](https://github.com/Eyevinn/osaas-ai/pull/1392).
- 2026-07-23: `create-service-instance` MCP tool now supports a `useLatest` parameter — deploy the newest available image version without specifying an exact tag. See [osaas-ai#1375](https://github.com/Eyevinn/osaas-ai/pull/1375).
- 2026-07-22: `list-my-apps` and `list-git-credentials` now surface credential-to-app mappings — each app shows its bound git credential name; each credential shows which apps use it. See [osaas-ai#1373](https://github.com/Eyevinn/osaas-ai/pull/1373).
- 2026-07-22: `diagnose-my-app` now includes a git clone 403 credential-flow guardrail — the assistant detects authentication failures on private repos and walks through credential registration and linking. See [osaas-ai#1372](https://github.com/Eyevinn/osaas-ai/pull/1372).
- 2026-07-19: `delete-service-instance` now requires a nonce confirmation token before executing, preventing accidental deletion by AI agents. See [osaas-ai#1348](https://github.com/Eyevinn/osaas-ai/pull/1348).
- 2026-07-19: My App scale-to-zero and cold-start behavior documented in the architect system prompt — the assistant can now explain warm-up delays to users. See [osaas-ai#1349](https://github.com/Eyevinn/osaas-ai/pull/1349).
- 2026-07-15: `get-security-report` default format changed from summary to detailed — full finding details are now returned without requiring an explicit format argument. See [osaas-ai#1310](https://github.com/Eyevinn/osaas-ai/pull/1310).
- 2026-07-15: Service instance names now capped at 20 characters — names exceeding the limit return a clear error with guidance to choose a shorter name. See [osaas-ai#1321](https://github.com/Eyevinn/osaas-ai/pull/1321).
- 2026-07-13: Parameter values and connection-string passwords are now masked in MCP tool results before being returned to the AI client. See [osaas-ai#1301](https://github.com/Eyevinn/osaas-ai/pull/1301) and [osaas-ai#1302](https://github.com/Eyevinn/osaas-ai/pull/1302).
- 2026-07-11: `diagnose-my-app-orphan` MCP tool added — diagnoses a vanished app by inspecting K8s state, last-known config, and parameter store bindings, bypassing the app registry. See [osaas-ai#1293](https://github.com/Eyevinn/osaas-ai/pull/1293).
- 2026-07-08: `list-community-skills` MCP tool added — AI agents can now browse the community skills library. See [osaas-ai#1279](https://github.com/Eyevinn/osaas-ai/pull/1279).
- 2026-07-07: MCP tools for My Jobs management added — create, list, run, suspend, resume, and delete scheduled background jobs directly from AI agents. See [osaas-ai#1272](https://github.com/Eyevinn/osaas-ai/pull/1272).
- 2026-07-03: Server-level instructions added to the MCP `initialize` response — AI tools like Claude Code and Cursor now receive OSC platform context for every tool session without requiring a chat session. See [osaas-ai#1225](https://github.com/Eyevinn/osaas-ai/pull/1225).
- 2026-07-03: `rotate-parameter-store-key` MCP tool added — rotates the parameter store API key and automatically updates all linked agent tasks and My Apps. See [osaas-ai#1223](https://github.com/Eyevinn/osaas-ai/pull/1223).

## Platform Infrastructure (Elastx, Linode)

- 2026-07-19: Admin My Apps listing now aggregates results from both Linode and Elastx clusters, giving workspace admins a complete view across infrastructure regions. See [osaas-deploy-manager#1156](https://github.com/Eyevinn/osaas-deploy-manager/pull/1156).
- 2026-07-23: My Apps admin endpoint now deduplicates cross-cluster entries and resolves correct public DNS for all instances. See [osaas-deploy-manager#1162](https://github.com/Eyevinn/osaas-deploy-manager/pull/1162).
- 2026-07-05: Default ephemeral-storage request added to all container specs — prevents pods from being evicted on nodes under disk pressure. See [osaas-deploy-manager#1096](https://github.com/Eyevinn/osaas-deploy-manager/pull/1096).
