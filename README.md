# Trendbox Product Matching

Trendbox links Turkish retail product names to barcodes. It looks for spelling matches first, retrieves candidates with character-level TF-IDF, then reranks them with multilingual MiniLM embeddings. A Streamlit dashboard lets operators inspect uncertain matches, record decisions, and audit pack-size conflicts.

The repository includes a **100,585-row catalogue** and a local FastAPI service. The documented retrieval benchmark reached **79.2% Recall@3** on 500 held-out spelling variants. [See the evaluation setup and results](#results).

**[Watch the dashboard demo (MP4)](docs/media/trendbox-dashboard-demo.mp4)** · **[Run it locally](#quick-start)** · **[Explore the API](#api)**

## Dashboard walkthrough

The recording uses a 4,227-row sample from the included catalogue. The batch triaged 418 unique unmatched products and opened a queue with 148 pending decisions. The demo follows one decision from the review screen to the updated queue.

| Time | Screen | What to look for |
|------|--------|------------------|
| 0:00 | **Home** | Catalogue size, pending decisions, and API health. |
| 0:04 | **Review** | Compare the source product with ranked barcode suggestions, then record a rejection and advance the queue. |
| 0:14 | **Analytics** | Match outcomes and throughput from the current database. |
| 0:21 | **Quality** | Pack-size verdicts and a side-by-side audit of verified pairs. |
| 0:31 | **Pipeline** | Catalogue and index counts, plus the last batch breakdown. |

---

## Table of contents

- [Dashboard walkthrough](#dashboard-walkthrough)
- [Quick start](#quick-start)
- [Overview](#overview)
- [Architecture](#architecture)
  - [Runtime system](#runtime-system)
  - [Matching cascade](#matching-cascade)
  - [Data pipeline (offline)](#data-pipeline-offline)
  - [Human review loop](#human-review-loop)
- [Design decisions](#design-decisions)
- [Results](#results)
- [Operations](#operations)
- [API](#api)
- [Project layout](#project-layout)
- [Testing & CI](#testing--ci)
- [Configuration](#configuration)
- [Match Quality](#match-quality)
- [Documentation](#documentation)
- [License](#license)

---

## Overview

Trendbox receives product data from multiple sources. Some rows have complete barcodes; others do not. The same SKU often appears under different spellings (`Nutella 400gr` vs `Nutella Fındık Kreması 400 g`). Manual matching does not scale.

This system:

- **Profiles** catalogue quality before matching (duplicates, collisions, enrichment gaps)
- **Resolves** unmatched names via a cascaded pipeline — deterministic blocking first, ML for the long tail
- **Triages** each product into auto-approve, review queue, or auto-reject from rank-1 confidence
- **Surfaces** uncertain matches to operators with ranked suggestions and explanations
- **Persists** all decisions to SQLite and exposes live analytics

| Catalogue metric | Value |
|------------------|------:|
| Total rows | 100,585 |
| Barcoded reference rows | 58,434 |
| Unmatched (to link) | 42,151 |
| Barcodes with multiple spellings | 9,132 |
| Exact name overlap (unmatched ↔ barcoded) | 2,773 |

---

## Architecture

### Runtime system

```mermaid
flowchart LR
  subgraph operator["Operator layer"]
    UI["Streamlit UI\n:8501"]
  end

  subgraph backend["Serving layer"]
    API["FastAPI\n:8000"]
    Matcher["ProductMatcher"]
  end

  subgraph storage["Persistence & indexes"]
    DB[("SQLite\nmatching.db")]
    Index["data/matcher_index/\nTF-IDF + FAISS"]
  end

  CSV["mix_products.csv"]

  UI -->|"HTTP (TRENDBOX_API_URL)"| API
  API --> Matcher
  Matcher --> Index
  API --> DB

  Pipeline["pipeline.py"] --> CSV
  Pipeline --> Index
  Pipeline --> DB
  Pipeline --> API
  Pipeline --> UI
```

`pipeline.py` is the single bootstrap entry point: load data → build or restore indexes → batch match → start API → launch UI.

### Matching cascade

```mermaid
flowchart TD
  Q["Unmatched product"] --> S0["Stage 0\nexact / fuzzy blocking"]
  S0 -->|"hit"| C["Confidence ensemble"]
  S0 -->|"miss"| TF["Stage 1: TF-IDF\ntop 50 candidates"]
  TF --> EM["Stage 2: Embedding rerank\ntop 3 (FAISS + MiniLM)"]
  EM --> C
  C --> T{"Triage band"}
  T -->|"≥ 0.90"| A["Auto-approved"]
  T -->|"0.60 to < 0.90"| R["Pending review"]
  T -->|"< 0.60"| X["Auto-rejected"]
  R --> UI["Operator UI"]
```

### Data pipeline (offline)

End-to-end ingestion and index build before serving. Detail: [`docs/DATA_PIPELINE.md`](docs/DATA_PIPELINE.md).

```mermaid
flowchart TD
    raw["Raw CSV\nmix_products.csv"]
    profile["1 · Profile\ndata_profile"]
    clean["2 · Normalize · Enrich · Classify\npreprocess"]
    dbLoad["3 · Canonical rows → SQLite"]
    aliasIndex["4 · Full alias index\nTF-IDF + FAISS"]
    stage0["5 · Stage 0 resolver\nblocking"]
    stage12["6 · TF-IDF + Embedding\nmatcher"]
    triage["7 · Confidence triage\nbatch"]
    ui["Review UI"]

    raw --> profile --> clean
    clean --> dbLoad
    clean --> aliasIndex
    dbLoad --> stage0
    aliasIndex --> stage0
    stage0 -->|"unresolved"| stage12
    stage12 --> triage --> ui
    stage0 -->|"exact / fuzzy hit"| triage
```

### Human review loop

Medium-confidence products enter the operator queue; one decision resolves the whole product (sibling suggestions are superseded).

```mermaid
sequenceDiagram
    participant Op as Operator
    participant UI as Streamlit UI
    participant API as FastAPI
    participant DB as SQLite

    Op->>UI: Open Review page
    UI->>API: GET /match/next
    API->>DB: Fetch pending rank-1
    DB-->>API: Product + top-3 suggestions
    API-->>UI: MatchResponse
    Op->>UI: Approve or reject
    UI->>API: POST /decision/{id}
    API->>DB: Persist decision, supersede siblings
    API-->>UI: next_pending_count
```

### Layer responsibilities

| Layer | Responsibility | Key modules |
|-------|----------------|-------------|
| **Ingestion** | Turkish normalisation, brand/weight extraction, product-kind classification, catalogue profiling | `preprocess.py`, `data_profile.py`, `reference_catalog.py` |
| **Resolution** | Stage 0 blocking, two-stage ML matcher, product-level batch triage | `blocking.py`, `matcher.py`, `batch.py`, `confidence.py` |
| **Indexes** | TF-IDF fit/cache, FAISS embedding index, unified snapshot dir | `index_builder.py`, `tfidf_retriever.py`, `embedding_reranker.py` |
| **Persistence** | ORM models, match/decision storage, analytics queries | `src/db/`, `database.py` (facade) |
| **API** | REST contract for UI and automation | `api/main.py`, `api/schemas.py` |
| **UI** | Review queue, analytics dashboards, pipeline health | `ui/app.py`, `ui/pages/` |
| **Config** | Paths, ports, env overrides | `src/config.py` |

### Scoring model

Ranked suggestions use an ensemble score; triage is decided from **rank-1 only** (one product → one outcome):

```
confidence = 0.40×TF-IDF + 0.40×embedding + 0.20×fuzzy
           + brand/weight match bonus (+0.05 each)
           − brand mismatch penalty (−0.20)
           − weight mismatch penalty (−0.15)
```

**Triage rules** (applied in order):

1. Exact normalized name match → `auto_approve`
2. Confirmed pack-size conflict → review by default, or reject under the configured [quality policy](#match-quality)
3. Brand matches with confidence from 0.45 up to 0.60 → review
4. Standard confidence bands → approve at 0.90 or above, review from 0.60 up to 0.90, reject below 0.60

Fresh produce (`product_kind = fresh`) skips false brand-mismatch penalties. Thresholds are justified by held-out evaluation — see [Results](#results).

### Matcher index cache

All retrieval artifacts live in one directory (default `data/matcher_index/`):

| File | Purpose |
|------|---------|
| `tfidf.joblib` | Stage 1 character TF-IDF index |
| `embedding_index.faiss` | Stage 2 FAISS vector index |
| `embedding_index_meta.joblib` | FAISS row metadata |
| `reference_embeddings.npy` | Cached reference embeddings |

`pipeline.py` builds here; FastAPI loads from here on startup.

---

## Design decisions

1. **Resolve easy matches first.** About 2,773 unmatched rows share an exact normalised name with a barcoded row. Stage 0 handles spelling matches before the retrieval model runs.

2. **Retrieve and rerank.** Character-level TF-IDF retrieves up to 50 candidate spellings. MiniLM embeddings add a semantic similarity score before the matcher returns up to three suggestions.

3. **Full alias index, canonical DB.** All 58,434 barcoded spellings are indexed for search; SQLite stores one canonical row per barcode. Dropping duplicate barcodes on load would discard 23k+ useful retrieval aliases.

4. **Product-level triage.** Status is set from rank-1 confidence only. Alternatives are stored as `alternative` (pending) or `superseded` (auto-resolved) — a product is never simultaneously approved and pending.

5. **Review ambiguous matches.** Operators can inspect why a candidate was ranked, compare pack sizes, and approve a suggestion or reject the set.

6. **Single cache directory.** One `data/matcher_index/` tree avoids drift between build-time and API load paths.

---

## Results

Metrics from `scripts/evaluate.py` (held-out same-barcode alternate spellings) and a full batch run on the catalogue. Regenerate with the commands in [Operations](#operations).

### Retrieval quality (500 held-out queries)

| Approach | Recall@1 | Recall@3 |
|----------|---------:|---------:|
| TF-IDF only | ~0.60 | ~0.79 |
| **Two-stage matcher** | **0.608** | **0.792** |

Recall@3 measures whether the correct barcode appears in the first three suggestions. These held-out queries are alternate spellings from known barcode groups.

### Recorded full-catalogue batch

Stage 0 describes how rows were resolved. It can overlap the approval, review, and rejection counts.

| Outcome | Count |
|---------|------:|
| Stage 0 resolved | 3,441 |
| Auto-approved | 8,350 |
| Pending review | 12,001 |
| Auto-rejected | 18,173 |
| Avg confidence | 0.639 |

---

## Quick start

The walkthrough was recorded with Python **3.12**. The first run needs an internet connection to download `paraphrase-multilingual-MiniLM-L12-v2` and takes longer while it builds the indexes and runs the batch.

```bash
git clone https://github.com/Nabilhassan12345/trendbox-product-matching.git
cd trendbox-product-matching
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python pipeline.py
```

| Service | URL |
|---------|-----|
| Operator UI | http://localhost:8501 |
| API docs (Swagger) | http://localhost:8000/docs |
| Health check | http://localhost:8000/health |

Open **Review** after startup to see pending matches. Inspect the ranked suggestions and select a decision. **Analytics** reflects the stored outcomes, and **Quality** shows pack-size checks on the top-ranked matches.

Trendbox runs on your machine. It stores generated indexes in `data/matcher_index/` and matches and operator decisions in `data/matching.db`.

---

## Operations

| Goal | Command |
|------|---------|
| Full system (default) | `python pipeline.py` |
| Start app without re-matching | `python pipeline.py --skip-batch` |
| Force index rebuild | `python pipeline.py --rebuild` |
| Batch match only (no API/UI) | `python scripts/run_batch.py` |
| Catalogue quality report | `python scripts/profile_data.py` |
| Size quality audit (DB) | `python3 scripts/audit_size_quality.py` |
| Recall@k + threshold sweep | `python scripts/evaluate.py --max-queries 1000` |
| API only | `uvicorn api.main:app --port 8000` |
| UI only | `streamlit run ui/app.py` |

Copy `.env.example` to `.env` to override paths and ports. This stack is intended for local use.

Use `python pipeline.py --skip-batch` to reopen the app with existing decisions. A fresh batch, including **Run now** in the dashboard, replaces existing match records and decisions. Back up the SQLite file before rebuilding a catalogue you have already reviewed.

---

## API

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/health` | Service status and queue depth |
| `GET` | `/stats` | Aggregate matching statistics |
| `GET` | `/analytics` | Full dashboard payload |
| `GET` | `/catalog/profile` | Catalogue quality JSON + live stats |
| `GET` | `/match/next` | Next product in review queue |
| `POST` | `/decision/{match_id}` | Operator approve / reject |
| `POST` | `/matches/{match_id}/reopen` | Re-queue auto-rejected match |
| `GET` | `/matches/recent` | Recent resolved matches by outcome |
| `POST` | `/batch_process` | Run matching for all unmatched products |
| `GET` | `/quality/summary` | Rank-1 size-verdict aggregates |
| `GET` | `/quality/matches` | Paginated matches by size verdict |
| `POST` | `/quality/matches/{id}/resolve` | Reject or reopen a quality conflict |

Interactive schema: http://localhost:8000/docs

---

## Project layout

```
pipeline.py                 # Bootstrap: load → index → batch → API → UI
src/
  config.py                 # Paths, ports, env overrides
  db/                       # models · session · catalog · matches · analytics
  index_builder.py          # TF-IDF / FAISS build + cache
  blocking.py               # Stage 0 exact/fuzzy resolver
  matcher.py                # Two-stage orchestration
  batch.py                  # Product-level triage (shared by pipeline + API)
  confidence.py             # Ensemble scoring + triage bands
api/                        # FastAPI + Pydantic schemas
ui/
  app.py                    # Streamlit home
  pages/                    # Review · Analytics · Pipeline · Quality
  utils/                    # theme · layout · components · charts
scripts/                    # evaluate · profile_data · run_batch · audit_size_quality
tests/                      # pytest suites + run_all_tests.py
docs/                       # DATA_PIPELINE.md · CALISMA_RAPORU.md
data/
  mix_products.csv          # Source catalogue (pipe-separated)
  matcher_index/            # Generated indexes (gitignored)
  matching.db               # Generated SQLite (gitignored)
  reports/                  # catalog_profile.json · evaluation_summary.json
```

---

## Testing & CI

```bash
python -m pip install "pytest==8.4.2"
python -m pytest tests/          # unit + API integration
python tests/run_all_tests.py    # file checks + imports + data smoke + pytest
```

GitHub Actions runs `run_all_tests.py` on every push and pull request to `main` (see `.github/workflows/ci.yml`).

---

## Configuration

All variables are optional. Copy `.env.example` to `.env`:

| Variable | Default | Purpose |
|----------|---------|---------|
| `TRENDBOX_DATA_CSV` | `data/mix_products.csv` | Source catalogue CSV |
| `TRENDBOX_DB_PATH` | `data/matching.db` | SQLite database path |
| `TRENDBOX_MATCHER_INDEX` | `data/matcher_index` | Matcher index directory |
| `TRENDBOX_CATALOG_PROFILE` | `data/reports/catalog_profile.json` | Catalog quality report |
| `TRENDBOX_API_URL` | `http://localhost:8000` | API base URL for the UI |
| `TRENDBOX_API_PORT` | `8000` | API port (`pipeline.py`) |
| `TRENDBOX_UI_PORT` | `8501` | Streamlit port (`pipeline.py`) |
| `TRENDBOX_SIZE_CONFLICT_POLICY` | `review` | Pack-size conflict triage: `review` or `reject` |

---

## Match Quality

Rank-1 matches are scored for **pack-size consistency** between the unmatched product and the top suggestion. Extracted weights (`150 g`, `kg`, `adet`, …) drive three verdicts:

| Verdict | Meaning |
|---------|---------|
| `size_verified` | Both sides have a pack size and they match |
| `size_conflict` | Both sides have a pack size and they differ |
| `size_unknown` | Weight missing on one or both sides |

**Guardrails (Phase 1+):** `size_conflict` never receives `auto_approve`. Triage follows `TRENDBOX_SIZE_CONFLICT_POLICY`:

- `review` (default) — conflict goes to the operator queue
- `reject` — conflict is `auto_rejected`

**Retrieval hardening:** When the query pack size is known, Stage 1 TF-IDF and the embedding rerank pool **exclude definite weight mismatches** (unknown candidate weights are kept for recall).

**Operator surfaces:**

- **Review** — amber banner on `size_conflict`, green caption on `size_verified`
- **Quality** (`ui/pages/04_Quality.py`) — KPIs, conflict list, reject/reopen actions
- **Home** — catalog integrity % and conflict count from `/quality/summary`

**Audit CLI** (read-only):

```bash
python3 scripts/audit_size_quality.py
python3 scripts/audit_size_quality.py --csv data/reports/size_conflicts_auto_approved.csv
```

Expect **zero** rank-1 rows with `size_conflict` + `auto_approved` after guardrails are active.

---

## Documentation

| Document | Description |
|----------|-------------|
| [`docs/DATA_PIPELINE.md`](docs/DATA_PIPELINE.md) | Ingestion cascade, alias index design, catalogue profile metrics |
| [`docs/CALISMA_RAPORU.md`](docs/CALISMA_RAPORU.md) | Turkish project report (problem, approach, results) |
| [`docs/MATCH_QUALITY_DEMO.md`](docs/MATCH_QUALITY_DEMO.md) | Pack-size audit and operator walkthrough |
| [`notebooks/`](notebooks/) | Exploration and experiment notebooks |

---

## License

Released under the [MIT License](LICENSE).
