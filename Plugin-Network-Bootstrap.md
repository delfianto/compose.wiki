# Plugin: Network Bootstrap (docker nbs)

Docker CLI plugin for bootstrapping isolated Docker networks from a TOML configuration file - creating the network infrastructure for the orchestration framework.

## Overview

**Plugin**: `docker-nbs` (Network Bootstrap)  
**Location**: `~/.docker/cli-plugins/docker-nbs` or `/srv/compose/docker/cli-plugins/docker-nbs`

The `docker nbs` command creates Docker networks from `networks.toml`, establishing the isolated network topology required by the compose services.

## Installation

```bash
# Install plugin
sudo cp /srv/compose/docker/cli-plugins/docker-nbs ~/.docker/cli-plugins/
chmod +x ~/.docker/cli-plugins/docker-nbs

# Verify installation
docker nbs --help
```

## Configuration File

**File**: `/srv/compose/docker/networks.toml`

```toml
[networks.proxy]
subnet = "172.20.0.0/24"
gateway = "172.20.0.1"
internal = false
labels = { purpose = "reverse-proxy", managed-by = "compose-orchestration" }

[networks.database]
subnet = "172.22.0.0/24"
gateway = "172.22.0.1"
internal = true
labels = { purpose = "data-persistence", managed-by = "compose-orchestration" }

# ... more networks
```

**Fields:**

- `subnet` - Network CIDR (e.g., 172.20.0.0/24)
- `gateway` - Gateway IP address
- `internal` - If true, no external internet access
- `labels` - Key-value metadata

## Networks Defined

| Network  | Subnet        | Purpose                   | Internal |
| -------- | ------------- | ------------------------- | -------- |
| proxy    | 172.20.0.0/24 | Internet-facing (Traefik) | No       |
| metrics  | 172.21.0.0/24 | Monitoring stack          | Yes      |
| database | 172.22.0.0/24 | Data persistence          | Yes      |
| genai    | 172.23.0.0/24 | AI/ML services            | Yes      |
| auth     | 172.24.0.0/24 | Authentication            | Yes      |

## Usage

### Basic Usage

```bash
# Create networks from default config
cd /srv/compose/docker
docker nbs

# Use custom config file
docker nbs -f /path/to/networks.toml

# Dry run (show what would be created)
docker nbs --dry-run
```

### Options

```
-f, --file PATH      Configuration file (default: ./networks.toml)
--dry-run            Show actions without executing
-h, --help           Show help message
```

## Features

### Network Creation

- Creates networks with specified subnets and gateways
- Sets internal flag for isolated networks
- Applies labels for metadata
- Handles existing networks gracefully

### Error Handling

- Skips networks that already exist
- Shows warnings for conflicts
- Validates TOML syntax before processing
- Reports creation status per network

### Output

```
Creating Docker networks from networks.toml...

Creating network: proxy (172.20.0.0/24, gateway: 172.20.0.1)
✓ proxy created successfully

Creating network: database (172.22.0.0/24, gateway: 172.22.0.1)
✓ database created successfully

Network creation complete!
Networks created with labels: managed-by=compose-orchestration
```

## Verification

```bash
# List networks
docker network ls

# Inspect network
docker network inspect proxy

# Check labels
docker network inspect proxy | grep -A5 Labels
```

## Troubleshooting

### Plugin Not Found

```bash
# Check plugin location
ls -la ~/.docker/cli-plugins/docker-nbs

# Ensure executable
chmod +x ~/.docker/cli-plugins/docker-nbs

# Verify Docker sees it
docker --help | grep nbs
```

### Network Already Exists

```
Warning: network 'proxy' already exists, skipping
```

**Solutions:**

- Leave existing network if working correctly
- Remove and recreate: `docker network rm proxy && docker nbs`
- Check for containers using network: `docker network inspect proxy`

### TOML Parse Error

```bash
# Validate TOML syntax
python3 -c "import tomllib; tomllib.load(open('networks.toml', 'rb'))"

# Check for common issues:
# - Missing quotes around strings
# - Incorrect indentation
# - Missing sections
```

### Subnet Conflict

```
Error: subnet 172.20.0.0/24 overlaps with existing network
```

**Solutions:**

- Use different subnet in networks.toml
- Remove conflicting network: `docker network rm conflicting-network`
- Check existing subnets: `docker network ls --format '{{.Name}}: {{.Subnet}}'`

## Related Documentation

- [Network Topology](Network-Topology) - Network architecture overview
- [Docker Configuration](Docker-Configuration) - Docker daemon and client setup
- [Docker CLI Plugins](Docker-CLI-Plugins) - Plugin overview

## Quick Reference

```bash
# Create networks
cd /srv/compose/docker
docker nbs

# Custom config
docker nbs -f /path/to/config.toml

# Dry run
docker nbs --dry-run

# Verify
docker network ls
docker network inspect proxy
```

---

**Next**: [Plugin: Image Management](Plugin-Image-Management) - docker img, imu →
