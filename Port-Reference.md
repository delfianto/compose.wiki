# Port Reference

Complete reference of all ports used by services in the Docker Compose orchestration framework.

## External Ports (Host Exposed)

These ports are exposed on the host machine and accessible from outside:

| Port            | Protocol | Service | Purpose                   | Access Level  |
| --------------- | -------- | ------- | ------------------------- | ------------- |
| **80**          | TCP      | Traefik | HTTP (redirects to HTTPS) | Public        |
| **443**         | TCP      | Traefik | HTTPS (SSL/TLS)           | Public        |
| **8080**        | TCP      | Traefik | Dashboard (if enabled)    | Internal only |
| **32400**       | TCP      | Plex    | Main web interface        | Public/LAN    |
| **1900**        | UDP      | Plex    | DLNA discovery            | LAN only      |
| **3005**        | TCP      | Plex    | Companion remote          | LAN only      |
| **5353**        | UDP      | Plex    | Bonjour/Avahi discovery   | LAN only      |
| **8324**        | TCP      | Plex    | Roku control              | LAN only      |
| **32410-32414** | UDP      | Plex    | GDM network discovery     | LAN only      |

## Internal Ports (Container-to-Container)

These ports are only accessible within Docker networks:

### Core Infrastructure (proxy network)

| Port | Service   | Purpose       | Network |
| ---- | --------- | ------------- | ------- |
| 80   | Traefik   | HTTP routing  | proxy   |
| 443  | Traefik   | HTTPS routing | proxy   |
| 8080 | Traefik   | Dashboard/API | proxy   |
| 9000 | Portainer | Web UI        | proxy   |
| 8000 | Portainer | Edge agent    | proxy   |
| 3000 | Homepage  | Dashboard     | proxy   |

### Database Stack (database network)

| Port  | Service    | Purpose         | Network         |
| ----- | ---------- | --------------- | --------------- |
| 27017 | MongoDB    | Database server | database        |
| 5432  | PostgreSQL | Database server | database        |
| 6333  | Qdrant     | HTTP API        | database, genai |
| 6334  | Qdrant     | gRPC API        | database, genai |

### AI/ML Services (genai network)

| Port  | Service         | Purpose       | Network      |
| ----- | --------------- | ------------- | ------------ |
| 11434 | Ollama          | LLM API       | genai        |
| 8080  | Open WebUI      | Web interface | genai, proxy |
| 3000  | LibreChat       | Web interface | genai, proxy |
| 8080  | Text Embeddings | Embedding API | genai        |
| 7801  | SwarmUI         | Web interface | genai, proxy |
| 3000  | RisuAI          | Web interface | genai, proxy |

### Media Services

| Port  | Service  | Purpose       | Network |
| ----- | -------- | ------------- | ------- |
| 32400 | Plex     | Web interface | proxy   |
| 8181  | Tautulli | Web interface | proxy   |
| 9999  | StashApp | Web interface | proxy   |

## Port Conflicts

### Common Conflicts

**Port 3000** - Used by multiple services:

- Homepage
- LibreChat
- RisuAI

**Solution**: Services on separate networks or mapped to different host ports.

**Port 8080** - Used by multiple services:

- Traefik Dashboard
- Open WebUI
- Text Embeddings

**Solution**: Only Traefik exposed, others internal only.

### Checking Port Usage

```bash
# Check what's listening on a port
sudo netstat -tulpn | grep :80
sudo ss -tulpn | grep :443

# Check Docker port mappings
docker ps --format "table {{.Names}}\t{{.Ports}}"

# Or use the custom plugin
docker pps
```

## Port Forwarding (Router/Firewall)

For external access, forward these ports from your router:

**Minimal Setup** (recommended):

- **80** → Server IP:80 (HTTP, redirects to HTTPS)
- **443** → Server IP:443 (HTTPS, all services)

**Plex Direct Access** (optional):

- **32400** → Server IP:32400 (Plex direct)

**Security Note**: With Traefik + Cloudflare DNS, you don't need to forward any ports!

## Service URL Mapping

### Via Traefik (HTTPS)

All services accessible via subdomains through Traefik:

| URL                              | Service           | Internal Port |
| -------------------------------- | ----------------- | ------------- |
| https://yourdomain.com           | Homepage          | 3000          |
| https://traefik.yourdomain.com   | Traefik Dashboard | 8080          |
| https://portainer.yourdomain.com | Portainer         | 9000          |
| https://openwebui.yourdomain.com | Open WebUI        | 8080          |
| https://chat.yourdomain.com      | LibreChat         | 3000          |
| https://swarm.yourdomain.com     | SwarmUI           | 7801          |
| https://risu.yourdomain.com      | RisuAI            | 3000          |
| https://qdrant.yourdomain.com    | Qdrant            | 6333          |
| https://plex.yourdomain.com      | Plex              | 32400         |
| https://tautulli.yourdomain.com  | Tautulli          | 8181          |
| https://stash.yourdomain.com     | StashApp          | 9999          |

### Direct Access (Internal Network)

Access services directly via IP:port:

```
http://server-ip:9000        # Portainer
http://server-ip:3000        # Homepage
http://server-ip:32400/web   # Plex
```

## API Endpoints

### Database APIs

```bash
# MongoDB
mongodb://server-ip:27017

# PostgreSQL
postgresql://server-ip:5432/dbname

# Qdrant HTTP
http://server-ip:6333/collections

# Qdrant gRPC
grpc://server-ip:6334
```

### AI/ML APIs

```bash
# Ollama
http://server-ip:11434/api/generate

# Text Embeddings
http://server-ip:8080/embed

# Open WebUI API
http://server-ip:8080/api
```

## Container-to-Container Communication

Within Docker networks, use service names:

```bash
# From Open WebUI to Ollama
http://ollama:11434/api/generate

# From any service to Qdrant
http://qdrant:6333/collections

# From any service to PostgreSQL
postgresql://pgvector:5432/dbname

# From any service to MongoDB
mongodb://mongodb:27017/dbname
```

## Firewall Rules

### Host Firewall (iptables/ufw)

**Allow only Traefik**:

```bash
# UFW
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# iptables
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

**Block database ports from external**:

```bash
# UFW
sudo ufw deny 27017/tcp  # MongoDB
sudo ufw deny 5432/tcp   # PostgreSQL
sudo ufw deny 6333/tcp   # Qdrant

# iptables
sudo iptables -A INPUT -p tcp --dport 27017 -j DROP
sudo iptables -A INPUT -p tcp --dport 5432 -j DROP
sudo iptables -A INPUT -p tcp --dport 6333 -j DROP
```

### Docker Network Isolation

Internal networks automatically block external access:

- `database` network - Internal only
- `genai` network - Internal only
- `metrics` network - Internal only
- `auth` network - Internal only

Only `proxy` network can be accessed externally (via Traefik).

## Port Security Best Practices

✅ **DO**:

- Expose only ports 80/443 externally
- Use Traefik for all web services
- Keep databases on internal networks
- Use strong authentication on exposed services
- Monitor port access with fail2ban

❌ **DON'T**:

- Expose database ports to internet
- Use default ports for sensitive services
- Allow unauthenticated access
- Forward unnecessary ports
- Disable firewalls

## Troubleshooting Port Issues

### Port Already in Use

```bash
# Find what's using a port
sudo lsof -i :80
sudo netstat -tulpn | grep :80

# Stop the conflicting service
sudo systemctl stop apache2  # Example

# Or change the port in compose.yaml
ports:
  - "8080:80"  # Map to different host port
```

### Cannot Connect to Service

**Check service is running**:

```bash
docker ps | grep service-name
sudo composectl status service
```

**Check port mapping**:

```bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
docker port container-name
```

**Check firewall**:

```bash
sudo ufw status
sudo iptables -L -n
```

**Check network**:

```bash
docker network inspect proxy
docker inspect container-name --format='{{.NetworkSettings.Networks}}'
```

### Service Responds on Wrong Port

**Check Traefik labels**:

```yaml
labels:
    - "traefik.http.services.myservice.loadbalancer.server.port=8080"
```

**Check compose port mapping**:

```yaml
ports:
    - "8080:80" # host:container
```

## Dynamic Port Assignment

Some services use dynamic ports. Check with:

```bash
# See all assigned ports
docker ps --format "table {{.Names}}\t{{.Ports}}"

# Check specific container
docker port container-name
```

## Port Reference by Service

### Panel Services

```yaml
# Traefik
ports:
  - "80:80"
  - "443:443"
  - "8080:8080"  # Dashboard

# Portainer
ports:
  - "9000:9000"
  - "8000:8000"  # Edge

# Homepage
expose:
  - "3000"  # Internal only
```

### Database Services

```yaml
# MongoDB
expose:
  - "27017"  # Internal only

# PostgreSQL
expose:
  - "5432"  # Internal only

# Qdrant
expose:
  - "6333"  # HTTP API
  - "6334"  # gRPC
```

### GenAI Services

```yaml
# Ollama
expose:
  - "11434"  # Internal only

# Open WebUI
expose:
  - "8080"  # Proxied via Traefik

# LibreChat
expose:
  - "3000"  # Proxied via Traefik
```

## Reserved Ports

Avoid using these well-known ports:

- **22** - SSH
- **25** - SMTP
- **53** - DNS
- **80** - HTTP (used by Traefik)
- **443** - HTTPS (used by Traefik)
- **3306** - MySQL
- **5432** - PostgreSQL (used internally)
- **6379** - Redis
- **27017** - MongoDB (used internally)

---

**Related Pages:**

- [Network Topology](Network-Topology) - Network architecture
- [Core Infrastructure](Core-Infrastructure) - Traefik configuration
- [Security Best Practices](Security-Best-Practices) - Port security
- [Troubleshooting](Troubleshooting) - Port issues
