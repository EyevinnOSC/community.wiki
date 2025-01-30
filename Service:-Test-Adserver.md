# Getting Started

This guide will show you how to set up and use a Test Ad Server, which can be used in different testing contexts.
For example to verify what query parameters are passed from the client device through the SSAI component as it stores all received query parameters for a request (session).
Another example is to verify that client devices implement correct tracking as the VAST response contains tracking URLs back to the test ad server. All tracked events for a session are stored and can be obtained by the API.
And can be used as an Ad server for testing server-side ad-insertion (SSAI) stitching as the VAST response always contains ads and creatives.

Providing this service is the open source project [Test Ad Server](https://app.osaas.io/dashboard/service/eyevinn-test-adserver) and it is available as a service in Open Source Cloud.

# Prerequisites

- If you have not already done so, sign up for an [OSC account](https://app.osaas.io/).

# Limitations
 - VAST

# Step 1: Access the Service Page

Log on to Open Source Cloud and navigate to the "Test Adserver" page. Take help of the service search bar at the top if needed.

![image](https://github.com/user-attachments/assets/09fa196e-7471-42a9-9e81-c320a392a82d)

# Step 2: Create your Test Adserver Service

Enter the name of the Test Adserver, for example `demo`. When created, the Test Adserver is available at `https://<tenant>-demo.eyevinn-test-adserver.auto.prod.osaas.io` where `<tenant>` is the id of your tenant.

![image](https://github.com/user-attachments/assets/98cf912f-4d55-49cd-8422-ac4dd5eef166)


## Step 2.1: (Optional) Set Custom Ads videos
You also have the option to configure an `MRSS_ORIGIN`, this is used for deciding what ad creatives (mp4-files) the Test Adserver should select from when generating a VAST/VMAP response.
![image](https://github.com/user-attachments/assets/cf6fc0cd-b048-4d70-b00d-867f8dddef00)

Before you enter the origin URL, you will need to create a test ad server MRSS file containing your desired ads, following the defined MRSS structure documented in [Test AdServer Docs](https://github.com/Eyevinn/test-adserver?tab=readme-ov-file#mrss-feed-structure). Here is one example of a MRSS feed with a 15s and a 30s ad video.
```xml
<?xml version="1.0" encoding="utf-8"?>
<feed xmlns="http://www.w3.org/2005/Atom">
  <title>Open Source Cloud Test Ads</title>
  <id>osc-test-ads</id>
  <updated>2025-11-24T19:00:00Z</updated>
  <entry>
    <id>volvo-15s</id>
    <universalId>OSC001</universalId>
    <link>https://testcontent.eyevinn.technology/ads/volvo-15s.mp4</link>
    <duration>00:00:15</duration>
    <bitrate>10041</bitrate>
    <width>1920</width>
    <height>1080</height>
    <codec>H.264</codec>
  </entry>
  <entry>
    <id>eyevinn-stswe-30s</id>
    <universalId>EYEVINN001</universalId>
    <link>https://testcontent.eyevinn.technology/ads/stswe-ad-30sec.mp4</link>
    <duration>00:00:30</duration>
    <bitrate>10041</bitrate>
    <width>1920</width>
    <height>1080</height>
    <codec>H.264</codec>
  </entry>
</feed>
```
Once you have an MRSS file, you'll need to store it somewhere where it is accessible on the public internet, on github, on AWS S3, on Google Drive, or perhaps you could even store it with MinIO hosted on Open Source Cloud, check out this guide for som help with that [MinIO in OSC Guide](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html#https-access-to-bucket). 
Once stored and accessible, then you can create a Test AdServer and input the origin URL to your very own MRSS file. 
OK, so the origin URL goes in `MRSS_ORIGIN`, but what about the rest? The actual path to the MRSS file? The answer to those questions are found in the next step

# Step 3: Making a VAST Request

Once you have created your Test Adserver, the interactive Swagger documentation of the Test Adserver API will be available at 
`https://<tenant>-demo.eyevinn-test-adserver.auto.prod.osaas.io/api/docs/static/index.html`. Useful for learning how to make correct API calls to the Test Adserver.

Try out making a VAST request on the `/vast` endpoint. The required parameters are:
- dur
- uid
![image](https://github.com/user-attachments/assets/9a0e59b2-ad5a-4773-8f1e-f3b5a515522f)

Optional: Is you want the Test Adserver to select ad videos from your custom MRSS feed, then put the path to your MRSS file in the `coll`
queryparameter. 

I.e. If your MRSS file is located at `https://developer99.github.io/mrssstore/myads.mrss`
then you'd set `MRSS_ORIGIN=https://developer99.github.io/mrssstore/` and `&coll=myads.mrss`

![image](https://github.com/user-attachments/assets/a8c308ec-269c-4bf8-bf99-18846fa6cae7)
 