# Chaos Stream Proxy Configurator

[Chaos Stream Proxy Configurator](https://app.osaas.io/dashboard/service/anderswassen-chaosproxy-config) (serviceId `anderswassen-chaosproxy-config`) is a web-based UI companion to the [Chaos Stream Proxy](https://docs.osaas.io/osaas.wiki/Service%3A-Chaos-Stream-Proxy.html). It lets you configure and manage stream corruption rules in a browser instead of constructing query parameters by hand. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance. License: Apache-2.0. Source: [anderswassen/chaosproxy-config](https://github.com/anderswassen/chaosproxy-config).

## What it can do
* Build corruption rules (delays, status codes, throttles, timeouts) for HLS streams in a UI.
* Apply the rules to a target stream URL through a Chaos Stream Proxy instance.

## Creating an instance
You need a running Chaos Stream Proxy instance; see the [Chaos Stream Proxy guide](https://docs.osaas.io/osaas.wiki/Service%3A-Chaos-Stream-Proxy.html) and confirm it is running first. Then call `create-service-instance` with `serviceId: "anderswassen-chaosproxy-config"`. The instance name must be alphanumeric and at most 20 characters.

```json
{ "name": "myconfig" }
```

Wait with `wait-for-service-ready` (or `get-instance-status`) and read the configurator URL with `describe-service-instance`.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric/underscore only, at most 20 characters. |

The service has no other options and no secrets.

## Using the instance
Open the configurator URL and enter the base URL of your Chaos Stream Proxy instance. The proxy URL follows the format:

```
https://<tenant>-<name>.eyevinn-chaos-stream-proxy.auto.prod-se.osaas.io
```

Use the interface to build corruption rules and apply them to your target stream URL.

## CLI usage
```bash
osc create anderswassen-chaosproxy-config myconfig
```

## Resources
* [Chaos Stream Proxy on GitHub](https://github.com/Eyevinn/chaos-stream-proxy)
* [Chaos Stream Proxy guide on OSC](https://docs.osaas.io/osaas.wiki/Service%3A-Chaos-Stream-Proxy.html)
