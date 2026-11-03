## Getting Started

Roundcube Webmail is a browser-based mail client that you can connect with any IMAP/SMTP compatible mail service including your own hosted service. Available as an [open web service](https://app.osaas.io/dashboard/service/roundcube-roundcubemail) you can quickly get started. This guide describes how.

**Storage:** up to 10 GiB per instance.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/).
- IMAP and SMTP access credentials for your mail service. If you want to use the mail service provided by OSC you can create a workspace mailbox yourself, see the [Team Email](User-Guide:-Team-Email) user guide. Mailboxes are available on Personal plans and above (Personal, Professional, Business, Enterprise and Reseller).

## Step 1: Create a web mail instance

Navigate to the [Roundcube Webmail)(https://app.osaas.io/dashboard/service/roundcube-roundcubemail) open web service in the OSC web console and click on the "Create roundcubemail" button. Enter the following values:

- ***Name***: `guide`
- ***ImapAddress***: `ssl://mail.osaas.io`
- ***ImapPort***: `993`
- ***SmtpAddress***: `tis://mail.osaas.io`
- ***SmtpPort***: `587`

<img width="454" height="563" alt="Skärmavbild 2025-08-10 kl  14 14 27" src="https://github.com/user-attachments/assets/c8c9a879-f0c0-4654-b6ee-8eed95d6f677" />

In this example we are using the mail service offered by OSC. Now press Create and wait for the instance status to become green.

<img width="408" height="206" alt="Skärmavbild 2025-08-10 kl  14 18 03" src="https://github.com/user-attachments/assets/b543205b-eb4b-4af8-adbf-c43b5eb5ac5a" />

## Step 2: Login

When the status is green click on the instance card.

<img width="1392" height="813" alt="Skärmavbild 2025-08-10 kl  14 19 14" src="https://github.com/user-attachments/assets/a5d25374-3681-4f01-935d-7b2f57e02b12" />

Login with the credentials for your email account.
 
<img width="1397" height="766" alt="Skärmavbild 2025-08-10 kl  14 20 25" src="https://github.com/user-attachments/assets/11bbfe4c-6603-4266-98fd-74014c6a778b" />

Now you have a webmail instance connected with the mail service you configured and you can share the instance URL with others that have accounts on this mail service if you want to provide browser-based mail client for them.