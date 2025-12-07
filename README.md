# Marketing AI Agent

Multi-platform marketing copilot that blends **Agentic RAG** with a **Knowledge Graph (KG)** to answer marketing questions and generate platform-optimized ad copy. Built for the AI Intern assignment: the README now captures requirements, LangChain/LangGraph orchestration, setup, and evaluation details. Demo video is ready; deployment is intentionally out of scope for now.

## What It Does
- Classifies queries into **Q&A** or **ad copy optimization** and routes through a LangGraph workflow.
- Uses **Chroma + BGE-small** embeddings for semantic retrieval (local, no rate limits) plus a **NetworkX KG** that encodes platform constraints (char/headline/hashtag limits), tone preferences, ad-type effectiveness, and CTA mappings.
- Generates optimized copy for Facebook, Instagram, Google Ads, LinkedIn, Twitter, and TikTok with enforced character limits, recommended CTAs, and tone adaptation.
- Captures **feedback** into JSON memory so high-rated copies become reusable patterns; lightweight conversation memory per session.

## Architecture & Orchestration (LangGraph)
- **State**: query, ad_text, target_platform, tone, industry, ad_type, retrieved_knowledge, platform_info, recommended_platforms, response, optimized_copies, recommendations, conversation_history.
- **Nodes**: `classifier` → (`retriever` → `qa_generator` for Q&A) | (`kg_query` → `retriever` → `copy_optimizer` for optimization) → END.
- **LLM**: `gemini-2.5-flash` (`langchain_google_genai`), `temperature=0.7`; requires `GOOGLE_API_KEY` in `.env`.
- **Vector store**: Chroma persisted at `./data/chroma_db` with BAAI/bge-small-en-v1.5 embeddings.
- **Knowledge Graph**: `MarketingKnowledgeGraph` persisted to `./data/marketing_kg.pickle`; platforms + tones + ad types + industries + CTAs with preference/fit/CTA edges.
- **Memory**: `./data/agent_memory.json` stores feedback, successful patterns, query cache, and stats.

## Data & Retrieval
- **Ingestion** (`data_ingestion.py`): PDF, TXT, DOCX, Excel, CSV (platform-aware column picking), JSON (LinkedIn ads), directory walker, and basic web scraping via BeautifulSoup; chunks with `RecursiveCharacterTextSplitter` (1k/100 overlap).
- **Build vector store**: place docs in `./data/documents/`, then run `python vectorstore_setup.py`. Agent falls back to LLM knowledge if the store is absent.

## Running Locally
```bash
pip install -r requirements.txt
echo "GOOGLE_API_KEY=your_key" > .env
python vectorstore_setup.py   # optional but recommended
python main.py
```
- Open `http://127.0.0.1:8000` for the built-in chat UI (no build step).
- Simple curl example: `curl "http://127.0.0.1:8000/run-agent?query=Create%20a%20summer%20sale%20ad%20for%20Instagram"`

## API & Web UI
- `GET /` → returns the static chat UI.
- `GET /run-agent?query=...&conv_id=...` → runs the LangGraph agent; keeps last 3 turns per `conv_id`; returns JSON and pre-rendered Markdown HTML.
- `POST /run-agent` (form params) → same as GET convenience.
- `POST /feedback` → `{query, generated_copy, platform, rating, context?}`; stores feedback and successful patterns in memory.
- Frontend: inline HTML/CSS/JS, suggestion chips, feedback buttons, Markdown rendering via `markdown` lib.

## Evaluation & Testing
- Metrics (`evaluation/metrics.py`): platform compliance (char/hashtags), tone match, CTA presence, hallucination check (numeric claims vs sources), ROUGE when a reference is provided; outputs overall score + letter grade.
- `python evaluate_agent.py` runs three canned scenarios (Instagram, LinkedIn, TikTok), prints scores/grades, and logs feedback into memory.
- Integration tests (`tests/test_agent.py`) expect the API running at `http://localhost:8000`. Note: some scaffolded routes in the test file (`/optimize-copy`, `/knowledge-query`, etc.) are not wired in `main.py` yet; the active endpoints are listed above.

## Knowledge Graph Snapshot
- Platforms: Facebook, Instagram, Google_Ads, LinkedIn, Twitter, TikTok (2024 limits, best times, avg CTR, tone prefs, industry fit, CTA mapping).
- Tones: Professional, Casual, Urgent, Playful, Informative, Conversational, Authoritative, Friendly.
- Ad Types: Promotional, Awareness, Engagement, Educational, Retargeting, Lead_Generation.
- CTAs: Shop_Now, Learn_More, Sign_Up, Get_Started, Download, Book_Now, Try_Free, Contact_Us.

## Memory & Feedback Loop
- `agent.memory.AgentMemory` keeps feedback history, successful patterns (ratings ≥4), platform/tone performance, query cache (last 100), and learning insights.
- Example feedback call:
```bash
curl -X POST http://127.0.0.1:8000/feedback \
	-H "Content-Type: application/json" \
	-d '{"query":"Summer sale ad","generated_copy":"Save 50% today","platform":"Instagram","rating":5,"context":{"tone":"urgent"}}'
```

## Notes & Limitations
- Vector store is user-supplied; if absent, the agent still answers using LLM general knowledge.
- Tone match uses keyword heuristics; could be upgraded with embedding-based tone classification.
- Memory file can grow; minimal pruning (caches capped at 100 entries).
- Deployment is not included in this assignment; focus is local run + demo video.

## Roadmap (post-assignment ideas)
- Wire remaining scaffolded endpoints or align tests to active routes.
- Add Dockerfile + Procfile if deployment is needed later.
- Add streaming responses and stronger hallucination checks (semantic alignment to retrieved docs).
- Expand KG with real campaign performance data and add auth/rate limiting for production use.


