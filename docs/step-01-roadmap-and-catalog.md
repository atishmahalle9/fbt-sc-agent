# Frequently Bought Together agent: Step 1 (plan, structure, mock catalog)

## The big idea
A customer picks **Towel**, so we show **Bathrobe, Bath mat, Loofah, Slippers, Shower cap**.
They pick **Hair oil**, so we show **Shampoo, Conditioner, Hair mask, Wide-tooth comb, Serum**.

**Best practice #1: build a dumb baseline before any AI.** First we hard-code / compute
recommendations from data (no LLM). Then every AI layer we add has to *beat* that baseline,
and LangSmith evals will prove it. Teams that skip this can't tell whether the agent helps.

## Roadmap (one step at a time: learn, you write, I review, we build, deploy, test)

| # | Step | What you learn |
|---|------|----------------|
| 1 | Mock catalog + data model | Data design, Pydantic validation, ground truth for evals |
| 2 | FastAPI skeleton + rule-based recommender | REST design, validation, API-key auth, pytest |
| 3 | Basic React UI (Vite) | Calling an API, simple state, CORS |
| 4 | Vector DB + embeddings (Chroma locally) | Embeddings, similarity search, metadata filters |
| 5 | LangChain layer | Prompts, tools, structured output, retrieval chains |
| 6 | LangGraph multi-agent | Supervisor routing, Research / RAG / Action agents, state, checkpointing, memory, human approval |
| 7 | LangSmith | Tracing, datasets, evaluators (precision@k + LLM-as-judge), experiments |
| 8 | Enterprise integrations | SQL (SQLite to Postgres), MCP server exposing the catalog |
| 9 | Deploy | Docker, backend + frontend hosting, env/secrets, monitoring |
| 10 | Hardening | Caching, rate limits, CI running evals on every PR |

How the agents will split the work later:
- **Research agent**: looks at *behaviour* (which items appear in the same orders) via SQL.
- **RAG agent**: looks at *meaning* (product descriptions in the vector DB).
- **Action agent**: does something (build a bundle, apply a discount), paused for **human approval**.
- **Supervisor**: decides which agents to call and merges their answers into 5-6 items.

## Project structure

```
fbt-agent/
  backend/
    app/
      main.py                  # FastAPI app factory
      core/config.py           # settings from .env (pydantic-settings)
      core/security.py         # API-key auth
      models/schemas.py        # Pydantic models (Product, Recommendation...)
      api/routes/products.py
      api/routes/recommendations.py
      services/catalog.py      # loads + queries the catalog
      services/recommender.py  # baseline (no AI)
      agents/                  # step 6: state.py, supervisor.py, research.py, rag.py, action.py, graph.py
      rag/                     # step 4: embed.py, store.py
      data/
        products.json          # the catalog
        orders.csv             # synthetic baskets (behaviour signal)
        bundles.json           # ground truth "these go together" (for evals)
    scripts/validate_catalog.py
    tests/
    evals/
    pyproject.toml
    .env.example               # never commit the real .env
  frontend/                    # Vite + React, step 3
  docker-compose.yml
  README.md
```

**Best practice #2: layers don't skip each other.** Routes call services, services call
agents/data. Routes never talk to the LLM directly. That makes each layer testable alone.

## Mock catalog design

Three files, because each feeds a different part of the system:

1. **products.json**: what we sell. Feeds the UI and the vector DB.
2. **orders.csv**: fake purchase history. Feeds the Research agent (co-purchase counts).
3. **bundles.json**: the "right answers". Feeds LangSmith evals only. The agents must *not* read it,
   otherwise the eval is cheating (this is called data leakage).

Categories (6 to 8 products each, about 40 total):
- **Bath**: towel, bathrobe, bath mat, loofah, slippers, shower cap, towel rack
- **Hair care**: hair oil, shampoo, conditioner, hair mask, wide-tooth comb, hair serum
- **Kitchen**: frying pan, spatula, oven mitt, apron, trivet, cooking oil sprayer
- **Oral care**: toothbrush, toothpaste, floss, mouthwash, tongue cleaner
- **Fitness**: yoga mat, yoga blocks, water bottle, gym towel, resistance bands
- **Baby**: diapers, baby wipes, diaper rash cream, baby lotion, changing mat

Include 2 or 3 **tricky items** on purpose, e.g. *gym towel* (is it Bath or Fitness?) and
*cooking oil* vs *hair oil* (same word, different meaning). These show why semantic search
and an LLM beat keyword matching.

Product schema:

```json
{
  "sku": "BATH-001",
  "name": "Cotton Bath Towel",
  "category": "bath",
  "subcategory": "towels",
  "price": 14.99,
  "description": "Soft, absorbent 600 GSM cotton towel for everyday bathing.",
  "tags": ["cotton", "bathroom", "absorbent"],
  "image": "🛁"
}
```

Rules: `sku` unique and formatted `CATEGORY-NNN`; `price > 0`; `category` from a fixed list
(use a Python `Literal` or `Enum`); description 1-2 sentences (the RAG agent will embed it).

bundles.json shape:

```json
{ "BATH-001": ["BATH-002", "BATH-003", "BATH-004", "BATH-005", "BATH-006"] }
```

## Your task for Step 1 (you write it, I review)

1. Create `backend/app/data/products.json` with **at least 30 products** in the schema above,
   including the tricky items.
2. Create `backend/app/models/schemas.py` with a Pydantic v2 `Product` model that enforces the rules
   (hint: `Field(gt=0)`, `Literal[...]`, `field_validator` for the sku pattern).
3. Create `backend/scripts/validate_catalog.py` that loads the JSON, validates every item,
   checks SKUs are unique, and prints a count per category.
4. Create `backend/app/data/bundles.json` with 5-6 related SKUs for **at least 10** anchor products.

I'll generate `orders.csv` with a small script once your catalog exists (that's a good
lesson in synthetic data and noise).

**Test for "done":** `python scripts/validate_catalog.py` prints the category counts with no errors.
