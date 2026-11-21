# MPD Stream Monitor

[MPD Stream Monitor](https://app.osaas.io/dashboard/service/eyevinn-dash-monitor) (serviceId `eyevinn-dash-monitor`) continuously monitors MPEG-DASH live streams for manifest errors and inconsistencies. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance. License: MIT. For HLS streams see [Service: HLS Stream Monitor](https://docs.osaas.io/osaas.wiki/Service%3A-HLS-Stream-Monitor.html).

## What it can do
* Monitor one or more DASH live streams, added and removed through a REST API.
* Check on each stream: MPD fetch success, XML validity, period continuity, publish time progression, staleness detection, segment timeline gaps, codec and bitrate validity, and time shift buffer depth.
* Expose a Prometheus-compatible (OpenMetrics) metrics endpoint for integration with Grafana dashboards.
* Provide Swagger API documentation for its REST API.

## Creating an instance
MPD Stream Monitor has no dependencies on other OSC services. Create it with `create-service-instance`, `serviceId: "eyevinn-dash-monitor"`:

```json
{ "name": "mymonitor" }
```

Use `wait-for-service-ready` or `get-instance-status` to confirm it is running, then `describe-service-instance` for the instance URL. With the OSC CLI:

```bash
export OSC_ACCESS_TOKEN=<your-personal-access-token>
npx -y @osaas/cli create eyevinn-dash-monitor mymonitor
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric, at most 20 characters. |
| nodeEnv | No | string | Runtime environment mode of the service (Node.js `NODE_ENV`), which can affect logging and error handling. The default is `development`. |

## Using the instance
Register a DASH stream through the REST API. `stale_limit` (milliseconds) controls how long a manifest can go without updating before the monitor reports a staleness error. Several streams can be registered in one request by listing them in the `streams` array.

```bash
curl -X POST https://mymonitor.eyevinn-dash-monitor.auto.prod-se.osaas.io/monitor \
  -H "Content-Type: application/json" \
  -d '{
    "streams": ["https://example.com/live/stream.mpd"],
    "stale_limit": 8000,
    "monitor_interval": 3000
  }'
```

Read current stream health in OpenMetrics format, with per-stream error counts and status indicators:

```bash
curl https://mymonitor.eyevinn-dash-monitor.auto.prod-se.osaas.io/metrics
```

To scrape with Prometheus, add a scrape config pointing at the instance:

```yaml
scrape_configs:
  - job_name: 'dash-monitor'
    static_configs:
      - targets: ['mymonitor.eyevinn-dash-monitor.auto.prod-se.osaas.io']
```

The [HLS Stream Monitor](https://docs.osaas.io/osaas.wiki/Service%3A-HLS-Stream-Monitor.html) page has a complete Prometheus and Grafana walkthrough; the process is identical for DASH streams.

## Resources
* [DASH Stream Monitor on GitHub](https://github.com/Eyevinn/dash-monitor)
* [Service: HLS Stream Monitor](https://docs.osaas.io/osaas.wiki/Service%3A-HLS-Stream-Monitor.html)
* [Service: Grafana](https://docs.osaas.io/osaas.wiki/Service%3A-Grafana.html)
