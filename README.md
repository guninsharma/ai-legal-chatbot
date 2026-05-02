# ⚖️ LegalEase AI — Legal Document Intelligence

> **RAG-powered case file assistant — upload a legal PDF, ask questions in plain language, get answers grounded in the document.**

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-black?style=flat-square&logo=next.js)
![Gemini](https://img.shields.io/badge/Gemini-2.5_Flash-4285F4?style=flat-square&logo=google&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-pgvector-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

---

<div align="center">
  <img src="assets/legalease-1.jpeg" width="45%" alt="LegalEase Chat Interface" />
  <img src="assets/legalease-2.jpeg" width="45%" alt="LegalEase Document Analysis" />
</div>

## What is LegalEase AI?

LegalEase AI is a full-stack legal document intelligence platform built for advocates. Upload a case file — FIR, contract, rental agreement, court judgment — and the system parses it, embeds it into a vector database, and lets you query it conversationally. Responses stream in real time and cite the exact page and chunk they came from.

Beyond Q&A: the system auto-generates a case summary, scores contract risk, tags key clauses, extracts deadlines, and supports cross-case search across your entire document corpus. Voice input and text-to-speech in 22 Indian languages make it accessible beyond text-literate users.

---

## Architecture

```
Browser (Next.js 15)
    │
    └─ /api/* proxied by next.config.ts →
         │
         ▼
    FastAPI on :8000
         │
         ├─ routers/upload.py     ← PDF ingestion + chunking + embedding
         │
         ├─ routers/chat.py       ← RAG pipeline + SSE streaming chat
         │
         ├─ routers/search.py     ← Cross-case cosine similarity search
         │
         ├─ routers/tags.py       ← Clause tag retrieval
         │
         ├─ routers/deadlines.py  ← Deadline extraction retrieval
         │
         └─ routers/voice.py      ← STT (Gemini) + TTS (gTTS)
              │
              ├─ Gemini 2.5 Flash  (chat, summarisation, risk scoring, clause detection)
              ├─ Gemini embedding-001  (768-dim chunk embeddings)
              └─ Supabase (Postgres + pgvector + Storage)
```

Background analysis (summary, risk score, clause tags, deadlines) runs as an async task after upload so the case is immediately available to query.

---

## Features

**RAG Pipeline**
- PDF parsed with PyPDF → split into overlapping chunks
- Each chunk embedded with `gemini embedding-001` (768 dimensions)
- Embeddings stored in Supabase pgvector; retrieved via `match_document_chunks` SQL function
- Retrieved context + conversation history passed to Gemini 2.5 Flash → token-by-token SSE stream
- Every response includes cited sources: document name, page number, and text snippet

**Document Analysis (background, post-upload)**
- Auto-generated case summary via Gemini
- Contract risk scoring: numerical score + natural language explanation
- Clause detection: indemnity, termination, limitation of liability, and more — tagged with page number
- Deadline extraction: critical dates and events pulled from document text

**Cross-Case Search**
- Query across all uploaded case files simultaneously
- Python-side cosine similarity over all stored embeddings; top-k chunks retrieved globally
- Sources resolved back to document name and case title before context is passed to LLM

**Voice**
- Speech-to-text via Gemini multimodal audio
- Text-to-speech via gTTS — supports 22 Indian languages
- Handles native language input and code-mixed queries (e.g., Hinglish)

**Frontend**
- Case management dashboard: upload, browse, delete
- Streaming chat workspace with collapsible source citations
- Clause tag panel with colour-coded category badges
- Deadline timeline view
- Cross-case search page
- Dark mode

---

## Quick Start

### 1. Supabase setup

Create a project at [supabase.com](https://supabase.com). Enable the vector extension:

```sql
create extension if not exists vector;
```

Run the full schema (tables + `match_document_chunks` function) from `tech_setup.md`. Create a private storage bucket named `legal-documents`.

### 2. Backend

```bash
cd backend
cp .env.example .env      # fill in your keys
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Fill in `.env`:

```
GEMINI_API_KEY=            # aistudio.google.com/app/apikey
NEXT_PUBLIC_SUPABASE_URL=  # Supabase Settings → API → Project URL
SUPABASE_SERVICE_ROLE_KEY= # Supabase Settings → API → service_role secret
ALLOWED_ORIGINS=http://localhost:3000
```

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
# → http://localhost:3000
```

---

## API Routes

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/cases` | List all cases |
| DELETE | `/api/cases/:id` | Delete a case and all its documents |
| POST | `/api/cases/upload` | Create case + upload and index first PDF |
| POST | `/api/cases/upload-doc` | Add a PDF to an existing case |
| POST | `/api/cases/:id/chat` | Streaming SSE chat (RAG) |
| GET | `/api/cases/:id/chat` | Fetch full chat history |
| GET | `/api/cases/:id/tags` | Get extracted clause tags |
| GET | `/api/cases/:id/deadlines` | Get extracted deadlines |
| GET | `/api/cases/:id/pdf` | Get signed PDF URL from storage |
| POST | `/api/search/cross-case` | Semantic search across all cases |
| POST | `/api/voice/transcribe` | Audio → text (STT) |
| POST | `/api/voice/speak` | Text → WAV audio (TTS) |

---

## Upload Pipeline

When a PDF is uploaded, the following happens in sequence:

| Step | What happens |
|------|-------------|
| 1. Validate | File type + size check (50 MB limit) |
| 2. Store | Raw PDF uploaded to Supabase Storage |
| 3. Parse | Text extracted with PyPDF, split into chunks |
| 4. Embed | Chunks embedded in batches of 50 (Gemini embedding-001) |
| 5. Index | Chunk rows with embeddings inserted into pgvector |
| 6. Analyse | Summary, risk score, clause tags, deadlines extracted in background |
| 7. Ready | Case status set to `ready`; available to query |

---

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 15, Tailwind CSS, shadcn/ui |
| Backend | FastAPI 0.115, Uvicorn |
| AI — chat & analysis | Gemini 2.5 Flash |
| AI — embeddings | Gemini embedding-001 (768-dim) |
| AI — voice | Gemini multimodal STT, gTTS |
| Database | Supabase PostgreSQL + pgvector |
| Storage | Supabase Storage |
| PDF parsing | PyPDF |

---

## Roadmap

- [ ] Integration with real-time legal databases
- [ ] Court case tracking and status updates
- [ ] Lawyer consultation marketplace
- [ ] Improved regional dialect understanding
- [ ] Pagination for large document corpora in cross-case search
- [ ] CI/CD pipeline with automated deployment

---

## Team

Aditya H Shah · Devananda A · Gunin Sharma · Chinmayi Suresh · Madhava B S · Mridul Vinaik

---

## Disclaimer

LegalEase AI is an assistive tool and does not replace a licensed legal professional. Information provided is for general guidance only. Users are advised to consult a qualified lawyer for legal decisions.

---

<p align="center">Built with Gemini · pgvector · FastAPI · Next.js 15</p>