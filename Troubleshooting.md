# Troubleshooting

Common issues and solutions for the Docker Compose orchestration framework.

## General Troubleshooting

### Check Service Status

```bash
# View service status
composectl status service-name

# List all services
composectl list

# Check logs
composectl logs -f service-name

# Check container status
docker ps -a
docker pps
```

### Restart Services

```bash
# Restart specific service
sudo composectl restart service-name

# Restart multiple services
sudo composectl restart panel database genai-ollama
```

## Service Won't Start

### Check Logs First

```bash
# View recent logs
composectl logs -n 200 service-name

# Follow logs in real-time
composectl logs -f service-name

# Check for errors
composectl logs service-name | grep -i error
```

### Common Causes

**1. Missing Networks**

```bash
# List networks
docker network ls

# Recreate networks
cd /srv/compose/docker
docker nbs -f networks.toml
```

**2. Missing Environment Files**

```bash
# Check files exist
ls -la /srv/compose/service/.env*

# Create if missing
cd /srv/compose/service
cp .env .env.local
nano .env.local
```

**3. Port Already in Use**

```bash
# Check what's using the port
sudo netstat -tlnp | grep PORT_NUMBER

# Stop conflicting service or change port
```

**4. Dependency Not Running**

```bash
# Check dependencies
python3 /srv/compose/utils/systemd.py deps list service-name

# Start dependencies first
sudo composectl start dependency-service
```

## Docker Issues

### Docker Daemon Not Running

```bash
# Check Docker status
sudo systemctl status docker

# Start Docker
sudo systemctl start docker

# Enable auto-start
sudo systemctl enable docker
```

### Permission Denied

```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Log out and back in
# Test: docker ps
```

### Out of Disk Space

```bash
# Check disk usage
df -h

# Clean up Docker
docker system prune -a --volumes

# Remove unused images
docker image prune -a

# Remove stopped containers
docker container prune
```

## Network Issues

### Network Not Found

```bash
# Create missing networks
cd /srv/compose/docker
docker nbs -f networks.toml

# Verify networks exist
docker network ls | grep -E 'proxy|database|genai'
```

### Network Connection Refused

```bash
# Check services are on same network
docker network inspect network-name

# Verify compose.yml has correct networks
cd /srv/compose/service
cat compose.yml | grep networks:
```

## SSL/TLS Certificate Issues

### Traefik Default Certificate

```bash
# Check Traefik logs
composectl logs panel | grep -i acme

# Verify Cloudflare API token
cat /srv/compose/panel/secret/cf_dns.secret

# Check DNS records
dig yourdomain.com

# Wait for DNS propagation (5-10 minutes)
# Restart Traefik
sudo composectl restart panel
```

### Certificate Validation Failed

Common causes:

- Invalid Cloudflare API token
- DNS not propagated
- Rate limit hit (use staging server)
- Firewall blocking DNS queries

## GPU Issues

### GPU Not Detected

```bash
# Check GPU on host
nvidia-smi

# Test GPU in Docker
docker smi

# Check NVIDIA Container Toolkit
which nvidia-container-runtime

# Restart Docker
sudo systemctl restart docker
```

### Out of VRAM

```bash
# Check GPU memory
nvidia-smi

# Solutions:
# 1. Use smaller models
# 2. Close other GPU services
# 3. Reduce batch sizes
# 4. Lower resolution/quality settings

# Stop GPU-heavy services
sudo composectl stop genai-swarmui
```

## Database Issues

### Connection Refused

```bash
# Check database is running
docker ps | grep -E 'mongodb|pgvector|qdrant'

# Check logs
composectl logs database | grep -i error

# Wait for initialization (first start takes longer)
sleep 30

# Test connection
# MongoDB:
docker exec mongodb mongosh --eval "db.runCommand({ping:1})"

# PostgreSQL:
docker exec pgvector pg_isready -U postgres
```

### Authentication Failed

```bash
# Verify passwords in env files
cat /srv/compose/database/env/mongodb.env.local
cat /srv/compose/database/env/pgvector.env.local

# Passwords must match connection strings
# Restart after changing passwords
sudo composectl restart database
```

## AI/ML Service Issues

### Ollama Model Not Found

```bash
# List downloaded models
docker exec ollama ollama list

# Pull model
docker exec ollama ollama pull llama2:7b

# Check disk space
df -h ${DATA_DIR}
```

### Slow Inference

```bash
# Verify GPU is being used
nvidia-smi

# Check if using CPU fallback
docker logs ollama | grep -i cpu

# Ensure GPU_ID is correct
cat /srv/compose/genai/ollama/.env.local | grep GPU_ID
```

### Service Crashes

```bash
# Check logs for out-of-memory
composectl logs service-name | grep -i "out of memory"

# Check VRAM usage
nvidia-smi

# Solutions:
# - Use smaller model
# - Reduce batch size
# - Close other GPU services
# - Add more RAM/VRAM
```

## Permission Issues

### Volume Permission Denied

```bash
# Check ownership
ls -la ${DATA_DIR}

# Fix ownership (use your UID/GID)
sudo chown -R 1000:1000 ${DATA_DIR}

# Verify UID/GID in .env.local match
cat .env.local | grep -E 'UID|GID'
```

### Config File Not Readable

```bash
# Check permissions
ls -la /srv/compose/service/

# Fix permissions
chmod 644 .env .env.local
chmod 600 secret/*
```

## Update Issues

### Image Pull Failed

```bash
# Check internet connection
ping -c 3 docker.io

# Check disk space
df -h

# Manual pull
docker pull image:tag

# Use docker imu
docker imu --filter image-name
```

### Service Doesn't Use New Image

```bash
# Stop service
sudo composectl stop service-name

# Remove old containers
cd /srv/compose/service
compose down

# Pull new image
compose pull

# Start with new image
sudo composectl start service-name
```

## Getting Help

### Gather Information

```bash
# Service status
composectl status service-name

# Recent logs (last 200 lines)
composectl logs -n 200 service-name

# System info
docker info
docker version

# GPU info (if applicable)
nvidia-smi
docker smi

# Network info
docker network ls
docker network inspect network-name

# Disk space
df -h
```

### Check Documentation

- Review relevant wiki pages for your service
- Check docker/README.md for plugin issues
- Check utils/README.md for systemd issues
- Check service-specific README in service directory

### Common Log Patterns

**Find errors:**

```bash
composectl logs service-name | grep -i error
```

**Find warnings:**

```bash
composectl logs service-name | grep -i warning
```

**Check startup:**

```bash
composectl logs service-name | head -n 50
```

**Check recent activity:**

```bash
composectl logs service-name | tail -n 100
```

## Quick Diagnostic Script

```bash
#!/bin/bash
# Quick health check

echo "=== Docker Status ==="
sudo systemctl status docker --no-pager

echo -e "\n=== Services Status ==="
composectl list

echo -e "\n=== Disk Space ==="
df -h | grep -E 'Filesystem|/srv|/mnt'

echo -e "\n=== Networks ==="
docker network ls | grep -E 'NAME|proxy|database|genai'

echo -e "\n=== GPU (if applicable) ==="
nvidia-smi --query-gpu=name,memory.used,memory.total --format=csv 2>/dev/null || echo "No GPU or nvidia-smi not found"

echo -e "\n=== Recent Errors ==="
sudo journalctl -u 'docker-compose@*' --since "1 hour ago" | grep -i error | tail -n 10
```

## Related Documentation

- [Service Management](Service-Management) - Managing services
- [Installation and Deployment](Installation-and-Deployment) - Setup issues
- [Docker Configuration](Docker-Configuration) - Docker setup
- Service-specific pages for detailed troubleshooting

---

**Next**: [Backup and Recovery](Backup-and-Recovery) - Data protection →
