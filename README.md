# Hi, I'm Nitesh 👋

[![Portfolio](https://img.shields.io/badge/Portfolio-000?style=flat&logo=vercel&logoColor=white)](https://web-dev-tau-kohl.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/niteshpandey05)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:mniteshpandey.005@gmail.com)

CSE undergrad at VIT Vellore (Bioinformatics specialisation, graduating 2028).
I work on backend systems and applied LLM infrastructure: retrieval pipelines,
agent orchestration, and the unglamorous plumbing that makes them reliable.

## 🔨 What I'm building

**[SureShot](https://github.com/Nitesh050/SureShot)** is security scanning where the
hard problem is triage, not detection.

Semgrep and Trivy already find plenty. The trouble is what comes back: hundreds of
findings, most of them noise, and no good way to tell which ones matter. SureShot
runs those scanners and puts an LLM triage layer in front of the results, so what
reaches you is the subset worth acting on.

Built as a real system rather than a portfolio piece:

- Python 3.12, `uv` workspace monorepo, Pydantic v2 domain models
- Multi-tenant from the schema up, not bolted on later
- Control plane / data plane separation, with API, worker, and scheduler as distinct services
- Transactional outbox for reliable event delivery
- Prompt injection defense and secret redaction at adapter boundaries
- Degraded-not-failed semantics: a partial scan returns partial results instead of nothing

In active development. The domain and engine packages are in place, and the services are next.

## 📂 Other projects

| Project | What it is |
|---|---|
| **[RAG PDF Analyzer](https://github.com/Nitesh050/rag-pdf-analyzer)** | Local-first chat over PDFs and web pages with page-level citations. Docling ingestion, hybrid search (ChromaDB + BM25 with RRF and optional reranking), Ollama behind FastAPI. Evaluated on a 64-question golden set: **0.94** right-page@5 and **0.96** answer correctness. |
| **[Lockless Adaptive Scheduler](https://github.com/Nitesh050/lockless-adaptive-scheduler)** | Lock-free Java task scheduler on per-worker SPSC queues that switches scheduling strategy at runtime. **18.9% faster** than the best fixed strategy on shifting workloads, with 710/710 runs free of lost or duplicated tasks. |
| **[SafeHaven](https://github.com/Nitesh050/safehaven)** | Flood-response decision support for Bihar's Kosi floods: hourly risk grids, safe routing, and relief-camp siting. Deterministic engine with an LLM interface. *(WIP)* |
| **[E-Commerce Platform](https://github.com/Nitesh050/ecommerce-platform)** | React storefront on an Express + MySQL API with JWT auth, a server-side cart, and a relational order schema. |

## 💼 Experience

**AI Intern, Qualitia Software** (May–June 2026). Built RAG pipelines for
large-scale document processing and the FastAPI microservices serving them
asynchronously. Wrote a Java multithreaded AI Job Manager on the Executor
Framework and CompletableFuture, with job tracking, snapshots, and selective
cancellation that cut redundant LLM token spend on superseded work.

## 🧰 Working with

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
<br>
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langgraph&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000?style=flat&logo=ollama&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat)
<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

## 📊 Activity

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Nitesh050&show_icons=true&hide_border=true&theme=transparent&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nitesh050&layout=compact&hide_border=true&theme=transparent" alt="Top languages" />
</p>
