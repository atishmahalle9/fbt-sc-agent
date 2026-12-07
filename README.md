# fbt-sc-agent

"Frequently bought together" recommender built step by step:
React UI -> FastAPI -> LangGraph (supervisor + research / RAG / action agents) -> LangChain -> vector DB / SQL, with LangSmith tracing and evals.

Deploy targets: API on Render, UI on Vercel.

## Setup
1. `cp backend/.env.example backend/.env` and fill in keys (never commit `.env`).
2. Follow the current step's guide.
