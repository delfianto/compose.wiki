# Service Management

Comprehensive guide to managing Docker Compose services using `composectl` - the systemd service controller that simplifies day-to-day operations.

## Overview

**Tool**: `composectl` (installed at `/usr/local/bin/composectl`)

`composectl` is a systemctl wrapper designed specifically for managing `docker-compose@` services. It provides a simple, intuitive interface for common service management tasks without needing to remember complex systemctl syntax.

## Installation

Installed automatically via the systemd integration:

```bash
cd /srv/compose/utils
sudo python3 systemd.py install \
  --acme-domain yourdomain.com \
  --acme-email your@email.com
```

See: [Installation and Deployment](Installation-and-Deployment)

## Command Reference

### Service Control Commands (Require Sudo)

**Start Services:**

```bash
sudo composectl start <service> [service2 ...]

# Examples
sudo composectl start panel
sudo composectl start database genai-ollama
sudo composectl start genai-openwebui
```

**Stop Services:**

```bash
sudo composectl stop <service> [service2 ...]

# Examples
sudo composectl stop genai-ollama
sudo composectl stop panel database
```

**Restart Services:**

```bash
sudo composectl restart <service> [service2 ...]

# Examples
sudo composectl restart panel
sudo composectl restart database genai-ollama genai-openwebui
```

**Enable Auto-Start (Boot):**

```bash
sudo composectl enable <service> [service2 ...]

# Examples
sudo composectl enable panel database
sudo composectl enable genai-ollama genai-openwebui
```

**Disable Auto-Start:**

```bash
sudo composectl disable <service> [service2 ...]

# Examples
sudo composectl disable genai-swarmui
sudo composectl disable plex stash
```

### Status Commands (No Sudo Required)

**Check Service Status:**

```bash
composectl status <service> [service2 ...]

# Examples
composectl status panel
composectl status database genai-ollama
```

**Check If Service Is Active:**

```bash
composectl is-active <service> [service2 ...]

# Examples
composectl is-active panel
composectl is-active database genai-ollama genai-openwebui
```

**Check If Service Is Enabled:**

```bash
composectl is-enabled <service> [service2 ...]

# Examples
composectl is-enabled panel
composectl is-enabled database
```

**List All Docker Compose Services:**

```bash
composectl list

# Shows all docker-compose@ services with their status
```

### Log Viewing

**View Logs:**

```bash
composectl logs <service> [service2 ...]

# Examples
composectl logs panel
composectl logs database
composectl logs genai-ollama genai-openwebui
```

**Follow Logs (Real-Time):**

```bash
composectl logs -f <service>
composectl logs --follow <service>

# Examples
composectl logs -f panel
composectl logs --follow genai-ollama
```

**Limit Log Lines:**

```bash
composectl logs -n <lines> <service>
composectl logs --lines=<lines> <service>

# Examples
composectl logs -n 50 panel
composectl logs --lines=100 database
```

**Time-Based Filtering:**

```bash
composectl logs --since <time> <service>
composectl logs --until <time> <service>

# Examples
composectl logs --since "1 hour ago" panel
composectl logs --since "2024-01-01" database
composectl logs --until "30 minutes ago" genai-ollama
```

**Combined Options:**

```bash
composectl logs -f -n 100 --since "10 minutes ago" panel
```

## Service Naming Convention

Services follow the pattern `docker-compose@<instance>.service`:

**Directory-Based Naming:**

- `panel` → `/srv/compose/panel`
- `database` → `/srv/compose/database`
- `plex` → `/srv/compose/plex`

**Hyphenated Names (Nested Directories):**

- `genai-ollama` → `/srv/compose/genai/ollama`
- `genai-openwebui` → `/srv/compose/genai/openwebui`
- `genai-embedding` → `/srv/compose/genai/embedding`

**Note**: Hyphens in service names are converted to directory paths.

## Common Workflows

### Starting the Full Stack

```bash
# Core infrastructure first
sudo composectl start panel

# Wait for Traefik to be ready (~30 seconds)
sleep 30

# Start databases
sudo composectl start database

# Start AI services
sudo composectl start genai-ollama genai-openwebui

# Start media services (optional)
sudo composectl start plex stash
```

### Checking System Status

```bash
# Quick overview of all services
composectl list

# Detailed status of critical services
composectl status panel database genai-ollama

# Check if everything is running
composectl is-active panel database genai-ollama genai-openwebui
```

### Troubleshooting a Service

```bash
# Check status
composectl status genai-ollama

# View recent logs
composectl logs -n 100 genai-ollama

# Follow logs in real-time
composectl logs -f genai-ollama

# Restart if needed
sudo composectl restart genai-ollama

# Check status again
composectl status genai-ollama
```

### Updating Services

```bash
# Stop service
sudo composectl stop genai-ollama

# Pull new images (from service directory)
cd /srv/compose/genai/ollama
compose pull

# Start service with new image
sudo composectl start genai-ollama

# Verify
composectl logs -f genai-ollama
```

### Enabling Auto-Start

```bash
# Enable core services
sudo composectl enable panel database

# Enable AI services you use regularly
sudo composectl enable genai-ollama genai-openwebui

# Verify enabled status
composectl is-enabled panel database genai-ollama genai-openwebui

# Reboot to test
sudo reboot

# After reboot, check services started
composectl list
```

## Batch Operations

### Multiple Services Simultaneously

```bash
# Start multiple services at once
sudo composectl start panel database genai-ollama genai-openwebui

# Stop multiple services
sudo composectl stop genai-ollama genai-openwebui genai-embedding

# Check status of multiple services
composectl status panel database genai-ollama

# Enable multiple services
sudo composectl enable panel database genai-ollama genai-openwebui
```

### Service Groups

Create systemd targets for related services:

**File**: `/etc/systemd/system/docker-compose-genai.target`

```ini
[Unit]
Description=All GenAI Services
Wants=docker-compose@genai-ollama.service
Wants=docker-compose@genai-openwebui.service
Wants=docker-compose@genai-embedding.service
After=docker.service

[Install]
WantedBy=multi-user.target
```

**Usage:**

```bash
sudo systemctl enable docker-compose-genai.target
sudo systemctl start docker-compose-genai.target
```

## Auto-Detection Features

### Sudo Detection

`composectl` automatically detects when sudo is required:

```bash
# These work without manual sudo detection
composectl status panel       # No sudo needed
composectl logs database      # No sudo needed

# These automatically prompt or fail gracefully
composectl start panel        # Requires sudo, will prompt
composectl stop database      # Requires sudo, will prompt
```

### Service Name Completion

Tab completion (if bash-completion is installed):

```bash
composectl start gen<TAB>     # Completes to genai-*
composectl status pan<TAB>    # Completes to panel
```

## Integration with systemctl

`composectl` is a wrapper, so you can use systemctl directly:

**Equivalent Commands:**

```bash
# composectl                          # systemctl
composectl start panel                sudo systemctl start docker-compose@panel.service
composectl stop panel                 sudo systemctl stop docker-compose@panel.service
composectl restart panel              sudo systemctl restart docker-compose@panel.service
composectl status panel               systemctl status docker-compose@panel.service
composectl enable panel               sudo systemctl enable docker-compose@panel.service
composectl disable panel              sudo systemctl disable docker-compose@panel.service
composectl logs panel                 journalctl -u docker-compose@panel.service
composectl logs -f panel              journalctl -fu docker-compose@panel.service
composectl list                       systemctl list-units 'docker-compose@*'
```

**When to use systemctl:**

- Advanced systemctl features not wrapped by composectl
- Scripting with specific systemctl options
- Debugging systemd-specific issues

## Troubleshooting

### Service Won't Start

```bash
# Check detailed status
composectl status service-name

# View logs for errors
composectl logs -n 200 service-name

# Check dependencies
python3 /srv/compose/utils/systemd.py deps check service-name

# Verify dependencies are running
composectl status dependency-service

# Try manual start to see errors
cd /srv/compose/service-directory
compose up
```

### Service Starts But Containers Fail

```bash
# composectl reports service "active" but containers aren't running

# Check Docker logs directly
cd /srv/compose/service-directory
docker compose logs

# Check container status
docker compose ps

# Verify environment files
ls -la .env .env.local env/*.env*

# Try manual restart
compose down
compose up
```

### Logs Not Showing

```bash
# Check if service exists
composectl list | grep service-name

# Try journalctl directly
journalctl -u docker-compose@service-name.service

# Check service is actually running
composectl is-active service-name

# Verify systemd knows about service
systemctl list-units | grep docker-compose@service-name
```

### "Failed to Start" Error

```bash
# Check full status with error details
systemctl status docker-compose@service-name.service

# View systemd errors
journalctl -xeu docker-compose@service-name.service

# Common causes:
# 1. Environment file missing
ls -la /srv/compose/service-name/.env*

# 2. Network missing
docker network ls | grep required-network

# 3. Dependency not running
composectl status dependency-service

# 4. Permission issues
ls -la ${DATA_DIR}/service-name
```

### Service Enabled But Won't Start on Boot

```bash
# Verify enabled
composectl is-enabled service-name

# Check for dependency issues
python3 /srv/compose/utils/systemd.py deps check service-name

# Ensure dependencies are also enabled
composectl is-enabled dependency-service

# Check systemd ordering
systemctl show docker-compose@service-name.service | grep After

# Test boot sequence (safe reboot)
sudo reboot

# After reboot, check what started
composectl list
journalctl -b | grep docker-compose
```

## Best Practices

1. **Start dependencies first** - panel, database before applications
2. **Use composectl for daily ops** - Simpler than remembering systemctl syntax
3. **Enable critical services** - Ensure core services start on boot
4. **Check logs when troubleshooting** - First step for any issue
5. **Use batch operations** - Manage related services together
6. **Monitor with composectl list** - Quick overview of system state
7. **Test after changes** - Verify services still work after modifications

## Related Documentation

- [Systemd Integration](Systemd-Integration) - How systemd integration works
- [Installation and Deployment](Installation-and-Deployment) - Installing composectl
- [Docker Compose Wrapper](Docker-Compose-Wrapper) - Using the compose command
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## Quick Reference

### Essential Commands

```bash
# Service control (need sudo)
sudo composectl start <service>
sudo composectl stop <service>
sudo composectl restart <service>
sudo composectl enable <service>
sudo composectl disable <service>

# Status checks (no sudo)
composectl status <service>
composectl is-active <service>
composectl is-enabled <service>
composectl list

# Logs
composectl logs <service>
composectl logs -f <service>
composectl logs -n 100 <service>
composectl logs --since "1 hour ago" <service>
```

### Service Names

```
panel           # Traefik, Portainer, Homepage
database        # MongoDB, PostgreSQL, Qdrant
genai-ollama    # Ollama LLM engine
genai-openwebui # Open WebUI chat interface
genai-embedding # Text Embeddings Inference
genai-swarmui   # Stable Diffusion image generation
plex            # Plex Media Server + Tautulli
stash           # StashApp media server
```

---

**Next**: [Installation and Deployment](Installation-and-Deployment) - systemd.py usage →
