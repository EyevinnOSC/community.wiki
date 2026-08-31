# Hosting a static website

Host a static website using open web services in Eyevinn Open Source Cloud. The OSC CLI's `web publish` command deploys your build directly to [My Pages](User-Guide:-My-Pages), giving your site its own subdomain with no bucket or CDN setup required. If you need full control over the underlying storage, for example custom bucket names or per-object ACLs, see [Option B](#option-b-minio-bucket-for-full-object-storage-control) further down, which uses the [MinIO storage service](https://app.osaas.io/dashboard/service/minio-minio) instead.

## In this guide

1. Get an API Access Token and setup project and create a Hello World web application
2. Build the application
3. Deploy the build

## Prerequisites

- An [Eyevinn Open Source Cloud](https://app.osaas.io/) account.

## Get an API Access Token and setup project

Navigate to [Settings / API](https://app.osaas.io/dashboard/settings/api) in the Eyevinn Open Source Cloud web console.

![Skärmavbild 2025-01-30 kl  22 54 07](https://github.com/user-attachments/assets/e72f85e4-c740-4183-9f16-14c8c8b95b31)

Copy this token and store in your shell's environment in the environment variable `OSC_ACCESS_TOKEN`.

## Create a Hello World web application

In this guide we will start by creating a Hello World application in React. We assume that you have NodeJS installed. Create a new React application by running the following command.

```bash
% npx create-react-app hello-world
Need to install the following packages:
create-react-app@5.0.1
Ok to proceed? (y) y
```

This will create a new directory called “hello-world” containing all the necessary files and dependencies for your React application.

Move into your new app’s directory:

```bash
% cd hello-world
```

Start the development server by running the following command.

```bash
% npm start
```

Your browser will open with this sample application.

## Build the application

Build the application to generate the static website. As it will be deployed to a subfolder we need to provide that information when building the website. We do that by setting the environment variable PUBLIC_URL when we build the application.

```bash
% PUBLIC_URL=/hello/ npm run build
```

The generated website is available in the folder called “build” in your directory.

## Deploy the build

Run the following command to deploy the build. We name the website “hello”, which becomes its subdomain.

```bash
% npx @osaas/cli@latest web publish hello build/
Website published at: https://hello.pages.osaas.io/
Note: My Pages does not provision a dedicated storage bucket for your site,
so 'osc web cdn-create' cannot be pointed at it. Custom domains/CDN in front
of a My Pages site are not yet supported.
```

In this example the website is published and available at https://hello.pages.osaas.io/. Running the same command again re-publishes the site with the current contents of `build/`.

> **Note:** Site names are global across all of OSC, so `hello` is used here only as an example. Pick a name that is likely to be unique, or check availability first with `List my static sites` via an AI agent, or by browsing [My Pages](https://app.osaas.io/dashboard/my-pages) in the web console.

## Publishing via AI Agent (MCP)

OSC provides two ways to host a static site through an AI agent connected via MCP.

### Option A: My Pages (recommended for simple sites)

My Pages is the simplest way to host a static site on OSC. Each site gets its own subdomain on `*.pages.osaas.io`, with no bucket configuration required. You can also manage sites directly from the [My Pages dashboard tab](https://app.osaas.io/dashboard/my-pages).

See the full guide: [User Guide: My Pages](User-Guide:-My-Pages).

Ask your agent:

```
Create a static site called my-docs and publish these files to it: index.html, styles.css
```

The agent uses a three-step flow:

1. `create-my-page` reserves the subdomain (e.g. `my-docs.pages.osaas.io`)
2. `upload-my-page-files` uploads base64-encoded files
3. `publish-my-page` makes the site live and enables directory URL resolution

To replace an existing site completely (removing stale files), tell the agent to publish with `prune: true` and pass the complete file list.

To update an existing site (re-upload files without recreating it):

```
Update my-docs with the new index.html
```

To remove a site:

```
Delete my static site called my-docs
```

Manage your sites:

```
List my static sites
```

### Option B: MinIO bucket (for full object storage control)

If you need more control, for example custom bucket names, per-object ACLs, or access to the underlying storage API, use the MinIO-based approach.

```
Publish my static site called mysite with these files: index.html (base64 content), styles.css (base64 content)
```

The `publish-static-site` tool:
- Creates a MinIO bucket named after your site (alphanumeric, no hyphens)
- Sets the bucket to public read access
- Uploads all files with correct content types
- Returns a public URL pointing to `index.html`

Pass `sync: true` to remove files that exist in the bucket but are not in your upload list — useful for incremental deployments that should not leave stale assets.

For uploading individual files to an existing bucket, use `upload-object-to-bucket`. To make an existing bucket publicly readable, use `set-storage-bucket-public`.
