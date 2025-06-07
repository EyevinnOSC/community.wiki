# Getting Started

Create a streaming package from an ABR bundle with [Shaka Packager](https://app.osaas.io/dashboard/service/eyevinn-shaka-packager-s3) running as a job in Eyevinn Open Source Cloud. An open web service to prepare your videos for online distribution (streaming) without having to host your own infrastructure for it.

## Prerequisites

- If you have not already done so, [sign up for an OSC account](https://app.osaas.io/).
- An ABR bundle for your video files stored on a storage bucket. Can be created using the [open web service Encore](https://docs.osaas.io/osaas.wiki/Service%3A-SVT-Encore.html) and stored using the [open web service Minio](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html).

## Step 1: Create an ABR bundle

Create an ABR bundle by following the [SVT Encore tutorial](https://docs.osaas.io/osaas.wiki/Service%3A-SVT-Encore.html). Once completed this guide, you should now have an ABR bundle in your output bucket with the following files:

```
% export AWS_ACCESS_KEY_ID=<minio-username>
% export AWS_SECRET_ACCESS_KEY=<minio-password>
% aws s3 --endpoint-url=<minio-endpoint-url> ls s3://output/tutorial/
[2025-01-28 12:12:26 CET] 519KiB STANDARD tutorial_12x20_160x90_thumbnail_map.jpg
[2025-01-28 12:12:28 CET] 1.7MiB STANDARD tutorial_STEREO.mp4
[2025-01-28 12:12:26 CET]  70KiB STANDARD tutorial_thumb01.jpg
[2025-01-28 12:12:26 CET]  45KiB STANDARD tutorial_thumb02.jpg
[2025-01-28 12:12:27 CET]  47KiB STANDARD tutorial_thumb03.jpg
[2025-01-28 12:12:28 CET]  18MiB STANDARD tutorial_x264_1312.mp4
[2025-01-28 12:12:27 CET]  28MiB STANDARD tutorial_x264_2069.mp4
[2025-01-28 12:12:27 CET]  41MiB STANDARD tutorial_x264_3100.mp4
[2025-01-28 12:12:27 CET] 5.4MiB STANDARD tutorial_x264_324.mp4
[2025-01-28 12:12:26 CET]  12MiB STANDARD tutorial_x264_806.mp4
```
