# Getting Started

The open source project [Apache CouchDB](https://app.osaas.io/dashboard/service/apache-couchdb) available as a service in Eyevinn Open Source Cloud provides a serverless NoSQL document database. This tutorial walks you through how you quickly can get started using NoSQL document database in Eyevinn Open Source Cloud.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io).

## Step 1: Setup secrets

Create a service secret for the database admin password.

<img width="480" alt="Skärmavbild 2025-02-12 kl  09 40 59" src="https://github.com/user-attachments/assets/bb2a5475-b25f-4701-81ee-c5b6a2c0c5b7" />

- `adminpassword=secret`

The admin password to just serve as an example.

## Step 2: Create database server

Click on the button "Create couchdb" in the web user interface. Then enter the following values in the create couchdb dialog.

<img width="464" alt="Skärmavbild 2025-02-12 kl  09 58 30" src="https://github.com/user-attachments/assets/cd234ade-3490-4eb8-bd49-39f8dc8998b4" />

Press the button Create and wait for the instance to be in status Running.

## Step 3: Access the database

When the database instance is running you can click on the instance card.

<img width="1434" alt="Skärmavbild 2025-02-12 kl  10 01 02" src="https://github.com/user-attachments/assets/1586d98e-1b0b-4987-94ee-9901e1944815" />

Login as `admin` and with the password you set in the secret in step 1.

Now you can create a database `guide` and create a document.

<img width="1363" alt="Skärmavbild 2025-02-12 kl  10 03 35" src="https://github.com/user-attachments/assets/92961a79-de9b-4636-a5c5-53aabeab78cd" />

The connection URL to this database instance in this example is `https://admin:secret@eyevinnlab-guide.apache-couchdb.auto.prod.osaas.io` and you can use any of the CouchDB clients available to access the documents from your application. Following example is using the javascript library `nano`.

```javascript
const url = new URL('https://eyevinnlab-guide.apache-couchdb.auto.prod.osaas.io');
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

# Additional Reading

- [NoSQL Key-Value database with open web services](https://dev.to/oscdev/nosql-key-value-database-with-open-web-services-3hg9)

