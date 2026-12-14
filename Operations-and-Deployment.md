# Operations and Deployment

Production keeps the GPU boundary narrow and the application host CPU-only.

```mermaid
flowchart LR
    U["Browser"] --> C["Caddy · HTTPS / Host+SNI checks"]
    C --> A["FastAPI + static Next.js export · loopback"]
    A --> M["Authenticated Modal · P1 only"]
    A --> Q["Filesystem FIFO queue"]
    Q --> CPU["CPU P2/P3 worker"]
```

## Components

- **Caddy:** TLS, compression, request-size ceiling, strict Host/SNI behavior, reverse proxy.
- **FastAPI/Uvicorn:** one loopback-only application worker serving API and static export.
- **Modal:** authenticated `a4-roadseg-v4` road-mask inference (rollback `a4-roadseg-v3.3`); no P2/P3 execution.
- **Filesystem queue:** restart-safe, single-host job state with atomic claims and age cleanup.
- **systemd:** application and immutable update services.

There is no database, login service, or horizontally scalable queue.

## Required secrets/configuration

```text
MODAL_SEG_URL
MODAL_SEG_KEY
```

Keep secrets in the service environment, never in Git, web bundles, screenshots, logs, or wiki pages. Production may also set `TRACE_WEB_OUT` to the static export directory.

## Safe release shape

1. Deploy an immutable reviewed commit from the approved `dev` history.
2. Build/install in a candidate release directory.
3. Verify imports, static bundle, service configuration, and health before switching.
4. Switch atomically and restart through the managed service.
5. Verify exact checkout, `/healthz`, the atlas list, a simulation, strict Host/SNI rejection, listener exposure, and browser console/map rendering.
6. Keep the previous release available for rollback.

Never auto-deploy a moving branch tip and never expose the Uvicorn port publicly.

## Upload safety

- Validate MIME type, extension, byte size, decoded dimensions, and scale.
- Require explicit external-processing consent.
- Keep the Modal key server-side.
- Apply global, upload, and simulation rate limits.
- Store capability-style job IDs and no-store analysis responses.
- Clean transient images/jobs by age; the queue is not a user data store.
- Public errors remain safe; detailed provider/internal errors stay server-side.

## Current production record

The live site is <https://trace.tiwaribabu.in>. Exact release evidence, including the deployed commit and smoke checks, is maintained in [`docs/Tracker.md`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/docs/Tracker.md), not duplicated here.

Operator commands and rollback procedure: [`deploy/README.md`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/deploy/README.md).
