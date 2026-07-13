# Getting Started

[Anomaly Detector](https://app.osaas.io/dashboard/service/olawalejuwonm-anomalydetector) is an open-source video surveillance service that uses computer vision to detect anomalies in real time. It processes video feeds and surfaces unusual activity while reducing false alarms through intelligent filtering.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)

## Step 1: Create an Anomaly Detector instance

Navigate to the [Anomaly Detector service page](https://app.osaas.io/dashboard/service/olawalejuwonm-anomalydetector) and click **Create anomalydetector**. Fill in:

- **Name**: a unique name for your instance (alphanumeric only, e.g. `mysurveillance`)

Click **Create** and wait for the status indicator to turn green.

## Step 2: Open the dashboard

Click the instance URL to open the Anomaly Detector interface. From here you can connect your video sources and review flagged events.

## CLI usage

```bash
osc create olawalejuwonm-anomalydetector mysurveillance
```

## Resources

- [Anomaly Detector on GitHub](https://github.com/olawalejuwonm/anomalydetector)
