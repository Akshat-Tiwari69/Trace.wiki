# API Reference

The FastAPI boundary serves the static field atlas and a small versioned JSON/GeoJSON API. Interactive OpenAPI is intentionally disabled in production; the schema is available at `/api/v1/openapi.json`.

## Atlas and health endpoints

| Method | Path | Result |
|---|---|---|
| `GET` | `/healthz` | `{"status":"ok"}` |
| `GET` | `/api/v1/aois` | Every registered city atlas, with source, model release and headline stats |
| `GET` | `/api/v1/aois/{aoi}` | AOI summary, rankings, curve/provenance metadata |
| `GET` | `/api/v1/aois/{aoi}/graph` | Authoritative GeoJSON; supports ETag/304 caching |

AOIs come from the atlas registry, for example `delhi_cp_osm`; request text never becomes a file path.

## Simulate failures

`POST /api/v1/simulations`

```json
{
  "aoi": "delhi_cp_osm",
  "removed_node_ids": [12, 47]
}
```

Validation:

- `aoi`: 1–64 lowercase alphanumeric/underscore/hyphen characters, beginning alphanumeric.
- `removed_node_ids`: at most 50 integers; duplicates are removed and IDs are sorted.
- Invalid/unknown nodes produce `422`; unknown AOI produces `404`.
- The endpoint has a separate per-client rate limit of 12 requests/minute.

## Submit imagery analysis

`POST /api/v1/analyses` as `multipart/form-data`:

| Field | Type | Rules |
|---|---|---|
| `image` | file | PNG/JPEG, non-empty, ≤11 MiB, ≤4096 px per side |
| `resolution_m` | float | 0.1–2.0, default 0.5 |
| `confirm_external_processing` | boolean | must be true |

Success returns `202` with a capability-style job ID, status URL, queue position, and result URL. The Modal secret never reaches the browser.

## Poll and download

| Method | Path | Result |
|---|---|---|
| `GET` | `/api/v1/analyses/{job_id}` | queued/running/completed/failed status and queue position |
| `GET` | `/api/v1/analyses/{job_id}/result` | Completed analysis JSON |
| `GET` | `/api/v1/analyses/{job_id}/graph` | Completed analysis GeoJSON download |
| `POST` | `/api/v1/analyses/{job_id}/simulations` | Fail junctions of a completed upload: body `{"removed_node_ids": [..]}`, same rules and rate limit as `/api/v1/simulations` |

Analysis responses use `Cache-Control: no-store`. Unknown or unfinished capabilities do not expose another job's data.

## Typical lifecycle

```text
POST analysis → poll status URL → GET result and/or graph after completed
```

Expected error classes:

- `413`: image too large.
- `422`: invalid type/dimensions/scale, missing consent, or invalid simulation input.
- `429`: global, upload, or simulation rate limit.
- `503`: hosted segmentation unavailable or CPU queue busy.

Implementation: [`src/app/api.py`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/src/app/api.py).
