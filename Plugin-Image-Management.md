# Plugin: Image Management (docker img, docker imu)

Docker CLI plugins for listing and updating Docker images - `docker img` for organized image viewing and `docker imu` for bulk image updates.

## Overview

**Plugins**:

- `docker-img` - List images grouped by registry and repository
- `docker-imu` - Image Mass Update - pull updates for all local images

**Location**: `~/.docker/cli-plugins/` or `/srv/compose/docker/cli-plugins/`

## docker img - Image List

### Purpose

Display Docker images in a hierarchical, organized format grouped by registry and repository.

### Installation

```bash
sudo cp /srv/compose/docker/cli-plugins/docker-img ~/.docker/cli-plugins/
chmod +x ~/.docker/cli-plugins/docker-img
docker img --help
```

### Usage

```bash
# List all images (grouped)
docker img

# With options
docker img [options]
```

### Output Format

```
docker.io
=========
  nginx:
    abc123def456  50MB       latest
    xyz789abc012  52MB       alpine

  mongo:
    def456ghi789  700MB      8.2-noble

ghcr.io
=======
  user/project:
    ghi789jkl012  120MB      v1.0.0
    jkl012mno345  125MB      v1.1.0

localhost
=========
  custom-image:
    mno345pqr678  300MB      dev
```

**Benefits:**

- Easy to see which registries you're using
- Grouped repositories show version progression
- Quickly identify large images
- Spot duplicate or old images

### Compared to docker images

```bash
# Standard docker images
docker images
# Flat list, hard to see relationships

# docker img
docker img
# Hierarchical, organized by source
```

## docker imu - Image Mass Update

### Purpose

Pull updates for all local Docker images in parallel or sequentially.

### Installation

```bash
sudo cp /srv/compose/docker/cli-plugins/docker-imu ~/.docker/cli-plugins/
chmod +x ~/.docker/cli-plugins/docker-imu
docker imu --help
```

### Usage

```bash
# Update all images sequentially
docker imu

# Update in parallel (4 workers default)
docker imu --parallel

# Custom worker count
docker imu --parallel --workers 8

# Filter by name
docker imu --filter nginx

# Dry run (show what would update)
docker imu --dry-run
```

### Options

```
--parallel, -p        Enable parallel updates
--workers N, -w N     Number of parallel workers (default: 4)
--filter PATTERN      Only update images matching pattern
--dry-run            Show images that would be updated
-h, --help           Show help
```

### Features

#### Parallel Processing

```bash
# Sequential (one at a time)
docker imu
# Slower but less resource intensive

# Parallel (4 at once)
docker imu --parallel
# Faster for multiple images

# Parallel (8 at once)
docker imu --parallel --workers 8
# Very fast but high bandwidth usage
```

#### Filtering

```bash
# Update only nginx images
docker imu --filter nginx

# Update ollama images
docker imu --filter ollama

# Update images from specific registry
docker imu --filter ghcr.io
```

#### Progress Tracking

```
Updating Docker images...

[1/10] Pulling nginx:latest... ✓ Updated
[2/10] Pulling mongo:8.2-noble... ✓ Updated
[3/10] Pulling ollama:latest... ✓ Updated
[4/10] Pulling traefik:latest... ✗ Failed
[5/10] Pulling portainer:latest... ○ Unchanged
...

Summary:
Updated: 6
Unchanged: 3
Failed: 1
Total: 10
```

### Use Cases

#### Regular Maintenance

```bash
# Weekly update of all images
docker imu --parallel

# Check for updates without pulling
docker imu --dry-run
```

#### After Compose Changes

```bash
# Update images used by changed services
cd /srv/compose/genai/ollama
compose pull  # Update one service
# or
docker imu --filter ollama  # Update all ollama images
```

#### Batch Updates

```bash
# Update all AI/ML images
docker imu --filter "ollama|stable-diffusion|embeddings"

# Update all ghcr.io images
docker imu --filter ghcr.io
```

## Troubleshooting

### Plugins Not Found

```bash
# Check installation
ls -la ~/.docker/cli-plugins/docker-{img,imu}

# Ensure executable
chmod +x ~/.docker/cli-plugins/docker-{img,imu}

# Verify Docker sees them
docker --help | grep -E 'img|imu'
```

### docker imu Fails

**Rate Limiting:**

```
Error: rate limited by registry
```

Solution: Use `--parallel` with fewer workers or wait

**Network Issues:**

```
Error: connection timeout
```

Solution: Check internet connection, try sequential mode

**Permission Denied:**

```
Error: permission denied
```

Solution: Add user to docker group: `sudo usermod -aG docker $USER`

### Images Don't Update

**Already Latest:**

- Image may already be up to date
- Check registry for new versions
- Verify tag (e.g., `latest` vs specific version)

**Registry Unreachable:**

- Check registry status
- Verify credentials for private registries
- Test manual pull: `docker pull image:tag`

## Best Practices

1. **Use docker img regularly** - Review image inventory
2. **Run docker imu weekly** - Keep images updated
3. **Use --dry-run first** - See what would change
4. **Filter for specific updates** - Don't update everything unnecessarily
5. **Parallel for many images** - Faster but use appropriate worker count
6. **Sequential for slow connections** - More reliable
7. **Check disk space** - Images can be large

## Performance

### docker imu Performance

**Sequential:**

- 10 images: ~5-10 minutes
- Low bandwidth usage
- Reliable for slow connections

**Parallel (4 workers):**

- 10 images: ~2-3 minutes
- Moderate bandwidth usage
- Good balance

**Parallel (8 workers):**

- 10 images: ~1-2 minutes
- High bandwidth usage
- Best for fast connections

### Bandwidth Usage

Depends on image sizes:

- Small images (nginx, alpine): 5-50 MB
- Medium images (ubuntu, node): 100-200 MB
- Large images (AI models, databases): 500MB-6GB

## Related Documentation

- [Docker CLI Plugins](Docker-CLI-Plugins) - Plugin overview
- [Docker Configuration](Docker-Configuration) - Docker setup
- [Service Management](Service-Management) - Managing services

## Quick Reference

### docker img

```bash
# List all images (organized)
docker img
```

### docker imu

```bash
# Update all images (sequential)
docker imu

# Update all images (parallel)
docker imu --parallel

# Update with more workers
docker imu --parallel --workers 8

# Filter updates
docker imu --filter nginx
docker imu --filter ghcr.io

# Dry run
docker imu --dry-run
```

---

**Next**: [Plugin: Container Status](Plugin-Container-Status) - docker pps →
