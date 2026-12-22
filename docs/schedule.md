# Preliminary Schedule — DriftBench RFM

Six-week plan matching the *Prelim Full System Blueprint*. Each phase has a
**verification gate**: the phase is not complete until the gate passes and
the other member has reviewed the diff.

| Phase | Window | Key deliverables | Verification gate | Owner focus |
|---|---|---|---|---|
| **1 — Proposal & Repo Foundation** | Week 1 | W1-A concept, W1-B dataset feasibility & license log, W1-C reuse/tech matrix, GitHub repo + README + backlog + risk register, architecture sketch | Instructor editor access on Google Docs; verified PDFs in iLearnU; Week 1 tag/commit | Both (SE: repo, W1-C, arch; DS: W1-B, data dictionary) |
| **2 — Core Pipeline & Quarantine** | Week 2 | `contracts.py`, `ingest.py`, `features.py`, Parquet snapshot writer, unit tests for cancellations / missing IDs / Dec 2010 rules | Deterministic SHA-256 manifest & quarantine counts identical across clean runs | DS: ingest/features; SE: contracts/tests/determinism gate |
| **3 — Platform Skeleton & Persistence** | Week 3 | `compose.yaml`, PostgreSQL schema/migrations, MinIO bucket wiring, Redis + worker queue, FastAPI `/datasets` & `/runs` endpoints | End-to-end async job lifecycle (queued -> completed) verified in integration tests | SE (lead); DS reviews contracts |
| **4 — Clustering & Drift Engine** | Week 4 | Baseline quantile RFM + K-Means/GMM/DBSCAN under Drop, Winsorize, Noise-Quarantine; bootstrap & cross-window ARI; `triage.py` | Complete run bundles with New/Exited separation and stability badges | DS (lead); SE: registry/artifacts |
| **5 — SPA Workbench & Diff UX** | Week 5 | 5-tab React/TS UI, run-comparison view, transition heatmap, CSV/JSON export, error/retry states | Full browser demo without notebooks; cross-review & bug fixes | SE (lead); DS: eval data for UI |
| **6 — Evaluation & Prelim Pack** | Week 6 | Ablation/stability tables, runtime/memory benchmarks, bias & limitation analysis, rehearsal, final PDF/repo tag | Both members independently demo/defend modules with verified results | Both |

## Milestones

| Milestone | Date | Criteria |
|---|---|---|
| M1 — W1 package submitted | End W1 | W1-A...W1-E uploaded; repo tagged `w1` |
| M2 — Reproducible core pipeline | End W2 | SHA-256 manifest equality test green |
| M3 — Platform skeleton live | End W3 | `docker compose up` healthy; job lifecycle test green |
| M4 — Drift engine complete | End W4 | Run bundle with transition matrix + ARI distribution |
| M5 — Workbench demo | End W5 | 5-tab browser demo, no notebook dependency |
| M6 — Prelim defense ready | End W6 | Rehearsed; ablation + bias tables; final tag `w6` |

## Planned sprint cadence

| Week | Mon | Wed | Fri | Sun |
|---|---|---|---|---|
| All | Backlog pull + sync | Contract-change PR review | Increment demo + report draft | Weekly report PDF + repo tag `w{n}` |

## Critical path

`DB-11 contracts` -> `DB-12 ingest` -> `DB-14 features` -> `DB-24 preprocess`
-> `DB-25 models` -> `DB-26 drift_sim` -> `DB-29 run bundle` -> `DB-35 ablation`
-> `DB-38 rehearsal`

**Slack:** Phase 3 (platform) has ~1 day slack. Phase 4 (drift engine) has
**no slack** — it is the longest and most technically uncertain phase. If
Week 4 slips, the mitigation is to ship the UI against **contract mocks**
(see R-SCH-01) rather than to cut the drift protocol.

Extended Schedule:
# Full-Term Schedule — DriftBench RFM

Eighteen-week plan spanning Prelim (W1–W6), Midterm (W7–W12), and Finals
(W13–W18) for the instructor-guided, non-panel build. Each phase has a
**verification gate**: the phase is not complete until the gate passes and
the other member has reviewed the diff.

| Term | Phase | Window | Key deliverables | Verification gate | Owner focus |
|---|---|---|---|---|---|
| **Prelim** | **1 — Proposal & Repo Foundation** | W1 | W1-A concept, W1-B dataset feasibility & license log, W1-C reuse/tech matrix, GitHub repo + README + backlog + risk register, architecture sketch | Instructor editor access on Google Docs; verified PDFs in iLearnU; `w1` tag/commit | Both (SE: repo, W1-C, arch; DS: W1-B, data dictionary) |
| **Prelim** | **2 — Core Pipeline & Quarantine** | W2–W3 | `contracts.py`, `ingest.py`, `features.py`, Parquet snapshot writer, unit tests for cancellations / missing IDs / Dec 2010 rules | Deterministic SHA-256 manifest & quarantine counts identical across clean runs | DS: ingest/features; SE: contracts/tests/determinism gate |
| **Prelim** | **3 — Baseline Clustering & Local Tracking** | W4–W5 | Quantile RFM baseline + `scikit-learn` K-Means, local MLflow file-store tracking, CLI entry point, first end-to-end snapshot run | Clean CLI run logs params, metrics, and snapshot artifacts in MLflow; `w5` tag | Both (DS: baseline RFM/K-Means; SE: CLI & MLflow wiring) |
| **Prelim** | **4 — Prelim Checkpoint & Review** | W6 | Prelim progress report, verified reproducible baseline run, updated risk register & backlog, instructor check-in | Both members independently run and walk through the baseline pipeline; `w6` tag | Both |
| **Midterm** | **5 — Multi-Algorithm & Preprocessing Ablation** | W7–W8 | AgglomerativeClustering, DBSCAN / GaussianMixture adapters under Drop, Winsorize, Noise-Quarantine; internal validity suite | Identical input matrices & seeds across all model comparisons; diff reviewed | DS (lead); SE: adapter interfaces & config manifests |
| **Midterm** | **6 — Drift Engine & Lifecycle Mapping** | W9–W10 | Frouros (primary) + NannyML (secondary) drift checks, bootstrap & cross-window ARI, `triage.py`, lifecycle mapping | Complete run bundles with New/Exited separation and stability badges | DS (lead); SE: registry/artifacts |
| **Midterm** | **7 — Platform Skeleton & Persistence** | W11 | `compose.yaml`, PostgreSQL schema/migrations, MinIO bucket wiring, Redis + worker queue, FastAPI `/datasets` & `/runs` endpoints | End-to-end async job lifecycle (queued -> completed) verified in integration tests | SE (lead); DS reviews contracts |
| **Midterm** | **8 — Midterm Checkpoint & Demo** | W12 | Midterm integration demo (drift engine + backend/API), ablation draft tables, instructor feedback log | Integration test green; instructor review notes captured in backlog; `w12` tag | Both |
| **Finals** | **9 — SPA Workbench & Diff UX** | W13–W14 | 5-tab React/TS UI, run-comparison view, transition heatmap, CSV/JSON export, error/retry states | Full browser demo without notebooks; cross-review & bug fixes | SE (lead); DS: eval data for UI |
| **Finals** | **10 — Evaluation & Benchmarking** | W15 | Final ablation/stability tables, runtime/memory benchmarks, bias & limitation analysis, rehearsal notes | All evaluation tables trace directly to MLflow run IDs; zero fabricated numbers | Both (DS: metrics/analysis; SE: perf benchmarks) |
| **Finals** | **11 — Hardening, Docs & Attribution** | W16–W17 | End-to-end regression tests, `README.md`, `ATTRIBUTION.md` (OSI license audit), final technical report draft | Fresh-clone reproducibility test passes on both members' machines | Both |
| **Finals** | **12 — Final Submission & Walkthrough** | W18 | Rehearsed instructor walkthrough (no external panel), final PDFs in iLearnU, repo tag `w18` | Both members independently demo/defend modules with verified results | Both |

## Milestones

| Milestone | Date | Criteria |
|---|---|---|
| M1 — W1 package submitted | End W1 | W1-A...W1-E uploaded; repo tagged `w1` |
| M2 — Reproducible core pipeline | End W3 | SHA-256 manifest equality test green |
| M3 — Prelim baseline checkpoint | End W6 | CLI K-Means + local MLflow baseline verified; tag `w6` |
| M4 — Drift engine complete | End W10 | Run bundle with transition matrix + ARI distribution |
| M5 — Midterm platform live | End W12 | `docker compose up` healthy; job lifecycle test green; tag `w12` |
| M6 — Workbench demo | End W14 | 5-tab browser demo, no notebook dependency |
| M7 — Final defense ready | End W18 | Rehearsed; ablation + bias + perf tables; final tag `w18` |

## Planned sprint cadence

| Week | Mon | Wed | Fri | Sun |
|---|---|---|---|---|
| All | Backlog pull + sync | Contract-change PR review | Increment demo + report draft | Weekly report PDF + repo tag `w{n}` |

## Critical path

`DB-11 contracts` -> `DB-12 ingest` -> `DB-14 features` -> `DB-24 preprocess`
-> `DB-25 models` -> `DB-26 drift_sim` -> `DB-29 run bundle` -> `DB-35 ablation`
-> `DB-38 walkthrough`

**Slack:** Phase 7 (platform) has ~1 day slack. Phase 6 (drift engine) has
**no slack** — it is the longest and most technically uncertain phase. If
W9–W10 slips, the mitigation is to ship the UI against **contract mocks**
(see R-SCH-01) rather than to cut the drift protocol.
