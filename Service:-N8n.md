# n8n

[n8n](https://app.osaas.io/dashboard/service/n8n-io-n8n) (serviceId `n8n-io-n8n`) is an open-source workflow automation platform that connects 400+ apps, builds AI-powered automations and runs custom code in a self-hosted environment. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance with up to 10 GiB of storage per instance.

## What it can do
* Build workflows with trigger nodes (HTTP webhooks, schedules, app events from Slack, GitHub, Gmail and more) and action nodes (transform data, call APIs, run JavaScript or Python code, query databases).
* Build AI workflows with nodes for OpenAI, Anthropic and other LLMs.
* Act as both an MCP client and an MCP server for AI agent workflows.
* Run code in separate task runner processes, authenticated with a runners token.

## Creating an instance
Create a PostgreSQL instance first (`birme-osc-postgresql`, see [PostgreSQL](https://docs.osaas.io/osaas.wiki/Service%3A-PostgreSQL.html)) and confirm it is running. Read its IP and port with `describe-service-instance`; the connection URL is `postgres://postgres:<password>@<IP>:<PORT>/postgres`. Store the URL as a service secret with `create-service-secret` (serviceId `n8n-io-n8n`, for example name `dburl`).

Then call `create-service-instance` with `serviceId: "n8n-io-n8n"`; the instance name must be alphanumeric and at most 20 characters.

```json
{ "name": "myn8n", "DatabaseUrl": "{{secrets.dburl}}" }
```

Leave `RunnersAuthToken` out to have the platform generate it. Verify with `wait-for-service-ready` or `get-instance-status`, and use `describe-service-instance` for the URL.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric, at most 20 characters. |
| DatabaseUrl | No | string | Connection URL of the database where n8n stores workflow data, execution history and credentials. Use a PostgreSQL URL such as `postgres://postgres:<password>@<IP>:<PORT>/postgres`. If omitted, n8n uses SQLite and data is lost on restart, so it is strongly recommended for production. In OSC this option is associated with the PostgreSQL service (`birme-osc-postgresql`). |
| RunnersAuthToken | Yes | string | Token that authenticates communication between the n8n main process and its task runners. The platform generates it automatically if left empty. |

Store the database URL as a service secret and pass it as `{{secrets.NAME}}`, which only works as the entire field value. Overwriting a secret does not restart a running instance.

## Using the instance
1. Open the instance URL. The first time, n8n prompts you to create an owner account with name, email and password. There are no default credentials; complete this step before sharing the URL with others.
2. Create a workflow with "New workflow" and add trigger, action and AI nodes.

CLI:

```bash
# First create a PostgreSQL database
npx @osaas/cli create birme-osc-postgresql mydb -o PostgresPassword="mypassword"

# Create the n8n instance (RunnersAuthToken is auto-generated)
npx @osaas/cli create n8n-io-n8n myn8n \
  -o DatabaseUrl="postgres://postgres:mypassword@<IP>:<PORT>/postgres"
```

## Limitations
* Storage is limited to 10 GiB per instance.
* Without `DatabaseUrl`, data is lost on restart.

## Resources
* [n8n documentation](https://docs.n8n.io/)
* [n8n integrations](https://n8n.io/integrations/)
* [n8n on GitHub](https://github.com/n8n-io/n8n)
