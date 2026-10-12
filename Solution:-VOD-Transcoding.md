# VOD Transcoding and Packaging

## About this guide

This tutorial walks you through how to use [Eyevinn Open Source Cloud](https://www.osaas.io/) (OSC) to create a solution for creating VOD files for streaming and distributing through a MinIO storage service.

This solution is based on the following open source projects made available as a service in OSC:

- [SVT Encore](https://app.osaas.io/dashboard/service/encore)
- [Valkey](https://app.osaas.io/dashboard/service/valkey-io-valkey)
- [Encore Callback Listener](https://app.osaas.io/dashboard/service/eyevinn-encore-callback-listener)
- [Encore Packager](https://app.osaas.io/dashboard/service/eyevinn-encore-packager)
- [MinIO](https://app.osaas.io/dashboard/service/minio-minio)

![image](https://github.com/Eyevinn/osaas/assets/96189992/3d0bbc3b-4ce5-4684-9449-72f78dd7d047)

## About SVT Encore
SVT Encore is a scalable video transcoding tool, built on open-source giants like FFmpeg and Redisson.

Encore was created to scale and abstract the transcoding power of FFmpeg, offering a simple solution for Transcoding - Transcoding-as-a-Service.

Encore is aimed at the advanced technical user who needs a scalable video transcoding tool, for example, as a part of their VOD (Video On Demand) transcoding pipeline.

The version of SVT Encore run in Eyevinn OSC is compiled from sources available at https://github.com/Eyevinn/encore. This version may contain features that have not yet been incorporated in the upstream repository at https://github.com/svt/encore.

# Getting started

### Prerequisites

- If you have not already done so, [sign up for an OSC account](https://app.osaas.io/).
- You need to either have 4 services left on your subscription plan, or you will need to purchase the services individually for this solution.
- [MinIO storage service in OSC](https://app.osaas.io/dashboard/service/minio-minio) or S3-compatible object storage solution

### Step 0: Set up storage

Set up your storage where the Video On-Demand files will be placed. To set up a storage bucket in Eyevinn Open Source Cloud, follow the steps in the [MinIO getting started guide](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html). Enable public read-access to the storage bucket.

### Step 1: Create Encore Queue

Go to the web user interface and navigate to the service called [SVT Encore](https://app.osaas.io/dashboard/service/encore). Click on the button “Create queue” and give the queue a name, and fill in the desired parameters as specified by **Table 1**.

<image src="https://github.com/user-attachments/assets/74c756ab-443f-4cb1-bbfe-c23282790dbf" width="500">
<br /><br />

<table>
  <thead>
    <tr>
      <th>Field Name</th>
      <th>Description</th>
      <th>Example Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Name</td>
      <td>Name for the SVT Encore instance</td>
      <td>blog</td>
    </tr>
    <tr>
      <td>Profiles URL</td>
      <td>URL pointing to the list of transcoding profiles</td>
      <td></td>
    </tr>
    <tr>
      <td>S3 Access Key Id</td>
      <td>In this example, the <code>RootUser</code> you set when creating your MinIO instance</td>
      <td>{{secrets.objstorekeyid}}</td>
    </tr>
    <tr>
      <td>S3 Secret Access Key</td>
      <td>In this example, the <code>RootPassword</code> you set when creating your MinIO instance</td>
      <td>{{secrets.objstoresecretkey}}</td>
    </tr>
    <tr>
      <td>S3 Session Token</td>
      <td>If your S3 set up requires a session token, enter it here</td>
      <td>{{secrets.token}}</td>
    </tr>
    <tr>
      <td>S3 Region</td>
      <td>Region of the S3 bucket</td>
      <td>se-sto-1</td>
    </tr>
    <tr>
      <td>S3 Endpoint</td>
      <td>Endpoint URL of the S3-compatible object storage</td>
      <td>https://eyevinn-demo.minio-minio.auto.prod-se.osaas.io</td>
    </tr>
  </tbody>
</table>

<p><em>Table 1. Instance parameters for an SVT Encore instance</em></p>

You can leave the Profiles URL empty for now and then press "Create".

<img width="503" alt="Skarmavbild-2024-10-21-kl -17 17 57" src="https://github.com/user-attachments/assets/e0a3e75a-5caf-4576-aafb-abf00d22d4d5">

Now you have an instance of SVT Encore running with one single queue, ready to receive transcoding jobs for processing. You can try this out by clicking on the menu item "Open API Docs" to access the online REST API documentation and submit a job.

<table>
  <td>
     <image src="https://github.com/user-attachments/assets/22bf113c-3f42-4c92-b1e9-adee7044161e" width="500">
  </td>
  <td>
    <image src="https://github.com/user-attachments/assets/c6972de2-37ee-4155-be7d-5cb715bba00d" width="400">
  </td>
</table>

The URL to the instance can be found on the instance card you just created. Press the copy button and save it for later. The instance URL for this example is `https://demo-blog.encore.prod.osaas.io`.

### Step 2: Create a Valkey queue
Valkey provides a Redis-compatible key/value store, and we will use it to create a queue for the packaging jobs. Navigate to the [Valkey service](https://app.osaas.io/dashboard/service/valkey-io-valkey) in Open Source Cloud and press “Create valkey”. Give the instance a name and optionally a password, and press "Create". For this example, we will not give our instance a password.

<image src="https://github.com/user-attachments/assets/ff8d30ec-f7f4-433c-ba6e-61e8500fb2e9" width="500">

Note down the IP and port of the Valkey instance card, and this is what will be the Redis URL that we will refer to later in this blog. The Redis URL is constructed by adding `redis://`in front of the IP and port.
In this example, it would be `redis://203.0.113.10:10511`. Save this for later.

<image src="https://github.com/user-attachments/assets/6ebd4ee8-db8b-4024-8ef1-06e3c36645df" width="500">

### Step 3: Launch an Encore Callback Listener

We will now create a separate service that can be used to monitor a transcoding job in SVT Encore, so we know when the file is ready to be packaged. Navigate to the [Encore Callback Listener](https://app.osaas.io/dashboard/service/eyevinn-encore-callback-listener) in the web user interface. Click on the button “Create callback” and enter the instance parameters according to **Table 2**. In this example:

 - Redis URL: `redis://203.0.113.10:10511`
 - SVT Encore URL. `https://demo-blog.encore.prod.osaas.io`

<image src="https://github.com/user-attachments/assets/22d0593c-79d4-4d12-8e3a-f784a0a5a2e0" width="500">

<table>
  <thead>
    <tr>
      <th>Field Name</th>
      <th>Description</th>
      <th>Example Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Name</td>
      <td>Name for this Encore Callback Listener instance</td>
      <td>vod</td>
    </tr>
    <tr>
      <td>RedisUrl</td>
      <td>Redis URL created from your Valkey instance</td>
      <td>redis://203.0.113.10:10511</td>
    </tr>
    <tr>
      <td>EncoreUrl</td>
      <td>URL to the SVT Encore service instance - without trailing slash</td>
      <td>https://demo-blog.encore.prod.osaas.io</td>
    </tr>
    <tr>
      <td>RedisQueue</td>
      <td>Name of the Redis queue</td>
      <td>package</td>
    </tr>
  </tbody>
</table>

<p><em>Table 2. Parameters for configuring an Encore Callback Listener instance</em></p>

**Important: the URL to the SVT Encore instance is without the trailing slash.**

<image src="https://github.com/user-attachments/assets/d29e36cf-6f32-4fff-8dda-5187c4baa5a4" width="500">

The URL to the callback listener in this case is `https://eyevinn-vod.eyevinn-encore-callback-listener.auto.prod-se.osaas.io/encoreCallback`. Save the URL to your Encore Callback Listener instance for later.

### Step 4: Create Encore Packager service

We can now move on with creating the [Encore Packager service](https://app.osaas.io/dashboard/service/eyevinn-encore-packager). Enter the instance parameters according to Table 3. In this example, we will have the following values:

<image src="https://github.com/user-attachments/assets/27653bf5-6057-41b5-9961-c5d8479ba0db" width="500">

<table>
  <thead>
    <tr>
      <th>Field Name</th>
      <th>Description</th>
      <th>Example Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Name</td>
      <td>Name for this Encore Packager instance</td>
      <td>vod</td>
    </tr>
    <tr>
      <td>RedisUrl</td>
      <td>Redis URL created from your Valkey instance</td>
      <td>redis://203.0.113.10:10511</td>
    </tr>
    <tr>
      <td>RedisQueue</td>
      <td>Name of the Redis queue, from the Encore Callback Listener instance</td>
      <td>package</td>
    </tr>
    <tr>
      <td>OutputFolder</td>
      <td>Destination S3 path</td>
      <td>s3://osc-tutorial/</td>
    </tr>
    <tr>
      <td>Concurrency</td>
      <td>Number of parallel packaging tasks</td>
      <td></td>
    </tr>
    <tr>
      <td>PersonalAccessToken</td>
      <td>Your OSC personal access token. Located in OSC under 'Settings' --> 'API'-tab </td>
      <td>{{secrets.osctoken}}</td>
    </tr>
    <tr>
      <td>AwsAccessKeyId</td>
      <td>The RootUser that you specified when creating the MinIO service instance</td>
      <td>{{secrets.objstorekeyid}}</td>
    </tr>
    <tr>
      <td>AwsSecretAccessKey</td>
      <td>The RootPassword that you specified when creating the MinIO service instance</td>
      <td>{{secrets.objstoresecretkey}}</td>
    </tr>
    <tr>
      <td>AwsRegion</td>
      <td>Region for the object store service</td>
      <td>se-sto-1</td>
    </tr>
    <tr>
      <td>AwsSessionToken</td>
      <td>Temporary session token for AWS credentials</td>
      <td></td>
    </tr>
    <tr>
      <td>S3EndpointUrl</td>
      <td>Endpoint URL of the S3-compatible object storage</td>
      <td>https://eyevinn-demo.minio-minio.auto.prod-se.osaas.io</td>
    </tr>
    <tr>
      <td>OutputSubfolderTemplate</td>
      <td>Template for naming output subfolders</td>
      <td></td>
    </tr>
    <tr>
      <td>CallbackUrl</td>
      <td>URL to your Encore Callback Listener instance</td>
      <td>https://eyevinn-vod.eyevinn-encore-callback-listener.auto.prod-se.osaas.io</td>
    </tr>
  </tbody>
</table>

<p><em>Table 3. Parameters for configuring an Encore Packager instance</em></p>
 
Then press "Create" and wait for the instance to be ready.

### Step 5: Submit a job

We will use an example video available at `https://testcontent.eyevinn.technology/mp4/stswe-tvplus-promo.mp4`.
Start the process by running this command in your terminal.

Navigate back to the [SVT Encore service](https://app.osaas.io/dashboard/service/encore) and press the menu item to open the API docs again. Click on the `POST /encoreJobs` bar and button “Try it out”.

<image src="https://github.com/user-attachments/assets/35f59ca4-582c-454f-8124-a6a7be37fe22" width="500">

<image src="https://github.com/user-attachments/assets/05b6a570-31eb-4176-ae1c-f09a7491bd9e" width="500">

Then, enter the following JSON in the Request body and press "Execute". The `progressCallbackUri` must point to our Encore Callback Listener for VOD packaging that we created.

```json
{
  "externalId": "tutorial1",
  "profile": "program",
  "outputFolder": "/usercontent/",
  "baseName": "tutorial1",
  "progressCallbackUri": "https://eyevinn-vod.eyevinn-encore-callback-listener.auto.prod-se.osaas.io/encoreCallback",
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

And then press the button "Execute". Now a job is submitted, and if you want to see the progress, you can go to the Encore Callback Listener service and open the instance logs to check that it is receiving the callbacks.

When the transcoding process is completed, it will place a job on the packaging queue that will be picked up by the Encore Packager service. When the packaging job is completed, you will, in this example, find a VOD package ready for streaming on the bucket specified for the Encore Packager instance.

## Access to source file on S3 bucket

### AWS S3
As described above, the transcode command points out the source file that Encore will use as the input for the transcode process. This file needs to be accessible via HTTP(S) by Encore, and in some cases, there may be a challenge to provide public HTTP(S) access to the source files. One reasonably easy way to do this is to share an S3 stored file via a pre-signed URL.
 
1. Select the file you wish to share
2. Click Actions -> Share with a pre-signed URL
3. Enter a suitably short expiration time (make sure to allow enough access for the transcode process to complete)

<image src="https://github.com/Eyevinn/osaas/assets/96189992/82635c1e-fee9-4813-aed3-cc4d6293f3f0" width="500">

Note: The presigned URL will be a very long string (including some "special" characters), so to make sure the transcode command works properly, please enclose the URL with quotes: 
`
'https://.....very....long....url....'
`

### Akamai Object Storage

To be added, how to create a signed URL to an object on Akamai Object Storage.

## Transcoding files on your computer

### Minio

To process files that are on your local computer, we will need an upload and input storage for the pipeline. For this, we will be using MinIO, an open-source project that offers an S3-compatible storage service and is available as a service in Open Source Cloud.

#### Step 1: Set up secrets

Create two service secrets in the MinIO service in the OSC web user interface.

- `user=guide`
- `password=guidepassword123`

The user and password here are just to serve as an example.

#### Step 2: Create storage service

Create a storage service with this command in your terminal.

```bash
% osc create minio-minio transcoding \
  -o RootUser="{{secrets.user}}" \
  -o RootPassword="{{secrets.password}}"
```

We will now create a storage bucket in the storage service we created. First, we will download and install the MinIO client using Homebrew.

```bash
% brew install minio/stable/mc
```

Create an alias for the storage service you created, where `<tenant>` is the ID of your tenant.

```bash
% mc alias set transcoding\
  https://<tenant>-transcoding.minio-minio.auto.prod-se.osaas.io \
  guide \
  guidepassword123
Added `transcoding` successfully.
```

Now we can create a bucket that we call `input`

```bash
% mc mb transcoding/input
Bucket created successfully `transcoding/input`.
```

#### Step 3: Upload and Transcode

Now we have everything in place to be able to upload the file and start the video processing (transcode) in the pipeline.

We will be using the AWS command line S3 client to upload the file. You can use any other S3 compatible client (e.g., Cyberduck) if you prefer. Set the username and password for the storage service as AWS S3 credentials in your terminal environment.

```bash
% export AWS_ACCESS_KEY_ID=guide
% export AWS_SECRET_ACCESS_KEY=guidepassword123
```

Upload video file and generate a signed HTTPS URL pointing to it.

```bash
% aws --endpoint-url=https://demo-transcoding.minio-minio.auto.prod-se.osaas.io \
  s3 cp ./stswe-tvplus-promo.mp4 s3://input/
upload: ./stswe-tvplus-promo.mp4 to s3://input/stswe-tvplus-promo.mp4

% aws --endpoint-url=https://demo-transcoding.minio-minio.auto.prod-se.osaas.io \
  s3 presign s3://input/stswe-tvplus-promo.mp4 \
  --expires-in 86400
<signed URL>
```

## Pipeline without packaging

If you don't want to create streaming packages and are only interested in transcoding to an ABR bundle you can create an Encore pipeline. In this pipeline the service [Encore Transfer](https://app.osaas.io/dashboard/service/eyevinn-encore-transfer) is used instead of Encore Packager, and for the actual transfer of the files the service [Retransfer](https://app.osaas.io/dashboard/service/eyevinn-docker-retransfer) is used.

![encore_transfer](https://github.com/Eyevinn/osaas/assets/7220788/fe1479aa-b8e8-4f39-8321-e3689b1c1f09)

### Prerequisites

This solution is based on the following open source projects made available as a service:

- SVT Encore
- Valkey
- Encore Callback Listener
- Encore Transfer
- Retransfer

After completed this tutorial you will be able to transcode a video file on an S3 compatible storage and the output is placed on another S3 compatible storage when the processing is completed.

### Step 1: Create Encore Queue

Create an Encore Queue as described before.

### Step 2: Create Valkey queue

Valkey provides a Redis compatible key / value store and this i what we will use to manage the queue for transferring files out from Encore and to out output bucket.

Navigate to the [Valkey service in Open Source Cloud](https://app.osaas.io/dashboard/service/valkey-io-valkey) and press “Create valkey”. Give the instance a name and press Create.

<img width="534" alt="Skarmavbild-2024-10-21-kl -17 28 48" src="https://github.com/user-attachments/assets/4513e965-4634-40f8-8a9b-3c6983cdec55">

Note down the IP and port to the Valkey instance card and this is what will be the Redis URL that we will refer to later in this blog. In this example it would be `redis://203.0.113.10:10507`.

<img width="418" alt="Skarmavbild-2024-10-21-kl -17 29 31" src="https://github.com/user-attachments/assets/68ed4ecb-1b81-490b-837a-3002987af841">

### Step 3: Launch Encore Callback Listener

Now we need something that monitors a transcoding job in SVT Encore so we know when the file is ready to be transferred. For that you navigate to the [Encore Callback Listener in the web user interface](https://app.osaas.io/dashboard/service/eyevinn-encore-callback-listener). Click on button “Create callback” and enter the name of the instance, Redis URL (above), URL to the SVT Encore instance and the name of the transfer queue. We call it “transfer” in this example.

<img width="479" alt="Skarmavbild-2024-10-21-kl -17 33 46" src="https://github.com/user-attachments/assets/92e56a46-e956-4be3-beff-bb2dca3da90d">

Press Create and you are done with this step for now.

### Step 4: Setup secrets

Now we have the Callback Listener service running that will monitor transcoding job and place completed jobs in the transfer queue. Now we need a service that picks up a job from the transfer queue and actually transfers the file out from SVT Encore and to our destination bucket.

First we need to configure the transfer job service with API secrets needed for the access to the S3 bucket. [Navigate to the Retransfer service in Open Source Cloud](https://app.osaas.io/dashboard/service/eyevinn-docker-retransfer) and click on the tab Secrets.

![Skarmavbild-2024-10-21-kl -17 42 46-1024x546](https://github.com/user-attachments/assets/207d1822-11a0-4221-ac7e-da8d06962ee6)

Create the secrets containing the Access Key Id and Secret Access Key for the destination storage access. Note down the name of these secrets as you will be using it later.

Now navigate to the [Encore Transfer service in the web user interface](https://app.osaas.io/dashboard/service/eyevinn-encore-transfer) and click on the tab Secrets. Add a secret with your personal access token (OSC token) that you find under Settings and the tab API.

![Skarmavbild-2024-10-21-kl -17 46 23-1024x611](https://github.com/user-attachments/assets/3065d622-540f-446d-8400-aebdfc1b4fa4)

### Step 5: Create Encore Transfer service

When the service is created and saved we can now move on with creating the Encore Transfer service. Enter the name of the instance, Redis URL, name of queue in Redis (Valkey), output URL, OSC token and the name of the access key secrets in the Retransfer service. In this example we will have the following values:

<img width="471" alt="Skarmavbild-2024-10-21-kl -17 56 23" src="https://github.com/user-attachments/assets/5defd41b-ef4e-4eaf-918f-5594078b6475">

Then press Create and wait for the instance to be ready.

Navigate back to the SVT Encore service and press the menu item to open API docs again.

Click on the POST /encoreJobs bar and button Try it out and enter the following JSON

```json
{
  "externalId": "tutorial1",
  "profile": "program",
  "outputFolder": "/usercontent/",
  "baseName": "tutorial1",
  "progressCallbackUri": "https://eyevinn-blog.eyevinn-encore-callback-listener.auto.prod-se.osaas.io/encoreCallback",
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

![Skarmavbild-2024-10-21-kl -18 06 46-1024x614](https://github.com/user-attachments/assets/40fa3870-a998-4b62-bef4-2fd26efb0304)

When the transcoding process is completed it will place a job on the transfer queue that will be picked up by the Encore Transfer service. And when all the transfer jobs are completed you will in this example find a set of files in your output bucket where you have set of different variants with different resolutions and bitrates.

## Using the CLI

You can also use the OSC Command Line Interface to create a VOD file for streaming from using a pipeline named `demo`. Given that you have node and `npx` installed you can then run below command.

```
% export OSC_ACCESS_TOKEN=<personal-access-token>
% npx @osaas/cli vod create demo https://testcontent.eyevinn.technology/mp4/VINN.mp4
```

## Further reading

- [How to get started with Terraform for cloud automation with Eyevinn Open Source Cloud](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Terraform.html)
- [Blog: Create VOD package from a video file on an S3 bucket with Open Source Cloud](https://medium.com/@eyevinntechnology/create-vod-package-from-a-video-file-on-an-s3-bucket-with-open-source-cloud-9b5149af9d01)