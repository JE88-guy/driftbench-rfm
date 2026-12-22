# Task Allocation — DriftBench RFM

Two-person team. Ownership is **file-level** so there are no merge conflicts
on the same module. Cross-review is mandatory for every phase gate.

## Ownership matrix

| Area | Files / Artifacts | Owner | Reviewer |
|---|---|---|---|
| **Data Science Lead** | | | |
| Contracts (shared models) | `core/contracts.py` | SE Lead (author) | DS Lead |
| Ingestion & quarantine | `core/ingest.py` | **DS Lead** | SE Lead |
| Feature engineering & cohorts | `core/features.py` | **DS Lead** | SE Lead |
| Preprocessing policy matrix | `core/preprocess.py` | **DS Lead** | SE Lead |
| Clustering runners | `core/models.py` | **DS Lead** | SE Lead |
| Drift & stability engine | `core/drift_sim.py` | **DS Lead** | SE Lead |
| Triage & stability badges | `core/triage.py` | **DS Lead** | SE Lead |
| Ablation / stability tables | `docs/eval/*` | **DS Lead** | SE Lead |
| Metric & bias interpretation | W1-B, W6 bias analysis | **DS Lead** | SE Lead |
| **Software Engineering Lead** | | | |
| Stack & orchestration | `compose.yaml`, `.env.example` | **SE Lead** | DS Lead |
| Metadata DB | `migrations/*`, PostgreSQL schema | **SE Lead** | DS Lead |
| Artifact store | MinIO bucket wiring | **SE Lead** | DS Lead |
| Queue & worker | Redis + Celery config, `worker/` | **SE Lead** | DS Lead |
| API | `api/` routes, OpenAPI, auth/workspace | **SE Lead** | DS Lead |
| Run registry | `core/registry.py` | **SE Lead** | DS Lead |
| Frontend SPA | `frontend/src/**` | **SE Lead** | DS Lead |
| CI & tests | `tests/`, CI workflow | **SE Lead** | DS Lead |
| **Shared (both)** | | | |
| W1-A concept proposal | Google Doc + PDF | Both | — |
| W1-D control artifacts | `docs/*` | Both | — |
| W1-E weekly report | PDF | Both | — |
| Architecture sketch | `docs/architecture.md` | SE Lead | DS Lead |
| Risk register | `docs/risks.csv` | Both | — |
| Phase 6 rehearsal & defense | Demo + final tag | Both (each defends own modules) | — |

## Interface contracts (how the two tracks stay decoupled)

- **`core/contracts.py` is the single source of truth.** DS Lead codes against
  the Pydantic models; SE Lead owns the file and must not change a field
  without a PR that DS Lead approves.
- **API ↔ core:** the API never imports `models.py` directly — it dispatches
  `core` pipeline functions via the worker and reads results from
  `registry.py` outputs.
- **Frontend ↔ API:** the SPA consumes only the OpenAPI schema served at
  `/openapi.json`. No ad-hoc JSON.
- **Phase gates:** a phase is "done" only when the other member has reviewed
  the diff and the verification gate in `docs/schedule.md` passes.

## Weekly cadence

| Day | Activity |
|---|---|
| Mon | 15-min sync: backlog pull, blockers |
| Wed | Mid-week check: contract changes (PR review) |
| Fri | Demo of the week's increment + W1-E report draft |
| Sun | Weekly report PDF submitted; repo tag `w{n}` |
