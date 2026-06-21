# Zaid Malick

**AI Engineer** — I build agentic systems that direct LLMs: multi-agent orchestration, RAG, tool use, and the eval loops that keep them honest.

Recent CS grad (LIU Post, 2026) · incoming MS Generative AI, CUNY SPS (Fall 2026). I care about shipping AI that's grounded, observable, and measurably correct — not demos that work once.

### Featured work

- **[Portfolio + "Ask my portfolio" chatbot](https://github.com/ZMalick/portfolio-site)** — my portfolio site with a live AI chatbot that answers recruiter questions, grounded on my bio and project corpus. Next.js + TypeScript + Tailwind, streaming via the Vercel AI SDK (Llama 3.3 70B on Groq), with per-IP rate limiting on the public endpoint. **[Live site](https://portfolio-site-lemon-kappa-26.vercel.app)**
- **[Multi-Agent Research Assistant](https://github.com/ZMalick/multi-agent-research-assistant)** — 3 collaborating agents (Google ADK, Gemini 2.5) answer questions over a RAG corpus of AI/ML papers + the live web, with a groundedness-review loop, Ragas evals, and Phoenix tracing. Deployed on Cloud Run. **[Live demo](https://research-assistant-ui-969189630215.us-central1.run.app)**
- **[AI Executive Assistant](https://github.com/ZMalick/ai-executive-assistant)** — a personal AI platform on Claude Code: ~25 versioned skills, each with its own eval suite and an autoresearch latent-bug loop that keeps the system from drifting as it grows. (Public architecture reference for a private working system.)
- **[Paper Trading Bot](https://github.com/ZMalick/Paper-Trading-Bot)** — 5 trading strategies including a Random Forest ensemble, a backtesting engine, and a Streamlit/Plotly dashboard tracking Sharpe ratio and max drawdown.

### Core stack

Python · TypeScript / Next.js · LLM agents (Google ADK, Vercel AI SDK) · RAG (FAISS, Vertex embeddings) · eval & observability (Ragas, Arize Phoenix) · FastAPI · Docker / Cloud Run / Vercel

### Connect

[LinkedIn](https://www.linkedin.com/in/zaid-malick) · zaidmalick6@gmail.com
