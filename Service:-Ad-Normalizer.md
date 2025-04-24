# Getting Started

The open web service [Ad Normalizer](https://app.osaas.io/dashboard/service/eyevinn-ad-normalizer) acts as middleware between an ad server and a client that needs processed assets for stitching or playback. The ad normalizer accepts VAST requests and returns a list containing the relevant creatives that are immediately available to stream. Creatives that have not been processed are sent to [SVT Encore](https://app.osaas.io/dashboard/service/encore) for transcoding.

The normalizer also works as an orchestrator for ad asset processing; it handles encore callbacks, and queues them for packaging when the transcoding is done. An [encore packager](https://github.com/Eyevinn/encore-packager) with callbacks configured will then pick up the job and notify the normalizer when the ad is packaged and ready for streaming.

![ad_normalizer_setup](https://github.com/user-attachments/assets/0d9bf8fe-6d37-4962-8335-be2d6f0c8c48)

## Prerequisites

- OSC account.
- A running ad server.
- A media processing pipeline, including transcoding, packaging, and storage.

## Step 0: Create a test ad server instance

If you do not have an ad server, you can use the [test ad server](https://app.osaas.io/dashboard/service/eyevinn-test-adserver) available in OSC. Click on the "create test-adserver" button and name your instance (f.ex. demo).

Once it is running, the ad server service is available at https://eyevinnlab-demo.eyevinn-test-adserver.auto.prod.osaas.io/api/v1/vast. We call it $AD_SERVER_VAST.

![image](https://github.com/user-attachments/assets/28230792-c501-439d-8e77-fcf141707eda)

## Step 1: Setup transcoding pipeline

One can follow the instructions to [setup a transcoding and packaging pipeline](https://docs.osaas.io/osaas.wiki/Solution%3A-VOD-Transcoding.html#vod-transcoding-and-packaging) but we list all steps here for reference.

- Open your OSC account and navigate to Settings->API->Personal access token. Copy the token to the clipboard. We call it $OSC_TOKEN.

- Create a [minio storage](https://app.osaas.io/dashboard/service/minio-minio) instance over OSC. Name it as "guide" and set RootUser/RootPassword as "root"/"abc123456" for example. We call the credentials $USER and $PASSWORD. Once it is running, the minio service is available at https://eyevinnlab-guide.minio-minio.auto.prod.osaas.io. We call it $IO_SERVICE.

- Create a [valkey-io](https://app.osaas.io/dashboard/service/valkey-io-valkey) instance and name it as "vod" for example. Once it is running, the service will be accessible from a public ip/port (e.g. 172.232.131.169:10507). One can copy the address and call it $REDIS.

- Create a [SVT Encore](https://app.osaas.io/dashboard/service/encore) instance and name it as "blog" for example. Pass it the $USER and $PASSWORD as S3AccessKeyid and S3SecretAccessKey and ignore the rest. Once it is running, the instance is accessible from https://eyevinnlab-blog.encore.prod.osaas.io. We call it $ENCORE.

## Step 2: Create an [ad-normalizer](https://app.osaas.io/dashboard/service/eyevinn-ad-normalizer) instance

Click on the "Create normalizer" button.

<img width="575" alt="Skärmavbild 2025-01-22 kl  13 41 27" src="https://github.com/user-attachments/assets/1a6494cd-8391-4f5b-ab47-251ac1b33dfc" />

1. Name your instance (f.ex. "demo").
2. Set EncoreUrl as $ENCORE, e.g. `https://eyevinnlab-demo.encore.prod.osaas.io`
3. Set AdServerUrl as $AD_SERVER_VAST, e.g. `https://eyevinnlab-demo.eyevinn-test-adserver.auto.prod.osaas.io/api/v1/vast`
4. Set PackagingQueueName as the name of the redis queue used for packaging jobs, e.g. `package`
5. Set OutputBucketUrl as the S3 URL, f.ex. `s3://demoassets`.
6. Fill in $USER and $PASSWORD as the S3AccessKey and S3SecretKey in order to access the storage instance.
7. Set S3EndpointUrl to the $IO_SERVICE but without protocol, e.g. `eyevinnlab-guide.minio-minio.auto.prod.osaas.io`
8. Set EncoreProfile to `x264-1080p-medium` or other supported profiles.
9. Set RedisUrl to $REDIS but with `redis://` protocol, e.g. `redis://172.232.131.169:10507`
10. Set AssetServerUrl to $IO_SERVICE, e.g. `https://eyevinnlab-guide.minio-minio.auto.prod.osaas.io`
11. Set OscAccessToken to $OSC_TOKEN.

Once it is up and running, the service can be accessed from https://eyevinnlab-demo.eyevinn-ad-normalizer.auto.prod.osaas.io. We call it $AD_NORMALIZER.

![Skärmavbild 2025-03-28 kl  13 23 13](https://github.com/user-attachments/assets/4f96f61e-0204-49d3-ab39-f4d7b5389a07)

## Step 3: Setup packaging pipeline

Create an [Encore Packager](https://app.osaas.io/dashboard/service/eyevinn-encore-packager) instance

1. Name your instance (f.ex. "vod").
2. Set RedisUrl to $REDIS but with `redis://` protocol, e.g. `redis://172.232.131.169:10507`
3. Set RedisQueue to the name of the redis queue used for packaging jobs, e.g. `package`
4. Set OutputFolder as the S3 URL, f.ex. `s3://demoassets`.
5. Set PersonalAccessToken to $OSC_TOKEN.
6. Set AwsAccessKeyId/AwsSecretAccessKey to $USER and $PASSWORD.
7. Set S3EndpointUrl to $IO_SERVICE, e.g. `https://eyevinnlab-guide.minio-minio.auto.prod.osaas.io`
8. Set CallbackUrl to $AD_NORMALIZER, e.g. `https://eyevinnlab-demo.eyevinn-ad-normalizer.auto.prod.osaas.io`

## Step 4: Create S3 bucket

Follow the steps from [tutorial](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html) to create our bucket.

```bash
# Install cli tool
% brew install minio/stable/mc

# Create an alias 'guide' for the storage service by passing it your tenant (e.g., eyevinnlab) and credentials
% mc alias set guide https://<tenant>-guide.minio-minio.auto.prod.osaas.io root abc123456
Added `guide` successfully.

# Add a bucket
mc mb guide/demoassets

# Enable public (anonymous) read-only access 
mc anonymous set download guide/demoassets
```

## Step 5: Verify that your deployment works.

Once your deployment is up and running, you can verify that it works as intended by requesting to $AD_NORMALIZER with the endpoint `/api/v1/vast`.

For example

```
% curl -v -H 'accept: application/json' "https://eyevinnlab-demo.eyevinn-ad-normalizer.auto.prod.osaas.io/api/v1/vast?dur=30"
```

If the instance is brand new, and your redis instance is unpopulated, you should get the following response:

```json
{ "ASSETS": [] }
```

Provided that the processing was successful, the `ASSETS` array will be populated with asset-description objects compatible with the HLS interstitial standard.
You can also verify that transcoding jobs were created by checking the logs:
<img width="823" alt="Skärmavbild 2025-01-22 kl  14 20 12" src="https://github.com/user-attachments/assets/166e09cd-8f4f-407b-b4da-75af16ff6294" />

To get a VAST XML instead of an asset-list json you provide this content-type in the `accept` HTTP header.

```
% curl -v -H 'accept: application/xml' "https://eyevinnlab-demo.eyevinn-ad-normalizer.auto.prod.osaas.io/api/v1/vast?dur=30"
```
