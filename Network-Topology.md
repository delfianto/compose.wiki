# Network Topology

This page details the Docker network architecture, including network definitions, isolation strategy, and service placement.

## Overview

The framework uses **5 isolated Docker bridge networks** for security and organization:

| Network      | Subnet        | Gateway    | Type     | Purpose                          |
| ------------ | ------------- | ---------- | -------- | -------------------------------- |
| **proxy**    | 172.20.0.0/24 | 172.20.0.1 | External | Internet-facing services/Traefik |
| **metrics**  | 172.21.0.0/24 | 172.21.0.1 | Internal | Monitoring stack                 |
| **database** | 172.22.0.0/24 | 172.22.0.1 | Internal | Data persistence layer           |
| **genai**    | 172.23.0.0/24 | 172.23.0.1 | Internal | AI/ML services                   |
| **auth**     | 172.24.0.0/24 | 172.24.0.1 | Internal | Authentication services          |

## Network Diagram

```
           Internet
               ↓
    ┌──────────────────────┐
    │   proxy Network      │  172.20.0.0/24 (External)
    │  ┌────────────────┐  │
    │  │    Traefik     │  │  ← SSL/TLS Termination
    │  │   (Gateway)    │  │
    │  └────────┬───────┘  │
    └───────────┼──────────┘
                │
      ┌─────────┼─────────┐
      │         │         │
      ↓         ↓         ↓
┌──────────┐ ┌────────┐ ┌─────────────┐
│Homepage  │ │Portainer│ │Web Services │
│          │ │        │ │(OpenWebUI,  │
│          │ │        │ │ Plex, etc.) │
└──────────┘ └────────┘ └──────┬──────┘
                               │
               ┌───────────────┼───────────────┐
               │               │               │
               ↓               ↓               ↓
      ┌────────────────┐ ┌──────────┐ ┌──────────┐
      │database Network│ │  genai   │ │   auth   │
      │  172.22.0.0/24 │ │  Network │ │  Network │
      │   (Internal)   │ │172.23.0  │ │172.24.0  │
      └────────┬───────┘ └────┬─────┘ └──────────┘
               │              │
       ┌───────┼──────────────┼────────┐
       ↓       ↓              ↓        ↓
  ┌────────┐ ┌──────┐   ┌────────┐ ┌────────┐
  │MongoDB │ │Postgres   │Ollama  │ │LibreChat│
  └────────┘ │pgvector│  │(LLM)   │ │        │
             └──────┘   └────────┘ └────────┘
       ↓                     ↓          ↓
  ┌────────┐           ┌────────┐ ┌────────┐
  │Qdrant  │           │OpenWebUI│SwarmUI │
  │(Vector)│           │        │ │        │
  └────────┘           └────────┘ └────────┘

      ┌────────────────┐
      │ metrics Network│  172.21.0.0/24 (Future)
      │   (Internal)   │
      └────────┬───────┘
               ↓
       ┌───────┴───────┐
       ↓               ↓
  ┌──────────┐   ┌─────────┐
  │Prometheus│   │ Grafana │
  └──────────┘   └─────────┘
```

## Network Definitions

Networks are defined in `/srv/compose/docker/networks.toml`:

```toml
[networks.proxy]
driver = "bridge"
internal = false
subnet = "172.20.0.0/24"
gateway = "172.20.0.1"
labels = { purpose = "proxy", description = "Internet-facing services and Traefik" }

[networks.metrics]
driver = "bridge"
internal = true
subnet = "172.21.0.0/24"
gateway = "172.21.0.1"
labels = { purpose = "metrics", description = "Monitoring stack" }

[networks.database]
driver = "bridge"
internal = true
subnet = "172.22.0.0/24"
gateway = "172.22.0.1"
labels = { purpose = "database", description = "Data persistence layer" }

[networks.genai]
driver = "bridge"
internal = true
subnet = "172.23.0.0/24"
gateway = "172.23.0.1"
labels = { purpose = "genai", description = "AI/ML services" }

[networks.auth]
driver = "bridge"
internal = true
subnet = "172.24.0.0/24"
gateway = "172.24.0.1"
labels = { purpose = "auth", description = "Authentication services" }
```

## Network Bootstrap

Use the `docker nbs` plugin to create networks:

```bash
cd /srv/compose/docker
docker nbs -f networks.toml
```

See: [Docker CLI Plugins](Docker-CLI-Plugins) for plugin details.

## Service Network Placement

### Core Infrastructure (panel)

| Service   | Networks | IP Assignment | Exposed Ports |
| --------- | -------- | ------------- | ------------- |
| Traefik   | proxy    | DHCP          | 80, 443, 8080 |
| Portainer | proxy    | DHCP          | 9000          |
| Homepage  | proxy    | DHCP          | 3000          |

**Rationale**: All need external web access via Traefik

### Database Services

| Service    | Networks        | IP Assignment | Exposed Ports |
| ---------- | --------------- | ------------- | ------------- |
| MongoDB    | database        | DHCP          | 27017         |
| PostgreSQL | database        | DHCP          | 5432          |
| Qdrant     | database, genai | DHCP          | 6333, 6334    |

**Rationale**:

- Isolated on database network
- Qdrant also on genai for vector services
- No public exposure (internal only)

### AI/ML Services

| Service         | Networks               | IP Assignment | Exposed Ports |
| --------------- | ---------------------- | ------------- | ------------- |
| Ollama          | genai, database        | DHCP          | 11434         |
| Open WebUI      | genai, database, proxy | DHCP          | 8080          |
| LibreChat       | genai, database, proxy | DHCP          | 3000          |
| Text Embeddings | genai                  | DHCP          | 8080          |
| SwarmUI         | genai, proxy           | DHCP          | 7801          |
| RisuAI          | genai, proxy           | DHCP          | 3000          |

**Rationale**:

- genai network for AI service communication
- database network for data storage
- proxy network for web UI access

### Media Services

| Service  | Networks | IP Assignment | Exposed Ports    |
| -------- | -------- | ------------- | ---------------- |
| Plex     | proxy    | DHCP          | 32400, 1900, etc |
| Tautulli | proxy    | DHCP          | 8181             |
| StashApp | proxy    | DHCP          | 9999             |

**Rationale**: Need web access, optionally database for metadata

## Network Security

### Internal vs External Networks

**External (proxy)**:

- `internal: false`
- Can access internet
- Only Traefik exposes ports
- All web services connect here for routing

**Internal (database, genai, metrics, auth)**:

- `internal: true`
- Cannot access internet
- Cannot be accessed from outside
- Service-to-service communication only

### Network Isolation Benefits

✅ **Security**: Databases not accessible from internet
✅ **Organization**: Clear service boundaries
✅ **Performance**: Reduced broadcast traffic
✅ **Debugging**: Easier to trace network flows
✅ **Compliance**: Network segmentation for sensitive data

### Traffic Flow Rules

1. **Internet → Services**:
    - MUST go through Traefik (proxy network)
    - No direct access to internal networks

2. **Service → Database**:
    - Services join database network
    - Direct container-to-container communication

3. **Service → Service** (same layer):
    - Communicate on shared network (genai, etc.)

4. **Cross-Layer Communication**:
    - Services join multiple networks
    - E.g., Open WebUI on proxy + genai + database

## Network Configuration Examples

### Single Network Service

```yaml
services:
    traefik:
        networks:
            - proxy
        ports:
            - "80:80"
            - "443:443"

networks:
    proxy:
        external: true
        name: proxy
```

### Multi-Network Service

```yaml
services:
    openwebui:
        networks:
            - proxy # For web access via Traefik
            - genai # For Ollama communication
            - database # For vector storage
        labels:
            - "traefik.enable=true"
            - "traefik.docker.network=proxy" # ← Important!

networks:
    proxy:
        external: true
    genai:
        external: true
    database:
        external: true
```

**Important**: When a service connects to multiple networks, specify which network Traefik should use with `traefik.docker.network` label.

### Service Discovery

Containers on the same network can communicate using service names:

```bash
# From Open WebUI container
curl http://ollama:11434/api/generate

# From Ollama container
curl http://qdrant:6333/collections
```

**DNS Resolution**:

- Docker provides built-in DNS
- Service name → container IP
- Works across all networks the service is on

## IP Address Management

### Static vs DHCP

**Current**: All services use DHCP (automatic IP assignment)

**Pros**:

- ✅ Simple configuration
- ✅ No IP conflicts
- ✅ Easy to add/remove services

**Cons**:

- ❌ IP can change on restart (rare)
- ❌ Harder to firewall specific IPs

### Assigning Static IPs (Optional)

If needed, assign static IPs in compose.yaml:

```yaml
services:
    mongodb:
        networks:
            database:
                ipv4_address: 172.22.0.10
```

**When to use**:

- Services that need predictable IPs
- Firewall rules based on IP
- Debugging and monitoring

## Subnet Planning

### Current Allocation

```
172.20.0.0/24 → proxy    (254 hosts)
172.21.0.0/24 → metrics  (254 hosts)
172.22.0.0/24 → database (254 hosts)
172.23.0.0/24 → genai    (254 hosts)
172.24.0.0/24 → auth     (254 hosts)
```

### Reserved Ranges

- `.1` - Gateway (reserved by Docker)
- `.2-.10` - Reserved for critical services (optional)
- `.11-.254` - Available for services

### Expanding Networks

If you need more IPs, change subnet mask:

```toml
[networks.genai]
subnet = "172.23.0.0/16"  # 65,534 hosts
```

Or add additional networks:

```toml
[networks.genai2]
subnet = "172.25.0.0/24"
```

## Network Performance

### MTU Settings

Default MTU is 1500. For performance tuning:

```yaml
networks:
    genai:
        driver: bridge
        driver_opts:
            com.docker.network.driver.mtu: 1500
```

### Bridge vs Overlay

**Bridge** (current):

- Single-host only
- Best performance
- Simple setup

**Overlay** (multi-host):

- Docker Swarm required
- Cross-host communication
- Slight performance overhead

## Firewall Configuration

### Host Firewall Rules

```bash
# Allow only Traefik ports from internet
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Drop all other external access
iptables -A INPUT -p tcp --dport 27017 -j DROP   # MongoDB
iptables -A INPUT -p tcp --dport 5432 -j DROP    # PostgreSQL
iptables -A INPUT -p tcp --dport 6333 -j DROP    # Qdrant
```

### Docker Network Rules

Docker automatically manages iptables for:

- Container-to-container communication
- Internal network isolation
- Port exposure

**View Docker rules**:

```bash
iptables -L -n -v | grep docker
```

## Network Troubleshooting

### Connectivity Issues

**Test network connectivity**:

```bash
# From host
docker network inspect proxy

# From container
docker exec container-name ping -c 3 traefik
docker exec container-name curl http://ollama:11434
```

**Common issues**:

1. **Service not on same network**: Add network to compose.yaml
2. **Traefik can't route**: Check `traefik.docker.network` label
3. **DNS not resolving**: Restart Docker daemon

### Network Inspection

```bash
# List all networks
docker network ls

# Inspect specific network
docker network inspect proxy

# See which containers are on a network
docker network inspect proxy --format='{{range .Containers}}{{.Name}} {{end}}'

# Check container's networks
docker inspect container-name --format='{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}'
```

### Recreating Networks

```bash
# Remove network (stops containers first!)
docker network rm proxy

# Recreate from config
cd /srv/compose/docker
docker nbs -f networks.toml
```

### Network Conflicts

**Error**: `Pool overlaps with other one on this address space`

**Solution**: Change subnet in `networks.toml`:

```toml
[networks.proxy]
subnet = "172.30.0.0/24"  # Different subnet
```

## Advanced Configuration

### IPv6 Support

Currently disabled in `docker/system/daemon.json`:

```json
{
    "ipv6": false
}
```

To enable:

```json
{
    "ipv6": true,
    "fixed-cidr-v6": "fd00::/64"
}
```

Then update network configs with IPv6 subnets.

### Custom DNS

Override Docker's DNS per network:

```yaml
networks:
    proxy:
        driver_opts:
            com.docker.network.bridge.name: br-proxy
            com.docker.network.bridge.dns: 1.1.1.1
```

### Network Encryption

For sensitive traffic (future consideration):

```yaml
networks:
    database:
        driver: overlay
        encrypted: true
```

Requires Docker Swarm.

## Best Practices

✅ **Use external networks**: Define networks once, reference in all services
✅ **Minimal network exposure**: Only join networks you need
✅ **Internal by default**: Keep most networks internal
✅ **Label networks**: Use labels for documentation
✅ **Consistent naming**: Follow network naming convention
✅ **Document network purpose**: Update this wiki when adding networks

❌ **Don't use default bridge**: Create custom networks
❌ **Don't expose database ports**: Keep databases internal
❌ **Don't overlap subnets**: Plan IP ranges carefully
❌ **Don't use host network mode**: Breaks isolation

---

**Related Pages:**

- [Architecture Overview](Architecture-Overview) - System design
- [Docker Configuration](Docker-Configuration) - Network setup
- [Docker CLI Plugins](Docker-CLI-Plugins) - Network bootstrap plugin
- [Security Best Practices](Security-Best-Practices) - Network security
