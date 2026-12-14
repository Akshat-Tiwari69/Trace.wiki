# Using the Field Atlas

[Open the live atlas](https://trace.tiwaribabu.in). It opens on a city picker: 13 neighbourhoods, each as an OpenStreetMap network and as a network extracted from imagery by the current model, with its source, junction count and worst single-junction loss. Opening one starts the studio, so visitors can explore without uploading data.

## Explore

- Inspect the road network and graph size.
- Select a critical junction from the map or semantic ranking table.
- Read whether it is an articulation point, a high-flow junction, or both.
- Open Methodology for provenance, metric definitions, and limitations.

## Stress

1. Select one or more junctions.
2. Choose **Test this junction** or run the staged failure set.
3. Inspect efficiency loss, surviving component fraction, failed links, and the representative detour/disconnection result.

The API normalizes the node set and evaluates it against the same baseline universe used by committed evidence.

## Compare

Compare baseline and failed-network emphasis on the same map. The selected mode and failed-node set are encoded in the URL so a scenario can be reloaded or shared.

## Recover

Remove failed junctions in descending criticality order and watch efficiency recover. This is a criticality-ordered demonstration, not a claim of optimal infrastructure investment.

## Export

- **GeoJSON:** network geometry plus current scenario state.
- **CSV:** ranked junction evidence and failure flags.

Atlas exports are produced in the browser from already-loaded authoritative data. Uploaded analyses expose server-produced JSON and GeoJSON downloads.

## Analyze imagery

1. Choose a PNG or JPEG (maximum 11 MiB and 4096 px per side).
2. Supply an estimated scale between 0.1 and 2.0 metres per pixel.
3. Explicitly consent to authenticated external GPU processing.
4. Follow queued → running → completed/failed status.
5. Inspect graph size, critical/articulation counts, worst-junction resilience, and the extracted network overlay.
6. Fail any of the upload's top five critical junctions to see what the network loses.

Uploaded images without georeference remain in honest image/metric-assumption space; the app never invents a CRS.

## Failure behavior

- A missing or unloadable atlas produces an explicit retryable fatal state.
- Simulation errors preserve the current selection.
- Basemap failures leave the authoritative network usable.
- Queue pressure reports position rather than launching competing CPU analyses.
- Public job failures expose a safe message; internal detail remains in server logs/state.

## Accessibility

Keyboard users can reach the workspace through a skip link, move through mode tabs with arrow keys, use every control without a pointer, and select every map-critical node from the semantic table. Status/errors use live regions and reduced-motion preferences are respected.

Detailed journeys: [`docs/UserJourney.md`](https://github.com/Akshat-Tiwari69/Trace/blob/dev/docs/UserJourney.md).
