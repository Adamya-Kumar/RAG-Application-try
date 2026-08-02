# Rag Application

## 1. Project Requirements (Most Important)

Write down exactly what your application should do.

Example:

### Functional Requirements

* Upload a PDF.
* Extract text from the PDF.
* Split text into chunks.
* Generate embeddings.
* Store embeddings in a vector database.
* User asks questions.
* Retrieve relevant chunks.
* Send retrieved context + question to an LLM.
* Display the answer.
* Maintain conversation history.

### Non-functional Requirements

* Response time under 5 seconds.
* Support PDFs up to 20 MB.
* Simple UI.
* Local vector database.
* Modular code.

---

## 2. Architecture Diagram

Draw the entire flow.

```text
User
   │
   ▼
Upload PDF
   │
   ▼
PDF Loader
   │
   ▼
Text Splitter
   │
   ▼
Embedding Model
   │
   ▼
Vector Database
   │
   ▼
──────────────────────────────

User Question
   │
   ▼
Embedding
   │
   ▼
Retriever
   │
   ▼
Top K Chunks
   │
   ▼
LLM
   │
   ▼
Answer
```

This helps you understand where every component belongs.

---

## 3. Folder Structure

Before coding, decide the project structure.

```text
rag-app/
│
├── app.py
├── config.py
├── requirements.txt
│
├── data/
│   └── pdfs/
│
├── src/
│   ├── loader.py
│   ├── splitter.py
│   ├── embeddings.py
│   ├── vectordb.py
│   ├── retriever.py
│   ├── llm.py
│   └── chain.py
│
├── utils/
│   └── helper.py
│
└── README.md
```

---

## 4. Tech Stack Document

Decide everything beforehand.

| Component     | Choice                                 |
| ------------- | -------------------------------------- |
| Language      | Python                                 |
| LLM           | Gemini or OpenAI                       |
| Framework     | LangChain                              |
| Vector DB     | ChromaDB                               |
| Embeddings    | Gemini Embeddings or OpenAI Embeddings |
| PDF Loader    | PyPDFLoader                            |
| Text Splitter | RecursiveCharacterTextSplitter         |
| UI            | Streamlit                              |
| Environment   | Python venv                            |

---

## 5. User Flow

```text
Open App

↓

Upload PDF

↓

Click Process

↓

Embeddings Created

↓

Ask Question

↓

Retriever Finds Chunks

↓

LLM Generates Answer

↓

Conversation Continues
```

---

## 6. Environment Variables

Create a `.env` file.

```text
GOOGLE_API_KEY=
OPENAI_API_KEY=
```

---

## 7. Requirements File

Example:

```text
langchain
langchain-community
langchain-google-genai
chromadb
streamlit
pypdf
python-dotenv
```

---

## 8. README

Include:

* Project overview
* Features
* Installation
* Setup
* Run instructions
* Screenshots
* Tech stack
* Future improvements

---

## 9. Development Plan

Break the project into milestones.

* Day 1: PDF loading
* Day 2: Text splitting
* Day 3: Embeddings
* Day 4: ChromaDB integration
* Day 5: Retrieval
* Day 6: LLM integration
* Day 7: Conversation memory
* Day 8: Streamlit UI
* Day 9: Testing
* Day 10: Deployment

---

## 10. Testing Checklist

Before considering the project complete, verify:

* PDF uploads successfully.
* Text extraction works correctly.
* Chunks are created.
* Embeddings are generated.
* Chunks are stored in the vector database.
* Retrieval returns relevant chunks.
* LLM answers using the retrieved context.
* Follow-up questions work.
* Empty or invalid PDFs are handled gracefully.
* Large PDFs don't crash the application.

---

### Recommended scope for your first production-style RAG project

Since you're learning GenAI development, keep the first version focused but well-structured:

* ✅ PDF upload
* ✅ Text extraction
* ✅ Chunking
* ✅ Embeddings
* ✅ ChromaDB
* ✅ Retriever
* ✅ Gemini/OpenAI LLM
* ✅ Conversation history
* ✅ Streamlit UI
* ✅ Clean modular code
* ✅ Logging
* ✅ README with architecture diagram
