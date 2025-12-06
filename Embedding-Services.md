# Embedding Services

Text Embeddings Inference (TEI) service for generating vector embeddings used in semantic search, RAG (Retrieval-Augmented Generation), and similarity matching.

## Overview

**Service**: `genai-embedding` (`/srv/compose/genai/embedding`)

Text Embeddings Inference (TEI) is a HuggingFace service that transforms text into high-dimensional vectors (embeddings) for semantic understanding and similarity comparison.

## What are Embeddings?

Embeddings are numerical representations of text that capture semantic meaning:

- **Vector Representation** - Text converted to arrays of numbers (e.g., 384 or 1536 dimensions)
- **Semantic Similarity** - Similar text has similar embeddings
- **Machine Readable** - Enables AI to understand and compare text meaning
- **Foundation for RAG** - Store document embeddings, retrieve relevant context for LLMs

### Example Use Cases

**Semantic Search:**

```
Query: "How to train a dog"
Matches: "Canine training tips" (high similarity)
Doesn't match: "How to draw a dog" (low similarity despite keywords)
```

**RAG System:**

```
1. User uploads document
2. TEI generates embeddings for chunks
3. Store embeddings in Qdrant
4. User asks question
5. TEI embeds question
6. Qdrant finds similar chunks
7. LLM answers using relevant chunks
```

## Features

- **HuggingFace Models** - Use any compatible embedding model
- **GPU Acceleration** - Fast batch embedding generation
- **OpenAI-Compatible API** - Drop-in replacement for OpenAI embeddings
- **Multiple Model Support** - Switch models without code changes
- **Optimized Inference** - Batching and caching for performance

## Configuration

### Environment Variables

**File**: `/srv/compose/genai/embedding/env/embedding.env`

```bash
TEI_MODEL=BAAI/bge-large-en-v1.5
TEI_PORT=8081
TEI_MAX_BATCH_SIZE=32
TEI_MAX_CLIENT_BATCH_SIZE=32
```

**Common Models:**

| Model                                  | Dimensions | Best For              | Size    |
| -------------------------------------- | ---------- | --------------------- | ------- |
| BAAI/bge-large-en-v1.5                 | 1024       | English, high quality | 1.34 GB |
| BAAI/bge-small-en-v1.5                 | 384        | English, fast         | 133 MB  |
| sentence-transformers/all-MiniLM-L6-v2 | 384        | General purpose       | 90 MB   |
| intfloat/e5-large-v2                   | 1024       | Multilingual          | 1.34 GB |

### Ports and Networks

- **Port**: 8081 (internal genai network)
- **Networks**: `genai` (internal), `database` (for Qdrant)
- **GPU**: Requires NVIDIA GPU, typically uses 2-4 GB VRAM

### Storage

- Model cache: `${DATA_DIR}/embedding/models`
- Models auto-download on first start

## Deployment

### Start Service

```bash
# Ensure GPU is available
docker smi

# Start embedding service
sudo composectl start genai-embedding

# Check status
composectl status genai-embedding

# View logs (watch model download)
composectl logs -f genai-embedding
```

### Verify Service

```bash
# Check if endpoint is responding
curl http://localhost:8081/health

# Test embedding generation
curl -X POST http://localhost:8081/embed \
  -H "Content-Type: application/json" \
  -d '{"inputs": "Hello, world!"}'
```

## API Usage

### OpenAI-Compatible Endpoint

**URL**: `http://embedding:8081` (from containers) or `http://localhost:8081` (from host)

**Python with OpenAI SDK:**

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8081/v1",
    api_key="not-needed"  # TEI doesn't require auth
)

response = client.embeddings.create(
    model="BAAI/bge-large-en-v1.5",  # Use configured model
    input="Text to embed"
)

embedding = response.data[0].embedding
print(f"Embedding dimension: {len(embedding)}")
```

### Native TEI API

**Single text:**

```bash
curl -X POST http://localhost:8081/embed \
  -H "Content-Type: application/json" \
  -d '{"inputs": "What is the meaning of life?"}'
```

**Batch embedding:**

```bash
curl -X POST http://localhost:8081/embed \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": [
      "First document",
      "Second document",
      "Third document"
    ]
  }'
```

**Python requests:**

```python
import requests

response = requests.post(
    "http://localhost:8081/embed",
    json={"inputs": ["Text 1", "Text 2", "Text 3"]}
)

embeddings = response.json()
print(f"Generated {len(embeddings)} embeddings")
```

## Integration Examples

### With Open WebUI (RAG)

Open WebUI automatically uses TEI when configured:

**Configuration** (`genai/openwebui/env/openwebui.env`):

```bash
RAG_EMBEDDING_ENGINE=openai
RAG_OPENAI_API_BASE_URL=http://embedding:8081/v1
RAG_EMBEDDING_MODEL=BAAI/bge-large-en-v1.5
```

**Usage:**

1. Upload document in Open WebUI
2. TEI generates embeddings automatically
3. Stored in Qdrant vector database
4. LLM retrieves relevant context when answering

### With Qdrant

**Python example:**

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct
import requests

# Initialize clients
qdrant = QdrantClient(host="localhost", port=6333)
tei_url = "http://localhost:8081/embed"

# Create collection
qdrant.create_collection(
    collection_name="documents",
    vectors_config=VectorParams(size=1024, distance=Distance.COSINE)
)

# Generate embeddings
texts = ["Document 1", "Document 2", "Document 3"]
response = requests.post(tei_url, json={"inputs": texts})
embeddings = response.json()

# Store in Qdrant
points = [
    PointStruct(id=i, vector=emb, payload={"text": text})
    for i, (emb, text) in enumerate(zip(embeddings, texts))
]
qdrant.upsert(collection_name="documents", points=points)

# Search
query = "Find document about..."
query_response = requests.post(tei_url, json={"inputs": query})
query_embedding = query_response.json()[0]

results = qdrant.search(
    collection_name="documents",
    query_vector=query_embedding,
    limit=5
)

for result in results:
    print(f"Score: {result.score}, Text: {result.payload['text']}")
```

### With LangChain

```python
from langchain.embeddings import HuggingFaceHubEmbeddings

embeddings = HuggingFaceHubEmbeddings(
    model_name="BAAI/bge-large-en-v1.5",
    huggingfacehub_api_token="not-needed",
    encode_kwargs={"normalize_embeddings": True}
)

# Use with vector stores
from langchain.vectorstores import Qdrant

vectorstore = Qdrant.from_texts(
    texts=["Document 1", "Document 2"],
    embedding=embeddings,
    url="http://localhost:6333",
    collection_name="my_collection"
)
```

## Model Selection

### Choosing an Embedding Model

**Factors to consider:**

- **Language** - English only vs. multilingual
- **Dimension** - Higher = better quality, more storage/compute
- **Speed** - Smaller models are faster
- **Quality** - Check benchmark scores (MTEB leaderboard)

**Recommendations:**

**Best Quality (English):**

- `BAAI/bge-large-en-v1.5` (1024 dim)
- `intfloat/e5-large-v2` (1024 dim)

**Balanced (English):**

- `BAAI/bge-base-en-v1.5` (768 dim)
- `sentence-transformers/all-mpnet-base-v2` (768 dim)

**Fast/Small (English):**

- `BAAI/bge-small-en-v1.5` (384 dim)
- `sentence-transformers/all-MiniLM-L6-v2` (384 dim)

**Multilingual:**

- `intfloat/multilingual-e5-large` (1024 dim)
- `sentence-transformers/paraphrase-multilingual-mpnet-base-v2` (768 dim)

### Changing Models

Edit `env/embedding.env`:

```bash
TEI_MODEL=sentence-transformers/all-MiniLM-L6-v2
```

Restart service:

```bash
sudo composectl restart genai-embedding
```

Model downloads automatically on first start.

## Performance Optimization

### GPU Memory

**Check VRAM usage:**

```bash
nvidia-smi
```

**Typical VRAM usage:**

- Small models (384 dim): 1-2 GB
- Base models (768 dim): 2-3 GB
- Large models (1024 dim): 3-4 GB

### Batch Processing

Process multiple texts at once for efficiency:

```python
# Inefficient - one at a time
for text in texts:
    embed = requests.post(url, json={"inputs": text}).json()

# Efficient - batch
embeddings = requests.post(url, json={"inputs": texts}).json()
```

**Adjust batch size** (`env/embedding.env`):

```bash
TEI_MAX_BATCH_SIZE=64  # Process up to 64 at once
```

### Caching

TEI caches recent embeddings. For repeated text:

- First call: ~50ms
- Cached call: ~5ms

## Troubleshooting

### Service Won't Start

```bash
# Check GPU access
docker smi

# View logs
composectl logs genai-embedding

# Verify model name is correct
cat /srv/compose/genai/embedding/env/embedding.env

# Check VRAM availability
nvidia-smi
```

### Model Download Fails

```bash
# Check logs for error
docker logs embedding

# Verify internet connectivity
docker exec embedding ping -c 3 huggingface.co

# Check disk space
df -h ${DATA_DIR}

# Try pulling manually
docker exec embedding huggingface-cli download BAAI/bge-large-en-v1.5
```

### Out of Memory

```bash
# Check VRAM
nvidia-smi

# Solutions:
# 1. Use smaller model
TEI_MODEL=BAAI/bge-small-en-v1.5

# 2. Reduce batch size
TEI_MAX_BATCH_SIZE=16

# 3. Stop other GPU services
sudo composectl stop genai-swarmui
```

### Slow Embedding Generation

**Causes:**

- Running on CPU (GPU not detected)
- Large batch size overwhelming GPU
- Large model for simple use case

**Solutions:**

```bash
# Verify GPU usage
nvidia-smi

# Use smaller model
TEI_MODEL=sentence-transformers/all-MiniLM-L6-v2

# Optimize batch size
TEI_MAX_BATCH_SIZE=32
```

### API Connection Refused

```bash
# Check if service is running
docker ps | grep embedding

# Verify port
docker port embedding

# Test from host
curl http://localhost:8081/health

# Test from another container
docker exec openwebui curl http://embedding:8081/health
```

## Best Practices

1. **Choose model by use case** - Don't default to largest
2. **Use batch processing** - Much faster than individual requests
3. **Monitor VRAM** - Prevent out-of-memory crashes
4. **Match dimensions** - Qdrant collection size must match model
5. **Cache embeddings** - Store for frequently accessed text
6. **Test quality** - Verify embeddings meet your needs before production
7. **Keep models updated** - Re-download for improvements

## Use Cases

### Semantic Search

```
User searches: "canine training"
System:
1. Embed search query
2. Find similar embeddings in Qdrant
3. Return matching documents
Result: Finds "dog obedience" and "puppy socialization"
```

### Document Q&A (RAG)

```
Documents: Company policies, manuals, FAQs
Process:
1. Chunk documents (500 tokens each)
2. Generate embeddings for all chunks
3. Store in Qdrant with metadata
Usage:
1. User asks question
2. Embed question
3. Find most relevant chunks
4. LLM generates answer using chunks
```

### Duplicate Detection

```
New content submission:
1. Generate embedding
2. Search Qdrant for high similarity (>0.95)
3. If match found, flag as duplicate
Use: Prevent duplicate forum posts, documents, etc.
```

### Content Recommendation

```
User views article:
1. Embed article text
2. Find similar embeddings
3. Recommend related articles
Result: "You might also like..."
```

## Related Documentation

- [GenAI Overview](GenAI-Overview) - Complete AI/ML stack
- [LLM Services](LLM-Services) - Using embeddings with Open WebUI
- [Database Stack](Database-Stack) - Qdrant for vector storage
- [Service Management](Service-Management) - Managing the service

## Quick Reference

### Service Management

```bash
# Start service
sudo composectl start genai-embedding

# Check status
composectl status genai-embedding

# View logs
composectl logs -f genai-embedding

# Restart (after config change)
sudo composectl restart genai-embedding
```

### API Endpoints

```bash
# Health check
curl http://localhost:8081/health

# Generate embedding
curl -X POST http://localhost:8081/embed \
  -H "Content-Type: application/json" \
  -d '{"inputs": "text to embed"}'

# Batch embeddings
curl -X POST http://localhost:8081/embed \
  -H "Content-Type: application/json" \
  -d '{"inputs": ["text 1", "text 2", "text 3"]}'
```

### Configuration

```bash
# Model location
/srv/compose/genai/embedding/env/embedding.env

# Change model
TEI_MODEL=sentence-transformers/all-MiniLM-L6-v2

# Adjust batch size
TEI_MAX_BATCH_SIZE=32

# Change port
TEI_PORT=8081
```

---

**Next**: [Image Generation](Image-Generation) - SwarmUI for Stable Diffusion →
