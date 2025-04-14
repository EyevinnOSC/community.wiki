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

### Step 1: Setup the S3 bucket
We will setup an S3 compatible storage device through [MinIO](https://ap.osaas.io/dashboard/service/minio-minio), on Open Source Cloud. First we will setup the username and password you will use for this service, in a secure manner. Go to [MinIO](https://app.osaas.io/dashboard/service/minio-minio) and click on the "Service Secrets"-tab, then click on the "New Secret"-button and a dialog will be shown.
<img width="453" alt="Screenshot 2025-04-14 at 11 27 09" src="https://github.com/user-attachments/assets/04038f5b-8d92-4f8f-8f09-8fbc831b8bab" />

there