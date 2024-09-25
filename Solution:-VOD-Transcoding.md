# Getting started

This tutorial walks you through using an Open Source Cloud solution for creating VOD files for streaming and distributed through an S3 compatible object store.

This solution is based on the following open source projects made available as a service:

- [SVT Encore](https://app.osaas.io/dashboard/service/encore)
- [Valkey](https://app.osaas.io/dashboard/service/valkey-io-valkey)
- [Encore Callback Listener](https://app.osaas.io/dashboard/service/eyevinn-encore-callback-listener)
- [Encore Packager](https://app.osaas.io/dashboard/service/eyevinn-encore-packager)


![image](https://github.com/Eyevinn/osaas/assets/96189992/3d0bbc3b-4ce5-4684-9449-72f78dd7d047)


## Prerequisites

- If you have not already done so, sign up for an OSC account.
- 4 remaining services on your subscription plan or individually purchased the services included in this solution.
- S3 compatible object storage solution

## Step 1: Install CLI

You will be using the CLI to create the service instances for this solution.

1. If not already installed on your machine, download and install [NodeJS](https://nodejs.org/en/download/package-manager)
2. Install OSC CLI using NodeJS package manager
```bash
% npm install -g @osaas/cli
```
3. Verify that it is installed
```bash
% osc --version
0.12.0
```

## Step 2: Setup secrets
Go to the [web user interface](https://app.osaas.io/) and in the navigation menu on the left choose Settings. 
Click on the tab API and copy the Personal access token to the clipboard. Store this token in your terminal’s environment. 
Replace `<personal-access-token>` below with your token in the clipboard.

```bash
% export OSC_ACCESS_TOKEN=<personal-access-token>
```

Go back to the web user interface and navigate to the service called [Encore Packager](https://app.osaas.io/dashboard/service/eyevinn-encore-packager). Click on the tab Service Secrets and the button New Secret.
 
<img width="470" alt="Skärmavbild 2024-07-03 kl  14 50 20" src="https://github.com/Eyevinn/osaas/assets/7220788/2bc37381-e758-448f-81b2-f5c04f5a8c27">

Create a token called `osctoken` and here you paste the same token that you stored in your terminal. If the token is still in the clipboard you can just paste it in the Secret Value input field.

### AWS S3 Object Storage

For access to AWS S3 where the VOD files will be transferred you also need to store the AWS access key id and AWS secret access key as service secrets. Store the AWS Access Key Id in a service secret called `awsaccesskeyid` and the AWS Secret Access Key in a service secret called `awssecretaccesskey`.

### Akamai Object Storage

## Step 3: Create VOD processing pipeline

In the terminal run the following command and replace `<s3-output>` with the name of your S3 bucket where you want to transfer the result. The VOD files will be stored in the subfolder `/vod/` in this example.

```bash
% osc pipeline create s3://<s3-output>/vod/
```

When the pipeline is created you should have the following running. You can verify in the web user interface.

- Valkey store called packaging.
- Encore instance called node1.
- Encore callback listener called node1.
- Encore packager called packager.

## Step 4: Create a VOD file for streaming

We will use an example video available at https://testcontent.eyevinn.technology/mp4/stswe-tvplus-promo.mp4
Start the process by running this command in your terminal.

```bash
% osc pipeline transcode https://testcontent.eyevinn.technology/mp4/stswe-tvplus-promo.mp4
```

When the process if completed the VOD streaming package is available in the output folder `s3://<s3-output>/vod/`

# Access to source file on S3 bucket

## AWS S3
As described above, the transcode command points out the source file that Encore will use as the input for the transcode process. This file needs to be accessible via http(s) by Encore, and in some cases there may be a challenge to provide public http(s) access to the source files. One reasonably easy way to do this is to share an S3 stored file via a pre-signed url.
 
1. Select the file you wish to share
2. Click Actions->Share with a presigned URL
3. Enter a suitably short expiration time (make sure to allow enough access for the transcode process to complete)

![image](https://github.com/Eyevinn/osaas/assets/96189992/82635c1e-fee9-4813-aed3-cc4d6293f3f0)

Note: The presigned URL will be a very long string (including some "special" characters) so to make sure the transcode command works properly, please enclose the url with quotes: 
`
'https://.....very....long....url....'
`

## Akamai Object Storage

# Transcoding files on your computer

## Minio

To process files that are on your local computer we will need an upload and input storage for the pipeline. For this we will be using MinIO, an open source project that offers an S3 compatible storage service and available as a service in Open Source Cloud.

### Step 1: Setup secrets

Create two service secrets in the MinIO service in the OSC web user interface.

- `user=guide`
- `password=guidepassword123`

The user and password here just to serve as an example.

### Step 2: Create storage service

Create a storage service with this command in your terminal.

```bash
% osc create minio-minio transcoding \
  -o RootUser="{{secrets.user}}" \
  -o RootPassword="{{secrets.password}}"
```

We will now create a storage bucket in the storage service we created. First we will download and install the MinIO client using Homebrew.

```bash
% brew install minio/stable/mc
```

Create an alias for the storage service you created where `<tenant>` is the id of your tenant.

```bash
% mc alias set transcoding\
  https://<tenant>-transcoding.minio-minio.auto.prod.osaas.io \
  guide \
  guidepassword123
Added `transcoding` successfully.
```

Now we can create a bucket that we call `input`

```bash
% mc mb transcoding/input
Bucket created successfully `transcoding/input`.
```

### Step 3: Upload and Transcode

Now we have everything in place to be able to upload the file and start the video processing (transcode) in the pipeline.

We will be using the AWS command line S3 client to upload the file. You can use any other S3 compatible client (e.g. Cyberduck) if you prefer. Set the username and password for the storage service as AWS S3 credentials in your terminal environment.

```bash
% export AWS_ACCESS_KEY_ID=guide
% export AWS_SECRET_ACCESS_KEY=guidepassword123
```

Upload video file and generate a signed HTTPS URL pointing to it.

```bash
% aws --endpoint-url=https://demo-transcoding.minio-minio.auto.prod.osaas.io \
  s3 cp ./stswe-tvplus-promo.mp4 s3://input/
upload: ./stswe-tvplus-promo.mp4 to s3://input/stswe-tvplus-promo.mp4

% aws --endpoint-url=https://demo-transcoding.minio-minio.auto.prod.osaas.io \
  s3 presign s3://input/stswe-tvplus-promo.mp4 \
  --expires-in 86400
<signed URL>
```

Initiate the transcoding process by running the following command. Replace the `<signed URL>` with the URL returned by the presign command above.

```bash
% osc pipeline transcode '<signed URL>'
```

Note the quotes around the URL. The video processing will now be running in your pipeline in Open Source Cloud and you can start uploading and transcoding the next file in line.

## Akamai Object Storage

# Pipeline without packaging

If you don't want to create streaming packages and are only interested in transcoding to an ABR bundle you can create an Encore pipeline. In this pipeline the service [Encore Transfer](https://app.osaas.io/dashboard/service/eyevinn-encore-transfer) is used instead of Encore Packager, and for the actual transfer of the files the service [Retransfer](https://app.osaas.io/dashboard/service/eyevinn-docker-retransfer) is used.

![encore_transfer](https://github.com/Eyevinn/osaas/assets/7220788/fe1479aa-b8e8-4f39-8321-e3689b1c1f09)

## Step 1: Setup secrets

### Retransfer to AWS S3

Create two service secrets in the Retransfer service that contains the AWS S3 access credentials for the bucket where to place the transcoded files. You can do this in the OSC web user interface.

- `awsaccesskeyid=<aws-access-key-id>`
- `awssecretaccesskey=<aws-secret-access-key>`

Replace the `<aws-access-key-id>` and `<aws-secret-access-key>` with the AWS credentials you have.

### Encore Transfer

In the OSC web user interface create a service secret in the Encore Transfer service:

- `osctoken=<your-osc-personal-access-token>`

## Step 2: Create Encore transcode-only pipeline

```bash
% osc encore create guide s3://<destination-bucket>/<folder>/
```

This will create instances for the following services:

- Valkey store called transfer.
- Encore instance called guide.
- Encore callback listener called guide.
- Encore Transfer called guide.

You can verify this in the web user interface.

## Step 3: Create ABR bundle from a media file

To process a media file, for example https://testcontent.eyevinn.technology/mp4/stswe-tvplus-promo.mp4, you start the process with the following command.

```bash
% osc encore transcode guide https://testcontent.eyevinn.technology/mp4/stswe-tvplus-promo.mp4
```

The result will end up at `s3://<destination-bucket>/<folder>/` which you specified when the pipeline was created. You don't have to wait for this process to be completed before you start the process for a new file.

## Step 4: Remove pipeline

When you are done with the transcoding you can remove the pipeline with this command

```bash
% osc encore teardown guide
```