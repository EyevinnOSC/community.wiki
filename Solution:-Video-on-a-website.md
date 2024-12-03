# Video on a website

## Background and starting point
This tutorial is based on the use case where you have video files on your machine and want to stream them on your website or web app.
We will use Open Source Cloud solutions for the entire process, from storage to transcoding and then we will use the Eyevinn web player to play our video. We will also quickly see how we can use the player embedded on our website.

## Prerequisites
1. If you have not already done so, sign up for an OSC account, you can create one on [osaas.io](www.osaas.io).
2. 5 remaining services on your subscription plan or individually purchased the services included in this solution.
3. Minio CLI installed on your system, you can find how to install it on your system on [https://min.io/docs/minio/kubernetes/upstream/index.html](https://min.io/docs/minio/kubernetes/upstream/index.html) (choose your system in the menu, k8s by default).

This solution is based on the following open source projects made available as a service:

- Encore Callback Listener
- Encore Packager
- minio
- SVT Encore
- Valkey
- Filestash (Optional)

This Tutorial expands on [Solution VOD Transcoding](https://docs.osaas.io/osaas.wiki/Solution%3A-VOD-Transcoding.html#about-svt-encore) and some of the steps will be referred to that tutorial. The VOD Transcoding tutorial also has a good visualisation chart of the pipeline.

## Step 1: Create and Setup minio server  

Go to the OSC web interface and navigate to the [minio](https://app.osaas.io/dashboard/service/minio-minio) service. If you like to protect your user name and password go to the tab "Service Secrets" and create a secret for each of them (or only one if you like i.e password). Keep in mind that you have to remember your secret since you won't be able to access them in plain text until the minio server is up and running.

Go back to the tab "Myobjstorages" and click "Create Objstorage". Now we can give our minio storage a name and set our root user and password. Now you can choose to use your secrets.

<img width="451" alt="image" src="https://github.com/user-attachments/assets/ba86a091-5e53-47ac-a2c1-1e6738b0744a">

## Step 2: Setup minio alias and storage buckets

If you have not yet installed the minio CLI, go ahead and do so now.

When installed the first thing we want to do is to copy the URL to our minio server we created on OSC.

<img width="403" alt="image" src="https://github.com/user-attachments/assets/4a55044b-e9ae-4e83-92b9-d9b43a2e9531">

Next, open a terminal of your choice and create a alias for your server:
```bash
mc alias set ALIAS HOSTNAME ACCESS_KEY SECRET_KEY
```
- ALIAS: The name that your server will get
- HOSTNAME: the url that we copied from our instance card on OSC
- ACCESS_KEY: the user name you gave the instance (Service Secret)
- SECRET_KEY: the password you gave the instance (Service Secret)

If we succeeded to create our alias we can get some info on our server:
```bash
mc admin info ALIAS
````

You should get something like this:

<img width="837" alt="image" src="https://github.com/user-attachments/assets/d9dde1dd-2025-4aa3-805f-5140348417ef">

Now we need to setup two buckets, one where we store our video files and one where we store our transcoded videos.
Go ahead and create your buckets with the following command:

```bash
mc mb ALIAS/BUCKET_NAME
```

You can name your buckets as you wish, we are going to create one that we call "videos" and one called "transcode". We can now watch our buckets(make sure you type the alias you gave your server and do not type "alias"):

```bash
mc ls ALIAS
```

Now we have two buckets on our minio server, "videos" and "transcode". Later we need to be able to download our HLS-playlist (index.m3u8) therefore we are going to set the permission to download to our transcode bucket:

```bash
mc anonymous set download ALIAS/BUCKET_NAME
``` 

Now we are soon ready to start transcoding our video file but first we need to upload the file to our video bucket. To do this we have prepared a script that does this for us. You can find the script and how to use it here: [https://github.com/EyevinnOSC/minio-share-script](https://github.com/EyevinnOSC/minio-share-script).

### Filestash Option
You have the option to use Filestash either as a service on OSC or in the browser. We won't go through how to set it up in this tutorial but if you visit [https://www.filestash.app/s3-browser.html](https://www.filestash.app/s3-browser.html) you can quickly get a visual of your storage:

<img width="837" alt="image" src="https://github.com/user-attachments/assets/652f72f8-5a06-45b3-9af2-7898db64c1b2">

## Step 3: Setup transcoding pipeline and create job

Now, when we have setup our storage bucket and have our video file in the cloud, it's time to start transcoding and make the file ready to be streamed. 

To do this we will turn to the [VOD Transcoding](https://docs.osaas.io/osaas.wiki/Solution%3A-VOD-Transcoding.html#) solution docs. **Before you head over to the VOD Transcoding docs** we are going to clarify some things in those docs:

### Setting up SVT Encore:
The SVT Encore service has multiple options that could be added, we only need to give it a name in our case and you can skip the other options (they are optional regardless).

### Encore Packager service:
- Make sure the OutputFolder is the one you created for your transcoded files, if you follow the syntax in this tutorial it should be `transcode`.
- It says AwsAccessKeyId and AwsSecretAccessKey, ignore the naming, this is the username and password you gave your minio server.
- AwsRegion can be skipped in our case.
- S3EndpointUrl, this is the url that you copy from the minio instance card.

### Copying JSON for creating Job
- Don't change the outputFolder, this is the Encore output folder and not the folder where we upload the transcoded files.
- You can use the example JSON code provided but make sure that you provide the correct `progressCallbackUri`. Make sure that you have the endpoint specified at the end, witch is `/encoreCallback`.
- The input array objects property `uri`, here you provide the url that was returned when running the minio share script. 


Now we can move on and setup the pipeline and start transcoding our video.

## Step 4: Access our transcoded files

Now we should have our transcoded files in our bucket `transcode`. The path should look something like this:

```bash
ALIAS/transcode/FOLDER_WITH_SAME_NAME_AS_ORIGINAL_FILE/FOLDER_NAMED_AFTER_JOB_ID/TRANSCODED_FILES
```

Earlier we updated the permissions in our transcoded folder, that means we now can access our HLS-Playlist (**index.m3u8**). The URL is build up as follows:

```bash
URL_TO_YOUR_MINIO_SERVER/transcode/FOLDER_WITH_SAME_NAME_AS_ORIGINAL_FILE/FOLDER_NAMED_AFTER_JOB_ID/index.m3u8
```

## Step 5: Streaming video and usage suggestion 

Let's try stream our video, we will use the Eyevinn web player for this. 
<a href="https://web.player.eyevinn.technology" target="_blank" rel="noopener noreferrer">Go to player</a> 
type (or paste) in the url to your HLS-Playlist in the input and click the load button. Now you should se your video run in the player! Congratulations 🎉 You succeeded to transcode your video!

### Embedded usage

You can use the video in a embedded version. Click the button named `Embed`. Now a snippet of code will show under the video player. Use this code in your project to embed the video on your website.

<img width="1492" alt="image" src="https://github.com/user-attachments/assets/7d896e57-ad9d-413e-a48e-3d82be7ad395">

