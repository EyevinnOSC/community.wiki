# Getting Started

The open source project [Apache CouchDB](https://app.osaas.io/dashboard/service/apache-couchdb) available as a service in Eyevinn Open Source Cloud provides a serverless NoSQL document database. This tutorial walks you through how you quickly can get started using NoSQL document database in Eyevinn Open Source Cloud.

**Storage:** up to 20 GiB per instance.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io).

## Step 1: Setup secrets

Create a service secret for the database admin password.

<img width="480" alt="Skärmavbild 2025-02-12 kl  09 40 59" src="https://github.com/user-attachments/assets/bb2a5475-b25f-4701-81ee-c5b6a2c0c5b7" />

- `adminpassword=secret`

The admin password to just serve as an example.

## Step 2: Create a database server

Click on the button "Create couchdb" in the web user interface. Then, enter your desired instance name and an admin password in the Create CouchDB dialog.

<img width="464" alt="Skärmavbild 2025-02-12 kl  09 58 30" src="https://github.com/user-attachments/assets/cd234ade-3490-4eb8-bd49-39f8dc8998b4" />

Press the button Create and wait for the instance to be in status Running.

## Step 3: Access the database

When the database instance is running you can click on the instance card.

<img width="1434" alt="Skärmavbild 2025-02-12 kl  10 01 02" src="https://github.com/user-attachments/assets/1586d98e-1b0b-4987-94ee-9901e1944815" />

Login as `admin` and with the password you set in the secret in step 1.

Now you can create a database `guide` and create a document.

<img width="1363" alt="Skärmavbild 2025-02-12 kl  10 03 35" src="https://github.com/user-attachments/assets/92961a79-de9b-4636-a5c5-53aabeab78cd" />

The connection URL to this database instance in this example is `https://admin:secret@eyevinnlab-guide.apache-couchdb.auto.prod-se.osaas.io/guide`, and you can use any of the CouchDB clients available to access the documents from your application.

> **Note:** When retrieving connection details via the `describe-service-instance` MCP tool, the returned connection string contains a `/DBNAME` placeholder — for example `https://admin:secret@...osaas.io/DBNAME`. Replace `DBNAME` with your actual target database name (e.g. `/guide`) before using the URL in your application or passing it to another service. The following example is using the JavaScript library `nano`.

```javascript
const url = new URL('https://eyevinnlab-guide.apache-couchdb.auto.prod-se.osaas.io');
url.password = 'secret';
url.username = 'admin';
const client = nano(url.toString());
const db = client.db.use('guide');
await db.insert({
  title: 'Getting started with NoSQL in Eyevinn OSC',
  content: 'Learn the basics of NoSQL in Eyevinn OSC',
  author: 'Jonas Birmé',
  createdAt: new Date()
});
```

### Adding CORS to your CouchDB
In the CouchDB interface, you can add Cross-Origin Resource Sharing (CORS). To do so, press the gear icon in the navigation bar and select "CORS" in the Configuration menu.

<img src="https://github.com/user-attachments/assets/dc4e3a96-32a0-4069-8b02-244fc4dbb660" width="900">

Then, press "Enable CORS" if it has not already been enabled. You will then be able to enter domains that your database will accept requests from.

<img src="https://github.com/user-attachments/assets/7722827e-8a17-42ea-9ef1-a650994b600f" width="900">


# Additional Reading

- [NoSQL Key-Value database with open web services](https://dev.to/oscdev/nosql-key-value-database-with-open-web-services-3hg9)

