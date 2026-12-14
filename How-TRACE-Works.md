# How TRACE Works

TRACE has two entry paths—a committed/local batch path and a hosted upload path—but both converge on the same CPU graph and resilience logic.

```mermaid
flowchart LR
    I["Satellite imagery"] --> P1["P1 · road evidence"]
    P1 --> P2["P2 · MultiGraph extraction + healing"]
    P2 --> P3["P3 · criticality + resilience"]
    P3 --> API["FastAPI · authoritative data API"]
    API --> WEB["Next.js + React + MapLibre field atlas"]
    MODAL["Authenticated Modal GPU"] --> P1
    ATLAS["Committed city atlases"] --> API
```

## Responsibilities

| Layer | Technology | Owns |
|---|---|---|
| P1 | PyTorch | Tiled/Hann road segmentation, mask/probability output, provenance |
| P2 | scikit-image, sknw, NetworkX, GeoPandas/Shapely | Skeleton/MultiGraph construction, safe simplification, explicit corridor-supported healing, GraphML/GeoJSON |
| P3 | NetworkX | Betweenness, articulation points, bridges, APLS, failure scenarios, resilience curves |
| API | FastAPI/Uvicorn | Validation, the city-atlas registry, simulations, upload queue/status/results, static export |
| Web | Next.js 16, React 19, TypeScript, MapLibre | Accessible presentation, map interaction, scenario state, browser-side exports |
| GPU boundary | Modal | Authenticated P1 inference only |
| Persistence | Filesystem | Committed city atlases (`data/atlas/`), host-only imagery atlases, the Panaji batch/test fixture, and restart-safe, short-lived upload jobs |

Python is authoritative for graph construction and metrics. The web client renders and explains those results; it does not silently recompute the science.

## P1 — road evidence

The production model is the released `a4-roadseg-v4` checkpoint (`road_v4.pt`, a U-Net with a MiT-B5 encoder, threshold `0.55`); the rollback is `a4-roadseg-v3.3` (`road_v3_3.pt`, threshold `0.50`). Blended tiled inference produces a binary road mask and, when available, a probability map, alignment manifest, and provenance record.

Model training is pretrained fine-tuning only, PyTorch only. SpaceNet-5 Mumbai is a repeatedly consulted development benchmark, not an untouched final test set.

## P2 — routable road graph

P2 converts the mask into a `networkx.MultiGraph`. It preserves parallel branches and closed rings, keeps positive metric edge lengths, and may add geometry/probability-supported inferred edges. Inferred edges remain marked with `is_bridged=true`.

GraphML and GeoJSON are two representations of the same analyzed graph and are validated together.

## P3 — importance and failure

P3 ranks nodes with betweenness, identifies articulation points and graph-theoretic bridges, then compares the intact network with junction-removal scenarios. Multi-step curves preserve the original node universe, so results remain comparable after disconnection.

## Two execution paths

### Batch/local

`python -m src.pipeline.run_pipeline` runs P1→P3, verifies the application artifact seam, records stage signatures, and writes `{aoi}_run.json` only after the complete run succeeds.

### Hosted upload

FastAPI validates the upload and consent, calls authenticated Modal for P1, persists a FIFO job, then performs P2/P3 on the CPU application host. Status polling uses capability-style job identifiers; completed JSON and GeoJSON can be downloaded, and the visitor can fail any of the upload's top critical junctions.

### City atlases

`python -m src.pipeline.build_city_atlas` builds one neighbourhood per corpus city, 13 in all: from OpenStreetMap (committed in `data/atlas/`) or from imagery with the current model (kept on the host only). The app opens on a picker over every registered atlas.

## Deliberate boundaries

- No database or login product.
- No remote access to anyone else's machine.
- Raw/provider imagery, secrets, restricted data, and checkpoints stay out of Git.
- P2/P3 and the host stay CPU-capable.
- A higher-scoring graph-first candidate is not deployed because its upstream implementation lacks a published redistribution license.

Deeper reference: [`docs/TRD.md`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/docs/TRD.md).
