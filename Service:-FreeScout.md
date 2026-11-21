# FreeScout

[FreeScout](https://app.osaas.io/dashboard/service/freescout-help-desk-freescout) (serviceId `freescout-help-desk-freescout`) is an open source, self-hosted help desk with features akin to Zendesk and Help Scout. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance with up to 10 GiB of storage per instance. License: AGPL-3.0.

## What it can do
* Run a shared help desk where you create and configure mailboxes and users.
* Manage tickets and settings through an admin interface, mobile-friendly and customizable.
* Keep data and control in your own OSC workspace.

## Creating an instance
FreeScout needs a MySQL-compatible database. Create it first and confirm it is running: [MariaDB](https://docs.osaas.io/osaas.wiki/Service%3A-MariaDB.html) (`linuxserver-docker-mariadb`).

1. Create a secret for the database password with `create-service-secret` (serviceId `linuxserver-docker-mariadb`), for example `dbpassword`.
2. Create a MariaDB instance with `create-service-instance`:

```json
{
  "name": "freescoutdb",
  "RootPassword": "{{secrets.dbpassword}}",
  "Database": "freescout",
  "User": "freescout",
  "Password": "{{secrets.dbpassword}}"
}
```

3. Read the database address and port with `describe-service-instance` and build the URL `mysql://freescout:<db-password>@<instance-ip>:<instance-port>/freescout`.
4. Store that URL as a secret `dburl` and the admin password as `adminpassword` with `create-service-secret` (serviceId `freescout-help-desk-freescout`).
5. Create the FreeScout instance with `create-service-instance` using `serviceId: "freescout-help-desk-freescout"`:

```json
{
  "name": "guide",
  "DbUrl": "{{secrets.dburl}}",
  "AdminEmail": "admin@example.com",
  "AdminPassword": "{{secrets.adminpassword}}"
}
```

Wait with `wait-for-service-ready`, then open the instance URL from `describe-service-instance` and log in with the admin email and password.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Letters, digits and underscore only, at most 20 characters. |
| DbUrl | Yes | string, sensitive | Database URL in the format `mysql://<user>:<password>@<host>:<port>/<database>`. FreeScout supports MySQL, MariaDB and PostgreSQL databases. |
| AdminEmail | Yes | string | Email address of the administrator account created during installation. The admin has full access to mailboxes, users and settings. |
| AdminPassword | Yes | string, sensitive | Password of the administrator account, used to log in to the FreeScout admin interface. |

DbUrl and AdminPassword are sensitive: store them as service secrets and reference them as `{{secrets.NAME}}`, which only works as the entire field value.

## Using the instance
After logging in with the admin email and password you can create and configure the mailboxes your help desk uses.

## Limitations
* Storage is limited to 10 GiB per instance.

## Resources
* [FreeScout on GitHub](https://github.com/freescout-help-desk/freescout)
* [MariaDB](https://docs.osaas.io/osaas.wiki/Service%3A-MariaDB.html)
* [Working with Secrets](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html)
