# Getting Started
Umami is a privacy-focused web analytics tool that tracks pageviews, events, and user behavior without using cookies or collecting personal data. Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/umami-software-umami), Umami gives you clear insights into how users interact with your app — all in a lightweight, self-hosted solution. This tutorial walks you through the steps to get started.

## Prerequisites
* If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)

## Step 1: Create a PostgreSQL database
To store the analytics data we will first create a PostgreSQL database. To create a PostgreSQL database navigate to the [PostgreSQL service in the Eyevinn OSC web console](https://app.osaas.io/dashboard/service/birme-osc-postgresql). Click on the button "Create psql-db" and enter a name of the instance and a password.

![Skärmavbild 2025-04-10 kl  14 48 07](https://github.com/user-attachments/assets/a1442146-af4c-452c-a297-9033273766de)

Important when creating the database is to initiate it with the SQL ALTER SYSTEM SET wal_level = 'logical'; as this cannot be configured once the database instance is up and running.

Based on the IP and port the URI to your PostgreSQL database is `postgres://postgres:umami@<IP>:<PORT>/postgres`.


![Skärmavbild 2025-04-10 kl  14 51 00](https://github.com/user-attachments/assets/32d8efbc-0410-48f9-be9f-8a3d9664965a)

In our example it is `postgres://postgres:umami@203.0.113.10:10505/postgres`.

# Step 2: Store connection URL as a secret
It is a good practice to store the database credentials as a secret and refer to it when creating an instance. Before we setup a Umami instance, we will create a secret where we will store the URI with credentials to the database. Navigate to the [Umami service in Eyevinn Open Source Cloud web console](https://app.osaas.io/dashboard/service/umami-software-umami). Go to the tab "Service Secrets" and click on "New Secret".

![Skärmavbild 2025-04-10 kl  14 57 49](https://github.com/user-attachments/assets/d3e33b57-eae8-480e-a775-bfe325fa42e7)

In our example it was `postgres://postgres:umami@203.0.113.10:10505/postgres` and we will store it in the a secret named `dburl`.

## Step 3: Create Umami instance
Now we can create the Umami instance by going to the tab "My umamis" and click on "Create umamis".

![Skärmavbild 2025-04-10 kl  15 02 12](https://github.com/user-attachments/assets/696edcb9-e85c-45e6-82ae-c31a56808f48)

We refer to the created secret in step 2 for the database connection string.

Click on the instance card when the status is green and "running".

![Skärmavbild 2025-04-10 kl  15 07 16](https://github.com/user-attachments/assets/4a6d3bc6-4db0-44d9-baf8-4424d2fa7d3b)

Login using the following credentials: 

`username: admin`

`password: umami`

Once you are logged in, navigate to settings and users to edit username and password so that you don't use Umami's default login credentials.

![Skärmavbild 2025-04-10 kl  15 12 55](https://github.com/user-attachments/assets/39f8fb55-df05-4e0c-b748-a26b01c6ee69)

## Step 4: Set up your website with Umami
Under settings, navigate to websites to set up tracking for your site. 

![Skärmavbild 2025-04-10 kl  15 21 48](https://github.com/user-attachments/assets/6a750296-af33-403f-800d-c9cbf5dce278)

Note that you should not add http/https in the url.

Once the website has been set up, press edit in the list of websites under settings

![Skärmavbild 2025-04-10 kl  15 29 14](https://github.com/user-attachments/assets/dea2c0fd-bf05-4081-8a60-4a3ae29c7adf)

Navigate to tracking code, copy the code and paste it in the `<head>...</head>` section of your HTML. If you are using a Next.js app, you can place the code in your root layout. 

![Skärmavbild 2025-04-10 kl  15 32 42](https://github.com/user-attachments/assets/d02c282e-6b5c-482d-b774-d83b31056360)

You can also add the url and site ID as environment variables, if you want to be able to utilize the script for different environments. The url can be found within the script, which is the same url as your umami instance, ending it with `/script.js`. The site ID can found under details.

![Skärmavbild 2025-04-10 kl  15 37 05](https://github.com/user-attachments/assets/867800cb-640e-44af-a76a-069578ac73b3)

In our example the url is `https://eyevinnlab-guide.umami-software-umami.auto.prod-se.osaas.io/script.js` and the site ID is `5bddefd1-1d89-4a19-a895-44edee1e2d0d`.

Your environment variables could then look something like this: 

`UMAMI_URL=https://eyevinnlab-guide.umami-software-umami.auto.prod-se.osaas.io/script.js`

`UMAMI_SITE_ID=5bddefd1-1d89-4a19-a895-44edee1e2d0d`

And be used in the script like this:

```tsx 
const umamiUrl = process.env.UMAMI_URL; 
const umamiSiteId = process.env.UMAMI_SITE_ID; 

<html lang="en" className="dark"> 
  <head> 
    <script defer src={`${umamiUrl}`} data-website-id={`${umamiSiteId}`} /> 
  </head> 
</html> 
```


Once your code is up and running, you're ready to start exploring the full power of Umami.

![Skärmavbild 2025-04-10 kl  15 49 59](https://github.com/user-attachments/assets/81753941-fe8c-45f8-a1d5-84aee9300539)

