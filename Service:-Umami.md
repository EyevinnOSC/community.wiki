# Umami

[Umami](https://app.osaas.io/dashboard/service/umami-software-umami) (serviceId `umami-software-umami`, license MIT) is a fast, privacy-focused web analytics tool and a simple alternative to Google Analytics. It tracks pageviews, events and user behavior without cookies or personal data. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance that stores its data in PostgreSQL.

## What it can do
* Track pageviews, events and user behavior for your websites and apps without cookies.
* Provide a dashboard with analytics per registered website.
* Give each website a tracking script (`/script.js` on your instance) and a website ID to embed in your pages.

## Creating an instance
Create a PostgreSQL database first (`birme-osc-postgresql`) and confirm it is running. When creating it, initialize it with the SQL `ALTER SYSTEM SET wal_level = 'logical';` (use the `PostgresInitDbSql` option), since the earlier guide states this cannot be configured once the database instance is up and running. The database URI is `postgres://postgres:<password>@<IP>:<PORT>/postgres`, for example `postgres://postgres:umami@203.0.113.10:10505/postgres`; read address and port with `describe-service-instance`.

Store the whole URI as a service secret with `create-service-secret` (serviceId `umami-software-umami`), for example named `dburl`. Then call `create-service-instance` with `serviceId: "umami-software-umami"`:

```json
{
  "name": "guide",
  "PostgresDbUrl": "{{secrets.dburl}}"
}
```

Wait with `wait-for-service-ready` or `get-instance-status`, then open the instance URL. Log in with the default credentials `admin` / `umami`, then change the username and password under Settings, Users so you do not keep Umami's default login.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Letters, digits and underscore (`^\w+$`); OSC limits names to 20 characters. |
| PostgresDbUrl | Yes | string, sensitive | PostgreSQL connection URL for the database where Umami stores analytics data, in the form `postgres://user:password@host:port/dbname`. Associated with `birme-osc-postgresql`. Pass it as `{{secrets.NAME}}`, which must be the entire field value. |

### PostgreSQL options (`birme-osc-postgresql`)

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Instance name. |
| PostgresPassword | Yes | string, sensitive | Password for the PostgreSQL superuser, for example `{{secrets.postgrespwd}}`. |
| PostgresUser | No | string | Superuser name. Defaults to `postgres`. |
| PostgresDb | No | string | Default database created at start. Defaults to the same name as the user. |
| PostgresInitDbArgs | No | string | Extra arguments passed to `initdb` (for example encoding or locale). |
| PostgresInitDbSql | No | string | SQL run during database initialization, for example `ALTER SYSTEM SET wal_level = 'logical';`. |

## Using the instance

### Set up a website
In Umami go to Settings, Websites and add your site. Do not include `http://` or `https://` in the URL. Then edit the website, open Tracking code, copy the code and paste it in the `<head>...</head>` section of your HTML (for a Next.js app, in the root layout). The site ID is shown under the website's details.

To use the script across environments, put the script URL and site ID in environment variables. The script URL is your Umami instance URL ending in `/script.js`:

```
UMAMI_URL=https://<tenant>-guide.umami-software-umami.auto.prod-se.osaas.io/script.js
UMAMI_SITE_ID=<site-id>
```

```tsx
const umamiUrl = process.env.UMAMI_URL;
const umamiSiteId = process.env.UMAMI_SITE_ID;

<html lang="en" className="dark">
  <head>
    <script defer src={`${umamiUrl}`} data-website-id={`${umamiSiteId}`} />
  </head>
</html>
```

## Limitations
* The PostgreSQL `wal_level = 'logical'` setting must be applied when the database is created; it cannot be configured on a running instance (per the earlier guide).
* Change the default `admin` / `umami` login after first sign-in.

## Resources
* [Umami on GitHub](https://github.com/umami-software/umami)
* [Service: PostgreSQL](https://docs.osaas.io/osaas.wiki/Service%3A-PostgreSQL.html)
