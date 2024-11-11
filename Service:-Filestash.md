# Getting Started

There are several options on how to store files in the cloud today and in this blog post we will show how you with the open source project [Filestash](https://app.osaas.io/dashboard/service/mickael-kerjean-filestash) made available as a service in Eyevinn Open Source Cloud can simplify the access to the storage, and provide a consistent user interface independent from the cloud storage provider in use.

## Prerequisites

- If you have not already done so, sign up for an OSC account.
- An account at a storage cloud provider (Akamai, AWS, etc)

## Step 1: Create storage bucket

Create a storage bucket at your storage provider by following their instructions on how to create a bucket.

- Akamai: https://techdocs.akamai.com/cloud-computing/docs/create-and-manage-buckets
- AWS: https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html

## Step 2: Obtain access keys

Obtain the access keys and endpoint URLs from the cloud storage provider:

- Akamai: https://techdocs.akamai.com/cloud-computing/docs/manage-access-keys
- AWS: https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-iam.html

## Step 3: Setup Cloud Storage Manager

In Eyevinn Open Source Cloud web console navigate to the service called [Filestash](https://app.osaas.io/dashboard/service/mickael-kerjean-filestash) and press “Create filestash”.

![Skarmavbild-2024-11-11-kl -13 19 39-1024x852](https://github.com/user-attachments/assets/d84a3004-a87f-4b95-bcee-30ae332cdc0f)

Give the service a name for example “blog” in this case. Click on the instance card once it is in state running. A new page will open in a new tab or browser window. Then enter an administrator password for this Filestash storage manager instance.

![Skarmavbild-2024-11-11-kl -13 20 53-1024x560](https://github.com/user-attachments/assets/a3a766db-4d14-43d0-8ff2-cbd73df7ec5d)

In the navigation sidebar on the left click on the item “Backend”. Select S3 as storage backend.

![Skarmavbild-2024-11-11-kl -13 22 24-1024x500](https://github.com/user-attachments/assets/210e2d71-a78b-46e9-8500-568f3089edaa)

You may remove the others as we will be only be using S3 in this example.

For simplicity we will be using the ADMIN authentication middleware. This means that you will login with the admin password you just created. You might at least want to use HTPASSWD for more granular access control in practice.

![Skarmavbild-2024-11-11-kl -13 28 25-1024x401](https://github.com/user-attachments/assets/cb4fb7f5-031c-4e89-93f1-45b4aba36425)

Enter the access key id and secret key.

![Skarmavbild-2024-11-11-kl -13 41 19-1024x564](https://github.com/user-attachments/assets/54da0070-78e3-41ec-baff-6aa3fdb21e27)

The endpoint in this case is https://se-sto-1.linodeobjects.com as the bucket is located in region se-sto-1 on Akamai.

## Step 4: Upload a file

Now go back to the start page by clicking on the instance card and login with the admin password that you created.

![Skarmavbild-2024-11-11-kl -13 37 32-1024x699](https://github.com/user-attachments/assets/b3962f1c-aefc-4d28-9c9f-82233cef8e47)

Now you can upload a file by using drag-and-drop.

![Skarmavbild-2024-11-11-kl -13 45 24-1024x703](https://github.com/user-attachments/assets/5068feb3-6b8b-48e6-b5c4-f7a30043cd55)

