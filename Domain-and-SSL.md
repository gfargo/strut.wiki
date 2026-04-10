# Domain and SSL

Configure custom domains and SSL/TLS certificates for strut stacks using Let's Encrypt.

## Quick Setup

```bash
strut my-stack domain api.example.com admin@example.com --env prod
```

This single command:
1. Validates DNS resolves to the correct VPS IP
2. Generates production-ready nginx reverse proxy config
3. Obtains a Let's Encrypt certificate via certbot (webroot validation)
4. Configures HTTPS with HTTP→HTTPS redirect
5. Adds security headers (HSTS, X-Frame-Options, etc.)
6. Sets up auto-renewal cron (daily at 3 AM)

### HTTP Only (No SSL)

```bash
strut my-stack domain api.example.com admin@example.com --skip-ssl --env prod
```

## Prerequisites

### 1. DNS A Record

```
api.example.com  A  <VPS_IP>  TTL=300
```

Verify: `dig +short api.example.com`

### 2. Firewall Ports 80 + 443

Your cloud provider's firewall must allow inbound TCP on ports 80 and 443.

### 3. Stack Deployed with nginx Running

```bash
strut my-stack deploy --env prod
strut my-stack status --env prod   # Verify nginx is running
```

## SSL Certificate Details

| Property | Value |
|----------|-------|
| Provider | Let's Encrypt (free, trusted) |
| Validity | 90 days |
| Auto-renewal | Daily cron, renews when <30 days remain |
| Validation | Webroot (no downtime) |
| TLS versions | 1.2 and 1.3 only |

### Test Renewal

```bash
sudo certbot renew --dry-run
```

### Check Expiry

```bash
strut my-stack exec \
  "docker compose --project-name prod exec nginx openssl s_client \
   -connect localhost:443 -servername api.example.com < /dev/null 2>/dev/null \
   | openssl x509 -noout -dates" --env prod
```

## Multiple Domains

```bash
strut my-stack domain api.example.com admin@example.com --env prod
strut my-stack domain api2.example.com admin@example.com --env prod
```

## Wildcard Certificates

The automated script uses webroot validation (no wildcard support). For wildcards:

```bash
sudo certbot certonly --manual --preferred-challenges dns -d "*.example.com"
```

## Custom nginx Configuration

After running the domain command, customize:

```bash
nano stacks/<stack>/nginx/conf.d/<stack>.conf
strut my-stack exec "docker compose --project-name prod restart nginx" --env prod
```

## Security Features (Auto-Configured)

- HSTS (1 year, includeSubDomains)
- TLS 1.2+ only, no weak ciphers
- X-Frame-Options, X-Content-Type-Options headers
- HTTP→HTTPS redirect for all traffic
- Optimized timeouts

Test your configuration: `https://www.ssllabs.com/ssltest/`

## Troubleshooting

### DNS Not Resolving
```bash
dig +short your-domain.com
# Wait for DNS propagation (5-60 minutes)
```

### Port 80/443 Not Accessible
```bash
curl -I http://your-domain.com        # Test externally
sudo ufw status                        # Check VPS firewall
docker ps | grep nginx                 # Check nginx running
```

### Certificate Obtainment Failed
```bash
sudo journalctl -u certbot
# Common: port 80 blocked by cloud firewall, DNS wrong, rate limit
```

### HTTPS Not Working
```bash
strut my-stack logs nginx --follow --env prod
sudo ls -la /etc/letsencrypt/live/your-domain.com/
docker exec <nginx-container> nginx -t
```
