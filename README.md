# DocuSearch: AI-Powered Document Intelligence (RAG)

A powerful Retrieval-Augmented Generation (RAG) application that enables semantic search and conversational AI over PDF documents. This project leverages OpenAI's language models and Pinecone's vector database to provide accurate, context-aware information retrieval.

## 🚀 Core Features & Capabilities

- **Intelligent PDF Ingestion**: High-fidelity text extraction using `PyPDF2`, mapping content to specific page numbers for precise source attribution.
- **Advanced Text Chunking**: Implements LangChain's `RecursiveCharacterTextSplitter` with a chunk size of **1000 characters** and **200 characters overlap**. This ensures semantic continuity across chunks and prevents context loss at boundaries.
- **High-Dimensional Vectorization**: Utilizes OpenAI's `text-embedding-ada-002` to generate 1536-dimensional embeddings that capture deep semantic relationships within the text.
- **Dynamic Query Refinement**: Automatically transforms raw user queries into search-optimized prompts using GPT models to significantly enhance retrieval recall.
- **Semantic Similarity Search**: Powered by Pinecone, the system performs cosine similarity searches to find the most relevant document sections in milliseconds.
- **Context-Aware Generation**: The LLM synthesizes responses by combining retrieved chunks with the previous conversation history, providing a seamless multi-turn chat experience.
- **Multi-Model Flexibility**: 
  - `gpt-3.5-turbo`: Optimized for speed and cost-effectiveness.
  - `gpt-4`: High reasoning capability for complex document analysis.
  - `gpt-4o`: The flagship multimodal model for the best balance of speed and intelligence.

## 🛠️ Technical Architecture

The application implements a robust RAG pipeline:
1. **Extraction**: Document parsing and metadata (page number) extraction via `PyPDF2`.
2. **Indexing**: 
   - Chunking via `RecursiveCharacterTextSplitter`.
   - Vectorization via `OpenAI Embeddings`.
   - Persistence in `Pinecone Vector Database` with text and page metadata.
3. **Retrieval**: 
   - Query refinement through LLM.
   - Vector search with a default `score_threshold` of **0.65** and `top_k = 1`.
4. **Augmentation & Generation**: Prompt Engineering that strictly constrains the model to provide evidence-based answers with page citations.

## ⚙️ Configuration & Environment

### Prerequisites
- Python 3.8+
- Active OpenAI Account (with API keys and usage credits)
- Pinecone Account (Free Serverless tier works perfectly)

## ⚙️ Setup & Installation

1. **Clone the repository**:
   ```bash
   git clone <your-repo-url>
   cd document-search-using-vector-embeddings-openai-rag
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Environment Variables**:

   **On Windows (PowerShell)**:
   ```powershell
   $env:OPENAI_API_KEY="your-api-key"
   $env:PINECONE_API_KEY="your-api-key"
   $env:PINECONE_HOST="your-pinecone-host"
   ```

   **On Linux/macOS**:
   ```bash
   export OPENAI_API_KEY='your-api-key'
   export PINECONE_API_KEY='your-api-key'
   export PINECONE_HOST='your-pinecone-host'
   ```

## 🏃 Operation Guide

1. **Launch the Server**:
   ```bash
   python app.py
   ```
2. **Access the Web UI**: Open your browser to `http://127.0.0.1:5000`.
3. **Workflow Steps**:
   - **Upload**: Select a PDF. It is securely saved to a local `uploads` directory.
   - **Process**: Click **Process File**. This triggers the extraction and embedding pipeline.
   - **Chat**: Enter questions. The system will Cite the **Page Number** from which it retrieved the info.
   - **Terminate**: Click **End Session** to securely delete the local file and clear all vectors from the Pinecone index.

## 🧠 System Architecture

The application follows a standard RAG pipeline:
1. **Extraction**: `PyPDF2` parses the document.
2. **Chunking**: `RecursiveCharacterTextSplitter` creates overlapping segments.
3. **Embedding**: Segments are converted to vectors via OpenAI.
4. **Retrieval**: User queries are vectorized and compared against the index.
5. **Generation**: The LLM synthesizes an answer using the top-ranked segments.

---
*Note: This project is designed for demonstration and testing. Ensure proper security measures are implemented before use in a production environment.*
