# Access Tokens (Fine-Grained)

A fine-grained access token is a key that opens only the doors you choose. You decide up front what the token may do (for example "manage one app and nothing else"), and you can change that later without handing out a new token. If a CI pipeline leaks a fine-grained token, the damage is limited to what its policy allows, not your whole workspace.

## Which token do I need?

| What you need | Use this |
|---|---|
| A CI job that can present an identity from its CI provider (GitHub Actions, GitLab CI) and should have nothing to store or rotate | **Federated login (OIDC trust)**, see [Keyless CI access](#keyless-ci-access-with-a-federated-login) below |
| A script, a one-off integration, or a CI job that cannot present an identity, that should do only a few specific things | **Fine-grained access token** (this page) |
| Full access to your workspace for a trusted tool | **Personal access token (PAT)**, created in the same API Access page |
| Calling a running service instance from outside OSC | **Service access token**, see [Service Access Tokens](./Developer-Guide:-Service-Access-Tokens) |
| Settings and passwords for your own app | **Parameter Store**, see [Credentials and Secrets](./User-Guide:-Credentials-and-Secrets) |

Your existing personal access tokens are not affected and keep working exactly as before. Fine-grained tokens are a separate kind of token that you opt into.

## How it works

The token itself only says who it belongs to (your workspace, your user and a token id). It does not say what it may do. The list of allowed actions, called the **policy**, is stored by OSC and looked up on every request. That is why you can edit a policy and have it apply to a token that is already in use.

A policy is a list of statements. Each statement names some **actions** and the **resources** they apply to. A request is allowed only if some statement matches both. Everything else is denied, so there is no way to write a "deny" rule and nothing is allowed by accident.

```json
{
  "version": 1,
  "statements": [
    { "actions": ["myapps:read", "myapps:update"], "resources": ["myapps/webshop"] }
  ]
}
```

An action looks like `myapps:update`: the area, a colon, then what is done. A resource looks like `myapps/webshop`: the area, a slash, then the name. A `*` at the end of a resource matches any name that starts the same way, so `myapps/web-*` covers `web-api` and `web-front`. Your workspace is never written in a resource, because the token is always tied to the workspace that created it.

A few facts worth knowing before you start:

- A policy change applies within about 30 seconds. Requests in that window may still use the previous version.
- The expiry date is fixed when you create the token (at most 90 days) and cannot be changed. To extend a token's life, create a new one.
- Each workspace can have up to 100 fine-grained tokens, and a policy can hold up to 64 statements and 8 KB.
- Tokens that OSC mints for your agent tasks count toward the 100 tokens. They are named `agent-task <taskId>`, and OSC renews them in their last 14 days. See [My Agent Tasks](Feature:-My-Agent-Tasks).
- Managing tokens, billing changes and workspace members are not part of any template. You can only grant them by writing them into a statement yourself.

## Quickstart: a CI token that can only manage one app

Goal: give a CI job the right to read and update the app `webshop` (updating includes restarting it), and nothing else.

1. Open [app.osaas.io/dashboard/profile/api](https://app.osaas.io/dashboard/profile/api) (**API Access** in the profile menu). Under **Access tokens**, click **Create token**.
2. Enter the name `ci-webshop`, and optionally a description. In **Expires in (days)** enter `30`.
3. Under **Template** choose **Custom policy**. In the **Guided** tab fill in one statement. Set **Actions** to `myapps:read, myapps:update` and **Resources** to `myapps/webshop`. (The **JSON** tab shows the same policy as the example above.)
4. Click **Create**. The next screen, **Token Created Successfully**, shows the token once. Copy it now and store it in your CI system's secret storage. It cannot be shown again.
5. Open the new token from the list and find **Test this policy**. Enter the action `myapps:update` and the resource `myapps/webshop`, then click **Check**. You should see **Allowed**. Try `myapps:delete` on the same resource, and you should see **Denied**.
6. Use the token like a PAT. It is sent in the same `x-pat-jwt` header:

```bash
export TOKEN=<the token you copied>

# Allowed: the policy covers myapps:read on webshop
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "x-pat-jwt: Bearer $TOKEN" \
  https://deploy.svc.prod.osaas.io/myapps/webshop/agentic-sdlc

# Not allowed: the policy says nothing about another app
curl -s -H "x-pat-jwt: Bearer $TOKEN" \
  https://deploy.svc.prod.osaas.io/myapps/otherapp/agentic-sdlc
```

The first call returns status `200` with a short JSON answer about the app. The second returns status `403` with this body:

```json
{ "reason": "no_matching_statement", "code": "insufficient_scope" }
```

Reading the full details of an app (`GET /myapps/<app>`) and the app list is also covered by the `myapps:read` action in current code.

7. Later, to also let the job deploy, open the token, click **Edit policy**, add `myapps:deploy` to the actions and click **Save**. The same token gets the new permission within about 30 seconds. Nothing has to be changed in your CI system.

## Templates

When you create a token you can start from a template instead of writing a policy. A template is copied into the token at creation, so changing OSC's templates later never changes your existing tokens.

| Template | What it allows |
|---|---|
| Viewer | Read-only access |
| Deployer | Read, and deploy apps, pages and instances |
| CI publisher | Publish and restart apps and pages from CI |
| Agent runner | Run agent tasks and jobs |
| MCP read-only | Read-only access for MCP clients |
| Full | Everything except managing tokens, billing and members. Marked **Broad access** in the form |

Pick the narrowest template that works, or choose **Custom policy** for something more precise.

## Managing tokens

The **Access tokens** list shows each token's name, status, policy version, when it was last used and when it expires. Workspace owners and admins see and manage every token in the workspace. Other members see and manage the tokens they created.

The status is one of **Active**, **Expires Soon** (less than 14 days left), **Disabled** or **Expired**. The **Last used** time is updated about every 5 minutes, so it can lag behind.

**Edit scope.** Open a token and use **Edit policy**. The page shows which version you are editing. If someone else changed the token while you were editing, nothing is saved and you are offered **Load current version** so you can reapply your change. You can also rename the token and change its description with **Save details**.

**Disable and enable.** Disabling is reversible. Requests with a disabled token are rejected within about 30 seconds, and **Enable** turns it back on. An expired token cannot be enabled.

**Delete.** Deleting is permanent and anything using the token stops working.

## When a request is denied

A fine-grained token that tries something its policy does not allow gets status `403` and a body with `"code": "insufficient_scope"`. The `reason` says why:

| reason | Meaning |
|---|---|
| `no_matching_statement` | No statement allows this action on this resource. Add one, or use a different token |
| `undeclared_route` | The call is not available to fine-grained tokens |
| `token_disabled` | The token is disabled |
| `policy_unavailable` | OSC could not load the policy right now, so the request was refused to be safe. Try again shortly |

The `insufficient_scope` answer only exists for fine-grained tokens. Personal access tokens never receive it and behave as they always have.

## Scheduled work with a fine-grained token

A fine-grained token can set up scheduled My Jobs, scheduled backups and the Agentic SDLC security audit and auto-deploy. Each route needs the action below, plus `tokens:create` on `tokens/new` where the last column says so.

| What you set up | Route | Action and resource | `tokens:create` needed |
|---|---|---|---|
| Create a My Job | `POST /myjobs` | `myjobs:create` on `myjobs/*` | Only for a job with `configService` |
| Enable scheduled database backups | `PUT /mybackups/{serviceId}/{instanceName}/policy` with `enabled: true` | `backups:update` on `backups/<serviceId>/<instanceName>` | No |
| Enable scheduled storage backups | `PUT /mystoragebackups/{serviceId}/{instanceName}` with `schedule.enabled` | `backups:update` on `backups/<serviceId>/<instanceName>` | No |
| Enable the SDLC security audit or auto-deploy | `PATCH /myapps/{appId}/agentic-sdlc/security-audit` or `.../auto-deploy` with `enabled: true` | `myapps:update` on `myapps/<appId>` | Yes |

A token that lacks a grant gets 403 `insufficient_scope` and the `reason` names the missing action. Nothing is stored in that case.

### What OSC stores for the schedule

- **My Jobs.** A job created with a fine-grained token stores no workspace-wide credential. The scheduler tick, the webhook run and a manual run use a platform credential that is created for the moment and never saved. A job with `configService` also gets its own runner credential: a fine-grained token named `myjob <name>`, bounded by your policy, valid 90 days and renewed by OSC in its last 14 days. Deleting the job deletes it. A job without `configService` has no runner credential, and a manual run of it starts normally.
- **Backup schedules.** OSC stores no credential at all. The policy is marked as enabled with a fine-grained token, and the scheduler uses a platform credential that is created for each run and never saved.
- **SDLC security audit and auto-deploy.** Each task gets a platform-renewed fine-grained token, limited to the one app and bounded by your policy. See [Agentic SDLC and task import](Feature:-My-Agent-Tasks#agentic-sdlc-and-task-import-with-a-fine-grained-token).

Tokens that OSC creates for a job or a task count toward the 100 tokens per workspace. If a create times out, a token named `myjob <name>` or `agent-task <taskId>` can remain in your token list without a job or task. You can delete it. A token service that does not answer within 5 seconds gives 503 and stores nothing.

### Still refused

Stage and production provisioning and release for My Apps, and backup verification, answer 403 `insufficient_scope` to a fine-grained token. Use a classic personal access token or a signed-in session for them. A CDN site with a service-instance origin works with a fine-grained token.

## Activity and the access log

Each token has an **Activity** tab with three parts: **Policy history** (who changed the policy and when), **Usage** (requests per hour and action, for the last 24 hours or 7 days) and **Recent denies** (rejected requests, grouped by minute with a count). Usage figures can be about 5 minutes behind.

For the whole picture, open **View access log** from the Access tokens section. It lists every token change and every allow or deny decision in the workspace, or only your own tokens if you are not an owner or admin. You can filter by token, user, event, action, decision and a UTC time range, and open a row for details such as the source IP address and policy version.

To keep a copy, use the export button in the access log. Choose **CSV** for spreadsheets or **NDJSON** (one JSON event per line) for full detail. Each file holds up to 500,000 events, and ranges longer than 31 days download in several parts. Every export is itself recorded in the log. Events are kept for 365 days.

## Keyless CI access with a federated login

The safest token is the one you never store. A CI job such as a GitHub Actions run can prove who it is by asking its CI provider for a signed identity token (a short-lived proof of "this is workflow X in repository Y, on branch Z"). OSC checks that proof against a **trust** you created, and hands back an access token that lasts at most one hour. There is nothing to copy into a secret store and nothing to rotate. In the console this is called a **federated login**, and the underlying standard is OpenID Connect (OIDC).

Use a trust when your CI can present an identity (GitHub Actions, GitLab CI). Use a fine-grained access token, which lasts up to 90 days, for scripts, one-off integrations and CI that cannot present an identity.

### Create a trust in the console

Only workspace owners and admins can create trusts.

1. Open **Connections**, then **Access tokens**. In the section **Federated login (OIDC)**, click **New federated login**.
2. Fill in **Name** and **What is it for?** (both are required).
3. Under **Where does the job run?** choose **GitHub Actions**, **GitLab** or **Custom issuer**. For the first two the issuer and the audience are filled in for you.
4. Enter the repository, then choose **What does this job run on?**: **Branch**, **Tag**, **Environment** or **Custom**. The form shows the subject line it will send. See "Choose the subject" below.
5. Choose what the job may do: **Deployer**, **CI publisher** or **Viewer**. The **Full** template is not available for a trust. A raw policy can be pasted under **Advanced**.
6. Click **Create federated login**.

### Create a trust with the CLI

```bash
npx @osaas/cli@4.40.0 trust create \
  --name ci-website \
  --description "Publishes the website from main" \
  --issuer https://token.actions.githubusercontent.com \
  --audience https://app.osaas.io \
  --subject "repo:acme/web:ref:refs/heads/main" \
  --template deployer
```

Other commands: `osc trust list`, `osc trust get <id>`, `osc trust update <id> --status disabled`, and `osc trust delete <id>`. To change the policy, use `osc trust update <id> --template <name> --expected-version <n>` or `--policy <file>`.

### What each field means

| Field | Meaning |
|---|---|
| Name and description | Free text, 1 to 100 and 1 to 500 characters. Both are required. |
| Issuer | The web address of the CI provider that signs the identity token. It must start with `https://`, and cannot be an IP address or contain a query or fragment. For GitHub Actions it is `https://token.actions.githubusercontent.com`; for GitLab, `https://gitlab.com`. |
| Audience | Who the identity token is meant for. Use `https://app.osaas.io`. The job must ask for exactly this value. |
| Subject | The exact identity of the job allowed in, written the way the provider writes it (see below). |
| Policy | What the issued token may do, as a template (`deployer`, `ci-publisher`, `viewer`, `agent-runner`, `mcp-readonly` on the CLI) or a policy as described earlier on this page. The `full` template, and any statement granting `tokens:create` or `tokens:*`, are refused. |
| Claim checks (optional, CLI `--claim key=value`) | Extra conditions on the identity token, up to 5, from `environment`, `workflow_ref`, `job_workflow_ref`, `repository_owner`, `repository` and `ref`. |
| Max token lifetime (optional, CLI `--max-ttl-seconds`) | Between 60 and 3600 seconds. The default, and the longest allowed, is 3600. |

### Choose the subject

The subject must match what the job's identity token says. The token's `sub` claim is described in [GitHub's OIDC documentation](https://docs.github.com/en/actions/reference/security/oidc). GitHub writes it in one of two forms, and which one you get depends on the repository.

| The job runs on | Name-based form (older repositories) | Numeric-id form (repositories created after 15 July 2026, and older ones that opted in) |
|---|---|---|
| A branch | `repo:acme/web:ref:refs/heads/main` | `repo:acme@1234/web@5678:ref:refs/heads/main` |
| A tag | `repo:acme/web:ref:refs/tags/v1.0.0` | `repo:acme@1234/web@5678:ref:refs/tags/v1.0.0` |
| An environment | `repo:acme/web:environment:production` | `repo:acme@1234/web@5678:environment:production` |

Here `1234` is the owner id and `5678` is the repository id. Find yours with `gh api repos/acme/web --jq '.owner.id, .id'`. In the console, answer the question about numeric ids and the form builds the right line. GitHub's own page shows only the branch example for the numeric form; the tag and environment lines follow the same pattern.

A job that sets `environment:` always has the environment form as its subject, even when it runs on a branch. Pick **Environment** in that case, and **Branch** or **Tag** only for jobs without `environment:`.

A trust trusts exactly the subject you give it. A fork, or any other repository, has a different `sub` and is refused. OSC refuses a subject that is only `*`, that starts with `*`, or that has more than one `*`, because those would let in far too much. A subject with one `*` after a fixed start, such as a repository prefix, is accepted, so keep it as narrow as the job allows.

### Use it from a workflow

See [OSC CLI in CI Pipelines](./Developer-Guide:-OSC-CLI-in-CI-Pipelines) for a complete GitHub Actions workflow, the `curl` version of the exchange and `osc login --oidc`. If the exchange answers `unsupported_grant_type`, keyless login is not yet enabled on your platform.

### When the exchange is refused

OSC answers every problem with the identity token in the same way, on purpose: `400` with `invalid_grant` and the text "The identity token was not accepted". It never says which check failed. Go through this list:

1. **Issuer:** the trust's issuer is exactly the provider's address, with no trailing slash.
2. **Audience:** the job asked for the same audience the trust has.
3. **Subject:** the subject matches the job's `sub` claim character for character. Check the name-based or numeric-id form, and branch versus environment.
4. **Trust status:** the trust is **Active**, not disabled, and exactly one active trust matches the job. Two matching trusts are refused.
5. **Fresh and unused:** the identity token is less than 10 minutes old and is exchanged only once. Request a new one for every attempt.

Other answers: `invalid_request` means `subject_token` is missing or `subject_token_type` is wrong, `429` means slow down (see the `Retry-After` header), `503` means try again shortly, and `403` means the workspace is suspended.

The issued token lives for at most one hour. Disabling or deleting a trust also revokes the tokens it issued.

## Using access tokens from the CLI, Terraform and AI tools

| Tool | Status |
|---|---|
| Web console | Available, as described above |
| MCP tools for AI clients | Released in osaas-ai v8.29.0: `create-access-token`, `list-access-tokens`, `get-access-token`, `replace-access-token-policy`, `update-access-token`, `delete-access-token`, `simulate-access-token` and `list-access-token-audit-events` |
| `osc token` in the CLI | Available in `@osaas/cli` 4.40.0: `osc token list`, `describe`, `create`, `set-policy`, `update`, `disable`, `enable`, `delete`, `simulate` and `audit` |
| `osc trust` in the CLI | Available in `@osaas/cli` 4.40.0, see the keyless CI section below |
| Terraform resource `osc_access_token` | Not yet available |
| Terraform resource for federated logins | `osc_oidc_trust` in the [Terraform provider](https://registry.terraform.io/providers/EyevinnOSC/osc/latest/docs), version 1.8.0 and later |

When an AI client creates a token, the token value is never printed in the chat. You get a short-lived download link instead.

## What to do next

- Create a token for one real job and use **Check** to confirm it can do what you expect and nothing more.
- Look at the **Activity** tab after the first run and tighten the policy if the token has more access than the job needs.
- Replace long-lived personal access tokens in CI with a federated login when your CI can present an identity, and with fine-grained tokens when it cannot.

## Glossary

- **Policy:** the list of things a token is allowed to do, stored by OSC.
- **Statement:** one entry in a policy, pairing actions with resources.
- **Action:** a single operation such as `myapps:update`.
- **Resource:** the thing an action applies to, such as `myapps/webshop`.
- **Deny by default:** anything not allowed by a statement is refused.
- **Trust (federated login):** a rule in your workspace saying that one specific CI job may exchange its identity for an OSC access token.
- **Identity token:** a short-lived signed proof that a CI provider gives to a job, saying which repository and branch it runs on.
- **Subject:** the part of the identity token that names the job; a trust matches on it.
- **PAT (personal access token):** a token with full access to your workspace.
- **JWT:** the signed text format the token is written in. You treat it as an opaque string.
