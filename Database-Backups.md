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
```

### Schedule Management

```bash
strut my-stack backup schedule install-defaults --env prod
strut my-stack backup schedule list --env prod
strut my-stack backup cleanup --env prod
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
