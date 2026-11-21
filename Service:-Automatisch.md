# Automatisch

[Automatisch](https://app.osaas.io/dashboard/service/automatisch-automatisch) (serviceId `automatisch-automatisch`) is an open source business automation tool that connects services such as Twitter and Slack, and [many more](https://automatisch.io/docs/guide/available-apps), into automated workflows (flows). No programming knowledge is needed. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance that needs a PostgreSQL database and a Redis-compatible store.

## What it can do
* Build flows that connect apps and automate business processes without writing code.
* Keep control of your data by running the automation tool yourself instead of using a hosted automation service.
* Use a PostgreSQL database for its data and a Valkey (Redis-compatible) store for its queues.

## Creating an instance
Create the dependencies first and confirm they are running:

1. PostgreSQL: serviceId `birme-osc-postgresql` (see [PostgreSQL](https://docs.osaas.io/osaas.wiki/Service%3A-PostgreSQL.html)). The earlier version of this guide used these options: `name` `automatisch`, `PostgresPassword` `{{secrets.dbpassword}}`, `PostgresUser` `automatisch`, `PostgresDb` `automatisch`. Create the secret `dbpassword` first with `create-service-secret`.
2. Valkey: serviceId `valkey-io-valkey` (see [Valkey](https://docs.osaas.io/osaas.wiki/Service%3A-Valkey.html)).

Use `describe-service-instance` on both to read their address and port. Build the URLs `postgres://automatisch:<db-password>@<host>:<port>/automatisch` and `redis://<host>:<port>`. Store the Postgres URL as a service secret (for example `psql`) with `create-service-secret` on serviceId `automatisch-automatisch`.

Then call `create-service-instance` with `serviceId: "automatisch-automatisch"`:

```json
{
  "name": "guide",
  "RedisUrl": "redis://<valkey-host>:<valkey-port>",
  "PostgresUrl": "{{secrets.psql}}"
}
```

Wait for the instance to be running (`wait-for-service-ready`) and use `describe-service-instance` to find its URL. Log in with the default `user@automatisch.io` and password `sample`, and change both from the settings page right away.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric, at most 20 characters. |
| RedisUrl | Yes | string, sensitive | Redis server address as `redis://host:port`, for example `redis://redis.example.com:6379`. Sets `REDIS_URL`. The OSC entrypoint splits it into `REDIS_HOST` and `REDIS_PORT`, so credentials and a database path are not supported. Defaults to localhost:6379 if unset. |
| PostgresUrl | Yes | string, sensitive | PostgreSQL connection URL as `postgres://username:password@host:port/database`, for example `postgres://automatisch:secret@db.example.com:5432/automatisch`. Sets `POSTGRES_URL`. The OSC entrypoint splits it into the `POSTGRES_*` variables Automatisch reads. |

`RedisUrl` and `PostgresUrl` are sensitive. Store them as service secrets and pass them as `{{secrets.NAME}}`; a reference must be the whole field value. Changing a secret later does not restart a running instance.

## Using the instance
Open the instance URL and log in. To get started with a flow, follow the Automatisch guide on [creating a flow](https://automatisch.io/docs/guide/create-flow).

## Resources
* [Automatisch on GitHub](https://github.com/automatisch/automatisch)
* [Available apps](https://automatisch.io/docs/guide/available-apps)
* [Working with Secrets](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html)
