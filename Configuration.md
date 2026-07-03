# Configuration

strut uses a layered configuration system: project-level settings in `strut.conf`, per-stack settings in stack directories, and per-environment secrets in dotenv files.

## strut.conf

Project-level settings at the root of your project:

```bash
# Container registry: ghcr | dockerhub | ecr | none
REGISTRY_TYPE=ghcr

# Default GitHub/registry organization
DEFAULT_ORG=my-org

# Default git branch for VPS repo sync
DEFAULT_BRANCH=main

# Reverse proxy: nginx | caddy
REVERSE_PROXY=nginx

# Number of deploy rollback snapshots to keep
ROLLBACK_RETENTION=5

# Run config validation before every deploy (default: true)
PRE_DEPLOY_VALIDATE=true

# Run custom hooks from stacks/<stack>/hooks/pre-deploy.sh (default: true)
PRE_DEPLOY_HOOKS=true

# Deploy mode: standard (in-place) or blue-green (zero-downtime swap, since v0.20.0)
DEPLOY_MODE=standard

# Blue-green: seconds to wait for new color's health checks (default: 30)
BLUE_GREEN_HEALTH_TIMEOUT=30

# Blue-green: seconds to drain old color before stopping (default: 60)
BLUE_GREEN_DRAIN=60

# Blue-green: optional hook file defining bluegreen_proxy_swap()
# BLUE_GREEN_PROXY_HOOK=/path/to/hooks/bluegreen_proxy_swap.sh

# Banner text in deploy/release output
BANNER_TEXT=my-project

# Re-apply sql/init/*.sql on every deploy (default: false, since v0.29.0)
RUN_DB_SCHEMA_ON_DEPLOY=false
```

Created by `strut init` and read by `lib/config.sh` on every invocation.

### Topology Sections (since v0.22.0)

`strut.conf` supports optional INI-style sections for multi-host topology:

```ini
[hosts]
compass = gfargo@compass.local:22 ~/.ssh/id_rsa
mac = griffen@mac.local:22 ~/.ssh/id_rsa
pi-ops = pi@pi-ops.local:2222 ~/.ssh/pi_key

[stacks]
plane = compass
hub = compass
immich = mac
monitoring = pi-ops
```

When a stack has a topology mapping, `VPS_HOST`/`VPS_USER`/`VPS_PORT`/`VPS_SSH_KEY` are automatically populated from the topology. Env file values always take precedence. See [[Multi-Host Topology]] for details.

## Environment Files

The `--env` flag maps to dotenv files at the project root:

| Flag | File | Use |
|------|------|-----|
| `--env prod` | `.prod.env` | Production secrets |
| `--env staging` | `.staging.env` | Staging secrets |
| `--env local` | `.local.env` | Local development |
| _(none)_ | `.env` | Default fallback |

### Required Variables

Every env file should include:

| Variable | Purpose |
|----------|---------|
| `VPS_HOST` | SSH target IP or hostname |
| `VPS_USER` | SSH user (default: `ubuntu`) |
| `VPS_DEPLOY_DIR` | Path to strut installation on VPS |
| `GH_PAT` | GitHub Personal Access Token for private images |
| `COMPOSE_PROJECT_NAME` | Docker Compose project name |

### Optional Variables

| Variable | Purpose |
|----------|---------|
| `VPS_SUDO` | Set to `true` if Docker requires sudo on VPS |
| `SSH_KEY` | Path to SSH private key |
| `SSH_PORT` | Custom SSH port (default: 22) |

## Per-Stack Configuration

Each stack under `stacks/<name>/` can have these config files:

### services.conf

Drives dynamic health checking, build mode, and service discovery:

```bash
# Build mode (since v0.22.0): registry | local | none
# BUILD_MODE=registry        # Pull from registry (default)
# BUILD_MODE=local           # Build on target (docker compose build)
# BUILD_MODE=none            # Skip both (images already exist)

# Build options (when BUILD_MODE=local):
# BUILD_ARGS=--no-cache      # Extra args for docker compose build
# BUILD_PULL=false           # Pull base images before build
# BUILD_PARALLEL=true        # Parallel builds (default: true)

# Application services — <NAME>_PORT triggers HTTP health check
API_PORT=8000
API_HEALTH_PATH=/health

WORKER_PORT=8001

# Database flags — triggers database-specific probes
DB_POSTGRES=true
DB_REDIS=true
DB_NEO4J=true
```

### required_vars

Plain text list of env var names that must be set before deploy:

```
DATABASE_URL
REDIS_URL
API_SECRET_KEY
GH_PAT
```

Validated by `validate_env_file` before deployment. Optional — if the file doesn't exist, validation is skipped.

### volume.conf

Volume paths and ownership. Sourced as a shell file: the engine discovers
variables ending in `_PATH` / `_DATA_PATH` (plus the optional `DATA_VOLUME_*`
device mount) and reads ownership from a `VOLUME_OWNERS` mapping:

```bash
# Optional shared data device/mount
DATA_VOLUME_MOUNT=/mnt/data

# Per-volume host paths (any *_PATH / *_DATA_PATH variable is discovered)
POSTGRES_DATA_PATH=/mnt/data/postgres
UPLOADS_PATH=/mnt/data/uploads

# Ownership: "VAR_NAME=uid:gid ..." (space-separated)
VOLUME_OWNERS="POSTGRES_DATA_PATH=999:999 UPLOADS_PATH=1000:1000"
```

### repos.conf

GitHub repositories associated with this stack (used by key management):

```
my-org/my-service
my-org/my-agent
my-org/my-ops
```

### backup.conf

Backup schedule and retention settings:

```bash
BACKUP_POSTGRES=true
BACKUP_SCHEDULE_POSTGRES="0 2 * * *"   # 02:00 UTC daily
BACKUP_RETAIN_DAYS=30
BACKUP_RETAIN_COUNT=10

BACKUP_NEO4J=true
BACKUP_SCHEDULE_NEO4J="0 3 * * *"

# SQLite (for stacks using Docker volumes)
BACKUP_SQLITE=true
BACKUP_SQLITE_USE_DOCKER=true
```

### .drift-ignore

Files that legitimately differ at runtime (excluded from drift detection):

```
*.log
*.pid
.env
.env.local
docker-compose.override.yml
nginx/conf.d/ssl.conf
tmp/*
cache/*
```

### anonymize.conf

PII anonymization rules for `sync-db --anonymize`. See [[Data Anonymization]] for details.

```
users.email=fake_email
users.name=fake_name
users.phone=null
payments.card_number=mask
```

## Additional Config Keys (since v0.29.0)

| Key | Default | Description |
|-----|---------|-------------|
| `RUN_DB_SCHEMA_ON_DEPLOY` | `false` | Re-apply `sql/init/*.sql` on every deploy (idempotent schema application) |

### Environment Variables

| Variable | Description |
|----------|-------------|
| `STRUT_PROJECT` | Override project root detection (bypass `find_project_root()` walk) |
| `STRUT_NO_UPDATE_CHECK=1` | Suppress the periodic update-check nag |

## Config Loading Order

1. `strut` entrypoint resolves `STRUT_HOME`
2. `find_project_root()` walks up from `$PWD` to find `strut.conf`
3. `load_strut_config()` reads `strut.conf` and applies defaults
4. Per-command: `resolve_env_file()` locates the env file based on `--env` flag
5. Per-command: stack-specific configs (`services.conf`, etc.) are read as needed
