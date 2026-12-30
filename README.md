<h1 align="center">👋 Hi, I'm Shreyansh</h1>

<p align="center">
🎓 Second-year Electrical Engineering student at MNNIT Allahabad<br>
💻 Backend developer focused on AI systems, automation, and FastAPI-based applications<br>
🧠 I build real, usable software — from intelligent document systems to desktop apps<br>
🎯 Focused on solving real-world problems through clean, scalable systems
</p>

---

## 🏆 Achievements

| Event | Result | Details |
|---|---|---|
| **Sankalp 2026** — National Hackathon | 🏅 Top 10 | Only 1st-year team across all participating colleges |
| **CodeSprint 2025** — Avishkar, MNNIT | 🥇 1st Place | Computer vision track · Open to all 4 years |
| **Dev or Die** — Powersurge, Avishkar | 🥈 2nd Place | Among all 1st-year teams |
| **Robo Gesture Rally** — Avishkar, MNNIT | 🎖️ Special Mention | Robotics · Orientation-controlled robot |

---

🧰 Tech Stack

<p align="center">

Languages

<img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />

AI / ML

<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" /> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" /> <img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" /> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" /> <img src="https://img.shields.io/badge/RAG-4B8BBE?style=for-the-badge" />

Backend & Frameworks

<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" /> <img src="https://img.shields.io/badge/PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white" />

Web

<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" /> <img src="https://img.shields.io/badge/CSS3-663399?style=for-the-badge&logo=css&logoColor=white" />

Databases

<img src="https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />

Cloud & DevOps

<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" /> <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" /> <img src="https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white" /> <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />

</p>

---

## 📊 GitHub Stats

<div align="center">
  <img src="http://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Shreyansh-kushw&theme=dracula" alt="Top Languages" />
  <img src="http://github-profile-summary-cards.vercel.app/api/cards/stats?username=Shreyansh-kushw&theme=dracula" alt="Stats" />
</div>

<div align="center">
  <img src="http://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Shreyansh-kushw&theme=dracula" alt="Shreyansh's GitHub stats" />
</div>

---

## 🛠️ Featured Projects

### 🔹 [Context Engine — Document Analysis & Semantic Search](https://github.com/Shreyansh-kushw/Context-Engine)
**RAG platform with hybrid retrieval and reranking**

- Built a document ingestion pipeline supporting PDFs, scanned documents, and images using **Docling and EasyOCR**, with token-aware chunking
- Implemented hybrid retrieval combining **pgvector semantic search** and PostgreSQL full-text search using Reciprocal Rank Fusion (RRF)
- Added **cross-encoder reranking** to improve retrieval relevance and an abstention mechanism for questions without sufficient supporting evidence
- Implemented upload validation, API-key and owner-token isolation, rate limiting, and a server-side API proxy
- Built retrieval evaluations comparing vector search, keyword search, RRF, and reranking, alongside automated tests and CI
- **Tech:** FastAPI · PostgreSQL · pgvector · SQLAlchemy · Docling · EasyOCR · Groq · Next.js

---

### 🔹 [Astel — CLI Coding Assistant](https://github.com/Shreyansh-kushw/Astel)
**Python coding agent with file and shell access**

- Built a command-line coding assistant powered by an **OpenAI-compatible chat API**, with OpenRouter as the default provider
- Implemented tools for reading, writing, and editing files, as well as executing shell commands within a project workspace
- Added reusable, project-local agent skills through `.agent/skills/`
- Built automated tests using temporary workspaces and mocked API responses, without requiring API credentials or network access
- **Tech:** Python · OpenAI SDK · OpenRouter · uv · pytest

---

### 🔹 [Orbit — Full-Stack Social Media Platform](https://github.com/Shreyansh-kushw/Orbit)
**Social platform with semantic search · [Live Demo](https://orbit-one-flame.vercel.app/)**

- Built a full-stack social platform with user profiles, post feeds, media uploads, and authentication
- Implemented **hybrid search** combining PostgreSQL keyword matching with Gemini-generated embeddings and pgvector cosine similarity
- Developed an asynchronous backend using **FastAPI and SQLAlchemy 2.0**, paired with a Next.js 16 App Router frontend
- Added JWT authentication with Argon2 password hashing and end-to-end request validation using Pydantic and Zod
- **Tech:** FastAPI · Next.js 16 · TypeScript · PostgreSQL · pgvector · Gemini · SQLAlchemy · Tailwind CSS

---

### 🔹 [PyRun — Python Bytecode Virtual Machine](https://github.com/Shreyansh-kushw/PyRun)
**Pure-Python stack-based VM simulating CPython's runtime engine · 40+ opcodes · 6/6 tests passing**

- Built a stack-based bytecode interpreter that executes compiled `types.CodeType` objects, implementing its own evaluation stack, call frames, and instruction dispatch
- Implemented **40+ Python 3.5 opcodes** covering arithmetic, comparisons, collections, functions, and control flow
- Added call-frame management with isolated local scopes, global namespace lookup, argument binding, and recursive function calls
- Implemented block-stack handling and stack unwinding for loop control, including `break` and `continue`
- Dockerized the project with a pinned Python 3.5 environment for reproducible execution
- **Tech:** Python · `dis` · `inspect` · `types` · Docker · Docker Compose

> More projects coming as I continue building and refining my skills 🚀

---

## 🌐 Connect With Me

<p align="center">
<a href="https://in.linkedin.com/in/shreyansh-kushwaha-93994b381">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="https://www.instagram.com/shreyansh.kushw/">
  <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" />
</a>
<a href="mailto:shreyansh.kushw@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
</a>
</p>
