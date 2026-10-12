# Getting Started

The [Subtitle Generator](https://app.osaas.io/dashboard/service/eyevinn-auto-subtitles) is an open web service that uses Open AI Whisper to generate subtitles for a video or audio file. A compressed audio file is created and split into smaller chunks with time code information preserved. This makes it possible to combine all subtitle segments into one subtitle file with correct timing information. It attempts to produce more professional-looking subtitles that are easier to read and follow industry standards for broadcast and streaming platforms. This tutorial walks you through how you quickly can get started with automatic subtitling in Eyevinn Open Source Cloud.

Based on [OpenAI Speech to Text](https://platform.openai.com/docs/guides/speech-to-text) for transcription and translation (whisper-1 model). Visit the OpenAI documentation for a full list of supported languages.

## Prerequisites

- If you have not already done so, sign up for free for an [Eyevinn OSC account](https://app.osaas.io/).
- An [OpenAI account and API key](https://help.openai.com/en/articles/4936850-where-do-i-find-my-openai-api-key).
- [AWS S3 CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) installed.

In this tutorial we will use 3 open web services in Eyevinn Open Source Cloud, in addition to this Subtitle Generator we will use:

- [MinIO](https://docs.osaas.io/osaas.wiki/Service%3A-Intercom.html)
- [Shaka Packager](https://docs.osaas.io/osaas.wiki/Service%3A-Shaka-Packager.html)

This implies that you have at least 3 available services on your subscription plan. See [pricing](https://docs.osaas.io/osaas.wiki/Pricing.html) for more details.

## Step 1: Create secrets

Navigate to the [Subtitle Generator service](https://app.osaas.io/dashboard/service/eyevinn-auto-subtitles) in the Eyevinn Open Source Cloud web console. Click on the tab Service Secrets and [create a service secret](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html) for the OpenAI API key.

![Skärmavbild 2025-02-20 kl  23 57 09](https://github.com/user-attachments/assets/a2cd470b-565f-4d6e-bcef-66429b352c8c)

## Step 2: Create storage buckets

Create two storage buckets `input` and `subs`. Read this [guide](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html) to learn how to create buckets with the open web service Minio in Open Source Cloud.

Download this [example file](http://testcontent.eyevinn.technology/mp4/osc-reel.mp4) and upload it to the `input` bucket:

```bash
% export AWS_ACCESS_KEY_ID=<minio-username>
% export AWS_SECRET_ACCESS_KEY=<minio-password>
% aws s3 --endpoint-url=<minio-endpoint-url> cp osc-reel.mp4 s3://input/
```

Verify that the file has been uploaded successfully

```bash
% aws s3 --endpoint-url=<minio-endpoint-url> ls s3://input/
2025-06-07 22:11:56  147287789 osc-reel.mp4
```

## Step 3: Create a Subtitle Generator

Go to the tab "My generators" and click on the button "Create generator". Enter the following in the create instance dialog:

![Skärmavbild 2025-06-07 kl  22 21 47](https://github.com/user-attachments/assets/2b2ce056-4a2b-46ae-9d9e-777eeb7c9c17)

We have also stored the credentials for the MinIO bucket as secrets in this example.

- `Name`: the name of your generator
- `Openaikey`: the OpenAI API key, in this example: `{{secrets.openaikey}}`
- `AwsAccessKeyId`: access key id for the S3 buckets, in this example: `{{secrets.accesskeyid}}`
- `AwsSecretAccessKey`: secret access key for the S3 buckets, in this example: `{{secrets.secretaccesskey}}`
- `AwsRegion`: for AWS S3 buckets provide in which region the buckets are. For MinIO instances in Open Source Cloud write `osc`
- `S3Endpoint`: for non AWS S3 buckets provide the server endpoint (for example a MinIO instance)

Now press the button create.

## Step 4: Generate subtitles

Click on the three dots on the instance card and open the menu. Click on the menu item "Open API Docs".

![Skärmavbild 2025-02-21 kl  00 04 25](https://github.com/user-attachments/assets/17806523-2289-48ce-aa14-a5cded3d6d7a)

Now you are presented with the API documentation that you can use to try this out. Select the accordion `/transcribe/s3` and as an example enter the following values.

![Skärmavbild 2025-06-07 kl  22 19 47](https://github.com/user-attachments/assets/d65c7929-07b7-42bf-ac08-de5bbbf84bed)


```json
{
  "url": "s3://input/osc-reel.mp4",
  "language": "en",
  "format": "srt",
  "bucket": "subs",
  "key": "osc-reel_en1"
}
```

This will create subtitles for the file `osc-reel.mp4` available on the S3 bucket `input`. It will transcribe and translate to English (if spoken language is not English). The subtitles will be written to a file on a bucket called `subs` and in the SubRip format (SRT). The file will be called `osc-reel_en1.srt`.

Press the button "Execute" and wait a few minutes. When the job has finished the subtitle file will be placed in the S3 bucket that you specified.

```bash
% aws s3 --endpoint-url=<minio-endpoint-url> ls s3://subs/
[2025-02-20 23:26:54 CET]  17KiB STANDARD osc-reel_en1.srt
```

We can open the video file and the generated subtitle file in VLC to check the result.

![Skärmavbild 2025-06-07 kl  23 01 36](https://github.com/user-attachments/assets/41da87e3-0116-4423-998c-2b65c0bbfdd3)

## Using the API programmatically

The steps above show how to use the API through the Swagger docs UI in your browser. To call the API from your own application or from the command line (e.g., with `curl`), you need to provide a Service Access Token (SAT).

### Generate a Service Access Token

Create a personal access token on the [API Access](https://app.osaas.io/dashboard/profile/api) page of the Eyevinn OSC web console (see [Finding Your API Token](https://docs.osaas.io/osaas.wiki/MCP-Connection-Troubleshooting.html#finding-your-api-token)). Store it in your terminal:

```bash
% export OSC_ACCESS_TOKEN=<personal-access-token>
```

Generate a Service Access Token using the OSC CLI:

```bash
% npx @osaas/cli service-access-token eyevinn-auto-subtitles
<service-token>
```

### Call the API with curl

Use the service token in the `Authorization` header:

```bash
% curl -X POST \
  -H 'Authorization: Bearer <service-token>' \
  -H 'Content-Type: application/json' \
  -d '{"url": "s3://input/osc-reel.mp4", "language": "en", "format": "srt", "bucket": "subs", "key": "osc-reel_en1"}' \
  "https://<your-instance>.eyevinn-auto-subtitles.auto.prod-se.osaas.io/transcribe/s3"
```

All API endpoints are protected by an authentication gate. Without a valid Bearer token, requests will be rejected with an authentication error.

## Include subtitle in VOD package

We can now take this generated subtitle file and include it when we create a VOD package. For example using [Shaka Packager in Open Source Cloud and the Open Source Cloud CLI](https://docs.osaas.io/osaas.wiki/Service%3A-Shaka-Packager.html). For Shaka Packager we need to have the subtitles in the VTT format. Let us run a subtitle generation job again but with `vtt` as subtitle format.

```json
{
  "url": "s3://input/osc-reel.mp4",
  "language": "en",
  "format": "vtt",
  "bucket": "subs",
  "key": "osc-reel_en1"
}
```

We should now have a file in VTT format in addition to SubRip.

```bash
% aws s3 --endpoint-url=<minio-endpoint-url> ls s3://subs/
2025-06-07 22:59:15       1332 osc-reel_en1.srt
2025-06-07 23:13:15       1307 osc-reel_en1.vtt
```

Copy this VTT file to the input bucket.

```bash
% aws s3 --endpoint-url=<minio-endpoint-url> cp s3://subs/osc-reel_en1.vtt s3://input/
```

Now we can create a VOD package by creating a [Shaka Packager job](https://docs.osaas.io/osaas.wiki/Service%3A-Shaka-Packager.html) in Open Source Cloud. Before running the command below make sure you have created the secrets `accesskeyid` and `secretkey` for the Shaka Packager service. These are not the same as you created for the Subtitle Generator service.

```
% npx -y @osaas/cli create eyevinn-shaka-packager-s3 subs \
  -o cmdLineArgs="-s s3://input -d s3://subs/vod/ -i a:audio=osc-reel.mp4 -i v:2069=osc-reel.mp4 -i t:en=osc-reel_en1.vtt" \
  -o awsAccessKeyId="{{secrets.accesskeyid}}" \
  -o awsSecretAccessKey="{{secrets.secretkey}}" \
  -o s3EndpointUrl=<minio-endpoint-url>
```

![Skärmavbild 2025-06-07 kl  23 26 21](https://github.com/user-attachments/assets/e068f388-d9f1-46dd-8837-c2bbb743af4b)

## Provide callback endpoint for status reporting

In the subtitle job request you can provide an URL to a callback endpoint. This endpoint will receive an HTTP POST when subtitle process has started and completed. This way your application can get a notification when the submitted job has finished. Extend the JSON payload with this.

```json
{
  "url": "s3://input/osc-reel.mp4",
  "callbackUrl": "<your-callback-listener-endpoint-url>",
  "language": "en",
  "format": "vtt",
  "bucket": "subs",
  "key": "osc-reel_en1"
}
```

## Support

Join our [Slack workspace](https://slack.osaas.io/) for real-time support and to connect with other users.
