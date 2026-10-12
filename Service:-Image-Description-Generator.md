# Getting Started

Generate image alt description tags effortlessly with the [Image Description Generator](https://app.osaas.io/dashboard/service/eyevinn-img-alt-gen) available as an open web service in Eyevinn Open Source Cloud. This tutorial gives you a walk-through on how to get started.

## Prerequisites

 - If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/)
 - Open AI account and API key

## Step 1: Store Open AI API key as a secret

Navigate to the [Image Description Generator service in the Eyevinn Open Source Cloud web console](https://app.osaas.io/dashboard/service/eyevinn-img-alt-gen) and click on the tab Service Secrets. Click on the button "New Secret".

<img width="457" alt="Skärmavbild 2025-02-27 kl  09 52 50" src="https://github.com/user-attachments/assets/40e21a21-c55a-40d9-9565-bb912f197664" />

Give the secret a name, for example `openaikey` and enter the API key.

## Step 2: Create a generator

Now click on the tab "My generators" and press the button "Create generator" and enter name of the generator and a reference to your openaikey secret.

<img width="477" alt="Skärmavbild 2025-02-27 kl  09 54 12" src="https://github.com/user-attachments/assets/82e40ed4-741e-48d6-8a71-866bcfa980d1" />

When the service is up and running you can try this out by clicking on "Open API Docs" in the instance menu.

<img width="614" alt="Skärmavbild 2025-02-27 kl  09 55 01" src="https://github.com/user-attachments/assets/18060a42-77fa-4250-9dae-30c4549e04ae" />

Here you can try it out in the web browser. Click on the `/image/alt` accordion and the button "Try it out". Enter this URL as a query parameter `https://blog.osaas.io/wp-content/uploads/2025/02/image-1536x851.png` and press Execute.

<img width="881" alt="Skärmavbild 2025-02-27 kl  09 56 41" src="https://github.com/user-attachments/assets/5c52591c-21e3-4342-a3dd-d3e3f46603c9" />

In response you get an HTML code including a link to the image and the alt description.

```
<img src="https://blog.osaas.io/wp-content/uploads/2025/02/image-1536x851.png" alt="The image shows a dashboard displaying the status, uptime, error counts, and stream information for media monitoring." />
```

## Using the API

To use the API in your application you need to provide a service access token. To generate a service access token we can use the OSC command line tool.

Create a personal access token on the [API Access](https://app.osaas.io/dashboard/profile/api) page of the Eyevinn OSC web console (see [Finding Your API Token](https://docs.osaas.io/osaas.wiki/MCP-Connection-Troubleshooting.html#finding-your-api-token)) and copy it to your clipboard. Store it in your terminal's environment in the variable `OSC_ACCESS_TOKEN`.

```bash
% export OSC_ACCESS_TOKEN=<personal-access-token>
```

Now you can generate the service access token using the OSC command line tool.

```bash
% npx @osaas/cli service-access-token eyevinn-img-alt-gen
<service-token>
```

Then you can use for example `curl` or another HTTP client to generate a description.

```bash
% curl -H 'Authorization: Bearer <service-token>' "https://eyevinnlab-tutorial.eyevinn-img-alt-gen.auto.prod-se.osaas.io/image/alt?url=https%3A%2F%2Fblog.osaas.io%2Fwp-content%2Fuploads%2F2025%2F02%2Fimage-1536x851.png&format=text"
The image displays a dashboard tracking the status and performance of streaming monitors, showing active status, uptime, and error rates.
```
