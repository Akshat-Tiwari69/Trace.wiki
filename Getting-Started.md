# Getting Started

The fastest path is the committed Panaji sample. It needs no checkpoint, GPU, Modal account, or external data.

> Current reviewed work lives on `dev`. The repository's default `main` branch may lag, so switch explicitly.

## Prerequisites

- Git
- Python 3.11
- Node.js 22 and npm

## Run the sample field atlas

```bash
git clone https://github.com/Akshat-Tiwari69/Trace.git
cd Trace
git switch dev
python -m venv .venv
```

Activate the environment:

```bash
# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install and run:

```bash
python -m pip install --upgrade pip==24.2
python -m pip install -r deploy/requirements-app.txt
cd web
npm ci
npm run build
cd ..
python -m uvicorn src.app.api:app --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000>. Start in **Explore**, select a ranked junction, then use **Stress** to simulate its failure.

## Analyze your own image through the hosted app

The upload path accepts PNG/JPEG imagery, requires an explicit metres-per-pixel estimate and consent, and sends only P1 segmentation to the authenticated Modal GPU endpoint. Set both:

```text
MODAL_SEG_URL
MODAL_SEG_KEY
```

Without them, sample exploration and simulation still work.

## Run the complete local P1→P3 pipeline

Use the full environment from [`SETUP.md`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/SETUP.md), then download the `a4-roadseg-v3.2` checkpoint as ignored `models/road_pan.pt`.

```bash
python -m src.pipeline.run_pipeline \
  --image data/raw/your_tile.tif \
  --checkpoint models/road_pan.pt \
  --aoi your_area \
  --resolution-m 1.0 \
  --postprocess
```

For a georeferenced GeoTIFF, CRS and transform flow into metric graph construction. For PNG/JPEG, set `--resolution-m` honestly; it is an assumption, not discovered georeference.

## Common problems

| Symptom | Fix |
|---|---|
| Missing imports | Activate the project venv; do not use a mixed global environment. |
| Wrong Torch build | Recreate the venv and install the intended CPU/GPU Torch wheel before project requirements. |
| Sample files missing | Verify `data/sample/panaji_demo_graph.geojson`, `_criticality.csv`, and `_resilience.csv`. |
| Imagery analysis unavailable | Set both Modal variables, or stay in sample mode. |
| Geospatial wheel compilation fails | Use a clean Python 3.11 environment; prefer conda-forge over hand-building GDAL. |

Full setup variants: [CPU, NVIDIA GPU, Colab/Kaggle, and production](https://github.com/Akshat-Tiwari69/Trace/blob/dev/SETUP.md).
