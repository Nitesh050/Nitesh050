<h1 align="center">Hi, I'm Nitesh 👋</h1>

<p align="center">
  <b>Backend & applied-LLM engineer</b> · CSE (Bioinformatics) @ VIT Vellore · Class of 2028
</p>

<p align="center">
  <a href="https://web-dev-tau-kohl.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/niteshpandey05"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:mniteshpandey.005@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### 🧑‍💻 About me

- 🔧 I build **backend systems** and **applied LLM infrastructure**: retrieval pipelines, agent orchestration, and the unglamorous plumbing that makes them reliable.
- ⚙️ I like concurrency, and I measure things: benchmarks, eval sets and failure counts, not vibes.
- 🌱 Currently working on **SureShot**, LLM-triaged security scanning.

---

### 💼 Experience

**AI Intern · Qualitia Software** &nbsp;·&nbsp; *May – June 2026*

- Built **RAG pipelines** for large-scale document processing, and the **FastAPI** microservices that serve them asynchronously.
- Wrote a multithreaded **Java AI Job Manager** on the Executor Framework and `CompletableFuture`, with job tracking, snapshots and selective cancellation that cut redundant LLM token spend on superseded work.

---

### 🧰 Tech stack

**Languages**
<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />

**AI / LLM**
<br>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph" />
<img src="https://img.shields.io/badge/Ollama-000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
<img src="https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square" alt="ChromaDB" />
<img src="https://img.shields.io/badge/Docling-4B32C3?style=flat-square" alt="Docling" />
<img src="https://img.shields.io/badge/RAG_&_Hybrid_Search-6E40C9?style=flat-square" alt="RAG and hybrid search" />

**Backend frameworks**
<br>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/Express-000?style=flat-square&logo=express&logoColor=white" alt="Express" />
<img src="https://img.shields.io/badge/JWT-000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />

**Frontend**
<br>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS3" />

**Databases**
<br>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/PostGIS-336791?style=flat-square" alt="PostGIS" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white" alt="Neo4j" />

**DevOps, cloud & tools**
<br>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white" alt="uv" />
<img src="https://img.shields.io/badge/Semgrep-2B2B2B?style=flat-square&logo=semgrep&logoColor=white" alt="Semgrep" />
<img src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white" alt="Trivy" />

---

### 🚀 Featured projects

#### 🤖 AI & LLM systems

| Project | What it is | Stack |
|---|---|---|
| **[SureShot](https://github.com/Nitesh050/SureShot)** *(WIP)* | LLM-triaged security scanning. Runs Semgrep and Trivy, fingerprints findings, and puts an LLM triage layer in front so only the findings worth fixing reach you. `uv` monorepo with a multi-tenant schema, separate API / worker / scheduler services, and a transactional outbox. | Python · Semgrep · Trivy · LLMs |
| **[RAG PDF Analyzer](https://github.com/Nitesh050/rag-pdf-analyzer)** | Local-first chat over PDFs and web pages with page-level citations. Docling ingestion, hybrid search (ChromaDB + BM25 with RRF and optional reranking). Evaluated on a 64-question golden set: **0.94** right-page@5, **0.96** answer correctness. | Python · FastAPI · Ollama · ChromaDB · React · Docker |

#### ⚙️ Systems & concurrency

| Project | What it is | Stack |
|---|---|---|
| **[Lockless Adaptive Scheduler](https://github.com/Nitesh050/lockless-adaptive-scheduler)** | Lock-free task scheduler on per-worker SPSC queues that switches scheduling strategy at runtime. **18.9% faster** than the best fixed strategy on shifting workloads, with 710/710 runs free of lost or duplicated tasks. | Java · lock-free · work-stealing |

#### 🌐 Full-stack web

| Project | What it is | Stack |
|---|---|---|
| **[EXPLORE](https://github.com/Nitesh050/EXPLORE)** | Hyperlocal experience discovery and booking: find local activities, book seats with secure payments, and join groups so you never go alone. | React · FastAPI · PostgreSQL / PostGIS |
| **[E-Commerce Platform](https://github.com/Nitesh050/ecommerce-platform)** | Perfume storefront on an Express + MySQL API with JWT auth, a server-side cart and a relational order schema. | React · Node.js · Express · MySQL |

<details>
<summary><b>📚 Coursework & practice</b></summary>
<br>

- **[DSACollege](https://github.com/Nitesh050/DSACollege)**: C++ data structures and algorithms (VIT)
- **[Web-College](https://github.com/Nitesh050/Web-College)**: HTML / CSS / JS web programming (VIT)
- **[portfolio](https://github.com/Nitesh050/portfolio)**: personal portfolio site, React + Vanta.js

</details>

---

### 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Nitesh050&theme=transparent" alt="GitHub stats" />
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Nitesh050&theme=transparent" alt="Top languages by commit" />
</p>

<p align="center">
  <img height="165" src="https://streak-stats.demolab.com/?user=Nitesh050&hide_border=true&theme=transparent" alt="GitHub streak" />
</p>
