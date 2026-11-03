# Getting Started

[Bucket Commander](https://app.osaas.io/dashboard/service/birme-bucket-commander) is a web-based S3 bucket browser for Eyevinn Open Source Cloud. It provides a dual-pane Norton Commander-style interface for navigating, uploading, and managing files across your OSC-managed storage buckets. No local tools or CLI setup required.

**Storage:** up to 10 GiB per instance.

## Prerequisites

- An [Eyevinn OSC account](https://app.osaas.io). If you have not already signed up, the Free plan gives you 100 one-time tokens to explore the platform, no credit card required.
- An OSC Personal Access Token. You can create one on the [API Access](https://app.osaas.io/dashboard/profile/api) page (see [Finding Your API Token](https://docs.osaas.io/osaas.wiki/MCP-Connection-Troubleshooting.html#finding-your-api-token)).

## Step 1: Store your access token as a secret

Navigate to the [Bucket Commander service](https://app.osaas.io/dashboard/service/birme-bucket-commander) and open the **Service Secrets** tab. Create a new secret named `osctoken` and paste in your OSC Personal Access Token.

> **Why a secret?** Storing the token as a secret keeps it out of your instance configuration and allows you to rotate it without recreating the instance.

## Step 2: Create a Bucket Commander instance

Go to the **My bucket-commanders** tab and click **Create bucket-commander**.

| Field | Value |
| --- | --- |
| **Name** | A name for this instance (alphanumeric) |
| **OscAccessToken** | `{{secrets.osctoken}}` |

When the instance status turns green, click on its card to open the Bucket Commander interface.

## Using Bucket Commander

The dual-pane interface lets you navigate your OSC storage buckets in both panels. Use the toolbar to:

- Browse and navigate directories
- Upload and download files
- Copy and move files between buckets or paths
- Delete files

Credentials are stored in the browser session — they are never sent to any third-party service.

## CLI Usage

```bash
osc create birme-bucket-commander mybrowser \
  -o OscAccessToken="{{secrets.osctoken}}"
```

## Resources

- [OSC Personal Access Tokens](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html)
- [MinIO on OSC](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html)
