# Getting Started

[PostgREST](https://app.osaas.io/dashboard/service/postgrest-postgrest) is a standalone web server that turns your PostgreSQL database directly into a RESTful API. The structural constraints and permissions in the database determine the API endpoints and operations. Available as an open web service to help you get started in minutes. This tutorial gives you a walk-through on how to get started.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)

## Step 1: Create a PostgreSQL database

To create a PostgreSQL database navigate to the [PostgreSQL service in the Eyevinn OSC web console](https://app.osaas.io/dashboard/service/birme-osc-postgresql). Click on the button "Create psql-db" and enter a name of the instance and a password.

![Skärmavbild 2025-03-07 kl  16 51 43](https://github.com/user-attachments/assets/1f5b1502-9bbe-4923-bfac-5b4ed97bd48b)

Based on the IP and port the URI to your PostgreSQL database is `postgres://postgres:guide@<IP>:<PORT>/postgres`.

![Skärmavbild 2025-03-07 kl  16 53 39](https://github.com/user-attachments/assets/abd2bd18-2fd5-4202-85ad-285ad0c68471)

In our example it is `postgres://postgres:guide@172.232.131.169:10538/postgres`.
