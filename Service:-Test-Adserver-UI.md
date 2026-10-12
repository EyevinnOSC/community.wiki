# Getting Started

The Test Adserver UI is a web-based frontend for the [Eyevinn Test Adserver](https://docs.osaas.io/osaas.wiki/Service%3A-Test-Adserver.html). Instead of constructing VAST requests and reading raw XML through the Swagger page, the UI gives you a visual interface to browse sessions, inspect ad responses, and review tracking events. Available as an [open web service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/ablindberg-adserver-frontend).

## Prerequisites

- If you have not already done so, sign up for an [Eyevinn OSC account](https://app.osaas.io/).
- You need a running Test Adserver instance. Follow the [Test Adserver guide](https://docs.osaas.io/osaas.wiki/Service%3A-Test-Adserver.html) to create one first.

## Step 1: Create a Test Adserver UI instance

Navigate to the [Test Adserver UI service in Eyevinn Open Source Cloud](https://app.osaas.io/dashboard/service/ablindberg-adserver-frontend) and click **Create adserver-frontend**.

Enter a name for the instance (alphanumeric, no spaces) and click **Create**. Once the status turns green and shows **running**, click the instance card to open the UI.

## Step 2: Point the UI at your Test Adserver

In the UI, enter the base URL of your Test Adserver instance:

```
https://<tenant>-<name>.eyevinn-test-adserver.auto.prod-se.osaas.io
```

You can then browse sessions, inspect VAST responses, and check which tracking events fired for each ad session — without writing a single API call by hand.

## CLI usage

```bash
osc create ablindberg-adserver-frontend myui
```

## Resources

- [Test Adserver on GitHub](https://github.com/Eyevinn/test-adserver)
- [Test Adserver guide on OSC](https://docs.osaas.io/osaas.wiki/Service%3A-Test-Adserver.html)
