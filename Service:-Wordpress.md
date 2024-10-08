# Getting started

The [WordPress open source project](https://wordpress.org/about/) has evolved in progressive ways over time—supported by skilled, enthusiastic developers, designers, scientists, bloggers, and more. WordPress provides the opportunity for anyone to create and share, from handcrafted personal anecdotes to world-changing movements. This is a tutorial on how launch a WordPress powered site in Open Source Cloud.

## Prerequisites

- If you have not already done so, sign up for an OSC account.
- Active MariaDB subscription in Open Source Cloud or a MySQL server hosted elsewhere. In this tutorial we will use the MariaDB service.

## Step 1: Setup database

First thing is to setup a MySQL database and in this tutorial we will use the MySQL compatible service [MariaDB available in Open Source Cloud](https://app.osaas.io/dashboard/service/linuxserver-docker-mariadb).

Create a MariaDB database instance with the following settings. The `rootpassword` secret variable holds the admin password for the database and has been created in advance:

<img width="464" alt="Skärmavbild 2024-10-07 kl  13 56 18" src="https://github.com/user-attachments/assets/3ccd955d-23d3-4452-ba7a-703e837be988">

After a short while you will now have a database up and running. Copy the IP and port in the TCP field as this will be later used in this guide.

<img width="463" alt="Skärmavbild 2024-10-07 kl  13 59 29" src="https://github.com/user-attachments/assets/6a071129-685c-4313-8a8c-ede1aeac3325">

## Step 2: Create Wordpress instance

Now when the database is up and running we can continue with creating a Wordpress instance. Navigate to the [Wordpress service](https://app.osaas.io/dashboard/service/wordpress-wordpress) in Open Source Cloud.

Create two secrets for the database username and password that will be used.

<img width="1085" alt="Skärmavbild 2024-10-07 kl  14 02 38" src="https://github.com/user-attachments/assets/02dd13f6-e2cf-47f6-aa80-151c0cc7eced">

Next step is to create the instance. Click on the button "Create wordpress" and enter the following settings: 

<img width="459" alt="Skärmavbild 2024-10-07 kl  14 04 41" src="https://github.com/user-attachments/assets/b47019e8-1aee-498a-83a0-d2526dda1d26">

Then press the Create button.

## Step 3: Configure Wordpress site

When the instance is up and running you can click on the instance card and a new window will open where you can start to configure your Wordpress site.

<img width="1428" alt="Skärmavbild 2024-10-07 kl  14 06 04" src="https://github.com/user-attachments/assets/f467b382-f56b-4423-b0ff-c94031bf8955">

And that's it. Now you have a fresh Wordpress site up and running that you can configure and publish.

## Step 4: Configure CDN

It is recommended to configure a CDN for accelerated delivery and possibility to use a custom domain name.

### AWS Cloudfront

In the Cloudfront service on the AWS console, click “Create Distribution”. Set the origin domain as `<tenantId>-guide.wordpress-wordpress.auto.prod.osaas.io`, the one you just created and where `<tenantId>` is the id of your tenant. Set the origin protocol policy to “HTTPS only”, to enforce only https between CloudFront and the origin (your instance in Open Source Cloud).

For the viewer behavior, set “Redirect http to https”. Allow all HTTP methods (GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE). For the Cache settings, leave the defaults. We’ll update these later. Now tap the “Create distribution” button to create your CloudFront distribution.

Create a Origin Request Policy called `WordpressStatic` with the following settings:
- Headers: None
- Cookies: None
- Query strings: None

Create another Origin Request Policy called `WordpressDynamic` with the following settings:
- Headers: Include [`CloudFront-Is-Tablet-Viewer`, `CloudFront-Forwarded-Proto`, `CloudFront-Is-Mobile-Viewer`, `CloudFront-Is-Desktop-Viewer`]
- Cookies: Include [`comment_*`, `wordpress_*`, `wp-settings-*`]
- Query strings: All

And the final Origin Request policy called `WordpressDynamicAdmin` with these settings:
- Headers: Include [`CloudFront-Is-Tablet-Viewer`, `CloudFront-Forwarded-Proto`, `CloudFront-Is-Mobile-Viewer`, `CloudFront-Is-Desktop-Viewer`]
- Cookies: All
- Query strings: All

Then we will create a Cache Policy we call `WordpressDynamicContent` with these settings:
- Minimum TTL: 60
- Default TTL: 60
- Maximum TTL: 60
- Headers: Include [`CloudFront-Is-Tablet-Viewer`, `CloudFront-Forwarded-Proto`, `CloudFront-Is-Mobile-Viewer`, `CloudFront-Is-Desktop-Viewer`, `Authorization`, `X-WP-Nonce`, `Content-Disposition`, `Content-MD5`, `Content-Type`]
- Cookies: Include [`comment_*`, `wordpress_*`, `wp-settings-*`]
- Query strings: All

What is important is to not forward `Host` header to the origin.

Then assign these policies according to the screenshot below:

![Skärmavbild 2024-10-07 kl  23 46 54](https://github.com/user-attachments/assets/25efdc7e-6603-4e78-8a45-8468e5b7cc34)



