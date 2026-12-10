# Document Copilot

An AI research assistant that answers plain-English questions about SEC filings (10-Ks), with every claim citing the exact filing and passage it came from.

## Why

Equity research analysts spend about half their week reading company filings before they can do any real analysis. Document Copilot handles that reading: ask a question, get a sourced answer in seconds, and verify it in one click.

**Core rule:** never invent facts. If the filings don't support an answer, the assistant says so.

## Stack

| Layer            | Choice                                  |
| ---------------- | --------------------------------------- |
| Backend          | Python + FastAPI                        |
| Frontend         | Vite + React + TypeScript               |
| Database         | Supabase Postgres (pgvector + full-text) |
| Auth             | Supabase Auth (email)                   |
| LLM + embeddings | OpenAI                                  |

## Layout

```text
document-copilot/
├── backend/    # FastAPI service
├── frontend/   # React app
└── data/       # SEC filing download scripts (downloads are gitignored)
```

## Status

Work in progress.
