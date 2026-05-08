# Get started here!

Welcome to the developer documentation of Eyevinn Open Source Cloud! Our platform empowers developers and businesses to seamlessly integrate open source as web services into their applications and services. Build applications and solutions on these open web services to avoid being locked in to a single web services vendor. Whether you need a database to store your data, process and prepare video for online distribution, integrate with AI & ML services, a processing queue, a shared memory store, a CMS for a blog, a CRM system or a system for digital signing of documents, there is an open web service available that you can immediately create and use. We value the creators and developers of open source and that is why generated revenue is shared with the creators. 

This documentation serves as your foundational guide to integrating Eyevinn OSC web services seamlessly into your applications. 

## Start building

If you haven't done so already, you will need to signup with [Eyevinn Open Source Cloud](https://www.osaas.io) to get the personal access token to access available web services. Navigate to the [Web Console](https://app.osaas.io) and register with your email. Signup is free and on the free plan you have access to create one open web service at the time. Upgrade to startup or business plan gives you access to use more open web services at the same time. Create a tenant and you are good to go.

You can now obtain the access token by navigating to [Settings / API](https://app.osaas.io/dashboard/settings/api) in the web console. Copy this and store in your shell's environment in the environment variable `OSC_ACCESS_TOKEN`.

```bash
% export OSC_ACCESS_TOKEN=<access-token-copied-above>
```

### NodeJS example application

As an example we will build a NodeJS application that uses an open web service to store application configurations. Setup your Node/Typescript project and install the Typescript client SDK.

```bash
% npm install --save @osaas/client-services
```

Create a main function that will read a config value and if not existing it will save a default.

```javascript
async function main() {
  const ctx = new Context();
  const service = await setup(ctx);
  console.log('Configuration UI available at:', service.url);
  let value = await readConfigVariable(service, 'foo');
  if (!value) {
    await saveConfigVariable(service, 'foo', 'default');
    value = await readConfigVariable(service, 'foo');
  }
  console.log(`Config value: ${value}`);
}
```

Let us go through in more detail what above does.

This line will read the `OSC_ACCESS_TOKEN` environment variable from your shell and create a context for accessing the Eyevinn Open Source Cloud platform.

```javascript
const ctx = new Context();
```

Then we will setup the open web services that we will need.

```javascript
const service = await setup(ctx);
```

In return we will get the open web service handling the configuration variables and a URL to the configuration service web user interface. In this web interface you can manage the values of the configurations.

```javascript
  let value = await readConfigVariable(service, 'foo');
  if (!value) {
    await saveConfigVariable(service, 'foo', 'default');
    value = await readConfigVariable(service, 'foo');
  }
  console.log(`Config value: ${value}`);
```

We try to read a variable called `foo` and if it does not exists we will create a variable with a default value. We then print the value to the console.

Now let us take a closer look at the function `setup()`.

In this function we create the open web service for managing configuration variables. An open web service created from the open source project App Config Svc available on [GitHub](https://github.com/Eyevinn/app-config-svc). This service requires a Redis database for storing and accessing the values.

For the database we will then create an instance of the Valkey.io open web service that provides a Redis compatible API. We obtain the IP and ports to this instance and creates a Redis URL that we provide the application config service we want to create.

```javascript
async function setup(ctx: Context) {
  const configServiceAccessToken = await ctx.getServiceAccessToken(
    'eyevinn-app-config-svc'
  );
  let configService: EyevinnAppConfigSvc = await getInstance(
    ctx,
    'eyevinn-app-config-svc',
    'example',
    configServiceAccessToken
  );
  if (!configService) {
    const valkeyInstance = await createValkeyIoValkeyInstance(ctx, {
      name: 'configstore'
    });
    const redisUrl = await getRedisUrlFromValkeyInstance(
      ctx,
      valkeyInstance.name
    );
    configService = await createEyevinnAppConfigSvcInstance(ctx, {
      name: 'example',
      RedisUrl: redisUrl
    });
  }
  return configService;
}
```

The functions to save and read configuration variables are written as followed. Basically just using the HTTP API that the configuration service provides for writing and reading variables.

```javascript
async function saveConfigVariable(service: EyevinnAppConfigSvc, key: string, value: string) {
  const url = new URL('/api/v1/config', service.url);
  const response = await fetch(url.toString(), {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ key, value })
  });
  if (!response.ok) {
    throw new Error(`Failed to save config: ${response.statusText}`);
  }
}

async function readConfigVariable(service: EyevinnAppConfigSvc, key: string) {
  const url = new URL(`/api/v1/config/${key}`, service.url);
  const response = await fetch(url.toString(), {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  });
  if (!response.ok) {
    return undefined;
  }
  const data = await response.json();
  return data.value;
}
```

This example shows you how you can integrate open web services easily in your applications and services. More examples are available in [this GitHub repository](https://github.com/EyevinnOSC/client-ts-examples).

## Build with AI Agents

If you have the OSC MCP server connected to Claude Code or Cursor, you can use the `setup-project` tool to scaffold a complete project in one step. The tool generates a project brief (`CLAUDE.md` / `AGENTS.md`), creates a Gitea repository on OSC, bootstraps an agent team, and returns sync instructions so you can start working immediately.

Before using this feature, connect Claude Code or Cursor to the OSC MCP server. See [Enable OSC with AI Agents](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Enable-OSC-with-AI-agents.html) for setup instructions, and [MCP Connection Troubleshooting](https://docs.osaas.io/osaas.wiki/MCP-Connection-Troubleshooting.html) if you run into issues.

### Example prompts

Once the MCP server is connected, paste one of these prompts into Claude Code or Cursor to get started.

**Task management API with a database and cache:**

```
Help me build a task management API with PostgreSQL and Valkey using OSC services
```

This will scaffold a project with a PostgreSQL instance for persistence and a Valkey instance for caching or session storage. The generated brief includes the OSC service IDs, connection details, and suggested project structure.

**Video processing pipeline:**

```
Set up a video processing pipeline with FFmpeg and S3 sync on OSC
```

This will scaffold a project around the FFmpeg service for transcoding and the S3 Sync service for moving output files to object storage. The generated brief describes the pipeline stages and how the services connect.

**REST API with a relational database:**

```
Create a REST API with a MariaDB database and deploy it to OSC
```

This will scaffold a project with a MariaDB instance and provide a project brief covering the database connection, suggested API structure, and deployment steps for My Apps.

### What the tool sets up

After running any of these prompts, the agent will:

1. Generate a `CLAUDE.md` or `AGENTS.md` project brief tailored to the services you described
2. Create a Gitea repository in your OSC account to host the project
3. Bootstrap an agent team configured for the project
4. Return sync instructions so you can clone the repo and start building

You can then continue the conversation to refine the project structure, add more services, or ask the agent to begin implementation.

## Reference

- [Environment Variables](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Environment-Variables.html) — Complete reference for environment variables available in OSC deployments
- [Act on Behalf of a User (OAuth)](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Act-on-Behalf-of-a-User.html) — Build apps that authenticate OSC users and call platform APIs in their own workspace