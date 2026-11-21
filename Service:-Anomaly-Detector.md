# Anomaly Detector

[Anomaly Detector](https://app.osaas.io/dashboard/service/olawalejuwonm-anomalydetector) (serviceId `olawalejuwonm-anomalydetector`) is an open-source video surveillance service that uses computer vision to detect anomalies in real time. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance. License: GPL-3.0.

## What it can do
* Process video feeds and detect unusual activity with computer vision.
* Reduce false alarms through intelligent filtering.
* Provide a web interface where you connect video sources and review flagged events.

## Creating an instance
Create the instance with `create-service-instance` using `serviceId: "olawalejuwonm-anomalydetector"` and a config object. The instance name must be alphanumeric and at most 20 characters. Anomaly Detector has no dependencies on other OSC services and no other options.

```json
{ "name": "mysurveillance" }
```

Wait for the instance to reach running state with `wait-for-service-ready` or `get-instance-status`, then use `describe-service-instance` to read the instance URL.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Letters, digits and underscore only (`^\w+$`); on OSC at most 20 characters. |

## Using the instance
Open the instance URL in a browser to reach the Anomaly Detector interface, connect your video sources and review flagged events.

OSC CLI example:

```bash
osc create olawalejuwonm-anomalydetector mysurveillance
```

## Resources
* [Anomaly Detector on GitHub](https://github.com/olawalejuwonm/anomalydetector)
* [OSC CLI](https://docs.osaas.io/osaas.wiki/User-Guide%3A-OSC-CLI.html)
