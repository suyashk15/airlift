# discovery

AI sales discovery engine for dev-tool founders — MVP tuned for **LLM eval / observability founders** selling to AI engineering leads at Series A–C companies shipping LLM features in production.

Given the founder's product + ICP hypothesis, the system pulls live public signals (Greenhouse jobs + GitHub repos/issues), runs a 3-stage Claude reasoning pipeline (qualify → why-now → brief), and produces 15–20 researched account cards. Clicking a card reveals the **raw evidence next to the AI reasoning** — that's the demo's wow moment.

## Architecture

```
SignalSource (Protocol)   ← GreenhouseSource, GitHubSource
Reasoner[TIn, TOut]       ← QualifyReasoner, WhyNowReasoner, BriefReasoner
Repository (Protocol)     ← SQLiteRepository
LLMClient (Protocol)      ← ClaudeClient (anthropic SDK + prompt caching)
```

Four SOLID seams, concrete implementations behind each. `build_pipeline(settings)` is the factory that wires the Python runtime; the Next.js UI is a separate app that talks to the FastAPI backend over HTTP.

## Quickstart

```bash
# 1. Python backend
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
# edit .env: set ANTHROPIC_API_KEY and (optional) GITHUB_TOKEN
discover seed                # loads 35 seeded AI companies
discover sources-test anthropic  # smoke test Greenhouse + GitHub
discover serve               # FastAPI on :8000

# 2. Next.js frontend (separate terminal)
cd web && npm install && npm run dev
# open http://localhost:3000
```

## Commands

| Command | Description |
|---|---|
| `discover seed [--csv data/seed_companies.csv]` | Upsert companies into SQLite |
| `discover sources-test <company_id>` | Fetch live Greenhouse + GitHub signals for one company |
| `discover run --profile examples/eval_founder.json [--limit 20]` | Run full pipeline from CLI |
| `discover show <company_id> --run-id <id>` | Dump brief + evidence to terminal |
| `discover serve [--port 8000]` | Start FastAPI backend |

## API endpoints

| Method | Path | |
|---|---|---|
| `GET` | `/companies` | List seeded companies |
| `POST` | `/runs` | Start a discovery run (body: `FounderProfile`) |
| `GET` | `/runs/{id}` | Run status + progress |
| `GET` | `/runs/{id}/briefs` | Card-view summary for the grid |
| `GET` | `/briefs/{company_id}?run_id=<id>` | Full brief + evidence (for the drawer) |

## Project layout

```
discovery/
├── src/discovery/       # Python backend
│   ├── domain.py        # Pydantic domain models
│   ├── protocols.py     # SOLID seams
│   ├── config.py        # pydantic-settings
│   ├── sources/         # GreenhouseSource, GitHubSource
│   ├── llm/             # ClaudeClient, reasoners, prompts
│   ├── pipeline/        # DiscoveryPipeline + Scorer prefilter
│   ├── storage/         # SQLiteRepository
│   ├── api/             # FastAPI app, routes, DTOs
│   └── cli.py
├── web/                 # Next.js 16 frontend
│   ├── app/             # App Router pages
│   ├── components/      # FounderForm, BriefCard, EvidenceDrawer
│   └── lib/             # typed API client + shared types
├── tests/               # pytest — 19 tests, no network
├── data/
│   ├── seed_companies.csv
│   └── discovery.db     # gitignored
└── examples/eval_founder.json
```

## Testing

```bash
source .venv/bin/activate && pytest -q    # 19 tests, no network, <1s
```

## Demo-day prep

1. **Seed**: `discover seed`
2. **Warm the cache**: run the pipeline on all 30 seed companies once — `discover run --profile examples/eval_founder.json --limit 30`. This populates `SIGNAL_CACHE_HOURS=24` hours of cached signals so re-runs are instant.
3. **Pick hero companies**: identify the 3 strongest cards (highest confidence + most specific why-now). Rehearse walking through one live.
4. **Start servers**: one terminal for `discover serve`, another for `cd web && npm run dev`.

## Risks mitigated

- Flaky scrapers / missing slugs → sources skip silently (`None` slug) or on 404/422
- Per-source failures → `asyncio.gather(return_exceptions=True)` — one source down never aborts the company
- Per-company failures → caught per-company, logged, partial brief saved with `status="error"`
- LLM cost blowup → prompt caching on founder profile + `effort=medium` + keyword prefilter drops ~40% of companies before Stage A
- Structured-output parse errors → caught and surfaced as `status="llm_parse_failed"`, run continues

## Configuration (`.env`)

| Var | Default | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | — | Required to run the pipeline |
| `ANTHROPIC_MODEL` | `claude-sonnet-4-6` | |
| `GITHUB_TOKEN` | — | Optional but raises rate limit from 60/h → 5000/h |
| `HTTP_MAX_CONCURRENCY` | `8` | Parallel companies processed |
| `SIGNAL_CACHE_HOURS` | `24` | Reuse cached signals within this window |
| `LLM_MAX_TOKENS` | `1500` | Per-stage cap |
| `CORS_ORIGINS` | `http://localhost:3000` | Comma-separated |
