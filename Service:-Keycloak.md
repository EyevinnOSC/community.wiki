# Keycloak

[Keycloak](https://app.osaas.io/dashboard/service/keycloak-keycloak) (serviceId `keycloak-keycloak`, license Apache-2.0) is an open source identity and access management solution: single sign-on (SSO), OAuth2/OIDC, SAML 2.0, user federation, social login and a central admin console. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance.

## What it can do
* Provide SSO and OIDC/OAuth2 authentication for your applications without writing authentication code.
* Isolate environments with realms; register clients (applications) that delegate authentication to Keycloak.
* Manage users, roles and groups.
* Federate identity providers (Google, GitHub, SAML, LDAP and others) through the admin console.

## Creating an instance
Create a database first and confirm it is running. Use PostgreSQL (`birme-osc-postgresql`); MySQL and MariaDB URLs are also accepted by the `DatabaseUrl` option. Database URL form for the OSC PostgreSQL instance: `postgres://postgres:<password>@<IP>:<PORT>/postgres` (read address and port with `describe-service-instance`).

Store the database URL and the admin password as service secrets with `create-service-secret` (serviceId `keycloak-keycloak`), for example `dburl` and `adminpassword` (use a strong password). Then call `create-service-instance` with `serviceId: "keycloak-keycloak"`:

```json
{
  "name": "mykeycloak",
  "DatabaseUrl": "{{secrets.dburl}}",
  "AdminUser": "admin",
  "AdminPassword": "{{secrets.adminpassword}}"
}
```

Wait with `wait-for-service-ready` or `get-instance-status`, then open the instance URL at `/admin` and log in with `AdminUser` and `AdminPassword`.

Equivalent OSC CLI usage:

```bash
osc create birme-osc-postgresql mydb -o PostgresPassword="mypassword"
osc create keycloak-keycloak mykeycloak \
  -o DatabaseUrl="postgres://postgres:mypassword@<IP>:<PORT>/postgres" \
  -o AdminUser="admin" \
  -o AdminPassword="<strong-password>"
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Letters, digits and underscore (`^\w+$`); OSC limits names to 20 characters. |
| DatabaseUrl | Yes | string, sensitive | External database URL in the form `scheme://user:password@host:port/dbname`, scheme `postgres(ql)`, `mysql` or `mariadb`, for example `postgres://keycloak:secret@db.example.com:5432/keycloak`. The port is required; if it is unset or the URL cannot be parsed the OSC image falls back to an embedded H2 store. |
| AdminUser | Yes | string | Username of the initial administrator created at first start (`KEYCLOAK_ADMIN`, mapped to `KC_BOOTSTRAP_ADMIN_USERNAME`). Defaults to `admin` if empty. |
| AdminPassword | Yes | string, sensitive | Password of the initial administrator (`KEYCLOAK_ADMIN_PASSWORD`, mapped to `KC_BOOTSTRAP_ADMIN_PASSWORD`). Used only when bootstrapping a new instance; choose a strong value. |

Pass `DatabaseUrl` and `AdminPassword` as `{{secrets.NAME}}`, which must be the entire field value.

### PostgreSQL options (`birme-osc-postgresql`)

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Instance name. |
| PostgresPassword | Yes | string, sensitive | Password for the PostgreSQL superuser, for example `{{secrets.postgrespwd}}`. |
| PostgresUser | No | string | Superuser name. Defaults to `postgres`. |
| PostgresDb | No | string | Default database created at start. Defaults to the same name as the user. |
| PostgresInitDbArgs | No | string | Extra arguments passed to `initdb` (for example encoding or locale). |
| PostgresInitDbSql | No | string | SQL run during database initialization. |

## Using the instance

### Admin console
In the admin console you can create realms, register clients, manage users, roles and groups, and configure identity providers.

### Register a client application
1. In the admin console select your realm (or create a new one).
2. Go to Clients and create a client; choose OpenID Connect as the protocol.
3. Set the Client ID to your application name and add your application's callback URL as a valid redirect URI.
4. Save and copy the client secret from the Credentials tab.

Your application then authenticates users via the standard OIDC endpoints:

```
Authorization: https://<instance-url>/realms/<realm>/protocol/openid-connect/auth
Token:         https://<instance-url>/realms/<realm>/protocol/openid-connect/token
Userinfo:      https://<instance-url>/realms/<realm>/protocol/openid-connect/userinfo
```

### Example (Node.js)

```javascript
import Keycloak from 'keycloak-connect';
import session from 'express-session';
import express from 'express';

const app = express();
const memoryStore = new session.MemoryStore();
app.use(session({ secret: 'some secret', store: memoryStore }));

const keycloak = new Keycloak({ store: memoryStore }, {
  realm: 'myrealm',
  'auth-server-url': 'https://<instance-url>',
  'ssl-required': 'external',
  resource: 'my-client',
  'confidential-port': 0,
});

app.use(keycloak.middleware());

app.get('/protected', keycloak.protect(), (req, res) => {
  res.json({ message: 'Authenticated!' });
});

app.listen(3000);
```

## Resources
* [Keycloak Documentation](https://www.keycloak.org/documentation)
* [Keycloak on GitHub](https://github.com/keycloak/keycloak)
* [Keycloak Getting Started Guide](https://www.keycloak.org/getting-started)
