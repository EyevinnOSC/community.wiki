# Getting Started

Logflare is a log ingestion and querying engine that allows the storage and querying of log events in a columnar database. Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/logflare-logflare) to get you up and running in minutes. This tutorial guides you through the steps to get started.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)

## Step 1: Create a PostgreSQL database

To store the log events we will first create a PostgreSQL database. To create a PostgreSQL database navigate to the [PostgreSQL service in the Eyevinn OSC web console](https://app.osaas.io/dashboard/service/birme-osc-postgresql). Click on the button "Create psql-db" and enter a name of the instance and a password.

![Skärmavbild 2025-03-08 kl  00 29 41](https://github.com/user-attachments/assets/50255f80-104a-452c-8c3e-ef04481f0c0e)

Important when creating the database is to initiate it with the SQL `ALTER SYSTEM SET wal_level = 'logical';` as this cannot be configured once the database instance is up and running.

Based on the IP and port the URI to your PostgreSQL database is `postgres://postgres:logflare@<IP>:<PORT>/postgres`.

![Skärmavbild 2025-03-08 kl  00 32 10](https://github.com/user-attachments/assets/173b9e5c-1309-4704-9f6c-a602526d129a)

In our example it is `postgres://postgres:logflare@172.232.131.169:10528/postgres`.

## Step 2: Store connection URL as a secret

It is a good practice to store the database credentials as a secret and refer to it when creating an instance. Before we setup a Logflare instance we will create a secret where we will store the URI with credentials to the database. Navigate to the [Logflare service in Eyevinn Open Source Cloud web console](https://app.osaas.io/dashboard/service/logflare-logflare). Go to the tab "Service Secrets" and click on "New Secret".

![Skärmavbild 2025-03-08 kl  00 34 49](https://github.com/user-attachments/assets/f8fad859-8567-4f42-b248-33333b25c71f)

In our example it was `postgres://postgres:logflare@172.232.131.169:10528/postgres` and we will store it in the a secret named `dburl`.

## Step 3: Create Logflare instance

Now we can create the Logflare instance by going to the tab "My logflares" and click on "Create logflare".

![Skärmavbild 2025-03-08 kl  00 36 58](https://github.com/user-attachments/assets/79f5b069-c2b4-4fbd-8d82-2121155e5af9)

We refer to the created secret in step 2 for the database connection string.

Click on the instance card when the status is green and "running".

![Skärmavbild 2025-03-08 kl  00 39 00](https://github.com/user-attachments/assets/2381c58a-d24a-4ea6-81da-efb9b6c080d4)

## Step 4: Create a source

Now we can create a source where we can log events. Click on the button "New source" and give it a name, for example `myapp`.

Note down the Source ID and the generated API key. In our example the id is `bf5cef0e-ecd2-4179-8426-2fcaae95467e` and the API key is `GkPU299GZL1E`.

## Step 5: Write a sample application that sends log

As an example we will develop a NodeJS application to send the logs. First initiate a project.

```bash
% mkdir myapp
% cd myapp
% npm init
```

Then install the pino and pino-logflare library.

```bash
% npm install --save pino pino-logflare
```

Create a file called `myapp.js` and insert the following code where the `apiKey` is in our case `GkPU299GZL1E` and the `sourceToken` is the Source ID `bf5cef0e-ecd2-4179-8426-2fcaae95467e`. The `apiBaseUrl` is the URL on the instance card, in our case `https://eyevinnlab-guide.logflare-logflare.auto.prod.osaas.io`.

```javascript
import pino from "pino"
import { createWriteStream } from "pino-logflare"

const stream = createWriteStream({
  apiKey: "GkPU299GZL1E",
  apiBaseUrl: "https://eyevinnlab-guide.logflare-logflare.auto.prod.osaas.io",
  sourceToken: "bf5cef0e-ecd2-4179-8426-2fcaae95467e",
});

// create pino loggger
const logger = pino(
  {},
  stream
)

// log some events
logger.info("Informational message")
logger.error(new Error("things got bad"), "error message")

const child = logger.child({ property: "value" })
child.info("hello child!")

```

Now let us run this code.

```bash
% node myapp.js
```

And if we then go back to the Logflare console we would see this.

![Skärmavbild 2025-03-08 kl  00 46 56](https://github.com/user-attachments/assets/52b31fda-ba4b-4739-88d7-e12848bfe527)

