# Deployment

Deploy and manage Docker stacks on VPS infrastructure. strut supports local deploys, full VPS release pipelines, dry-run previews, service profiles, and one-command rollback.

## Quick Deploy

```bash
strut my-stack release --env prod --dry-run   # Preview
strut my-stack release --env prod             # Full release
```

`release` is the recommended production workflow. It runs on the VPS via SSH and automatically: updates the repo → runs migrations → deploys containers → verifies health.

## Local vs VPS Execution

| Command | Runs Where | What It Does |
|---------|-----------|--------------|
| `deploy` | Local (or VPS if SSH'd in) | Pull images, start containers |
| `release` | VPS via SSH | Full release pipeline |
| `update` | VPS via SSH | Sync strut repo only (no container restart) |
| `stop` | Local or VPS | Stop containers |

## Manual Deploy Steps

If you need more control than `release` provides:

```bash
strut my-stack update --env prod              # Sync strut repo on VPS
strut my-stack deploy --env prod              # Deploy containers
strut my-stack health --env prod --json       # Verify
```

## Service Profiles

```bash
strut my-stack deploy --env prod                          # core (default)
strut my-stack deploy --env prod --services messaging     # + messaging
strut my-stack deploy --env prod --services full          # everything
```

Profiles map to Docker Compose profiles defined in your `docker-compose.yml`.

## Stopping Containers

```bash
strut my-stack stop --env prod                # Stop containers
strut my-stack stop --env prod --volumes      # Stop + remove volumes
strut my-stack stop --env prod --dry-run      # Preview what would stop
```

## Dry Run

All destructive operations support `--dry-run`:

```bash
strut my-stack release --env prod --dry-run
strut my-stack deploy --env prod --dry-run
strut my-stack stop --env prod --dry-run
strut my-stack backup postgres --env prod --dry-run
strut my-stack rollback --env prod --dry-run
strut my-stack domain example.com admin@example.com --env prod --dry-run
```

This shows the execution plan without making any changes.

## First-Time VPS Setup

1. Install strut on VPS (via migration wizard or manual clone)
2. Create env file from template:
   ```bash
   cp stacks/my-stack/.env.template .prod.env
   nano .prod.env   # Fill in VPS_HOST, GH_PAT, DB passwords, etc.
   ```
3. Configure `strut.conf` with registry type and org
4. Deploy:
   ```bash
   strut my-stack release --env prod
   ```

## Post-Deploy Verification

```bash
strut my-stack health --env prod --json       # Health checks
strut my-stack status --env prod              # Container status
strut my-stack logs my-service --tail 50 --env prod  # Recent logs
```

## Pre-Deploy Validation

Deploy automatically validates config before pulling images. If validation fails, the deploy aborts before making any changes.

```bash
# [2/7] Pre-deploy validation...
# ✓ strut.conf: valid
# ✓ services.conf: valid (3 services, 2 databases)
# ✓ docker-compose.yml: syntax valid
# ✓ Pre-deploy validation passed
```

Checks run automatically:
1. `strut validate` — config schema validation
2. `docker compose config` — compose file syntax
3. Custom hooks from `stacks/<stack>/hooks/pre-deploy.sh`

Skip for emergencies:

```bash
strut my-stack deploy --env prod --skip-validation
```

Configure in `strut.conf`:

```bash
PRE_DEPLOY_VALIDATE=true    # Run config validation (default: true)
PRE_DEPLOY_HOOKS=true       # Run custom hooks (default: true)
```

## Rollback

If a deploy goes wrong, roll back to the previous container images:

```bash
strut my-stack rollback --env prod              # Restore previous deploy
strut my-stack rollback --env prod --list       # List available snapshots
strut my-stack rollback --env prod --dry-run    # Preview rollback
```

Snapshots are saved automatically before each deploy. See [[Deploy Rollback]] for details.

## Migrations

Run database migrations as part of deployment:

```bash
strut my-stack migrate postgres --status --env prod   # Check pending
strut my-stack migrate postgres --up --env prod       # Apply
strut my-stack migrate neo4j --down 1 --env prod      # Rollback one
```

## Best Practices

1. Always `--dry-run` first for destructive commands
2. Backup before major changes: `strut my-stack backup all --env prod`
3. Use `release` for VPS deployments (runs remotely), not `deploy` (runs locally)
4. Keep `services.conf` up to date — it drives health checks
5. Use `required_vars` to catch missing env vars before deploy
