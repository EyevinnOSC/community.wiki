# Getting Started

[VMAF Studio](https://app.osaas.io/dashboard/service/ablindberg-osc-vmaf-studio) is a web-based interface for running [VMAF](https://github.com/Netflix/vmaf) (Video Multi-Method Assessment Fusion) video quality analysis on OSC. It connects to the [EasyVMAF](https://docs.osaas.io/osaas.wiki/Service%3A-EasyVMAF.html) service to compare a reference video against a transcoded version and compute a perceptual quality score.

VMAF is Netflix's open source quality metric, widely used to validate encoded renditions before publishing to end-users. A score of 100 indicates the distorted video is perceptually identical to the source.

## Prerequisites

- An OSC account ([sign up here](https://app.osaas.io/))
- Your OSC personal access token (created on the [API Access](https://app.osaas.io/dashboard/profile/api) page, see [Finding Your API Token](https://docs.osaas.io/osaas.wiki/MCP-Connection-Troubleshooting.html#finding-your-api-token)); VMAF Studio uses it to call the EasyVMAF service on your behalf
- Video files accessible via a URL or stored in a MinIO bucket on OSC

## Step 1: Create a VMAF Studio instance

### Via web console

1. Go to [app.osaas.io/dashboard/service/ablindberg-osc-vmaf-studio](https://app.osaas.io/dashboard/service/ablindberg-osc-vmaf-studio)
2. Click **Create studio**
3. Fill in the fields:

| Field | Description |
|---|---|
| **name** | A short identifier for the instance, e.g. `myvmaf` |
| **oscAccessToken** | Your OSC personal access token. Used server-side only — never sent to the browser |

4. Click **Create** and wait for the instance to show status **Running**

### Via CLI

Store your token as a service secret first:

```bash
npx -y @osaas/cli secret set vmafstudio osctoken <your-personal-access-token>
```

Then create the instance:

```bash
npx -y @osaas/cli create ablindberg-osc-vmaf-studio myvmaf \
  -o oscAccessToken="{{secrets.osctoken}}"
```

## Step 2: Run a quality analysis

Open the VMAF Studio URL in your browser. The UI lets you:

1. Enter the URL of a **reference** video (the original, uncompressed or high-quality source)
2. Enter the URL of a **distorted** video (the transcoded rendition to evaluate)
3. Click **Analyze** to start the job

VMAF Studio submits the job to EasyVMAF, polls for completion, and displays the aggregate VMAF score and per-frame score chart when ready.

## Interpreting results

| Score range | Interpretation |
|---|---|
| 95–100 | Excellent — visually transparent |
| 85–94 | Good — suitable for most streaming delivery |
| 70–84 | Acceptable — noticeable quality loss on large screens |
| < 70 | Poor — visible artefacts, consider re-encoding |

## Resources

- [VMAF Studio on GitHub](https://github.com/Eyevinn/osc-vmaf-studio)
- [Netflix VMAF on GitHub](https://github.com/Netflix/vmaf) — upstream quality metric
- [Service: EasyVMAF](https://docs.osaas.io/osaas.wiki/Service%3A-EasyVMAF.html) — batch VMAF analysis via S3
