# Architecture Sketch (Preliminary — Week 1)

> **Status:** preliminary. Expected to change through Phases 2–5.
> Export the Mermaid diagrams below to `docs/architecture.png` and
> `docs/pipeline.png`, and embed `architecture.png` in the README.

## 6.1 System context

```mermaid
flowchart LR
    U[Analyst / Instructor] -->|Browser| SPA[React + TypeScript SPA<br/>5-tab workbench]
    SPA -->|REST / OpenAPI| API[FastAPI service]
    API -->|enqueue job| Q[(Redis<br/>queue + cache)]
    Q -->|task| W[Celery worker<br/>deterministic pipeline]
    W --> CORE[core/ shared package]
    API -->|read metadata| DB[(PostgreSQL<br/>datasets - runs - jobs - metrics - audit)]
    W -->|write metadata| DB
    W -->|write artifacts| OBJ[(MinIO / S3-compatible<br/>Parquet - manifest.json - transition_matrix.csv)]
    API -->|read artifacts| OBJ
    SPA -->|poll job state| API
```

## 6.2 Container / service view

| Service | Image / tech | Role | Port (planned) |
|---|---|---|---|
| `ui` | Node 20 + Vite (React/TS, Tailwind, Plotly.js) | 5-tab SPA | 5173 |
| `api` | Python 3.11 + FastAPI + Uvicorn | Typed endpoints, job dispatch, CORS | 8000 |
| `worker` | Python 3.11 + Celery | Runs `core` pipeline deterministically | — |
| `db` | PostgreSQL 16 | Relational metadata + audit log | 5432 |
| `redis` | Redis | Broker + hot-read cache | 6379 |
| `minio` | MinIO | Immutable artifact store | 9000 / 9001 |

## 6.3 Compute pipeline (worker)

```mermaid
flowchart TD
    A[ingest.py<br/>SHA-256 hash - quarantine ledger - Dec 2010 boundary] --> B[features.py<br/>H1/H2/quarterly windows - RFM - New/Returning/Exited]
    B --> C[preprocess.py<br/>Quantile RFM - Drop - Winsorize - DBSCAN noise isolation]
    C --> D[models.py<br/>K-Means - GMM - Agglomerative - DBSCAN/HDBSCAN]
    D --> E[drift_sim.py<br/>bootstrap ARI - cross-window ARI - centroid shift - transition matrix]
    E --> F[triage.py<br/>action mapping - stability badges]
    F --> G[registry.py<br/>manifest -> PostgreSQL - artifacts -> MinIO]
```

Every stage: **pinned seeds**, **wall-clock + peak-memory telemetry**, and a
**stage-level hash** recorded in `runs/<run_id>/manifest.json`.

## 6.4 Data flow — a single run

1. **Upload / register dataset** — `POST /datasets` -> API hashes the file
   (SHA-256), writes a `datasets` row, and stores the raw file reference.
2. **Submit run** — `POST /runs` with a config (window, preprocessing policy,
   model, bootstrap count) validated against `contracts.py`.
3. **Queue** — API enqueues a Celery task; `jobs` row created with state
   `queued`.
4. **Compute** — worker executes `ingest -> features -> preprocess -> models ->
   drift_sim -> triage`, updating `jobs` to `running` then `completed`/`failed`.
5. **Persist** — `registry.py` writes the manifest and metrics to PostgreSQL
   and immutable artifacts (Parquet snapshots, `transition_matrix.csv`,
   chart specs) to MinIO under `runs/<run_id>/`.
6. **Read** — `GET /runs/{id}`, `/transitions`, `/artifacts` serve the results;
   the SPA polls and renders the 5 tabs.

## 6.5 API surface (planned, Week 3)

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/datasets` | Register + hash a dataset |
| `POST` | `/runs` | Submit a benchmark run (validated config) |
| `GET` | `/runs/{id}` | Run status + summary metrics |
| `GET` | `/runs/{id}/transitions` | Transition matrix + cohort counts |
| `GET` | `/runs/{id}/artifacts` | Manifest, Parquet links, chart specs |

## 6.6 Frontend — 5-tab workflow

| Tab | Purpose |
|---|---|
| **Data Health & Gate** | Quarantine counts, missing-ID ledger, Dec 2010 boundary, cohort accounting |
| **Sensitivity Arena** | Side-by-side cohort diffs across preprocessing policies and models |
| **Drift Simulator** | Bootstrap ARI distribution, cross-window ARI, centroid shift |
| **Transition Matrix** | H1->H2 transition heatmap with New/Returning/Exited separation |
| **Action Triage & Run Pack** | Stability badges, action mapping, CSV/JSON/report downloads |

## 6.7 Domain & fairness guardrails (architecture-level)

- **Quarantine & boundary transparency:** C-prefixed cancellations, non-positive
  Quantity/UnitPrice, missing CustomerIDs (24.93% raw), Dec 2010 warmup — all
  tracked and surfaced.
- **Cohort accounting:** New, Returning (1,871 overlapping H1-H2 customers),
  Exited — kept separate so migration rates are never inflated.
- **Bias & licensing disclosures:** UK concentration (~91.4%), wholesale/reseller
  skew, Q4 seasonality spikes, CC BY 4.0 and dependency license checks (W1-B, W1-C).
