# Installation and Deployment

Complete guide to installing and deploying the systemd integration framework using `systemd.py` - the master installation and dependency management tool.

## Overview

**Tool**: `systemd.py` (located at `/srv/compose/utils/systemd.py`)

The installation script deploys the complete systemd integration framework, including:

- `compose` - Docker Compose wrapper
- `composectl` - Service controller
- `docker-compose@.service` - Systemd template unit
- Global environment configuration
- Dependency management system

## Prerequisites

Before installation:

- Linux with systemd
- Docker Engine 20.10+
- Docker Compose V2
- Python 3.6+
- Root/sudo access
- Domain name with Cloudflare DNS (for SSL/TLS)

See: [Prerequisites](Prerequisites)

## Installation

### Basic Installation

```bash
cd /srv/compose/utils

sudo python3 systemd.py install \
  --acme-domain yourdomain.com \
  --acme-email your@email.com
```

**Required Arguments:**

- `--acme-domain` - Your domain for SSL certificates (required on fresh install)
- `--acme-email` - Email for Let's Encrypt notifications (required on fresh install)

### Installation with Custom Paths

```bash
sudo python3 systemd.py install \
  --acme-domain yourdomain.com \
  --acme-email your@email.com \
  --data-base-dir /mnt/storage/appdata \
  --proj-base-dir /opt/compose
```

**Optional Arguments:**

- `--data-base-dir` - Application data directory (default: `/srv/appdata`)
- `--proj-base-dir` - Compose projects directory (default: `/srv/compose`)
- `--acme-server` - ACME server URL (default: Let's Encrypt production)

### Using Staging ACME Server

For testing without hitting Let's Encrypt rate limits:

```bash
sudo python3 systemd.py install \
  --acme-domain test.example.com \
  --acme-email admin@example.com \
  --acme-server https://acme-staging-v02.api.letsencrypt.org/directory
```

**Note**: Staging certificates will show as untrusted in browsers but are functionally identical to production.

## What Gets Installed

### 1. Command-Line Tools

**`/usr/local/bin/compose`** - Docker Compose wrapper

- Automatic `.env` file detection
- Sensible defaults for common commands
- Hyphenated path support
- Permissions: 755 (executable by all)

**`/usr/local/bin/composectl`** - Service controller

- Systemctl wrapper for docker-compose@ services
- Colored output
- Batch operations support
- Permissions: 755 (executable by all)

### 2. Systemd Configuration

**`/etc/systemd/system/docker-compose@.service`** - Template unit

- Systemd template for Docker Compose projects
- Manages service lifecycle
- Supports dependencies and ordering
- Permissions: 644 (readable by all, writable by root)

**`/etc/systemd/system/docker-compose.env`** - Global environment

- Environment variables for all services
- ACME configuration
- Data and project directories
- Permissions: 644 (readable by all)

### 3. Directory Structure

**`/etc/systemd/system/docker-compose@*.service.d/`** - Drop-in directories

- Created for each service with dependencies
- Contains `dependencies.conf` files
- Defines service relationships

## Post-Installation Steps

### 1. Verify Installation

```bash
# Check installation status
python3 /srv/compose/utils/systemd.py check-status

# Verify tools are accessible
which compose
which composectl

# Check systemd template exists
ls -l /etc/systemd/system/docker-compose@.service

# View global environment
cat /etc/systemd/system/docker-compose.env
```

### 2. Bootstrap Docker Networks

```bash
cd /srv/compose/docker
docker nbs -f networks.toml
```

Creates the isolated networks required by services.

### 3. Configure Services

Each service needs configuration:

```bash
cd /srv/compose/panel
cp .env .env.local
# Edit .env.local with your settings

cd /srv/compose/database
cp .env .env.local
# Edit .env.local with passwords

# Repeat for other services
```

### 4. Set Up Secrets

**Traefik (Cloudflare API token):**

```bash
cd /srv/compose/panel
mkdir -p secret
echo "your_cloudflare_api_token" > secret/cf_dns.secret
chmod 600 secret/cf_dns.secret
```

**Database passwords:**

```bash
cd /srv/compose/database
echo "MONGO_INITDB_ROOT_PASSWORD=your_password" > env/mongodb.env.local
echo "POSTGRES_PASSWORD=your_password" > env/pgvector.env.local
chmod 600 env/*.env.local
```

### 5. Configure Dependencies

Add service dependencies:

```bash
cd /srv/compose/utils

# OpenWebUI depends on database and Ollama
sudo python3 systemd.py deps add genai-openwebui database requires
sudo python3 systemd.py deps add genai-openwebui genai-ollama requires

# OpenWebUI wants panel (soft dependency)
sudo python3 systemd.py deps add genai-openwebui panel wants
```

### 6. Enable and Start Services

```bash
# Enable services for auto-start
sudo composectl enable panel database genai-ollama

# Start services
sudo composectl start panel database genai-ollama

# Verify they're running
composectl list
```

## Dependency Management

### Adding Dependencies

**Add hard dependency (requires):**

```bash
sudo python3 systemd.py deps add <service> <dependency> requires
```

Service won't start if dependency fails.

**Add soft dependency (wants):**

```bash
sudo python3 systemd.py deps add <service> <dependency> wants
```

Service starts even if dependency fails.

**Examples:**

```bash
# GenAI OpenWebUI requires database
sudo python3 systemd.py deps add genai-openwebui database requires

# GenAI OpenWebUI requires Ollama
sudo python3 systemd.py deps add genai-openwebui genai-ollama requires

# GenAI OpenWebUI wants panel (optional)
sudo python3 systemd.py deps add genai-openwebui panel wants

# Plex wants panel (optional Traefik routing)
sudo python3 systemd.py deps add plex panel wants
```

### Listing Dependencies

```bash
# List direct dependencies
python3 systemd.py deps list <service>

# Example
python3 systemd.py deps list genai-openwebui
```

Output shows:

- Requires: Hard dependencies
- Wants: Soft dependencies
- After: Ordering dependencies

### Checking Dependency Chain

```bash
# Check full dependency tree
python3 systemd.py deps check <service>

# Example
python3 systemd.py deps check genai-openwebui
```

Shows complete chain of dependencies recursively.

### Removing Dependencies

```bash
sudo python3 systemd.py deps remove <service> <dependency>

# Example
sudo python3 systemd.py deps remove genai-openwebui panel
```

Removes dependency relationship.

## Updating Installation

### Reinstalling (Preserves Configuration)

```bash
cd /srv/compose/utils

# Reinstall (keeps existing env if no args provided)
sudo python3 systemd.py install

# Or update with new values
sudo python3 systemd.py install \
  --acme-domain newdomain.com \
  --acme-email newemail@example.com
```

Reinstalling:

- Updates `compose` and `composectl` scripts
- Updates systemd template unit
- Updates global environment (if arguments provided)
- Preserves existing dependencies
- Reloads systemd daemon

### Updating Scripts Only

```bash
# Copy new scripts
sudo cp compose.py /usr/local/bin/compose
sudo cp composectl.py /usr/local/bin/composectl
sudo chmod +x /usr/local/bin/{compose,composectl}

# No need to reload systemd for script updates
```

## Uninstallation

**Warning**: This removes all systemd integration. Services will stop being managed.

```bash
cd /srv/compose/utils

# Remove installed files
sudo rm /usr/local/bin/compose
sudo rm /usr/local/bin/composectl
sudo rm /etc/systemd/system/docker-compose@.service
sudo rm /etc/systemd/system/docker-compose.env
sudo rm -rf /etc/systemd/system/docker-compose@*.service.d/

# Reload systemd
sudo systemctl daemon-reload

# Services will need manual management with docker compose
```

## Troubleshooting

### Installation Fails

**Check Python version:**

```bash
python3 --version
# Should be 3.6+
```

**Verify sudo access:**

```bash
sudo -v
# Should not prompt for password if recently authenticated
```

**Check disk space:**

```bash
df -h /usr/local/bin /etc/systemd/system
```

**View installation errors:**

```bash
# Run install again and watch output
sudo python3 systemd.py install --acme-domain test.com --acme-email test@test.com
```

### check-status Shows Issues

```bash
# Run status check
python3 systemd.py check-status

# Issues and solutions:
# - compose not found: Reinstall
# - composectl not found: Reinstall
# - systemd template missing: Reinstall
# - environment file missing: Reinstall with --acme-* args
```

### Dependencies Not Working

```bash
# Check dependency file exists
ls -la /etc/systemd/system/docker-compose@service-name.service.d/dependencies.conf

# View dependency configuration
cat /etc/systemd/system/docker-compose@service-name.service.d/dependencies.conf

# Reload systemd after manual changes
sudo systemctl daemon-reload

# Re-add dependency if needed
sudo python3 systemd.py deps add service-name dependency requires
```

### Services Don't See Environment Variables

```bash
# Check global environment file
cat /etc/systemd/system/docker-compose.env

# Should contain:
# DOCKER_DATA_DIR=...
# DOCKER_PROJ_DIR=...
# TRAEFIK_ACME_DOMAIN=...
# TRAEFIK_ACME_EMAIL=...
# TRAEFIK_ACME_SERVER=...

# If missing, reinstall with correct arguments
sudo python3 systemd.py install \
  --acme-domain yourdomain.com \
  --acme-email your@email.com
```

## Common Installation Patterns

### Single-Server Homelab

```bash
# Standard installation
sudo python3 systemd.py install \
  --acme-domain homelab.example.com \
  --acme-email admin@example.com

# Configure all services
cd /srv/compose/panel && cp .env .env.local
cd /srv/compose/database && cp .env .env.local
cd /srv/compose/genai/ollama && cp .env .env.local
# ... etc

# Set up dependencies
sudo python3 systemd.py deps add genai-openwebui database requires
sudo python3 systemd.py deps add genai-openwebui genai-ollama requires

# Enable and start
sudo composectl enable panel database genai-ollama genai-openwebui
sudo composectl start panel database genai-ollama genai-openwebui
```

### Development/Testing Setup

```bash
# Use staging ACME server (no rate limits)
sudo python3 systemd.py install \
  --acme-domain test.local.example.com \
  --acme-email dev@example.com \
  --acme-server https://acme-staging-v02.api.letsencrypt.org/directory

# Start only needed services
sudo composectl start panel database

# Don't enable auto-start (manual testing)
```

### Production Deployment

```bash
# Production installation
sudo python3 systemd.py install \
  --acme-domain services.company.com \
  --acme-email ops@company.com \
  --data-base-dir /mnt/storage/appdata \
  --proj-base-dir /opt/docker-compose

# Configure all services with secure passwords
# Set up all dependencies
# Enable all critical services
sudo composectl enable panel database genai-ollama genai-openwebui plex

# Test full reboot
sudo reboot

# Verify after reboot
composectl list
```

## Best Practices

1. **Use production ACME for production** - Staging for testing only
2. **Document dependencies** - Keep notes on why dependencies exist
3. **Test after installation** - Verify all tools work before configuring services
4. **Backup configuration** - Save `/etc/systemd/system/docker-compose*`
5. **Version control** - Track changes to dependency configurations
6. **Use descriptive emails** - Makes Let's Encrypt notifications useful
7. **Regular reinstalls after updates** - Keep tools up to date

## Related Documentation

- [Systemd Integration](Systemd-Integration) - How it all works
- [Service Management](Service-Management) - Using composectl
- [Docker Compose Wrapper](Docker-Compose-Wrapper) - Using compose command
- [Quick Start](Quick-Start) - Complete setup guide

## Quick Reference

### Installation Commands

```bash
# Basic install
sudo python3 systemd.py install \
  --acme-domain domain.com \
  --acme-email email@example.com

# Custom paths
sudo python3 systemd.py install \
  --acme-domain domain.com \
  --acme-email email@example.com \
  --data-base-dir /custom/path \
  --proj-base-dir /custom/compose

# Staging ACME
sudo python3 systemd.py install \
  --acme-domain domain.com \
  --acme-email email@example.com \
  --acme-server https://acme-staging-v02.api.letsencrypt.org/directory

# Check status
python3 systemd.py check-status
```

### Dependency Commands

```bash
# Add dependencies
sudo python3 systemd.py deps add SERVICE DEPENDENCY requires
sudo python3 systemd.py deps add SERVICE DEPENDENCY wants

# List dependencies
python3 systemd.py deps list SERVICE

# Check dependency chain
python3 systemd.py deps check SERVICE

# Remove dependency
sudo python3 systemd.py deps remove SERVICE DEPENDENCY
```

### Installed Files

```
/usr/local/bin/compose                                          # Compose wrapper
/usr/local/bin/composectl                                       # Service controller
/etc/systemd/system/docker-compose@.service                    # Template unit
/etc/systemd/system/docker-compose.env                         # Global environment
/etc/systemd/system/docker-compose@*.service.d/dependencies.conf  # Dependency configs
```

---

**Next**: [Docker Compose Wrapper](Docker-Compose-Wrapper) - Using the compose command →
