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

Follow the instructions to [setup a transcoding and packaging pipeline](https://docs.osaas.io/osaas.wiki/Solution%3A-VOD-Transcoding.html#vod-transcoding-and-packaging).
A callback listener is _not_ needed when using a normalizer to orchestrate ad processing, since the normalizer handles callbacks by itself.

Note: when setting up your packager, you should provide the URL of your normalizer instance as the callback URL; hold off on creating your packager instance until your normalizer is up and running.

## Step 2: Create an ad-normalizer instance

Click on the "Create normalizer" button.

<img width="575" alt="Skärmavbild 2025-01-22 kl  13 41 27" src="https://github.com/user-attachments/assets/1a6494cd-8391-4f5b-ab47-251ac1b33dfc" />

1. Give your instance a name (f.ex. "demo").
2. Insert the URL of the encore instance running in your pipeline, e.g. `https://eyevinnlab-demo.encore.prod.osaas.io`
3. Insert the url of your ad server endpoint, e.g. `https://eyevinnlab-demo.eyevinn-test-adserver.auto.prod.osaas.io/api/v1/vast`
4. If you use a JIT packaging solution, toggle `JitPackaging` to on.
5. Enter the name of the redis queue used for packaging jobs.
6. For OutputBucketUrl, insert an S3 URL (other formats may be supported later), f.ex. `s3://demoassets`. Note that this is the output for _transcoded_ files, and not necessarily where the final packages will end up; that is controlled by the packager.
7. Fill in the AccessKey and SecretKey to access the storage instance; if you've added them as secrets, you can add them by clicking on the key icon and selecting the the value you want to use.
8. Skip `EncoreCallbackListenerUrl`. This is not required except for advanced pipelines.
9. Insert the transcoding profile that encore will use for your ad assets under `EncoreProfile`.
10. Skip `KeyRegex`. This option is only needed in advanced use cases, and controls which characters will be allowed in the redis keys.
11. If you want to use a different VAST field than `UniversalAdId` for keying, fill in the `KeyField` setting; allowed values are `url`, `resolution`, and `universalAdId`.
12. Insert the URL for your redis instance; your packager will be using the same database for its job queue.
13. Insert the root URL that will be used for serving the packaged ads; most of the time this will be a CDN URL, such as CloudFront. Be aware that the normalizer will construct asset URLs from this url combined with the output path returned by the packager.
14. If your encore instance is running in OSC, insert your personal access token (PAT)

![Skärmavbild 2025-03-28 kl  13 23 13](https://github.com/user-attachments/assets/4f96f61e-0204-49d3-ab39-f4d7b5389a07)

## Step 3: Verify that your deployment works.

Once your deployment is up and running, you can verify that it works as intended by making a request to the endpoint `/api/v1/vast`.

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
