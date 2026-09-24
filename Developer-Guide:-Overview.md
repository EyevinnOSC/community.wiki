# Get started here!

Welcome to the developer documentation of Eyevinn Open Source Cloud! Our platform empowers developers and businesses to seamlessly integrate open source as web services into their applications and services. Build applications and solutions on these open web services to avoid being locked in to a single web services vendor. Whether you need a database to store your data, process and prepare video for online distribution, integrate with AI & ML services, a processing queue, a shared memory store, a CMS for a blog, a CRM system or a system for digital signing of documents, there is an open web service available that you can immediately create and use. We value the creators and developers of open source and that is why generated revenue is shared with the creators. 

This documentation serves as your foundational guide to integrating Eyevinn OSC web services seamlessly into your applications. 

## Start building

If you haven't done so already, you will need to signup with [Eyevinn Open Source Cloud](https://www.osaas.io) to get the personal access token to access available web services. Navigate to the [Web Console](https://app.osaas.io) and register with your email. Signup is free and on the free plan you have access to create one open web service at the time. Upgrade to startup or business plan gives you access to use more open web services at the same time. Create a workspace and you are good to go.

You can now obtain the access token from the [API Access](https://app.osaas.io/dashboard/profile/api) page in the web console (see [Finding Your API Token](https://docs.osaas.io/osaas.wiki/MCP-Connection-Troubleshooting.html#finding-your-api-token) for the full steps). Copy this and store in your shell's environment in the environment variable `OSC_ACCESS_TOKEN`.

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

## AI-Assisted Project Setup

You can use Claude Code or Cursor with the OSC MCP server to scaffold a complete project from a plain-text description. Describe your idea in natural language and the `setup-project` tool creates a Gitea-hosted repository with a structured project brief and agent-team configuration. From there, Claude guides you through syncing the repo to your local working directory so you can start building immediately.

### Quick start

**Step 1:** Connect Claude Code or Cursor to the OSC MCP server at `mcp.osaas.io`. See [Enable OSC with AI agents](https://docs.osaas.io/osaas.wiki/User-Guide:-Enable-OSC-with-AI-agents.html) for setup instructions.

**Step 2:** Describe your project to Claude using one of the example prompts below. Claude will call `setup-project` on your behalf, scaffold the repository, and return instructions for syncing it locally.

### Example prompts

```
Help me build a task management API with a PostgreSQL database and Valkey for caching using OSC services. Set up the project and scaffold the repository.
```

```
I want to create a carpool matching web app. Use OSC services to provision the database and deploy the app. Set up the project for me.
```

```
Create a blog platform with a NoSQL database and an S3-compatible object store for media uploads using OSC services.
```

The `setup-project` tool creates a Gitea-hosted repository with a project brief and agent team configuration. Claude will guide you through the sync process to get started locally.

## Reference

- [Environment Variables](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Environment-Variables.html) — Complete reference for environment variables available in OSC deployments
- [Service Access Tokens](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Service-Access-Tokens.html) — How the OSC ingress gate works, how to obtain and refresh SATs, and how to call service instances from scripts and applications
- [Act on Behalf of a User (OAuth)](https://docs.osaas.io/osaas.wiki/Developer-Guide%3A-Act-on-Behalf-of-a-User.html) — Build apps that authenticate OSC users and call platform APIs in their own workspace