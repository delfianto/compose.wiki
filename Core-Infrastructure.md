# Core Infrastructure (panel)

The panel stack provides the foundational infrastructure services for the entire Docker Compose orchestration framework. This includes reverse proxy, SSL/TLS management, container administration, and unified dashboard services.

## Overview

The **panel** service group (`/srv/compose/panel`) consists of three critical components that form the backbone of your self-hosted infrastructure:

- **Traefik** - Reverse proxy with automatic SSL/TLS certificate management
- **Portainer** - Web-based Docker environment management interface
- **Homepage** - Unified dashboard for monitoring all services

## Services

### Traefik - Reverse Proxy & SSL/TLS Manager

**Purpose**: Routes incoming HTTPS traffic to appropriate backend services with automatic SSL certificate management.

**Key Features:**

- Automatic Let's Encrypt certificate generation and renewal
- Cloudflare DNS challenge for certificate validation (works behind firewalls)
- Wildcard certificate support
- HTTP to HTTPS redirection
- Service discovery via Docker labels
- Real-time configuration updates

**Access:**

- Dashboard: `https://traefik.${TRAEFIK_ACME_DOMAIN}`
- API: Port 8080 (internal only)

**Configuration:**

- HTTP entrypoint: Port 80
- HTTPS entrypoint: Port 443
- Certificate storage: `${DATA_DIR}/traefik/acme.json`
- Certificate resolver: Cloudflare DNS-01 challenge

**Environment Variables:**

```bash
TRAEFIK_ACME_DOMAIN=yourdomain.com       # Primary domain
TRAEFIK_ACME_EMAIL=your@email.com        # Let's Encrypt email
TRAEFIK_ACME_SERVER=https://...          # ACME server (prod/staging)
```

**Secrets:**

- `cf_dns.secret` - Cloudflare API token for DNS challenge
- `htpasswd` - Basic auth credentials for Traefik dashboard

### Portainer - Container Management

**Purpose**: Web-based UI for managing Docker containers, images, networks, and volumes.

**Key Features:**

- Visual container management (start, stop, restart, logs)
- Image management and deployment
- Network and volume administration
- Real-time container statistics
- Template-based deployments
- User authentication and access control

**Access:**

- Web UI: `https://panel.${TRAEFIK_ACME_DOMAIN}`
- Direct access: Port 9000 (if exposed)

**Configuration:**

- Data persistence: `${DATA_DIR}/portainer`
- Docker socket mount: `/var/run/docker.sock` (for container management)
- Agent port: 9001 (for remote agent connections)

**First-Time Setup:**

1. Access Portainer web UI
2. Create admin account (on first visit)
3. Connect to local Docker environment
4. Configure authentication settings

### Homepage - Unified Dashboard

**Purpose**: Customizable dashboard providing a single interface to access all your self-hosted services.

**Key Features:**

- Service status monitoring
- Quick links to all applications
- Widget-based layout
- Service health checks
- Docker integration for container stats
- Customizable appearance

**Access:**

- Dashboard: `https://${TRAEFIK_ACME_DOMAIN}` (root domain)

**Configuration:**

- Config directory: `${DATA_DIR}/homepage`
- Configuration files:
    - `services.yaml` - Service definitions and links
    - `widgets.yaml` - Dashboard widgets
    - `settings.yaml` - General settings
    - `bookmarks.yaml` - Quick bookmarks

## Prerequisites

Before deploying the panel stack, ensure:

1. **Domain configured** with Cloudflare DNS
2. **Cloudflare API token** created with DNS edit permissions
3. **Docker networks** created (run `docker nbs` from `/srv/compose/docker`)
4. **Environment configured** in `.env.local`

See: [Domain and SSL Setup](Domain-and-SSL-Setup) for detailed configuration.

## Configuration

### Environment Files

The panel stack uses the following configuration pattern:

| File                   | Purpose                               | Committed |
| ---------------------- | ------------------------------------- | --------- |
| `.env`                 | Base configuration with defaults      | Yes       |
| `.env.local`           | Machine-specific settings and secrets | No        |
| `secret/cf_dns.secret` | Cloudflare API token                  | No        |
| `secret/htpasswd`      | Traefik dashboard credentials         | No        |

### Required Variables

Create `.env.local` in `/srv/compose/panel`:

```bash
# User and group IDs for file permissions
UID=1000
GID=1000

# Data directory for persistent storage
DATA_DIR=/srv/appdata

# Domain configuration (or inherit from global systemd env)
TRAEFIK_ACME_DOMAIN=yourdomain.com
TRAEFIK_ACME_EMAIL=your@email.com

# Optional: ACME staging server for testing
# TRAEFIK_ACME_SERVER=https://acme-staging-v02.api.letsencrypt.org/directory
```

### Cloudflare API Token

Create the Cloudflare API token file:

```bash
cd /srv/compose/panel
mkdir -p secret
echo "your_cloudflare_api_token_here" > secret/cf_dns.secret
chmod 600 secret/cf_dns.secret
```

**Token Permissions Required:**

- Zone → DNS → Edit
- Zone → Zone → Read
- Specific zone → Your domain

See: [Cloudflare API Token Guide](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)

### Traefik Dashboard Authentication

Create htpasswd file for Traefik dashboard:

```bash
cd /srv/compose/panel
mkdir -p secret

# Generate htpasswd (using online generator or htpasswd tool)
# Example using htpasswd tool:
htpasswd -nbB admin your_password > secret/htpasswd

# Or manually add to secret/htpasswd:
# Format: username:hashed_password
chmod 600 secret/htpasswd
```

Online generator: [htpasswd Generator](https://hostingcanada.org/htpasswd-generator/)

## Deployment

### Using Systemd Integration (Recommended)

```bash
# Start panel services
sudo composectl start panel

# Check status
composectl status panel

# View logs
composectl logs -f panel

# Enable auto-start on boot
sudo composectl enable panel
```

### Using Compose Helper

```bash
cd /srv/compose/panel

# Start services
compose up

# View logs
compose logs

# Check status
compose ps

# Stop services
compose down
```

### Manual Docker Compose (Not Recommended)

```bash
cd /srv/compose/panel
docker compose --env-file .env --env-file .env.local up -d
```

## Service Access

After deployment, access services via:

- **Homepage**: `https://yourdomain.com`
- **Traefik Dashboard**: `https://traefik.yourdomain.com`
- **Portainer**: `https://panel.yourdomain.com`

**Note**: Replace `yourdomain.com` with your actual domain.

## Network Topology

The panel stack connects to the `proxy` network:

```
┌─────────────────────────────────────┐
│         Internet (Port 443)         │
└─────────────────┬───────────────────┘
                  │
            ┌─────▼──────┐
            │  Traefik   │◄─── Cloudflare DNS Challenge
            │  (proxy)   │
            └─────┬──────┘
                  │
        ┌─────────┼─────────────┐
        │         │             │
   ┌────▼───┐ ┌──▼───────┐ ┌───▼────────┐
   │Portainer│ │ Homepage │ │Other Services│
   └─────────┘ └──────────┘ └────────────┘
```

All services exposing web interfaces connect to the `proxy` network and are routed through Traefik.

## Troubleshooting

### Certificate Issues

**Problem**: "TRAEFIK DEFAULT CERT" error or invalid certificate

**Solutions:**

```bash
# Check Traefik logs
composectl logs panel | grep -i acme

# Verify Cloudflare API token
cat /srv/compose/panel/secret/cf_dns.secret

# Check DNS propagation
dig yourdomain.com
nslookup yourdomain.com

# Wait for DNS propagation (can take 5-10 minutes)
# Then restart Traefik
sudo composectl restart panel
```

**Common causes:**

- Incorrect Cloudflare API token or insufficient permissions
- DNS not propagated yet (wait and retry)
- Rate limiting from Let's Encrypt (use staging server for testing)
- Firewall blocking outbound DNS queries

### Traefik Not Starting

**Problem**: Traefik container fails to start

**Solutions:**

```bash
# Check logs for specific error
composectl logs panel

# Verify required files exist
ls -l /srv/compose/panel/secret/

# Check file permissions
chmod 600 /srv/compose/panel/secret/*

# Verify environment variables
cd /srv/compose/panel
compose config | grep TRAEFIK_ACME

# Verify network exists
docker network ls | grep proxy
```

### Portainer Cannot Access Docker

**Problem**: Portainer shows "Cannot connect to Docker" error

**Solutions:**

```bash
# Verify Docker socket mount
docker inspect portainer | grep -A5 Mounts

# Check Docker socket permissions
ls -l /var/run/docker.sock

# Ensure user in docker group
groups | grep docker

# Restart Portainer
sudo composectl restart panel
```

### Dashboard Not Accessible

**Problem**: Cannot access services via domain

**Solutions:**

```bash
# Check if Traefik is running
docker ps | grep traefik

# Verify DNS points to your server
dig yourdomain.com

# Check Traefik routing
curl -v https://traefik.yourdomain.com

# Verify firewall allows ports 80/443
sudo ufw status
sudo iptables -L | grep -E '(80|443)'

# Check Traefik dashboard for routes
# Access: https://traefik.yourdomain.com/dashboard/
```

### Cloudflare DNS Challenge Failing

**Problem**: Certificate validation fails with DNS errors

**Solutions:**

1. Verify API token has correct permissions
2. Check token hasn't expired
3. Ensure domain is using Cloudflare nameservers
4. Verify zone ID matches your domain
5. Check Cloudflare API rate limits

```bash
# Test Cloudflare API access
curl -X GET "https://api.cloudflare.com/client/v4/zones" \
  -H "Authorization: Bearer your_token_here"
```

## Best Practices

1. **Use staging ACME server** for testing to avoid rate limits
2. **Backup `acme.json`** regularly (contains certificates)
3. **Rotate Cloudflare API tokens** periodically
4. **Enable Traefik access logs** only for debugging (reduces log volume)
5. **Use strong passwords** for Portainer and Traefik dashboard
6. **Monitor certificate expiration** (should auto-renew at 30 days)
7. **Keep Homepage configuration** in version control (except secrets)

## Related Documentation

- [Domain and SSL Setup](Domain-and-SSL-Setup) - Cloudflare configuration
- [Network Topology](Network-Topology) - Network architecture
- [Configuration Management](Configuration-Management) - Environment files
- [Service Management](Service-Management) - Using composectl
- [Troubleshooting](Troubleshooting) - Common issues

## Quick Reference

### Common Commands

```bash
# Status and logs
composectl status panel
composectl logs -f panel

# Start/stop/restart
sudo composectl start panel
sudo composectl stop panel
sudo composectl restart panel

# Enable/disable auto-start
sudo composectl enable panel
sudo composectl disable panel

# Check certificate status
docker exec traefik cat /acme.json | jq '.cloudflare.Certificates[0]'

# View Traefik configuration
docker exec traefik cat /etc/traefik/traefik.yml
```

### Important Files

```
/srv/compose/panel/
├── compose.yml                  # Main compose file
├── .env                         # Base environment (committed)
├── .env.local                   # Local overrides (gitignored)
└── secret/
    ├── cf_dns.secret           # Cloudflare API token
    └── htpasswd                # Traefik auth credentials

/srv/appdata/                    # Or ${DATA_DIR}
├── traefik/
│   └── acme.json               # SSL certificates
├── portainer/                  # Portainer data
└── homepage/                   # Homepage config
    ├── services.yaml
    ├── widgets.yaml
    ├── settings.yaml
    └── bookmarks.yaml
```

---

**Next**: [Database Stack](Database-Stack) - Set up persistent storage →
