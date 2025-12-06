# Quick Start Guide

Get your Docker Compose orchestration framework up and running in 5 minutes!

## Before You Begin

Make sure you've completed [Prerequisites](Prerequisites):
- Linux with systemd
- Docker Engine 20.10+
- Docker Compose V2
- Python 3.11+
- Root/sudo access

## Step 1: Clone the Repository

```bash
git clone https://github.com/delfianto/compose.git /srv/compose
cd /srv/compose
```

## Step 2: Install Systemd Framework

The systemd integration is **essential** for reliable service orchestration.

```bash
cd utils
sudo python3 systemd.py install \
  --acme-domain yourdomain.com \
  --acme-email your@email.com
```

Replace:
- `yourdomain.com` - Your domain (for SSL/TLS certificates)
- `your@email.com` - Your email (for Let's Encrypt notifications)

### What This Installs

- **`/usr/local/bin/compose`** - Enhanced Docker Compose wrapper with automatic `.env` file detection
- **`/usr/local/bin/composectl`** - Systemd service controller for managing services
- **`/etc/systemd/system/docker-compose@.service`** - Systemd template unit for services
- **`/etc/docker-compose.env`** - Global environment configuration

## Step 3: Bootstrap Docker Networks

Create the isolated Docker networks defined in `docker/networks.toml`:

```bash
cd /srv/compose/docker
docker nbs -f networks.toml
```

This creates 5 isolated networks:
- **proxy** (172.20.0.0/24) - Internet-facing services
- **database** (172.22.0.0/24) - Database layer
- **genai** (172.23.0.0/24) - AI/ML services
- **metrics** (172.21.0.0/24) - Monitoring
- **auth** (172.24.0.0/24) - Authentication

## Step 4: Configure Services

### Core Infrastructure (panel)

```bash
cd /srv/compose/panel
cp .env .env.local
```

Edit `.env.local` and configure:
- `ACME_DOMAIN` - Your domain
- `ACME_EMAIL` - Your email
- Cloudflare API token (see [Domain & SSL Setup](Domain-and-SSL-Setup))

### Database Stack

```bash
cd /srv/compose/database
cp .env .env.local
```

Edit `.env.local` and set:
- `MONGO_ROOT_PASSWORD` - MongoDB root password
- `POSTGRES_PASSWORD` - PostgreSQL password
- `DATA_DIR` - Data storage path (default: `/mnt/data/compose`)

### AI/ML Services (Optional)

Configure individual GenAI services as needed:

```bash
cd /srv/compose/genai/ollama
cp .env .env.local

cd /srv/compose/genai/openwebui
cp .env .env.local
```

See: [GenAI Services](GenAI-Overview) for detailed configuration.

## Step 5: Start Services

### Start Core Infrastructure

```bash
# Start Traefik, Portainer, Homepage
sudo composectl start panel
```

Wait for services to be ready (~30 seconds).

### Start Database Stack

```bash
# Start MongoDB, PostgreSQL, Qdrant
sudo composectl start database
```

### Start AI/ML Services

```bash
# Start Ollama and Open WebUI (dependencies start automatically)
sudo composectl start genai-ollama genai-openwebui
```

## Step 6: Verify Installation

### Check Service Status

```bash
sudo composectl status panel database genai-ollama
```

Expected output:
```
● docker-compose@panel.service - Docker Compose for panel
   Active: active (running)

● docker-compose@database.service - Docker Compose for database
   Active: active (running)

● docker-compose@genai-ollama.service - Docker Compose for genai-ollama
   Active: active (running)
```

### Check Container Status

```bash
docker ps
# or use the custom plugin
docker pps
```

### Access Services

- **Homepage Dashboard**: `https://yourdomain.com`
- **Portainer**: `https://portainer.yourdomain.com`
- **Open WebUI**: `https://openwebui.yourdomain.com`
- **Traefik Dashboard**: `https://traefik.yourdomain.com`

## Step 7: Enable Auto-Start on Boot

```bash
# Enable services to start automatically on system boot
sudo composectl enable panel database genai-ollama genai-openwebui
```

## Common First Commands

```bash
# Check logs
sudo composectl logs panel
sudo composectl logs --follow genai-ollama

# Restart a service
sudo composectl restart panel

# Stop a service
sudo composectl stop genai-ollama

# List all services
sudo composectl list

# Check dependencies
sudo composectl depends genai-openwebui
```

## Service Start Order

For optimal startup, follow this order:

1. **panel** (Core infrastructure - Traefik, Portainer)
2. **database** (MongoDB, PostgreSQL, Qdrant)
3. **genai-*** (AI/ML services - depend on database)
4. **plex** / **stash** (Media services)

Dependencies are managed automatically by systemd.

## Troubleshooting Quick Start

### Services Won't Start

```bash
# Check service status
sudo composectl status panel

# View detailed logs
sudo composectl logs panel

# Check Docker daemon
sudo systemctl status docker
```

### Certificate Issues

If Traefik can't get certificates:
1. Verify Cloudflare API token in `.env.local`
2. Check domain DNS points to your server
3. View Traefik logs: `sudo composectl logs panel`

See: [Domain & SSL Setup](Domain-and-SSL-Setup)

### Network Errors

```bash
# Verify networks exist
docker network ls

# Recreate networks if needed
cd /srv/compose/docker
docker nbs -f networks.toml
```

### Permission Errors

```bash
# Ensure proper ownership
sudo chown -R $USER:$USER /srv/compose

# Check data directory permissions
ls -la /mnt/data/compose
```

## Next Steps

Now that you have the basics running:

1. **Customize Configuration**: Review [Configuration Management](Configuration-Management)
2. **Add More Services**: Explore [GenAI Services](GenAI-Overview) or [Media Services](Plex-Media-Server)
3. **Set Up Monitoring**: Configure metrics and observability
4. **Backup Strategy**: Plan [Backup & Recovery](Backup-and-Recovery)
5. **Security Hardening**: Review [Security Best Practices](Security-Best-Practices)

## Alternative: Manual Docker Compose (Not Recommended)

While you can use `docker compose` directly, it's **not recommended** because:

- ❌ Requires manual `.env` file management
- ❌ No dependency orchestration
- ❌ No reliable auto-restart on reboot
- ❌ Error-prone secret management
- ❌ Inconsistent across services

**Manual example** (tedious):
```bash
cd /srv/compose/database
docker compose --env-file .env --env-file .env.local up -d
```

**Recommended** (simple):
```bash
sudo composectl start database
```

See: [Docker Compose Wrapper](Docker-Compose-Wrapper) for enhanced `compose` command usage.

## Getting Help

- 📖 [Troubleshooting Guide](Troubleshooting)
- 📚 [Configuration Management](Configuration-Management)
- 🔧 [Service Management](Service-Management)
- 💬 GitHub Issues for bug reports

---

**Installation complete!** 🎉

Next: [Configuration Guide](Configuration-Guide) to learn about environment management →
