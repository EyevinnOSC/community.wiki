# Getting Started

[Database Backuper](https://app.osaas.io/dashboard/service/eyevinn-db-backuper) is a job service in Open Source Cloud that creates and restores backups for database instances. Each run performs a single operation — backup or restore — and then exits. Backups are stored in (and restored from) an S3-compatible object store such as [MinIO](Service:-MinIO).

## Supported databases

| Database | OSC service ID | URL scheme |
|---|---|---|
| PostgreSQL | `birme-osc-postgresql` | `postgres://` |
| MariaDB / MySQL | `linuxserver-docker-mariadb` | `mariadb://` |
| Valkey / Redis | `valkey-io-valkey` | `valkey://` |
| ClickHouse | `clickhouse-clickhouse` | `clickhouse://` |
| CouchDB | `apache-couchdb` | `couchdb://` |

> **MinIO is not supported as a backup source.** MinIO is object storage, not a structured database, and does not use a connection-string dump model. It requires a separate backup strategy (such as `mc mirror` or native MinIO replication). MinIO backup support is on the OSC roadmap. MinIO *is* used as the backup *destination* — see the S3 fields below.

Note: the `schedule-backup` MCP tool and the My Backups UI only list instances whose service ID is in the supported set above. Attempting to schedule a backup for a MinIO instance returns an error.

## Prerequisites

- An OSC account. [Sign up here](https://app.osaas.io/).
- A running database instance (e.g. a [PostgreSQL](Service:-PostgreSQL) or [MariaDB](Service:-MariaDB) instance on OSC).
- An S3-compatible storage bucket (e.g. a [MinIO](Service:-MinIO) instance on OSC) where backups will be kept.

## Create a backup

Navigate to [Database Backuper](https://app.osaas.io/dashboard/service/eyevinn-db-backuper) → **Create db-backuper** and fill in:

| Field | Required | Description |
|---|---|---|
| **name** | Yes | A unique name for this job run. |
| **Operation** | Yes | `backup` to create a backup, or `restore` to restore from an existing backup. |
| **DatabaseUrl** | Yes | Connection URL for your database. The URL scheme selects the database type — see formats below. |
| **S3Endpoint** | No | S3-compatible endpoint URL (e.g. your MinIO instance URL). |
| **S3Bucket** | No | Name of the S3 bucket where the backup is stored. |
| **S3ObjectKey** | No | Path within the bucket (e.g. `mydb/2026-04-25.dump`). |
| **S3AccessKey** | No | S3 access key. Use a service secret reference. |
| **S3SecretKey** | No | S3 secret key. Use a service secret reference. |
| **EncryptionKey** | No | Optional AES-256-CBC key to encrypt backups at rest. Not supported for ClickHouse backups. |

### Database URL formats

| Database | URL format |
|---|---|
| PostgreSQL | `postgres://user:password@host:5432/dbname` |
| MariaDB / MySQL | `mariadb://user:password@host:3306/dbname` |
| Valkey / Redis | `valkey://password@host:6379` |
| ClickHouse | `clickhouse://user:password@host:9000/dbname` |
| CouchDB | `couchdb://admin:password@host:5984` |

Store the full connection URL as a service secret and reference it as `{{secrets.dburl}}` to avoid exposing credentials.

## Example: Backing up a PostgreSQL instance on OSC

1. Create a [MinIO](Service:-MinIO) instance to store the backup.
2. Note the MinIO internal URL, access key (`RootUser`), and secret key (`RootPassword`).
3. Create a service secret called `dburl` containing your PostgreSQL connection URL, and a secret `miniocreds` with your MinIO secret key.
4. Create a Database Backuper job:

```bash
osc create eyevinn-db-backuper pgbackup20260425 \
  -o Operation="backup" \
  -o DatabaseUrl="{{secrets.dburl}}" \
  -o S3Endpoint="https://myminio.minio-minio.auto.prod-se.osaas.io" \
  -o S3Bucket="backups" \
  -o S3ObjectKey="mydb/2026-04-25.dump" \
  -o S3AccessKey="myrootuser" \
  -o S3SecretKey="{{secrets.miniocreds}}"
```

The job runs, uploads the dump to MinIO, and exits. Check the instance status in the dashboard to confirm it completed successfully.

## Example: Restoring a backup

Run a new Database Backuper job with `Operation=restore` pointing to the same S3 object key:

```bash
osc create eyevinn-db-backuper pgrestore20260425 \
  -o Operation="restore" \
  -o DatabaseUrl="{{secrets.dburl}}" \
  -o S3Endpoint="https://myminio.minio-minio.auto.prod-se.osaas.io" \
  -o S3Bucket="backups" \
  -o S3ObjectKey="mydb/2026-04-25.dump" \
  -o S3AccessKey="myrootuser" \
  -o S3SecretKey="{{secrets.miniocreds}}"
```

## Troubleshooting failed backups

When a Database Backuper job fails, the platform now surfaces the Kubernetes failure condition message directly in the backup record. You can retrieve this via the backup list API or the [My Backups](https://app.osaas.io/dashboard/my-backups) dashboard.

The `error` field in the backup record contains the raw failure message from the K8s job (truncated to 1000 characters). Common causes include:

- **Database connection refused** — the database instance URL is wrong or the instance is stopped
- **S3 credentials rejected** — mismatched access key or secret key
- **Bucket not found** — the S3 bucket does not exist or the access key lacks `PutObject` permission
- **Out of disk space** — the ephemeral job volume ran out of space during the dump

The error message is redacted to remove any embedded credentials before being stored.

## Backup scheduling via My Agent Tasks

Database Backuper is a one-shot job, not a long-running service. To run backups on a schedule, create a [My Agent Task](Feature:-My-Agent-Tasks) with a prompt that calls the OSC CLI or MCP tool to launch a new Database Backuper instance at the desired interval.

## Using the OSC Database Backups UI

For databases managed through OSC, a higher-level backup UI is available at [My Backups](https://app.osaas.io/dashboard/my-backups) that wraps Database Backuper automatically. See [Database Backups](User-Guide:-Database-Backups) for details.

## Resources

- [Database Backuper on OSC](https://app.osaas.io/dashboard/service/eyevinn-db-backuper)
- [GitHub repository](https://github.com/Eyevinn/db-backuper)
- [Database Backups user guide](User-Guide:-Database-Backups) — higher-level backup workflow
- [MinIO](Service:-MinIO) — S3-compatible object storage for backup files
- [PostgreSQL](Service:-PostgreSQL) — managed PostgreSQL instances on OSC
