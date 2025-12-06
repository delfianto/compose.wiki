This project includes some Docker CLI plugins that extend Docker's functionality with useful tools for image management, network setup, and checking for NVIDIA GPU support in your containers.

## Overview

All plugins are Python-based and integrate seamlessly with the `docker` command. Pardon me for the absurd command names...

> There are only two hard things in Computer Science: cache invalidation and naming things.
>
> -- Phil Karlton

### Available Plugins

| Plugin  | Command      | Purpose                                          |
| ------- | ------------ | ------------------------------------------------ |
| **nbs** | `docker nbs` | Bootstrap Docker networks from TOML config       |
| **img** | `docker img` | List images grouped by registry                  |
| **imu** | `docker imu` | Update all local images (parallel or sequential) |
| **pps** | `docker pps` | Enhanced container status (pretty ps)            |
| **smi** | `docker smi` | Check NVIDIA GPU availability                    |

## Installation

### Install All Plugins

```bash
# Copy plugins to Docker's plugin directory
mkdir -p ~/.docker/cli-plugins
cp /srv/compose/docker/cli-plugins/docker-* ~/.docker/cli-plugins/
cp /srv/compose/docker/cli-plugins/cli_helper.py ~/.docker/cli-plugins/

# Make executable
chmod +x ~/.docker/cli-plugins/docker-*
```

### Verify Installation

```bash
# Plugins should appear in docker help
docker --help

# Test individual plugin
docker nbs --help
docker img --help
```

## Plugin Documentation

### 1. docker nbs (Network Bootstrap)

Bootstrap Docker networks from configuration file.

**Usage:**

```bash
# Create networks from networks.toml
docker nbs -f /srv/compose/docker/networks.toml

# Dry run (preview without creating)
docker nbs -f networks.toml --dry-run

# Use default file (./networks.toml)
docker nbs
```

**Features:**

- Creates networks with custom subnets and gateways
- Handles existing networks gracefully (no errors)
- Supports internal/external network configuration
- Shows summary with labeled networks

**Example Output:**

```
Bootstrapping 5 network(s)...

✓ Created: proxy
✓ Created: metrics
⊘ Already exists: database
✓ Created: genai
✓ Created: auth

==================================================
Summary: 5/5 networks ready
==================================================

NAME         DRIVER    SCOPE     LABELS
proxy        bridge    local     description=Internet-facing services...
metrics      bridge    local     description=Monitoring stack
database     bridge    local     description=Data persistence layer
genai        bridge    local     description=AI/ML services
auth         bridge    local     description=Authentication services
```

**Configuration Format** (`networks.toml`):

```toml
[networks.proxy]
driver = "bridge"
internal = false
subnet = "172.20.0.0/24"
gateway = "172.20.0.1"
labels = { purpose = "proxy", description = "Internet-facing services" }
```

See: [Network Topology](Network-Topology) for network architecture details.

---

### 2. docker img (Image List)

List Docker images grouped by registry for better organization.

**Usage:**

```bash
docker img
```

**Example Output:**

```
docker.io
=========
  nginx:
    abc123def456  50MB       latest
    xyz789abc012  52MB       alpine

ghcr.io
=======
  ghcr.io/username/project:
    def456ghi789  120MB      v1.0.0
    ghi789jkl012  125MB      v1.1.0

gcr.io
======
  gcr.io/project/image:
    jkl012mno345  200MB      latest
```

**Benefits:**

- Organizes images by registry (docker.io, ghcr.io, gcr.io, etc.)
- Easier to find images from specific sources
- Cleaner output than `docker images`

---

### 3. docker imu (Image Update)

Pull updates for all local Docker images with parallel processing support.

**Usage:**

```bash
# Update all images sequentially
docker imu

# Update in parallel (4 workers)
docker imu --parallel

# Custom worker count
docker imu --parallel --workers 8

# Filter images by name
docker imu --filter nginx
docker imu --filter ghcr.io

# Dry run (show what would be updated)
docker imu --dry-run
```

**Options:**

- `-n`, `--dry-run` - Show images without pulling
- `-p`, `--parallel` - Pull images in parallel
- `-w`, `--workers N` - Number of parallel workers (default: 4)
- `-f`, `--filter` - Filter images by name substring

**Example Output:**

```
╔══════════════════════════════════════╗
║  Docker Image Update Tool            ║
╚══════════════════════════════════════╝

Found 15 image(s) to update

[1/15] Pulling nginx:latest...
  ✓ Already up to date

[2/15] Pulling postgres:16...
  ✓ Updated successfully

[3/15] Pulling ollama/ollama:latest...
  ✓ Updated successfully

...

========================================
Summary:
  Total images: 15
  Updated: 8
  Unchanged: 6
  Failed: 1
========================================
```

**Parallel Mode:**

```bash
docker imu --parallel --workers 4

Pulling images in parallel (max 4 concurrent)...

✓ [1/15] nginx:latest
✓ [2/15] postgres:16
✓ [3/15] mongodb:7
✓ [4/15] ollama/ollama:latest
...
```

**Use Cases:**

- Regular maintenance to keep images updated
- Bulk update before deploying new services
- Check for security updates

---

### 4. docker pps (Pretty PS)

Enhanced `docker ps` with brief and verbose output formats.

**Usage:**

```bash
# Brief table format (default)
docker pps
docker pps --brief

# Verbose detailed format
docker pps --verbose
docker pps -v

# Verbose for specific container
docker pps -v traefik

# Show only running containers
docker pps --running
```

**Brief Format** (default):

```
NAMES              ID            IMAGE                    STATUS              PORTS
traefik            a1b2c3d4e5f6  traefik:v3.0            Up 2 hours          0.0.0.0:80->80/tcp...
portainer          b2c3d4e5f6g7  portainer/portainer-ce  Up 2 hours          9000/tcp
homepage           c3d4e5f6g7h8  ghcr.io/homepage        Up 2 hours          3000/tcp
```

**Verbose Format** (-v):

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Container Information:
  Name: traefik
  ID: a1b2c3d4e5f6
  Image: traefik:v3.0
  Command: /entrypoint.sh traefik --api.insecure=true
  Status: Up 2 hours
  Created: 2024-12-01 10:30:00
  Running For: 2 hours ago
  Ports: 0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp
  Networks: proxy
  Size: 150MB (virtual 200MB)
  Mounts:
    • /var/run/docker.sock:/var/run/docker.sock:ro
    • /srv/compose/panel/data/traefik:/data:rw
  Labels:
    • com.docker.compose.project=panel
    • com.docker.compose.service=traefik
    • traefik.enable=true
```

**Options:**

- `-b`, `--brief` - Brief table format (default)
- `-v`, `--verbose` - Detailed verbose format
- `--running` - Show only running containers (exclude stopped)
- `[container]` - Filter by container name (with -v only)

**Use Cases:**

- Quick container overview with `docker pps`
- Deep dive into container config with `docker pps -v traefik`
- Check mounts, labels, and full commands
- Troubleshoot container configuration

---

### 5. docker smi (System Management Interface)

Check NVIDIA GPU availability and configuration for Docker containers.

**Usage:**

```bash
docker smi
```

**Example Output:**

```
--- Docker SMI - NVIDIA GPU Checker ---

[1/3] Checking Docker daemon...
✓ Docker daemon is running

[2/3] Checking NVIDIA Container Toolkit...
✓ NVIDIA runtime detected in Docker runtimes
✓ nvidia-container-toolkit binary found
✓ nvidia-container-runtime found

[3/3] Testing GPU availability with NVIDIA CUDA container...
Running: docker run --rm --gpus all nvidia/cuda:13.0.2-base-ubuntu24.04 nvidia-smi

+-----------------------------------------------------------------------------+
| NVIDIA-SMI 535.54.03    Driver Version: 535.54.03    CUDA Version: 12.2   |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  NVIDIA GeForce ...  Off  | 00000000:01:00.0  On |                  N/A |
| 30%   45C    P0    50W / 250W |   1024MiB / 12288MiB |      5%      Default |
+-------------------------------+----------------------+----------------------+

✓ GPU detection successful!
```

**What It Checks:**

1. **Docker daemon accessibility**
2. **NVIDIA Container Toolkit installation**:
    - Runtime detected in `docker info`
    - `nvidia-container-toolkit` binary
    - `nvidia-container-runtime` binary
3. **GPU availability** by running `nvidia-smi` in test container

**Troubleshooting Output:**

```
[1/3] Checking Docker daemon...
✗ Docker daemon is not accessible

[2/3] Checking NVIDIA Container Toolkit...
✗ NVIDIA Container Toolkit not detected
Install it from: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html

[3/3] Testing GPU availability...
✗ Failed to access GPUs in container
Troubleshooting tips:
  1. Ensure NVIDIA drivers are installed on the host
  2. Verify nvidia-container-toolkit is properly configured
  3. Try: sudo systemctl restart docker
  4. Check Docker daemon configuration in /etc/docker/daemon.json
```

**Use Cases:**

- Verify GPU setup after initial installation
- Troubleshoot GPU access issues
- Check NVIDIA runtime configuration
- Test before deploying GPU-dependent services (Ollama, SwarmUI, Plex)

---

## Common Workflows

### Initial Setup

```bash
# 1. Bootstrap networks
cd /srv/compose/docker
docker nbs -f networks.toml

# 2. Check GPU availability (if using AI/ML services)
docker smi

# 3. Pull required images
docker pull traefik:v3.0
docker pull portainer/portainer-ce:latest
```

### Maintenance

```bash
# 1. Update all images
docker imu --parallel

# 2. Check running containers
docker pps

# 3. View specific container details
docker pps -v traefik
```

### Troubleshooting

```bash
# Check GPU access
docker smi

# View all containers (including stopped)
docker pps -v

# List images by registry
docker img

# Verify networks
docker network ls
docker nbs --dry-run
```

## Plugin Development

### Location

All plugins are in `/srv/compose/docker/cli-plugins/`:

```
cli-plugins/
├── cli_helper.py       # Shared utilities
├── docker-nbs          # Network bootstrap
├── docker-img          # Image listing
├── docker-imu          # Image updates
├── docker-pps          # Pretty ps
└── docker-smi          # GPU checker
```

### Adding Custom Plugins

1. Create new plugin file: `docker-mycommand`
2. Add shebang: `#!/usr/bin/env python3`
3. Import helper: `import cli_helper as cli`
4. Implement plugin metadata handler
5. Make executable: `chmod +x docker-mycommand`
6. Copy to `~/.docker/cli-plugins/`

See existing plugins for examples.

## Troubleshooting

### Plugin Not Found

**Issue**: `docker mycommand` not recognized

**Solutions:**

```bash
# Check plugin location
ls -la ~/.docker/cli-plugins/

# Verify executable permission
chmod +x ~/.docker/cli-plugins/docker-*

# Verify naming (must start with "docker-")
ls ~/.docker/cli-plugins/docker-*

# Check Docker recognizes plugins
docker --help
```

### Import Error (cli_helper)

**Issue**: `ModuleNotFoundError: No module named 'cli_helper'`

**Solution:**

```bash
# Copy helper module
cp /srv/compose/docker/cli-plugins/cli_helper.py ~/.docker/cli-plugins/
```

### Python Version Issues

**Issue**: Plugins fail with syntax errors

**Solution:**

```bash
# Check Python version (needs 3.11+)
python3 --version

# Update Python or use explicit version
python3.11 ~/.docker/cli-plugins/docker-nbs
```

---

**Related:**

- [Docker Configuration](Docker-Configuration) - Daemon and client setup
- [Network Topology](Network-Topology) - Network architecture
- [Installation & Deployment](Installation-and-Deployment) - System setup
