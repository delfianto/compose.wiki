# GenAI Overview

Comprehensive AI/ML service stack for local inference, chat interfaces, embeddings, and image generation - all running on your own hardware with complete privacy and control.

## Overview

The **GenAI** service collection (`/srv/compose/genai`) provides a complete AI/ML infrastructure with 6 specialized services:

- **LLM Inference** - Ollama for running large language models locally
- **Chat Interfaces** - Open WebUI and LibreChat for conversational AI
- **Text Embeddings** - HuggingFace TEI for semantic search and RAG
- **Image Generation** - SwarmUI for Stable Diffusion artwork
- **Character AI** - RisuAI for roleplay and character interactions

All services are designed for local deployment with GPU acceleration, ensuring privacy and eliminating API costs.

## Services Summary

| Service    | Purpose                | GPU | Port  | Domain               |
| ---------- | ---------------------- | --- | ----- | -------------------- |
| Ollama     | LLM inference engine   | Yes | 11434 | -                    |
| Open WebUI | ChatGPT-like interface | No  | 8080  | openwebui.domain.com |
| LibreChat  | Advanced chat platform | No  | 3000  | librechat.domain.com |
| TEI        | Text embeddings API    | Yes | 8081  | -                    |
| SwarmUI    | Image generation UI    | Yes | 7801  | swarmui.domain.com   |
| RisuAI     | Character AI platform  | No  | 5000  | risuai.domain.com    |

## Architecture

### Service Dependencies

```
┌─────────────────────────────────────────────┐
│              GenAI Network                  │
│           (172.23.0.0/24)                   │
│                                             │
│  ┌──────────┐         ┌──────────────┐    │
│  │  Ollama  │◄────────┤  Open WebUI  │    │
│  │  (LLM)   │         │   (Chat UI)  │    │
│  └────▲─────┘         └──────▲───────┘    │
│       │                      │             │
│  ┌────┴──────┐               │             │
│  │    TEI    │               │             │
│  │(Embeddings)│              │             │
│  └───────────┘               │             │
│                              │             │
│  ┌──────────┐                │             │
│  │ SwarmUI  │                │             │
│  │ (Images) │                │             │
│  └──────────┘                │             │
│                              │             │
└──────────────────────────────┼─────────────┘
                               │
                        ┌──────▼──────┐
                        │   Database  │
                        │   Network   │
                        └─────────────┘
```

### Network Connections

- **genai** network - All AI services communicate internally
- **database** network - Chat services store data in MongoDB/PostgreSQL
- **proxy** network - Web UIs accessible via Traefik

## GPU Requirements

### Minimum Requirements

- **GPU**: NVIDIA with 8GB+ VRAM (RTX 3060 or better)
- **Models**: 7B parameter LLMs (Llama 2 7B, Mistral 7B)
- **Concurrent**: Run 1-2 services simultaneously

### Recommended Setup

- **GPU**: NVIDIA with 16GB+ VRAM (RTX 4080, RTX 4090, A5000)
- **Models**: 13B+ parameter LLMs, multiple models loaded
- **Concurrent**: Run all services simultaneously

### What Each Service Needs

| Service      | VRAM Usage | Model Examples            |
| ------------ | ---------- | ------------------------- |
| Ollama (7B)  | 4-6 GB     | llama2:7b, mistral:7b     |
| Ollama (13B) | 8-12 GB    | llama2:13b, codellama:13b |
| Ollama (70B) | 40+ GB     | llama2:70b (multi-GPU)    |
| TEI          | 2-4 GB     | BAAI/bge-large-en-v1.5    |
| SwarmUI      | 6-10 GB    | Stable Diffusion XL       |

**Note**: VRAM requirements are approximate and vary by model and quantization.

## Service Categories

### LLM Services

Local large language model inference with privacy and control.

**Ollama** - Primary LLM engine

- Run Llama 2, Mistral, CodeLlama, and 100+ models
- GPU acceleration for fast inference
- API compatible with OpenAI format
- Model library with one-command downloads
- Context window up to 128K tokens

**Open WebUI** - Modern chat interface

- ChatGPT-like experience for local models
- Multi-user support with authentication
- Conversation history and search
- RAG (Retrieval-Augmented Generation) support
- Plugin system for extensions
- Model switching and management

**LibreChat** - Advanced chat platform

- Multi-model support (Ollama, OpenAI, others)
- Conversation branching and editing
- Advanced prompt engineering tools
- Team collaboration features
- Extensive customization

See: [LLM Services](LLM-Services)

### Embedding Services

Transform text into vector representations for semantic search and RAG.

**Text Embeddings Inference (TEI)** - HuggingFace embedding server

- Produce embeddings for semantic similarity
- Support for popular embedding models
- GPU acceleration for batch processing
- OpenAI-compatible API format
- Use with Qdrant for vector search

See: [Embedding Services](Embedding-Services)

### Image Generation

Create AI-generated artwork locally with Stable Diffusion.

**SwarmUI** - Stable Diffusion interface

- ComfyUI backend integration
- Multiple model support (SD 1.5, SDXL, etc.)
- Advanced workflows and nodes
- ControlNet, LoRA, and VAE support
- Batch generation and queueing
- Persistent storage for models and outputs

See: [Image Generation](Image-Generation)

### Character AI

Interactive character-based AI conversations.

**RisuAI** - Character AI and roleplay

- Create and chat with AI characters
- Personality and background definitions
- Conversation branching
- Integration with local LLM backends
- Privacy-focused alternative to Character.AI

## Common Configuration

### Environment Variables

Most GenAI services share these common variables:

```bash
# User/group IDs
UID=1000
GID=1000

# GPU device
GPU_ID=0

# Data directories
DATA_DIR=/srv/appdata
PROJ_DIR=/srv/compose

# Domain for Traefik routing
TRAEFIK_ACME_DOMAIN=yourdomain.com
```

### Network Requirements

All services require these networks to exist:

```bash
cd /srv/compose/docker
docker nbs -f networks.toml
```

Networks used:

- `genai` - Internal AI service communication
- `database` - For chat history and user data
- `proxy` - For web UI access via Traefik

## Quick Start

### 1. Start Core Dependencies

```bash
# Start databases first
sudo composectl start database

# Start Ollama (LLM engine)
sudo composectl start genai-ollama
```

### 2. Download Models

```bash
# Download a 7B model (recommended for 8GB VRAM)
docker exec -it ollama ollama pull llama2:7b

# Or a smaller model for testing
docker exec -it ollama ollama pull phi:2.7b

# List downloaded models
docker exec -it ollama ollama list
```

### 3. Start Chat Interface

```bash
# Start Open WebUI
sudo composectl start genai-openwebui

# Access at: https://openwebui.yourdomain.com
```

### 4. Optional: Start Other Services

```bash
# Text embeddings for RAG
sudo composectl start genai-embedding

# Image generation
sudo composectl start genai-swarmui

# Character AI
sudo composectl start genai-risuai
```

## Model Management

### Popular Models

**General Purpose:**

- `llama2:7b` - Meta's Llama 2, balanced performance
- `mistral:7b` - Fast and capable, excellent quality
- `phi:2.7b` - Small but powerful, fits 4GB VRAM

**Coding:**

- `codellama:7b` - Code generation and explanation
- `deepseek-coder:6.7b` - Strong coding performance

**Specialized:**

- `neural-chat:7b` - Optimized for conversation
- `dolphin-mistral:7b` - Uncensored, creative responses

### Model Commands

```bash
# Pull model
docker exec ollama ollama pull model-name:tag

# List local models
docker exec ollama ollama list

# Remove model
docker exec ollama ollama rm model-name:tag

# Run model directly (test)
docker exec -it ollama ollama run llama2:7b
```

### Model Storage

Models stored in: `${DATA_DIR}/ollama/models`

**Storage requirements:**

- 7B models: 4-5 GB each
- 13B models: 8-10 GB each
- 70B models: 40+ GB each

## Performance Optimization

### GPU Optimization

```bash
# Check GPU usage
nvidia-smi

# Monitor GPU while running inference
watch -n 1 nvidia-smi

# Use custom GPU plugin
docker smi
```

### Memory Management

**Running multiple services:**

1. Prioritize by VRAM: Ollama > SwarmUI > TEI
2. Close unused models in Ollama
3. Use smaller quantized models (Q4 vs Q8)
4. Monitor with `nvidia-smi` regularly

### Model Quantization

Models use different quantization levels:

- **Q4** - 4-bit quantization (smaller, faster, lower quality)
- **Q5** - 5-bit (balanced)
- **Q8** - 8-bit (larger, slower, higher quality)
- **FP16** - Full precision (largest, best quality)

Choose based on available VRAM and quality needs.

## Use Cases

### Local ChatGPT Alternative

```
Ollama + Open WebUI
├── Privacy: All data stays local
├── No API costs
├── Offline capable
└── Multiple users supported
```

### RAG (Retrieval-Augmented Generation)

```
Ollama + Open WebUI + TEI + Qdrant
├── Upload documents to Open WebUI
├── TEI generates embeddings
├── Qdrant stores vectors
└── LLM answers questions about your docs
```

### Content Creation

```
SwarmUI + Ollama
├── Generate images with Stable Diffusion
├── Write captions and descriptions with LLM
├── Create consistent characters/scenes
└── Batch processing workflows
```

### Development Assistant

```
Ollama (codellama) + Open WebUI
├── Code generation and explanation
├── Debug assistance
├── Documentation writing
└── Regex and SQL generation
```

## Troubleshooting

### Out of Memory Errors

**Solutions:**

```bash
# Use smaller models
docker exec ollama ollama pull phi:2.7b

# Close unused services
sudo composectl stop genai-swarmui

# Check GPU memory
nvidia-smi

# Use model with lower quantization
docker exec ollama ollama pull llama2:7b-q4_0
```

### Slow Inference

**Causes:**

- GPU not detected (using CPU)
- Insufficient VRAM (swapping to RAM)
- Model too large for GPU

**Solutions:**

```bash
# Verify GPU access
docker smi

# Check VRAM usage
nvidia-smi

# Use faster model
docker exec ollama ollama pull mistral:7b
```

### Service Won't Start

**Solutions:**

```bash
# Check logs
composectl logs genai-ollama

# Verify dependencies
sudo composectl status database

# Check networks exist
docker network ls | grep genai

# Verify GPU available
nvidia-smi
```

## Security Considerations

### Network Isolation

- GenAI services isolated in `genai` network
- No direct internet access (internal network)
- Web UIs only accessible via Traefik

### Data Privacy

- All inference happens locally
- No data sent to external APIs
- Chat history stored in local database
- Models downloaded once, used offline

### Access Control

- Traefik handles authentication
- Open WebUI has built-in user management
- Consider VPN for remote access
- Firewall rules to restrict access

## Related Documentation

- [LLM Services](LLM-Services) - Ollama and chat interfaces
- [Embedding Services](Embedding-Services) - TEI configuration
- [Image Generation](Image-Generation) - SwarmUI setup
- [Database Stack](Database-Stack) - Storage for chat data
- [Network Topology](Network-Topology) - Network architecture

## Quick Reference

### Service Management

```bash
# Start services
sudo composectl start genai-ollama
sudo composectl start genai-openwebui
sudo composectl start genai-swarmui

# Check status
composectl status genai-ollama

# View logs
composectl logs -f genai-ollama

# Stop services
sudo composectl stop genai-ollama
```

### Model Management

```bash
# Pull model
docker exec ollama ollama pull llama2:7b

# List models
docker exec ollama ollama list

# Test model
docker exec -it ollama ollama run llama2:7b

# Remove model
docker exec ollama ollama rm llama2:7b
```

### Access Services

- Open WebUI: `https://openwebui.yourdomain.com`
- LibreChat: `https://librechat.yourdomain.com`
- SwarmUI: `https://swarmui.yourdomain.com`
- RisuAI: `https://risuai.yourdomain.com`
- Ollama API: `http://localhost:11434` (internal)
- TEI API: `http://localhost:8081` (internal)

---

**Next**: [LLM Services](LLM-Services) - Detailed Ollama and chat UI setup →
