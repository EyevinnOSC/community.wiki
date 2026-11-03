# Getting started

The open source project [SmoothMQ](https://app.osaas.io/dashboard/service/poundifdef-smoothmq) offers a drop-in-replacement for SQS. This tutorial walks you through using SmoothMQ in Open Source Cloud as a messaging queue in your solution, and using the Python boto3 client to push and read messages of the queue.

**Storage:** up to 10 GiB per instance.

## Prerequisites

- If you have not already done so, sign up for an OSC account.
- Python environment

## Step 1: Install CLI

You will be using the CLI to create the service instances for this solution.

1. If not already installed on your machine, download and install [NodeJS](https://nodejs.org/en/download/package-manager)
2. Install OSC CLI using NodeJS package manager
```bash
% npm install -g @osaas/cli
```
3. Verify that it is installed
```bash
% osc --version
0.11.2
```

## Step 2: Setup secrets

Create two service secrets in the SmoothMQ service in the OSC web user interface.

- `accesskey=guide`
- `secretkey=guide`

The access key and secret to just serve as an example.

## Step 3: Create message queue

Create a message queue service with this command in your terminal. We will refer to the service secrets created in step 2.

```bash
% osc create poundifdef-smoothmq guide -o AccessKey="{{secrets.accesskey}}" -o SecretKey="{{secrets.secretkey}}"
```

The message queue service is now created and available at the endpoint `https://<tenant>-guide.poundifdef-smoothmq.auto.prod-se.osaas.io/` (where `<tenant>` is your tenant id).

## Step 4: Create queue and send message with Python

To verify we will write a small Python application that creates a queue and place a message on the queue. Begin with setup a Python virtual environment.

```bash
% python -m venv .venv
% . .venv/bin/activate
```

Install the Boto3 client.

```bash
% python -m pip install boto3
```

Create a Python script we call `send.py` containing:

```
import boto3
sqs = boto3.client("sqs", endpoint_url="https://<tenant>-guide.poundifdef-smoothmq.auto.prod-se.osaas.io/")
sqs.create_queue(QueueName='guide')
response = sqs.list_queues()
url = response['QueueUrls'][0]
sqs.send_message(QueueUrl=url, MessageBody="Hello world")
```

Run the script with the access key and secret that we provided when creating the message queue service.

```bash
% export AWS_ACCESS_KEY_ID=guide
% export AWS_SECRET_ACCESS_KEY=guide
python send.py
```

## Step 5: Read message from queue

Let us now develop a script we call `recv.py` containing:

```
import boto3
sqs = boto3.client("sqs", endpoint_url="https://<tenant>-guide.poundifdef-smoothmq.auto.prod-se.osaas.io/")
response = sqs.list_queues()
url = response['QueueUrls'][0]
msg = sqs.receive_message(QueueUrl=url)
print (msg['Messages'][0]['Body'])
```

And when running it we would get.

```
% python recv.py
Hello world
```