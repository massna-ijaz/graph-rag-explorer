# Graph RAG Explorer

Graph RAG Explorer is a Python app that turns your documents into a knowledge graph and answers questions by following the links between facts. It extracts entities and relationships with a language model and stores them in Neo4j. A LangChain vector RAG pipeline runs beside it, so you can ask both the same question and compare the answers.

**Live demo:** https://graph-rag-explorer.vercel.app

![Knowledge graph from a text about space in Graph RAG Explorer: NASA, Mars, Earth and the Perseverance rover, joined by relations such as orbits, explores and landed_on](frontend/og.png)

## Features

- Knowledge graph extraction with LangChain's `LLMGraphTransformer` and Groq
- Multi-hop graph search in Neo4j, up to 3 hops, for questions that connect several facts
- Global search that finds Louvain communities and combines their reports with map-reduce
- Query router that sends each question to vector, local graph or global search
- Hybrid vector search with Voyage AI embeddings, Qdrant, BM25 and FlashRank reranking
- Interactive graph view in the browser
- Evaluation page for retrieval and answer quality

## Graph RAG and vector RAG on the same question

I asked all three retrievers "What is the most common root cause of outages across all services?" on a small set of incident notes.

| Retriever | Answer |
|---|---|
| Vector RAG | "I don't know." No single passage holds the answer. |
| Local graph search | No match, because the question names no entity to start from |
| Global graph search | The auth-service, whose problems spread to the services that depend on it |

The router picked the expected route for 3 of 6 test questions. [ROUTES.md](ROUTES.md) has the full answers and explains each miss.

## Tech stack

Python, Flask, LangChain, Groq, Neo4j, NetworkX, Qdrant, Voyage AI, FlashRank, Supabase, D3.js

## Run locally

```bash
git clone https://github.com/massna-ijaz/graph-rag-explorer.git
cd graph-rag-explorer
pip install -r requirements.txt
cp .env.example .env
python app.py
```

Then open http://127.0.0.1:5000.

Set these in `.env`:

| Variable | Used for |
|---|---|
| `GROQ_API_KEY` | LLM answers and graph extraction |
| `VOYAGE_API_KEY` | Embeddings |
| `NEO4J_URI`, `NEO4J_USERNAME`, `NEO4J_PASSWORD` | Knowledge graph |
| `QDRANT_URL`, `QDRANT_API_KEY` | Vector store (falls back to memory) |
| `SUPABASE_URL`, `SUPABASE_KEY` | Document metadata (optional) |

## API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/ingest` | Add a document to the graph |
| POST | `/api/query` | Ask a question |
| POST | `/api/query/routed` | Ask with automatic routing |
| GET | `/api/graph` | Get the graph |
| GET | `/api/communities` | Get detected communities |
| POST | `/api/lc/ingest`, `/api/lc/query` | Vector RAG pipeline |

## FAQ

### What is graph RAG?

Graph RAG is a kind of retrieval-augmented generation (RAG). It stores facts as entities and relationships and finds an answer by following those links. Plain vector RAG looks for text passages that are similar to the question.

### When is graph RAG better than vector RAG?

When the answer needs several linked facts, or a summary over many documents. If the fact sits in one passage, vector search finds it at a lower cost.

### Which files can I add?

PDF, DOCX and TXT files, or text that you paste in. The `data` folder has two sample texts, on the solar system and on AI companies.

### Do I need Neo4j?

Yes, for the graph search. The vector pipeline works without it.

### What is global search?

It splits the graph into communities of closely linked entities, writes a short report on each one, and combines the reports into one answer. It suits questions about the whole collection, such as the most common cause of a problem.

## Author

[Massna Ijaz](https://github.com/massna-ijaz), Machine Learning Engineer and Computer Vision Researcher. Portfolio: [massna-ijaz-portfolio.vercel.app](https://massna-ijaz-portfolio.vercel.app)
