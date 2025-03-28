# Getting Started
The open web service [Ad Normalizer](https://app.osaas.io/dashboard/service/eyevinn-ad-normalizer) acts as middleware between an ad server and a client that needs processed assets for stitching or playback. The ad normalizer accepts VAST requests and returns a list containing the relevant creatives that are immediately available to stream. Creatives that have not been processed are sent to [SVT Encore](https://app.osaas.io/dashboard/service/encore) for transcoding. 

The normalizer also works as an orchestrator for ad asset processing; it handles encore callbacks, and queues them for packaging when the transcoding is done. An [encore packager](https://github.com/Eyevinn/encore-packager) with callbacks configured will then pick up the job and notify the normalizer when the ad is packaged and ready for streaming.

![ad_normalizer_setup](https://github.com/user-attachments/assets/0d9bf8fe-6d37-4962-8335-be2d6f0c8c48)

## Prerequisites 
- A media processing pipeline, including transcoding, packaging, and storage. To create a pipeline, see this [article](https://docs.osaas.io/osaas.wiki/Solution%3A-VOD-Transcoding.html).
- A running ad server

## Step 0: Create a test ad server instance (Optional)
If you do not have an ad server, you can use the [test ad server](https://app.osaas.io/dashboard/service/eyevinn-test-adserver) available in OSC. Click on the "create test-adserver" button and name your instance (f.ex. adnormalizer).
![image](https://github.com/user-attachments/assets/28230792-c501-439d-8e77-fcf141707eda)

## Step 1: Setup transcoding and packaging pipeline

Follow the instructions to [setup a transcoding and packaging pipeline](https://docs.osaas.io/osaas.wiki/Solution%3A-VOD-Transcoding.html#vod-transcoding-and-packaging). When creating the packager instance you need to set the OutputSubfolderTemplate to `$EXTERNALID$/$JOBID$`

<img width="529" alt="Skärmavbild 2025-01-23 kl  10 27 22" src="https://github.com/user-attachments/assets/d988cdf2-fba7-485d-83d5-8762339ac927" />


Note: a callback listener is *not* needed when using a normalizer to orchestrate ad processing, since the normalizer handles callbacks by itself.

Note: when setting up your packager, you should provide the URL of your normalizer instance as the callback URL.

## Step 2: Create an ad-normalizer instance
Click on the "Create normalizer" button.

<img width="575" alt="Skärmavbild 2025-01-22 kl  13 41 27" src="https://github.com/user-attachments/assets/1a6494cd-8391-4f5b-ab47-251ac1b33dfc" />

1. Give your instance a name (f.ex. "demo").
2. Insert the URLs of the encore instance running in your pipeline, e.g. `https://eyevinnlab-demo.encore.prod.osaas.io`
3. Insert the URL to the callback listener instance endpoint, e.g `https://eyevinnlab-demo.eyevinn-encore-callback-listener.auto.prod.osaas.io/encoreCallback`
3. Insert the url of your ad server endpoint, e.g. `https://eyevinnlab-demo.eyevinn-test-adserver.auto.prod.osaas.io/api/v1/vast`
4. For OutputBucketUrl, insert an S3 URL (other formats may be supported later), f.ex. `s3://demoassets`.
5. Fill in the AccessKey and SecretKey to access the storage instance
6. Insert the endpoint used to reach your s3 compatible storage instance
7. If you would like to use a specific redis instance, insert the url. If not specified, a local redis instance will be used for the deployment.
8. If your encore instance is running in OSC, insert your personal access token (PAT)

<img width="458" alt="Skärmavbild 2025-01-22 kl  14 48 14" src="https://github.com/user-attachments/assets/dca5f225-be41-41c0-804e-6794080e0448" />



## Step 3: Verify that your deployment works.
Once your deployment is up and running, you can verify that it works as intended by making a request to the endpoint `/api/v1/vast`.

For example
```
% curl -v -H 'accept: application/json' "https://eyevinnlab-demo.eyevinn-ad-normalizer.auto.prod.osaas.io/api/v1/vast?dur=30"
```
If the instance is brand new, and your redis instance is unpopulated, you should get the following response:

```json
{"ASSETS": []}
```
You can also verify that transcoding jobs were created by checking the logs:
<img width="823" alt="Skärmavbild 2025-01-22 kl  14 20 12" src="https://github.com/user-attachments/assets/166e09cd-8f4f-407b-b4da-75af16ff6294" />

To get a VAST XML instead of an asset-list json you provide this content-type in the `accept` HTTP header.

```
% curl -v -H 'accept: application/xml' "https://eyevinnlab-demo.eyevinn-ad-normalizer.auto.prod.osaas.io/api/v1/vast?dur=30"
```