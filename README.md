# AI Customer Support Chatbot (RAG)

A multi-tenant customer support chatbot prototype with a document-upload admin dashboard and a public chat interface. It turns uploaded documents into searchable text chunks, retrieves relevant context for a user's question and sends that context to an OpenAI-compatible chat model.

**Highlights:** Node.js/Express REST API, SQLite, JWT-based admin access, tenant-scoped document and conversation queries, and configurable keyword or embedding retrieval.

### How it works

```mermaid
flowchart LR
  A[Admin uploads document] --> P[Extract and chunk text]
  P --> D[(SQLite document chunks)]
  U[User question] --> C[Chat REST API]
  C --> R[Retrieve tenant context]
  D --> R
  R --> L[LLM chat endpoint]
  L --> C
  C --> U
```

Designed for local experimentation with non-sensitive sample documents, not as a security-audited production support system.

## Project Structure

- `backend/`: Express API, SQLite database, auth, RAG logic
- `frontend/`: Chat UI and Admin dashboard (served by backend)

## Tech Stack

- Backend: Node.js, Express, better-sqlite3
- Auth: JWT + tenant API keys
- File ingestion: PDF/DOCX/TXT parsing + chunking
- LLM: OpenAI-compatible APIs (configured for OpenRouter)
- Retrieval: Embeddings when enabled, keyword fallback when disabled

## Retrieval configuration

For a low-cost local demo, the existing configuration uses:
- A configured OpenRouter-compatible chat model (provider availability and pricing may change)
- Embeddings disabled (`ENABLE_EMBEDDINGS=false`)
- RAG fallback via keyword retrieval

This avoids embedding API calls while demonstrating the retrieval workflow.

## Prerequisites

- Node.js 22 LTS recommended
- npm

## Setup

1. Install backend dependencies:

```bash
cd backend
npm install
```

2. Configure environment:

```bash
cp .env.example .env
```

Then update at least:
- `LLM_API_KEY` (your OpenRouter key)
- `JWT_SECRET` (long random string)

3. Seed database:

```bash
npm run seed
```

4. Start server:

```bash
npm start
```

Server runs at `http://localhost:3001`.

## Access Points

- Chat UI: `http://localhost:3001/`
- Admin UI: `http://localhost:3001/admin/`
- Health check: `http://localhost:3001/api/health`

## Admin Login (Seed Defaults)

From `.env`:
- `ADMIN_EMAIL`
- `ADMIN_PASSWORD`

## Core API Endpoints

- `POST /api/auth/login`
- `GET /api/admin/tenant`
- `GET /api/admin/stats`
- `GET /api/documents`
- `POST /api/documents/upload`
- `POST /api/chat` (requires `X-Api-Key`)
- `GET /api/chat/history?sessionId=...`

## Local smoke-test checklist

Use this checklist to validate your own environment; previous local checks were documented in this repository:
- Health endpoint responds OK
- Admin login works
- Tenant API key retrieval works
- Chat endpoint returns valid LLM response
- Documents list endpoint works

## Notes on RAG Quality

- With `ENABLE_EMBEDDINGS=false`, retrieval uses keyword fallback.
- This is reliable for core functionality but less semantic than vector search.
- For stronger RAG later, enable embeddings and re-index documents.

## Security notes and deployment limitations

- The chat widget uses a public bootstrap endpoint; treat its tenant API key as a public widget credential, not as a secret that grants administrative access.
- Use only sample documents and review tenant isolation, rate limiting, authentication and uploads before deploying beyond a trusted demonstration environment.
- Chat prompts and retrieved context are sent to the configured external LLM provider. Do not upload confidential or sensitive documents.
- Do not commit `.env`.
- Rotate any API keys that were ever shared in logs/screenshots.
- Rotate tenant API key from Admin dashboard if needed.

## Local verification checklist

- [ ] `.env` uses your own keys/secrets
- [ ] App starts with `npm start`
- [ ] Login works on `/admin/`
- [ ] At least one chat exchange succeeds
- [ ] `.env` is not tracked by git
