# Getting Started
The [SGAI-Proxy](https://github.com/Eyevinn/sgai-ad-proxy) is a simple HTTP proxy server that inserts ads into a video stream. It is designed to be used together with a video player (e.g., QuickTime Player) that supports Server Guided Ad Insertion (SGAI). The proxy server intercepts the video stream from the origin server and inserts ads into the media playlist as interstitials at specified time points.

## Prerequisites

- If you have not already done so, sign up for an OSC account.

## Step 1: (Optional) Create the origin stream
You can use any HLS (VoD or Live) stream as the origin stream. For testing with a VoD stream, consider using the [OSC demo reel](https://lab.cdn.eyevinn.technology/osc/osc-reel/a4e1156e-f872-455f-9f1f-be73b5effba8/index.m3u8) as input. Alternatively, you can use your own HLS stream, such as a live stream hosted on your server, as the origin stream.

Another option is to create a test stream using the [Test Source HLS VoD](https://app.osaas.io/dashboard/service/eyevinn-docker-testsrc-hls-vod) service. To do this, click the "Create testsource" button in the web interface and provide a name for the test source stream (e.g., sgai).

<img width="634" alt="Screenshot 2024-11-12 at 14 33 36" src="https://github.com/user-attachments/assets/9d7a15c6-2ccb-4e17-a6ba-02253406571a">

Then the stream will be available at https://${TENANT_ID}-${SOURCE_NAME}.eyevinn-docker-testsrc-hls-live.auto.prod-se.osaas.io/loop/master.m3u8

For example, https://eyevinnlab-sgai.eyevinn-docker-testsrc-hls-live.auto.prod-se.osaas.io/loop/master.m3u8

## Step 2: (Optional) Preview the origin stream in Safari
Open the stream URL in Safari to preview the content. This step is optional but can help you verify that the stream is working correctly before proceeding with ad insertion.

## Step 3: Create a [Test Ad Server](https://app.osaas.io/dashboard/service/eyevinn-test-adserver) instance
Click on the "Create test-adserver" button and name it (e.g., sgai).

<img width="634" alt="Screenshot 2024-11-12 at 14 38 16" src="https://github.com/user-attachments/assets/f5b16b4c-dc33-4d63-990c-53cae54de9da">

Then the VAST endpoint will be https://${TENANT_ID}-${AD_SERVER_NAME}.eyevinn-test-adserver.auto.prod-se.osaas.io/api/v1/vast

For example, https://eyevinnlab-sgai.eyevinn-test-adserver.auto.prod-se.osaas.io/api/v1/vast

To request ad breaks, one could use URL: https://eyevinnlab-sgai.eyevinn-test-adserver.auto.prod-se.osaas.io/api/v1/vast?dur=[template.duration]&uid=[template.sessionId]&ps=[template.pod]

Here the _dur_ and _ps_ specify the duration and ad number of the break while _uid_ stands for the user ID. Query parameter values like [template.*] will be handled by the proxy server later.

## Step 4: (Optional) Create an Ad Normalizer instance
Optionally, you can use the [Ad Normalizer service] (https://github.com/EyevinnOSC/community/wiki/Service:-Ad-Normalizer) to proxy the test ad server. This service acts as middleware between an ad server and our SGAI proxy which needs processed assets for stitching or playback. The ad normalizer accepts VAST requests and returns a list containing the relevant creatives that are immediately available to stream. Creatives that have not been processed are sent to SVT Encore for transcoding.

## Step 5: Create a [SGAI proxy](https://app.osaas.io/dashboard/service/eyevinn-sgai-ad-proxy) instance
Click on the "Create proxy" button.

<img width="467" alt="Skärmavbild 2025-05-26 kl  12 36 22" src="https://github.com/user-attachments/assets/06c89180-bf0e-4706-9c6f-d14e230299a8" />

1. Fill in a name (e.g., demo)
2. Parse Test Ad Server VAST endpoint from Step 3: https://eyevinnlab-sgai.eyevinn-test-adserver.auto.prod-se.osaas.io/api/v1/vast?dur=[template.duration]&uid=[template.sessionId]&ps=[template.pod]
3. (Optional) Or Ad normalizer VAST endpoint from Step 4: https://eyevinnlab-sgai.eyevinn-ad-normalizer.auto.prod-se.osaas.io/api/v1/vast?dur=[template.duration]&uid=[template.sessionId]&ps=[template.pod]
4. And Origin URL from Step 1: https://eyevinnlab-sgai.eyevinn-docker-testsrc-hls-live.auto.prod-se.osaas.io/loop/master.m3u8
5. Choose insertion mode: dynamic
6. Skip the rest and create it

Then the proxied stream will be available at https://${TENANT_ID}-${PROXY_NAME}.eyevinn-sgai-ad-proxy.auto.prod-se.osaas.io/${PATH_TO_PLAYLIST}

For example, https://eyevinnlab-demo.eyevinn-sgai-ad-proxy.auto.prod-se.osaas.io/loop/master.m3u8

Alternatively, if the origin stream is VoD e.g., https://lab.cdn.eyevinn.technology/osc/osc-reel/a4e1156e-f872-455f-9f1f-be73b5effba8/index.m3u8, the proxied stream will be available at https://eyevinnlab-demo.eyevinn-sgai-ad-proxy.auto.prod-se.osaas.io/osc/osc-reel/a4e1156e-f872-455f-9f1f-be73b5effba8/index.m3u8

## Step 6: View the stream in QuickTime Player
Open the stream URL in QuickTime Player to view the proxied stream.

## Step 7: Insert ad breaks with the `curl` command
via `/command` endpoint

For example, `curl https://eyevinnlab-demo.eyevinn-sgai-ad-proxy.auto.prod-se.osaas.io/command?in=0&dur=10&pod=2`

This command will insert an ad break at 0 seconds to the live edge with a duration of 10 seconds and a pod number of 2. 

## Step 8: (Optional) Static ad insertion for VoD streams
If you want to insert ads into a VoD stream, you **MUST** choose `static` ad insertion mode instead. This is essential for VoD streams, as they do not support real-time ad insertion.

This option will create a fixed set of ad breaks in advance and have them inserted into the stream without the need for dynamic ad requests. It is useful for testing purposes or when you want to have a predictable ad experience. However, it may not be suitable for all use cases, as it does not allow for real-time ad decisioning or targeting.

## Step 9: Test with custom fragmented MP4 assets
In cases where the video player only accepts fMP4 assets but the ad server only returns raw MP4 assets, one could specify a test asset via field TestAssetUrl, e.g., https://eyevinnlab-adtracking.minio-minio.auto.prod-se.osaas.io/tutorial/index.m3u8. Then the proxy will replace the raw MP4 assets from ad server with this fMP4 asset.
