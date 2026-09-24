# Getting Started

Encore Transfer is an open source worker service from [Eyevinn Technology](https://github.com/Eyevinn/encore-transfer) that listens for completed [SVT Encore](https://app.osaas.io/dashboard/service/encore) transcoding jobs and transfers the output files to a destination — typically an S3-compatible object store or an OSC storage bucket. It is the final stage in a complete Encore-based transcoding pipeline. Available in [Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/eyevinn-encore-transfer).

## Prerequisites

- If you have not already done so, [sign up for an OSC account](https://app.osaas.io).
- A running [SVT Encore](https://app.osaas.io/dashboard/service/encore) instance for transcoding.
- A [Valkey](https://app.osaas.io/dashboard/service/valkey-io-valkey) instance to use as the job queue (shared with your Encore instance).
- An OSC access token (create one on the [API Access](https://app.osaas.io/dashboard/profile/api) page, see [Finding Your API Token](https://docs.osaas.io/osaas.wiki/MCP-Connection-Troubleshooting.html#finding-your-api-token)).
- A destination URL for the transferred files (S3 bucket or OSC storage).

## Step 1: Store credentials as secrets

Navigate to the [Encore Transfer service](https://app.osaas.io/dashboard/service/eyevinn-encore-transfer), open the **Service Secrets** tab, and create secrets for any sensitive values:

- `oscat` — your OSC access token
- `awsaccesskeyid` — AWS S3 access key ID (if transferring to AWS S3)
- `awssecretaccesskey` — AWS S3 secret access key (if transferring to AWS S3)

## Step 2: Create a Valkey queue instance

If you do not already have a Valkey instance shared with your Encore deployment, create one:

1. Navigate to the [Valkey service](https://app.osaas.io/dashboard/service/valkey-io-valkey).
2. Click **Create valkey** and enter a name (e.g., `encorequeue`).
3. Wait for the instance to reach **Running** status.
4. Note the **External IP** and **External Port** to construct the Redis URL: `redis://<IP>:<PORT>`.

## Step 3: Create the Encore Transfer instance

Click **Create encore-transfer** and fill in:

| Field | Description | Example |
|---|---|---|
| **Name** | Name for this worker instance | `my-transfer` |
| **RedisUrl** | Redis URL for the shared Encore job queue | `redis://172.232.131.169:12345` |
| **RedisQueue** | Queue name (optional, defaults to the Encore default queue) | `encore-jobs` |
| **Output** | Destination URL for transferred files | `s3://my-bucket/output/` |
| **OscAccessToken** | OSC access token | `{{secrets.oscat}}` |
| **AwsAccessKeyIdSecret** | S3 access key ID (optional) | `{{secrets.awsaccesskeyid}}` |
| **AwsSecretAccessKeySecret** | S3 secret access key (optional) | `{{secrets.awssecretaccesskey}}` |

Click **Create** and the worker will start listening for completed Encore jobs on the queue.

## CLI Usage

```bash
npx -y @osaas/cli create eyevinn-encore-transfer my-transfer \
  -o RedisUrl="redis://172.232.131.169:12345" \
  -o Output="s3://my-bucket/output/" \
  -o OscAccessToken="{{secrets.oscat}}" \
  -o AwsAccessKeyIdSecret="{{secrets.awsaccesskeyid}}" \
  -o AwsSecretAccessKeySecret="{{secrets.awssecretaccesskey}}"
```

## Transcoding Pipeline Overview

A complete Encore pipeline in OSC consists of:

1. **[SVT Encore](https://app.osaas.io/dashboard/service/encore)** — transcodes video according to a profile
2. **[Valkey](https://app.osaas.io/dashboard/service/valkey-io-valkey)** — Redis-compatible queue connecting Encore to downstream workers
3. **Encore Transfer** — picks up completed jobs and moves output files to storage
4. **[Encore Packager](https://app.osaas.io/dashboard/service/eyevinn-encore-packager)** (optional) — packages transcoded files into HLS/DASH adaptive bitrate streams

## Resources

- [SVT Encore in OSC](https://app.osaas.io/dashboard/service/encore)
- [Encore Transfer on GitHub](https://github.com/Eyevinn/encore-transfer)
- [Encore Packager](https://app.osaas.io/dashboard/service/eyevinn-encore-packager) — HLS/DASH packaging for Encore output
- [Service: SVT Encore](https://docs.osaas.io/osaas.wiki/Service%3A-SVT-Encore.html)
