# ResearchMind – Multi-Agent AI Research System

ResearchMind is an AI-powered research assistant that combines Agentic AI, Retrieval-Augmented Generation (RAG), FAISS Vector Search, and Google Gemini to generate research reports and answer questions from uploaded PDF documents.

The system uses multiple specialized AI agents that collaborate to search, retrieve, analyze, and generate content.

---

## Features

### Multi-Agent Research Pipeline

ResearchMind simulates a team of AI agents:

- Search Agent
  - Searches and gathers relevant information.

- Reader Agent
  - Extracts and processes retrieved content.

- Writer Agent
  - Generates detailed research reports.

- Critic Agent
  - Reviews and evaluates report quality.

---

### PDF Question Answering (RAG)

Users can upload PDF documents and ask questions directly from them.

The system:

1. Extracts text from PDFs
2. Splits text into chunks
3. Creates vector embeddings
4. Stores embeddings in FAISS
5. Retrieves relevant chunks
6. Uses Gemini to generate answers from retrieved context

---

### Vector Database Integration

- FAISS Vector Store
- Semantic Search
- Similarity Retrieval
- Context-Aware Question Answering

---

### User Interface

Built using Streamlit with:

- Research dashboard
- Agent pipeline visualization
- PDF upload functionality
- Research report generation
- RAG-based Q&A system

---

## Architecture

```text
User Query / PDF
        │
        ▼
 Text Extraction
        │
        ▼
    Chunking
        │
        ▼
   Embeddings
        │
        ▼
   FAISS Index
        │
        ▼
Similarity Search
        │
        ▼
Retrieved Context
        │
        ▼
    Gemini LLM
        │
        ▼
Final Answer / Report
```

---

## Tech Stack

| Category | Technology |
|-----------|------------|
| LLM | Google Gemini |
| Framework | LangChain |
| Workflow | Agentic AI |
| Vector Database | FAISS |
| RAG | Retrieval-Augmented Generation |
| Frontend | Streamlit |
| PDF Processing | PyPDF |
| Search Tool | Tavily API |
| Embeddings | Google Generative AI Embeddings |
| Language | Python |

---

## Project Structure

```text
Multi-agent-research-system/
│
├── app.py
├── agents.py
├── pipeline.py
├── rag.py
├── tools.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/ResearchMind.git

cd ResearchMind
```

### Create a Virtual Environment

```bash
python -m venv venv
```

### Activate the Environment

Windows:

```bash
venv\Scripts\Activate.ps1
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file in the root directory:

```env
GOOGLE_API_KEY=your_gemini_api_key

TAVILY_API_KEY=your_tavily_api_key
```

---

## Running the Application

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

## Sample Workflow

### Research Report Generation

Input:

```text
Artificial Intelligence in Healthcare
```

Output:

```text
A detailed AI-generated research report created by
multiple collaborating agents.
```

### PDF Question Answering

Upload:

```text
Computer Architecture Assignment.pdf
```

Question:

```text
What is CPI?
```

Output:

```text
A context-aware answer generated using retrieved
PDF content and Gemini.
```

---

## Future Improvements

- Multi-PDF Retrieval
- Citation Support
- LangGraph Integration
- Research Report Export (PDF)
- Chat History
- Persistent Vector Database
- Source Referencing
- Hybrid Web + PDF Retrieval
- Agent Memory
- Research Report Scoring Dashboard

---

## Learning Outcomes

This project demonstrates:

- Agentic AI Design
- LangChain Workflows
- Retrieval-Augmented Generation (RAG)
- Vector Databases (FAISS)
- Semantic Search
- Prompt Engineering
- LLM Integration
- Streamlit Application Development
- End-to-End AI System Design

---

## Author

**Avanya Khandelwal**

B.Tech Electronics and Computer Engineering  
Thapar Institute of Engineering and Technology

---

If you found this project useful, consider starring the repository.