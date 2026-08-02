# Development Guide

## Repository map

```text
src/pipeline/p1_segment/   model, inference, data, training, evaluation
src/pipeline/p2_graph/     skeleton/MultiGraph, simplification, healing, IO
src/pipeline/p3_analysis/  criticality, resilience, APLS, scenarios
src/pipeline/run_pipeline.py
src/app/                   FastAPI, domain service, Modal client, job queue
web/                       Next.js/React/MapLibre app and browser tests
data/sample/               committed demo contracts and evidence
deploy/                    Oracle/Modal/Caddy/systemd configuration
docs/                      product, architecture, evidence, research, coordination
tests/                     CPU/unit/contract/application tests
```

## Choose the smallest environment

- `deploy/requirements-app.txt`: sample app and hosted CPU analysis; no Torch/training stack.
- `requirements-core.txt`: shared CPU geospatial/graph/image runtime.
- `requirements-train.txt`: training/evaluation additions; install Torch first.
- `requirements-dev.txt`: tests/notebooks, added to a runtime role.
- `requirements.txt`: aggregate full-repository environment.

Complete instructions: [`SETUP.md`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/SETUP.md).

## Verification

Python:

```bash
python -m pytest tests/ -q
```

Web:

```bash
cd web
npm ci
npm run typecheck
npm run lint
npm test
npm run build
npm run budget
npm run test:e2e
```

Use focused tests while editing, then the full relevant gates before a PR. Never invent experiment or deployment results.

## Ownership

| Owner | Default area |
|---|---|
| Akshat | P1, data tooling, notebooks, integration, shared config/coordination |
| Shaivi | P2 graph construction and P3 analysis |
| Saanvi | FastAPI/web product, design, accessibility |

Current status and any cross-lane coordinator authorization live in [`docs/Tracker.md`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/docs/Tracker.md).

## Git workflow

1. Read Tracker §§0–2, §4, and the active task row.
2. Fetch the remote and inspect open PR reviews/comments.
3. Branch from current `dev`, never `main`.
4. Name the branch `<owner>/<task-id>-<slug>`.
5. Preserve artifact contracts or explicitly coordinate, document, and test a contract change.
6. Update the Tracker with concise evidence.
7. Open a PR into `dev` and stop; do not merge on creation.

`main` is never an agent PR target. Akshat is the approver.

## Where information belongs

- Current ownership/status: `docs/Tracker.md`
- Metrics, protocols, verdicts: `docs/Evaluation.md`
- Techniques, literature, hypotheses, negative results: `docs/Research.md`
- Operational details: `deploy/README.md` and `SETUP.md`
- Stable handoff fields: `docs/Schema.md` and Tracker §4

## Non-negotiable technical rules

- Pretrained fine-tuning only; PyTorch only.
- Resilience uses baseline-normalized global efficiency with the baseline node universe preserved.
- P2/P3 and the application host stay CPU-capable.
- No database/login product without a separately documented need.
- No secrets, restricted raw data, or checkpoints in Git.
- Keep changes simple, surgical, and evidence-backed.

## Licensing

The repository currently has no top-level code license, so do not assume permission to reuse or redistribute project code. Datasets, basemaps, and upstream models have separate terms; read [`docs/Research.md`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/docs/Research.md).
