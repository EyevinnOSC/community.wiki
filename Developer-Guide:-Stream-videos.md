# Stream Videos

Upload and play back your video files in your application using open web services in five minutes or less.

## In this guide

1. Get an API Access Token and setup project.
2. Setup a video processing pipeline for streaming.
3. Upload and process video

## Prerequisites

- An [Eyevinn Open Source Cloud](https://app.osaas.io) account.
- An active Business plan or higher. See [pricing](https://www.osaas.io/pricing) for more details.

## Get an API Access Token and setup project

Navigate to [Settings / API](https://app.osaas.io/dashboard/settings/api) in the Eyevinn Open Source Cloud web console.

![Skärmavbild 2025-01-30 kl  22 54 07](https://github.com/user-attachments/assets/e72f85e4-c740-4183-9f16-14c8c8b95b31)

Copy this token and store in your shell's environment in the environment variable `OSC_ACCESS_TOKEN`.

```
% export OSC_ACCESS_TOKEN=<access-token-copied-above>
```

Setup a NodeJS project.

```
% mkdir vod
% cd vod
% npm init
```

Install the Javascript client SDK.

```
% npm install --save @osaas/client-core @osaas/client-transcode
```

Create a file called `vod.js` and open it in your favorite editor.
