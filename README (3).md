# 📚 Semantic Knowledge Search System

## 🚀 Project Overview

**Semantic Knowledge Search System** is a full-stack Retrieval-Augmented Generation (RAG) web application built to solve a real internship problem statement: internal organizational documents (PDFs, DOCX, FAQs) are scattered across folders and chats, making it slow and unreliable to find a specific answer through manual or keyword-based search.

The system lets a user ask a plain-English question and get a grounded answer pulled directly from the relevant documents — along with the source document name, its location (page/section), and a similarity score — instead of returning a list of files to search through manually.

The assistant enables users to:

* Ask natural-language questions against a **permanent company knowledge base**
* Optionally **upload a single file** (resume, report, policy, JD, etc.) and ask questions scoped to just that file, without touching the permanent knowledge base
* **Upload multiple related files** and get a document-wise, side-by-side comparison for the same question (Version-Aware Q&A)
* See exactly **where every answer came from**, with source document, location, and a similarity/confidence score
* Get useful answers even from **short or incomplete queries** (e.g. "company", "location") via automatic query rewriting
* Get correct answers for **short factual fields** (names, dates, headings) that pure semantic search tends to miss, via hybrid keyword/heading fallback

---

## 🧠 Architecture

The system follows a full extraction → chunking → embedding → retrieval → generation pipeline, with a clear separation between the permanent knowledge base and temporary, session-only uploads:

```
Company Documents (PDF / DOCX / TXT)      Uploaded File(s) (PDF / DOCX / TXT)
            │                                          │
            ▼                                          ▼
┌─────────────────────────────┐          ┌─────────────────────────────┐
│  Text Extraction              │          │  Text Extraction              │
│  pypdf / python-docx          │          │  pypdf / python-docx          │
└─────────────────────────────┘          └─────────────────────────────┘
            │                                          │
            ▼                                          ▼
┌─────────────────────────────┐          ┌─────────────────────────────┐
│  Overlapping, section-aware   │          │  Overlapping, section-aware   │
│  chunking (with metadata)     │          │  chunking (with metadata)     │
└─────────────────────────────┘          └─────────────────────────────┘
            │                                          │
            ▼                                          ▼
┌─────────────────────────────┐          ┌─────────────────────────────┐
│  Embeddings                   │          │  Embeddings                   │
│  sentence-transformers        │          │  sentence-transformers        │
│  (all-MiniLM-L6-v2)           │          │  (all-MiniLM-L6-v2)           │
└─────────────────────────────┘          └─────────────────────────────┘
            │                                          │
            ▼                                          ▼
┌─────────────────────────────┐          ┌─────────────────────────────┐
│  Persistent ChromaDB store    │          │  Temporary, in-memory store   │
│  (survives across sessions)   │          │  (cleared after the session)  │
└─────────────────────────────┘          └─────────────────────────────┘
            │                                          │
            └───────────────────┬──────────────────────┘
                                 ▼
                        User asks a question
                                 │
                                 ▼
                    ┌───────────────────────┐
                    │  Query Rewriter         │
                    │  (expands short/vague   │
                    │  queries, rejects       │
                    │  meaningless input)     │
                    └───────────────────────┘
                                 │
                                 ▼
                    ┌───────────────────────┐
                    │  Hybrid Retrieval       │
                    │  Semantic search +      │
                    │  keyword fallback +     │
                    │  heading-aware match    │
                    └───────────────────────┘
                                 │
                                 ▼
                    ┌───────────────────────┐
                    │  LLM (Groq API)         │
                    │  generates a grounded   │
                    │  answer from context    │
                    └───────────────────────┘
                                 │
                                 ▼
                Answer + Source + Location + Similarity Score
```

For multi-document comparison, each uploaded file is chunked and searched **separately**, the retrieved context is grouped document-wise, and the LLM is prompted to produce a document-by-document comparison rather than a single merged answer.

---

## ✨ Core Features

### 1️⃣ Company Knowledge Base Search (default mode)
Ask a question with no file uploaded, and the system searches a **persistent** vector store built ahead of time from a folder of organizational documents. Answers come back with the source document, its location, and a similarity score.

### 2️⃣ Single Uploaded File Q&A
Upload one PDF, DOCX, or TXT file, and questions are answered **exclusively from that file** — useful for resumes, job descriptions, one-off reports, or policies that shouldn't be mixed into the permanent knowledge base. The file can be cleared at any time to return to knowledge-base search.

### 3️⃣ Multi-Document Version-Aware Q&A
Upload two or more related files (e.g. multiple job descriptions, old vs. new policy versions) and ask a single question. Each document is searched independently, and the system returns a structured, document-wise comparison highlighting differences rather than one blended answer.

### 4️⃣ Hybrid Retrieval
Pure semantic (vector) search can miss short, exact-match fields like a company name, date, or invoice number. To handle this, uploaded-file retrieval combines:
- **Semantic search** — meaning-based similarity via embeddings
- **Keyword fallback** — checks whether important query terms appear directly in a chunk
- **Heading-aware matching** — recognizes labelled fields like `Company:`, `Location:`, `Skills:`, `Responsibilities:`

### 5️⃣ Query Rewriting
Short or vague inputs like `company` or `location` are automatically rewritten into complete standalone questions (e.g. *"What is the company name mentioned in the document?"*) before retrieval. Meaningless input (random letters, single stray words) is detected and the user is asked to enter a proper question instead of running a pointless search.

### 6️⃣ Source Citation & Similarity Score
Every answer is displayed with the source document name, its page/section location, and a similarity or match score, so the user can verify exactly where the answer came from rather than trusting an unsupported LLM response.

### 7️⃣ Separation of Permanent vs. Temporary Data
Company documents are embedded once and stored persistently in ChromaDB. Anything a user uploads is processed and embedded **only in memory for that session** and never written into the permanent knowledge base — keeping personal/temporary documents isolated from organizational data.

---

## 🛠️ Tech Stack

| Component | Choice | Why |
|---|---|---|
| Backend / Web Framework | **Flask** | Lightweight, quick to stand up a working web app with routes for search, upload, and comparison |
| LLM (answer generation) | **Groq API — Llama 3.1 8B** | Very fast, low-cost inference for grounded answer generation |
| Embeddings | **Hugging Face `sentence-transformers/all-MiniLM-L6-v2`** | Free, local, lightweight, strong for short-chunk semantic similarity (384-dim vectors) |
| Vector Database | **ChromaDB** | Free, local, persistent storage for the knowledge base; also supports temporary in-memory collections for uploads |
| Orchestration | **LangChain** | Ready-made document/embedding interfaces, reduces boilerplate |
| PDF parsing | **pypdf** | Text and page-wise extraction from PDF files |
| DOCX parsing | **python-docx** | Paragraph and section-aware extraction from Word files |
| Config / secrets | **python-dotenv** | Keeps the Groq API key in a `.env` file instead of hardcoding it |
| Frontend | HTML + CSS (Flask templates) | Simple, dependency-free interface for asking questions, uploading, and comparing |

---

## 📁 Project Structure

```
Project/
├── app.py                # Flask app — routes, UI, upload & comparison logic
├── main.py               # CLI to build/rebuild or query the company vector database
├── extract.py             # Extracts text from PDF, DOCX, and TXT files
├── chunk.py               # Splits extracted text into overlapping chunks with metadata
├── embed.py               # Generates embeddings, manages persistent + temporary ChromaDB stores
├── query.py               # Semantic search against the persistent company knowledge base
├── rag.py                 # Groq LLM calls — normal answers, comparison answers, query rewriting
├── .env                    # Stores the Groq API key securely
│
├── documents/              # Permanent company knowledge base source files
├── uploads/                 # Temporary user-uploaded files (session-only)
├── vector_db/               # Persistent ChromaDB storage for the company knowledge base
└── __pycache__/             # Auto-generated Python cache
```

---

## 🧩 How Retrieval Works

A question is handled differently depending on the active mode:

* **Company knowledge base search** (default, no file uploaded) → semantic search against the persistent ChromaDB store
* **Single uploaded file** → semantic search + keyword/heading fallback, scoped only to that file's temporary chunks
* **Multi-document comparison** → each uploaded file is searched independently, results are grouped document-wise, and the LLM is prompted to generate a structured, per-document comparison with key differences
* Every query first passes through the **query rewriter**, which expands short/incomplete input into a full question or rejects it if it's not meaningful

---

## ⚙️ Setup

```bash
# 1. Clone and create a virtual environment
git clone <your-repo-url>
cd semantic-knowledge-search-system
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS/Linux

# 2. Install dependencies
pip install flask chromadb langchain langchain-community sentence-transformers groq python-dotenv pypdf python-docx

# 3. Set up API key in a .env file
GROQ_API_KEY=your_groq_key

# 4. Build the company knowledge base (place source files in documents/ first)
python main.py
# then choose: build

# 5. Run the app
python app.py
```

Then open the app locally in your browser.

---

## 📌 How to Use

1. **Ask a question directly** — with no file uploaded, the system searches the company knowledge base by default
2. **Upload a single file** to ask questions scoped only to that document, then clear it to return to knowledge-base search
3. **Upload multiple related files** in the comparison section and ask one question to get a document-wise comparison
4. Every answer is shown with its **source document, location, and similarity/match score** for verification

---

## 🔍 Known Limitations / Honest Gaps

* **No authentication or role-based access** — the current build is a single-user prototype; documents and uploads aren't tied to user accounts
* **Answer quality depends on extraction quality** — if text is poorly extracted from a PDF (e.g. scanned or complex layout), retrieval and answers degrade accordingly
* **Works best on well-headed documents** — hybrid retrieval's heading-aware matching relies on documents having reasonably clear section labels
* **Requires an internet connection** to reach the Groq API for answer generation
- **Basic source display** — the UI shows source document, location, and score, but doesn't yet highlight the exact matching passage inline
* **Built and tested for one user at a time**, not concurrent multi-user load

---

## 🎯 What This Project Demonstrates

Built as an internship deliverable against a real problem statement, with design choices driven by concrete retrieval failures rather than assumed to work out of the box:

* Naive keyword search breaks down as soon as a user's phrasing (e.g. "office timings") differs from the document's own wording (e.g. "working hours") — semantic embeddings close this gap
* Semantic similarity alone under-performs on short, exact-match fields (names, dates, headings); a keyword + heading-aware fallback measurably improves recall on these cases
* Chunking with overlap matters — splitting text naively can separate a fact from the heading that gives it meaning
* Keeping session-based uploaded-file embeddings fully separate (in-memory only) from the persistent company knowledge base is essential so temporary personal documents never leak into shared data
* Comparing multiple documents well requires searching and grouping context **per document** before generation — merging everything into one retrieval pass loses which document said what
* Short or vague user input ("company", "location") is common in real usage; rewriting it into a full question before retrieval, rather than searching it as-is or rejecting it outright, meaningfully improves the user experience
* Source citation (document name, location, similarity score) is what makes a RAG answer trustworthy enough to use in a company setting, rather than being just another chatbot

---

## 📄 License

This project was built as an internship deliverable and learning exercise in RAG system design. Feel free to fork, learn from, or build on it.
