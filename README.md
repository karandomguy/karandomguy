# Hi, I'm Karan 👋
Backend engineer interested in distributed systems and applied AI. Currently building at Accenture on GenAI-driven automation and test infrastructure tooling, with a growing focus on backend and AI systems on the side.

---

### 🔧 What I work with

**Languages** — Python · Java · C++ · TypeScript/JavaScript · SQL

**Backend** — FastAPI · Spring Boot · Node.js/Express · PostgreSQL · Redis · Celery

**AI/LLM** — LangGraph · LangChain · Groq · OpenAI APIs · Llama · RAG pipelines

**Infra & tools** — Docker · Azure · Supabase · Git · JWT · GitHub Actions

---

### 🚀 Projects

**[Code-Reviewer](https://github.com/karandomguy/Code-Reviewer)**
AI-powered GitHub PR reviewer using a parallel multi-agent architecture. LangGraph workflow fans out to 4 specialized analyzers (security, performance, style, logic) across 15+ languages via Groq LLM, with GitHub OAuth + JWT auth, encrypted PostgreSQL token storage, Celery/Redis async task queue, and circuit breakers on all GitHub API calls.

**[Freshly](https://freshly-rv5o.vercel.app)**
AI grocery expiry tracker. Uses Groq Whisper + Llama Vision for receipt parsing, Twilio for WhatsApp/SMS reminders, and Supabase + Vercel cron for scheduling.

**[Store-Monitoring-System](https://github.com/karandomguy/Store-Monitoring-System)**
Async uptime analytics backend with timezone-aware business hours filtering (DST handling, overnight shifts) and midpoint interpolation across sparse status observations. Celery pipeline with Redis TTL-based cache invalidation and dual async/sync SQLAlchemy, achieving sub-100ms cached responses.

**medicos**
RAG-based medical QA system with custom text chunking, HF domain embeddings, ChromaDB vector store, and LLM-based relevance validation before answer generation. Integrates Google Search fallback with automatic ChromaDB ingestion and similarity-threshold query caching.

**[TuneNews](https://github.com/karandomguy/TuneNews)**
Fine-tuned Llama 2 7B on a Hinglish Bollywood lyrics dataset to rewrite news in song style. Deployed via Flask on Azure with a Chrome Extension frontend.

---

### 📬 Find me
[LinkedIn](https://linkedin.com/in/karan-k-bhagat)
