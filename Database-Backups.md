# Database Backups

Backup and restore procedures for Postgres, Neo4j, MySQL, and SQLite databases managed by strut.

## Quick Reference

```bash
# Create backups
strut my-stack backup postgres --env prod
strut my-stack backup neo4j --env prod
strut my-stack backup mysql --env prod
strut my-stack backup sqlite --env prod
strut my-stack backup all --env prod

# Pull production data to local
strut my-stack db:pull --env prod
strut my-stack db:pull postgres --env prod
strut my-stack db:pull --env prod --download-only

# Push local data to production (⚠️ overwrites remote)
strut my-stack db:push postgres --env prod --file backups/postgres-20260303.sql
strut my-stack db:push postgres --env prod --file backups/postgres.sql --dry-run

# Rehearse a restore without touching the live database (since v0.31.0)
strut my-stack restore backups/postgres-20260701.sql --env prod --dry-run
```

## Backup Verification

```bash
# Verify a specific backup
strut my-stack backup verify backups/postgres-20260315.sql --env prod

# Verify all backups
strut my-stack backup verify-all --env prod

# View health scores (0-100)
strut my-stack backup health --env prod
```

## Restore Rehearsal (since v0.31.0)

`restore --dry-run` doesn't just print a plan — for Postgres it actually rehearses the restore:

1. Creates a scratch database (`_strut_rehearsal_<pid>_<timestamp>`)
2. Restores the dump into the scratch database (transparently handles `.gz`)
3. Compares table row counts, scratch vs live, and prints a diff table
4. Drops the scratch database

```bash
strut my-stack restore backups/postgres-20260701.sql --env prod --dry-run
```

```
  TABLE                        LIVE   SCRATCH STATUS
  ─────                        ────   ─────── ──────
  users                        1000   1000    =
  posts                         500    500    =
  comments                     2000   2000    =

✓ Rehearsal complete — dump restores cleanly, row counts match live
```

The live database is never touched — only the scratch database is created and dropped. This is the fastest way to answer "does this backup actually restore?" without a maintenance window. Row-count mismatches are expected (and just a warning, not a failure) if data has genuinely changed since the backup was taken — the point is confirming the dump *applies cleanly*, not that it's byte-identical to current state.

Other engines (MySQL, Neo4j, SQLite) don't have rehearsal support yet — `--dry-run` on those prints a note and exits without restoring anything.

## Scheduling & Retention

### backup.conf

Each stack has a `backup.conf` controlling schedules and retention:

```bash
BACKUP_POSTGRES=true
BACKUP_SCHEDULE_POSTGRES="0 2 * * *"   # 02:00 UTC daily
BACKUP_RETAIN_DAYS=30
BACKUP_RETAIN_COUNT=10

BACKUP_NEO4J=true
BACKUP_SCHEDULE_NEO4J="0 3 * * *"

BACKUP_SQLITE=true
BACKUP_SQLITE_USE_DOCKER=true          # SQLite inside Docker volume

# Offsite sync (since v0.16.0)
BACKUP_OFFSITE=s3                      # s3 | r2 | b2 | none (default)
BACKUP_OFFSITE_BUCKET=my-backups
BACKUP_OFFSITE_PREFIX=my-stack         # default: stack name
BACKUP_OFFSITE_RETENTION_DAYS=90
```

## Offsite Backup Sync (since v0.16.0)

After each successful local backup, strut can push the artefact to S3, Cloudflare R2, or Backblaze B2. Sync failures are **non-fatal** — they `warn` and the local backup still succeeds.

### Commands

```bash
strut my-stack backup offsite status --env prod          # Show provider config + enabled?
strut my-stack backup offsite sync --env prod            # Backfill: upload every local file
strut my-stack backup offsite list --env prod            # List remote objects (provider-native)
strut my-stack backup offsite restore <filename> --env prod   # Pull one file down
```

The remote key layout is `<prefix>/<basename>` — no directory nesting inside the bucket.

### Provider Setup

**S3** — AWS CLI, credentials via `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, IAM role, or `~/.aws/`:

```bash
# backup.conf
BACKUP_OFFSITE=s3
BACKUP_OFFSITE_BUCKET=my-backups
```

**R2** — Cloudflare R2 uses the AWS CLI against an R2 endpoint. Set `R2_ACCOUNT_ID` so strut injects `--endpoint-url=https://<acct>.r2.cloudflarestorage.com`. Credentials still come from the standard AWS env vars (R2 tokens map to them):

```bash
# backup.conf
BACKUP_OFFSITE=r2
BACKUP_OFFSITE_BUCKET=my-bucket

# Env (or .prod.env / shell)
export R2_ACCOUNT_ID=abc123...
export AWS_ACCESS_KEY_ID=<r2-access-key>
export AWS_SECRET_ACCESS_KEY=<r2-secret-key>
```

**B2** — Backblaze B2 CLI with app keys:

```bash
# backup.conf
BACKUP_OFFSITE=b2
BACKUP_OFFSITE_BUCKET=my-bucket

# Env
export B2_APPLICATION_KEY_ID=<key-id>
export B2_APPLICATION_KEY=<app-key>
```

If the required CLI (`aws` or `b2`) isn't on PATH, strut warns once and treats offsite as disabled rather than failing the backup.

### Schedule Management

```bash
strut my-stack backup schedule install-defaults --env prod
strut my-stack backup schedule list --env prod
strut my-stack backup retention enforce --env prod
```

## Common Workflows

### Refresh Local Dev Environment

```bash
strut my-stack db:pull --env prod
```

Pulls the latest backup from VPS and restores it locally.

### Test Migration Locally Before Production

```bash
strut my-stack db:pull --env prod
strut my-stack migrate postgres --up --env local
# Test locally, then apply to prod:
strut my-stack migrate postgres --up --env prod
```

### Recover from Bad Migration

```bash
strut my-stack restore backups/postgres-20260303.sql --env prod
strut my-stack health --env prod
```

## Supported Databases

| Database | Backup Method | Container Requirement |
|----------|--------------|----------------------|
| Postgres | `pg_dump` | Postgres container running |
| Neo4j | `neo4j-admin dump` | Neo4j container running |
| MySQL | `mysqldump` | MySQL container running |
| SQLite | File copy | Volume accessible (or `BACKUP_SQLITE_USE_DOCKER=true`) |

## Troubleshooting

### Backup Fails

```bash
# Check disk space
strut my-stack exec "df -h /" --env prod

# Check database is running
strut my-stack exec "docker compose --project-name prod exec postgres pg_isready" --env prod

# Check logs
strut my-stack logs postgres --tail 50 --env prod
```

### Pull/Push Fails

```bash
# Verify SSH access
strut my-stack shell --env prod

# Check VPS_HOST is set
grep VPS_HOST .prod.env
```

## Related Pages

- [[Configuration]] — `backup.conf` settings
- [[Monitoring]] — Backup health monitoring dashboards
- [[Deployment]] — Backup before deploying
