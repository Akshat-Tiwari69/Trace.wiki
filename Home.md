# TRACE — Route Resilience

**Find the road junctions a city can least afford to lose.**

TRACE turns satellite imagery into a routable road network, identifies structural chokepoints, and measures how well the network keeps connecting places after junction failures.

- [Open the live field atlas](https://trace.tiwaribabu.in)
- [Browse the repository](https://github.com/Akshat-Tiwari69/Trace)
- [Read the current development branch](https://github.com/Akshat-Tiwari69/Trace/tree/dev)

## Start here

- [[Getting Started]] — run the committed city atlases locally
- [[How TRACE Works]] — architecture and end-to-end data flow
- [[Using the Field Atlas]] — Explore, Stress, Compare, Recover, export, and uploads
- [[Artifacts and Metrics]] — graph files, criticality, and the Resilience Index
- [[API Reference]] — FastAPI endpoints and upload lifecycle
- [[Development Guide]] — repository map, tests, branches, and contribution rules
- [[Operations and Deployment]] — production boundary, configuration, and safe updates

## The shortest explanation

    imagery → P1 road evidence → P2 routable MultiGraph → P3 criticality/resilience → field atlas

The browser presents results. Python remains authoritative for segmentation, graph construction, criticality, APLS, resilience, and uploaded-image analysis.

## Important boundaries

- The Resilience Index is baseline-normalized **global efficiency**, bounded to `[0, 1]`.
- Failed nodes remain in the baseline node universe as isolates.
- P2/P3 and the application host remain CPU-capable; hosted P1 inference uses authenticated Modal GPU.
- The project uses file artifacts, not a database or login system.
- Raw imagery, restricted datasets, secrets, and model checkpoints are not committed.
- Benchmark limits and negative results are documented rather than hidden.

> The active source of truth is the `dev` branch and [docs/Tracker.md](https://github.com/Akshat-Tiwari69/Trace/blob/dev/docs/Tracker.md). The default `main` branch may intentionally lag reviewed development work.
