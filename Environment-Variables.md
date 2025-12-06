# Environment Variables

Complete reference of environment variables used across the Docker Compose orchestration framework.

## Global Environment Variables

Set in `/etc/systemd/system/docker-compose.env` (systemd) or shell environment.

### System Paths

**DOCKER_DATA_DIR**

- Description: Base directory for application data
- Default: `/srv/appdata`
- Usage: Where services store persistent data
- Example: `/mnt/storage/appdata`

**DOCKER_PROJ_DIR**

- Description: Base directory for compose projects
- Default: `/srv/compose`
- Usage: Where compose.yml files are located
- Example: `/opt/docker-compose`

### SSL/TLS Configuration

**TRAEFIK_ACME_DOMAIN**

- Description: Primary domain for SSL certificates
- Required: Yes
- Usage: Let's Encrypt certificate generation
- Example: `homelab.example.com`

**TRAEFIK_ACME_EMAIL**

- Description: Email for certificate notifications
- Required: Yes
- Usage: Let's Encrypt expiration notices
- Example: `admin@example.com`

**TRAEFIK_ACME_SERVER**

- Description: ACME server URL
- Default: Let's Encrypt production
- Usage: Certificate authority endpoint
- Staging: `https://acme-staging-v02.api.letsencrypt.org/directory`

## Service-Level Variables

Common across most services in `.env` or `.env.local`.

### User/Group IDs

**UID**

- Description: User ID for file ownership
- Default: 1000
- Usage: Container file permissions
- Find yours: `id -u`

**GID**

- Description: Group ID for file ownership
- Default: 1000
- Usage: Container file permissions
- Find yours: `id -g`

### GPU Configuration

**GPU_ID**

- Description: NVIDIA GPU device ID
- Default: 0
- Usage: Which GPU to use (0, 1, 2, etc.)
- Find GPUs: `nvidia-smi -L`

### Directory Paths

**DATA_DIR**

- Description: Service data directory
- Default: `${DOCKER_DATA_DIR}` or `/srv/appdata`
- Usage: Where this service stores data
- Per-service override possible

**PROJ_DIR**

- Description: Project directory
- Default: `${DOCKER_PROJ_DIR}/service` or `/srv/compose/service`
- Usage: Where compose.yml is located

---

**Next**: [Port Reference](Port-Reference) - Service ports →
