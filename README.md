# RAG Learning Lab

An interactive, self-contained reference manual for learning Retrieval-Augmented Generation end to end.

## What's inside

| File | Content |
|------|---------|
| `index.html` | Hub: overview of the full RAG pipeline |
| `01-indexing.html` | Document loading — PDFs, web, code, CSV, OCR |
| `02-chunking.html` | 10 chunking strategies with live interactive playground |
| `03-embedding.html` | Embedding models, distance metrics (drag-to-interact) |
| `04-vector-databases.html` | HNSW, IVF, PQ — animated visualizations + DB comparison |
| `05-querying.html` | Semantic, BM25, hybrid search, MMR, reranking |
| `06-advanced-rag.html` | HyDE, multi-query, contextual retrieval, agentic RAG |
| `07-evaluation.html` | RAGAS metrics, failure modes, building eval sets |

## How to open it

**Option 1 — just open the file:**
Double-click `index.html`. Works in any modern browser. Google Fonts load from CDN (needs internet first time, cached after).

**Option 2 — local server (recommended, avoids any CORS issues):**
```bash
cd rag-learning-lab
python -m http.server 8000
# Open http://localhost:8000
```

Or with Node:
```bash
npx serve .
```

## How to use it

1. Read pages **in order** the first time — each builds on the last
2. **Play with every interactive control** — sliders, drag points, tabs. The point is to feel how chunk size affects retrieval, how nprobe changes IVF recall, how HNSW navigates layers
3. **Copy the code snippets** — every page has runnable Python you can paste into a notebook
4. After the full read: **build something small** — a local RAG chatbot over a PDF or your notes

## What this is (and isn't)

✅ An interactive teaching tool with real concepts and real code patterns  
✅ Covers the full pipeline from document loading to evaluation  
✅ Includes interactive visualizations of HNSW, IVF, PQ, embedding space, chunking  
❌ Not a working RAG system — the demos use simulated data  
❌ Not a substitute for actually writing code  

## Dependencies

None. Pure HTML, CSS, and vanilla JavaScript. No npm, no build step, no backend.  
Google Fonts (Fraunces + Geist) load from CDN — works offline after first load.

## Suggested learning path after this

1. Build a local RAG app: `sentence-transformers` + `chromadb` + simple CLI
2. Add hybrid search with BM25 (`rank_bm25` library)
3. Add a cross-encoder reranker
4. Build an eval set and measure Recall@5
5. Try contextual retrieval on your worst-performing queries
6. Add a proper frontend (Streamlit or FastAPI + React)
