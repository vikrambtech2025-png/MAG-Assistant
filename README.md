<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-1.43%2B-red?logo=streamlit" alt="Streamlit">
  <img src="https://img.shields.io/badge/LLM-Ollama%20%7C%20OpenAI%20%7C%20Gemini-green" alt="LLM Providers">
  <img src="https://img.shields.io/badge/license-MIT-brightgreen" alt="License">
</p>

<div align="center">
  <h1>🧠 MAG Assistant</h1>
  <p><strong>Memory-Augmented Generation</strong> — An AI assistant that remembers every conversation.</p>
  <p><em>Built with Streamlit · SentenceTransformers · FAISS · Hybrid Search</em></p>
</div>

---

## Overview

MAG is a conversational AI assistant with **persistent memory**. Unlike standard chatbots that treat every interaction in isolation, MAG stores, retrieves, and learns from past conversations to deliver contextually aware, personalized responses.

### How it works

```
User Message
     │
     ▼
┌─────────────────┐
│  Query Analyzer  │  ← Intent classification + sentiment + entity extraction
│  (llm/query.py)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│ Hybrid Retriever │────▶│  FAISS (semantic)│
│ (memory/retriever)│     ├─────────────────┤
│                   │     │ TF-IDF (keyword)│
│                   │     ├─────────────────┤
│                   │     │  Word overlap   │
└────────┬────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐
│  Prompt Builder  │  ← Memories + history + intent hints + COT reasoning
│  (llm/prompt.py)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LLM Provider    │  ← Ollama / OpenAI / Gemini
│  (llm/provider.py)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Memory Saver     │  ← Extract facts + compute importance + store
│ (memory/manager) │
└─────────────────┘
```

## Features

- **🧠 Persistent Memory** — Facts and preferences survive across sessions (SQLite + FAISS)
- **🔍 Hybrid Search** — Semantic (FAISS) + keyword (TF-IDF) fusion for optimal memory retrieval
- **🎯 Intent Detection** — Classifies queries into 8+ categories for context-aware responses
- **😊 Sentiment Analysis** — Tracks user mood for empathetic interactions
- **🧹 Memory Consolidation** — Auto-merges duplicates, prunes low-importance memories
- **💬 Streaming Responses** — Real-time token-by-token generation
- **🌐 Multi-Provider** — Supports Ollama (local), OpenAI, and Gemini
- **📱 Clean UI** — Dark theme with Streamlit, memory timeline, connection status

## Quick Start

### Prerequisites
- Python 3.10+
- [Ollama](https://ollama.com) (for local inference)

### Setup

```bash
# Clone the repo
git clone https://github.com/vikrambtech2025-png/MAG-Assistant.git
cd MAG-Assistant

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
.venv\Scripts\Activate     # Windows

# Install dependencies
pip install -r requirements.txt

# Configure
cp .env.example .env
# Edit .env: set LLM_PROVIDER=ollama, MODEL=llama3.2:1b

# Pull an Ollama model
ollama pull llama3.2:1b

# Run
streamlit run streamlit_app.py
```

Open **http://localhost:8501** and start chatting.

> **Detailed setup**: See [SETUP.md](SETUP.md) for full instructions.

## Project Structure

```
MAG-Flask/
├── streamlit_app.py         # Main application entry point
├── config.py                # Environment-based configuration
├── requirements.txt         # Dependencies
├── SETUP.md                 # Detailed setup guide
├── .env.example             # Environment variable template
├── .gitignore
├── LICENSE
│
├── memory/                  # Memory layer
│   ├── models.py            # SQLAlchemy ORM models
│   ├── database.py          # Database session management
│   ├── embeddings.py        # SentenceTransformer + FAISS index
│   ├── manager.py           # Memory CRUD + importance scoring
│   ├── retriever.py         # Hybrid FAISS/TF-IDF retrieval
│   └── consolidator.py      # Duplicate merging + pruning
│
├── llm/                     # Language model layer
│   ├── provider.py          # Multi-provider LLM client
│   ├── prompt.py            # Chain-of-thought prompt builder
│   ├── query.py             # Query analysis + sentiment
│   └── summarizer.py        # Conversation summarization
│
├── tests/                   # Pytest test suite
├── .streamlit/              # Streamlit theme
└── instance/                # Runtime data (gitignored)
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `LLM_PROVIDER` | `openai` | `ollama`, `openai`, or `gemini` |
| `MODEL` | `gpt-4.1-mini` | Model name per provider |
| `OPENAI_API_KEY` | — | OpenAI API key |
| `GEMINI_API_KEY` | — | Google Gemini API key |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama server URL |
| `EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | SentenceTransformer model |
| `MEMORY_IMPORTANCE_THRESHOLD` | `0.65` | Minimum importance to save |
| `TOP_K_MEMORIES` | `5` | Memories retrieved per query |

## Running Tests

```bash
pytest tests/ -v
```

## License

[MIT](LICENSE) © Vikram B Tech
