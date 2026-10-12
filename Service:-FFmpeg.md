# Getting Started

Process video with the versatile open source tool [FFmpeg](https://ffmpeg.org) running as a [job in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/eyevinn-ffmpeg-s3). Available as an open web service to process videos without having to host your own infrastructure for it.

## Prerequisites

- If you have not already done so, [sign up for an OSC account](https://app.osaas.io/).
- [NodeJS installed](https://nodejs.org/en/download) on your local computer.
- A storage bucket for storing and writing the result. Create and manage storage buckets with the [open web service Minio](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html).

## Store access credentials as secrets

Create secrets for the access credentials to the storage server, for example `accesskeyid` and `secretaccesskey `. Read the [guide on how to work with secrets](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html) for instructions on how to create a secret and refer to it.

## Examples

Here are some examples of use cases that can be solved with FFmpeg and how we with the Open Source Cloud CLI can create an FFmpeg job. Before running any of the examples you need to set your personal access token in the environment variable `OSC_ACCESS_TOKEN`.

```bash
% export OSC_ACCESS_TOKEN=<your-personal-access-token>
```

You find your personal access token on the [API Access](https://app.osaas.io/dashboard/profile/api) page in the Open Source Cloud web console (see [Finding Your API Token](https://docs.osaas.io/osaas.wiki/MCP-Connection-Troubleshooting.html#finding-your-api-token)).

### Extract first 30 seconds of a video

```bash
% npx -y @osaas/cli create eyevinn-ffmpeg-s3 example1 \
  -o awsAccessKeyId="{{secrets.accesskeyid}}" \
  -o awsSecretAccessKey="{{secrets.secretaccesskey}}" \
  -o s3EndpointUrl="https://eyevinnlab-birme.minio-minio.auto.prod-se.osaas.io" \
  -o cmdLineArgs="-i s3://input/VINN.mp4 -ss 0 -t 30 -c:v copy -c:a copy s3://output/example1/trailer-30sec.mov"
```

The source file is on the bucket called `input` on the MinIO instance with the address `https://eyevinnlab-birme.minio-minio.auto.prod-se.osaas.io`. The output is stored in the bucket called `output` on the same MinIO instance.

<img width="1130" alt="Skärmavbild 2025-06-29 kl  15 38 01" src="https://github.com/user-attachments/assets/15791b6e-ff37-41d9-b2f8-753e98f6c77b" />

Once completed the 30 first seconds of the file VINN.mp4 is available in the bucket and folder as specified. Here verified using the MinIO client.

```bash
% mc ls birme/output/example1/
[2025-06-29 15:45:44 CEST] 7.6MiB STANDARD trailer-30sec.mov
```

### Repackage the content from HLS to a MP4 container

This example downloads an HLS package and repackage that into one MP4 video file.

```bash
% npx -y @osaas/cli create eyevinn-ffmpeg-s3 example2 \
  -o awsAccessKeyId="{{secrets.accesskeyid}}" \
  -o awsSecretAccessKey="{{secrets.secretaccesskey}}" \
  -o s3EndpointUrl="https://eyevinnlab-birme.minio-minio.auto.prod-se.osaas.io" \
  -o cmdLineArgs="-i https://vod.demo.osaas.io/osc-reel-9dd16/index.m3u8 -c:v copy -c:a copy s3://output/example2/osc-reel.mp4"
```

And let us verify the output, again with the MinIO client.

```bash
% mc ls birme/output/example2/
[2025-06-29 15:50:59 CEST]  24MiB STANDARD osc-reel.mp4
```

### Crop a video

Here's an example command cropping a video to a width of 640 pixels, a height of 640 pixels, and starting the crop from coordinates 900 pixels across and 50 pixels down:

```bash
% npx -y @osaas/cli create eyevinn-ffmpeg-s3 example3 \
  -o awsAccessKeyId="{{secrets.accesskeyid}}" \
  -o awsSecretAccessKey="{{secrets.secretaccesskey}}" \
  -o s3EndpointUrl="https://eyevinnlab-birme.minio-minio.auto.prod-se.osaas.io" \
  -o cmdLineArgs="-i https://vod.demo.osaas.io/osc-reel-9dd16/index.m3u8 -filter:v "crop=640:640:900:50" s3://output/example3/osc-reel-cropped.mp4"
```

<img width="1304" alt="Skärmavbild 2025-06-29 kl  15 56 26" src="https://github.com/user-attachments/assets/38062ee8-61d1-4949-bc27-8de7c93ae258" />

### Convert video to GIF

In this example we convert the OSC reel to an animated GIF.

```bash
% npx -y @osaas/cli create eyevinn-ffmpeg-s3 example4 \
  -o awsAccessKeyId="{{secrets.accesskeyid}}" \
  -o awsSecretAccessKey="{{secrets.secretaccesskey}}" \
  -o s3EndpointUrl="https://eyevinnlab-birme.minio-minio.auto.prod-se.osaas.io" \
  -o cmdLineArgs="-i https://vod.demo.osaas.io/osc-reel-9dd16/index.m3u8 -vf "fps=10,scale=320:-1:flags=lanczos" -c:v gif  s3://output/example4/osc-reel.gif"
```

Here is the resulting file.

![osc-reel](https://github.com/user-attachments/assets/bb6a6fda-095a-405d-bd10-5440023f9037)

## Troubleshooting

Ensure that the secrets you are referring to exists as you get no immediate feedback if that is wrong today.

## Support

Join our [Slack workspace](https://slack.osaas.io/) for real-time support and to connect with other users.