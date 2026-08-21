🏨 HB Hotel Mapping Engine

A backend system for automated hotel entity resolution and mapping across multiple hotel suppliers.

The system takes hotel records from different suppliers, normalizes and stores them, identifies potential matches against a centralized master hotel database, scores those candidates using rule-based matching, and uses AI-powered semantic similarity to validate borderline matches.

The final pipeline supports:

- Automatic hotel matching
- AI-assisted validation
- Manual review
- Creation of new master hotels
- Master hotel embedding generation
- Asynchronous batch processing
- Mapping statistics and search APIs
- PostgreSQL/PostGIS/pgvector-based similarity search

---

📌 Project Overview

Hotel suppliers often represent the same physical hotel using different:

- Hotel names
- Addresses
- Supplier-specific hotel IDs
- Formatting conventions
- Abbreviations
- Location information
- Star ratings

For example, the same hotel might appear as:

The Grand Hyatt Mumbai
Grand Hyatt Mumbai
Grand Hyatt Hotel - Mumbai
Grand Hyatt, Mumbai

Although these records refer to the same physical property, they cannot reliably be matched using an exact string comparison.

The purpose of this project is to consolidate these supplier records into a common master hotel entity.

High-level flow

Supplier Hotel Data
        │
        ▼
Data Import
        │
        ▼
Normalization
        │
        ▼
Supplier Hotel Database
        │
        ▼
Mapping Queue
        │
        ▼
Candidate Generation
        │
        ▼
Rule-Based Matching
        │
        ├───────────────┐
        │               │
        ▼               ▼
High Confidence    Borderline
        │               │
        │               ▼
        │        AI / Embedding Validation
        │               │
        └───────┬───────┘
                │
                ▼
        Final Decision
        │
        ├── AUTO_MATCH
        │
        ├── MANUAL_REVIEW
        │
        └── CREATE_NEW_MASTER

---

🎯 Objectives

The main objectives of the system are:

1. Import hotel records from multiple suppliers.
2. Normalize hotel information into a consistent structure.
3. Maintain a centralized master-hotel database.
4. Generate candidate master hotels efficiently.
5. Calculate rule-based similarity scores.
6. Use semantic embeddings to validate uncertain matches.
7. Automatically map high-confidence matches.
8. Send uncertain matches for manual review.
9. Create new master hotels when no suitable match exists.
10. Process large datasets asynchronously using a queue.
11. Provide APIs for monitoring and managing the mapping process.

---

🏗️ Architecture

The project follows a modular backend architecture built around FastAPI services, PostgreSQL, asynchronous processing, and AI-based similarity.

                    ┌─────────────────────┐
                    │   Supplier Data     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Import Service    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Normalization     │
                    └──────────┬──────────┘
                               │
                               ▼
                 ┌────────────────────────────┐
                 │      supplier_hotels       │
                 └──────────────┬─────────────┘
                                │
                                ▼
                 ┌────────────────────────────┐
                 │   Mapping Queue            │
                 └──────────────┬─────────────┘
                                │
                                ▼
                 ┌────────────────────────────┐
                 │   Matching Service          │
                 └──────────────┬─────────────┘
                                │
                    Candidate Generation
                                │
                                ▼
                 ┌────────────────────────────┐
                 │  Rule-Based Scoring        │
                 └──────────────┬─────────────┘
                                │
                 ┌──────────────┴──────────────┐
                 │                             │
          High Confidence                Borderline
                 │                             │
                 │                             ▼
                 │                  ┌────────────────────┐
                 │                  │ AI Integration     │
                 │                  └─────────┬──────────┘
                 │                            │
                 │                            ▼
                 │                  ┌────────────────────┐
                 │                  │ Embedding Service  │
                 │                  └─────────┬──────────┘
                 │                            │
                 │                            ▼
                 │                  ┌────────────────────┐
                 │                  │ pgvector Search    │
                 │                  └─────────┬──────────┘
                 │                            │
                 └──────────────┬─────────────┘
                                │
                                ▼
                       Final Decision
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 ▼
         AUTO_MATCH       MANUAL_REVIEW    CREATE_NEW_MASTER

---

🧩 Core Components

1. Data Import

Supplier hotel data is imported into the "supplier_hotels" table.

The import pipeline is responsible for:

- Reading supplier data
- Standardizing the data structure
- Normalizing relevant fields
- Storing supplier-specific IDs
- Maintaining supplier information
- Preparing records for mapping

The system is designed so that different supplier datasets can follow the same internal schema.

---

2. Normalization

The normalization layer standardizes hotel information before matching.

Typical fields include:

- Hotel name
- Address
- City
- State
- Country
- Postal code
- Coordinates
- Star rating
- Chain information

This helps reduce differences caused by formatting, capitalization, punctuation, and other variations.

The normalization functionality is located under:

app/
└── normalization/
    └── normalizer.py

---

3. Master Hotel Database

The "master_hotels" table represents the canonical hotel entities.

Each master hotel contains information such as:

master_hotel_id
hotel_name
normalized_name
address
city
state
country
postal_code
latitude
longitude
geo_location
star_rating
created_at

Supplier records are mapped to these master entities through the "hotel_mappings" table.

---

4. Candidate Generation

The matching engine first retrieves potential master hotels instead of comparing a supplier hotel against every master hotel.

Candidate generation currently uses:

- Country
- City
- Geographic location
- PostGIS spatial filtering

The current implementation considers master hotels within a defined geographic radius and then limits the number of candidates passed to the scoring stage.

This significantly reduces the search space.

---

5. Rule-Based Matching

The rule-based matching engine calculates similarity using multiple hotel attributes.

The matching logic considers:

Geographic similarity

Distance between the supplier hotel and master hotel coordinates.

Name similarity

Similarity between:

supplier_normalized_name

and:

master_normalized_name

Address similarity

Comparison between normalized supplier and master addresses.

Star rating

Comparison of the hotel star ratings.

Chain information

Chain similarity can also contribute to the overall score where available.

The individual components are combined into a final rule-based score.

---

6. Rule-Based Decision

The rule engine produces a decision based on the resulting score.

The current workflow broadly separates hotels into:

High score
    ↓
Potential AUTO_MATCH

Borderline score
    ↓
AI validation

Low score
    ↓
CREATE_NEW_MASTER

The borderline range is passed to the AI validation layer rather than relying exclusively on the rule-based score.

This hybrid approach is intended to reduce incorrect automatic matches while avoiding unnecessary master-hotel creation.

---

🤖 7. AI-Assisted Matching

The AI layer is used primarily for borderline rule-based matches.

The system does not blindly perform a vector search across every master hotel.

Instead:

Supplier Hotel
      │
      ▼
Rule-Based Candidate Generation
      │
      ▼
Top Rule-Based Candidates
      │
      ▼
Hotel Text Construction
      │
      ▼
Sentence Embedding
      │
      ▼
pgvector Similarity Search
      │
      ▼
AI Similarity Score
      │
      ▼
Final Decision

This keeps the AI layer focused on cases where the rule engine is uncertain.

---

🧠 8. Hotel Text Builder

Before generating an embedding, hotel information is converted into a consistent text representation.

The input includes:

Hotel Name
Address
City
Country

The resulting text is passed to the embedding model.

This provides a consistent representation of hotel entities for semantic comparison.

---

🔢 9. Embedding Generation

The project uses Sentence Transformers to generate vector representations of hotel records.

The embeddings are stored in PostgreSQL using "pgvector".

The database schema currently defines:

vector(384)

for hotel embeddings.

Master hotel embeddings are generated using:

MasterEmbeddingService

The service supports:

- Generating embeddings for existing master hotels
- Avoiding duplicate master embeddings
- Generating embeddings for newly created master hotels

---

🔍 10. Vector Similarity Search

The vector similarity layer uses PostgreSQL + pgvector.

The system uses cosine similarity to compare the supplier hotel's embedding against candidate master hotel embeddings.

Conceptually:

Supplier Hotel Embedding
          │
          ▼
       pgvector
          │
          ▼
Candidate Master Embeddings
          │
          ▼
Cosine Similarity
          │
          ▼
Ranked AI Matches

The vector search is restricted to the master candidates selected by the rule-based stage.

---

🔄 11. Hybrid Decision System

The final decision combines rule-based matching and AI validation.

AUTO_MATCH

A high-confidence rule score can directly result in an automatic match.

For borderline scores, AI can validate the match.

If:

- AI similarity is sufficiently high, and
- AI selects the same master hotel as the rule-based engine,

the match can be promoted to:

AUTO_MATCH

---

MANUAL_REVIEW

A match is sent for manual review when:

- The rule score is borderline and
- AI does not provide sufficient confidence, or
- AI strongly suggests a different master hotel.

Manual reviewers can then decide whether to:

Approve Match

or:

Create New Master

or:

Reject Review

---

CREATE_NEW_MASTER

When no suitable master candidate is found, the system can create a new master hotel from the supplier record.

A new embedding is then generated for the newly created master hotel.

This ensures future matching operations can use the new master entity.

---

📋 12. Manual Review Workflow

Manual review records are stored in:

manual_review_candidates

The manual review service supports:

Approve

Maps the supplier hotel to the suggested master hotel.

Supplier Hotel
       ↓
Existing Master Hotel
       ↓
MANUAL mapping
       ↓
Queue → Completed

Create New Master

Creates a new master hotel and generates its embedding.

Supplier Hotel
       ↓
Create Master
       ↓
Generate Embedding
       ↓
Create Mapping
       ↓
Queue → Completed

Reject

Removes the review candidate and returns the supplier hotel to the pending queue.

---

⚙️ 13. Asynchronous Processing

Large numbers of supplier hotels should not be processed through a single synchronous API request.

The project uses:

- Celery
- Redis
- Async SQLAlchemy

The queue processing workflow is:

Pending Queue
     ↓
Celery Task
     ↓
QueueProcessingService
     ↓
MatchingService
     ↓
AI Validation (if required)
     ↓
Final Decision
     ↓
Database Update

Processing is performed in batches.

This allows large datasets to be processed without requiring the API request to remain open for the entire operation.

---

🐳 14. Docker Architecture

The project includes Docker configuration for the backend environment.

The Docker Compose setup contains:

┌─────────────────────────────┐
│          API                │
│        FastAPI              │
└──────────────┬──────────────┘
               │
       ┌───────┴────────┐
       │                │
       ▼                ▼
┌──────────────┐  ┌──────────────┐
│ PostgreSQL   │  │    Redis     │
│ PostGIS      │  │              │
│ pgvector     │  │    Celery    │
└──────────────┘  └──────┬───────┘
                         │
                         ▼
                  ┌──────────────┐
                  │ Celery       │
                  │ Worker       │
                  └──────────────┘

Database container

The custom database image combines:

- PostgreSQL 16
- PostGIS
- pgvector

The database initialization script is located at:

scripts/init.sql

---

🗄️ 15. Database Schema

The main tables are:

"supplier_hotels"

Stores supplier hotel records.

"master_hotels"

Stores canonical master hotel entities.

"hotel_mappings"

Stores the final relationship between supplier hotels and master hotels.

"hotel_mapping_queue"

Controls the processing state of supplier hotels.

"hotel_embeddings"

Stores vector embeddings for master hotels and supported embedding records.

"manual_review_candidates"

Stores hotels requiring human review.

---

🚀 16. API Endpoints

The mapping API provides endpoints for starting mapping operations, generating embeddings, monitoring statistics, searching master hotels and handling manual reviews.

Generate Master Embeddings

POST /api/v1/embeddings/generate-masters

Starts master-hotel embedding generation through Celery.

---

Run Mapping

POST /api/v1/mapping/run

Starts queue processing.

Example parameters:

limit=1000
apply_decision=true

---

Mapping Statistics

GET /api/v1/mapping/statistics

Returns mapping statistics.

---

Supplier Statistics

GET /api/v1/mapping/supplier-statistics

Returns mapping statistics grouped by supplier.

---

Manual Review — Approve

POST /api/v1/manual-review/{supplier_hotel_id}/approve

Approves the suggested master mapping.

---

Manual Review — Create Master

POST /api/v1/manual-review/{supplier_hotel_id}/create-master

Creates a new master hotel from the supplier record.

---

Manual Review — Reject

POST /api/v1/manual-review/{supplier_hotel_id}/reject

Rejects the current review candidate and returns the record to the pending state.

---

Search Master Hotels

GET /api/v1/master-hotels/search?q=<query>

Searches master hotels.

---

Get Master Hotel

GET /api/v1/master-hotels/{master_hotel_id}

Returns information about a specific master hotel.

---

Get Master Hotel Mappings

GET /api/v1/master-hotels/{master_hotel_id}/mappings

Returns supplier hotels mapped to a master hotel.

---

📁 Project Structure

backend/
│
├── app/
│   │
│   ├── api/
│   │   ├── hotel_routes.py
│   │   └── mapping.py
│   │
│   ├── database/
│   │   └── connection.py
│   │
│   ├── jobs/
│   │   ├── celery_app.py
│   │   └── mapping_worker.py
│   │
│   ├── matching/
│   │   ├── ai_integration_service.py
│   │   ├── ai_similarity_service.py
│   │   ├── embedding_service.py
│   │   ├── hotel_text_builder.py
│   │   ├── master_embedding_service.py
│   │   ├── matcher.py
│   │   └── vector_similarity_service.py
│   │
│   ├── models/
│   │   ├── hotel.py
│   │   └── schemas.py
│   │
│   ├── normalization/
│   │   └── normalizer.py
│   │
│   ├── repositories/
│   │   └── hotel_repository.py
│   │
│   ├── services/
│   │   ├── embedding_population_service.py
│   │   ├── hotel_mapping_service.py
│   │   ├── import_service.py
│   │   ├── manual_review_service.py
│   │   ├── mapping_status_service.py
│   │   ├── master_hotel_service.py
│   │   ├── matching_service.py
│   │   ├── queue_processing_service.py
│   │   └── suggested_matches_service.py
│   │
│   ├── utils/
│   │
│   └── main.py
│
├── scripts/
│   ├── init.sql
│   └── run_full_mapping.py
│
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── Dockerfile.db
├── docker-compose.yml
├── requirements.txt
└── config.py

---

🔧 Technology Stack

Backend

- Python 3.11
- FastAPI
- Uvicorn
- SQLAlchemy
- AsyncIO

Database

- PostgreSQL 16
- PostGIS
- pgvector
- PostgreSQL Trigram ("pg_trgm")

AI / Matching

- Sentence Transformers
- Vector Embeddings
- Cosine Similarity
- RapidFuzz
- Rule-based similarity scoring

Background Processing

- Celery
- Redis

Infrastructure

- Docker
- Docker Compose

Data Processing

- Pandas
- NumPy
- OpenPyXL

---

⚙️ Setup

Prerequisites

Make sure the following are installed:

- Python 3.11
- Docker Desktop
- Docker Compose
- Git

---

1. Clone the repository

git clone <repository-url>
cd HB-Tech---Hotel-Mapping/backend

---

2. Create a virtual environment

Windows:

python -m venv .venv
.venv\Scripts\activate

Linux/macOS:

python3.11 -m venv .venv
source .venv/bin/activate

---

3. Install dependencies

pip install -r requirements.txt

---

4. Configure environment variables

Copy:

.env.example

to:

.env

Then configure the database and Redis connection values for your environment.

Example local configuration:

DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5436/hotel_mapping
SYNC_DATABASE_URL=postgresql+psycopg2://postgres:postgres@localhost:5436/hotel_mapping

REDIS_URL=redis://localhost:6380/0
CELERY_BROKER_URL=redis://localhost:6380/0
CELERY_RESULT_BACKEND=redis://localhost:6380/1

«Do not commit ".env" files or passwords to GitHub.»

---

🐳 Running with Docker

The Docker Compose configuration starts:

- PostgreSQL/PostGIS/pgvector
- Redis
- FastAPI API
- Celery worker

Run:

docker compose up -d --build

Check running containers:

docker ps

To stop the environment:

docker compose down

---

🗃️ Database Initialization

The database initialization script is:

scripts/init.sql

It creates the required PostgreSQL extensions:

postgis
pg_trgm
vector

and initializes the project tables and indexes.

The database container uses this script during initial database creation.

«PostgreSQL initialization scripts normally run when the database volume is created for the first time. If you change "init.sql" after the volume already exists, you may need to recreate the database volume in a development environment.»

---

▶️ Running the API

When running the application locally:

uvicorn app.main:app --reload

The API will be available at:

http://localhost:8000

FastAPI's interactive documentation can be accessed at:

http://localhost:8000/docs

---

👷 Running the Celery Worker

The Celery worker processes background mapping and embedding tasks.

Linux/macOS:

celery -A app.jobs.celery_app worker --loglevel=info

On Windows development environments, Celery can be run using the solo pool:

celery -A app.jobs.celery_app worker --loglevel=info --pool=solo

---

🔄 Mapping Workflow

A typical mapping run looks like:

Step 1 — Import supplier data

Supplier hotel records are loaded into:

supplier_hotels

Step 2 — Populate the mapping queue

Records waiting for matching are added to:

hotel_mapping_queue

with:

status = Pending

Step 3 — Generate master embeddings

Existing master hotels can be embedded using:

MasterEmbeddingService

Step 4 — Start mapping

The mapping endpoint starts a Celery task.

Step 5 — Candidate generation

The matching service retrieves geographically relevant master hotels.

Step 6 — Rule scoring

Candidates are scored based on:

- Geographic similarity
- Name similarity
- Address similarity
- Star rating
- Chain information

Step 7 — AI validation

Borderline candidates are passed through:

AIIntegrationService
        ↓
AISimilarityService
        ↓
EmbeddingService
        ↓
VectorSimilarityService

Step 8 — Final decision

The system chooses:

AUTO_MATCH
MANUAL_REVIEW
CREATE_NEW_MASTER

Step 9 — Database update

The mapping and queue status are updated accordingly.

---

📊 Mapping States

The queue uses states such as:

Pending
   ↓
Processing
   ↓
Completed

or:

Processing
   ↓
ManualReview

or:

Processing
   ↓
Failed

Manual review can then result in:

Approve
   ↓
Completed

or:

Create New Master
   ↓
Completed

or:

Reject
   ↓
Pending

---

🔎 Matching Strategy

The project intentionally uses a hybrid matching architecture rather than depending exclusively on either rules or AI.

Rule-based matching

Advantages:

- Fast
- Explainable
- Uses structured hotel attributes
- Efficient for candidate filtering

AI similarity

Advantages:

- Captures semantic similarity
- Helps with different hotel naming conventions
- Useful for borderline cases
- Provides an additional validation signal

Combined approach

Structured Matching
       +
Semantic Matching
       +
Manual Verification
       ↓
More controlled entity resolution

---

📈 Evaluation and Validation

The mapping results can be compared against a reference mapping dataset.

During evaluation, the system was analyzed for:

- Exact cluster matches
- Split clusters
- Over-merged clusters
- Missing supplier IDs
- Duplicate supplier IDs
- Additional master hotels

The comparison showed that the current engine can produce discrepancies against the reference mapping, particularly through:

- Cluster splitting
- Over-merging
- Missing supplier records
- Duplicate supplier mappings
- Candidate-generation limitations

These findings are being used to refine the matching strategy rather than treating the current mapping output as final ground truth.

---

🚧 Current Limitations / Areas for Improvement

The current implementation is a working matching pipeline, but several areas can be improved further.

Candidate generation

The geographic candidate filter currently uses a fixed radius. This can cause legitimate candidates outside the radius to be excluded.

Possible improvements:

- Adaptive search radius
- Multi-stage candidate expansion
- Better handling of missing coordinates
- Additional candidate signals

Rule scoring

The scoring weights and thresholds can be tuned using evaluation results.

Potential improvements:

- Optimize individual feature weights
- Improve address similarity
- Improve name normalization
- Incorporate chain information more consistently
- Tune confidence thresholds

AI validation

The current AI layer focuses on borderline rule-based candidates.

Potential improvements:

- Better candidate selection
- More robust embedding text construction
- Multiple embedding strategies
- Improved confidence calibration
- Evaluation against labeled matches

Data quality

Mapping accuracy depends heavily on supplier data quality.

Potential improvements:

- Better coordinate validation
- More comprehensive normalization
- Duplicate detection
- Supplier-specific cleaning rules

Evaluation

A larger labeled evaluation dataset can be used to measure:

- Precision
- Recall
- F1 score
- False matches
- False new-master creation
- Over-merge rate
- Split rate

---

🔐 Security Notes

Do not commit:

.env
database passwords
API keys
large supplier datasets
generated mapping files

The repository includes ".gitignore" rules for environment files, virtual environments, datasets and generated logs.

Use:

.env.example

as the template for local configuration.

---

🧪 Development Notes

The project is designed to separate responsibilities between services.

For example:

MatchingService

handles candidate generation and rule-based scoring.

AIIntegrationService

handles the decision to invoke AI validation and combines AI results with rule results.

AISimilarityService

handles embedding generation and AI similarity retrieval.

VectorSimilarityService

handles pgvector database searches.

QueueProcessingService

coordinates the complete mapping workflow.

ManualReviewService

handles human review decisions.

MasterEmbeddingService

handles master-hotel embedding generation.

This separation makes it easier to modify individual parts of the pipeline without rewriting the entire system.

---

🛠️ Future Improvements

Potential future development includes:

- [ ] Improve candidate generation strategy
- [ ] Tune rule-based scoring weights
- [ ] Improve address and hotel-name normalization
- [ ] Add more supplier-specific normalization
- [ ] Improve AI candidate ranking
- [ ] Add automated evaluation metrics
- [ ] Add comprehensive unit and integration tests
- [ ] Add monitoring for Celery jobs
- [ ] Add retry and failure analytics
- [ ] Improve manual-review UI
- [ ] Add mapping confidence dashboards
- [ ] Benchmark embedding models
- [ ] Optimize vector indexes for larger datasets

---

👥 Project Context

This project was developed as a backend/AI engineering project focused on hotel entity resolution and supplier-to-master hotel mapping.

The system combines traditional structured matching techniques with modern semantic vector similarity to create a scalable mapping workflow capable of handling uncertain matches through human review.

---

📄 License

Add the appropriate project/company license here if one has been provided.

If the repository is private or company-owned, avoid adding a public open-source license without authorization.
