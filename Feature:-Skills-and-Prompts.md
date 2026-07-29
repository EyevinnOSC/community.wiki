# Skills and Prompts

The Skills & Prompts feature in the OSC Builders section lets you publish reusable AI skills, prompts, and runbooks to the platform. Once published, they can be shared with other teams or discovered via the OSC MCP server.

## What You Can Contribute

- **Skill** — a Claude Code slash command (`.md` file) that an AI agent can invoke
- **Prompt** — a reusable natural language instruction or system prompt
- **Runbook** — a step-by-step operational guide intended for AI-assisted execution

Each contribution is stored as a public Gitea repository under your workspace's namespace and is versioned using semantic versioning tags.

## Prerequisites

- An OSC account (any plan)
- A Builders workspace (available to all contributors listed in the [Creator](Creator) section)

## Contributing a Skill or Prompt

### Via Web Console

1. Navigate to [Builders](https://app.osaas.io/dashboard/builders) in the OSC web console
2. Click the **Skills & Prompts** tab
3. Click **Contribute**
4. Fill in the form:
   - **Name** — a slug (lowercase alphanumeric and hyphens), unique per workspace
   - **Type** — Skill, Prompt, or Runbook
   - **Description** — a short description of what it does
   - **License** — MIT, Apache 2.0, or CC-BY 4.0
   - **Content** — the Markdown or YAML content of your skill or prompt
5. Click **Contribute** to publish

After submission, a share URL is shown that links to the public skill page on OSC (`https://app.osaas.io/skills/{tenantId}/{skillName}`). Copy it or use the LinkedIn, X, or Bluesky share buttons to share it on social media.

### Editing a Skill

Each skill card in the Builders dashboard has a pencil icon. Clicking it opens the **Edit Skill** modal, pre-populated with the skill's current name, type, description, license, and content. Edit the content and click **Save** to update the skill in place. The name cannot be changed after creation.

### Deleting a Skill

Each skill card has a trash icon. Clicking it opens a **Delete Skill** confirmation modal. Confirming the deletion permanently removes the skill and its backing Gitea repository. This action cannot be undone.

### Public Skill Page

Every published skill has a public page at:

```
https://app.osaas.io/skills/{tenantId}/{skillName}
```

This page is accessible without login and renders the skill's name, description, type, and license. It includes Open Graph meta tags so link previews work on LinkedIn, X (Twitter), Bluesky, and other social platforms.

The page includes share buttons so visitors can spread the skill to their networks:

- **Copy link** — copies the canonical URL to the clipboard
- **LinkedIn** — opens the LinkedIn share dialog with the skill URL pre-filled
- **X (Twitter)** — opens a pre-composed tweet linking to the skill
- **Bluesky** — opens a Bluesky compose window with the skill URL included

Share buttons are also shown in the skill card on the Builders dashboard and in the post-contribute confirmation modal.

Authenticated users who visit a public skill URL are redirected to `/dashboard/builders` where they can edit and manage their own skills.

### Via MCP (AI Agent)

You can list skills published in your workspace:

```
list-published-skills
```

And fetch the content of a specific skill:

```
get-published-skill
  name: "my-skill"
```

The `shareUrl` in the response links to the public skill page at `https://app.osaas.io/skills/{tenantId}/{skillName}`. The `cloneUrl` can be used to clone the Gitea repository locally.

To execute a skill, pipe the returned content into `create-agent-task` with the skill content as the `prompt` field. The AI agent reads the skill and acts on it directly without a separate run step.

To update the content of a skill you own (without deleting and recreating it):

```
update-published-skill
  name: "my-skill"
  content: "# Updated skill\n\nNew instructions here."
  message: "Fix step 3 wording"
```

The `message` field is an optional commit message describing the change. The `shareUrl` is returned in the response.

To permanently delete a skill from your workspace:

```
delete-published-skill
  name: "my-skill"
```

This removes the Gitea repository backing the skill. The action cannot be undone.

You can also discover community skills from other contributors:

```
list-community-skills
```

Community skills are coming in a future update. In the meantime, this tool points you to `list-published-skills` and `get-published-skill` as the current way to find and use shared skills.

## Licensing

Choose the license that matches how you want others to use your contribution:

| License | Summary |
|---------|---------|
| MIT | Permissive — anyone can use, modify, and redistribute |
| Apache 2.0 | Permissive with patent grant |
| CC-BY 4.0 | Requires attribution — suitable for documentation and prompts |

## Public Skill Preview API

Published skills can be fetched by anyone without authentication using the OSC AI API. This is useful for external tools, marketplace pages, or embedding skill metadata in third-party UIs.

```bash
GET https://ai.svc.prod.osaas.io/skills/{tenantId}/{skillName}
```

No `Authorization` header is required. The endpoint returns 404 if the skill does not exist or is marked private. Successful responses include `Cache-Control: public, max-age=300`.

**Example:**

```bash
curl https://ai.svc.prod.osaas.io/skills/acmecorp/my-skill
```

```json
{
  "id": "acmecorp/my-skill",
  "title": "my-skill",
  "description": "Automates deployment steps",
  "category": "skill",
  "author": "acmecorp"
}
```

To fetch skill content or execute it as an agent task, use the authenticated `get-published-skill` MCP tool instead.

## Versioning

After publishing, you can tag a specific version of your contribution using the deploy-manager API. Tags follow the semver convention (e.g. `v1.0.0`, `v1.1.0`). The Gitea repository for each contribution tracks full revision history.

## Related Resources

- [Creator](Creator) — How to become a builder on OSC
- [Feature: My Agent Tasks](Feature:-My-Agent-Tasks) — Scheduling AI agent tasks that can use published skills
- [Developer Guide: Overview](Developer-Guide:-Overview) — Building and publishing applications on OSC
