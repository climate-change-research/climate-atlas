# Browser QA screenshots

These screenshots were produced from the exact generated deployment package
at `http://127.0.0.1:3002/climate-atlas/`, preserving the same project-base URL
shape used by GitHub Pages. A true static server was used so missing files
returned 404 instead of a development-server fallback.

- `desktop.jpg` — 1440 × 1000 whole-Atlas entry and Greenery map viewport.
- `mobile.jpg` — 390 × 844 responsive whole-Atlas entry.
- `webgl2-required.jpg` — deterministic unsupported-device path.
- `browser-diagnostics.txt` — HTTP 200 evidence for the hashed MapLibre worker,
  both point GeoJSON sources, and the remaining candidate data requests.

The browser run also selected the Great Green Wall initiative and a real
seagrass observation, exercised keyboard layer toggling and evidence
guardrails, and recorded no request, console, or page failures. Screenshots are
review evidence, not scientific source material and not a substitute for the
checksum-locked files listed in the release manifests. Physical-device and
dedicated screen-reader review remain release checks.

The screenshots are pull-request evidence and are not part of the deployed
`site/` inventory.
