# Deploy Rollback

strut automatically saves a snapshot of your container images before each deploy. If something goes wrong, you can roll back to the previous state with a single command.

## Quick Reference

```bash
strut my-stack rollback --env prod              # Restore previous deploy
strut my-stack rollback --env prod --list       # List available rollback points
strut my-stack rollback --env prod --dry-run    # Preview what would be restored
```

## How It Works

1. Before each `deploy`, strut captures the current image digest for every running service
2. The snapshot is saved as JSON in `stacks/<stack>/.rollback/`
3. On `rollback`, strut pulls those exact image versions and redeploys
4. Old snapshots are automatically pruned (default: keep last 5)

## Snapshot Format

```json
{
  "timestamp": "2025-01-15T14:30:00Z",
  "stack": "my-stack",
  "env": "prod",
  "service_count": 3,
  "services": {
    "app": { "image": "ghcr.io/org/app:sha-abc123" },
    "worker": { "image": "ghcr.io/org/worker:sha-def456" },
    "nginx": { "image": "nginx:1.25" }
  }
}
```

## Listing Rollback Points

```bash
strut my-stack rollback --env prod --list
# Available rollback points for my-stack:
#   20250115-143000  (3 services, env: prod, 2h ago)
#   20250114-100000  (3 services, env: prod, 1d ago)
```

## Performing a Rollback

```bash
strut my-stack rollback --env prod
# Rolling back to snapshot: 20250115-143000
#   Pulling app → ghcr.io/org/app:sha-abc123
#   Pulling worker → ghcr.io/org/worker:sha-def456
#   Pulling nginx → nginx:1.25
# Stopping current containers...
# Starting services with restored images...
# ✓ Rollback complete
```

## Dry Run

Preview what would be restored without making changes:

```bash
strut my-stack rollback --env prod --dry-run
```

## Configuration

Set `ROLLBACK_RETENTION` in `strut.conf` to control how many snapshots to keep:

```bash
# strut.conf
ROLLBACK_RETENTION=10   # Keep last 10 snapshots (default: 5)
```

## Typical Workflow

```bash
# Deploy new version
strut my-stack release --env prod

# Something is broken — check logs
strut my-stack logs api --env prod --follow

# Roll back immediately
strut my-stack rollback --env prod

# Investigate the issue, fix, and redeploy
strut my-stack release --env prod
```

## Related

- [[Deployment]] — deploy and release commands
- [[Configuration]] — strut.conf settings
