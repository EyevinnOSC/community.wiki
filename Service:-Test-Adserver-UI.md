# Test Adserver UI

[Test Adserver UI](https://app.osaas.io/dashboard/service/ablindberg-adserver-frontend) (serviceId `ablindberg-adserver-frontend`) is a React web frontend for the [Eyevinn Test Adserver](https://docs.osaas.io/osaas.wiki/Service%3A-Test-Adserver.html). In Eyevinn Open Source Cloud (OSC) it is a long-running service instance. Source: [ABLindberg/adserver-frontend](https://github.com/ABLindberg/adserver-frontend).

## What it can do
* Browse ad sessions and inspect VAST/VMAP ad responses visually, instead of building VAST requests and reading raw XML through the Swagger page.
* Check which tracking events fired for each ad session.
* View analytics in real time.

## Creating an instance
Create a running [Test Adserver](https://docs.osaas.io/osaas.wiki/Service%3A-Test-Adserver.html) instance first (see its page for its serviceId and options). Then call `create-service-instance` with `serviceId: "ablindberg-adserver-frontend"`:

```json
{ "name": "myui" }
```

Wait for the instance to be running (`wait-for-service-ready`) and use `describe-service-instance` to get the UI URL.

CLI equivalent:

```bash
osc create ablindberg-adserver-frontend myui
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric, at most 20 characters. |

The service has no other options. The Test Adserver it talks to is entered in the UI, not as an option.

## Using the instance
Open the UI and enter the base URL of your Test Adserver instance, which has the form `https://<tenant>-<name>.eyevinn-test-adserver.auto.prod-se.osaas.io` (use `describe-service-instance` on the Test Adserver for the exact URL). You can then browse sessions, inspect VAST responses and review tracking events.

## Resources
* [Test Adserver on GitHub](https://github.com/Eyevinn/test-adserver)
* [Test Adserver guide on OSC](https://docs.osaas.io/osaas.wiki/Service%3A-Test-Adserver.html)
