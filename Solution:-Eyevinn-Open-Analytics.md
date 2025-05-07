# Eyevinn Open Analytics

## Background and starting point
The Eyevinn Player Analytics Specification (EPAS) is an open sourced framework and specification for tracking events from video- and audio players. It is a modular framework where you can pick and choose the modules you need.

This tutorial is based on the use case where you have a streaming solution up, and running and you want to gather analytics. We will use Open Source Cloud as well as open source components to achieve this. 



![epas_osc (3)](https://github.com/user-attachments/assets/25e2ad54-9b0b-4d96-bc83-b2300cfd111f)

_Figure 1: Eyevinn Open Analytics_


This solution is based on the following open source projects made available as services or components:
* [Player Analytics Specification](https://github.com/Eyevinn/player-analytics-specification) - describes EPAS (Eyevinn Player Analytics Specification) an open specification that defins a standard for implementing analytics in any video/audio player.
* [Player Analytics Client SDK Web](https://github.com/Eyevinn/player-analytics-client-sdk-web) - describes the client component available for web development
* [Player Analytics Client SDK Android](https://github.com/Eyevinn/player-analytics-client-sdk-android) - describes the client component available for android development.
* [Player Analytics Client SDK Swift](https://github.com/Eyevinn/player-analytics-client-sdk-swift) - describes the client component available for iOS, iPadOS, watchOS, tvOS and MacOS.
* [Player Analytics Eventsink](https://app.osaas.io/dashboard/service/eyevinn-player-analytics-eventsink)  - describes the eventsink service that receives the data from the players and pushes the data on to a processing queue.
* [SmoothMQ Service](https://app.osaas.io/dashboard/service/poundifdef-smoothmq) - an open source drop-in-replacement for SQS.
* [Player Analytics Worker](https://app.osaas.io/dashboard/service/eyevinn-player-analytics-worker) - describes the worker-service that picks up events written to the processing queue and writes them to a database.
* [ClickHouse Service](https://app.osaas.io/dashboard/service/clickhouse-clickhouse) -  a fast and resource efficient real-time data warehouse and open-source database.

## Prerequisites
* If you have not already done so, sign up for an OSC account, you can create on on [osaas.io](https://www.osaas.io/).
* OSC Command line tool [installed](https://docs.osaas.io/osaas-api-docs/docs/cli/usage.html). You need version v 0.14.2 or higher.
* AWS CLI to create a queue
```
% brew install awscli
```


## Overview
We have to implement a client ([Web](https://github.com/Eyevinn/player-analytics-client-sdk-web), [Android](https://github.com/Eyevinn/player-analytics-client-sdk-android) or [iOS](https://github.com/Eyevinn/player-analytics-client-sdk-swift)), connect it with a [Player Analytics Eventsink](https://app.osaas.io/dashboard/service/eyevinn-player-analytics-eventsink) that writes out the events on a queue handled by [SmoothMQ](https://app.osaas.io/dashboard/service/poundifdef-smoothmq). This queue is processed by the [Player Analytics Worker](https://app.osaas.io/dashboard/service/eyevinn-player-analytics-worker) who persists the data in a database, here served by [ClickHouse](https://app.osaas.io/dashboard/service/clickhouse-clickhouse). 


> [!NOTE]
> Throughout this guide it is important that you keep track of your secrets and the values assigned to them. In this guide we will use the following Secret Names and Secret Values as can be seen in the table below.
>
> | Service | Service Secret Name | Secret Value | Description |
> | - | :---: | - | - |
> | Eventsink | <p>-<p/> | _mysink_ | The name of the Player Analytics Eventsink instance |
> | SmoothMQ | - | _myqueuename_ | The name of the message-queue |
> | SmoothMQ | `mqaccesskey` | _mymqaccessvalue_ | The Access Key for the queue |
> | SmoothMQ | `mqsecretkey` | _mymqsecretvalue_ | The Secret Key for the queue |
> | Click House | - | _myclickdbinstance_ | The name of the ClickHouse DB-instance |
> | Click House | `myclickdb`| _myclickdbname_ | The name of your database |
> | Click House | `clickdbuserkey`| _myclickdbuservalue_ | The Admin user for your DB |
> | Click House | `clickdbsecretkey`| _myclickdbsecretvalue_ | The password used for your user |
> | Worker | - | _myworkername_ | The name of the Player Analytics Worker instance |
>
> _Table 1: Secrets used in this guide. Step 2 & 3_
>
> Feel free to fill out the name of your keys and your secret values in the table for easy access throughout this guide. 
>
> When we refer to these secret-keys or secret-values we will do it with a `<` `>`-notation. <br/>
> Example: <br/>
> `<mysecretusername>` - refers to _your_ secret key that corresponds to `mysecretusername` in Table 1 <br/>
> likewise <br/>
> _\<myuser\>_ - refers to _your_ secret value that corresponds to _myuser_ in Table1.

## Step 1: Client setup
The SDK:s comes with an informative ReadMe that describes how to incorporate them in your app. Both Android-, Swift- and web-SDK:s all try to be so easy to implement that you only initialize them and then the SDK:s do the rest and you don't have to do anything more. You can find the client-setups here for [Web](https://github.com/Eyevinn/player-analytics-client-sdk-web), [Android](https://github.com/Eyevinn/player-analytics-client-sdk-android) and [iOS](https://github.com/Eyevinn/player-analytics-client-sdk-swift).

Further information regarding the different events and the SEPA specification describing the event-flow can you read here in [Player Analytics Specification](https://github.com/Eyevinn/player-analytics-specification/tree/main) that is useful for all clients. 
<br/><br/>

## Step 2: Smooth MQ setup
[SmoothMQ](https://app.osaas.io/dashboard/service/poundifdef-smoothmq) is a drop-in-replacement for SQS and it is used by the Player Analytics Eventsink as a messageing queue. 

You will need your OSC Personal Access Token since we are going to use the OSC CLI. This you can find by clicking on the Settings link, down on your left side. This will display your Account-page. To the right of the Account-tab is a tab called `{ } API`, and when you click there you will see your Personal Access Token. Click the copy-symbol.

In the terminal type this:
```
% export OSC_ACCESS_TOKEN=<Paste your OSC Personal Access Token here>
```
Now your OSC Personal Access Token is saved for this terminal-session.

Create the two SmoothMQ service secretes in the OSC web user interface.
Click the `Create message-queue +`-button and fill in the dialog that follows with your values: `Name` =  _Table1.\<myqueuename\>_, `AccessKey` = _Table1.\<mqaccesskey\>_, and `SecretKey` = _Table1.\<mqsecretkey\>_

![Screenshot 2025-04-29 at 22 48 36](https://github.com/user-attachments/assets/f712663b-7f96-4123-809d-1175c0ddf921)

_Figure 2. SmoothMQ parameters_

And click the `Create`-button.

If you click on the tab-link "My message-queues (n)" you can see all running SmoothMQ instances. Locate your SmoothMQ and click on the copy-symbol to the right of the URL. 

![Screenshot 2025-05-02 at 15 12 45](https://github.com/user-attachments/assets/8eef6172-bea8-486e-9f44-eddbcdb1f928)

_Figure 3. SmoothMQ-URL for your instances_

You will need this SmoothMQ-URL below.

## Step 3: Player Analytics Eventsink setup

Now when the SmoothMQ instance is up and running we can create a queue that we want to use. And also configure the eventsink module that receives the data from the players and pushes the data on to a processing queue. 

### Create an SQS queue

NOTE!! The `--endpoint-url` is the SmoothMQ-URL from _Figure 3_ above.
```
% export AWS_ACCESS_KEY_ID=<mymqaccessvalue>
% export AWS_SECRET_ACCESS_KEY=<mymqsecretvalue>
% aws sqs create-queue --queue-name=events --region='eu-west-1' --endpoint-url=<SmoothMQ-URL>
```
We have now created a queue named `events` on your SmoothMQ instance.
You will get an output from the command above, like this:
```
{
    "QueueUrl": "https://sqs.us-east-1.amazonaws.com/1/events"
}
```

_Figure 4: SmoothMQ QueueURL_

This is the QueueURL for your queue. *Take a note on this as you will use it later.*

### Create an EPAS eventsink
Navigate to the [Player Analytics Eventsink in OSC](https://app.osaas.io/dashboard/service/eyevinn-player-analytics-eventsink) web console. Press the button `Create eventsink +`. 

Fill out the dialog and press Create.
`Name`=_Table1.\<mysink\>_, `SqsQueueUrl`=_\<SmoothMQ QueueUrl from Figure 4\>_, `AwsAccessKeyId`=_Table1.\<mymqaccessvalue\>_, `AwsSecretAccessKey`=_Table1.\<mymqsecretvalue\>_, `SqsEndpoint`=\<SmoothMQ-URL for you instance from figure 3\>


![Screenshot 2025-04-30 at 01 12 41](https://github.com/user-attachments/assets/c56e93de-cf40-48ae-a809-1f8a2ae2ad3a)

_Figure 5: Player Analytics Eventsink parameters_

And click the `Create`-button

If you click on the tab-link "My eventsinks (n)" you can see all running Eventsink-instances. Locate your Eventsink-instance and click on the copy-symbol to the right of the URL.

![Screenshot 2025-05-02 at 15 36 49](https://github.com/user-attachments/assets/8896d429-02a2-4ac4-a7b8-db41fe49d449)

_Figure 6. Eventsink-URL for your instance_

### Send a test event
We can test the eventsink using curl. The URL is the Eventsink-URL from _Figure 6_.
```
% url -X POST --json '{ "event": "init", "sessionId": "3", "timestamp": 1740411580982, "playhead": -1, "duration":
-1 }' <Eventsink-URL from Figure 6>
{"sessionId":"3","heartbeatInterval":5000}
```
We can now use AWS CLI to check the message was placed in the queue, with the following CLI:
`aws sqs receive-message --queue-url=<SmoothMQ QueueURL from figure 4> --endpoint-url <SmoothMQ-URL for your instance from Figure 3> --region eu-west-1`

It can look like this:
```
%  aws sqs receive-message --queue-url=https://sqs.us-east-1.amazonaws.com/1/events --endpoint-url https://eyevinnlab-myqueuename.poundifdef-smoothmq.auto.prod.osaas.io --region eu-west-1
```

If the call is successful you will get an answer like below:
```
{ 
    "Messages": [
        {
            "MessageId": "1917361731521220608",
            "ReceiptHandle": "1917361731521220608",
            "MD5OfBody": "56e41ee2399ef83003d1d230e8d11212",
            "Body": "{\"event\":\"init\",\"sessionId\":\"3\",\"timestamp\":1740411580982,\"playhead\":-1,\"duration\":-1}",
            "MessageAttributes": {
                "Event": {
                    "StringValue": "init",
                    "DataType": "String"
                },
                "Time": {
                    "StringValue": "1740411580982",
                    "DataType": "String"
                }
            }
        }
    ]
}
```
<br/><br/>
## Step 4: ClickHouse setup
ClickHouseDB is a fast, open-source columnar database. We will setup a database instance for your Player Analytics. Go to [ClickHouse](https://app.osaas.io/dashboard/service/clickhouse-clickhouse) and create the Click House secrets from _Table 1_.

Click on `Create clickhouse-server +` and fill out the dialog, by choosing a secret for each field: `Name` = _Table1.\<myclickdbinstance\>_, `Db` = _Table1.\<myclickdb\>_, `User` = _Table1.\<clickdbuserkey\>_, and `Password` = _Table1.\<clickdbsecretkey\>_

![Screenshot 2025-05-02 at 16 45 01](https://github.com/user-attachments/assets/c19a1f7b-0810-420f-9109-dbe3906b61c7)

_Figure 7. ClickHouse Server parameters_

Then press `Create`.

This will create a ClickHouse DB server-instance called <Table1._myclickdbinstance_> with one database called <Table1._myclickdbname_>. This you can verify by clicking on the three dots upon the card for your DB Server, and choose `Open application`. This will open up a query dialog.

Provide your <Table1._myclickdbuservalue_> and <Table1._myclickdbuserkey_> in the upper right-hand corner. And enter the query:
```
select * from system.databases
```
And your view ought to be similar to the picture below.

![Screenshot 2025-04-30 at 13 47 24](https://github.com/user-attachments/assets/3ac1c15a-3d15-46f5-9295-6451c4e53818)

_Figure 8. ClickHouse web query interface_

You can get the URL to you ClickHouse Server both from the view above or by clicking the copy symbol on the card for your ClickHouse Server instance:

<img width="317" alt="Screenshot 2025-05-05 at 11 24 32" src="https://github.com/user-attachments/assets/68b01607-6bcc-4c03-a715-03bb249f23d7" />

_Figure 9. URL to your ClickHouse Server instance_

Now we have verified that the DB is valid and up and running.
<br/><br/>

## Step 5: Player Analytics Worker setup
[Player analytics Worker](https://app.osaas.io/dashboard/service/eyevinn-player-analytics-worker) is the worker module that process the data from the queue and stores it in a database.

Go to [Player analytics Worker](https://app.osaas.io/dashboard/service/eyevinn-player-analytics-worker) and click on the "Create worker +" button. 

<img width="448" alt="Screenshot 2025-04-17 at 13 43 11" src="https://github.com/user-attachments/assets/c239d92a-914b-424a-b413-039621ce1faf" />

_Figure 10: Player Analytics Worker setup dialog_


| Field name | Description | 
| - | - |
| `Name` | _The name you want for your instance_ |
| `ClickHouseUrl` | _URL to your ClickHouse instance._ **NOTE: ClickHouseUser@ClickHousePassword in the address** `https://myclickdbuservalue:myclickdbsecretvalue@eyevinnlab-myclickdbinstance.clickhouse-clickhouse.auto.prod.osaas.io` |
| `SqsQueueUrl` | _SmoothMQ QueueURL from figure 4_ |
| `AwsAccessKeyId` | _User name of the SmoothMQ instance_ (AccessKey) |
| `AwsSecretAccessKey` | _User password of the SmoothMQ instance_ (SecretKey) |
| `SqsEndpoint` | _SmoothMQ-URL for your instance from figure 3_ |

_Table 2: Explanation of fields_

After you have pressed `Create` you should wait a few minutes to let the worker start and also create your database. You can see in the log if it is ready.

### Test the full flow
One easy way to test the full flow is to make a small sample app on either of the platforms and play and pause a movie, then you will see your events appearing in the Click House database.
<br/><br/>
## Step 6: Use ClickHouse MCP to query from Claude Desktop
It is easy to enable ClickHouse to be able to answer natural questions from Claude Desktop thanks to the [ClickHouse MCP Server](https://github.com/ClickHouse/mcp-clickhouse) project. 

### Prerequisites
Install [Claude Desktop](https://claude.ai/download) and login.
Run `brew install uv` since ClickHouse MCP needs this fast python package resolver.

Then it is needed to change the `claude_desktop_config.json` file. You can find it at:
```
% ~/Library/Application Support/Claude/claude_desktop_config.json
```
In the event that the file does not exist you can create it and add the following in the file:
```
{
    "mcpServers": {
        "Open Analytics": {
          "command": "uv",
          "args": [
            "run",
            "--with",
            "mcp-clickhouse",
            "--python",
            "3.13",
            "mcp-clickhouse"
          ],
          "env": {
            "CLICKHOUSE_HOST": "eyevinnlab-myclickdbinstance.clickhouse-clickhouse.auto.prod.osaas.io",
            "CLICKHOUSE_PORT": "443",
            "CLICKHOUSE_USER": "myclickdbuservalue",
            "CLICKHOUSE_PASSWORD": "myclickdbsecretvalue",
            "CLICKHOUSE_SECURE": "true",
            "CLICKHOUSE_VERIFY": "true",
            "CLICKHOUSE_CONNECT_TIMEOUT": "30",
            "CLICKHOUSE_SEND_RECEIVE_TIMEOUT": "30"
          }
        }
    }
}

```
_Figure 10. claude_desktop_config.json with our example values_

NOTE: Change the values to your own as explained below:

| Parameter | Your value |
| - | - |
|`CLICKHOUSE_HOST` | - is the URL to your ClickHouse Server instance from _Figure 9_ |
|`CLICKHOUSE_USER` | - is your _\<myclickdbuservalue\>_ |
|`CLICKHOUSE_PASSWORD` | - is your _\<myclickdbsecretvalue\>_ |

Now you can use your Claude Desktop and query your Open Analytics about your data.

<img width="772" alt="Screenshot 2025-05-05 at 12 27 27" src="https://github.com/user-attachments/assets/e60f034e-c68b-47e7-a1d6-c2c7af86120d" />

_Figure 11. Claude Desktop using your ClickHouse data._


## Step 7: Grafana Integration for Analytics Pipeline

After configuring ClickHouse queries with MCP, enhance your analytics by visualizing data in Grafana. Follow these steps to connect Grafana to your ClickHouse instance and build dashboards.

## Architecture Summary

```text
[Video Player/Client] → [Eyevinn SDK] → [Eventsink] → [SmoothMQ Queue] → [Worker] → [ClickHouse DB] → [MCP Server] → [Grafana Dashboard]
```

## Prerequisites

Before starting this guide, one should have:
- An existing ClickHouse instance with analytics data (this is already set up as part of the analytics worker)
  -  ClickHouse connection details:
  - Endpoint URL: URL: `https://<your-clickhouse-endpoint>/play`
  - Database name (typically `epas_default`)
  - `<Clickhouse-Username>` and `<Clickhouse-password>`

### 7.1: Provision Grafana

**Option A: Create Grafana on OSC** (Recommended)

1. **Create the admin password secret**

   * In OSC UI → Web Services → Service Secrets → New Secret
   * **Name:** `grafana`
   * **Value:** Desired admin password
   * Click **Create**.

2. **Launch Grafana**

   * Go to OSC UI → Web Services → Grafana → Create Grafana
   * **Name:** `grafana`
   * **Plugins to Preinstall:** `vertamedia-clickhouse-datasource`
   * Click **Create** and wait until status is **running**.


   <img width="448" alt="Screenshot 2025-05-06 at 10 55 08" src="https://github.com/user-attachments/assets/9b7ca314-d547-4291-a9cc-6d3c02e23e33" />

 <img width="405" alt="Screenshot 2025-04-24 at 11 33 31" src="https://github.com/user-attachments/assets/937a50e6-2fda-44cb-8204-0041330b2ca6" />

3. **Log in to Grafana**

   * Open the provided Grafana URL
   * Default credentials: **Username:** `admin`, **Password:** `admin`
   * Set a new password when prompted.

**Option B: Run Grafana Locally with Docker**

```bash
docker run -d \
  -p 3000:3000 \
  --name=grafana \
  grafana/grafana:latest
```

* Access: [http://localhost:3000/](http://localhost:3000)
* Default credentials: admin/admin
* Set new password.
* Install ClickHouse plugin:

  * In Grafana: ⚙️ **Plugins** → search **ClickHouse** → **Install** → **Enable**
  * If needed: `docker restart grafana`

---

### 7.2: Configure ClickHouse Data Source

1. In Grafana sidebar: **Configuration (⚙️) → Data Sources → Add data source**
2. Select **ClickHouse** (or Altinity plugin).
3. Enter connection details:

   * **URL:** `https://<your-clickhouse-endpoint>/play`
   * **Default database:** `epas_default`
   * **Basic Auth:** Enable
   * **User:** `<ClickHouse-username>`
   * **Password:** `<ClickHouse-password>`
4. Click **Save & Test** and confirm **Data source is working**.


<img width="715" alt="Screenshot 2025-04-27 at 17 34 25" src="https://github.com/user-attachments/assets/18a1ed30-212a-4b87-93dc-bf1939f7caee" />


<img width="376" alt="Screenshot 2025-04-27 at 17 34 45" src="https://github.com/user-attachments/assets/0be912f5-d8ce-4d1a-a580-53e069876bef" />


<img width="1007" alt="Screenshot 2025-04-27 at 17 35 09" src="https://github.com/user-attachments/assets/f4ade298-025e-4310-8284-f16330871860" />


---

### 7.3: Import or Build Dashboards

#### 7.3.1: Import Sample Dashboard

1. Grafana sidebar: **+ → Import**
2. Upload `/sample-grafana-dashboard/Clickhouse-1745399875287.json` or paste its JSON
3. Select your ClickHouse data source
4. Click **Import**

#### 7.3.2: Create Custom Panels

* **Event Frequency**

  ```sql
  SELECT
    toStartOfHour(timestamp) AS time,
    event,
    count(*) AS count_of_events
  FROM epas_default
  WHERE $__timeFilter(timestamp)
  GROUP BY time, event
  ORDER BY time
  ```

* **Top Content Titles**

  ```sql
  SELECT
    JSONExtractString(payload, 'contentTitle') AS title,
    count(*) AS plays
  FROM epas_default
  WHERE event = 'metadata' AND $__timeFilter(timestamp)
  GROUP BY title
  ORDER BY plays DESC
  LIMIT 10
  ```

* **Playback Errors**

  ```sql
  SELECT
    toStartOfMinute(timestamp) AS time,
    JSONExtractString(payload, 'reason') AS error_reason,
    count(*) AS count_errors
  FROM epas_default
  WHERE event = 'stopped'
    AND JSONExtractString(payload, 'reason') = 'error'
    AND $__timeFilter(timestamp)
  GROUP BY time, error_reason
  ORDER BY time
  ```

<img width="859" alt="Screenshot 2025-05-07 at 11 41 37" src="https://github.com/user-attachments/assets/a53cce1d-809c-4b2d-a9a9-e6b413941efe" />



<img width="860" alt="Screenshot 2025-05-07 at 11 41 19" src="https://github.com/user-attachments/assets/695b3425-cc08-4497-9337-95a030c69aac" />


<img width="858" alt="Screenshot 2025-05-07 at 11 43 01" src="https://github.com/user-attachments/assets/b74a1ac9-5303-48fb-bbd3-4d266b9dc787" />



---


