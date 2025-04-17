# Player Analytics

## Background and starting point
This tutorial is based on the use case where you have a streaming solution up, and running and you want to gather analytics. we will use Open Source Cloud as well as open source components to achieve this. 

## Prerequisites
* If you have not already done so, sign up for an OSC account, you can create on on [osaas.io](https://www.osaas.io/).
* A Python environment for testing the setup


![epas_osc (3)](https://github.com/user-attachments/assets/25e2ad54-9b0b-4d96-bc83-b2300cfd111f)

_Figure 1: Eyevinn Player Analytics Solution_

This solution is based on the following open source projects made available as services or components:
* [Player Analytics Specification](https://github.com/Eyevinn/player-analytics-specification) - describes EPAS (Eyevinn Player Analytics Specification) an open specification that defins a standard for implementing analytics in any video/audio player.
* [Player Analytics Client SDK Web](https://github.com/Eyevinn/player-analytics-client-sdk-web) - describes the client component available for web development
* [Player Analytics Client SDK Android](https://github.com/Eyevinn/player-analytics-client-sdk-android) - describes the client component available for android development.
* [Player Analytics Client SDK Swift](https://github.com/Eyevinn/player-analytics-client-sdk-swift) - describes the client component available for iOS, iPadOS, watchOS, tvOS and MacOS.
* [Player Analytics Eventsink](https://app.osaas.io/dashboard/service/eyevinn-player-analytics-eventsink)  - describes the eventsink service that receives the data from the players and pushes the data on to a processing queue.
* [SmoothMQ Service](https://app.osaas.io/dashboard/service/poundifdef-smoothmq) - an open source drop-in-replacement for SQS.
* [Player Analytics Worker](https://app.osaas.io/dashboard/service/eyevinn-player-analytics-worker) - describes the worker-service that picks up events written to the processing queue and writes them to a database.
* [ClickHouse Service](https://app.osaas.io/dashboard/service/clickhouse-clickhouse) -  a fast and resource efficient real-time data warehouse and open-source database.

### Step 1: Client setup
Describe broadly how to setup the three different clients.

### Step 2: Smooth MQ setup
Short description of purpose and how to configure a service

### Step 3: Player Analytics Eventsink setup
Short description of purpose and how to configure the service

### Step 4: ClickHouse setup
Short description of how to configure this service

### Step 5: Player Analytics Worker setup
Short description of purpose and how to configure the service

### Step 6: Test the full flow
Describe how to validate the setup

