# Getting Started
The [SGAI-Proxy](https://github.com/Eyevinn/sgai-ad-proxy) is a simple HTTP proxy server that inserts ads into a video stream. It is designed to be used together with a video player (e.g., AVPlayer) that supports Server Guided Ad Insertion (SGAI). The proxy server intercepts the video stream from the origin server and inserts ads into the media playlist as interstitials at specified time points.

## Prerequisites

- If you have not already done so, sign up for an OSC account.

## Step 1: Generate a source stream with [Test Source HLS Live](https://app.osaas.io/dashboard/service/eyevinn-docker-testsrc-hls-live)

Click on the button "Create testsource" in the web user interface. And name the test source stream (e.g., sgai).

<img width="634" alt="Screenshot 2024-11-12 at 14 33 36" src="https://github.com/user-attachments/assets/9d7a15c6-2ccb-4e17-a6ba-02253406571a">

Then the stream will be available at https://${TENANT_ID}-${SOURCE_NAME}.eyevinn-docker-testsrc-hls-live.auto.prod.osaas.io/loop/master.m3u8

For example, https://eyevinnlab-sgai.eyevinn-docker-testsrc-hls-live.auto.prod.osaas.io/loop/master.m3u8

## Step 2: (Optional) Preview the origin stream in Safari

## Step 3: Create a [Test Ad Server](https://app.osaas.io/dashboard/service/eyevinn-test-adserver) instance
Click on the "Create test-adserver" button and name it (e.g., sgai).

<img width="634" alt="Screenshot 2024-11-12 at 14 38 16" src="https://github.com/user-attachments/assets/f5b16b4c-dc33-4d63-990c-53cae54de9da">

Then the VAST endpoint will be https://${TENANT_ID}-${AD_SERVER_NAME}.eyevinn-test-adserver.auto.prod.osaas.io/api/v1/vast

For example, https://eyevinnlab-sgai.eyevinn-test-adserver.auto.prod.osaas.io/api/v1/vast

To request ad breaks, one could use URL: https://eyevinnlab-sgai.eyevinn-test-adserver.auto.prod.osaas.io/api/v1/vast?dur=[template.duration]&uid=[template.sessionId]&ps=[template.pod]

Here the _dur_ and _ps_ specify the duration and ad number of the break while _uid_ stands for the user ID. Query parameter values like [template.*] will be handled by the proxy server later.

## Step 4: Create a [SGAI proxy](https://app.osaas.io/dashboard/service/eyevinn-sgai-ad-proxy) instance
Click on the "Create proxy" button.

<img width="634" alt="Screenshot 2024-11-12 at 14 44 38" src="https://github.com/user-attachments/assets/b23cc85e-ef57-4d60-a46e-9f177a0f7da6">

1. Fill in a name (e.g., demo)
2. Parse Test Ad Server VAST endpoint from Step 3: https://eyevinnlab-sgai.eyevinn-test-adserver.auto.prod.osaas.io/api/v1/vast?dur=[template.duration]&uid=[template.sessionId]&ps=[template.pod]
3. And Origin URL from Step 1: https://eyevinnlab-sgai.eyevinn-docker-testsrc-hls-live.auto.prod.osaas.io/loop/master.m3u8
4. Choose insertion mode: dynamic
5. Skip the rest and create it

<img width="448" alt="Screenshot 2024-11-12 at 14 50 59" src="https://github.com/user-attachments/assets/acbdcb8c-ee38-403b-93e4-06c4d9e72a25">

Then the proxied stream will be available at https://${TENANT_ID}-${PROXY_NAME}.eyevinn-sgai-ad-proxy.auto.prod.osaas.io/loop/master.m3u8

For example, https://eyevinnlab-demo.eyevinn-sgai-ad-proxy.auto.prod.osaas.io/loop/master.m3u8

## Step 5: Preview the stream in AVPlayer

## Step 6: Insert ad breaks with the `curl` command
via `/command` endpoint

For example, `curl https://eyevinnlab-demo.eyevinn-sgai-ad-proxy.auto.prod.osaas.io/command?in=0&dur=10&pod=2`