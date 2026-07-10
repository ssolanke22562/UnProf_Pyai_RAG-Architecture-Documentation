# RAG Architecture Playground & Verifier

An interactive, full-stack playground designed to visualize, debug, and learn the mechanics of **Retrieval-Augmented Generation (RAG)**. This tool lets you ingest custom documents (PDF, TXT, MD), view how text chunking and embeddings are generated, search and explore a vector database in real-time, and run grounded query responses using local mock synthesis or the Gemini API.

---

## 🌟 Key Features

- **End-to-End RAG Ingest & Query Pipeline**: Upload files (`.pdf`, `.txt`, `.md`) or paste raw text, automatically split them into overlapping chunks, generate dense vector embeddings, index them, and query them.
- **Interactive FAISS Vector DB Explorer**: Browse the contents of your local vector database, view individual chunk texts, and inspect vector representations (first 8 dimensions previewed) along with their corresponding vector IDs and source attribution.
- **Dynamic FAISS Index Tuning**: Swap indexing algorithms on the fly:
  - **`IndexFlatL2`**: Exact brute-force L2 search.
  - **`IndexIVFFlat`**: Inverted File Index with K-Means clustering for sub-linear search.
  - **`IndexHNSW`**: Hierarchical Navigable Small World Graph search for high-speed logarithmic searches.
- **Live Pipeline Visualizer & Step-by-Step Logs**: Read granular, real-time logging of what happens at every stage of ingestion (parsing, chunking parameters, embedding generation) and retrieval (query encoding, similarity scoring, prompt assembly, and model completion).
- **Hybrid Generation Engine**:
  - **Mock LLM**: A structured local synthesis mode that summarizes facts from matching document chunks without external API dependencies.
  - **Gemini API**: Grounded generative AI responses using the `gemini-2.5-flash` model via the new `google-genai` SDK.

---

## 🏗️ System Architecture

The project consists of an offline data preparation pipeline and an online retrieval-generation loop:

```mermaid
flowchart TD
    %% Styling
    classDef Ingestion fill:#e3f2fd,stroke:#0d47a1,stroke-width:2px,color:#0d47a1;
    classDef Storage fill:#efebe9,stroke:#3e2723,stroke-width:2px,color:#3e2723;
    classDef Online fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px,color:#1b5e20;
    classDef LLM fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#e65100;

    subgraph Preparation [Phase 1: Offline Ingestion Pipeline]
        A[Raw Files: PDF, TXT, MD] --> B[Data Parsing & Text Extraction]:::Ingestion
        B --> C[Recursive Character Chunking]:::Ingestion
        C --> D[Embedding Model: all-MiniLM-L6-v2]:::Ingestion
        D --> E[(FAISS Vector Storage)]:::Storage
    end

    subgraph QueryLoop [Phase 2: Online Retrieval & Generation]
        User([User Query]) --> F[Query Embedding Generator]:::Online
        F --> G[FAISS Similarity Search]:::Online
        E -.->|Lookup Vectors| G
        G -->|Top-K Matches & Similarity Scores| H[Prompt Assembly & Context Injection]:::Online
        User -->|Raw Query Text| H
        H -->|Grounded System Prompt| I[Gemini 2.5 Flash / Mock Synthesis]:::LLM
        I --> Output([Grounded Response])
    end
```

---

## 🛠️ Technology Stack

- **Backend Framework**: [FastAPI](https://fastapi.tiangolo.com/) (Python 3.8+)
- **Vector Database**: [FAISS (Facebook AI Similarity Search)](https://github.com/facebookresearch/faiss)
- **Embedding Model**: [Sentence-Transformers](https://sbert.net/) (`all-MiniLM-L6-v2`, 384-dimensional dense embeddings, local run)
- **LLM SDK**: [google-genai](https://github.com/google/generative-ai-python) (serving `gemini-2.5-flash`)
- **PDF Parser**: [pypdf](https://github.com/py-pdf/pypdf)
- **Frontend GUI**: Vanilla HTML5, CSS3 Grid/Flexbox, JavaScript (ES6+), FontAwesome Icons

---

## 🚀 Quick Start & Installation

### 1. Prerequisites
Make sure you have Python 3.8 or higher installed on your system.

### 2. Clone the Repository
```bash
git clone https://github.com/ssolanke22562/UnProf_Pyai_RAG-Architecture-Documentation.git
cd UnProf_Pyai_RAG-Architecture-Documentation
```

### 3. Set Up Virtual Environment
It is highly recommended to use a virtual environment:
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```
*(Note: On first startup, the application will automatically download the `all-MiniLM-L6-v2` embedding model, which is approximately 90MB).*

### 5. Run the Application
Run the FastAPI development server:
```bash
python main.py
```
Or with custom ports/hosts:
```bash
python main.py --host 127.0.0.1 --port 8000
```
Open your browser and navigate to **`http://127.0.0.1:8000`** to access the playground.

---

## ⚙️ How It Works

### Step 1: Ingestion & Chunking
- When a document is uploaded, it is read and cleaned.
- The text is split using **Recursive Character Chunking** which splits by paragraphs (`\n\n`), single lines (`\n`), sentences (`. `), and spaces (` `) to keep semantically related content in the same chunk.
- Overlaps are maintained at chunk boundaries to prevent loss of context.

### Step 2: Vector Search & FAISS
- The user's query is vectorized via the same Sentence-Transformer model.
- FAISS calculates the distance between the query vector and all stored chunks.
- If L2 distance search is used, the system converts L2 distance into a similarity score:
  $$\text{Similarity} = \frac{1}{1 + \text{L2\_Distance}}$$
- The top-K chunks are retrieved.

### Step 3: Grounded Completion
- The retrieved chunks are structured into a system prompt.
- The LLM (Gemini 2.5 Flash) is explicitly instructed to answer the user query *only* based on the context. If the context does not contain the answer, the LLM will decline to hallucinate, solving the knowledge lookup issue.

---

## 📡 API Reference

The backend exposes several FastAPI REST endpoints:

- **`GET /`** - Serves the HTML frontend interface.
- **`GET /api/config`** - Returns current configuration parameters (Index Type, Total Indexed Chunks, Model Load status).
- **`GET /api/logs`** - Returns in-memory logs generated by ingestion/query processing.
- **`GET /api/chunks`** - Returns all stored chunks, vector dimension metadata, and vector previews.
- **`POST /api/ingest-text`** - Ingests a raw text string with custom parameters.
- **`POST /api/ingest-file`** - Multipart file upload (`.pdf`, `.txt`, `.md`) for ingestion.
- **`POST /api/query`** - Runs query similarity search and generates grounded responses.
- **`POST /api/clear`** - Clears the FAISS index and chunk metadata.

---

## 📄 License
This project is open-source and licensed under the MIT License.
