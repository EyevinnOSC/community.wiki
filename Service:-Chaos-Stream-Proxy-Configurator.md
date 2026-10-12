# Getting Started

The Chaos Stream Proxy Configurator is a web-based UI companion to the [Chaos Stream Proxy](https://docs.osaas.io/osaas.wiki/Service%3A-Chaos-Stream-Proxy.html), letting you configure and manage stream corruption rules through a browser interface instead of constructing query parameters by hand. Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/anderswassen-chaosproxy-config).

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/).
- You need a running Chaos Stream Proxy instance. Follow the [Chaos Stream Proxy guide](https://docs.osaas.io/osaas.wiki/Service%3A-Chaos-Stream-Proxy.html) to create one first.

## Step 1: Create a Chaos Stream Proxy Configurator instance

Navigate to the [Chaos Stream Proxy Configurator service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/anderswassen-chaosproxy-config) and click **Create chaosproxy-config**.

Enter a name for the instance (alphanumeric, no spaces) and click **Create**. Once the status turns green and shows **running**, click the instance card to open the configurator URL.

## Step 2: Connect to your Chaos Stream Proxy

In the configurator UI, enter the base URL of your Chaos Stream Proxy instance. The proxy URL follows the format:

```
https://<tenant>-<name>.eyevinn-chaos-stream-proxy.auto.prod-se.osaas.io
```

Use the interface to build corruption rules (delays, status codes, throttles, timeouts) and apply them to your target stream URL.

## CLI usage

```bash
osc create anderswassen-chaosproxy-config myconfig
```

## Resources

- [Chaos Stream Proxy on GitHub](https://github.com/Eyevinn/chaos-stream-proxy)
- [Chaos Stream Proxy guide on OSC](https://docs.osaas.io/osaas.wiki/Service%3A-Chaos-Stream-Proxy.html)
