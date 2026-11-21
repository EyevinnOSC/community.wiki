# MariaDB Backup to S3

[MariaDB Backup to S3](https://app.osaas.io/dashboard/service/birme-mariadb-backup-s3) (serviceId `birme-mariadb-backup-s3`) exports a MariaDB database and uploads the backup to an S3-compatible object storage bucket. In Eyevinn Open Source Cloud (OSC) it is a **job**: it runs once and exits, so the instance shows as stopped after a successful backup. License: MIT. Source: [birme/mariadb-backup-s3](https://github.com/birme/mariadb-backup-s3).

## What it can do
* Take a point-in-time snapshot of a MariaDB (or MySQL-compatible) database and write it to an S3 bucket (AWS S3, MinIO and others).
* Back up databases running in OSC (see [MariaDB](https://docs.osaas.io/osaas.wiki/Service%3A-MariaDB.html)) or on external servers.

For backups of other databases (PostgreSQL, Redis/Valkey, ClickHouse, CouchDB) or for restores, see [Database Backuper](#database-backuper-options) below.

## Creating an instance
You need a running MariaDB (OSC `linuxserver-docker-mariadb` or external) and an S3-compatible bucket with write access. Store sensitive values as service secrets with `create-service-secret` (`serviceId: "birme-mariadb-backup-s3"`):
* `mariadburl`: the full MariaDB connection URL, for example `mysql://root:password@203.0.113.10:10504/mydb`
* `awsaccesskeyid` and `awssecretaccesskey` when the bucket uses access-key authentication

Then call `create-service-instance` with `serviceId: "birme-mariadb-backup-s3"`:

```json
{
  "name": "mydbbackup",
  "MariaDbUrl": "{{secrets.mariadburl}}",
  "cmdLineArgs": "--all-databases s3://my-bucket/backups/",
  "awsAccessKeyId": "{{secrets.awsaccesskeyid}}",
  "awsSecretAccessKey": "{{secrets.awssecretaccesskey}}",
  "awsRegion": "eu-west-1"
}
```

Follow the run with `get-instance-status` and `get-logs-for-instance`. The same job with the OSC CLI:

```bash
npx -y @osaas/cli create birme-mariadb-backup-s3 mydb-backup \
  -o MariaDbUrl="{{secrets.mariadburl}}" \
  -o cmdLineArgs="--all-databases s3://my-bucket/backups/" \
  -o awsAccessKeyId="{{secrets.awsaccesskeyid}}" \
  -o awsSecretAccessKey="{{secrets.awssecretaccesskey}}" \
  -o awsRegion="eu-west-1"
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the job. Alphanumeric/word characters only (`^\w+$`), at most 20 characters. Use a distinct name per backup run. |
| MariaDbUrl | Yes | string, sensitive | Database connection URL, for example `mariadb://root:<rootpwd>@<ip>:<port>/<database>` (the page example uses `mysql://...`). Corresponds to `DB_URL` when run as a container. |
| cmdLineArgs | Yes | string | Arguments for the backup command; must include the S3 destination, for example `s3://<bucket>/` or `--all-databases s3://my-bucket/backups/`. |
| awsAccessKeyId | No | string, sensitive | S3 access key ID. Corresponds to `AWS_ACCESS_KEY_ID`. |
| awsSecretAccessKey | No | string, sensitive | S3 secret access key. Corresponds to `AWS_SECRET_ACCESS_KEY`. |
| awsSessionToken | No | string, sensitive | Session token for temporary credentials (for example IAM role based access). |
| awsRegion | No | string | Region of the bucket, for example `eu-north-1`. Corresponds to `AWS_REGION`. |

A `{{secrets.NAME}}` reference must be the whole field value.

## MariaDB options
[MariaDB](https://docs.osaas.io/osaas.wiki/Service%3A-MariaDB.html) (serviceId `linuxserver-docker-mariadb`, long-running instance, GPL-3.0, based on the LinuxServer.io container).

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the database server. Alphanumeric/word characters only, at most 20 characters. |
| RootPassword | Yes | string, sensitive | Administrator (root) password. Minimum 4 characters; non-alphanumeric characters must be properly escaped. Only applied on first run; changing it later has no effect. |
| Database | No | string | Database created during initial setup. First run only. Database, User and Password must all be set together to use any of them. |
| User | No | string | User with superuser access to that database. Do not use `root`. First run only; set together with Database and Password. |
| Password | No | string, sensitive | Password of that user. Minimum 4 characters, escape non-alphanumerics. First run only; set together with Database and User. |

## Database Backuper options
[Database Backuper](https://docs.osaas.io/osaas.wiki/Service%3A-Database-Backuper.html) (serviceId `eyevinn-db-backuper`, job, MIT) backs up and restores PostgreSQL, MariaDB, Redis/Valkey, ClickHouse and CouchDB to S3 with optional AES-256 encryption, then exits. See also the [Database Backups guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Database-Backups.html).

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the job. Alphanumeric/word characters only, at most 20 characters. |
| Operation | Yes | string | `backup` to create a backup or `restore` to restore from one. The tool performs one operation and exits. |
| DatabaseUrl | Yes | string, sensitive | Connection URL; its scheme selects the database type: `postgres://`, `postgresql://`, `mariadb://`, `mysql://`, `valkey://`, `redis://`, `clickhouse://`, `couchdb://`. Format `scheme://[user:password@]host[:port][/database]`, for example `postgres://admin:secret@db.example.com:5432/myapp`. |
| S3Endpoint | No | string | Endpoint URL of the S3-compatible storage, for example `https://minio.example.com`. |
| S3Bucket | No | string | Bucket where backups are stored or read, for example `backups`. |
| S3ObjectKey | No | string | Object key (path in the bucket) of the backup file, for example `mydb/2026-03-12.dump`. |
| S3AccessKey | No | string, sensitive | Access key for the S3-compatible storage. |
| S3SecretKey | No | string, sensitive | Secret key for the S3-compatible storage. |
| EncryptionKey | No | string, sensitive | AES-256-CBC key: backups are encrypted before upload and decrypted on restore. ClickHouse backups use the native S3 backup engine and do not support client-side encryption. |

## Limitations
* The job exits after the backup; a stopped status is expected.
* MariaDB `RootPassword`, `Database`, `User` and `Password` only take effect on first run.

## Resources
* [MariaDB Backup to S3 on GitHub](https://github.com/birme/mariadb-backup-s3)
* [MariaDB service](https://docs.osaas.io/osaas.wiki/Service%3A-MariaDB.html)
* [Database Backuper service](https://docs.osaas.io/osaas.wiki/Service%3A-Database-Backuper.html)
* [OSC Database Backups guide](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Database-Backups.html)
