
**Install ollama**

`curl -fsSL https://ollama.com/install.sh | sh`

**Verify**

`ollama --version`

**Pull Model**

`ollama pull qwen3:8b`

**Run Model**

`ollama run qwen3:8b`

**Serve if not already, serving**

`ollama serve`

**Creare Virtual Environment**

`python -m venv venv`

**Install libraries**

`pip install langchain langchain-community langchain-core langchain-ollama chromadb sentence-transformers pypdf python-dotenv unstructured[pdf] tiktoken`

**Pull Embedding Model**

`ollama pull nomic-embed-text`

**Run:**

`python rag_local.py`

`python agent_local.py`



