# DriftBench RFM

**A Reproducible Workbench for Unsupervised Customer Segmentation and
Temporal Drift Analysis in Non-Store Online Retail Transactions**

DriftBench RFM is a multi-tier, containerized software platform that
benchmarks RFM-based customer segmentation on the UCI Online Retail dataset
and quantifies how stable those segments are under temporal drift,
resampling, and preprocessing-policy variation. Every run is deterministic,
hashed, and auditable.

| | |
|---|---|
| **Dataset** | UCI Online Retail.xlsx — 541,909 raw rows → 397,884 valid RFM rows across 4,338 customers |
| **Institution** | Laguna University — [Course Code] |
| **Status** | Week 1 — Proposal & Repo Foundation |
| **Tag** | `w1-d` |

---

## Table of Contents

- [Team](#team)
- [Repository Structure](#repository-structure)
- [Architecture](#architecture)
- [Compute Pipeline](#compute-pipeline)
- [Setup](#setup)
- [Project Documents](#project-documents)
- [Week 1 Deliverables](#week-1-deliverables)
- [Roadmap](#roadmap)
- [Dataset Attribution](#dataset-attribution)
- [License](#license)

---

## Team

| Role | Member | Owns |
|---|---|---|
| **Data Science Lead** | Marasigan, Jesus Emanuel  | `core/ingest.py`, `core/features.py`, `core/preprocess.py`, `core/models.py`, `core/drift_sim.py`, `core/triage.py`, ablation & bias analysis |
| **Software Engineering Lead** | Toque, Adrian M. | `compose.yaml`, PostgreSQL/MinIO/Redis, `api/`, `worker/`, `core/contracts.py`, `core/registry.py`, `frontend/`, CI & tests |

Cross-review is mandatory for every phase gate. See
[`docs/task-allocation.md`](docs/task-allocation.md) for the full ownership
matrix and interface contracts.

---

## Repository Structure

```
driftbench-rfm/
├── compose.yaml          # Local multi-service stack (API, worker, DB, Redis, MinIO, UI)
├── README.md
├── ATTRIBUTION.md        # Dataset + dependency license notices
├── frontend/             # React/TypeScript SPA (Vite + Tailwind + Plotly.js)
│   └── src/pages/        # Data Gate, Sensitivity Arena, Drift Simulator,
│                         # Transition Matrix, Action Triage & Run Pack
├── api/                  # FastAPI service (OpenAPI schemas, auth/workspace, job dispatch)
├── worker/               # Celery worker running deterministic Python pipelines
├── core/                 # Shared Python package (reusable by worker & CLI)
│   ├── contracts.py      # Pydantic models: configs, manifests, metrics, transitions
│   ├── ingest.py         # SHA-256 hashing, quarantine ledger, Dec 2010 boundary policy
│   ├── features.py       # Window slicing (2011 H1/H2/quarterly) + RFM + New/Returning/Exited
│   ├── preprocess.py     # Baseline quantile RFM, Drop, Winsorize, DBSCAN noise isolation
│   ├── models.py         # K-Means, GMM, Agglomerative, DBSCAN/HDBSCAN runners
│   ├── drift_sim.py      # Bootstrap ARI, cross-window ARI, centroid shift, matrices
│   ├── triage.py         # Action mapping + stability-confidence badges
│   └── registry.py       # Persists run metadata to DB + artifacts to object storage
├── migrations/           # SQL schema / migrations for relational metadata
├── tests/                # Unit, contract, and determinism tests (pytest)
└── docs/
    ├── requirements.md   # Functional & non-functional requirements
    ├── architecture.md   # Layer specs, data flow, pipeline diagram
    ├── task-allocation.md
    ├── backlog.csv
    ├── schedule.md
    ├── risks.csv
    └── pdf/              # Exported PDFs for submission (W1-A..W1-E)
```

> **Week 1 status:** the folders `api/`, `worker/`, `frontend/`, `migrations/`,
> and `tests/` are empty scaffolding. They are populated in Phases 2–5 per
> [`docs/schedule.md`](docs/schedule.md).

---

## Architecture

Five layers: **Frontend SPA → FastAPI orchestration → Celery worker compute
→ PostgreSQL metadata → MinIO artifact store**, with **Redis** backing the
queue and hot-read cache.

![Architecture](docs/architecture.png)

| Service | Tech | Role | Port (planned) |
|---|---|---|---|
| `ui` | Node 20 + Vite (React/TS, Tailwind, Plotly.js) | 5-tab SPA | 5173 |
| `api` | Python 3.11 + FastAPI + Uvicorn | Typed endpoints, job dispatch, CORS | 8000 |
| `worker` | Python 3.11 + Celery | Runs `core` pipeline deterministically | — |
| `db` | PostgreSQL 16 | Relational metadata + audit log | 5432 |
| `redis` | Redis | Broker + hot-read cache | 6379 |
| `minio` | MinIO | Immutable artifact store | 9000 / 9001 |

### API surface (planned, Phase 3)

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/datasets` | Register + SHA-256 hash a dataset |
| `POST` | `/runs` | Submit a benchmark run (validated config) |
| `GET` | `/runs/{id}` | Run status + summary metrics |
| `GET` | `/runs/{id}/transitions` | Transition matrix + cohort counts |
| `GET` | `/runs/{id}/artifacts` | Manifest, Parquet links, chart specs |

### Frontend — 5-tab workflow

| Tab | Purpose |
|---|---|
| **Data Health & Gate** | Quarantine counts, missing-ID ledger, Dec 2010 boundary, cohort accounting |
| **Sensitivity Arena** | Side-by-side cohort diffs across preprocessing policies and models |
| **Drift Simulator** | Bootstrap ARI distribution, cross-window ARI, centroid shift |
| **Transition Matrix** | H1→H2 transition heatmap with New/Returning/Exited separation |
| **Action Triage & Run Pack** | Stability badges, action mapping, CSV/JSON/report downloads |

Full layer specifications and data flow: [`docs/architecture.md`](docs/architecture.md).

---

## Compute Pipeline

```
ingest.py → features.py → preprocess.py → models.py → drift_sim.py → triage.py → registry.py
```

Every stage uses **pinned seeds**, records **wall-clock + peak-memory
telemetry**, and writes a **stage-level hash** into
`runs/<run_id>/manifest.json`.

| Stage | What it does |
|---|---|
| `ingest.py` | SHA-256 hashing, quarantine ledger (C-prefixed cancellations, non-positive Quantity/UnitPrice, missing CustomerIDs), Dec 2010 warmup boundary policy |
| `features.py` | Window slicing (2011 H1/H2/quarterly), RFM features, New / Returning / Exited tags (1,871 overlapping H1↔H2 customers) |
| `preprocess.py` | Named preprocessing policies: baseline quantile RFM, Drop, Winsorize, DBSCAN noise isolation |
| `models.py` | K-Means, GMM, Agglomerative, DBSCAN/HDBSCAN — shared interface, pinned `random_state` |
| `drift_sim.py` | Bootstrap ARI (≥20 resamples), cross-window ARI, centroid shift, transition matrix |
| `triage.py` | Action mapping + stability-confidence badges |
| `registry.py` | Run metadata → PostgreSQL; immutable artifacts (Parquet, `manifest.json`, `transition_matrix.csv`, chart specs) → MinIO under `runs/<run_id>/` |

### Domain & fairness guardrails

- **Quarantine & boundary transparency:** C-prefixed cancellations, non-positive
  Quantity/UnitPrice, missing CustomerIDs (24.93% raw), Dec 2010 warmup — all
  tracked and surfaced in the Data Gate tab.
- **Cohort accounting:** New, Returning (1,871 overlapping H1↔H2 customers),
  and Exited counts are kept separate so H1→H2 migration rates are never inflated.
- **Bias & licensing disclosures:** UK concentration (~91.4% of raw rows),
  wholesale/reseller skew, Q4 seasonality spikes, CC BY 4.0 attribution, and
  dependency license checks — documented in W1-B, W1-C, and `ATTRIBUTION.md`.

---

## Setup

> **Week 1 status:** the stack is not yet implemented. These commands are
> placeholders for Phase 3 (Week 3) and will be replaced with working
> instructions at that time.

**Planned prerequisites:** Docker + Docker Compose, Python 3.11+, Node 20+.

```bash
# Planned — Phase 3:
# git clone https://github.com/<your-username>/driftbench-rfm.git
# cd driftbench-rfm
# cp .env.example .env
# docker compose up --build
# open http://localhost:5173
```

**Planned verification (Phase 2 determinism gate):**

```bash
# Two clean runs must produce byte-identical manifest hashes
# pytest tests/test_determinism.py
```

---

## Project Documents

| Document | Purpose |
|---|---|
| [`docs/requirements.md`](docs/requirements.md) | 14 functional + 10 non-functional requirements |
| [`docs/architecture.md`](docs/architecture.md) | Layer specs, Mermaid diagrams, data flow, API surface |
| [`docs/task-allocation.md`](docs/task-allocation.md) | Ownership matrix, interface contracts, weekly cadence |
| [`docs/backlog.csv`](docs/backlog.csv) | Prioritized backlog (38 items, Phases 1–6) |
| [`docs/schedule.md`](docs/schedule.md) | 6-phase schedule, 6 milestones, critical path |
| [`docs/risks.csv`](docs/risks.csv) | Risk register (18 risks, incl. `R-LIC-01` license flag) |
| [`ATTRIBUTION.md`](ATTRIBUTION.md) | Dataset CC BY 4.0 notice + dependency license audit |
| [`docs/pdf/`](docs/pdf/) | Exported PDFs for iLearnU submission |

---

## Week 1 Deliverables

| ID | Artifact | Status |
|---|---|---|
| **W1-A** | Concept proposal (Google Docs editor link + PDF) | [ ] |
| **W1-B** | Dataset feasibility pack (PDF + permitted sample/link) | [ ] |
| **W1-C** | Reuse and technology assessment (PDF / proposal section) | [ ] |
| **W1-D** | Project control artifacts (this repo + PDFs/CSVs) | [x] |
| **W1-E** | Weekly report (completed editable template, PDF) | [ ] |

> Update the checkboxes as each deliverable is uploaded to iLearnU.

---

## Roadmap

Six phases over six weeks. Each phase has a **verification gate** — it is
not complete until the gate passes and the other member has reviewed the
diff. Full detail: [`docs/schedule.md`](docs/schedule.md).

| Phase | Window | Focus | Verification gate |
|---|---|---|---|
| **1 — Proposal & Repo Foundation** | Week 1 | W1-A…W1-E, repo, README, backlog, risk register, architecture sketch | Instructor editor access; verified PDFs in iLearnU; Week 1 tag `w1` |
| **2 — Core Pipeline & Quarantine** | Week 2 | `contracts.py`, `ingest.py`, `features.py`, Parquet snapshots, quarantine tests | Deterministic SHA-256 manifest equality across clean runs |
| **3 — Platform Skeleton & Persistence** | Week 3 | `compose.yaml`, PostgreSQL schema, MinIO wiring, Redis + worker, FastAPI `/datasets` & `/runs` | End-to-end async job lifecycle (queued → completed) verified in integration tests |
| **4 — Clustering & Drift Engine** | Week 4 | Preprocessing policies + K-Means/GMM/DBSCAN, bootstrap & cross-window ARI, `triage.py` | Complete run bundles with New/Exited separation and stability badges |
| **5 — SPA Workbench & Diff UX** | Week 5 | 5-tab React/TS UI, run comparison, transition heatmap, CSV/JSON export, error/retry states | Full browser demo without notebooks; cross-review & bug fixes |
| **6 — Evaluation & Prelim Pack** | Week 6 | Ablation/stability tables, runtime/memory benchmarks, bias & limitation analysis, rehearsal, final PDF/repo tag | Both members independently demo/defend modules with verified results |

### Milestones

| Milestone | Date | Criteria |
|---|---|---|
| M1 — W1 package submitted | End W1 | W1-A…W1-E uploaded; repo tagged `w1` |
| M2 — Reproducible core pipeline | End W2 | SHA-256 manifest equality test green |
| M3 — Platform skeleton live | End W3 | `docker compose up` healthy; job lifecycle test green |
| M4 — Drift engine complete | End W4 | Run bundle with transition matrix + ARI distribution |
| M5 — Workbench demo | End W5 | 5-tab browser demo, no notebook dependency |
| M6 — Prelim defense ready | End W6 | Rehearsed; ablation + bias tables; final tag `w6` |

### Critical path

`DB-11 contracts` → `DB-12 ingest` → `DB-14 features` → `DB-24 preprocess`
→ `DB-25 models` → `DB-26 drift_sim` → `DB-29 run bundle` → `DB-35 ablation`
→ `DB-38 rehearsal`

Phase 4 has **no slack** — it is the longest and most technically uncertain
phase. If Week 4 slips, the mitigation is to ship the UI against contract
mocks (see `R-SCH-01`) rather than to cut the drift protocol.

---

## Dataset Attribution

**UCI Machine Learning Repository — Online Retail** (541,909 raw rows).
License: **CC BY 4.0**.
https://archive.ics.uci.edu/dataset/352/online+retail

Cited in W1-B and in all outputs that use the data. Full notices, including
the dependency license audit and the flagged Redis/MinIO obligations, are
in [`ATTRIBUTION.md`](ATTRIBUTION.md).

---

## License

This project is an academic course deliverable. Code license
[TBD — Phase 6]. Third-party dependencies retain their own licenses; see
[`ATTRIBUTION.md`](ATTRIBUTION.md).

---

## Contact

| Role | Member | GitHub |
|---|---|---|
| Data Science Lead | Marasigan, Jesus Emanuel  | [@handle] |
| Software Engineering Lead | Toque, Adrian M. | [@handle] |

**Repository:** https://github.com/adriantoque/driftbench-rfm.git
