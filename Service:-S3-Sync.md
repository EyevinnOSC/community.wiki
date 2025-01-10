# Getting Started

With the open web service [S3 Sync](https://app.osaas.io/dashboard/service/eyevinn-s3-sync) you can sync files on one S3 bucket to another S3 bucket without having to download all files from one bucket and then upload them to the other bucket. This tutorial help you get started how you can use this service to synchronize two buckets.

## Prerequisites

- If you have not already done so, sign up for an OSC account.
- A source S3 bucket
- A destination S3 bucket

## Step 1: Setup source credentials

Navigate to the [S3 Sync service in the Eyevinn Open Source Cloud web console](https://app.osaas.io/dashboard/service/eyevinn-s3-sync) and select the tab titled "Service Secrets". Click on button "New Secret".

<img width="458" alt="Skärmavbild 2025-01-11 kl  00 00 44" src="https://github.com/user-attachments/assets/f152a4ae-cadb-49f5-9f88-b53082f80aab" />

Enter the name of the secret and call it `sourceaccesskey` and enter the key id for the source S3 bucket. Now create a secret called `sourcesecretkey`that will contain the secret credential for the source S3 bucket. If the source S3 bucket is on AWS the `sourceaccesskey` is the `AWS_ACCESS_KEY_ID` and the `sourcesecretkey` the `AWS_SECRET_ACCESS_KEY`.

## Step 2: Setup destination credentials

Repeat the procedures in step 1 but for the destination S3 bucket. You should now have 4 secrets.

<img width="945" alt="Skärmavbild 2025-01-11 kl  00 07 03" src="https://github.com/user-attachments/assets/6f59f998-5ae5-4134-a62d-5409dfe8d5a3" />

## Step 3: Create a S3 sync job

To create and start the job to execute the transfer of the files from the source S3 bucket to the destination S3 bucket choose the tab "My S3 Sync jobs" and click on the button "Create Job".

- Give the job a unique name, for example `guide1`.
- Enter the source and destination S3 bucket URLs, e.g. `s3://lab-testcontent-output/osc/VINN-11/ s3://test/`
- Enter the source credentials by referring to the secrets we created in step 1.
- Enter the region of the source S3 bucket if required. This field is optional.
- Enter the endpoint of the source S3 bucket if required. This field is optional.
- Enter the destination credentials by referring to the secrets we created in step 2.
- Enter the region of the destination S3 bucket if required. This field is optional.
- Enter the endpoint of the destination S3 bucket if required. This field is optional.

<img width="480" alt="Skärmavbild 2025-01-11 kl  00 13 05" src="https://github.com/user-attachments/assets/a1de3cad-84f4-4e2f-b9cf-7b0f025c1a87" />

Now press the button "Create" to create and start the job.

<img width="1128" alt="Skärmavbild 2025-01-11 kl  00 14 00" src="https://github.com/user-attachments/assets/125bdbae-ec27-49cf-bac3-09c38d6027a5" />

## Step 4: Verify job completed

You can verify that the files have been successfully completed by clicking on the blue document icon. That will open up the logs for the job. It should look something like this.

<img width="911" alt="Skärmavbild 2025-01-11 kl  00 15 41" src="https://github.com/user-attachments/assets/b28c525c-d196-4da5-919c-61cee936c079" />

# Additional Documentation

- [Guide to setup a MinIO server instance](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html)
- [Guide to setup a Web user interface for your storage](https://docs.osaas.io/osaas.wiki/Service%3A-Filestash.html)
