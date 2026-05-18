# Getting Started

TAMS Gateway is an open source REST API gateway that implements the [Time-addressable Media Store (TAMS)](https://github.com/bbc/tams) specification. TAMS defines a standard way to store and retrieve segmented media flows using time-based addressing — each media segment is indexed by its start time, making it easy to seek, splice, and replay content without scanning entire files. Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/eyevinn-tams-gateway), TAMS Gateway combines a CouchDB metadata store with S3-compatible object storage to give your applications a standards-compliant media index API. This tutorial walks you through the steps to get started.

## Prerequisites

* If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)
* A paid OSC plan (required for database services)

## Step 1: Create a CouchDB database

TAMS Gateway uses CouchDB to store the media flow index. Navigate to the [CouchDB service in the Eyevinn OSC web console](https://app.osaas.io/dashboard/service/apache-couchdb). Click **Create couchdb** and enter a name and admin password for the instance.

Once running, note the instance URL — the connection string will be in the form:
`http://admin:<password>@<IP>:<PORT>`

## Step 2: Set up S3-compatible storage

TAMS Gateway stores media segments in S3-compatible object storage. You can use AWS S3 or an OSC-managed MinIO instance.

**To use MinIO on OSC:**
1. Navigate to the [MinIO service](https://app.osaas.io/dashboard/service/minio-minio) and create an instance.
2. Note the endpoint URL, access key ID, and secret access key from the instance details.

## Step 3: Store credentials as secrets

Navigate to the [TAMS Gateway service](https://app.osaas.io/dashboard/service/eyevinn-tams-gateway). Go to the **Service Secrets** tab and create the following secrets:

* `dbpassword` — your CouchDB admin password
* `awskey` — your S3 access key ID
* `awssecret` — your S3 secret access key

## Step 4: Create the TAMS Gateway instance

Go to **My tams-gateways** and click **Create tams-gateway**. Fill in:

* **Name**: a name for your instance (alphanumeric and underscores only)
* **DbUrl**: the CouchDB connection URL (e.g. `http://admin:{{secrets.dbpassword}}@<IP>:<PORT>`)
* **DbUsername**: `admin`
* **DbPassword**: `{{secrets.dbpassword}}`
* **AwsAccessKeyId**: `{{secrets.awskey}}`
* **AwsSecretAccessKey**: `{{secrets.awssecret}}`
* **S3EndpointUrl** *(optional)*: endpoint URL for non-AWS S3 storage (e.g. your MinIO URL)

Click the instance card when the status is green and running. The TAMS API is available at the instance URL on port 8000.

## Step 5: Use the TAMS API

The TAMS Gateway exposes the standard TAMS REST API. Register a media flow and ingest segments:

```bash
# Register a new flow
curl -X POST https://<instance-url>/flows \
  -H "Content-Type: application/json" \
  -d '{"label": "my-stream", "codec": "video/mp4"}'

# List registered flows
curl https://<instance-url>/flows
```

Refer to the [TAMS API specification](https://bbc.github.io/tams/) for the full endpoint reference.

## CLI usage

```bash
osc create eyevinn-tams-gateway mygw \
  -o DbUrl="http://admin:mypassword@<IP>:<PORT>" \
  -o DbUsername="admin" \
  -o DbPassword="mypassword" \
  -o AwsAccessKeyId="myaccesskey" \
  -o AwsSecretAccessKey="mysecretkey" \
  -o S3EndpointUrl="https://<minio-url>"
```

## Resources

* [TAMS Gateway on GitHub](https://github.com/eyevinn/tams-gateway)
* [BBC TAMS Specification](https://github.com/bbc/tams)
* [TAMS API Reference](https://bbc.github.io/tams/)
