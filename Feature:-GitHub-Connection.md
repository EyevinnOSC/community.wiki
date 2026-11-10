# GitHub Connection

A GitHub connection links your OSC workspace to a GitHub account or organization through the OSC GitHub App. Once connected, your My Apps, My Jobs and My Agent Tasks can read private repositories (and, for agent tasks, push branches and open pull requests) without you creating or pasting a personal access token. OSC hands each app, job or task a short-lived token (valid for one hour) that only covers the repositories that item needs, and renews it for you.

## When to Use It

Use a connection when you want repository access that you never have to copy, rotate or renew. Use a fine-grained personal access token (PAT), a [Git Credential](Feature:-My-Apps-Git-Credentials) or a `GH_TOKEN` in a parameter store when you need something the connection does not cover: repositories under more than one GitHub account in a single task, pushes that change files under `.github/workflows/`, forking a repository you do not own, or pushing images to `ghcr.io`.

| You want | Use |
|---|---|
| Private repo access with nothing to rotate | GitHub connection |
| One task that touches repos in two GitHub accounts | PAT or Git Credential |
| An agent that pushes workflow files or forks third-party repos | PAT as `GH_TOKEN` in the parameter store |
| An existing setup that already works | Keep it, nothing changes |

An explicit credential always wins over a connection. If a My App, job or agent task has a Git Credential or token set, that is what it uses. For the `gh` command inside an agent task, a `GH_TOKEN` in the bound parameter store always takes precedence over the connection. Nothing is changed on existing apps, jobs or tasks when you create a connection; they only use it when you select it.

## Connect GitHub

1. Open [My Apps](https://app.osaas.io/dashboard/my-apps) in the web console and select the **Git Credentials** tab. The **GitHub connections** section is at the top.
2. Select **Connect GitHub**, then **Continue to GitHub**.
3. On GitHub, choose the account or organization that owns your repositories and install the OSC GitHub App. Install it broadly (all repositories, or a wide selection). OSC narrows each token to the repositories a given app, job or task needs, so a broad install does not give every item access to everything.
4. GitHub sends you back to OSC. Check the account shown on the **Confirm connection** screen, pick a connection name (1 to 40 lowercase letters, numbers or dashes; it defaults to the account name) and select **Save connection**.

The connection then appears in the list with a **Connected** label. Use the list icon to see which repositories it can reach (select **Refresh** to reload them) and the **Installation settings on GitHub** link to change them.

Every member of your OSC workspace can use any repository the App is installed on, in the same way as a shared Git Credential. The workspace is the trust boundary.

### Who Can Connect

For a personal GitHub account, you must be signed in to GitHub as that account. For an organization, you must be an owner of the organization. Members who are not owners cannot bind the installation to a workspace, and OSC shows "Your GitHub user cannot use this installation. Sign in to GitHub as a user with access, or ask an owner of the account to connect it."

### When an Owner Must Approve the Install

If you are not an organization owner, GitHub turns the install into a request. OSC shows **Waiting for approval**. After an owner has approved the request on GitHub, return to the Git Credentials tab, enter the exact GitHub login of the organization and select **Finish connecting**. You are sent through GitHub sign-in once more and then to the confirmation screen. As described above, only an organization owner can complete the connection, so in practice the owner does this step.

### Adding Repositories Later

OSC cannot add repositories to the GitHub installation. If you installed the App on selected repositories only, add more on GitHub through the **Installation settings on GitHub** link, then return to OSC and select **Refresh** in the repository list or picker. A repository that is not in the installation is rejected with "This repository is not in the GitHub installation. Add it in your GitHub installation settings, then select Refresh."

## Using a Connection

### My Apps

In the Create App dialog, select **Use GitHub connection** under the git token options and pick the connection. The repository must belong to the account the connection is installed on. The token is renewed automatically, so the app can restart later without you doing anything.

### My Jobs

The job form has the same **Use GitHub connection** choice. A fresh token is created each time the job runs. If a job has both a stored Git Credential and a connection, the stored Git Credential is used at run time.

### My Agent Tasks

In the task form, under **GitHub access**, choose **GitHub connection** (the other choices are **Stored git credential**, **Paste a token** and none). Pick the connection, choose **Read only** or **Read and write**, and select the repositories. A repository that is not in the installation is flagged so you can add it on GitHub and refresh. A task can use up to 50 repositories, all under the one GitHub account of its connection.

Git inside the run uses a token that OSC renews while the run is active, so long runs keep working. The `gh` command inside the run gets the connection token through a small wrapper, unless you have set `GH_TOKEN` in the task's parameter store, in which case that value is used. With read and write access, tasks can push and use pull requests and issues. Read access to checks, commit statuses and workflow runs is included, so `gh pr checks` works.

Note that the agent-task runner image must be recent enough to include the token refresh. An older runner image keeps working for one hour and then fails git operations with an authentication error.

### Using the Connection from AI Assistants (MCP)

Connections are referenced by name only; no tool accepts or returns a token.

| Tool | Use |
|---|---|
| `list-github-connections` | List your connections with name, account, repository selection and status |
| `create-my-app`, `update-my-app-github-token` | Pass `githubConnection` instead of `gitCredential` |
| `create-my-job`, `update-my-job` | Pass `githubConnection` instead of `gitCredential` |
| `create-agent-task`, `update-agent-task` | Pass `githubConnection`, `githubRepositories` (`owner/name`, 1 to 50) and `githubAccess` (`read` or `write`) together |

Combining `githubConnection` with `gitCredential` or `gitToken` is rejected. The choice in a request replaces whatever was stored before.

```
List my GitHub connections, then create an agent task that works on myorg/myrepo with read and write access.
```

## Removing a Connection

Select **Remove connection** on the connection row. If apps, jobs or tasks use it, OSC lists them and offers **Remove anyway**. Those items then lose access to private repositories until you give them another credential; they never fall back to anonymous or another identity silently. Removing the connection does not uninstall the App on GitHub. Use the installation settings link on GitHub for that.

## Limits and Troubleshooting

| What you see | Meaning and what to do |
|---|---|
| Connect GitHub is not offered, or "GitHub connections are not available in this environment." | The feature is not enabled where you are signed in. Liivo hosts are not supported yet; use app.osaas.io. |
| "Your GitHub user cannot use this installation..." | You are not the account holder or an organization owner. Ask an owner to connect it. |
| "The GitHub sign-in expired or was already used." / "This connection request has expired." | Select **Connect GitHub** and start again. The pending confirmation lasts 10 minutes. |
| "You already have a connection with this name. Choose another name." | Connection names are unique in a workspace. |
| "Every repository must belong to the GitHub account of the connection." | One token covers one GitHub account. Use a PAT for repositories under another account. |
| "GitHub has suspended the installation for this account. Access returns when it is unsuspended." | Status shows **Suspended on GitHub**. Unsuspend it on GitHub. |
| "The OSC GitHub App was uninstalled from this account on GitHub. Connect again, or choose another access method." | Status shows **Removed on GitHub**. Reconnect. |
| "GitHub did not respond. Try again in a moment." | Temporary. Retry. |

A task, app or job that has a connection selected never retries with a different credential if the connection fails; it fails with a message naming the problem instead.

The OSC GitHub App does not request the GitHub Workflows permission, so pushes that change `.github/workflows/` are refused. Use a PAT for those. Forking third-party repositories and pushing to `ghcr.io` also need a PAT.

## Related

- [My Apps: Git Credentials](Feature:-My-Apps-Git-Credentials)
- [My Jobs](Feature:-My-Jobs)
- [My Agent Tasks](Feature:-My-Agent-Tasks)
- [User Guide: Credentials and Secrets](./User-Guide:-Credentials-and-Secrets)

## Glossary

**GitHub App:** an integration that you install on a GitHub account or organization and that GitHub lets act within the repositories you choose.

**Installation:** the GitHub App installed on one account or organization.

**Personal access token (PAT):** a password-like token you create on GitHub and paste into OSC.

**Parameter store:** a private, encrypted place for an app's settings, where `GH_TOKEN` can be set.
