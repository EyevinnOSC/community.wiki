# Custom Domains for Your Applications

Eyevinn Open Source Cloud allows you to assign custom domain names to applications deployed via the "My Apps" feature. This guide explains the three types of domains available and how to configure each one.

## Domain Types

OSC supports three distinct domain types. Understanding the difference is important before you begin.

### Managed Domains

Managed domains are subdomains under the OSC platform domain. They are covered by a wildcard TLS certificate managed by the platform — no DNS configuration is required from you.

Managed domain patterns:

| Environment | Pattern |
|-------------|---------|
| Production | `<subdomain>.apps.osaas.io` |
| Stage | `<subdomain>.apps.stage.osaas.io` |
| Dev | `<subdomain>.apps.dev.osaas.io` |

You choose the subdomain prefix; the platform ensures it is unique and provides automatic HTTPS.

### Custom Domains

Custom domains are domain names you own and control (e.g., `myapp.example.com`). They require:

- A **paid plan (Personal or above)**
- DNS configuration at your domain registrar (CNAME record pointing to the OSC load balancer)
- An individual Let's Encrypt certificate, which the platform provisions automatically once DNS is configured

Custom domains require a **paid plan** (Personal, €15/mo, or above). They are not available on the Free plan. CDN acceleration for a custom domain is a separate feature that still requires the Professional plan; see [CDN Custom Domains](User-Guide:-CDN-Custom-Domains).

### Wildcard Domains

Wildcard domains map an entire subdomain namespace (e.g., `*.pds.example.com`) to a single service instance. They require:

- A **paid plan (Personal or above)**
- A wildcard TLS certificate in PEM format that you supply
- An A record in DNS pointing the wildcard entry to the platform's ingress IP (returned as `dnsTarget` after creation)

Unlike custom domains, OSC does not provision certificates for wildcard domains automatically — you obtain the certificate from any certificate authority and upload it. The platform stores and serves it. When the certificate approaches expiry, you can rotate it via the web console without any downtime.

## Default Application URL

When you deploy an application via My Apps without configuring a domain, it receives a default URL in this format:

```
https://<10-char-hash>.apps.osaas.io
```

The 10-character hash is a stable identifier derived from your tenant ID and application name. To get a friendlier URL like `mycoolapp.apps.osaas.io` instead, you can set up a managed domain — see "Setting Up a Managed Domain" below. Managed domain names are subject to availability; if your preferred subdomain is already taken, you will need to choose a different one.

## Custom Domain Reflected in App Listings

Once a custom or managed domain is mapped to your application, the `url` field returned by `list-my-apps`, `get-my-app`, and the MCP tools reflects the mapped domain rather than the internal runner URL. This means callbacks, webhooks, OAuth redirect URIs, and CORS configurations that rely on the app URL will automatically point to the correct public-facing address after a domain is mapped.

## Prerequisites

- A deployed application in OSC via the My Apps dashboard
- For managed domains: any plan (including Free)
- For custom domains: a **paid plan (Personal or above)**, a domain name you own, and access to your DNS provider's settings
- For wildcard domains: a **paid plan (Personal or above)**, a wildcard TLS certificate (PEM format) from a certificate authority, and access to your DNS provider's settings

## Setting Up a Managed Domain

Managed domains are the simplest option. No DNS changes are needed.

### Via Web Console

1. Navigate to [My Apps](https://app.osaas.io/dashboard/my-apps)
2. Click the **Domains** tab
3. Click **Add Domain**
4. Select **Managed** as the domain type
5. Enter your desired subdomain (e.g., `my-app`)
6. The full domain is shown in the UI (e.g., `my-app.apps.osaas.io`)
7. Select the instance to map to this domain
8. Click **Add Domain** to confirm

The domain is active immediately once created.

### Via MCP (AI Agent)

You can ask the OSC Architect to set up a managed domain:

> "Create a managed domain `my-app.apps.osaas.io` for instance `myapp` of service `eyevinn-web-runner`"

Or use the MCP tool directly:

```
create-my-domain
  domain: "my-app.apps.osaas.io"
  instanceName: "myapp"
  serviceId: "eyevinn-web-runner"
  isManaged: true
```

Setting `isManaged: true` explicitly requests a platform-managed domain. When omitted, the platform infers the type from the domain pattern.

> **Note on `serviceId`:** The `serviceId` identifies the runtime backing your app. For applications deployed via My Apps, use the correct service ID for your runtime:
> - Node.js apps → `eyevinn-web-runner`
> - Python apps → `eyevinn-python-runner`
> - WebAssembly apps → `eyevinn-wasm-runner`
>
> For catalog services, use the service ID shown on the service page at [app.osaas.io](https://app.osaas.io). An instance can have multiple custom domain mappings — see [Multiple Custom Domains](#multiple-custom-domains) below. To update an existing single domain mapping, use `update-my-domain`.

## Setting Up a Custom Domain

Custom domains require DNS configuration in addition to the steps above.

### Step 1: Add the Domain in OSC

#### Via Web Console

1. Navigate to [My Apps](https://app.osaas.io/dashboard/my-apps)
2. Click the **Domains** tab
3. Click **Add Domain**
4. Select **Custom** as the domain type (requires a paid plan, Personal or above)
5. Enter your domain name (e.g., `myapp.example.com`)
6. Select the instance to map to this domain
7. Click **Add Domain** to confirm

After creation, the domain appears in the table with a **Custom** badge. Click the info icon next to it to see the DNS target you need to use.

> **Companion domain prompt:** After adding a custom domain, the dialog automatically suggests adding the corresponding companion domain. If you add `www.example.com`, it offers to also create `example.com` (and vice versa). Click **Add** to create both domains at once, or **Dismiss** to skip. This saves a separate trip through the Add Domain flow when you want both apex and `www` variants pointing to the same instance.

#### Via MCP (AI Agent)

> "Create a custom domain `myapp.example.com` for instance `myapp` of service `eyevinn-web-runner`"

Or use the MCP tool directly:

```
create-my-domain
  domain: "myapp.example.com"
  instanceName: "myapp"
  serviceId: "eyevinn-web-runner"
```

The tool returns the domain details including the `dnsTarget` value you need for the next step.

If your workspace is on the Free plan, the tool returns an error explaining that custom domains require a paid plan (Personal or above), together with a link to the pricing page. In the web console, the Add Domain and Edit Domain dialogs show an **Upgrade** button in the same situation, and so does attaching a custom domain to a My Page. Managed `apps.osaas.io` domains are not plan-gated.

### Step 2: Get the DNS Target

After creating a custom domain, OSC returns a `dnsTarget` value. This is the hostname or IP address of the OSC load balancer, dynamically provided by the platform.

In the web console, you can retrieve this at any time by clicking the info icon next to the domain in the Domains tab.

Via MCP:

```
list-my-domains
```

The output for each custom domain includes a `DNS Target` line with the value to use.

### Step 3: Configure DNS at Your Registrar

In your domain registrar's DNS management panel:

1. Create a new **CNAME record**
2. Set the **Name/Host** to your subdomain (e.g., `myapp` for `myapp.example.com`)
3. Set the **Value/Target** to the DNS target shown in the OSC web console or returned by the API
4. Set **TTL** to 300 (5 minutes) is recommended initially

Example DNS record (using the target provided by OSC after domain creation):

| Type | Name | Value | TTL |
|------|------|-------|-----|
| CNAME | myapp | `<dns-target-from-osc>` | 300 |

Do not use a hardcoded hostname — always copy the actual `dnsTarget` value from OSC, as it reflects the live load balancer address.

#### Root (apex) domains

A CNAME record is not allowed at the root of a domain (for example `example.com`), so the subdomain instructions above do not work for root domains. Use one of these options instead:

| Domain type | DNS record |
|-------------|------------|
| Subdomain (for example `www.example.com`) | CNAME pointing to the DNS target |
| Root domain (for example `example.com`) | A record pointing to the current IP address of the DNS target |
| Root domain, if your DNS provider supports it | ALIAS or ANAME record pointing to the DNS target |

The MCP tools `list-my-domains`, `create-my-domain` and `update-my-domain` print these options for every custom domain, including the current IP address to use for the A record. If the address cannot be resolved, the tools tell you to look it up with `dig +short <dns-target>`.

Let's Encrypt certificates are issued automatically with either record type once the domain resolves to OSC. OSC intends to keep the address stable and will announce any change in advance. An A record does not follow changes automatically, so update it if you are notified of a new address. ALIAS and ANAME records follow address changes on their own.

### Step 4: Wait for DNS Propagation

DNS changes can take anywhere from a few minutes to 48 hours to propagate globally. Typically, it takes 5-15 minutes.

You can check propagation using:

```bash
# Check if your CNAME is resolving
dig myapp.example.com CNAME

# Or use nslookup
nslookup myapp.example.com
```

### Step 5: SSL Certificate Provisioning

Once DNS is correctly configured, OSC automatically provisions an individual Let's Encrypt TLS certificate for your custom domain via cert-manager. Certificate provisioning typically takes 2-5 minutes after DNS propagation completes.

You can verify the certificate by visiting your custom domain in a browser:

```
https://myapp.example.com
```

The browser should show a valid SSL certificate without warnings.

## Path-Prefix Routing with originPath

When mapping a custom domain to a service instance, you can optionally specify an `originPath` to forward requests to a sub-path on the instance rather than its root.

This is useful when the content you want to expose lives at a specific path on the service. For example, MinIO stores objects under a bucket path — if you want `files.example.com/` to serve files from the `my-bucket` bucket, set `originPath: /my-bucket`. Requests arriving at `files.example.com/` are rewritten to `<instance>/my-bucket/` before reaching the service.

### Via MCP (AI Agent)

```
create-my-domain
  domain: "files.example.com"
  instanceName: "my-minio"
  serviceId: "minio-minio"
  originPath: "/my-bucket"
```

### Via CLI

```bash
osc create-domain files.example.com --instance my-minio --service minio-minio --origin-path /my-bucket
```

The `originPath` value is stored with the domain mapping and shown in `list-my-domains` output. It is set at creation time and cannot be changed after the domain is created — delete and recreate the mapping if you need a different path.

## Setting Up a Wildcard Domain

Wildcard domains let you map an entire subdomain namespace (e.g., `*.pds.example.com`) to a single service instance. All requests matching the wildcard pattern are routed to that instance, regardless of the subdomain prefix. This is useful for multi-tenant applications where each tenant gets their own subdomain — for example, a Bluesky Personal Data Server where each user gets a handle under `*.pds.example.com`.

Wildcard domains require:

- A **paid plan (Personal or above)**
- A wildcard TLS certificate (PEM format) that you supply — OSC does not issue wildcard certificates automatically
- DNS configuration at your registrar (an **A record** pointing `*.yourdomain.com` to the platform's ingress IP)

> **Note:** Wildcard domains differ from regular custom domains in two important ways. First, OSC provisions a Let's Encrypt certificate automatically for regular custom domains, but for wildcard domains you must provide your own certificate — Let's Encrypt wildcard certificates require DNS-01 challenge validation which OSC does not perform on your behalf. Second, wildcard domains require an **A record** in DNS (not a CNAME), because the platform returns an IP address as the `dnsTarget` for wildcard routing.

### Step 1: Obtain a Wildcard Certificate

Get a wildcard TLS certificate from a certificate authority of your choice. Your certificate must:

- Cover the wildcard domain pattern (e.g., `*.pds.example.com`)
- Be in PEM format (`.pem` file containing the full certificate chain)
- Include a matching PEM-encoded private key

Certificate authorities that issue wildcard certificates include Let's Encrypt (via manual DNS-01 challenge with `certbot --manual`), ZeroSSL, DigiCert, and others.

### Step 2: Create the Wildcard Domain Mapping

#### Via Web Console

1. Navigate to [My Apps](https://app.osaas.io/dashboard/my-apps)
2. Click the **Domains** tab
3. Click **Add Domain**
4. Select **Wildcard** as the domain type (requires a paid plan, Personal or above)
5. Enter your wildcard domain pattern (e.g., `*.pds.example.com`)
6. Select the target instance
7. Paste your PEM certificate and PEM private key in the respective fields
8. Click **Add Domain** to confirm

After creation, the domain appears in the table with a purple **Wildcard** chip. The table also shows the certificate expiry date, with a warning indicator if expiry is within 30 days.

#### Via Backend API

Wildcard domain management is currently available via the web console. MCP tool support is planned for a future release.

OSC returns a `dnsTarget` value (an IP address) after creation. Copy this value — you need it for the next step.

### Step 3: Configure DNS

In your domain registrar's DNS management panel, create a wildcard **A record** (not CNAME):

| Type | Name | Value | TTL |
|------|------|-------|-----|
| A | `*.pds` | `<ip-from-osc-dnsTarget>` | 300 |

This routes all subdomains under `pds.example.com` to the OSC ingress IP.

> **Why an A record?** For wildcard domains, the platform returns an IP address as the DNS target. An A record maps a hostname to an IP address directly. Unlike regular custom domains (which use a CNAME to a hostname), wildcard A records are widely supported by DNS providers for wildcard entries.

### Rotating a Wildcard Certificate

The web console shows each wildcard domain's certificate expiry date. When your certificate is approaching expiry, rotate it before it expires to avoid service interruption.

#### Via Web Console

1. Navigate to [My Apps](https://app.osaas.io/dashboard/my-apps)
2. Click the **Domains** tab
3. Find the wildcard domain row and click **Rotate Cert**
4. Paste the new PEM certificate and PEM private key
5. Click **Update** to confirm

The new certificate is validated before the old one is replaced, ensuring continuity of service.

### Removing a Wildcard Domain

#### Via Web Console

1. Navigate to [My Apps](https://app.osaas.io/dashboard/my-apps)
2. Click the **Domains** tab
3. Find the wildcard domain row and click **Delete**
4. Confirm the deletion

This removes the ingress, TLS secret, and domain record. After removal, also remove the wildcard DNS record from your registrar.

## Multiple Custom Domains

An instance can have more than one custom domain mapped to it. This is useful when you want to serve the same application under multiple hostnames — for example, both `app.example.com` and `www.example.com`.

To add a second (or further) custom domain, use the same flow as adding the first: navigate to the **Domains** tab, click **Add Domain**, and enter the additional domain. Each domain gets its own DNS target and Let's Encrypt certificate.

**Updating when multiple domains exist:** The `update-my-domain` MCP tool and the web console **Edit** action only work when an instance has a single domain mapping. If an instance already has two or more custom domains, you must remove the one you want to replace first using the per-domain delete, then add the new domain.

## Updating a Domain

To change the domain mapped to an existing instance (single-domain instances only):

> **Note:** Switching an existing mapping to a custom domain requires a **paid plan** (Personal or above), the same as creating a new custom domain mapping. If you are on the Free plan, swapping a managed domain to a custom one is rejected; re-saving the same domain or switching between managed domains is unaffected.

### Via Web Console

1. Navigate to My Apps and click the **Domains** tab
2. In the row for the domain you want to change, click **Edit**
3. Enter the new domain and confirm

### Via MCP

```
update-my-domain
  instanceName: "myapp"
  domain: "newdomain.example.com"
  serviceId: "eyevinn-web-runner"
```

If switching to a custom domain, a new DNS target will be returned — update your DNS accordingly.

If the instance has more than one domain, this call returns a `409 multi_domain_ambiguous` error with the list of all currently mapped domains. Delete the specific domain you want to replace first, then add the new one.

## Removing a Domain

To remove a domain mapping from your application:

### Via Web Console

1. Navigate to My Apps and click the **Domains** tab
2. In the row for the domain you want to remove, click **Delete**
3. Confirm the deletion in the dialog

After removing the domain in OSC, also delete the corresponding DNS record from your registrar (for custom domains).

### Via MCP

When an instance has a single domain:

```
delete-my-domain
  serviceId: "eyevinn-web-runner"
  instanceName: "myapp"
```

When an instance has multiple domains, specify which domain to remove:

```
delete-my-domain
  serviceId: "eyevinn-web-runner"
  instanceName: "myapp"
  domain: "app.example.com"
```

Sibling domains remain intact — only the specified domain is removed.

## Listing Your Domains

### Via Web Console

All your domain mappings are listed in My Apps under the **Domains** tab. The table shows the domain name, instance name, service ID, and domain type. Wildcard domains are shown with a purple **Wildcard** chip. For non-managed domains (custom Let's Encrypt domains and wildcard domains), the certificate expiry date is shown in the table, with a warning indicator if expiry is within 30 days.

### Via MCP

```
list-my-domains
```

Each domain entry in the output includes:

- `isWildcard` — whether the domain is a wildcard mapping
- `expiresAt` — certificate expiry date (shown for custom and wildcard domains; for wildcard domains this reflects the tenant-supplied certificate)
- `subjectAltNames` — the Subject Alternative Names covered by the certificate
- `certStatus` — cert-manager provisioning status for custom Let's Encrypt domains: `valid`, `pending`, `failed`, or `unknown`. Not present for managed or wildcard domains.
- `certMessage` — human-readable status message from cert-manager when `certStatus` is `pending` or `failed`. Useful for diagnosing why a certificate has not been issued yet (e.g. DNS propagation in progress, ACME challenge failed).

## Checking Domain Availability

Before creating a managed domain, you can verify whether a subdomain is already taken.

### Via MCP

```
check-domain-availability
  domain: "my-app.apps.osaas.io"
```

The tool returns whether the domain is available. If it is already in use by another tenant, you will need to choose a different subdomain.

## Using a Root Domain (Apex Domain)

Some DNS providers do not allow CNAME records on root domains (e.g., `example.com` without a subdomain). Options:

### Option 1: Use ALIAS or ANAME Records (if supported)

Some DNS providers (Cloudflare, DNSimple, NS1) support ALIAS or ANAME records that function like CNAME records for root domains. Use the DNS target from OSC as the value.

### Option 2: Use a Subdomain and Redirect

1. Configure `www.example.com` as a custom domain in OSC
2. Set up a redirect from `example.com` to `www.example.com` in your DNS provider's dashboard

## Troubleshooting

### "Domain proxy name too long" error when adding a custom domain

This error occurs when the proxy service name the platform generates from your workspace ID, app name, and service ID exceeds 63 characters — the DNS-1035 label limit for Kubernetes Service resources.

**Error message:** `domain_proxy_name_too_long: proxy-{name} must be no more than 63 characters`

**Resolution:** Delete the application and recreate it with a shorter name.

1. Note the configuration you want to preserve (environment variables, git URL, etc.)
2. Delete the current application via My Apps
3. Recreate it with a shorter name (fewer characters in the App Name field)
4. Re-add the custom domain mapping

When using the MCP tool, the error response includes the maximum allowed name length for your specific workspace and service combination, so you know exactly how many characters are available.

### Certificate error on custom domain

Possible causes:
- DNS record not yet propagated
- CNAME target is incorrect
- Let's Encrypt certificate not yet provisioned

Steps to resolve:
1. Verify the DNS record using `dig myapp.example.com CNAME`
2. Confirm the CNAME value exactly matches the `dnsTarget` shown in the web console
3. Wait 5-10 minutes for certificate provisioning after DNS propagation completes

### "Not Found" or 404 on the custom domain

Possible causes:
- Domain not yet created in OSC
- Application instance not in a running state
- DNS not yet propagated

Steps to resolve:
1. Verify the domain mapping exists in the Domains tab
2. Check that the application instance is running in My Apps
3. Verify DNS propagation with `dig` or an online tool like https://dnschecker.org

### DNS not propagating

Steps to resolve:
1. Reduce TTL to 300 seconds (5 minutes) if it is higher
2. Clear your local DNS cache:
   ```bash
   # macOS
   sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder

   # Windows
   ipconfig /flushdns

   # Linux
   sudo systemd-resolve --flush-caches
   ```
3. Test with a public DNS server (e.g., Google's 8.8.8.8) to confirm propagation

### Wildcard domain not routing traffic

Possible causes:
- DNS A record not yet propagated
- A record points to the wrong IP (use the `dnsTarget` value returned by OSC exactly)
- Certificate does not cover the wildcard pattern (check `subjectAltNames` in the domain listing)

Steps to resolve:
1. Verify the A record using `dig *.pds.example.com A` (or a specific subdomain)
2. Confirm the value matches the IP in the OSC web console
3. Wait 5-15 minutes for DNS propagation

### Wildcard certificate is about to expire

The Domains tab shows a warning indicator next to the certificate expiry date when expiry is within 30 days. Use the **Rotate Cert** button to upload a new certificate before the current one expires. Service continues uninterrupted during rotation.

### Custom domain option is disabled in the web console

Custom and wildcard domains require a **paid plan** (Personal, €15/mo, or above). If the **Custom** or **Wildcard** option is greyed out in the Add Domain dialog, upgrade to the Personal plan or higher to unlock custom domains.

## Best Practices

- Use subdomains rather than root domains to avoid CNAME limitations.
- Set a low TTL (300 seconds) initially so DNS changes take effect quickly.
- Once DNS is stable, you can increase TTL (e.g., 3600 seconds) for better caching.
- If you delete an application in OSC, also remove the DNS record at your registrar.
- Let's Encrypt certificates renew automatically. If a renewal fails, verify the DNS record still points to the correct target.
- For wildcard domains, monitor the certificate expiry date shown in the Domains tab. Rotate the certificate before it expires — the platform shows a warning indicator when expiry is within 30 days.
- For custom Let's Encrypt domains, the Domains tab also shows the certificate expiry date. Let's Encrypt certificates renew automatically, but if DNS is broken or the cert-manager challenge fails, renewal will not complete. The expiry chip lets you catch this early.

## HTTP Basic Auth

You can add HTTP Basic Auth to any My App instance that has a custom or managed domain. When enabled, the browser prompts visitors for a username and password before they can reach your application. This is useful for protecting staging environments, admin panels, or any app you want to restrict to known users.

Basic Auth is enforced at the nginx ingress layer — no changes to your application code are required. It applies to every domain attached to the app, including a second or later custom domain, and to domains added after Basic Auth was enabled. Responses from protected apps are sent with `Cache-Control: private, no-store`, so shared caches and CDNs do not store them.

### Enabling Basic Auth

Use the deploy-manager API:

```bash
curl -X PUT https://deploy.svc.prod.osaas.io/myapps/{appId}/auth \
  -H "Authorization: Bearer <your-pat>" \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "your-secure-password"}'
```

Constraints:
- **Username**: 1–64 characters; letters, digits, dots, underscores, and hyphens only
- **Password**: 12–72 bytes

The endpoint creates an htpasswd Secret in the ingress namespace and patches the proxy Ingress annotations. The change takes effect within seconds.

### Disabling Basic Auth

```bash
curl -X DELETE https://deploy.svc.prod.osaas.io/myapps/{appId}/auth \
  -H "Authorization: Bearer <your-pat>"
```

The DELETE call is idempotent — it returns 200 even if Basic Auth was not previously enabled.

> **Note:** Basic Auth is applied at the ingress proxy level and is independent of any auth your application implements internally. Enabling Basic Auth does not affect HTTPS certificate provisioning or custom domain routing.

## Security Notes

- All custom domains receive SSL/TLS certificates via Let's Encrypt automatically.
- Wildcard domains use the TLS certificate you provide. You are responsible for obtaining and renewing the certificate.
- HTTP requests are automatically redirected to HTTPS.
- The maximum request body size is 64MB.

## Related Resources

- [User Guide: Deploy or Publish Your Application](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Deploy-or-Publish-Your-Application.html) - Application deployment methods
- [User Guide: Publish Web Application](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Publish-Web-Application.html) - Detailed publishing guide
- [Service: Web Runner](https://docs.osaas.io/osaas.wiki/Service%3A-Web-Runner.html) - Running Node.js applications

## Need Help?

If you encounter issues setting up a domain:

- Check the [FAQ](https://docs.osaas.io/osaas.wiki/FAQ.html)
- Ask in the [GitHub Community Forum](https://github.com/EyevinnOSC/community/discussions)
- Join our [Slack Channel](https://slack.osaas.io) for real-time support
