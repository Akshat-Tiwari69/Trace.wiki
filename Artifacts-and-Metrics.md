# Artifacts and Metrics

TRACE is file-based. Files—not a database—are the stable contracts between pipeline stages and the application.

## Directory lifecycle

| Directory | Purpose | Git policy |
|---|---|---|
| `data/raw/` | Source imagery and downloaded data | ignored |
| `data/interim/` | P1 mask and sidecars | ignored |
| `data/processed/` | P2/P3 graphs, tables, successful summaries | ignored by default |
| `data/outputs/` | Exports and transient upload jobs | ignored |
| `data/atlas/` | OpenStreetMap city atlases served by the app | tracked |
| `data/atlas_private/` | Imagery city atlases built with the current model | host only |
| `data/sample/` | Panaji batch/test fixture and its evidence | tracked |
| `models/` | Checkpoints and training state | ignored |

## Stable handoffs

| Stage | Artifact | What it guarantees |
|---|---|---|
| P1 | `data/interim/{aoi}_mask.png` | Binary road/background mask |
| P1 | `data/interim/{aoi}/manifest.json` | Optional CRS, transform, width/height, metric metadata |
| P1 | `data/interim/{aoi}/prob.png` | Optional aligned probability map for healing support |
| P1 | `data/interim/{aoi}/provenance.json` | Checkpoint hash/name, architecture, threshold, source commit/time |
| P2 | `data/processed/{aoi}_graph.graphml` and `.geojson` | Matching analyzed `MultiGraph`, positive `length_m`, geometry and `edge_key` preserved |
| P3 | `data/processed/{aoi}_criticality.csv` | Ranked nodes, betweenness, articulation/critical flags, coordinates |
| P3 | `data/processed/{aoi}_resilience.csv` | Targeted/random efficiency, RI, and component fractions by removal count |
| Pipeline | `data/processed/{aoi}_run.json` | Successful end-to-end status, timings, resolved config, reuse, provenance |

An AOI identifier is sanitized before it enters a path. A stage manifest means that stage finished for a content/config signature; only a successful whole run writes the run summary.

## Graph vocabulary

- `is_bridged`: P2 inferred the road edge while healing an evidence-supported gap.
- `is_bridge`: graph theory says removing the edge disconnects the graph.
- `is_articulation`: removing the node increases the number of components.
- `betweenness`: how often a node lies on shortest routes; used for criticality ranking.

These fields are different and must not be interchanged.

## Resilience Index

For the baseline graph `G₀` with `n` nodes, global efficiency is:

```text
E(G) = (1 / (n(n-1))) · Σ(i ≠ j) 1 / d(i,j)
```

Disconnected pairs contribute zero. The Resilience Index after failures is:

```text
RI = E(G_after) / E(G₀)
```

Rules that make comparisons honest:

- Keep the baseline node universe throughout a scenario or curve.
- Failed nodes remain as isolates.
- Use the same distance units and disclosed sampling policy.
- RI must remain finite and bounded in `[0, 1]`.
- Never substitute a raw average-path-length ratio; it fails under disconnection.

## APLS and evidence

APLS measures routing similarity to a reference graph. Absolute values are comparable only when data unit, coordinate frame, ground truth, sampling, thresholds, and coverage match. TRACE therefore separates legacy tile-mask APLS from the strict same-chip/vector-GT promotion gate.

Mumbai results are development-benchmark evidence. The Panaji fixture's evidence is fingerprinted in `data/sample/panaji_demo_evidence_manifest.json`.

Exact schemas: [`docs/Schema.md`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/docs/Schema.md). Evidence and protocol: [`docs/Evaluation.md`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/docs/Evaluation.md).
