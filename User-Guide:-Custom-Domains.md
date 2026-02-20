# Custom Domains for Your Applications

Eyevinn Open Source Cloud allows you to use your own custom domain name for applications deployed via the "My Apps" feature. This guide shows you how to set up custom domains for your applications.

## What is a Custom Domain?

By default, applications deployed on OSC receive a URL like:

```
https://myapp--abc123.app.osaas.io
```

With custom domains, you can instead use your own domain:

```
https://myapp.example.com
```

## Prerequisites

- A deployed application in OSC via the "My Apps" dashboard
- A domain name that you own
- Access to your domain's DNS settings

## How Custom Domains Work

When you configure a custom domain for your OSC application:

1. OSC creates a proxy service that routes traffic from your custom domain to your application
2. An ingress is created with SSL/TLS certificate (automatically provisioned via Let's Encrypt)
3. Your DNS CNAME record points your domain to the OSC infrastructure

## Setting Up a Custom Domain

### Step 1: Deploy Your Application

First, deploy your application using the "My Apps" feature:

1. Navigate to [My Apps](https://app.osaas.io/dashboard/my-apps)
2. Click **Create App**
3. Provide your application details (name, GitHub URL, runtime type)
4. Wait for deployment to complete

You'll receive a default URL like `https://myapp--abc123.app.osaas.io`.

### Step 2: Configure Custom Domain in OSC

Via the Web Console:

1. Go to your application in the "My Apps" dashboard
2. Click on the application instance
3. Look for the **Custom Domain** section
4. Enter your desired domain name (e.g., `myapp.example.com`)
5. Click **Save** or **Update**

Via CLI:

```bash
npx @osaas/cli app update myapp \
  --custom-domain myapp.example.com
```

Via MCP (AI Agent):

> "Set up a custom domain myapp.example.com for my application myapp"

### Step 3: Get the CNAME Target

After configuring the custom domain in OSC, you'll receive a CNAME target. This is typically:

```
myapp.osaas-custom-domain.prod.osaas.io
```

The exact target will be shown in your application details.

### Step 4: Update Your DNS Settings

In your domain registrar's DNS management panel:

1. Create a new **CNAME record**
2. Set the **Name/Host** to your subdomain (e.g., `myapp` or `www`)
3. Set the **Value/Target** to the CNAME provided by OSC
4. Set **TTL** to 300 (5 minutes) or your preferred value

Example DNS record:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| CNAME | myapp | myapp.osaas-custom-domain.prod.osaas.io | 300 |

### Step 5: Wait for DNS Propagation

DNS changes can take anywhere from a few minutes to 48 hours to propagate globally. Typically, it takes 5-15 minutes.

You can check DNS propagation using:

```bash
# Check if your CNAME is resolving
dig myapp.example.com CNAME

# Or use nslookup
nslookup myapp.example.com
```

### Step 6: Verify SSL Certificate

OSC automatically provisions an SSL/TLS certificate via Let's Encrypt for your custom domain. This process begins once your DNS record is properly configured and pointing to OSC.

Certificate provisioning typically takes 2-5 minutes after DNS propagation is complete.

You can verify the certificate by visiting your custom domain in a browser:

```
https://myapp.example.com
```

The browser should show a valid SSL certificate without warnings.

## Using a Root Domain (Apex Domain)

Some DNS providers don't allow CNAME records on root domains (e.g., `example.com` without a subdomain). If you want to use a root domain:

### Option 1: Use ALIAS or ANAME Records (if supported)

Some DNS providers (Cloudflare, DNSimple, NS1) support ALIAS or ANAME records that work like CNAME for root domains:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| ALIAS | @ | myapp.osaas-custom-domain.prod.osaas.io | 300 |

### Option 2: Use a Redirect

Set up a redirect from the root domain to `www` subdomain:

1. Configure `www.example.com` as a custom domain in OSC (with CNAME)
2. Set up a redirect from `example.com` → `www.example.com` in your DNS provider's dashboard

### Option 3: Use A Records with IP Addresses

Contact OSC support to get the IP addresses for the custom domain ingress. Create A records pointing to those IPs.

Note: IP addresses can change, so this is the least recommended option.

## Troubleshooting

### My custom domain shows a certificate error

**Possible causes:**
- DNS record not yet propagated
- DNS record pointing to the wrong target
- Let's Encrypt certificate not yet provisioned

**Solutions:**
1. Verify your DNS record is correct using `dig` or `nslookup`
2. Wait 5-10 minutes for certificate provisioning
3. Check that your CNAME value exactly matches what OSC provided

### My custom domain shows "Not Found" or 404

**Possible causes:**
- Custom domain not configured in OSC
- Application not running
- Proxy service not created

**Solutions:**
1. Verify the custom domain is configured in your application settings
2. Check that your application instance is in "Running" state
3. Contact support if the issue persists

### DNS not propagating

**Solutions:**
1. Reduce TTL to 300 seconds (5 minutes)
2. Clear your local DNS cache:
   ```bash
   # macOS
   sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder

   # Windows
   ipconfig /flushdns

   # Linux
   sudo systemd-resolve --flush-caches
   ```
3. Use a different DNS server (e.g., Google's 8.8.8.8) to test
4. Use online tools like https://dnschecker.org to verify propagation

### Certificate renewal issues

Let's Encrypt certificates are valid for 90 days and should automatically renew. If you see certificate expiration warnings:

1. Check that your DNS record is still correctly configured
2. Verify the application instance is still running
3. Contact OSC support if auto-renewal failed

## Multiple Custom Domains

Currently, each application can have one custom domain configured. If you need multiple domains pointing to the same application:

1. Configure one domain as the custom domain in OSC
2. Use DNS redirects for additional domains to point to the primary custom domain

## Custom Domain Best Practices

### Use Subdomains

For production applications, use a subdomain rather than the root domain:

- Good: `app.example.com`, `api.example.com`, `dashboard.example.com`
- Avoid: `example.com` (root domain complications)

### Set Appropriate TTL

- **Development/Testing**: Use low TTL (300 seconds) for quick changes
- **Production**: Use higher TTL (3600 seconds or more) for better DNS caching

### Monitor Certificate Expiration

While Let's Encrypt certificates auto-renew, monitor your application to ensure certificates remain valid. OSC handles renewal automatically, but DNS misconfigurations can prevent renewal.

### Keep DNS Records Updated

If you delete your application in OSC, remember to also remove the corresponding DNS record.

## Security Considerations

- All custom domains automatically receive SSL/TLS certificates via Let's Encrypt
- OSC enforces HTTPS - HTTP requests are automatically redirected to HTTPS
- The ingress includes security headers and protections
- Maximum request body size is 64MB by default

## Removing a Custom Domain

To remove a custom domain from your application:

Via Web Console:
1. Go to your application in "My Apps"
2. Clear the custom domain field
3. Save changes

Via CLI:
```bash
npx @osaas/cli app update myapp --custom-domain ""
```

After removing the custom domain in OSC, also delete the DNS record from your domain registrar.

## Related Resources

- [User Guide: Deploy or Publish Your Application](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Deploy-or-Publish-Your-Application.html) - Application deployment methods
- [User Guide: Publish Web Application](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Publish-Web-Application.html) - Detailed publishing guide
- [Service: Web Runner](https://docs.osaas.io/osaas.wiki/Service%3A-Web-Runner.html) - Running Node.js applications
- [OSC CLI Guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-OSC-CLI.html) - Command-line tool reference

## Need Help?

If you encounter issues setting up a custom domain:

- Check the [FAQ](https://docs.osaas.io/osaas.wiki/FAQ.html)
- Ask in the [GitHub Community Forum](https://github.com/EyevinnOSC/community/discussions)
- Join our [Slack Channel](https://slack.osaas.io) for real-time support
