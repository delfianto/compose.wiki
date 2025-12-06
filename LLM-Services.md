# LLM Services

Local large language model inference with Ollama and modern chat interfaces (Open WebUI and LibreChat) for private, cost-free AI conversations.

## Overview

The LLM stack provides everything needed to run ChatGPT-like experiences locally:

- **Ollama** - LLM inference engine (backend)
- **Open WebUI** - ChatGPT-style interface (frontend)
- **LibreChat** - Advanced multi-model chat platform (frontend)

All inference happens on your hardware with complete privacy and no API costs.

## Ollama - LLM Inference Engine

**Service**: `genai-ollama` (`/srv/compose/genai/ollama`)

### Purpose

Ollama is the core inference engine that runs large language models locally with GPU acceleration.

### Features

- **100+ Models** - Llama 2, Mistral, CodeLlama, Phi, and more
- **GPU Acceleration** - Fast inference with NVIDIA GPUs
- **OpenAI-Compatible API** - Drop-in replacement for OpenAI API
- **Easy Model Management** - One-command model downloads
- **Context Windows** - Up to 128K tokens for long conversations
- **Quantization Support** - Multiple precision levels (Q4, Q5, Q8)

### Configuration

**Ports:**

- 11434 - HTTP API (internal genai network)

**GPU:**

- Requires NVIDIA GPU with 4GB+ VRAM minimum
- 8GB+ recommended for 7B models
- 16GB+ for 13B models

**Storage:**

- Models: `${DATA_DIR}/ollama/models`
- Typical model size: 4-10 GB each

**Environment** (`.env.local`):

```bash
UID=1000
GID=1000
GPU_ID=0
DATA_DIR=/srv/appdata
```

### Deployment

```bash
# Start Ollama
sudo composectl start genai-ollama

# Check status
composectl status genai-ollama

# View logs
composectl logs -f genai-ollama
```

### Model Management

**Pull models:**

```bash
# Recommended 7B models (8GB VRAM)
docker exec ollama ollama pull llama2:7b
docker exec ollama ollama pull mistral:7b
docker exec ollama ollama pull codellama:7b

# Smaller models (4GB VRAM)
docker exec ollama ollama pull phi:2.7b
docker exec ollama ollama pull tinyllama:1.1b

# Larger models (16GB+ VRAM)
docker exec ollama ollama pull llama2:13b
docker exec ollama ollama pull codellama:34b
```

**List models:**

```bash
docker exec ollama ollama list
```

**Remove models:**

```bash
docker exec ollama ollama rm model-name:tag
```

**Test model directly:**

```bash
docker exec -it ollama ollama run llama2:7b
# Type your prompt and press Enter
# Type /bye to exit
```

### Popular Models

| Model              | Size  | VRAM | Best For                  |
| ------------------ | ----- | ---- | ------------------------- |
| llama2:7b          | 3.8GB | 6GB  | General purpose, balanced |
| mistral:7b         | 4.1GB | 6GB  | Fast, high quality        |
| phi:2.7b           | 1.6GB | 4GB  | Small, efficient          |
| codellama:7b       | 3.8GB | 6GB  | Code generation           |
| neural-chat:7b     | 4.1GB | 6GB  | Conversations             |
| dolphin-mistral:7b | 4.1GB | 6GB  | Creative, uncensored      |

### API Usage

**OpenAI-compatible endpoint:**

```
http://ollama:11434/v1/
```

**Python example:**

```python
import requests

response = requests.post('http://localhost:11434/api/generate',
    json={
        "model": "llama2:7b",
        "prompt": "Why is the sky blue?",
        "stream": False
    }
)
print(response.json()['response'])
```

**cURL example:**

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama2:7b",
  "prompt": "Hello, world!",
  "stream": false
}'
```

## Open WebUI - Chat Interface

**Service**: `genai-openwebui` (`/srv/compose/genai/openwebui`)

### Purpose

Open WebUI provides a modern, ChatGPT-like interface for interacting with local LLMs through Ollama.

### Features

- **ChatGPT-Style Interface** - Familiar, intuitive design
- **Multi-User Support** - User accounts and authentication
- **Conversation History** - Search and organize chats
- **RAG Support** - Upload documents for context
- **Model Switching** - Choose models per conversation
- **Plugin System** - Extend functionality
- **Responsive Design** - Works on desktop and mobile

### Configuration

**Access:** `https://openwebui.${TRAEFIK_ACME_DOMAIN}`

**Dependencies:**

- Ollama (for LLM inference)
- Database (MongoDB/PostgreSQL for user data)

**Storage:**

- User data: `${DATA_DIR}/openwebui`
- Uploaded files: `${DATA_DIR}/openwebui/uploads`

**Environment** (`env/openwebui.env`):

```bash
OLLAMA_BASE_URL=http://ollama:11434
WEBUI_AUTH=true
WEBUI_SECRET_KEY=change-this-secret
```

### Deployment

```bash
# Ensure dependencies are running
sudo composectl start database genai-ollama

# Start Open WebUI
sudo composectl start genai-openwebui

# Check status
composectl status genai-openwebui

# Access: https://openwebui.yourdomain.com
```

### First-Time Setup

1. Navigate to `https://openwebui.yourdomain.com`
2. Create admin account (first user becomes admin)
3. Sign in with your credentials
4. Select model from dropdown (e.g., llama2:7b)
5. Start chatting!

### Features

**RAG (Document Upload):**

1. Click document icon in chat
2. Upload PDF, TXT, MD files
3. Ask questions about uploaded content
4. Requires embedding service (TEI)

**Model Management:**

- Switch models mid-conversation
- Compare responses from different models
- Configure model parameters (temperature, top_p)

**User Management:**

- Admin can create/delete users
- User roles and permissions
- Personal chat history per user

## LibreChat - Advanced Chat Platform

**Service**: `genai-librechat` (`/srv/compose/genai/librechat`)

### Purpose

LibreChat is a more advanced chat platform with conversation branching, prompt engineering tools, and multi-model support.

### Features

- **Multi-Model Support** - Ollama, OpenAI, Anthropic, etc.
- **Conversation Branching** - Edit messages and create alternate paths
- **Prompt Library** - Save and reuse prompts
- **Advanced Controls** - Fine-tune model parameters
- **Collaboration** - Share conversations
- **Extensive Customization** - Themes, plugins, presets

### Configuration

**Access:** `https://librechat.${TRAEFIK_ACME_DOMAIN}`

**Dependencies:**

- Ollama (for local models)
- Database (MongoDB for conversations)

**Environment:**

```bash
ENDPOINTS=ollama
OLLAMA_BASE_URL=http://ollama:11434
```

### Deployment

```bash
# Start dependencies
sudo composectl start database genai-ollama

# Start LibreChat
sudo composectl start genai-librechat

# Access: https://librechat.yourdomain.com
```

## Use Cases

### General Q&A and Research

```
Use: Open WebUI + Ollama (llama2:7b or mistral:7b)
- Ask questions on any topic
- Get explanations and summaries
- Creative writing assistance
- Brainstorming ideas
```

### Code Development

```
Use: Open WebUI + Ollama (codellama:7b)
- Generate code snippets
- Explain code functionality
- Debug error messages
- Write documentation
- Convert between languages
```

### Document Analysis (RAG)

```
Use: Open WebUI + Ollama + TEI + Qdrant
1. Upload PDF/documents to Open WebUI
2. TEI generates embeddings
3. Qdrant stores vectors
4. Ask questions about document content
5. LLM answers with document context
```

### Creative Writing

```
Use: Open WebUI + Ollama (dolphin-mistral:7b or neural-chat:7b)
- Story writing and continuation
- Character development
- Dialogue generation
- Plot ideas
- Worldbuilding
```

## Performance Optimization

### GPU Memory Management

**Check VRAM usage:**

```bash
nvidia-smi
watch -n 1 nvidia-smi  # Real-time monitoring
```

**Optimize VRAM:**

- Close unused models in Ollama
- Use lower quantization (Q4 instead of Q8)
- Reduce context window size
- Use smaller models (7B instead of 13B)

### Model Selection by VRAM

**4GB VRAM:**

- phi:2.7b
- tinyllama:1.1b
- llama2:7b-q4_0 (quantized)

**8GB VRAM:**

- llama2:7b
- mistral:7b
- codellama:7b
- neural-chat:7b

**16GB+ VRAM:**

- llama2:13b
- codellama:34b
- mixtral:8x7b

### Inference Speed

Factors affecting speed:

- GPU compute capability
- Model size (smaller = faster)
- Quantization level
- Context length
- Batch size

Typical performance (RTX 4090):

- 7B model: 50-100 tokens/sec
- 13B model: 30-50 tokens/sec
- 34B model: 15-25 tokens/sec

## Troubleshooting

### Ollama Won't Start

```bash
# Check GPU access
docker smi

# Verify logs
composectl logs genai-ollama

# Ensure GPU_ID is correct
cat /srv/compose/genai/ollama/.env.local | grep GPU_ID

# Test GPU in container
docker exec ollama nvidia-smi
```

### Model Download Fails

```bash
# Check disk space
df -h ${DATA_DIR}

# Check logs
docker logs ollama

# Try pulling manually
docker exec ollama ollama pull llama2:7b

# Check internet connection from container
docker exec ollama ping -c 3 ollama.ai
```

### Open WebUI Can't Connect to Ollama

```bash
# Verify Ollama is running
docker ps | grep ollama

# Check Open WebUI logs
composectl logs genai-openwebui | grep -i ollama

# Verify network connectivity
docker exec openwebui ping -c 3 ollama

# Check OLLAMA_BASE_URL setting
grep OLLAMA /srv/compose/genai/openwebui/env/openwebui.env
```

### Out of Memory

```bash
# Check VRAM
nvidia-smi

# Solutions:
# 1. Use smaller model
docker exec ollama ollama pull phi:2.7b

# 2. Remove unused models
docker exec ollama ollama list
docker exec ollama ollama rm large-model:tag

# 3. Restart Ollama to clear memory
sudo composectl restart genai-ollama
```

### Slow Responses

**Causes:**

- Model running on CPU (GPU not detected)
- Insufficient VRAM (swapping to RAM)
- Large context window
- Model too large for GPU

**Solutions:**

- Verify GPU with `docker smi`
- Use smaller model or lower quantization
- Reduce context window in UI settings
- Close other GPU-using services

## Best Practices

1. **Start with 7B models** - Balanced performance and quality
2. **Test models before downloading many** - Each is 4-10 GB
3. **Monitor VRAM usage** - Prevent out-of-memory crashes
4. **Use quantized models** - Faster with minimal quality loss
5. **Regular backups** - Export conversations from Open WebUI
6. **Keep models updated** - Re-pull to get improvements
7. **Configure context window** - Match your typical use case

## Related Documentation

- [GenAI Overview](GenAI-Overview) - Complete AI/ML stack
- [Embedding Services](Embedding-Services) - TEI for RAG
- [Database Stack](Database-Stack) - Storage for conversations
- [Service Management](Service-Management) - Using composectl

## Quick Reference

### Service Management

```bash
# Start services
sudo composectl start genai-ollama
sudo composectl start genai-openwebui
sudo composectl start genai-librechat

# Check status
composectl status genai-ollama

# View logs
composectl logs -f genai-openwebui
```

### Model Commands

```bash
# Pull model
docker exec ollama ollama pull llama2:7b

# List models
docker exec ollama ollama list

# Test model
docker exec -it ollama ollama run mistral:7b

# Remove model
docker exec ollama ollama rm model:tag

# Model info
docker exec ollama ollama show llama2:7b
```

### Access Services

- **Open WebUI**: `https://openwebui.yourdomain.com`
- **LibreChat**: `https://librechat.yourdomain.com`
- **Ollama API**: `http://localhost:11434` (internal)

### Storage Locations

```
${DATA_DIR}/
├── ollama/
│   └── models/          # LLM models (4-10GB each)
├── openwebui/           # User data and conversations
│   ├── uploads/         # Uploaded documents
│   └── database/        # SQLite or connection config
└── librechat/           # LibreChat data
```

---

**Next**: [Embedding Services](Embedding-Services) - TEI for semantic search →
