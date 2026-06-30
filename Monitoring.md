# Monitoring

Self-hosted monitoring with Prometheus, Grafana, and Alertmanager for strut stacks.

## Quick Reference

```bash
strut monitoring deploy
strut monitoring add-target my-stack
strut monitoring alert-channel add email \
  --to alerts@yourdomain.com \
  --from monitoring@yourdomain.com \
  --resend-api-key re_xxx
strut monitoring alert-channel test email
strut monitoring status --json
```

> Monitoring subcommands take **positional** arguments — there is no `--env`
> flag. `deploy` and `add-target` accept an optional trailing environment name
> (e.g. `strut monitoring add-target my-stack prod`), defaulting to `prod`.

## Architecture

| Component | Purpose | Default Port |
|-----------|---------|-------------|
| Prometheus | Metrics collection, time-series DB, alert rules | 9090 |
| Grafana | Dashboards and visualization | 3000 |
| Alertmanager | Alert routing, grouping, notifications | 9093 |
| Node Exporter | System metrics (CPU, memory, disk, network) | 9100 |
| cAdvisor | Per-container resource metrics | 8080 |

## Installation

### Step 1: Deploy

```bash
strut monitoring deploy
```

On first run this creates the monitoring stack's `.env` from `.env.template`
and prompts you to configure it.

### Step 2: Configure Environment

Edit the monitoring stack's `.env` (created from `.env.template` on first deploy):

```bash
RESEND_API_KEY=re_xxx
ALERT_EMAIL_TO=alerts@yourdomain.com
ALERT_EMAIL_FROM=monitoring@yourdomain.com
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=<secure-password>

# Optional
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/xxx
```

### Step 3: Add Stacks

```bash
strut monitoring add-target my-stack
strut monitoring add-target another-stack
```

### Step 4: Access Grafana

Open `http://<vps-ip>:3000` and login with credentials from the env file.

## Alert Channels

### Email (Resend SMTP)

```bash
strut monitoring alert-channel add email \
  --to alerts@yourdomain.com \
  --from monitoring@yourdomain.com \
  --resend-api-key re_xxx
```

SMTP: `smtp.resend.com:587`, username=`resend`, password=API_KEY, TLS required.

### Slack

```bash
strut monitoring alert-channel add slack \
  --webhook-url https://hooks.slack.com/services/xxx
```

### Generic Webhooks

```bash
strut monitoring alert-channel add webhook \
  --url https://your-service.com/alerts
```

### Test a Channel

```bash
strut monitoring alert-channel test email
strut monitoring alert-channel test slack
```

### Alert Severity Levels

Default alert rules are labeled by severity, and Alertmanager routes them to the
channels you've configured:

| Severity | Triggers | Examples |
|----------|----------|---------|
| Critical | Immediate action | Service down, DB unreachable, disk >95% |
| Warning | Attention needed | CPU >80% 5min, memory >90%, disk >85% |
| Info | Informational | Backup completed, deployment successful |

## Default Alert Rules

- **ServiceDown** — `up == 0` for 2+ minutes → critical
- **HighCPU** — CPU >80% for 5+ minutes → warning
- **HighMemory** — Memory >90% for 5+ minutes → warning
- **DiskSpaceLow** — Disk <15% free for 5+ minutes → warning

### Custom Alert Rules

Create `stacks/monitoring/prometheus/alerts/custom.yml`:

```yaml
groups:
  - name: custom_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High error rate detected"
```

Apply by re-running `strut monitoring deploy` to recreate the stack with the new rules.

## Pre-configured Dashboards

- **Stack Overview** — all stacks at a glance (health, resources, alerts, uptime)
- **Stack Health** — per-stack service availability, response times, error rates
- **Resource Usage** — CPU/memory/disk/network per service with trends
- **Backup Status** — success rate, last backup time, verification, storage

## Cross-VPS Monitoring

### Setup Node Exporter on Remote VPS

```bash
ssh ubuntu@<remote-vps>
docker run -d --name node-exporter --restart unless-stopped -p 9100:9100 prom/node-exporter
docker run -d --name cadvisor --restart unless-stopped -p 8080:8080 \
  -v /:/rootfs:ro -v /var/run:/var/run:ro -v /sys:/sys:ro \
  -v /var/lib/docker/:/var/lib/docker:ro gcr.io/cadvisor/cadvisor
```

### SSH Tunnel (Recommended)

```bash
autossh -M 0 -f -N \
  -o "ServerAliveInterval 30" -o "ServerAliveCountMax 3" \
  -L 9100:localhost:9100 ubuntu@<remote-vps>
```

### Add Remote Stack

```bash
strut monitoring add-target my-stack
```

`add-target` writes a Prometheus scrape target at
`stacks/monitoring/prometheus/targets/<stack>.yml`. To point at a remote host,
edit that file's target address (e.g. the tunneled `localhost:9100` or the
remote IP).

## Maintenance

Re-run `strut monitoring deploy` to pull updated images and recreate the stack.
Prometheus, Grafana, and Alertmanager data persist in the monitoring stack's
Docker volumes across redeploys.

## Security

1. Use strong Grafana admin password
2. Don't expose metrics endpoints publicly
3. Use SSH tunnels for cross-VPS (not open ports)
4. Restrict metrics ports via firewall
5. Secure webhook URLs and API keys

## Related

- [[Security Posture]] — `strut posture` runs a scheduled/CI security audit across every stack (placeholder secrets, exposed ports, missing resource limits, env files in git)
- [[Notifications]] — strut can fire Slack/Discord/webhook events on `deploy.success`, `backup.success`, `health.fail`, `drift.detected` etc., independent of the monitoring stack. Useful when you want deploy pings without running Prometheus.
- [[Debugging]] — `strut status-all` gives a one-shot cross-stack dashboard without dashboards
