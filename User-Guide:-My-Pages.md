# My Pages

My Pages lets you host static websites on OSC with each site getting its own subdomain at `{name}.pages.osaas.io`. No bucket configuration, no CDN setup — upload your files and they are live.

## Prerequisites

- An [Eyevinn Open Source Cloud](https://app.osaas.io/) account (any plan)

## Accessing My Pages

Navigate to [My Pages](https://app.osaas.io/dashboard/my-pages) in the OSC web console. The tab is in the top-level navigation bar.

## Creating a Site

1. Click **New page**
2. Enter a name — lowercase letters, digits, and hyphens only. The name becomes the subdomain: `your-name.pages.osaas.io`
3. Drag and drop your files into the upload area (or click to browse). Supports any file type.
4. Click **Publish** to upload the files and make the site live

The site is available at `https://{name}.pages.osaas.io` immediately after publishing.

## Updating an Existing Site

To replace the content of a live site:

1. Click the **Update** button on the site's row in the My Pages list
2. Drop in the new set of files
3. Click **Publish**

The update flow performs a manifest diff: files in your new upload that already exist with the same name are skipped, new files are uploaded, and files no longer in the manifest are pruned. This keeps the site consistent with exactly the files you uploaded — no stale assets left behind.

For very large sites (over 5 000 files or 512 KiB of filenames), the manifest prune is skipped automatically to stay within platform limits. New and changed files are still uploaded.

## Deleting a Site

Click the trash icon on the site's row and confirm. This removes all uploaded files and releases the subdomain.

## Managing Sites via AI Agent (MCP)

All My Pages operations are available as MCP tools when you connect an AI assistant to OSC.

**List your sites:**

```
List my static sites
```

**Create and publish a site:**

```
Create a static site called my-docs and publish these files to it: index.html, styles.css
```

The agent uses a three-step flow:

1. `create-my-page` — reserves the subdomain
2. `upload-my-page-files` — uploads base64-encoded file content
3. `publish-my-page` — makes the site live

**Publish with full prune (replace all files):**

```
Republish my-docs with these files and remove anything not in this list
```

Pass the complete file list and `prune: true` to the `publish-my-page` tool.

**Update an existing site (re-upload files):**

```
Update my-docs with the new index.html
```

The agent uploads only changed files and publishes with manifest diffing.

**Delete a site:**

```
Delete my static site called my-docs
```

## URL Patterns

| Pattern | Description |
|---------|-------------|
| `https://{name}.pages.osaas.io/` | Root — serves `index.html` |
| `https://{name}.pages.osaas.io/path/` | Directory — serves `path/index.html` |
| `https://{name}.pages.osaas.io/path/file.ext` | Direct file path |

Directory URL resolution is enabled automatically on publish, so `/docs/` serves `docs/index.html` without a redirect.

## Related Resources

- [Developer Guide: Hosting a static website](Developer-Guide:-Hosting-a-static-website) — MinIO-based hosting and CLI publishing
- [User Guide: Enable OSC with AI agents](User-Guide:-Enable-OSC-with-AI-agents) — Connecting Claude Code, Cursor, and other MCP clients
