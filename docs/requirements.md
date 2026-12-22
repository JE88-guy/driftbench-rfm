# Requirements — DriftBench RFM (Preliminary)

> Week 1 sketch. Refined at each phase gate; changes require PR approval from
> the other member.

## 7.1 Functional requirements

| ID | Requirement | Phase |
|---|---|---|
| FR-01 | The system shall ingest the UCI Online Retail dataset and compute a SHA-256 hash of the uploaded file. | 2 |
| FR-02 | The system shall maintain a quarantine ledger for C-prefixed cancellations, non-positive Quantity/UnitPrice, and missing CustomerIDs, and expose the counts. | 2 |
| FR-03 | The system shall apply an explicit December 2010 warmup boundary policy and account for excluded rows. | 2 |
| FR-04 | The system shall slice data into 2011 H1, H2, and quarterly windows. | 2 |
| FR-05 | The system shall compute RFM features per customer per window and tag customers as New, Returning, or Exited. | 2 |
| FR-06 | The system shall support selectable preprocessing policies: baseline quantile RFM, Drop, Winsorize, and DBSCAN noise isolation. | 4 |
| FR-07 | The system shall run K-Means, GMM, Agglomerative, and DBSCAN/HDBSCAN clustering with pinned seeds. | 4 |
| FR-08 | The system shall compute bootstrap ARI (>=20 resamples), cross-window ARI, centroid shift, and a transition matrix. | 4 |
| FR-09 | The system shall assign stability-confidence badges and action mappings. | 4 |
| FR-10 | The system shall persist every run as an immutable bundle: `manifest.json`, Parquet snapshots, `transition_matrix.csv`, chart specs. | 4 |
| FR-11 | The system shall expose typed endpoints: `POST /datasets`, `POST /runs`, `GET /runs/{id}`, `/transitions`, `/artifacts`. | 3 |
| FR-12 | The system shall render a 5-tab workbench: Data Gate, Sensitivity Arena, Drift Simulator, Transition Matrix, Action Triage. | 5 |
| FR-13 | The system shall support side-by-side run/cohort comparison and export of results as CSV/JSON. | 5 |
| FR-14 | The system shall report per-stage wall-clock runtime and peak memory. | 4/6 |

## 7.2 Non-functional requirements

| ID | Requirement | Target |
|---|---|---|
| NFR-01 | **Reproducibility** — identical config + dataset produce byte-identical manifest hashes | Two clean runs, SHA-256 equality test in CI |
| NFR-02 | **Auditability** — every run records config, dataset hash, code version, seeds, and stage hashes | 100% of runs |
| NFR-03 | **Determinism** — all stochastic steps use pinned `random_state` | No unpinned RNG |
| NFR-04 | **Performance** — a single full run (all windows x one policy x one model, 20 bootstraps) completes within a documented budget | <= 15 min, <= 4 GB peak (to be measured in Phase 6) |
| NFR-05 | **Isolation** — all services run via `docker compose up` with healthchecks | Clean start on a fresh machine |
| NFR-06 | **No notebook dependency** — the workbench is usable entirely through the browser | Phase 5 gate |
| NFR-07 | **License compliance** — all distributed code dependencies are OSI-approved permissive; flagged components (Redis, MinIO) documented with mitigation | ATTRIBUTION.md + W1-C §5 |
| NFR-08 | **Data ethics** — missing-ID and cancellation handling documented; bias (UK ~91.4%, wholesale skew, Q4 seasonality) disclosed | W1-B + W6 bias analysis |
| NFR-09 | **Contract stability** — `contracts.py` is the single source of truth; changes require cross-member PR approval | 100% of schema changes |
| NFR-10 | **Test coverage** — unit tests for every quarantine rule; contract tests for every endpoint; a determinism test in CI | CI green on every PR |
