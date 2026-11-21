# Option Insights

[Option Insights](https://app.osaas.io/dashboard/service/psumiya-option-insights) (serviceId `psumiya-option-insights`) is an open-source trading analytics tool that turns options trading data into visual dashboards. It is a long-running service instance. License: Apache-2.0.

## What it can do
* Visualize options trading performance, track trends and analyse strategies in a browser dashboard.
* Run entirely in your browser: no data leaves your device, which suits privacy-conscious traders.

## Creating an instance
Create the instance with `create-service-instance` using `serviceId: "psumiya-option-insights"`. The instance name must be alphanumeric and at most 20 characters. It has no dependencies on other OSC services.

```json
{ "name": "mytrading" }
```

Wait for the instance with `wait-for-service-ready` and get its URL with `describe-service-instance`.

With the OSC CLI:

```bash
osc create psumiya-option-insights mytrading
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric, at most 20 characters. |

The service has no other options.

## Using the instance
Open the instance URL in a browser and import your trading data to start visualizing performance, tracking trends and analysing strategies.

## Resources
* [Option Insights on GitHub](https://github.com/psumiya/option-insights)
