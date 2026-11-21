# S3 Sync

[S3 Sync](https://app.osaas.io/dashboard/service/eyevinn-s3-sync) (serviceId `eyevinn-s3-sync`) syncs files from one S3 bucket to another without downloading all files and uploading them again by hand. In Eyevinn Open Source Cloud (OSC) it is a **job** service: it runs once to completion rather than as a long-running instance. License: MIT. Source: [Eyevinn/s3-sync](https://github.com/Eyevinn/s3-sync).

## What it can do
* Sync a directory (prefix) from a source bucket to a destination bucket, or copy a single object with `--single-file`.
* Handle large files: files larger than 500MB are processed with multipart uploads in 100MB chunks, with progress logging; smaller files use a traditional copy.
* Use temporary AWS credentials (session tokens, for example from AWS STS).
* Sync across AWS regions and to or from S3-compatible storage such as MinIO through custom endpoints.

## Creating an instance
You need a source bucket and a destination bucket, with credentials for each. Store the credentials as service secrets with `create-service-secret` (serviceId `eyevinn-s3-sync`), for example `sourceaccesskey`, `sourcesecretkey`, `destaccesskey`, `destsecretkey`. For AWS buckets the access key is the `AWS_ACCESS_KEY_ID` and the secret key the `AWS_SECRET_ACCESS_KEY`.

Create the job with `create-service-instance` and `serviceId: "eyevinn-s3-sync"`; the name must be alphanumeric and at most 20 characters.

```json
{
  "name": "guide1",
  "cmdLineArgs": "s3://source-bucket/files/ s3://dest-bucket/files/",
  "SourceAccessKey": "{{secrets.sourceaccesskey}}",
  "SourceSecretKey": "{{secrets.sourcesecretkey}}",
  "DestAccessKey": "{{secrets.destaccesskey}}",
  "DestSecretKey": "{{secrets.destsecretkey}}"
}
```

Add `SourceRegion`, `SourceEndpoint`, `DestRegion` or `DestEndpoint` when the buckets need them. Follow the job with `get-instance-status` and read its output with `get-logs-for-instance`. Remove a finished job with `delete-service-instance` before reusing its name.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the job. Alphanumeric, at most 20 characters. |
| cmdLineArgs | Yes | string | Source S3 URL followed by destination S3 URL, for example `s3://source-bucket/files/ s3://dest-bucket/files/`. Add `--single-file` to copy one object instead of syncing a directory, for example `s3://source/large-file.mp4 s3://dest/large-file.mp4 --single-file`. |
| SourceAccessKey | Yes | string, sensitive | Access key ID for the source bucket (`SOURCE_ACCESS_KEY`). |
| SourceSecretKey | Yes | string, sensitive | Secret access key for the source bucket (`SOURCE_SECRET_KEY`). |
| SourceRegion | No | string | Region of the source bucket, for example `eu-north-1` (`SOURCE_REGION`). Useful for cross-region sync. |
| SourceEndpoint | No | string | Endpoint URL of the source S3 service for S3-compatible storage such as MinIO, for example `https://minio.example.com` (`SOURCE_ENDPOINT`). |
| SourceSessionToken | No | string, sensitive | Session token, only needed when the source credentials are temporary (`SOURCE_SESSION_TOKEN`). |
| DestAccessKey | Yes | string, sensitive | Access key ID for the destination bucket (`DEST_ACCESS_KEY`). |
| DestSecretKey | Yes | string, sensitive | Secret access key for the destination bucket (`DEST_SECRET_KEY`). |
| DestRegion | No | string | Region of the destination bucket (`DEST_REGION`). |
| DestEndpoint | No | string | Endpoint URL of the destination S3 service for S3-compatible storage (`DEST_ENDPOINT`). |
| DestSessionToken | No | string, sensitive | Session token, only needed when the destination credentials are temporary (`DEST_SESSION_TOKEN`). |

Sensitive options should be stored as service secrets and passed as `{{secrets.NAME}}`, which only works as the entire field value.

## Using the instance
When the job has completed, verify the files in the destination bucket; the job logs show the transfer.

### Command-line tool
S3 Sync is also available as an npm package:

```bash
npm install -g @eyevinn/s3-sync
s3-sync <source-s3-url> <destination-s3-url> [options]
```

Options:
* Source: `--source-region`, `--source-endpoint`, `--source-access-key`, `--source-secret-key`, `--source-session-token`
* Destination: `--dest-region`, `--dest-endpoint`, `--dest-access-key`, `--dest-secret-key`, `--dest-session-token`
* Additional: `--staging-dir` (staging directory, default `/tmp/data`), `--single-file` (use copy instead of sync for one object), `--aws-cli-path` (full path to the AWS CLI, default `aws`)

All CLI options can also be set with environment variables, for example `SOURCE_ACCESS_KEY`.

## Resources
* [Set up a MinIO server instance](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html)
* [Web user interface for your storage (Filestash)](https://docs.osaas.io/osaas.wiki/Service%3A-Filestash.html)
* [S3 Sync on GitHub](https://github.com/Eyevinn/s3-sync)
