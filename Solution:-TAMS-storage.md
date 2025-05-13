# Getting Started

[TAMS Gateway](https://app.osaas.io/dashboard/service/eyevinn-tams-gateway) is a POC of the Time-addressable Media Store (TAMS) that stores segmented media flows by combining a media store that holds the individual media flow segments with a service that provides a database index for these segments.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io)
- Requires 3 available services in your plan. If you have no available services in your plan you can purchase each service individually or upgrade your plan.

## Step 1: Create a database

Create a NoSQL database for the TAMS Gateway system by navigating to the [CouchDB open web service](https://app.osaas.io/dashboard/service/apache-couchdb). Click on the button "Create couchdb".
<p align="center">
<img width="458" alt="Screenshot 2025-05-13 at 09 01 02" src="https://github.com/user-attachments/assets/3b0409c0-6f9d-4d04-beaa-56e715404349" />
</p>

Give the database instance a name and enter a secret admin password.

When the database is up and running click on the instance card. Take a note of the URL and AdminPassword to the database instance.

<p align="center">
<img width="425" alt="Screenshot 2025-05-13 at 12 11 58" src="https://github.com/user-attachments/assets/e646abc7-64b3-4fb2-b510-759c3f40d9db" />
</p>

Login with the username "admin" and enter the AdmindPassword that you set.

<p align="center">
<img width="400" alt="Screenshot 2025-05-13 at 09 03 59" src="https://github.com/user-attachments/assets/d479f87d-a519-431a-a9a7-36579e323316" />
</p>

Click on the button Create Database in the top right corner and create 3 databases with the names "flows", "sources" and "segments.

<p align="center">
<img width="200" alt="Screenshot 2025-05-13 at 09 04 17" src="https://github.com/user-attachments/assets/aecef53a-2862-424c-a857-fd19c23f66c2" />
<img width="200" alt="Screenshot 2025-05-13 at 09 04 26" src="https://github.com/user-attachments/assets/220a685e-02bf-4793-ae54-d8071fd539d2" />
<img width="200" alt="Screenshot 2025-05-13 at 09 04 47" src="https://github.com/user-attachments/assets/1a7222bd-0f2e-473c-a7ae-b2d9427096a1" />
</p>

Your should now see:
<p align="center">
<img width="400" alt="Screenshot 2025-05-13 at 09 05 05" src="https://github.com/user-attachments/assets/997cb092-b6f4-4c3d-b764-16b2e870cb6b" />
</p>

## Step 2: Create an S3 Storage for the segments

Create a minio S3 Storage by navigating to the [Minio open web service](https://app.osaas.io/dashboard/service/minio-minio). Click on the button "Create objstorage".

<p align="center">
<img width="458" alt="Screenshot 2025-05-13 at 09 02 34" src="https://github.com/user-attachments/assets/19b7dfc3-81b4-46ae-864b-82ab76a0f0bf" />
</p>

Give the minio instance a name, a RootUSer and a RootPassword. Take a note of the URL, RootUser and RootPassword of the minio instance. If you have forgotten these, you can click on the three dots at the top right of the card and then click on "Instance parameters".

## Step 3: Create a TAMS Gateway

Now go back to the Eyevinn Open Source Cloud web console and navigate to the [TAMS Gateway web service](https://app.osaas.io/dashboard/service/eyevinn-tams-gateway). Create a new gateway by clicking on the button "Create gateway".

<p align="center">
<img width="485" alt="Screenshot 2025-05-13 at 09 07 52" src="https://github.com/user-attachments/assets/6ecfa964-ead9-48a7-b33c-a9c756be1a39" />
</p>

Entering the values:

- Name: `<name of your TAMS Gateway>`
- DbUrl: `<URL to your couchDB instance>`
- DbUserName: `admin`
- DbPassword: `<AdminPassword to your couchDB instance>`
- AwsAccessKeyId: `<RootUser to your minio instance>`
- AwsSecretAccessKey: `<RootPassword to your minio instance>`
- S3EndpointUrl: `<URL to your minio instance>`

When the instance is up and running click on the card.

You should now see "TAMS-Gateway - OK". This means TAMS Gateway is up and running.

<p align="center">
<img width="458" alt="Screenshot 2025-05-13 at 12 12 39" src="https://github.com/user-attachments/assets/304d1770-1864-4328-b670-218baa3451a6" />
</p>


## Step 4: Create a SAT Token

To access the API of your TAMS Gateway you will need an SAT (Service Access Token). To create an SAT Token first go back to the Eyevinn Open Source Cloud web console and navigate to "Settings" at the bottom left and then go to the "API" tab. Copy your "Personal Access Token".

<p align="center">
<img width="458" alt="Screenshot 2025-05-13 at 12 13 12" src="https://github.com/user-attachments/assets/5795a858-b3aa-4243-94a7-9b37600ae867" />
</p>


 Now, using npx (you need npm installed), you can create an SAT Token. In a console enter:
```
export OSC_ACCESS_TOKEN=<PAT TOKEN>
```
then enter:
```
npx -y @osaas/cli service-access-token eyevinn-tams-gateway
```
Take note of your SAT Token.

## Step 5: Using the TAMS Gateway API

Our goal is to create a flow (which is stored in our couchDB) and store some segments to our minio S3 Storage which can then be used to play some media. To interact with our TAMS Gateway API we can use an API client like ThunderClient or Postman or simply CURL to the API. In the following examples we will be using ThunderClient.

To view the Swagger documentation of your TAMS Gateway API you can navigate in your browser to:
```
<URL to your TAMS Gateway instance>/docs
```

All requests to the API need to be authenticated with our SAT Token. Use the "Authorization" header with the value

```
Bearer <SAT Token>
```

<p align="center">
<img width="458" alt="Screenshot 2025-05-13 at 12 13 45" src="https://github.com/user-attachments/assets/8858ec31-ebe4-4a74-8837-056a4ab59281" />
</p>


## Step 6: Create a Flow

In this example we will use the values:
- flowId: "FlowID"
- sourceId: "SourceID".

To create a flow we will be making a PUT request to:
```
<URL to your TAMS Gateway instance>/flows/:id
```

Where :id is our flowId. We will also include the JSON body:

<details>
<summary>Click me to view body</summary>

```
{
  "id": "FlowID",
  "source_id": "SourceID",
  "label": "string",
  "description": "string",
  "created_by": "string",
  "updated_by": "string",
  "tags": {
    "additionalProp1": "string",
    "additionalProp2": "string",
    "additionalProp3": "string"
  },
  "metadata_version": "string",
  "generation": 0,
  "created": "string",
  "metadata_updated": "string",
  "segments_updated": "string",
  "read_only": true,
  "codec": "string",
  "container": "string",
  "avg_bit_rate": 0,
  "max_bit_rate": 0,
  "segment_duration": {
    "numerator": 0,
    "denominator": 0
  },
  "timerange": "string",
  "flow_collection": [
    {
      "id": "string",
      "role": "string",
      "container_mapping": {
        "track_index": "string",
        "format_track_index": "string",
        "audio_track": {
          "channel_numbers": [
            0
          ],
          "channel_range": "string"
        },
        "mp2ts_container": {
          "pid": 0
        },
        "mxf_container": {
          "package_uid": "string",
          "track_id": "string"
        },
        "isobmmf_container": {
          "track_id": 0
        }
      }
    }
  ],
  "collected_by": "string",
  "container_mapping": {
    "track_index": "string",
    "format_track_index": "string",
    "audio_track": {
      "channel_numbers": [
        0
      ],
      "channel_range": "string"
    },
    "mp2ts_container": {
      "pid": 0
    },
    "mxf_container": {
      "package_uid": "string",
      "track_id": "string"
    },
    "isobmmf_container": {
      "track_id": 0
    }
  },
  "format": "string",
  "essence_parameters": {
    "frame_rate": {
      "numerator": 0,
      "denominator": 0
    },
    "frame_width": 0,
    "frame_height": 0,
    "bit_depth": 0,
    "interlace_mode": "string",
    "colorspace": "string",
    "transfer_characteristics": "string",
    "aspect_ratio": {
      "numerator": 0,
      "denominator": 0
    },
    "pixel_aspect_ratio": {
      "numerator": 0,
      "denominator": 0
    },
    "component_type": "string",
    "horiz_chroma_subs": 0,
    "vert_chroma_subs": 0,
    "unc_parameters": {
      "unc_type": "string"
    },
    "avc_parameters": {
      "profile": 0,
      "level": 0,
      "flags": 0
    }
  }
}
```
</details>    
<br>
If the request responds with a 401 then something went wrong in step 5. You should see something like this:

<p align="center">
<img width="458" alt="Screenshot 2025-05-13 at 11 10 08" src="https://github.com/user-attachments/assets/04451a97-f859-4dcf-b260-aeb4334fe6c8" />
</p>


The TAMS Gateway automatically creates a source with the sourceID provided. If you check your couchDB "flows" and "sources" databases you should see the newly created flow and source.

<p align="center">
<img width="458" alt="Screenshot 2025-05-13 at 12 15 22" src="https://github.com/user-attachments/assets/096f6e49-88e7-4c2c-b030-976c02ad0756" />
</p>


## Step 7: Storing segments

To create storage for our segments we must first make a POST request with an empty body to:
```
<URL to your TAMS Gateway instance>/flows/:id/storage
```

In the response object you should see 2 arrays:
- pre: This is for actions the client should do before uploading segments. In this case we want to create buckets in our S3 Minio Storage using the "put_url" and the XML body under "body".
- media_objects: Once the buckets have been created we can now store our media segments in the S3 Minio Storage using the "put_url". You should store one segment per object.

<p align="center">
<img width="458" alt="Screenshot 2025-05-13 at 12 16 14" src="https://github.com/user-attachments/assets/492c9eb4-cdc9-433e-b245-43ba8c28c271" />
</p>


Once the media segments have been stored you can now make a POST request for each segment to:
```
<URL to your TAMS Gateway instance>/flows/:id/segments
```

Include the JSON body:
<details>
<summary>Click me to view body</summary>

```
{
  "object_id": <object_id>,
  "timerange": <timrange>,
  "sample_count": 0,
  "sample_offset": 0
}
```
</details>    
<br>

Where:
- object_id: the bucket object id
- timerange: the timerange of the segment using the following notation [minutes:seconds_minutes:seconds) e.g. [0:0_0:5)

<p align="center">
<img width="458" alt="Screenshot 2025-05-13 at 12 18 26" src="https://github.com/user-attachments/assets/bc8aaead-443d-4442-9cbe-117f8c9ff8c8" />
</p>


The segments are now stored in the S3 Minio Storage and we have saved their object_id and timerange in the couchDB.

## Step 8: Fetching segments for playback

To fetch our media segments from our S3 Minio Storage we can make a GET request to:
```
<URL to your TAMS Gateway instance>/flows/:id/segments?timerange=<timerange>
```

Where we can specify the query parameters:
- timerange: the segments timerange boundaries. e.g. ?timerange=[0:00_0:05) will fetch the segment(s) for the first 5 seconds of media.

<p align="center">
<img width="458" alt="Screenshot 2025-05-13 at 12 18 45" src="https://github.com/user-attachments/assets/d901fab3-7d8d-4962-a02b-9fa626ba2f1f" />
</p>

Using the get_urls you can now fetch your media segments from the S3 Minio Storage.

## Additional information
[TAMS Gateway Github](https://github.com/Eyevinn/tams-gateway)    
[BBC TAMS API](https://bbc.github.io/tams/main/index.html)
