# 🧠 MCP-RAG: Intelligent Retrieval-Augmented Generation via Model Context Protocol

<div align="center">

**Semantic ML knowledge retrieval + live web search, served through a production-grade MCP server.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastMCP](https://img.shields.io/badge/FastMCP-Server-FF6B6B?style=for-the-badge)](https://github.com/jlowin/fastmcp)
[![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-DC143C?style=for-the-badge&logo=qdrant&logoColor=white)](https://qdrant.tech)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-Embeddings-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-8B5CF6?style=for-the-badge)](CONTRIBUTING.md)

</div>

---

## 🌟 Introduction

**MCP-RAG** is a production-ready intelligent retrieval system that combines the power of **Retrieval-Augmented Generation (RAG)** with the **Model Context Protocol (MCP)**. It exposes two powerful tools through a FastMCP server:

1. **ML FAQ Retrieval** — semantic search over a curated machine learning knowledge base stored in Qdrant
2. **Bright Data Web Search** — real-time Google search via Bright Data's proxy infrastructure for any out-of-domain query

Whether you're building an AI assistant, a knowledge agent, or a research tool, this project gives you a plug-and-play MCP backend that any LLM client can query intelligently.

---

## 📐 System Architecture

```mermaid
flowchart TD
    A[LLM Client / MCP Host] -->|Tool call| B[FastMCP Server\n127.0.0.1:8080]

    B --> C{Route by Query Type}

    C -->|ML-related query| D[machine_learning_faq_retrieval_tool]
    C -->|General / web query| E[bright_data_web_search_tool]

    D --> F[EmbedData\nnomic-ai/nomic-embed-text-v1.5]
    F --> G[Qdrant Vector DB\nml_faq_collection]
    G --> H[Top-3 Semantic Chunks]
    H --> B

    E --> I[Bright Data Proxy\nbrd.superproxy.io:33335]
    I --> J[Google Search API\nbrd_json=1]
    J --> K[Organic Results List]
    K --> B

    B -->|Context returned| A
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 **Semantic Retrieval** | Query the ML FAQ using natural language; returns top-3 semantically similar chunks |
| 🌐 **Live Web Search** | Falls back to real-time Google search via Bright Data for general queries |
| ⚡ **FastMCP Integration** | Exposes both tools as first-class MCP tools for any compatible LLM client |
| 🧮 **HuggingFace Embeddings** | Uses `nomic-ai/nomic-embed-text-v1.5` (768-dim) for high-quality dense embeddings |
| 📦 **Qdrant Vector DB** | Persistent, on-disk vector storage with DOT similarity and quantization search |
| 🔄 **Batched Ingestion** | Efficient batch embedding and upload pipeline with tqdm progress tracking |
| 🔐 **Env-based Auth** | Bright Data credentials loaded securely from `.env` |

---

## 🗂️ Repository Structure

```
mcp-rag/
├── server.py            # FastMCP server with tool definitions
├── rag_code.py          # EmbedData, QdrantVDB, Retriever classes + FAQ data
├── notebook.ipynb       # Development & experimentation notebook
├── .env                 # Environment variables (not committed)
├── .env.example         # Template for environment setup
├── requirements.txt     # Python dependencies
├── hf_cache/            # Local HuggingFace model cache (auto-created)
└── README.md            # This file
```

---

## 🧩 Concept Explainers

### What is MCP (Model Context Protocol)?
MCP is an open protocol by Anthropic that standardizes how LLMs connect to external tools and data sources. Rather than hardcoding tool logic in prompt chains, MCP lets you expose tools as typed endpoints that any compatible LLM host can discover and call dynamically.

### What is RAG (Retrieval-Augmented Generation)?
RAG augments LLM responses by retrieving relevant documents from an external knowledge base before generation. Instead of relying solely on the model's parametric memory, the retrieved context is injected at inference time — making responses grounded, up-to-date, and accurate.

### What is Qdrant?
Qdrant is a high-performance open-source vector database optimized for similarity search. It stores embedding vectors alongside payloads (text, metadata) and supports advanced filtering, quantization, and on-disk storage for large-scale deployments.

### What are Embeddings?
Embeddings are dense numerical representations of text in a high-dimensional space. Semantically similar texts produce geometrically close embeddings, enabling "meaning-based" search rather than keyword matching.

### What is Semantic Search?
Semantic search retrieves documents based on meaning rather than exact word overlap. A query like "how to prevent overfitting" will match "avoid overfitting using dropout and regularization" — even with no shared keywords.

---

## 🛠️ Installation

### Prerequisites

- Python 3.10+
- Docker (for Qdrant)
- A [Bright Data](https://brightdata.com) account

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/mcp-rag.git
cd mcp-rag
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate      # Linux/macOS
venv\Scripts\activate         # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

**`requirements.txt`**:
```
fastmcp
qdrant-client
llama-index-embeddings-huggingface
tqdm
requests
python-dotenv
```

### 4. Start Qdrant via Docker

```bash
docker run -d -p 6333:6333 -p 6334:6334 \
  -v $(pwd)/qdrant_storage:/qdrant/storage \
  qdrant/qdrant
```

Verify it's running at: [http://localhost:6333/dashboard](http://localhost:6333/dashboard)

### 5. Set Up Environment Variables

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

Edit `.env`:
```env
BRIGHT_DATA_USERNAME=your_brightdata_username
BRIGHT_DATA_PASSWORD=your_brightdata_password
```

### 6. Ingest Data into Qdrant

Run the notebook `notebook.ipynb` end-to-end, or execute the ingestion steps directly:

```python
from rag_code import EmbedData, QdrantVDB, new_faq_text

embeddata = EmbedData(batch_size=32)
embeddata.embed(new_faq_text)

database = QdrantVDB("ml_faq_collection")
database.define_client()
database.create_collection()
database.ingest_data(embeddata)
```

### 7. Start the MCP Server

```bash
python server.py
```

Output:
```
Starting MCP server at http://127.0.0.1:8080 on port 8080
```

---

## 🔧 MCP Tool Reference

### Tool 1: `machine_learning_faq_retrieval_tool`

**Purpose**: Retrieves top-3 semantically relevant ML FAQ entries from Qdrant.

| Parameter | Type | Description |
|---|---|---|
| `query` | `str` | Natural language question about machine learning |

**Returns**: `str` — Top-3 context chunks joined by `---`

**Example call** (from any MCP client):
```json
{
  "tool": "machine_learning_faq_retrieval_tool",
  "arguments": {
    "query": "How do I avoid overfitting in neural networks?"
  }
}
```

**Example response**:
```
Question 9: How do I avoid overfitting?
Answer 9: Use techniques like cross-validation, regularization, pruning (for trees), and dropout (for neural nets).

---

Question 15: What are signs of overfitting?
Answer 15: High accuracy on training data but poor generalization to test or validation data.

---

Question 8: Is it good to use all features available?
Answer 8: Not always. Irrelevant or redundant features can reduce performance and increase overfitting.
```

---

### Tool 2: `bright_data_web_search_tool`

**Purpose**: Performs a live Google search via Bright Data's residential proxy network. Best for non-ML queries or current events.

| Parameter | Type | Description |
|---|---|---|
| `query` | `str` | Any natural language search query |

**Returns**: `list[str]` — Organic search results from Google

**Example call**:
```json
{
  "tool": "bright_data_web_search_tool",
  "arguments": {
    "query": "latest advances in transformer architectures 2025"
  }
}
```

---

## ⚙️ Environment Variables

| Variable | Required | Description |
|---|---|---|
| `BRIGHT_DATA_USERNAME` | ✅ Yes | Your Bright Data proxy username |
| `BRIGHT_DATA_PASSWORD` | ✅ Yes | Your Bright Data proxy password |

**`.env.example`**:
```env
BRIGHT_DATA_USERNAME=your_username
BRIGHT_DATA_PASSWORD=your_password
```

---

## 🔄 How It Works

```
1. LLM client sends a tool call to the MCP server
         ↓
2. FastMCP routes the call to the appropriate Python function
         ↓
3a. ML query → EmbedData generates query embedding
              → Qdrant performs DOT-product similarity search
              → Top-3 chunks returned as context string
         ↓
3b. General query → Bright Data proxy formats Google search URL
                  → requests fetches JSON results
                  → Organic results list returned
         ↓
4. Context returned to LLM client for response generation
```

---

## 📊 ML FAQ Knowledge Base

The built-in FAQ covers 20 essential ML best practices:

| Topic | Questions Covered |
|---|---|
| Problem Setup | First steps, metrics selection |
| Data Preprocessing | Cleaning, normalization, missing values |
| Feature Engineering | Selection, importance, redundancy |
| Model Training | Train/val/test splits, cross-validation |
| Regularization | Overfitting, underfitting, dropout |
| Hyperparameters | Grid search, Bayesian optimization |
| Advanced Methods | Ensembles, deep learning, data leakage |
| Evaluation | Classification metrics, regression metrics |
| Deployment Concerns | Interpretability, compliance |

---

## 🚀 Future Improvements

- [ ] **Streaming responses** — Stream retrieved context back chunk-by-chunk
- [ ] **Hybrid search** — Combine dense (semantic) + sparse (BM25) retrieval for better recall
- [ ] **PDF / document ingestion** — Ingest PDFs, markdown files, or web pages into the vector DB
- [ ] **Multi-agent MCP support** — Chain multiple MCP servers for specialized domain routing
- [ ] **Conversation memory** — Maintain multi-turn context across MCP tool calls
- [ ] **Authentication middleware** — API key or JWT auth for production MCP deployments
- [ ] **UI dashboard** — Admin panel for managing collections, monitoring queries, viewing analytics
- [ ] **Reranking** — Add a cross-encoder reranker after initial retrieval for higher precision
- [ ] **Multi-collection routing** — Automatically select the right Qdrant collection based on query intent

---

## 🎯 Potential Use Cases

- **AI coding assistants** — Retrieve ML documentation on demand during code generation
- **Slack/Teams bots** — Answer ML questions for data science teams in real-time
- **Educational platforms** — Serve FAQ answers to students learning ML concepts
- **Research tools** — Combine local knowledge + live web search for literature review
- **Enterprise chatbots** — Plug custom domain FAQs into any MCP-compatible LLM agent

---

## 📚 Learning Outcomes

Building this project gives you hands-on experience with:

- Designing and exposing **MCP tools** with FastMCP
- Building end-to-end **RAG pipelines** from embedding to retrieval
- Working with **Qdrant** for production vector storage (collections, indexing, quantization)
- Using **HuggingFace embedding models** via LlamaIndex wrappers
- Integrating **third-party proxy APIs** (Bright Data) for real-time web data
- Structuring **modular Python** AI systems (data, retrieval, server layers separated cleanly)

---

## 💡 Why This Project Matters

Most RAG tutorials stop at a Jupyter notebook. This project goes further:

- It wraps RAG inside an **MCP server**, making it compatible with any modern LLM toolchain
- It handles **two retrieval modes** — offline semantic search and live web search — with intelligent routing
- It demonstrates **production patterns**: batched ingestion, environment-based config, proper error handling, and typed interfaces
- It's a **complete, deployable system** — not just a proof-of-concept

This architecture is directly applicable to building real AI agents, enterprise knowledge systems, and LLM-powered developer tools.

---

## 🐛 Troubleshooting

### Qdrant not running
```
ConnectionRefusedError: [Errno 111] Connection refused
```
➜ Make sure the Docker container is running: `docker ps | grep qdrant`  
➜ Restart it: `docker run -p 6333:6333 qdrant/qdrant`

---

### Embedding model download issues
```
OSError: Can't load tokenizer for 'nomic-ai/nomic-embed-text-v1.5'
```
➜ Ensure you have internet access for the first run (model is cached locally after)  
➜ Check `hf_cache/` directory exists and has write permissions  
➜ Set `HF_HOME` env var if you want a custom cache path

---

### Proxy authentication failure
```
407 Proxy Authentication Required
```
➜ Double-check `BRIGHT_DATA_USERNAME` and `BRIGHT_DATA_PASSWORD` in your `.env`  
➜ Ensure your Bright Data subscription is active and the zone is enabled  
➜ Try regenerating credentials from the Bright Data dashboard

---

### Port conflict on 8080
```
OSError: [Errno 98] Address already in use
```
➜ Find the conflicting process: `lsof -i :8080`  
➜ Kill it: `kill -9 <PID>`  
➜ Or change the port in `server.py`: `port=8081`

---

### SSL verification errors (Bright Data)
```
SSLError: CERTIFICATE_VERIFY_FAILED
```
➜ This is expected — the code sets `ssl._create_default_https_context = ssl._create_unverified_context` and `verify=False` intentionally for the Bright Data proxy  
➜ Do not use `verify=False` for requests outside the proxy context

---

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes with clear, descriptive commits
4. Ensure your code follows the existing style (no linter enforced, but keep it clean)
5. Open a Pull Request with a description of what you've changed and why

Please open an issue first for major changes or new tool proposals.

---

## 📄 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

## 📬 Contact

Built with ❤️ by **Tashir Ahmad**

[![Portfolio](https://img.shields.io/badge/Portfolio-tashir--portfolio.vercel.app-0EA5E9?style=flat-square)](https://tashir-portfolio.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-@tashir--ahmad-181717?style=flat-square&logo=github)](https://github.com/your-username)

---

<div align="center">

*If this project helped you, consider giving it a ⭐ — it means a lot!*

</div>
