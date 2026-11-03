# Getting Started

Revolutionize user engagement with Formbricks, the open-source Qualtrics alternative! Create conversion-optimized, privacy-first surveys effortlessly. Empower your team with transformational insights today!. Available as an [open web service](https://app.osaas.io/dashboard/service/formbricks-formbricks) you can quickly get started. This guide describes how.

**Storage:** up to 20 GiB per instance.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/).

## Step 1: Setup a Postgres Vector Database

Navigate to the [Postgres Vector service in the Open Source Cloud web console](https://app.osaas.io/dashboard/service/pgvector-pgvector) and decide for a database password that you store in a secret. For instructions on how to work with secrets in Open Source Cloud read this [guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html). Store the password in a secret called dbpassword.

Now click on the "Create database" button and enter the following values:

- **Name:** `formbricks`
- **PostgresPassword:** `{{secrets.dbpassword}}`
- **PostgresUser:** `formbricks`
- **PostgresDb:** `formbricks`

<img width="458" alt="Skärmavbild 2025-07-04 kl  17 08 09" src="https://github.com/user-attachments/assets/7daa16bb-9fdf-467b-83cc-fec2afea6ac3" />

Now the Postgres database is created and once it is up and running take a note of the URL to the database. The URL is constructed as `postgresql://formbricks:<db-password>@<instance-ip>:<instance-port>/formbricks`.

Replace the `<db-password>`, `<instance-ip>` and `<instance-port>` with the values of your instance.

## Step 2: Create Formbricks instance

Now it is time to create your Formbricks instance. Navigate to its [service page in OSC](https://app.osaas.io/dashboard/service/formbricks-formbricks). Store the URL to the Postgres database in a secret called `psql`.

Click on the button "Create automatisch" and enter the following parameters.

- **Name:** `guide`
- **PostgresUrl:** `{{secrets.psql}}`

<img width="458" alt="Skärmavbild 2025-07-04 kl  17 11 25" src="https://github.com/user-attachments/assets/72ab821f-8489-4930-bbbc-b8880057e648" />

Once the instance is up and running you can click on the instance card.

<img width="1414" alt="Skärmavbild 2025-07-04 kl  17 12 14" src="https://github.com/user-attachments/assets/d363fc8e-1ee5-460a-b5f1-d949b60c66db" />
