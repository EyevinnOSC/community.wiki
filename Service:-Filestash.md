# Getting Started

There are several options on how to store files in the cloud today and in this blog post we will show how you with the open source project [Filestash](https://app.osaas.io/dashboard/service/mickael-kerjean-filestash) made available as a service in Eyevinn Open Source Cloud can simplify the access to the storage, and provide a consistent user interface independent from the cloud storage provider in use.

**Storage:** up to 10 GiB per instance.

## Prerequisites

- If you have not already done so, sign up for an OSC account.
- A MinIO server instance in Eyevinn Open Source Cloud or an account at a storage cloud provider (Akamai, AWS, etc)

## Step 1: Create storage bucket

Create a storage bucket at your storage provider by following their instructions on how to create a bucket.

- [MinIO in Eyevinn Open Source Cloud](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html)
- [Akamai](https://techdocs.akamai.com/cloud-computing/docs/create-and-manage-buckets)
- [AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html)

## Step 2: Obtain access keys

Obtain the access keys and endpoint URLs from the cloud storage provider:

- [MinIO in Eyevinn Open Source Cloud](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html)
- [Akamai](https://techdocs.akamai.com/cloud-computing/docs/manage-access-keys)
- [AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-iam.html)

## Step 3: Create a Filestash instance

In Eyevinn Open Source Cloud web console navigate to the service called [Filestash](https://app.osaas.io/dashboard/service/mickael-kerjean-filestash) and press “Create filestash”.

<img width="456" alt="Skärmavbild 2025-01-10 kl  11 00 38" src="https://github.com/user-attachments/assets/c02317db-cde3-4369-afa8-76d2dd389083" />

Give the service a name for example “guide” in this case. Click on the instance card once it is in state running. A new page will open in a new tab or browser window. Then enter an administrator password for this Filestash storage manager instance.

![Skarmavbild-2024-11-11-kl -13 20 53-1024x560](https://github.com/user-attachments/assets/a3a766db-4d14-43d0-8ff2-cbd73df7ec5d)

In the navigation sidebar on the left click on the item “Backend”. Select S3 as storage backend.

![Skarmavbild-2024-11-11-kl -13 22 24-1024x500](https://github.com/user-attachments/assets/210e2d71-a78b-46e9-8500-568f3089edaa)

You may remove the others as we will be only be using S3 in this example.

For simplicity we will be using the ADMIN authentication middleware. This means that you will login with the admin password you just created. You might at least want to use HTPASSWD for more granular access control in practice.

![Skarmavbild-2024-11-11-kl -13 28 25-1024x401](https://github.com/user-attachments/assets/cb4fb7f5-031c-4e89-93f1-45b4aba36425)

### MinIO instance

<img width="455" alt="Skärmavbild 2025-01-10 kl  10 57 28" src="https://github.com/user-attachments/assets/536e70c0-d491-4357-a8e1-851da50c9a57" />

<img width="406" alt="Skärmavbild 2025-01-10 kl  09 42 17" src="https://github.com/user-attachments/assets/1b9a6fa6-0044-4e33-bac5-16882fb58170" />

Enter the access key id and secret key. This is the `RootUser` and `RootPassword`. The endpoint is the URL to the MinIO server instance that you created.

<img width="1057" alt="Skärmavbild 2025-01-10 kl  10 52 08" src="https://github.com/user-attachments/assets/ce9a610f-3e51-47c3-a11a-74d7e21f4832" />

## Step 4: Upload a file

Now go back to the start page by clicking on the instance card and login with the admin password that you created.

![Skarmavbild-2024-11-11-kl -13 37 32-1024x699](https://github.com/user-attachments/assets/b3962f1c-aefc-4d28-9c9f-82233cef8e47)

Now you can upload a file by using drag-and-drop.

<img width="926" alt="Skärmavbild 2025-01-10 kl  11 02 43" src="https://github.com/user-attachments/assets/a5c1dc71-8ab3-494e-b6fa-bc31d6d44f41" />

<img width="979" alt="Skärmavbild 2025-01-10 kl  11 03 34" src="https://github.com/user-attachments/assets/4fce1ec7-8514-497f-b465-b7fa94852c4c" />

# Additional Documentation

- [Guide to setup a MinIO server instance](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html)