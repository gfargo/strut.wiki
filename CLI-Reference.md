# CLI Reference

Complete reference for every strut command, flag, and subcommand. Each command supports `--help` for inline usage (e.g. `strut my-stack backup --help`).

```
strut <stack> <command> [--env <env>] [options]
```

## Global Flags

| Flag | Description |
|------|-------------|
| `--env <name>` | Environment name (reads `.<name>.env`) |
| `--services <profile>` | Service profile: `messaging`, `ui`, `full` |
| `--json` | JSON output (where supported) |
| `--dry-run` | Preview destructive operations without executing |

## Top-Level Commands

These don't require a stack name:

| Command | Description |
|---------|-------------|
| `strut init [--registry <type>] [--org <name>]` | Initialize a new project with `strut.conf` |
| `strut list` | List all available stacks |
| `strut scaffold <name>` | Create a new stack from templates |
| `strut upgrade` | Upgrade strut to latest version |
| `strut --version` | Show installed version |
| `strut skills [list\|install] [--format <fmt>]` | AI agent context management |
| `strut audit <host> [user] [key] [port]` | Audit a VPS |
| `strut audit:list` | List past audits |
| `strut audit:generate <name> --from <dir>` | Generate stack from audit |
| `strut migrate <host> [user] [port] [key] [--yes]` | Run migration wizard |
| `strut migrate:status` | Show migration status |
| `strut monitoring <subcommand>` | Monitoring stack management |
| `strut doctor [--check-vps] [--json] [--fix]` | Diagnostic environment check |

## Per-Stack Commands

All require: `strut <stack> <command> [--env <name>]`

### Deployment

| Command | Description |
|---------|-------------|
| `release [--services <profile>]` | Full VPS release: update repo → migrate → deploy → verify |
| `deploy [--services <profile>] [--pull-only] [--skip-validation]` | Deploy stack containers |
| `stop [--volumes] [--timeout N]` | Stop running containers |
| `update` | Pull latest strut code on VPS (no container restart) |

### Monitoring & Status

| Command | Description |
|---------|-------------|
| `health [--json]` | Run health checks against `services.conf` |
| `logs [service] [--follow] [--since <dur>]` | View service logs |
| `logs:download [service] [--since <dur>]` | Download logs to local |
| `logs:rotate` | Rotate log files |
| `status` | Show container status |

### Database Operations

| Command | Description |
|---------|-------------|
| `backup [postgres\|neo4j\|mysql\|sqlite\|all]` | Create backups |
| `restore <file>` | Restore from backup file |
| `db:pull [type] [--download-only] [--file <name>]` | Pull backup from VPS, restore locally |
| `db:push [type] [--upload-only] [--file <name>]` | Push local backup to VPS, restore remotely |
| `db:schema [apply\|verify\|all]` | Apply or verify Postgres schema SQL |
| `migrate [neo4j\|postgres] [--status\|--up\|--down N]` | Run database migrations |

### Configuration Management

| Command | Description |
|---------|-------------|
| `validate` | Validate all config files against expected schemas |
| `drift [detect\|report\|fix\|auto-fix\|history]` | Configuration drift detection |
| `keys <subcommand>` | Key management (SSH, API, env, db, GitHub) |
| `volumes [status\|init\|config]` | Volume management |
| `domain <domain> <email> [--skip-ssl]` | Configure domain and SSL |
| `rollback [--list] [--dry-run]` | Roll back to previous deploy snapshot |

### VPS Access

| Command | Description |
|---------|-------------|
| `shell` | SSH to VPS (interactive) |
| `exec <command>` | Execute single command on VPS |

### Debugging

| Command | Description |
|---------|-------------|
| `debug exec <service> <command>` | Execute command in container |
| `debug shell <service>` | Open interactive shell in container |
| `debug port-forward <service> <local>:<remote>` | Forward port from container |
| `debug copy <service> <source> <dest>` | Copy files to/from container |
| `debug snapshot <service>` | Create container snapshot |
| `debug inspect-env <service>` | Show environment variables |
| `debug stats <service>` | Show real-time resource usage |

### Local Development

| Command | Description |
|---------|-------------|
| `local start [--services <profile>]` | Start stack locally |
| `local stop` | Stop local stack |
| `local reset` | Reset local environment |
| `local sync-env --from <env>` | Sync env vars from production |
| `local sync-db --from <env> [target] [--anonymize]` | Sync database from production |
| `local logs [--follow]` | Tail local logs |
| `local test` | Run local smoke tests |

## Monitoring Commands

```bash
strut monitoring deploy                              # Deploy monitoring stack
strut monitoring add-target <stack> [env]             # Add stack to monitoring
strut monitoring remove-target <stack>                # Remove from monitoring
strut monitoring alert-channel add <type> [options]   # Configure alerts
strut monitoring alert-channel test [type]            # Test alert delivery
strut monitoring status [--json]                      # Show monitoring status
```

## Service Profiles

| Profile | Description |
|---------|-------------|
| _(none)_ | Core services (default compose file) |
| `gdrive` | Core + Google Drive ingestion |
| `messaging` | Core + messaging service |
| `ui` | Core + UI service |
| `full` | All services |

## Examples

```bash
# Full production release (recommended)
strut my-app release --env prod

# Preview before deploying
strut my-app release --env prod --dry-run

# Deploy with all services
strut my-app deploy --env prod --services full

# Health check with JSON output
strut my-app health --env prod --json

# Follow logs for a specific service
strut my-app logs api --follow --env prod

# Backup all databases
strut my-app backup all --env prod

# Pull production database locally
strut my-app db:pull --env prod

# Check for config drift
strut my-app drift detect --env prod

# Rotate database passwords
strut my-app keys db:rotate postgres --env prod

# Configure domain with SSL
strut my-app domain api.example.com admin@example.com --env prod

# List all stacks
strut list

# Create a new stack
strut scaffold my-new-app
```
