# Getting Started

[Open Source Intercom Solution](https://app.osaas.io/dashboard/service/eyevinn-intercom-manager) providing production-grade audio quality and real-time latency. This tutorial gives you a walk-through how to quickly get started with intercom as an open web service in Eyevinn Open Source Cloud.

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io)
- New signed up users can try this out 15 days for free*

\* Intercom solution consists of a CouchDB database and an Intercom instance, together consuming 20 tokens per day. From the 300 tokens you get on sign-up this will last for 15 days. To continued usage see the [paid-plan](https://app.osaas.io/dashboard/pricing) alternatives

## Step 1: Create a database for the Intercom system

Create a NoSQL database for the Intercom system by navigating to the [CouchDB open web service](https://app.osaas.io/dashboard/service/apache-couchdb). Click on the button "Create couchdb".

<img width="458" alt="Skärmavbild 2025-02-16 kl  23 08 18" src="https://github.com/user-attachments/assets/240ddb63-fea2-4b3f-916e-b88844d3d86f" />

Give the database instance the name `intercom` and enter a secret admin password.

When the database is up and running click on the instance card. Take a note of the URL to the database server instance.

<img width="425" alt="Skärmavbild 2025-02-16 kl  23 09 18" src="https://github.com/user-attachments/assets/3fc9450a-997d-4600-b0f0-851bce340420" />

Login with the admin password that you set.

<img width="728" alt="Skärmavbild 2025-02-16 kl  23 09 43" src="https://github.com/user-attachments/assets/04953521-294f-43af-9145-e01058d41e61" />

Click on the button Create Database in the top right corner.

<img width="614" alt="Skärmavbild 2025-02-16 kl  23 10 40" src="https://github.com/user-attachments/assets/bf9d2499-9a1a-4882-aa63-8ab17a5d6c3f" />

Give the database the name `intercom` and press create.
## Step 2: Create Symphony Media Bridge
- Open the SMB service page: https://app.osaas.io/dashboard/service/eyevinn-docker-wrtc-sfu
- Click the Create button on the Symphony Media Bridge card to open the Create dialog
  - Fill required fields
  - Name: Friendly identifier (example: docker-wrtc-sfu)
  - ApiKey: Paste a secure API key for the SMB instance
<img width="573" height="482" alt="image" src="https://github.com/user-attachments/assets/34e9b4e1-95b4-466b-a3c7-94b580a90198" />


- Click Create to provision the SMB instance
- After creation, wait until the SMB instance shows Status: running on the service card
<img width="501" height="246" alt="image" src="https://github.com/user-attachments/assets/5ef63415-aba5-4ef8-bab2-e1fe17475bfe" />

## Step 3: Create Intercom system

- When you return to the Intercom Create form, the SMB instance URL will automatically appear in the SMBUrl selection dropdown
<img width="671" height="1067" alt="image" src="https://github.com/user-attachments/assets/36876252-8bb5-4401-9c3e-4b3627936729" />



Now go back to the Eyevinn Open Source Cloud web console and navigate to the [open web service called Intercom](https://app.osaas.io/dashboard/service/eyevinn-intercom-manager). Create a new system by clicking on the button Create system.

<img width="467" alt="Skärmavbild 2025-05-25 kl  14 16 01" src="https://github.com/user-attachments/assets/75b70cee-de38-4d78-8940-627dae86fe20" />

Entering the values:

- Name: `tutorial`
- SmbUrl: `https://sfu02-se-sto.node.osaas.io` - this is a demo/test Symphony Media Bridge.  For production use, run a dedicated SMB instance and use that instance’s URL. If you created your own SMB earlier, select it from the dropdown when creating the Intercom service; otherwise use the test URL only for development or evaluation. Contact osc@eyevinn.se if you want assistance with setting this up or that we will host it for you.
- SmbApiKey: `ZRTdTVS3rJ`
- DbUrl: Enter the URL to the CouchDB instance you created, in our example `https://admin:secret@eyevinnlab-intercom.apache-couchdb.auto.prod.osaas.io/intercom` where `intercom` is the name of the database you created.
- OscAccessToken: Provide personal access token for automatic re-authentication and sharing production lines with external users. In the screenshot above the token is stored in a [secret](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html) called `osctoken`. This field can be left empty to start with.

### Troubleshooting

If the instance is not starting up correctly check the following:

- verify that the database URL contains the credentials, hostname and the database url. The URL should be in the form `https://admin:<database-password>@<tenant-id>-<database-instance-name>.apache-couchdb.auto.prod.osaas.io/<database-name>` for example `https://admin:secret@eyevinnlab-intercom.apache-couchdb.auto.prod.osaas.io/intercom`
- verify that the database referred to has been correctly created and exists.
- if you are referring to [secrets](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html) for instance parameters make sure they exists in this service.

## Step 4: Access the application

When the instance is up and running click on the card to access the application.

You will be asked to give permissions to the audio devices. Accept for this website or once.

<img width="639" alt="Skärmavbild 2025-02-16 kl  23 18 04" src="https://github.com/user-attachments/assets/68b98beb-3b07-408e-8fab-57155c9ca2e4" />

Enter your username and press Next.

## Step 5: Create a production

Create a new production with one line. You can add more lines later.

<img width="605" alt="Skärmavbild 2025-02-16 kl  23 19 10" src="https://github.com/user-attachments/assets/9c9cffd3-2374-4445-a2a4-e4a1e3d4c49d" />

Click on the back arrow when the production has been created.

Join the line `testing` in your production by clicking on the button Join.

<img width="431" alt="Screenshot 2025-05-20 at 15 10 31" src="https://github.com/user-attachments/assets/bdab030b-a76c-480a-bed2-130ed4af8251" />

Now you have joined the line and can invite others.

<img width="512" alt="Skärmavbild 2025-02-16 kl  23 20 55" src="https://github.com/user-attachments/assets/93fac5ba-3d77-45a1-92ee-ef311721d123" />

## Step 6: Invite others to the production

Invite users to your tenant (team) in Eyevinn Open Source Cloud and ask them to navigate to the Intercom open web service. Then they will click on the instance card that you created and will get access to the intercom system you created. Only users logged in and part of your team will have access to your system.

<img width="517" alt="Skärmavbild 2025-02-16 kl  23 24 55" src="https://github.com/user-attachments/assets/7cad7a68-bc48-4ef4-b867-723668e5cc2e" />

### Invite external users to your production line

If you want to share a line with someone who is not logged into Eyevinn Open Source Cloud, you can do that from both a call and from the main page.

Pressing the link-button on the main page will show unique URLs to all lines in that production. 

**Note:** Each URL can only be used once. If you want to invite multiple people who are not logged in, you’ll need to refresh the URL for each recipient.

<p align="center">
 <img src="https://github.com/user-attachments/assets/1fb52f9f-b0cc-402b-9993-9758513862a7" width="800" alt="share-production-links">
</p>

<br/>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7fcc5346-b135-40ca-85fd-50464aefa8d5" width="800" alt="production-links">
</p>

If you are in a call you can click the 'Share Line' button to generate the unique URL.

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/2883568f-40dc-4b99-a319-d0f8623268ce" width="500" alt="call-hotkeys">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/221991ed-8cba-4ef2-90d4-1ca6648bc2d2" width="300" alt="call-participants">
    </td>
  </tr>
</table>



