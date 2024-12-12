# Get started here!

Welcome to the developer documentation of Eyevinn Open Source Cloud! Our platform empowers developers and businesses to seamlessly integrate open source as web services into their applications and services. Build applications and solutions on these open web services to avoid being locked in to a single web services vendor. Whether you need a database to store your data, process and prepare video for online distribution, integrate with AI & ML services, a processing queue, a shared memory store, a CMS for a blog, a CRM system or a system for digital signing of documents, there is an open web service available that you can immediately create and use. We value the creators and developers of open source and that is why generated revenue is shared with the creators. 

This documentation serves as your foundational guide to integrating Eyevinn OSC web services seamlessly into your applications. 

## Start building

If you haven't done so already, you will need to signup with [Eyevinn Open Source Cloud](https://www.osaas.io) to get the personal access token to access available web services. Navigate to the [Web Console](https://app.osaas.io) and register with your email. Signup is free and on the free plan you have access to create one open web service at the time. Upgrade to startup or business plan gives you access to use more open web services at the same time. Create a tenant and you are good to go.

You can now obtain the access token by navigating to [Settings / API](https://app.osaas.io/dashboard/settings/api) in the web console. Copy this and store in your shell's environment in the environment variable `OSC_ACCESS_TOKEN`.

```bash
% export OSC_ACCESS_TOKEN=<access-token-copied-above>
```

### NodeJS example application

As an example we will build a NodeJS application that uses an open web service to store application configurations. Setup your Node project and install the Typescript client SDK.

```bash
% npm install --save @osaas/client-services
```






