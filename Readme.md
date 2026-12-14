# DocuMind AI — RAG-Based Document Intelligence

An AI-powered document question-answering application that uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from PDF documents and generate context-aware responses.

The project focuses on document intelligence, semantic retrieval, vector embeddings, and LLM integration, with legal documents as an example use case.

## Key Features

- PDF document upload and text extraction.
- Document chunking with configurable overlap.
- Local embedding generation through Ollama.
- FAISS-based vector indexing and similarity search.
- Context-aware question answering using DeepSeek-R1 through Groq.
- Context-restricted prompting designed to reduce unsupported responses.
- Interactive Streamlit interface.

## Technology Stack

| Category | Technology |
|---|---|
| Programming | Python 3.11 |
| Interface | Streamlit |
| RAG Framework | LangChain |
| Embedding Integration | Ollama |
| Configured Embedding Model | DeepSeek-R1 14B |
| LLM Integration | Groq API |
| Vector Store | FAISS |
| Document Processing | PDFPlumber |
| Dependency Management | Pipenv, pip |

## RAG Architecture

```mermaid
flowchart TD
    A[PDF Document] --> B[PDF Text Extraction]
    B --> C[Document Chunking]
    C --> D[Ollama Embeddings]
    D --> E[FAISS Vector Store]
    F[User Question] --> G[Similarity Search]
    E --> G
    G --> H[Retrieved Context]
    H --> I[LangChain Prompt]
    F --> I
    I --> J[Groq LLM]
    J --> K[Streamlit Response]
```

## Technical Implementation

### Document Processing

PDF documents are processed using PDFPlumber and divided into smaller text chunks using LangChain's RecursiveCharacterTextSplitter.

- Chunk size: 1,000 characters
- Chunk overlap: 200 characters

### Semantic Retrieval

Document chunks are converted into embeddings using Ollama and indexed in FAISS. Similarity search retrieves relevant document segments based on the user's question.

### Context-Aware Generation

Retrieved document content is combined with the user's question through a structured LangChain prompt and passed to the configured Groq model.

The prompt instructs the model to answer using the supplied context and acknowledge unavailable information rather than inventing an answer.

## Engineering Challenges and Approaches

| Challenge | Approach |
|---|---|
| Processing lengthy documents | Recursive text chunking |
| Preserving context between chunks | Overlapping text segments |
| Retrieving relevant information | FAISS vector similarity search |
| Reducing unsupported responses | Context-restricted prompting |
| Integrating retrieval and generation | LangChain pipeline |

## Project Structure

```text
DocuMind AI/
├── main.py
├── frontend.py
├── rag_pipeline.py
├── vector_database.py
├── vectorstore/
├── requirements.txt
├── Pipfile
├── Pipfile.lock
├── universal_declaration_of_human_rights.pdf
└── Readme.md
```

| File | Responsibility |
|---|---|
| main.py | Integrated PDF upload and RAG application |
| frontend.py | Earlier Streamlit interface using the sample document pipeline |
| rag_pipeline.py | Document retrieval and response generation |
| vector_database.py | PDF processing, embeddings, and FAISS indexing |
| vectorstore/ | Local vector index storage |

## Installation and Setup

### Prerequisites

- Python 3.11
- Git
- Ollama
- Groq API key

### 1. Clone the Repository

```bash
git clone https://github.com/Mishra-16/Ai-Lawyer-Using-RAG.git
cd Ai-Lawyer-Using-RAG
```

### 2. Create a Virtual Environment

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Prepare Ollama

Install Ollama and ensure its local service is running.

The current implementation is configured with:

```bash
ollama pull deepseek-r1:14b
```

### 5. Configure Groq

Set the GROQ_API_KEY environment variable using your own API credentials.

Never commit API keys or other sensitive credentials to GitHub.

The configured generation model is deepseek-r1-distill-llama-70b. Confirm its current availability through Groq before running the application.

### 6. Create the Upload Directory

On macOS or Linux:

```bash
mkdir -p pdfs
```

On Windows, create a folder named pdfs in the project directory if it does not already exist.

### 7. Run the Application

```bash
streamlit run main.py
```

Open:

http://localhost:8501

Upload a PDF document, enter a question, and submit it to generate a response based on retrieved document content.

## Current Limitations

- Supports one uploaded PDF at a time.
- Rebuilds the document vector index for each submitted question.
- Requires a running Ollama service and access to the Groq API.
- Model availability and embedding compatibility depend on the installed services.
- Generated responses may contain inaccuracies.
- Retrieved document context is sent to Groq for response generation. Avoid uploading confidential documents without appropriate authorization.

This application is intended for educational and informational purposes and does not provide professional legal advice.

## Future Enhancements

- Persistent vector index reuse.
- Multi-document retrieval.
- Source references and page-level citations.
- Retrieval accuracy evaluation.
- Improved error handling and response streaming.
- Deployment-ready configuration.

## Credits

Project maintained and adapted by Gaurav Mishra.

Original project reference:
https://github.com/AIwithhassan/ai-lawyer-rag-with-deepseek

## Connect

[Portfolio](https://gaurav16.vercel.app) |
[LinkedIn](https://www.linkedin.com/in/gaurav-mishra08/) |
[GitHub](https://github.com/Mishra-16)