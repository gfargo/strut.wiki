# VPS Audit and Migration

Audit existing VPS Docker setups and migrate them to strut management.

## Quick Reference

```bash
# Audit a VPS
strut audit 192.168.1.100 ubuntu
strut audit my-vps deploy 2222 ~/.ssh/my-key

# Run migration wizard (interactive)
strut migrate 192.168.1.100 ubuntu

# Run migration wizard (automated, phases 1-5)
strut migrate 192.168.1.100 ubuntu --yes

# Resume from a specific phase
strut migrate 192.168.1.100 ubuntu --start-phase 4

# Generate stack from audit
strut audit:generate my-app --from audits/<timestamp>-<host>

# List past audits
strut audit:list
```

## Audit System

### What Gets Audited

- Docker containers, volumes, networks, images
- Nginx configuration (container and system)
- Systemd services (running, enabled, custom)
- Cron jobs (user and system)
- Firewall rules (UFW, iptables)
- SSL certificates (Let's Encrypt, system)
- Database services (Postgres, MySQL, Redis, SQLite, MongoDB)
- Environment variable keys (names only — not values)
- Disk usage and port usage

### Audit Output

```
audits/<timestamp>-<host>/
├── REPORT.md                    # Human-readable full report
├── STACK_SUGGESTIONS.md         # Suggested stack groupings
├── containers.jsonl             # Container data
├── volumes.jsonl / networks.jsonl / images.jsonl
├── containers/                  # Detailed container inspections
├── compose-configs/             # Discovered docker-compose configs
├── nginx/                       # Nginx configs
├── systemd/                     # Systemd service files
├── cron/                        # Cron jobs
├── firewall/                    # UFW + iptables rules
├── ssl/                         # SSL certificate info
├── databases/                   # Database containers + ports
├── secrets/                     # Env file key names
└── keys/                        # Categorized key discovery
    ├── all-env-keys.txt
    ├── database-keys.txt / api-keys.txt / auth-keys.txt
    └── KEYS_MIGRATION.md
```

## Migration Wizard (8 Phases)

### Phase 1: Pre-flight Checks
SSH connectivity, Docker installation, disk space, container count.

### Phase 2: Setup strut on VPS
Clones strut repo to VPS. Supports GitHub auth via PAT, SSH key, or deploy key.

### Phase 3: Audit
Runs full audit — same as `strut audit`.

### Phase 4: Generate Stacks
Shows suggested stacks from audit, prompts for names, scaffolds docker-compose.yml and .env.template per stack.

### Phase 5: Pre-Cutover Backup
Detects databases, creates backups from running containers, generates ROLLBACK.md.

### Phase 6: Test Deployment (Interactive Only)
Options for local or VPS parallel testing. Deploys each stack, runs health checks.

### Phase 7: Cutover (Interactive Only)
Stops old containers, ensures strut stacks are running, runs health checks.

### Phase 8: Cleanup (Interactive Only)
Removes stopped containers, runs `docker system prune`, preserves volumes.

Phases 6-8 are intentionally interactive — they require manual decisions.

## Stack Generation

```bash
strut audit:generate my-app --from audits/<timestamp>-<host>
```

Creates `docker-compose.yml` and `.env.template` from discovered containers. Generated files are starting points — you must customize port mappings, env values, volumes, health checks, and `depends_on`.

### Reusing Existing Docker Volumes

```yaml
volumes:
  postgres-data:
    external: true
    name: twenty_postgres_data  # Existing volume name from audit
```

## Common Workflows

### Onboard a New VPS

```bash
strut audit 192.168.1.100 ubuntu
cat audits/<latest>/REPORT.md
strut audit:generate my-app --from audits/<latest>
nano stacks/my-app/docker-compose.yml
cp stacks/my-app/.env.template .prod.env
strut my-app deploy --env prod
strut my-app health --env prod
```

### Full Interactive Migration

```bash
strut migrate 192.168.1.100 ubuntu
# Follow prompts for all 8 phases
```

### Automated Migration (Phases 1-5)

```bash
strut migrate 192.168.1.100 ubuntu --yes
# Then manually handle test/cutover/cleanup
```

## Rollback

If migration goes wrong:

```bash
docker start <old-container-name>
docker compose --project-name <stack>-prod down
cat backups/pre-migration-<stack>-*/ROLLBACK.md
```

## Troubleshooting

| Issue | Fix |
|-------|-----|
| SSH connection fails | Check `ssh -o ConnectTimeout=10 ubuntu@<host>` |
| Git clone fails | Test PAT: `git clone https://<PAT>@github.com/org/strut.git` |
| Docker not found | Wizard offers to install; manual: `curl -fsSL https://get.docker.com \| bash` |
| Generated stack doesn't work | Check TODO comments, env vars, volume mappings, logs |
