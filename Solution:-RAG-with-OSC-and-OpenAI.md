# Getting Started

Retrieval-augmented generation (RAG) is a technique that enables [generative artificial intelligence](https://en.wikipedia.org/wiki/Generative_artificial_intelligence) (Gen AI) models to retrieve and incorporate new information.

![Example of RAG with OSC for the OSC architect](https://github.com/user-attachments/assets/88c02360-7fb6-4318-b87d-56a888d5ee16)

_Figure 1: Example of RAG solution based on OSC for the OSC architect_

This Solution Guide will help you create a RAG-setup using [Open Source Cloud](https://app.osaas.io) and [OpenAI](https://platform.openai.com).
To set all this in context, we will aim for creating an accompanying assistant for our open [EPAS specification](https://github.com/Eyevinn/player-analytics-client-sdk-web). The assistant will be a help for other wanting to use our open EPAS specification.

## Prerequisites
- If you have not already done so, sigh up for an [OSC account](https://app.osaas.io).
- Be on a paid subscription plan.
- OSC command line tool [installed](https://docs.osaas.io/osaas-api-docs/docs/cli/usage.html). You need version v 0.14.2 or higher.
- An account at [OpenAI](https://platform.openai.com) along with a project where you can create assistants.

## Overview
We have to setup a project in [OpenAI](https://platform.openai.com), connect it with a [S3 Sync Vectorstore](https://app.osaas.io/dashboard/service/eyevinn-s3-sync-vectorstore), that in turn is connected to an [S3 bucket](https://app.osaas.io/dashboard/service/minio-minio).

> [!NOTE]
> Throughout this guide it is important that you keep track of your secrets and the values assigned to them. In this guide we will use the following Secret Names and Secret Values as can be seen in the table below. 
> 
> | Service Secret Key | Secret value in the samples | Description | Your secret key | Your secret value |
> | - | - | - | - | - |
> | `myessthreestore`| _myminio_ | The name of the MinIO-instance | | |
> | `mysecretusername` | _myuser_ | The user name | | |
> | `mysecretpassword`| _mypwd_ | The password | | |
> | `minioalias` | _mnalias_ | The MinIO alias for our bucket | | |
> | `openaiapikey` | _openaiapi_ | The OpenAI API key for our account | | |
> 
> **Table 1:** Secrets used in this guide.
> 
> Feel free to fill out the name of your keys and the secret values in the table for easy access throughout this guide.

### Step 1: Create a MinIO server instance
We will setup an S3 compatible storage device through [MinIO](https://ap.osaas.io/dashboard/service/minio-minio), on Open Source Cloud. We will need username, password, and a MinIO-instance name for this. Go to [MinIO](https://app.osaas.io/dashboard/service/minio-minio) and click on the "Service Secrets"-tab, then click on the "New Secret"-button and a dialog will be shown where you can create your secrets.

We will create secrets for both the username and password as well as for the MinIO-instance.

<img width="453" alt="Screenshot 2025-04-14 at 11 27 09" src="https://github.com/user-attachments/assets/04038f5b-8d92-4f8f-8f09-8fbc831b8bab" />
 
We have filled out the dialog with the values from **Table 1** above.
So go ahead and fill out the Service Secret Name and Secret Value of your choice and click the button "Create Secret" for each secret you want to create.

After you have created your secrets, click on the "My objstorages"-tab and then click on the button "Create objstorage +" and this dialog will be shown.

<img width="453" alt="Screenshot 2025-04-14 at 13 51 54" src="https://github.com/user-attachments/assets/5e966260-1323-42a3-8748-d3f77f72ff7f" />


Click on the key to the right of each field and choose the secrets you just created. When you have filled in all the fields click the "Create" button and then find your instance in the list of MinIO-instances running. 

<img width="250" alt="Screenshot 2025-04-14 at 14 28 45" src="https://github.com/user-attachments/assets/8ec531ba-f21a-44cd-bd6b-a6ab95d5fd36" />

Click on the copy symbol to copy the URL for your running instance because we are going to need it later.

### Step 2: Create a bucket
We will now create a storage bucket in the storage service we created in step 1. We begin with downloading and installing the MinIO client using Homebrew.
```
% brew install minio/stable/mc
```
Let's start with creating an alias for the MinIO instance we created before. We will need the URL to the instance and the username and password we created in step 1. *NOTE: It is the Secret Value we need to use, not the Service Secret Name.* To make the samples easier to follow let's set secret values to the keys we have used so far, exchange this with your values:

| Service Secret Key | Secret value in the samples | Your service secret key | your secret value |
|-|-|-|-|
| myessthreestore | _mystore_ | | |
| mysecretusername | _mnuser_ | | |
| mysecretpassword | _mnpwd_ | | |
| minio alias | _mnalias_ | | |


```
% mc alias set mnalias https://eyevinnlab-mystore.minio-minio.auto.prod.osaas.io mnuser mnpwd
Added 'mnalias' successfully.
```
Now we setup a folder called documents on the S3 bucket.
```
% mc mb mnalias/documents
Bucket created successfully 'mnalias/documents'
```
You can also list the content of your S3 storage with the command: mc ls _mnalias_/documents

### Step 3: Setup a S3 Sync Vectorstore

> [!NOTE]
> This is done on OpenAI
> 
> For this step we need an OpenAI API key and a Vector Store. If you login to OpenAI and navigate to your Playground you can click on the cogwheel to get to your settings. On the left-hand side you choose API keys and then you choose to "Create new secret key" . When you press the "Create Secret" Key a dialog comes up that lets you copy the secret key to store it somewhere safe. 
>
> You should also create a Vector Store. Click Assistants on the left hand side and then choose your assistant in the combo-box at the top.
Under TOOLS click on the "+Files" button beside the cogwheel.
>
> ![Screenshot 2025-04-15 at 14 35 35](https://github.com/user-attachments/assets/d50563d5-4311-4167-9b84-1cdc8306234f)
> Then click the "Select vectore store" button in the lower left corner. Followed by the `Vector stores ->` link in the middle. Now you can create a Vector Store by clicking on the "+Create" button. Enter a unique and descriptive name for your vector store. And also copy and save the ID, we need this for later. 

In OSC navigate to [S3 Sync Vectorstore](https://app.osaas.io/dashboard/service/eyevinn-s3-sync-vectorstore) and choose the Service Secrets tab. There are many parameters for the S3 Sync Vectorstore, and to use Service Secrets for all of them is the most secure way. But as a minimum you should create Service Secrets for OpenaiApiKey, AwsAccessKeyId and AwsSecretAccessKey.

| Name of var | value | key |
| - | - | - |
| Name | aisync | - |
| CmdLineArgs | S3://documents/ vs_676c... | `S3://<the folder you created in your S3 bucket> <VectorStore Id>` |
| OpenaiApiKey | {{secrets.OpenaiApiKey}} | - |
| Purpose | | You can leave this blank. Default is `assistants`|
| AwsRegion | | You can leave this blank. Our S3 is not on AWS |
| S3Endpoint | https://eyevinnlab-shortname.minio-minio.auto.prod.osaas.io | The url to the S3 endpoint |
| AwsAccessKeyId | {{secrets.AwsAccessKeyId}} | AwsAccessKeyId |
| AwsSecretAccessKey | {{secrets.AwsSecretAccessKey}} | AwsSecretAccessKey |

Press Create

Now turn your attention to OpenAI and go to your playground and choose your assistant. Press the "+Files" button and enter your Vector Store Id and press select. When you come back to your assistant, do enable File Search.
