# DocuSeal

[DocuSeal](https://app.osaas.io/dashboard/service/docusealco-docuseal) (serviceId `docusealco-docuseal`) is an open source document signing platform: create fillable PDF forms, collect electronic signatures and track document completion without sending documents to a third-party service. It is a self-hosted alternative to DocuSign and HelloSign. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance with up to 10 GiB of storage per instance. License: AGPL-3.0. Source: [docusealco/docuseal](https://github.com/docusealco/docuseal).

## What it can do
* Create templates from PDFs or blank pages with signature, text, initials and date fields.
* Send documents to signers by email and track completion in the Submissions view.
* Store documents and signatures on your own instance.

## Creating an instance
Call `create-service-instance` with `serviceId: "docusealco-docuseal"`. The instance name must be alphanumeric and at most 20 characters. DocuSeal uses an embedded SQLite database by default, so no external database or other OSC service is required.

```json
{ "name": "mysigning" }
```

Wait with `wait-for-service-ready` (or `get-instance-status`) and read the URL with `describe-service-instance`.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric/underscore only, at most 20 characters. |

The service has no other options and no secrets.

## Using the instance

### Create the admin account
Open the instance URL. On first visit a setup wizard asks for an admin email address, a password and, optionally, outgoing email (SMTP) settings for signature requests. DocuSeal has no preset admin credentials; they are created in this wizard and are not stored by OSC.

### Create and send a document
1. In the DocuSeal dashboard, click **Create Template** and upload a PDF or start from a blank template.
2. Drag signature, text, initials and date fields onto the pages.
3. Save the template, then click **Send** to create a signing submission.
4. Enter the signer's email address; DocuSeal sends a link to fill in and sign.
5. Track completion in the **Submissions** view.

### Email notifications
Signing requests and completion notifications are sent by email. Configure SMTP under **Settings > Email** (host, port, credentials) and send a test email. If you have an [OSC Team Email](User-Guide:-Team-Email) instance, you can use its SMTP credentials.

## CLI usage
```bash
osc create docusealco-docuseal mysigning
```

## Resources
* [DocuSeal documentation](https://www.docuseal.com/docs/welcome-to-docuseal)
* [DocuSeal on GitHub](https://github.com/docusealco/docuseal)
