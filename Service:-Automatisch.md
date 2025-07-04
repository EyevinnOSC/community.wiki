# Getting Started

Automatisch is a business automation tool that lets you connect different services like Twitter, Slack, and [more](https://automatisch.io/docs/guide/available-apps) to automate your business processes. Automating your workflows doesn't have to be a difficult or expensive process. You also don't need any programming knowledge to use Automatisch. Available as an [open web service](https://app.osaas.io/dashboard/service/automatisch-automatisch) you can quickly get started. This guide describes how.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/).

## Step 1: Setup a Postgres Database

Navigate to the [PostgreSQL service in the Open Source Cloud web console](https://app.osaas.io/dashboard/service/birme-osc-postgresql) and decide for a database password that you store in a secret. For instructions on how to work with secrets in Open Source Cloud read this [guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html). Store the password in a secret called `dbpassword`.

Now click on the "Create psql-db" button and enter the following values:

- **Name:** `automatisch`
- **PostgresPassword:** `{{secrets.dbpassword}}`
- **PostgresUser:** `automatisch`
- **PostgresDb:** `automatisch`

<img width="454" alt="Skärmavbild 2025-07-04 kl  08 32 10" src="https://github.com/user-attachments/assets/604484f2-e8f8-4da2-a88c-60cb4e4dbf88" />

Now the Postgres database is created and once it is up and running take a note of the URL to the database. The URL is constructed as `postgres://automatisch:<db-password>@<instance-ip>:<instance-port>/automatisch`

Replace the `<db-password>`, `<instance-ip>` and `<instance-port>` with the values of your instance. See example in picture below.

<img width="416" alt="Skärmavbild 2025-07-04 kl  08 34 02" src="https://github.com/user-attachments/assets/77275378-91f8-4a3a-8911-d9a89d75eb1c" />

## Step 2: Create a Valkey store

Next step is to create a Valkey store that you will use. Navigate to the [Valkey service in Open Source Cloud](https://app.osaas.io/dashboard/service/valkey-io-valkey). Click on "Create valkey" button and enter a name of the instance, in this example we name it "automatisch".

<img width="470" alt="Skärmavbild 2025-07-04 kl  08 38 27" src="https://github.com/user-attachments/assets/8d6eaac1-743f-4041-abb4-e5623f5a3b1f" />

Note down the URL to this store that is constructed as `redis://<instance-ip>:<instance-port>`. In this example it is `redis://172.232.131.169:10545`

<img width="407" alt="Skärmavbild 2025-07-04 kl  08 40 42" src="https://github.com/user-attachments/assets/5e3413c6-0569-46a2-a333-84a2f3e2acc7" />

## Step 3: Create an Automatisch instance

Now it is time to create your Automatisch instance. Navigate to its [service page in OSC](https://app.osaas.io/dashboard/service/automatisch-automatisch). Store the URL to the Postgres database in a secret called `psql`.

Click on the button "Create automatisch" and enter the following parameters.

- **Name:** `guide`
- **RedisUrl:** `redis://172.232.131.169:10545` - the URL to the valkey store
- **PostgresUrl:** `{{secrets.psql}}`

<img width="439" alt="Skärmavbild 2025-07-04 kl  08 47 46" src="https://github.com/user-attachments/assets/57588eb8-5bee-455c-b52f-b66f279762db" />

Once the instance is up and running you can click on the instance card.

You can use `user@automatisch.io` email address and `sample` password to login to Automatisch. Please do not forget to change your email and password from the settings page.

<img width="1392" alt="Skärmavbild 2025-07-04 kl  08 47 06" src="https://github.com/user-attachments/assets/613d8102-dd02-41de-806f-231c42120a7d" />

Now you can get started with automating your business. Read [this example](https://automatisch.io/docs/guide/create-flow) from the user guide how to get started with a "flow".
