# 🏨 HB Hotel Mapping Engine

A full-stack system for automated hotel entity resolution — it matches hotel records from multiple suppliers against a centralized master hotel database using a hybrid of rule-based scoring and AI-powered semantic similarity, with a frontend for reviewing and managing matches.

## Why this exists

Suppliers represent the same physical hotel in inconsistent ways — different names, addresses, formatting, and IDs. For example, all of these may refer to one property:

- The Grand Hyatt Mumbai
- Grand Hyatt Mumbai
- Grand Hyatt Hotel - Mumbai
- Grand Hyatt, Mumbai

Exact string matching can't reliably resolve this. This project consolidates supplier records into a single, canonical master hotel entity.

## Key Features

- Automatic hotel matching with AI-assisted validation for borderline cases
- Manual review workflow for uncertain matches
- Master hotel creation and embedding generation
- Asynchronous batch processing (Celery + Redis)
- PostgreSQL/PostGIS/pgvector-based candidate filtering and similarity search
- Mapping statistics and search APIs

---

## Architecture

```
Supplier Data → Import → Normalization → supplier_hotels → Mapping Queue
                                                                 │
                                                                 ▼
                                                      Candidate Generation
                                                       (PostGIS radius filter)
                                                                 │
                                                                 ▼
                                                      Rule-Based Scoring
                                                                 │
                                    ┌────────────────────────────┴───────────────────────────┐
                                    ▼                                                          ▼
                             High Confidence                                             Borderline
                                    │                                                          │
                                    │                                            Embedding → pgvector Search
                                    │                                            (AI similarity validation)
                                    │                                                          │
                                    └────────────────────────────┬───────────────────────────┘
                                                                 ▼
                                                          Final Decision
                                              ┌──────────────────┼──────────────────┐
                                              ▼                  ▼                  ▼
                                        AUTO_MATCH         MANUAL_REVIEW      CREATE_NEW_MASTER
```

**Why hybrid?** Rule-based matching is fast, explainable, and cheap for filtering. AI/semantic similarity handles cases where naming conventions vary too much for rules alone. Combining both — with manual review as a fallback — keeps auto-matching reliable without over-creating masters.

---

## Core Components

| Component | Responsibility |
|---|---|
| **Import Service** | Loads supplier hotel data into `supplier_hotels`, keeping supplier IDs and metadata intact. |
| **Normalization** (`app/normalization/normalizer.py`) | Standardizes name, address, city, coordinates, etc. to reduce formatting/casing noise before matching. |
| **Master Hotel DB** (`master_hotels`) | Canonical hotel entities; supplier records link to these via `hotel_mappings`. |
| **Candidate Generation** | Uses PostGIS spatial filtering (country, city, radius) to shortlist master hotels instead of comparing against the entire database. |
| **Rule-Based Matching** (`matcher.py`) | Scores candidates on geographic distance, name similarity, address similarity, star rating, and chain info. |
| **AI Integration** (`ai_integration_service.py`, `ai_similarity_service.py`) | Triggered only for borderline rule scores — builds hotel text, embeds it, and runs a pgvector cosine-similarity search against the top rule-based candidates. |
| **Hotel Text Builder** | Converts hotel name/address/city/country into a consistent string for embedding. |
| **Embedding Service** (`master_embedding_service.py`) | Generates and stores 384-dim Sentence Transformer embeddings for master hotels via pgvector, avoiding duplicates. |
| **Queue Processing** (`queue_processing_service.py`) | Celery-driven batch pipeline: queue → matching → AI validation → decision → DB update. |
| **Manual Review Service** | Handles Approve / Create New Master / Reject decisions on flagged records. |

### Decision logic

- **AUTO_MATCH** — high rule-based confidence, or a borderline score confirmed by AI selecting the same master hotel.
- **MANUAL_REVIEW** — borderline score where AI isn't confident, or AI disagrees with the rule-based candidate.
- **CREATE_NEW_MASTER** — no suitable candidate found; a new master hotel is created and embedded immediately.

Manual review outcomes: **Approve** (maps to suggested master) → **Create New Master** (creates + embeds) → **Reject** (returns to pending queue).

---

## Tech Stack

| Layer | Tools |
|---|---|
| Backend | Python 3.11, FastAPI, Uvicorn, SQLAlchemy (async) |
| Frontend | Vite, JavaScript, ESLint |
| Database | PostgreSQL 16, PostGIS, pgvector, pg_trgm |
| AI / Matching | Sentence Transformers, cosine similarity, RapidFuzz, rule-based scoring |
| Background Processing | Celery, Redis |
| Infra | Docker, Docker Compose |
| Data Processing | Pandas, NumPy, OpenPyXL |

---

## Project Structure

```
├── app/
│   ├── api/                # hotel_routes.py, mapping.py
│   ├── database/           # connection.py
│   ├── jobs/                # celery_app.py, mapping_worker.py
│   ├── matching/            # matcher, embedding, AI + vector similarity services
│   ├── models/               # hotel.py, schemas.py
│   ├── normalization/        # normalizer.py
│   ├── repositories/         # hotel_repository.py
│   ├── services/              # import, mapping, manual review, queue processing, etc.
│   ├── utils/
│   └── main.py
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── eslint.config.js
│
├── scripts/
│   ├── init.sql
│   └── run_full_mapping.py
│
├── Dockerfile / Dockerfile.db / docker-compose.yml
├── requirements.txt
└── config.py
```

---

## Setup

### Backend

**Prerequisites:** Python 3.11, Docker Desktop, Docker Compose, Git

```bash
# 1. Clone
git clone https://github.com/ishaw015/HB_Mapping_Engine.git
cd HB_Mapping_Engine

# 2. Virtual environment
python3.11 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
cp .env.example .env             # then fill in DB/Redis values
```

Example local `.env` values:

```
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5436/hotel_mapping
SYNC_DATABASE_URL=postgresql+psycopg2://postgres:postgres@localhost:5436/hotel_mapping
REDIS_URL=redis://localhost:6380/0
CELERY_BROKER_URL=redis://localhost:6380/0
CELERY_RESULT_BACKEND=redis://localhost:6380/1
```

> ⚠️ Never commit `.env` files or credentials to GitHub.

### Run with Docker

```bash
docker compose up -d --build   # starts PostgreSQL/PostGIS/pgvector, Redis, API, Celery worker
docker ps                      # verify containers
docker compose down            # stop
```

The DB init script (`scripts/init.sql`) creates the `postgis`, `pg_trgm`, and `vector` extensions plus project tables. It only runs on first volume creation — if you change it later, recreate the DB volume in dev.

### Run backend locally

```bash
uvicorn app.main:app --reload
# API:   http://localhost:8000
# Docs:  http://localhost:8000/docs

# Celery worker
celery -A app.jobs.celery_app worker --loglevel=info
# Windows dev: add --pool=solo
```

### Frontend

**Prerequisites:** Node.js, npm

```bash
cd frontend
npm install
npm run dev
```

> Update the API base URL in the frontend config/env if your backend isn't running on the default `http://localhost:8000`. Check `frontend/package.json` for the exact `build`/`preview` scripts if you need a production build.

---

## Mapping Workflow

1. Import supplier data → `supplier_hotels`
2. Populate `hotel_mapping_queue` (status: Pending)
3. Generate master embeddings (`MasterEmbeddingService`)
4. Start mapping via API → triggers Celery task
5. Candidate generation (geographic filtering)
6. Rule-based scoring (geography, name, address, star rating, chain)
7. AI validation for borderline candidates
8. Final decision: `AUTO_MATCH` / `MANUAL_REVIEW` / `CREATE_NEW_MASTER`
9. Database + queue status update

**Queue states:** `Pending → Processing → Completed`, with branches to `ManualReview` or `Failed`. Manual review resolves to `Completed` (Approve / Create New Master) or back to `Pending` (Reject).

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/embeddings/generate-masters` | Generate master hotel embeddings (Celery) |
| POST | `/api/v1/mapping/run` | Start queue processing (`limit`, `apply_decision` params) |
| GET | `/api/v1/mapping/statistics` | Overall mapping statistics |
| GET | `/api/v1/mapping/supplier-statistics` | Statistics grouped by supplier |
| POST | `/api/v1/manual-review/{supplier_hotel_id}/approve` | Approve suggested master mapping |
| POST | `/api/v1/manual-review/{supplier_hotel_id}/create-master` | Create new master from supplier record |
| POST | `/api/v1/manual-review/{supplier_hotel_id}/reject` | Reject and return to pending |
| GET | `/api/v1/master-hotels/search?q=<query>` | Search master hotels |
| GET | `/api/v1/master-hotels/{master_hotel_id}` | Get a master hotel |
| GET | `/api/v1/master-hotels/{master_hotel_id}/mappings` | Get supplier hotels mapped to a master |

---

## Evaluation Notes

Mapping output has been compared against a reference dataset, surfacing discrepancies such as cluster splitting, over-merging, missing/duplicate supplier mappings, and candidate-generation gaps. These findings are actively feeding back into tuning — current output isn't treated as ground truth.

## Roadmap

- **Candidate generation** — adaptive search radius, multi-stage expansion, better handling of missing coordinates
- **Rule scoring** — tune feature weights/thresholds, improve address & name normalization, incorporate chain info more consistently
- **AI validation** — better candidate selection, more robust embedding text, confidence calibration, benchmark embedding models
- **Data quality** — coordinate validation, supplier-specific cleaning, duplicate detection
- **Evaluation** — larger labeled dataset to track precision/recall/F1, false-match and over-merge rates
- **Ops** — unit/integration test coverage, Celery job monitoring, retry analytics, mapping confidence dashboards, vector index optimization for scale

---

## Security

Never commit `.env`, credentials, API keys, raw supplier datasets, or generated mapping files — `.gitignore` covers these. Use `.env.example` as the local config template.

## License

Copyright © 2026 Hummingbird Digital Pvt Ltd. All rights reserved.

This software and associated documentation are proprietary and confidential.
Unauthorized copying, distribution, modification, or use of this software,
in whole or in part, is strictly prohibited without prior written permission
from Hummingbird Digital Pvt Ltd.
