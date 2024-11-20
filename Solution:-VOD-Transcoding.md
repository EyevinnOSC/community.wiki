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

## Step 1: Create Valkey queue
Valkey provides a Redis compatible key / value store and we will create a queue for the packaging jobs. Navigate to the [Valkey service](https://app.osaas.io/dashboard/service/valkey-io-valkey) in Open Source Cloud and press “Create valkey”. Give the instance a name and press Create.

![Skarmavbild-2024-10-31-kl -18 47 05-768x426](https://github.com/user-attachments/assets/a5f0eac0-0853-4fef-b8dd-9fb99ec81532)

Note down the IP and port to the Valkey instance card and this is what will be the Redis URL that we will refer to later in this blog. In this example it would be `redis://172.232.131.169:10511`.

![Skarmavbild-2024-10-31-kl -18 48 18-768x503](https://github.com/user-attachments/assets/6ebd4ee8-db8b-4024-8ef1-06e3c36645df)

## Step 2: Launch an Encore Callback Listener

We will now create a separate service that can be used to monitor a transcoding job in SVT Encore so we know when the file is ready to be packaged. Navigate to the [Encore Callback Listener](https://app.osaas.io/dashboard/service/eyevinn-encore-callback-listener) in the web user interface. Click on button “Create callback” and enter the name of the instance, Redis URL (above), URL to the SVT Encore instance that we created last time and the name of the queue. We will call this queue for “package” now.

![Skarmavbild-2024-10-31-kl -18 51 50-768x425](https://github.com/user-attachments/assets/d29e36cf-6f32-4fff-8dda-5187c4baa5a4)

**Important the URL to the SVT Encore instance is without the trailing slash.**

## Step 3: Create Encore Packager service

We can now move on with creating the [Encore Packager service](https://app.osaas.io/dashboard/service/eyevinn-encore-packager). Enter the name of the instance, Redis URL, name of queue in Redis (Valkey), output S3 URL, OSC token and the credentials for the output S3 bucket. In this example we will have the following values:

<img width="470" alt="Skärmavbild 2024-11-20 kl  13 43 39" src="https://github.com/user-attachments/assets/3e215c50-bce6-4d6f-a15d-a838a133de52">

Then press Create and wait for the instance to be ready.

## Step 4: Submit a job

We will use an example video available at https://testcontent.eyevinn.technology/mp4/stswe-tvplus-promo.mp4
Start the process by running this command in your terminal.

Navigate back to the SVT Encore service and press the menu item to open API docs again. Click on the POST /encoreJobs bar and button “Try it out” and enter the following JSON. The progressCallbackUri must point to our Encore Callback Listener for VOD packaging that we created.

```json
{
  "externalId": "tutorial1",
  "profile": "program",
  "outputFolder": "/usercontent/",
  "baseName": "tutorial1",
  "progressCallbackUri": "https://eyevinnlab-vod.eyevinn-encore-callback-listener.auto.prod.osaas.io/encoreCallback",
  "inputs": [
    {
      "uri": "https://testcontent.eyevinn.technology/mp4/stswe-tvplus-promo.mp4",
      "seekTo": 0,
      "copyTs": true,
      "type": "AudioVideo"
    }
  ]
}
```

And then press button Execute. Now a job is submitted and if you want to see the progress you can go to the Encore Callback Listener service and open the instance logs to check that it is receiving the callbacks.

When the transcoding process is completed it will place a job on the packaging queue that will be picked up by the Encore Packager service. When the packaging job is completed you will in this example find a VOD package ready for streaming on the bucket specified for the Encore Packager instance.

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

To be added how to create a signed URL to an object on Akamai Object Storage.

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