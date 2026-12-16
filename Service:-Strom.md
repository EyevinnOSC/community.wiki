# Strom

The Strom block (`eyevinn-strom`) on Liivo Cloud runs [Strom](https://github.com/Eyevinn/strom), an open source GStreamer-based GUI and flow engine with a visual, web-based editor for building and managing streaming media pipelines. It is a long-running instance with up to 10 GiB of storage and an NVIDIA GPU on the node it runs on. License: Apache-2.0.

> **Every instance needs an `ApiKey`.** The option is required, because the instance is reachable without the Liivo Cloud sign-in and Strom has no login of its own unless you configure one. Anyone who knows the instance URL and does not have the key is turned away.

## What it can do
* Wire together sources, filters, encoders, muxers and outputs in a visual editor without writing GStreamer command lines.
* Use WebRTC WHIP Output and WHEP Input/Output blocks for real-time streaming.
* Prototype live encoding and distribution workflows.
* Manage flows through a REST API.
* Store flows in a local JSON file (default) or in PostgreSQL for persistent storage shared across instances.

## Creating an instance
Strom has no required dependencies, but each instance should have authentication (see below). PostgreSQL is optional: by default Strom stores flows in a local JSON file; for production use or to share flows across instances, connect a PostgreSQL database.

1. Optional: create a PostgreSQL instance (`birme-osc-postgresql`, see [PostgreSQL](https://docs.osaas.io/osaas.wiki/Service%3A-PostgreSQL.html)) with `create-service-instance`, giving a name and `PostgresPassword`, and wait until it runs. Read the IP and port with `describe-service-instance`. The URI is `postgresql://postgres:<password>@<IP>:<PORT>/strom`. Because it embeds the password, store it as a service secret with `create-service-secret` (`serviceId: "eyevinn-strom"`, for example name `dburl`).
2. Create the Strom instance with `create-service-instance` using `serviceId: "eyevinn-strom"`. The instance name must be alphanumeric (underscores allowed) and at most 20 characters.

Store a long random string (for example from `openssl rand -hex 32`) as a service secret, for example `stromkey`. A minimal instance with API key authentication and JSON file storage:

```json
{ "name": "mystrom", "ApiKey": "{{secrets.stromkey}}" }
```

With PostgreSQL:

```json
{ "name": "mystrom", "ApiKey": "{{secrets.stromkey}}", "DatabaseUrl": "{{secrets.dburl}}" }
```

For a login to the web editor in addition to the API key, set `AdminUser` and `AdminPasswordHash` as well. Create the hash with `docker run --rm -it eyevinntechnology/strom:latest /app/strom hash-password`, which gives a bcrypt hash starting with `$2b$`, and store it as a service secret.

3. Verify with `wait-for-service-ready` or `get-instance-status`, then read the URL with `describe-service-instance`.

OSC CLI example:

```bash
# Without a database (JSON file storage)
osc create eyevinn-strom mystrom

# With PostgreSQL backend
osc create eyevinn-strom mystrom \
  -o DatabaseUrl="postgresql://postgres:mypassword@<IP>:<PORT>/strom"
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Letters, digits and underscore only; on OSC at most 20 characters. |
| DatabaseUrl | No | string, sensitive | PostgreSQL connection URL for storing flows and blocks, for example `postgresql://user:pass@host:5432/strom`. When set, Strom uses PostgreSQL instead of JSON file storage, runs schema migrations on startup, and several isolated instances can share one PostgreSQL server. Contains a password, so store as a secret and pass as `{{secrets.NAME}}`. |
| IceServers | No | string, sensitive | Comma-separated STUN and TURN servers for WebRTC connections used by WHIP and WHEP blocks, for example `stun:stun.example.com:3478,turn:user:password@turn.example.com:3478`. Needed especially when clients are behind NAT or firewalls. Without it Strom uses a public STUN server. |
| ApiKey | Yes | string, sensitive | Secret token that API clients send as `Authorization: Bearer <key>`. Use a long random string, stored as a service secret. |
| AdminUser | No | string | Username for the web login, in addition to `ApiKey`. Set together with `AdminPasswordHash`. |
| AdminPasswordHash | No | string, sensitive | bcrypt hash of the password for `AdminUser`. |
| SrtRelayPublic | No | string | Public SRT address of an SRT relay as `host:port` over UDP, for example `srt.example.com:9000`. Strom cannot take inbound UDP, so SRT blocks reach the outside through this relay. Leave empty to run without a relay. |
| SrtRelayInternal | No | string | Address, as `host:port`, that Strom itself uses to reach the relay when they share a network. Never shown to clients. Needs `SrtRelayPublic`. Leave empty to use the public address. |
| IceTransportPolicy | No | string | `all` (Strom's default) or `relay`, applied to every WebRTC block that does not set its own (upstream `STROM_SERVER_ICE_TRANSPORT_POLICY`). A Strom block cannot accept inbound UDP, so WebRTC out of it only works through a TURN relay such as the uTURN block; with `all`, outputs can reconnect repeatedly. Set `relay` to force all media through the relay configured in `IceServers`. |

A `{{secrets.NAME}}` reference must be the whole field value. Overwriting a secret does not restart a running instance.

### PostgreSQL options (`birme-osc-postgresql`)

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Instance name, at most 20 characters. |
| PostgresPassword | Yes | string, sensitive | Password for the PostgreSQL superuser. Example: `{{secrets.postgrespwd}}`. |
| PostgresUser | No | string | Superuser name; `postgres` if not provided. |
| PostgresDb | No | string | Name of the default database created at first start; the user name if not specified. Create or name a database `strom` to match the URI above. |
| PostgresInitDbArgs | No | string | Extra arguments passed to `initdb` when the cluster is initialized. |
| PostgresInitDbSql | No | string | SQL executed during database initialization. |

## Using the instance
Open the instance URL. The visual editor shows a canvas where you:

1. Click Add block to add a source, filter, encoder, muxer or output block.
2. Connect blocks by dragging from an output pad to an input pad.
3. Click Start to launch the pipeline and monitor it in real time.

For a simple test pipeline, add a `videotestsrc` source and connect it to an `autovideosink` output, then click Start.

Strom exposes a REST API for managing pipelines. Send the API key on every call; a call without a valid key gets `401`:

```bash
# List all flows
curl -H "Authorization: Bearer $KEY" https://<your-instance-url>/api/flows

# Start a flow by ID
curl -X POST -H "Authorization: Bearer $KEY" https://<your-instance-url>/api/flows/<flow-id>/start
```

The interactive API documentation is at `/swagger-ui/` on the instance URL and needs the key as well.

## SRT relay

Strom on Liivo Cloud cannot take inbound UDP, so an SRT block cannot be dialed directly. Instead the block uses an SRT relay, for example an SRT Splice block, that the internet can reach. Strom dials the relay, the outside party dials the relay too, and the relay pairs them by a stream id.

1. Run a relay and note the host and UDP port the internet reaches it on.
2. Set `SrtRelayPublic` on the Strom instance to that address, for example `srt.example.com:9000`. Set `SrtRelayInternal` only when Strom and the relay share a network, so that Strom's own traffic does not go out and back in.
3. In a flow, give the SRT block the address `srt+relay://<stream-id>`. The outside party dials `srt://<SrtRelayPublic>?streamid=<stream-id>`. The block's properties panel and the Links page show the address to share.

The stream id is the only thing that pairs the two sides, so use a passphrase on the block. Give `SrtRelayPublic` and `SrtRelayInternal` as IPv4 addresses or names that resolve to IPv4 (the relay is IPv4-only today). A relay pairs one sender with one receiver per stream id.

## Limitations
* Storage is limited to 10 GiB per instance.
* With the default JSON file storage, flows are not shared across instances; use PostgreSQL for that.
* The instance is protected by Strom's own authentication only, so keep the `ApiKey` secret and rotate it if it leaks.
* Every instance is placed on a GPU node and uses one GPU. The start log shows an NVIDIA L4 with the driver loaded; hardware encoding and decoding in your own flows has not been tested on Liivo Cloud.
* Not tested on Liivo Cloud: the web login, PostgreSQL storage, TURN and ICE servers, WHIP and WHEP streaming, SRT relays, and running flows end to end.

## Resources
* [Strom on GitHub](https://github.com/Eyevinn/strom)
* [GStreamer Documentation](https://gstreamer.freedesktop.org/documentation/)
* [Strom Local Setup Guide](https://github.com/EyevinnOSC/community/wiki/User-Guide:-Strom-Local-Setup), self-hosted deployment with Docker, GPU, and authentication
