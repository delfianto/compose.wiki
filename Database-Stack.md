# Database Stack

A comprehensive Docker Compose stack providing essential database services for AI/ML applications and general development. This stack includes NoSQL document storage, SQL with vector search capabilities, and specialized vector databases for semantic search.

## Overview

The **database** service group (`/srv/compose/database`) provides the persistence layer for the entire orchestration framework, specifically designed to support:

- **AI/ML Applications** - Vector databases for embeddings, semantic search, and RAG
- **Chat Services** - Document storage for conversation history and user data
- **General Applications** - Traditional SQL and NoSQL database needs

## Services

### MongoDB (Port 27017)

**Purpose**: NoSQL document database for flexible schema storage

**Image**: `mongo:8.2-noble`

**Key Features:**

- Schema-less document storage (BSON format)
- High-performance read/write operations
- Built-in replication and sharding support
- Rich query language with aggregation framework
- Automatic indexing capabilities

**Use Cases:**

- Chat conversation history
- User profiles and session data
- Application configuration and state
- Flexible data models that evolve over time

**Configuration:**

- Port: 27017 (internal database network only)
- Data persistence: `${DATA_DIR}/mongo`
- Connection pool: 10 concurrent connections
- Auto-indexing enabled
- Authentication: Root user with password

**Environment Variables** (`env/mongodb.env`):

```bash
MONGO_MAX_POOL_SIZE=10
MONGO_MIN_POOL_SIZE=10
MONGO_MAX_CONNECTING=10
MONGO_MAX_IDLE_TIME_MS=30000
MONGO_WAIT_QUEUE_TIMEOUT_MS=10000
MONGO_AUTO_INDEX=true
MONGO_AUTO_CREATE=true
MONGO_INITDB_ROOT_USERNAME=mongo
# MONGO_INITDB_ROOT_PASSWORD in env/mongodb.env.local
```

**Connection String:**

```
mongodb://mongo:password@localhost:27017/
```

### pgvector (PostgreSQL with Vector Extension) (Port 5432)

**Purpose**: Relational database with vector similarity search for AI/ML

**Image**: `pgvector/pgvector:pg18-trixie`

**Key Features:**

- Full PostgreSQL 18 with ACID compliance
- pgvector extension for vector embeddings
- Vector similarity search (L2, inner product, cosine distance)
- Traditional SQL with full-text search
- Maximum 200 concurrent connections

**Use Cases:**

- Structured data with referential integrity
- Vector embeddings storage and similarity queries
- Hybrid queries combining SQL and vector operations
- Full-text search with PostgreSQL's built-in capabilities
- RAG (Retrieval-Augmented Generation) pipelines

**Configuration:**

- Port: 5432 (internal database network only)
- Data persistence: `${DATA_DIR}/postgres`
- Max connections: 200
- Init scripts: `${PROJ_DIR}/initdb.d/*.sql` (run on first startup)

**Environment Variables** (`env/pgvector.env`):

```bash
POSTGRES_DB=postgres
POSTGRES_USER=postgres
# POSTGRES_PASSWORD in env/pgvector.env.local
```

**Connection String:**

```
postgresql://postgres:password@localhost:5432/postgres
```

**pgvector Usage Example:**

```sql
-- Create table with vector column
CREATE TABLE embeddings (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(1536)  -- OpenAI ada-002 dimension
);

-- Create vector index for fast similarity search
CREATE INDEX ON embeddings USING ivfflat (embedding vector_cosine_ops);

-- Find similar vectors
SELECT * FROM embeddings
ORDER BY embedding <-> '[0.1, 0.2, ...]'::vector
LIMIT 10;
```

### Qdrant (Vector Database) (Ports 6333, 6334)

**Purpose**: Specialized vector database optimized for semantic search and AI applications

**Image**: `qdrant/qdrant:v1.15-gpu-nvidia`

**Key Features:**

- High-performance vector similarity search
- NVIDIA GPU acceleration for indexing and search
- HNSW (Hierarchical Navigable Small World) algorithm
- Filtering and payload support
- Real-time indexing
- HTTP REST API and gRPC interface
- Web-based UI

**Use Cases:**

- Neural search applications
- Recommendation systems
- Semantic search engines
- RAG (Retrieval-Augmented Generation) systems
- Image and text similarity search

**Configuration:**

- HTTP API: Port 6333
- gRPC API: Port 6334
- Data persistence: `${DATA_DIR}/qdrant`
- Web UI: `https://qdrant.${TRAEFIK_ACME_DOMAIN}` (via Traefik)
- GPU indexing: Enabled (requires NVIDIA GPU)

**Environment Variables** (`env/qdrant.env`):

```bash
QDRANT__SERVICE__HTTP_PORT=6333
QDRANT__SERVICE__GRPC_PORT=6334
QDRANT__GPU__INDEXING=1
```

**Networks:**

- `database` (internal communication)
- `proxy` (Traefik for web UI access)

**Python Client Example:**

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams

client = QdrantClient(host="localhost", port=6333)

# Create collection
client.create_collection(
    collection_name="my_collection",
    vectors_config=VectorParams(size=384, distance=Distance.COSINE),
)

# Insert vectors
client.upsert(
    collection_name="my_collection",
    points=[
        {"id": 1, "vector": [0.1, 0.2, ...], "payload": {"text": "example"}}
    ]
)

# Search similar vectors
results = client.search(
    collection_name="my_collection",
    query_vector=[0.1, 0.2, ...],
    limit=10
)
```

## Prerequisites

### Required Networks

The following Docker networks must exist:

- `database` - Internal network for database communication
- `proxy` - External network for Traefik (Qdrant web UI only)

**Create networks:**

```bash
cd /srv/compose/docker
docker nbs -f networks.toml
```

See: [Network Topology](Network-Topology)

### GPU Support (Optional)

For Qdrant GPU acceleration:

1. NVIDIA GPU with compute capability 6.0+ (Pascal or newer)
2. NVIDIA drivers installed on host
3. NVIDIA Container Toolkit installed
4. `GPU_ID` environment variable set

**Verify GPU access:**

```bash
nvidia-smi
docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi
```

See: [Prerequisites](Prerequisites) for GPU setup.

## Configuration

### Environment Files Structure

| File                     | Purpose             | Committed |
| ------------------------ | ------------------- | --------- |
| `.env`                   | Base configuration  | Yes       |
| `.env.local`             | Local overrides     | No        |
| `env/mongodb.env`        | MongoDB settings    | Yes       |
| `env/mongodb.env.local`  | MongoDB secrets     | No        |
| `env/pgvector.env`       | PostgreSQL settings | Yes       |
| `env/pgvector.env.local` | PostgreSQL secrets  | No        |
| `env/qdrant.env`         | Qdrant settings     | Yes       |
| `env/qdrant.env.local`   | Qdrant overrides    | No        |

### Setup Configuration

Create `.env.local` in `/srv/compose/database`:

```bash
cd /srv/compose/database
cp .env .env.local
```

Edit `.env.local`:

```bash
# User/group IDs for file permissions
UID=1000
GID=1000

# Data directory
DATA_DIR=/srv/appdata

# GPU device ID (0, 1, 2, etc.)
GPU_ID=0

# Domain (or inherit from systemd global env)
TRAEFIK_ACME_DOMAIN=yourdomain.com
```

### Set Database Passwords

Create secrets in `env/*.env.local` files:

```bash
cd /srv/compose/database

# MongoDB password
echo "MONGO_INITDB_ROOT_PASSWORD=your_secure_mongo_password" > env/mongodb.env.local
chmod 600 env/mongodb.env.local

# PostgreSQL password
echo "POSTGRES_PASSWORD=your_secure_postgres_password" > env/pgvector.env.local
chmod 600 env/pgvector.env.local
```

**Important**: Use strong, unique passwords for each database.

## Deployment

### Using Systemd Integration (Recommended)

```bash
# Start database stack
sudo composectl start database

# Check status
composectl status database

# View logs
composectl logs -f database

# Enable auto-start on boot
sudo composectl enable database
```

### Using Compose Helper

```bash
cd /srv/compose/database

# Start all databases
compose up

# Start specific database
compose up mongodb

# View logs
compose logs pgvector

# Check status
compose ps

# Stop all
compose down
```

## Service Access

### Connection Details

**PostgreSQL:**

```bash
# Using psql
psql -h localhost -p 5432 -U postgres -d postgres

# Connection string
postgresql://postgres:password@localhost:5432/postgres
```

**MongoDB:**

```bash
# Using mongosh
mongosh mongodb://mongo:password@localhost:27017

# Connection string
mongodb://mongo:password@localhost:27017/dbname
```

**Qdrant:**

- HTTP API: `http://localhost:6333`
- gRPC: `localhost:6334`
- Web UI: `https://qdrant.yourdomain.com`

### From Docker Containers

Services in the `database` network connect using service names:

```bash
# PostgreSQL
postgresql://postgres:password@pgvector:5432/postgres

# MongoDB
mongodb://mongo:password@mongodb:27017/

# Qdrant
http://qdrant:6333
```

## Data Persistence

All database data persists to `${DATA_DIR}`:

```
/srv/appdata/  (or ${DATA_DIR})
├── mongo/         # MongoDB data files
├── postgres/      # PostgreSQL data files and WAL
└── qdrant/        # Qdrant vector storage and indexes
```

### Backup Recommendations

**MongoDB:**

```bash
# Logical backup
docker exec mongodb mongodump --out=/backup

# Copy from container
docker cp mongodb:/backup ./mongodb-backup
```

**PostgreSQL:**

```bash
# SQL dump
docker exec pgvector pg_dump -U postgres > backup.sql

# Directory backup
docker exec pgvector pg_basebackup -D /backup -U postgres
```

**Qdrant:**

```bash
# Backup entire data directory
sudo tar -czf qdrant-backup.tar.gz ${DATA_DIR}/qdrant/

# Or use Qdrant snapshots API
curl -X POST http://localhost:6333/collections/my_collection/snapshots
```

## PostgreSQL Init Scripts

Place SQL initialization scripts in `${PROJ_DIR}/initdb.d/`:

```bash
cd /srv/compose/database
mkdir -p initdb.d

# Create init script
cat > initdb.d/01-init.sql <<EOF
-- Enable pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Create database
CREATE DATABASE myapp;

-- Create user
CREATE USER myuser WITH PASSWORD 'mypassword';
GRANT ALL PRIVILEGES ON DATABASE myapp TO myuser;
EOF
```

Scripts run automatically on first container startup (empty data volume).

## Network Topology

```
┌──────────────────────────────────────┐
│         Database Network             │
│         (172.22.0.0/24)              │
│                                      │
│  ┌─────────┐  ┌─────────┐  ┌──────┐│
│  │ MongoDB │  │pgvector │  │Qdrant││
│  │  :27017 │  │  :5432  │  │ :6333││
│  └────▲────┘  └────▲────┘  └───▲──┘│
│       │            │            │   │
└───────┼────────────┼────────────┼───┘
        │            │            │
    ┌───▼────────────▼────────────▼──┐
    │   GenAI Services, Apps, etc   │
    │      (database network)         │
    └─────────────────────────────────┘

         Qdrant only:
              │
        ┌─────▼─────┐
        │   Proxy   │ (Traefik for Web UI)
        └───────────┘
```

## Troubleshooting

### Containers Fail to Start After Reboot

**Solutions:**

```bash
# Enable systemd auto-start
sudo composectl enable database

# Verify networks exist
docker network ls | grep database

# Check GPU availability (Qdrant)
nvidia-smi
```

### Permission Errors on Data Volumes

**Solutions:**

```bash
# Check UID/GID match your user
id

# Fix data directory permissions
sudo chown -R 1000:1000 ${DATA_DIR}

# Verify permissions
ls -la ${DATA_DIR}
```

### PostgreSQL Connection Refused

**Solutions:**

```bash
# Wait for initialization (10-15 seconds on first start)
sleep 15

# Check logs
composectl logs database | grep pgvector

# Verify container is running
docker ps | grep pgvector

# Test connection
psql -h localhost -p 5432 -U postgres -d postgres
```

### MongoDB Authentication Failed

**Solutions:**

```bash
# Verify password in env file
cat env/mongodb.env.local

# Check logs
composectl logs database | grep mongodb

# Ensure initialization completed
docker logs mongodb | grep "Waiting for connections"
```

### Qdrant GPU Not Detected

**Solutions:**

```bash
# Check Qdrant logs
composectl logs database | grep qdrant

# Verify NVIDIA Container Toolkit
docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi

# Check GPU_ID environment variable
grep GPU_ID .env.local

# Verify GPU is available
nvidia-smi
```

### Init Scripts Not Running (PostgreSQL)

**Cause**: Init scripts only run on first startup with empty data volume.

**To re-run:**

```bash
cd /srv/compose/database
compose down
sudo rm -rf ${DATA_DIR}/postgres  # WARNING: Deletes all data!
compose up
```

## Performance Tuning

### MongoDB

```bash
# Increase connection pool (env/mongodb.env)
MONGO_MAX_POOL_SIZE=50
MONGO_MIN_POOL_SIZE=10
```

### PostgreSQL

```bash
# Tune for your workload (env/pgvector.env)
# Add custom postgres config
POSTGRES_MAX_CONNECTIONS=300
POSTGRES_SHARED_BUFFERS=2GB
POSTGRES_EFFECTIVE_CACHE_SIZE=6GB
```

### Qdrant

```bash
# Increase memory for larger datasets (compose.yml)
resources:
  limits:
    memory: 8GB
```

## Related Documentation

- [Network Topology](Network-Topology) - Network architecture
- [Configuration Management](Configuration-Management) - Environment files
- [Service Management](Service-Management) - Using composectl
- [GenAI Services](GenAI-Overview) - AI services using databases
- [Troubleshooting](Troubleshooting) - Common issues

## Quick Reference

### Common Commands

```bash
# Service management
sudo composectl start database
sudo composectl stop database
sudo composectl restart database
composectl status database
composectl logs -f database

# Individual service logs
docker logs mongodb
docker logs pgvector
docker logs qdrant

# Database access
psql -h localhost -p 5432 -U postgres
mongosh mongodb://mongo:password@localhost:27017

# Check data sizes
du -sh ${DATA_DIR}/mongo
du -sh ${DATA_DIR}/postgres
du -sh ${DATA_DIR}/qdrant
```

### Connection Strings

```bash
# PostgreSQL
postgresql://postgres:PASSWORD@localhost:5432/postgres

# MongoDB
mongodb://mongo:PASSWORD@localhost:27017/

# Qdrant HTTP API
http://localhost:6333

# Qdrant gRPC
localhost:6334
```

---

**Next**: [Docker Configuration](Docker-Configuration) - Daemon and client setup →
