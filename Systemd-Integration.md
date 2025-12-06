# Systemd Integration

A comprehensive systemd-based management system for Docker Compose projects that solves Docker's unreliable container auto-start mechanisms through proper dependency management and service orchestration.

## The Problem: Why Docker Auto-Start is Unreliable

Docker's built-in restart policies (`restart: always`, `restart: unless-stopped`) have fundamental issues that make them unsuitable for production deployments.

### Race Conditions at Boot

When containers start automatically at system boot:

- Database containers may not be fully initialized when dependent applications start
- Docker networks might not be ready when containers try to bind to them
- Services fail health checks due to unavailable dependencies
- No guaranteed ordering between interdependent services

### No Dependency Management

Docker Compose's `depends_on` directive only ensures containers start in order, not that services are ready:

- A database container may be "running" but not accepting connections
- Application containers crash before dependencies are fully initialized
- Manual intervention required to restart failed services
- Complex workarounds needed for proper orchestration

### Restart Policy Inconsistencies

The `always` and `unless-stopped` policies frequently fail:

- Services give up after successive failures
- No exponential backoff or smart retry logic
- Containers may not restart after host reboots
- Difficult to diagnose why services didn't start

## The Solution: Systemd-Managed Compose

This toolkit provides a robust, production-grade solution using systemd's battle-tested service management:

- ✅ **Explicit dependency chains** with proper ordering (Requires/Wants/After)
- ✅ **Reliable restart behavior** via systemd's proven restart policies
- ✅ **Integration with journalctl** for centralized logging and diagnostics
- ✅ **Fine-grained per-service control** (start, stop, enable, disable)
- ✅ **Boot-time orchestration** with guaranteed startup order
- ✅ **Health monitoring** and automatic recovery

## How It Works

### Template-Based Service Units

The framework uses a systemd template unit file (`docker-compose@.service`) that can be instantiated for any Docker Compose project:

```ini
[Unit]
Description=Docker Compose for %i
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
EnvironmentFile=/etc/systemd/system/docker-compose.env
WorkingDirectory=/srv/compose/%i
ExecStart=/usr/local/bin/compose up
ExecStop=/usr/local/bin/compose down
TimeoutStartSec=5min

[Install]
WantedBy=multi-user.target
```

### Service Naming Convention

Service instances map to project directories using a simple convention:

- `docker-compose@panel.service` → `/srv/compose/panel`
- `docker-compose@database.service` → `/srv/compose/database`
- `docker-compose@genai-ollama.service` → `/srv/compose/genai/ollama`

Hyphens in service names are automatically converted to directory paths.

### Dependency Management

Dependencies are configured using systemd drop-in files stored in:

```
/etc/systemd/system/docker-compose@<service>.service.d/dependencies.conf
```

Example dependency configuration:

```ini
[Unit]
Requires=docker-compose@database.service
Wants=docker-compose@panel.service
After=docker-compose@database.service
After=docker-compose@panel.service
```

**Dependency Types:**

- **Requires** - Hard dependency (service won't start if dependency fails)
- **Wants** - Soft dependency (service starts even if dependency fails)
- **After** - Ordering (wait for dependency to start before starting this service)

## Components

### 1. compose - Enhanced Docker Compose Wrapper

**Location**: `/usr/local/bin/compose`

Python wrapper providing intelligent defaults and automatic environment file discovery:

**Features:**

- Automatic `.env` and `.env.local` file loading
- Sensible command defaults (e.g., `up` adds `--remove-orphans --detach`)
- Hyphenated path support (`genai-ollama` → `genai/ollama`)
- Transparent command execution with proper error handling

**Common Commands:**

```bash
compose up          # Start with defaults
compose down        # Stop with cleanup
compose logs        # Follow last 100 lines
compose ps          # Pretty table format
compose restart     # Restart services
```

See: [Docker Compose Wrapper](Docker-Compose-Wrapper)

### 2. composectl - Systemd Service Controller

**Location**: `/usr/local/bin/composectl`

Systemctl wrapper that simplifies management of `docker-compose@` services.

**Service Control Commands:**

```bash
sudo composectl start <service>      # Start service
sudo composectl stop <service>       # Stop service
sudo composectl restart <service>    # Restart service
sudo composectl enable <service>     # Enable at boot
sudo composectl disable <service>    # Disable at boot
```

**Status Commands (no sudo needed):**

```bash
composectl status <service>          # Show status
composectl is-active <service>       # Check if running
composectl is-enabled <service>      # Check if enabled
composectl list                      # List all services
```

**Log Viewing:**

```bash
composectl logs <service>                    # View logs
composectl logs -f <service>                 # Follow logs
composectl logs -n 50 <service>              # Last 50 lines
composectl logs --since "1 hour ago" <service>
```

See: [Service Management](Service-Management)

### 3. systemd.py - Installation & Dependency Manager

**Location**: `/srv/compose/utils/systemd.py`

Main installer script for deploying the systemd integration framework.

**Installation:**

```bash
sudo python3 systemd.py install \
  --acme-domain example.com \
  --acme-email admin@example.com \
  [--data-base-dir /srv/appdata] \
  [--proj-base-dir /srv/compose]
```

**Dependency Management:**

```bash
# Add hard dependency (requires)
sudo python3 systemd.py deps add genai-openwebui database requires

# Add soft dependency (wants)
sudo python3 systemd.py deps add genai-openwebui panel wants

# List dependencies
python3 systemd.py deps list genai-openwebui

# Check full dependency chain
python3 systemd.py deps check genai-openwebui

# Remove dependency
sudo python3 systemd.py deps remove genai-openwebui database
```

See: [Installation and Deployment](Installation-and-Deployment)

### 4. Global Environment Configuration

**File**: `/etc/systemd/system/docker-compose.env`

Global environment variables inherited by all Docker Compose services:

```bash
DOCKER_DATA_DIR=/srv/appdata          # Application data directory
DOCKER_PROJ_DIR=/srv/compose          # Compose projects directory
TRAEFIK_ACME_DOMAIN=yourdomain.com    # Primary domain for SSL
TRAEFIK_ACME_EMAIL=your@email.com     # Email for certificate notifications
TRAEFIK_ACME_SERVER=https://...       # ACME server URL
```

## Dependency Chain Example

When starting `genai-openwebui`:

1. **Systemd checks dependencies** defined in drop-in file
2. **Starts `database` service first**, waits for containers to be running
3. **Starts `genai-ollama` service**, waits for completion
4. **Starts `genai-openwebui` service**, all dependencies are ready
5. **All services supervised** with automatic restart on failure

Visual dependency tree:

```
genai-openwebui
├── Requires: database
│   └── (MongoDB, PostgreSQL, Qdrant running)
├── Requires: genai-ollama
│   └── (Ollama API ready)
└── Wants: panel
    └── (Traefik routing configured)
```

## Installation

See: [Installation and Deployment](Installation-and-Deployment) for complete installation instructions.

**Quick Install:**

```bash
cd /srv/compose/utils
sudo python3 systemd.py install \
  --acme-domain yourdomain.com \
  --acme-email your@email.com
```

This installs:

- `/usr/local/bin/compose` - Compose wrapper
- `/usr/local/bin/composectl` - Service controller
- `/etc/systemd/system/docker-compose@.service` - Systemd template
- `/etc/systemd/system/docker-compose.env` - Global environment

## Usage Examples

### Basic Service Management

```bash
# Start services with dependencies
sudo composectl start genai-openwebui

# Check what's running
composectl list

# View logs
composectl logs -f genai-openwebui

# Restart a service
sudo composectl restart database

# Enable auto-start on boot
sudo composectl enable panel database genai-ollama
```

### Managing Dependencies

```bash
# Add database dependency to openwebui
sudo python3 systemd.py deps add genai-openwebui database requires

# Add optional panel dependency
sudo python3 systemd.py deps add genai-openwebui panel wants

# Verify dependency chain
python3 systemd.py deps check genai-openwebui

# Output shows full dependency tree
```

### Boot-Time Startup

```bash
# Enable services for automatic startup
sudo composectl enable panel database genai-ollama genai-openwebui

# Reboot and verify
sudo reboot

# After reboot, check status
composectl status panel database genai-ollama genai-openwebui
```

## Advantages Over Docker Native

| Feature                      | Docker `restart: always` | Systemd-managed         |
| ---------------------------- | ------------------------ | ----------------------- |
| Dependency ordering          | ❌ No                    | ✅ Yes                  |
| Wait for dependencies ready  | ❌ No                    | ✅ Yes                  |
| Reliable after reboot        | ⚠️ Inconsistent          | ✅ Reliable             |
| Single point of failure      | ❌ Docker daemon         | ✅ Systemd recovery     |
| Centralized logging          | ⚠️ Limited               | ✅ journalctl           |
| Fine-grained restart control | ⚠️ Limited               | ✅ Per-service policies |
| Startup timeout              | ❌ No                    | ✅ Configurable         |
| Health check restart         | ❌ Manual workaround     | ✅ Via restart policies |
| Boot-time orchestration      | ❌ No                    | ✅ Yes                  |

## Troubleshooting

### Service Fails to Start

```bash
# Check service status
sudo composectl status project

# View detailed logs
composectl logs -n 100 project

# Check dependencies
python3 systemd.py deps check project

# Verify dependency services are running
composectl list
```

### Dependency Issues

```bash
# List configured dependencies
python3 systemd.py deps list project

# Check drop-in configuration
cat /etc/systemd/system/docker-compose@project.service.d/dependencies.conf

# Reload after manual changes
sudo systemctl daemon-reload
```

### Installation Problems

```bash
# Check installation status
python3 systemd.py check-status

# Verify installed files
ls -l /usr/local/bin/{compose,composectl}
ls -l /etc/systemd/system/docker-compose@.service
cat /etc/systemd/system/docker-compose.env
```

## Best Practices

1. **Define all dependencies explicitly** - Prevents race conditions and startup failures
2. **Use `requires` for critical dependencies** - Databases, APIs that must be available
3. **Use `wants` for optional services** - Monitoring, logging, sidecars
4. **Test dependency chains** - Use `deps check` to verify relationships
5. **Monitor logs during first boot** - Watch service startup with `composectl logs -f`
6. **Document dependencies** - Keep notes on why dependencies exist
7. **Enable incrementally** - Start with core services, add more gradually

## Migration from Docker Auto-Restart

To migrate existing Docker Compose projects:

1. **Audit current setup**: `docker ps -a --filter "restart-policy=always"`
2. **Map dependencies** between services (which services depend on which)
3. **Set `restart: "no"`** in all compose files (disable Docker's restart)
4. **Run installer** with your configuration
5. **Enable services** one by one: `sudo composectl enable <service>`
6. **Add dependencies** using `systemd.py deps add`
7. **Test full system reboot** to verify startup order

## Related Documentation

- [Service Management](Service-Management) - Using composectl
- [Installation and Deployment](Installation-and-Deployment) - systemd.py usage
- [Docker Compose Wrapper](Docker-Compose-Wrapper) - compose command details
- [Troubleshooting](Troubleshooting) - Common issues and solutions

---

**Next**: [Service Management](Service-Management) - Learn to manage services with composectl →
