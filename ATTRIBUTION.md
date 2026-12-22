# Attribution and License Notices

## Dataset

- **UCI Machine Learning Repository — Online Retail** (541,909 raw rows).
  License: **CC BY 4.0**.
  https://archive.ics.uci.edu/dataset/352/online+retail
  Cited in W1-B and in all outputs that use the data.

## Code dependencies (Week 1 audit — see W1-C §5)

| Dependency | License | Status |
|---|---|---|
| FastAPI | MIT | Permissive (OK) |
| Celery | BSD-3-Clause | Permissive (OK) |
| PostgreSQL | PostgreSQL License | Permissive (OK) |
| scikit-learn | BSD-3-Clause | Permissive (OK) |
| hdbscan | BSD-3-Clause | Permissive (OK) |
| React | MIT | Permissive (OK) |
| Plotly.js | MIT | Permissive (OK) |
| Apache Arrow / Parquet | Apache-2.0 | Permissive (OK) |
| **Redis** | RSALv2 / SSPLv1 / AGPLv3 (version-dependent) | FLAGGED — local prototype only; swap to Valkey (BSD) if redistributed |
| **MinIO** | AGPL-3.0 | FLAGGED — local prototype only; filesystem/S3 adapter fallback planned |

## License policy

All distributed code dependencies should be OSI-approved permissive licenses
(MIT, Apache-2.0, BSD). The two flagged components — **Redis** and **MinIO** —
are accepted **for the local, non-redistributed academic prototype** only:

- Redis is used solely as an internal queue/cache and is not modified or
  redistributed as a standalone service.
- MinIO is used locally; no network redistribution of MinIO itself occurs.

If the project scope changes to hosted deployment or public redistribution, the
team will either replace these components (Valkey for Redis; filesystem/S3
adapter for MinIO) or document AGPL/SSPL compliance. This decision is tracked
in the risk register as **R-LIC-01**.

## Third-party code and model notices

Any reused code snippets, pretrained models, or datasets must be listed here
with their source and license before Phase 4. Update this file in the same PR
that introduces the dependency.
