# Docker Compose Wrapper

Enhanced `compose` command that simplifies Docker Compose operations with automatic environment file detection, sensible defaults, and improved usability.

## Overview

**Tool**: `compose` (installed at `/usr/local/bin/compose`)

The `compose` wrapper enhances standard Docker Compose with:

- Automatic `.env` and `.env.local` file loading
- Sensible defaults for common commands
- Hyphenated project name support
- Transparent passthrough for other commands

## Why Use the Wrapper?

### Without Wrapper (Manual Docker Compose)

```bash
# Must specify all .env files manually
cd /srv/compose/database
docker compose --env-file .env --env-file .env.local up -d --remove-orphans

# For services in subdirectories
cd /srv/compose/genai/ollama
docker compose --env-file .env --env-file .env.local --env-file ../../.env up -d

# Easy to forget .env.local (contains secrets!)
docker compose up -d  # ← Missing secrets!
```

### With Wrapper

```bash
# Automatically finds and loads all .env files
cd /srv/compose/database
compose up  # ← Much simpler!

# Works with subdirectories
cd /srv/compose/genai/ollama
compose up  # ← Handles inheritance automatically
```

## Command Enhancements

### Enhanced Commands

**`compose up`**

- Default: `docker compose up --remove-orphans --detach`
- Starts containers in background, removes orphaned containers

```bash
compose up
compose up service-name
```

**`compose down`**

- Default: `docker compose down --remove-orphans --volumes`
- Stops and removes containers, volumes, orphans

```bash
compose down
```

**`compose logs`**

- Default: `docker compose logs -f --tail=100`
- Follows last 100 lines

```bash
compose logs
compose logs service-name
```

**`compose ps`**

- Default: Pretty table format
- Shows names, status, ports

```bash
compose ps
```

**`compose build`**

- Default: `docker compose build --no-cache`
- Forces rebuild without cache

```bash
compose build
compose build service-name
```

**`compose exec`**

- Default: `/bin/bash` if no command specified
- Interactive shell access

```bash
compose exec service-name
compose exec service-name /bin/sh
compose exec service-name ls -la
```

**`compose pull`**

- Default: `docker compose pull --ignore-pull-failures`
- Continues even if some images fail

```bash
compose pull
```

**`compose restart`, `compose start`, `compose stop`**

- Standard operations, no modifications

```bash
compose restart service-name
compose start
compose stop service-name
```

### Passthrough Commands

All other Docker Compose commands pass through unchanged:

```bash
compose config        # View merged configuration
compose images        # List images
compose version       # Show version
compose create        # Create containers without starting
compose pause         # Pause services
compose unpause       # Unpause services
# ... and any other docker compose command
```

## Environment File Detection

### Automatic Loading

The wrapper automatically loads files in this order:

1. **Root `.env`** (if exists)
2. **Root `.env.local`** (if exists)
3. **`env/*.env` files** (loaded by compose.yaml `env_file:` directives)
4. **`env/*.env.local` files** (loaded by compose.yaml `env_file:` directives)

Later files override earlier ones for duplicate keys.

### Project Structure Support

**Single-level projects:**

```
/srv/compose/database/
├── .env           # Auto-loaded
├── .env.local     # Auto-loaded
├── compose.yml
└── env/
    ├── mongodb.env         # Loaded by compose.yml
    └── mongodb.env.local   # Loaded by compose.yml
```

**Nested projects:**

```
/srv/compose/genai/ollama/
├── .env           # Auto-loaded
├── .env.local     # Auto-loaded
├── compose.yml
└── env/
    └── ollama.env        # Loaded by compose.yml
```

## Hyphenated Project Names

The wrapper supports hyphenated project names for nested directories:

**Environment Variable:**

```bash
export COMPOSE_PROJECT=genai-ollama
```

**Mapping:**

- `genai-ollama` → `/srv/compose/genai/ollama`
- `genai-openwebui` → `/srv/compose/genai/openwebui`
- `genai-embedding` → `/srv/compose/genai/embedding`

**Usage:**

```bash
# In systemd service files
COMPOSE_PROJECT=genai-ollama compose up

# Or export and use
export COMPOSE_PROJECT=genai-ollama
cd /srv/compose/genai/ollama
compose up
```

## Configuration

### Environment Variables

**`COMPOSE_PROJECT`**

- Project name (supports hyphens)
- Maps hyphens to directory paths
- Example: `genai-ollama` → `genai/ollama`

**`COMPOSE_BASE`**

- Base directory for projects
- Default: current directory
- Example: `/srv/compose`

**`DOCKER_PG_FORMAT`**

- Build progress format
- Values: `auto`, `plain`, `tty`
- Example: `export DOCKER_PG_FORMAT=plain`

**`DOCKER_PS_FORMAT`**

- Override default ps format
- Uses Docker format strings
- Example: `export DOCKER_PS_FORMAT="table {{.Names}}\t{{.Status}}"`

## Usage Examples

### Basic Operations

```bash
cd /srv/compose/database

# Start services
compose up

# View logs
compose logs

# Check status
compose ps

# Stop services
compose down
```

### Service-Specific Operations

```bash
cd /srv/compose/database

# Start specific service
compose up mongodb

# View logs for one service
compose logs pgvector

# Restart specific service
compose restart qdrant

# Execute command in service
compose exec mongodb mongosh
compose exec pgvector psql -U postgres
```

### Development Workflow

```bash
cd /srv/compose/genai/ollama

# Edit configuration
nano .env.local

# Rebuild with changes
compose down
compose build
compose up

# Follow logs
compose logs

# Test service
compose exec ollama ollama list
```

### Troubleshooting

```bash
cd /srv/compose/panel

# View merged configuration
compose config

# Check environment variables
compose config | grep -i TRAEFIK

# Rebuild without cache
compose build

# Force recreate containers
compose up --force-recreate

# View all logs (not just last 100)
docker compose logs  # Use docker compose directly for no limits
```

## Integration with composectl

Use `compose` for manual operations, `composectl` for service management:

**compose - Project directory operations:**

```bash
cd /srv/compose/database
compose up     # Manual start
compose logs   # View logs
compose down   # Manual stop
```

**composectl - System-wide service management:**

```bash
sudo composectl start database    # Systemd-managed start
composectl status database        # Service status
composectl logs database          # Systemd logs
```

**When to use each:**

- **compose**: Development, testing, manual control, one-off commands
- **composectl**: Production, systemd integration, auto-start, dependencies

## Troubleshooting

### compose Command Not Found

```bash
# Check installation
which compose

# Should return: /usr/local/bin/compose

# If not found, reinstall
cd /srv/compose/utils
sudo python3 systemd.py install \
  --acme-domain yourdomain.com \
  --acme-email your@email.com
```

### Environment Variables Not Loading

```bash
# Check files exist
ls -la .env .env.local

# View what compose sees
compose config | less

# Check for syntax errors in .env files
cat .env
cat .env.local

# Variables not showing up?
# May be in env/*.env files (loaded by compose.yml)
ls -la env/
```

### Wrong Project Directory

```bash
# Verify current directory
pwd

# Should be a compose project directory with compose.yml
ls -la compose.yml

# Check project name
compose config | grep name:

# Explicit project name if needed
export COMPOSE_PROJECT=project-name
compose up
```

### Hyphenated Names Not Working

```bash
# Set project name explicitly
export COMPOSE_PROJECT=genai-ollama

# Verify directory structure
ls -la /srv/compose/genai/ollama

# Check compose resolves correctly
cd /srv/compose/genai/ollama
compose config | grep name:
```

### Services Don't Start

```bash
# Check for errors
compose up

# View full output (not detached)
docker compose up

# Check logs
compose logs

# Verify networks exist
docker network ls

# Check ports aren't in use
sudo netstat -tlnp | grep PORT_NUMBER
```

## Best Practices

1. **Use compose for local operations** - Quick testing and development
2. **Use composectl for production** - Systemd management with dependencies
3. **Always have .env.local** - Keep secrets separate from .env
4. **Check compose config** - View merged configuration before starting
5. **Follow logs during startup** - Catch issues early
6. **Use explicit service names** - Faster than starting all services
7. **Clean up with down** - Removes containers and volumes

## Related Documentation

- [Service Management](Service-Management) - Using composectl
- [Installation and Deployment](Installation-and-Deployment) - Installing compose
- [Configuration Management](Configuration-Management) - Environment files
- [Systemd Integration](Systemd-Integration) - How systemd works

## Quick Reference

### Enhanced Commands

```bash
compose up              # Start detached, remove orphans
compose down            # Stop, remove containers and volumes
compose logs            # Follow last 100 lines
compose ps              # Pretty table format
compose build           # Build without cache
compose exec SERVICE    # Interactive bash shell
compose pull            # Ignore pull failures
compose restart SERVICE # Restart service
```

### Passthrough Commands

```bash
compose config          # View configuration
compose images          # List images
compose version         # Show version
compose top             # View processes
compose port SERVICE N  # Show public port
```

### Environment Variables

```bash
COMPOSE_PROJECT=name    # Project name (hyphen support)
COMPOSE_BASE=/path      # Base directory
DOCKER_PG_FORMAT=plain  # Build progress format
DOCKER_PS_FORMAT="..."  # PS output format
```

### Common Workflows

```bash
# Start services
cd /srv/compose/project && compose up

# View logs
cd /srv/compose/project && compose logs

# Restart service
cd /srv/compose/project && compose restart service-name

# Stop all
cd /srv/compose/project && compose down

# Execute command
cd /srv/compose/project && compose exec service-name bash
```

---

**Next**: [Plugin: Network Bootstrap](Plugin-Network-Bootstrap) - docker nbs command →
