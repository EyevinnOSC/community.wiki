# Getting Started

FreeScout is the ultimate help-desk solution that is open source. Enjoy robust features akin to Zendesk & Help Scout without conceding privacy or control. Available as an [open web service](https://app.osaas.io/dashboard/service/freescout-help-desk-freescout) you can quickly get started. This guide describes how.

**Storage:** up to 10 GiB per instance.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/).

## Step 1: Setup a Database

Navigate to the [MariaDB service in the Open Source Cloud web console](https://app.osaas.io/dashboard/service/linuxserver-docker-mariadb) and decide for a database password that you store in a secret. For instructions on how to work with secrets in Open Source Cloud read this [guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html). Store the password in a secret called `dbpassword`.

Now click on the "Create dbserver" button and enter the following values:

- **Name**: `freescoutdb`
- **Root Password**: `{{secrets.dbpassword}}`
- **Database**: `freescout`
- **User**: `freescout`
- **Password**: `{{secrets.dbpassword}}`

<img width="466" height="566" alt="Skärmavbild 2025-08-04 kl  14 31 51" src="https://github.com/user-attachments/assets/ac5b4ff4-8866-462f-abc8-f73a7b0a8e24" />

Now the MariaDB database is created and once it is up and running take a note of the URL to the database. The URL is constructed as `mysql://freescout:<db-password>@<instance-ip>:<instance-port>/freescout`

Replace the `<db-password>`, `<instance-ip>` and `<instance-port>` with the values of your instance. See example in picture below.

<img width="410" height="261" alt="Skärmavbild 2025-08-04 kl  14 34 33" src="https://github.com/user-attachments/assets/de17001a-5990-4dc1-8463-1a90322d254c" />

## Step 2: Create a FreeScout instance

Now it is time to create your FreeScout instance. Navigate to its [service page in OSC](https://app.osaas.io/dashboard/service/freescout-help-desk-freescout). Store the URL to the MariaDB database in a secret called `dburl`. Pick an admin password and store it in a secret called `adminpassword`.

Click on the button "Create freescout" and enter the following parameters.

- **Name**: `guide`
- **DbUrl**: `{{secrets.dburl}}`
- **AdminEmail:** `admin@osaas.io` (replace with the admin email of your choice)
- **AdminPassword:** `{{secrets.adminpassword}}`

<img width="460" height="497" alt="Skärmavbild 2025-08-04 kl  14 38 05" src="https://github.com/user-attachments/assets/f6016ee2-2b93-4773-b226-50affb11870b" />

Once the instance is up and running you can click on the instance card.

You use the admin email address and the admin password you selected to login to FreeSource.

From here you can create and configure the mailboxes for your help desk to use.

<img width="1386" height="781" alt="Skärmavbild 2025-08-04 kl  14 41 16" src="https://github.com/user-attachments/assets/d1983754-6e02-4b08-aa93-24736c8a94fe" />

<img width="1398" height="794" alt="Skärmavbild 2025-08-04 kl  14 25 42" src="https://github.com/user-attachments/assets/991ec231-47d8-4586-bcec-47023a975561" />


