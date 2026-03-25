# 🤖 AI-Powered RAG Chatbot

A production-ready **Retrieval-Augmented Generation (RAG) chatbot** built with **LangGraph**, **Groq LLM**, and **FAISS**. Upload PDF documents and chat with an AI that understands your content.

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-Latest-green)
![Streamlit](https://img.shields.io/badge/Streamlit-Latest-red)
![LangGraph](https://img.shields.io/badge/LangGraph-Workflow%20Orchestration-purple)
![Docker](https://img.shields.io/badge/Docker-Containerized-blue?logo=docker)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [API Endpoints](#api-endpoints)
- [Usage Guide](#usage-guide)
- [Development](#development)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Overview

This chatbot combines **Retrieval-Augmented Generation (RAG)** with **LangGraph orchestration** to provide intelligent, context-aware responses. Users can upload PDF documents, and the chatbot will:

1. **Extract and chunk** PDF content
2. **Create embeddings** using FastEmbed
3. **Store** vectors in FAISS for fast retrieval
4. **Retrieve relevant context** when answering questions
5. **Generate responses** using Groq's Llama 3.1 LLM

The system is **intelligent enough** to distinguish between:
- **PDF-related questions** (answered using document context)
- **General knowledge questions** (answered from LLM's knowledge)

---

## ✨ Features

✅ **PDF Knowledge Base** - Upload and process multiple PDF documents  
✅ **RAG Pipeline** - Intelligent context retrieval and injection  
✅ **LangGraph Workflow** - Structured, controlled execution flow  
✅ **FastAPI Backend** - RESTful API with CORS support  
✅ **Streamlit UI** - Beautiful, interactive web interface  
✅ **Health Checks** - Real-time backend status monitoring  
✅ **Docker Support** - One-command deployment  
✅ **Multi-turn Conversations** - Maintain chat history  
✅ **Fast Embeddings** - CPU-friendly, efficient vectorization  
✅ **FAISS Vector Store** - Ultra-fast similarity search  

---

## 🛠 Tech Stack

### Backend
| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Framework** | FastAPI | REST API server |
| **LLM** | Groq (Llama 3.1) | Language model for chat |
| **Orchestration** | LangGraph | Workflow control & execution |
| **Embeddings** | FastEmbed (BAAI/bge-small) | Text embeddings |
| **Vector Store** | FAISS | Similarity search |
| **Document Processing** | PyPDF | PDF extraction |
| **Text Splitting** | LangChain | Chunk content |

### Frontend
| Component | Technology |
|-----------|-----------|
| **Framework** | Streamlit | Interactive UI |
| **HTTP Client** | Requests | Backend communication |

### Infrastructure
| Component | Technology |
|-----------|-----------|
| **Containerization** | Docker | Application deployment |
| **Orchestration** | Docker Compose | Multi-service management |

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Streamlit Frontend                        │
│              (User Interface & Chat Display)                 │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTP Requests
                       ▼
        ┌──────────────────────────────┐
        │   FastAPI Backend (8000)     │
        ├──────────────────────────────┤
        │  POST /upload    - PDF host  │
        │  POST /chat      - Chat req  │
        │  GET  /health    - Check OK  │
        └──────────────────────────────┘
                       │
            ┌──────────┴──────────┐
            ▼                     ▼
    ┌───────────────┐     ┌──────────────────┐
    │  LangGraph    │     │   RAG Pipeline   │
    ├───────────────┤     ├──────────────────┤
    │ retriever →   │     │ 1. PDF ingestion │
    │ chatbot       │     │ 2. Chunking      │
    └───────────────┘     │ 3. Embeddings    │
            │             │ 4. FAISS store   │
            ▼             │ 5. Retrieval     │
    ┌───────────────┐     └──────────────────┘
    │ Groq LLM      │
    │(Llama 3.1)    │
    └───────────────┘
```

### Workflow (LangGraph)

```
START
  │
  ├─→ Retriever Node
  │   ├─ Check if documents loaded
  │   ├─ Extract last user message
  │   └─ Retrieve relevant context from FAISS
  │
  ├─→ Chatbot Node
  │   ├─ Build messages with system context
  │   ├─ Inject RAG context if available
  │   └─ Call Groq LLM for response
  │
  └─→ END (Return response)
```

---

## 📦 Prerequisites

### System Requirements
- **Python 3.12+**
- **pip** or **conda** (package manager)
- **Docker & Docker Compose** (for containerized deployment)
- **4GB+ RAM** (recommended)

### API Keys
- **Groq API Key** - Get free from [console.groq.com](https://console.groq.com)

---

## 🚀 Installation

### Option 1: Local Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/gd388/ai-powered-chatbot.git
cd chatbot
```

#### 2. Create Python Virtual Environment
```bash
cd RAG-CHATBOT-1
python3.12 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

#### 3. Install Dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

#### 4. Create `.env` File
```bash
cat > .env << EOF
GROQ_API_KEY=your_groq_api_key_here
BACKEND_URL=http://localhost:8000
EOF
```

#### 5. Run the Application
```bash
# Terminal 1 - Start FastAPI backend
uvicorn main:app --reload

# Terminal 2 - Start Streamlit frontend
streamlit run streamlit_app.py
```

**Frontend URL:** `http://localhost:8501`  
**Backend API:** `http://localhost:8000`  
**API Docs:** `http://localhost:8000/docs`

---

### Option 2: Docker Deployment

#### 1. Build & Run with Docker Compose
```bash
cd RAG-CHATBOT-1
docker compose up --build
```

#### 2. Set Environment Variables
Create a `.env` file:
```bash
GROQ_API_KEY=your_groq_api_key_here
```

Or pass directly:
```bash
GROQ_API_KEY=your_key docker compose up --build
```

#### 3. Access Services
- **Frontend:** `http://localhost:8501`
- **Backend API:** `http://localhost:8000`
- **API Documentation:** `http://localhost:8000/docs`

#### 4. Stop Services
```bash
docker compose down
```

---

## ⚙️ Configuration

### Environment Variables

Create `.env` file in `RAG-CHATBOT-1/`:

```env
# Required: Groq API Key
GROQ_API_KEY=gsk_your_api_key_here

# Optional: Backend URL (for frontend)
BACKEND_URL=http://localhost:8000

# Optional: LLM Model (default: llama-3.1-8b-instant)
LLM_MODEL=llama-3.1-8b-instant

# Optional: Temperature (default: 0)
LLM_TEMPERATURE=0
```

### LLM Model Options

Available Groq models:
- `llama-3.1-8b-instant` (default, fast)
- `llama-3.1-70b-versatile` (powerful)
- `mixtral-8x7b-32768` (multi-expert)

Update in [llm.py](RAG-CHATBOT-1/llm.py):
```python
model="llama-3.1-8b-instant"  # Change this
```

### RAG Tuning

Adjust in [rag.py](RAG-CHATBOT-1/rag.py):
```python
# Chunk size (bigger = more context, slower retrieval)
chunk_size=500

# Chunk overlap (for continuity)
chunk_overlap=50

# Retrieval count (how many chunks to retrieve)
k=4
```

---

## 🎮 Running the Application

### Local Mode

#### Start Backend
```bash
cd RAG-CHATBOT-1
source venv/bin/activate
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

#### Start Frontend (New Terminal)
```bash
cd RAG-CHATBOT-1
source venv/bin/activate
streamlit run streamlit_app.py
```

### Docker Mode

```bash
cd RAG-CHATBOT-1
docker compose up --build
```

### Using run.sh Script

```bash
# Local mode
./run.sh

# Docker mode
./run.sh --docker
```

---

## 📁 Project Structure

```
RAG-CHATBOT-1/
├── main.py                 # FastAPI application & endpoints
├── streamlit_app.py        # Streamlit UI
├── graph.py                # LangGraph workflow definition
├── nodes.py                # Workflow nodes (retriever, chatbot)
├── state.py                # ChatState TypedDict definition
├── rag.py                  # RAG pipeline (PDF, embeddings, FAISS)
├── llm.py                  # LLM initialization (Groq)
├── pdf.py                  # PDF utilities
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container image definition
├── docker-compose.yml      # Multi-container orchestration
├── run.sh                  # Startup script
├── .env                    # Environment variables (create this)
├── LANGGRAPH_EXPLAINED.md  # LangGraph documentation
└── README.md               # This file
```

### Key Files Explained

| File | Purpose |
|------|---------|
| **main.py** | FastAPI server with `/upload`, `/chat`, `/health` endpoints |
| **graph.py** | Defines LangGraph workflow (retriever → chatbot) |
| **nodes.py** | Implements retriever & chatbot nodes |
| **rag.py** | Handles PDF ingestion, embeddings, vector storage |
| **llm.py** | Groq LLM client initialization |
| **state.py** | ChatState type definition for LangGraph |
| **streamlit_app.py** | Interactive UI for chat & PDF upload |

---

## 🧠 How It Works

### Step-by-Step Execution

#### 1. **PDF Upload**
```
User uploads PDF
    ↓
FastAPI /upload endpoint receives file
    ↓
PyPDF extracts text from PDF
    ↓
LangChain splits text into chunks (500 chars, 50 overlap)
    ↓
FastEmbed creates embeddings for each chunk
    ↓
FAISS stores embeddings for fast retrieval
    ↓
Response: ✅ "Uploaded X chunks"
```

#### 2. **Chat with Context**
```
User sends message
    ↓
LangGraph retriever node:
    - Extract user query
    - Search FAISS for similar chunks
    - Return top 4 relevant chunks as context
    ↓
LangGraph chatbot node:
    - Combine system prompt + RAG context + messages
    - Send to Groq LLM
    - (If no docs: send general system prompt)
    ↓
Response returned to user
    ↓
Message added to conversation history
```

#### 3. **Intelligent Routing**

The chatbot is smart about context:

```python
# If documents are loaded:
SYSTEM_PROMPT = """
You are a helpful AI assistant.
The user has uploaded a PDF document. 
Relevant excerpts are provided below.

Rules:
1. Answer PDF questions using excerpts
2. General questions use your knowledge
3. Don't refuse general questions
"""

# If no documents:
SYSTEM_PROMPT = "You are a helpful assistant."
```

---

## 🔌 API Endpoints

### Health Check
```http
GET /health
```
**Response:**
```json
{
  "status": "ok",
  "rag_ready": true
}
```

### Upload PDF
```http
POST /upload
Content-Type: multipart/form-data

file: <pdf_file>
```
**Response:**
```json
{
  "filename": "document.pdf",
  "chunks": 42
}
```

### Chat
```http
POST /chat
Content-Type: application/json

{
  "messages": [
    {"role": "user", "content": "What is in the PDF?"},
    {"role": "assistant", "content": "..."}
  ]
}
```
**Response:**
```json
{
  "messages": [
    {"role": "user", "content": "What is in the PDF?"},
    {"role": "assistant", "content": "Based on the document..."}
  ]
}
```

---

## 💬 Usage Guide

### 1. Start the Application
```bash
# Option A: Local
./run.sh

# Option B: Docker
./run.sh --docker
```

### 2. Upload a PDF
1. Open Streamlit UI: `http://localhost:8501`
2. Use sidebar "File Upload" section
3. Select a `.pdf` file
4. Click "Upload"
5. Wait for processing (see "📚 RAG: documents loaded" in sidebar)

### 3. Chat with Your Document
1. Type your question in the chat box
2. Questions can be:
   - **PDF-related:** "What does chapter 3 say about X?"
   - **General:** "What's the capital of France?"
3. Press Enter to send
4. AI responds with context from PDF (if relevant)

### 4. Clear Conversation
- Click "🗑️ Clear conversation" in sidebar
- Resets chat history (PDF remains loaded)

### 5. Change Backend URL
- In sidebar, modify "FastAPI URL" field
- Useful for remote backends

---

## 🔧 Development

### Running Tests

Create `test_chatbot.py`:
```python
import requests

API_URL = "http://localhost:8000"

# Test health
response = requests.get(f"{API_URL}/health")
print(response.json())

# Test chat without documents
chat_request = {
    "messages": [
        {"role": "user", "content": "Hello!"}
    ]
}
response = requests.post(f"{API_URL}/chat", json=chat_request)
print(response.json())
```

Run:
```bash
python test_chatbot.py
```

### Debugging

#### Enable FastAPI logs
```bash
uvicorn main:app --reload --log-level debug
```

#### Check vector store
```python
# In Python shell
from rag import has_documents, _vector_store
print(f"Documents loaded: {has_documents()}")
print(f"Vector store: {_vector_store}")
```

#### Monitor Docker
```bash
docker compose logs -f backend
docker compose logs -f frontend
```

### Code Structure

```
graph.py (LangGraph workflow)
    ├── imports: StateGraph, ChatState, nodes
    ├── Creates: retriever_node, chatbot_node
    ├── Execution: retriever → chatbot
    └── Returns: compiled graph

nodes.py (Node implementations)
    ├── retriever_node()
    │   ├── Check if docs loaded
    │   ├── Extract user query
    │   └── Retrieve RAG context
    └── chatbot_node()
        ├── Build message list
        ├── Inject system prompt + context
        └── Call LLM

rag.py (Vector store management)
    ├── ingest_pdf() - Process PDFs
    ├── retrieve() - Search FAISS
    └── has_documents() - Check state
```

---

## 🐛 Troubleshooting

### Issue: "GROQ_API_KEY not found"
**Solution:**
```bash
# Create .env file
echo "GROQ_API_KEY=gsk_your_key" > .env

# Or export directly
export GROQ_API_KEY=gsk_your_key
uvicorn main:app --reload
```

### Issue: "Backend: offline ❌"
**Solution:**
1. Check backend is running: `http://localhost:8000/docs`
2. Verify no port conflicts: `lsof -i :8000`
3. Kill old process: `pkill -f uvicorn`
4. Restart: `uvicorn main:app --reload`

### Issue: "PDF Upload Fails"
**Solution:**
1. Ensure file is valid PDF
2. Check file size (shouldn't be >100MB)
3. View backend logs: `uvicorn main:app --reload --log-level debug`
4. Try different PDF

### Issue: "Out of Memory"
**Solution:**
1. Reduce chunk size: Set `chunk_size=250` in rag.py
2. Reduce retrieval count: Set `k=2` in rag.py
3. Use CPU-optimized embedding model
4. Close other applications

### Issue: "Slow Responses"
**Solution:**
1. Use faster LLM: `llama-3.1-8b-instant` (default is good)
2. Reduce `k` value in rag.py (fewer chunks = faster)
3. Increase chunk size (fewer chunks overall)
4. Clear vector store and reimport PDFs

### Issue: "Docker Build Fails"
**Solution:**
```bash
# Clean Docker
docker system prune -a

# Rebuild with no cache
docker compose build --no-cache

# Check Docker daemon
sudo systemctl start docker  # Linux
Docker app should be running  # macOS/Windows
```

### Issue: "Streamlit Won't Connect to Backend"
**Solution:**
1. In Streamlit, set BACKEND_URL to: `http://localhost:8000`
2. If Docker: `http://backend:8000`
3. Check both services running: `docker compose ps`

---

## 📊 Performance Metrics

| Component | Speed |
|-----------|-------|
| PDF Upload (10MB) | ~2-5s |
| Embedding Generation | ~100ms per chunk |
| FAISS Retrieval | ~10-20ms |
| LLM Response | ~1-3s (Groq is fast) |
| **Total Chat Latency** | **~2-5s** |

---

## 🔐 Security Notes

✅ **Best Practices Implemented:**
- Non-root Docker user
- No hardcoded secrets (use .env)
- CORS enabled for frontend
- Input validation on file uploads
- PDF-only file uploads

⚠️ **For Production:**
- Use environment variables for secrets
- Add authentication to FastAPI
- Implement rate limiting
- Use HTTPS/TLS
- Set CORS origins specifically
- Add request logging
- Implement user sessions

---

## 📜 License

This project is open source. Feel free to use, modify, and distribute.

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit changes: `git commit -m "Add feature"`
4. Push to branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📞 Support

- **Issues:** Open a GitHub Issue
- **Questions:** Check LANGGRAPH_EXPLAINED.md for LangGraph concepts
- **API Help:** Visit `http://localhost:8000/docs` for interactive API docs

---

## 🎓 Learning Resources

- [LangGraph Docs](https://langchain-ai.github.io/langgraph/)
- [FastAPI Docs](https://fastapi.tiangolo.com/)
- [Streamlit Docs](https://docs.streamlit.io/)
- [FAISS Documentation](https://github.com/facebookresearch/faiss)
- [Groq Models](https://console.groq.com/docs/models)

---

## 🎉 Acknowledgments

- Built with **LangChain** & **LangGraph**
- Powered by **Groq's Llama 3.1**
- Frontend with **Streamlit**
- Vector search via **FAISS**

---

**Happy Chatting! 🚀**
