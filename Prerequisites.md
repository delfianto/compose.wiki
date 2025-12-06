# Prerequisites

Before installing this Docker Compose orchestration framework, ensure your system meets these requirements.

## Required Knowledge

This project assumes you have at least a basic understanding of:

- **Linux command-line interface** (CLI) operations
- **Docker and Docker Compose** fundamentals
- **Basic networking** concepts (ports, DNS, reverse proxies)
- **Text editing** in a terminal environment
- **File permissions** and system administration
- **systemd** service management basics

## Platform Support

### ✅ Supported Platforms
- **Linux with systemd** - Primary platform
  - Arch Linux (tested on kernel 6.17.9)
  - Ubuntu / Debian
  - RHEL / CentOS / Fedora
  - Any systemd-based Linux distribution

### ❓ Untested Platforms
- **macOS** - May work with modifications, systemd alternatives needed
- **Windows WSL** - Requires modifications, systemd support varies by WSL version

**Note**: The systemd integration is Linux-specific and essential for proper operation. Alternative service management solutions would be required for other platforms.

## System Requirements

### Minimum Requirements
- **OS**: Linux with systemd
- **CPU**: 4 cores (8+ recommended for AI/ML workloads)
- **RAM**: 8 GB (16+ GB recommended for AI/ML)
- **Storage**: 50 GB free (SSD recommended)
- **Network**: Stable internet connection

### Recommended for AI/ML Services
- **CPU**: 8+ cores
- **RAM**: 32+ GB
- **GPU**: NVIDIA GPU with 8+ GB VRAM
- **Storage**: 200+ GB SSD

## Required Software

### 1. Docker Engine

**Version**: 20.10 or higher

Install Docker Engine:
```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Arch Linux
sudo pacman -S docker

# Start and enable Docker
sudo systemctl start docker
sudo systemctl enable docker
```

### 2. Docker Compose V2

**Version**: 2.0 or higher (V2, not V1)

```bash
# Verify you have Compose V2 (should show version 2.x)
docker compose version

# If not installed, follow Docker's official installation guide
```

**Important**: This project requires Docker Compose V2 (the `docker compose` command, not `docker-compose`).

### 3. Python 3

**Version**: 3.11 or higher

```bash
# Check Python version
python3 --version

# Install Python 3 if needed
# Ubuntu/Debian
sudo apt install python3 python3-pip

# Arch Linux
sudo pacman -S python python-pip
```

### 4. Root/Sudo Access

You need root privileges to:
- Install systemd service units
- Manage system services
- Configure Docker daemon settings

## Optional Software

### NVIDIA GPU Support (Highly Recommended for AI/ML)

If you plan to use GPU acceleration for:
- AI/ML inference (Ollama, SwarmUI)
- Plex transcoding
- Qdrant vector indexing

Install the NVIDIA Container Toolkit:

```bash
# Add NVIDIA package repositories
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list

# Install nvidia-container-toolkit
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit

# Configure Docker daemon
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# Test GPU access
docker run --rm --gpus all nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi
```

See also: [NVIDIA Container Toolkit Installation Guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)

### Git

For cloning the repository:
```bash
# Ubuntu/Debian
sudo apt install git

# Arch Linux
sudo pacman -S git
```

## Network Requirements

### Domain Name (Required for SSL/TLS)

You need a domain name for SSL/TLS certificates. The framework uses:
- **Traefik** as reverse proxy
- **Let's Encrypt** for certificates
- **Cloudflare DNS** challenge for automation

Requirements:
- Domain registered with any registrar
- Domain using Cloudflare nameservers
- Cloudflare API token with DNS edit permissions

See: [Domain & SSL Setup](Domain-and-SSL-Setup)

### Ports

Ensure these ports are available on your host:

**Required**:
- `80` - HTTP (Traefik, redirects to HTTPS)
- `443` - HTTPS (Traefik)

**Optional** (for direct access):
- `27017` - MongoDB
- `5432` - PostgreSQL
- `6333` - Qdrant HTTP
- `6334` - Qdrant gRPC
- `8096` - Plex
- `9000` - Portainer

## Storage Requirements

### Base System
- `/srv/compose` - Project files (~100 MB)
- `/var/lib/docker` - Docker images and volumes (50+ GB recommended)

### Service Data
Configure `DATA_DIR` in your environment (default: `/mnt/data/compose`):
- AI/ML models - 50-200 GB depending on models
- Media libraries - Variable (depends on your media collection)
- Database data - 10-50 GB typical
- Application data - 5-10 GB

## User Permissions

### Docker Group

Add your user to the docker group for non-root Docker access:
```bash
sudo usermod -aG docker $USER
# Log out and back in for changes to take effect
```

**Note**: For systemd service management, you still need sudo/root access.

### User Namespace Remapping

This project uses Docker's user namespace remapping for security. The daemon configuration maps container users to unprivileged host users.

See `/srv/compose/docker/system/subuid` and `/srv/compose/docker/system/subgid` for user ID mappings.

## Verification Checklist

Before proceeding, verify:

- [ ] Linux system with systemd
- [ ] Docker Engine 20.10+ installed
- [ ] Docker Compose V2 installed
- [ ] Python 3.11+ installed
- [ ] Root/sudo access available
- [ ] (Optional) NVIDIA drivers and Container Toolkit installed
- [ ] Domain name with Cloudflare DNS
- [ ] Sufficient disk space (50+ GB free)
- [ ] Required ports available

## Next Steps

Once prerequisites are met:
1. Proceed to [Quick Start](Quick-Start)
2. Configure [Domain & SSL Setup](Domain-and-SSL-Setup)
3. Review [Configuration Management](Configuration-Management)

## Troubleshooting

### Docker Permission Denied
```bash
# Add user to docker group
sudo usermod -aG docker $USER
# Log out and back in
```

### Compose V1 vs V2
```bash
# V1 (old, NOT supported)
docker-compose version

# V2 (required)
docker compose version
```

If you only have V1, install Docker Compose V2:
```bash
# Follow: https://docs.docker.com/compose/install/
```

### systemd Not Found
This project **requires** systemd. If your distribution doesn't use systemd (e.g., Alpine, some containers), consider:
- Using a systemd-based distribution
- Implementing alternative service management
- Running services manually with Docker Compose

---

**Next**: [Quick Start Guide](Quick-Start) →
