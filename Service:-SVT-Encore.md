# Getting Started

SVT Encore is a scalable video transcoding tool, built on Open Source giants like FFmpeg and Redisson.

Encore was created to scale, and abstract the transcoding power of FFmpeg, and to offer a simple solution for Transcoding - Transcoding-as-a-Service.

Encore is aimed at the advanced technical user that needs a scalable video transcoding tool - for example, as a part of their VOD (Video On Demand) transcoding pipeline.

The version of SVT Encore run in Eyevinn OSC is compiled from sources available at https://github.com/Eyevinn/encore. This version may contain features that have not yet been incorporated in the upstream repository at https://github.com/svt/encore.

This tutorial walks you through how to get started with transcoding using SVT Encore in Eyevinn Open Source Cloud.

## Prerequisites

- If you have not already done so, sign up for an OSC account.
- A MinIO server instance in Eyevinn Open Source Cloud or an account at a storage cloud provider (Akamai, AWS, etc)

## Step 1: Create storage buckets

Create an input and output storage bucket at your storage provider by following their instructions on how to create a bucket.

- [MinIO in Eyevinn Open Source Cloud](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html)
- [Akamai](https://techdocs.akamai.com/cloud-computing/docs/create-and-manage-buckets)
- [AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html)

In this tutorial we have created the two buckets `input` and `output` in a MinIO storage instance in Eyevinn Open Source Cloud. We have uploaded an example video to the input bucket using the MinIO client.

```
% mc alias set encore https://eyevinnlab-encore.minio-minio.auto.prod.osaas.io *** ***
% mc put VINN.mp4 encore/input/
...loads/VINN.mp4: 29.40 MiB / 29.40 MiB  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  10.79 MiB/s 2s
```

## Step 2: Obtain access keys

Obtain the access keys and endpoint URLs from the cloud storage provider:

- [MinIO in Eyevinn Open Source Cloud](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html)
- [Akamai](https://techdocs.akamai.com/cloud-computing/docs/manage-access-keys)
- [AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-iam.html)

## Step 3: Create an SVT Encore queue

