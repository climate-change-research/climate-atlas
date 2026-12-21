# Climate Atlas

Public, static deployment of the Climate Atlas: one released scientific map
plus a browseable, status-explicit library of the wider evidenced project.

The first module, **Earth's greenery**, is a low-resolution multi-source
reference snapshot. It is not a live or perfectly synchronized image. Every
layer keeps its actual observation window, evidence category, coverage,
resolution, source, rights, and limitations.

Stage 2A makes those limits visible at the point of use. It labels evidence and
observation windows on every layer, explains explicit no-data meaning, warns
when bounded periods are not contemporaneous, distinguishes raster overzoom
from point evidence, and reports high-latitude Web Mercator distortion. Layer
details expose supports/does-not-support statements, method, version, citation,
rights, processing records, and exact public-artifact checksums. The approved
scientific snapshot and its aggregate checksum are unchanged.

The public entry screen clearly marks the atlas as under construction and a
work in progress. **Earth's Greenery** is the only live mapped module, and its
scientific layers remain fixed reference snapshots rather than live feeds.
The research library describes evidenced work across oceans, coasts and sea
level, temperature and atmosphere, global indicators, physical-system
history, carbon, rainfall and water, fire, ice, land change, time, impacts and
adaptation, mitigation, climate projects, country context, and economics.
Every topic states what exists and what is not published. Research and roadmap
entries contain no fictional measurements, synthetic placeholder values, or
implied public layers. Fire provides no detection, alert, or emergency service.

The public build bundles MapLibre's worker as a hashed same-origin asset and
does not report the map ready until visible sources have loaded. The exact
project-base browser check verifies both real GeoJSON point sources and
representative project and seagrass inspection.

Expected GitHub Pages URL:
https://climate-change-research.github.io/climate-atlas/

## Repository boundary

This is a deployment-only repository. It contains the exact compiled static
site, public scientific provenance, checksums, copyright record, third-party
notices, and hosting workflows. It does not contain application source, tests,
private research history, raw scientific source archives, private custody
locators, credentials, or source maps.

- the private Research repository is the scientific backbone and complete
  source-data custodian;
- the private Climate Atlas Development repository is the application source
  and deterministic-build authority; and
- this repository is only the checksum-locked public projection.

See [PUBLICATION.json](PUBLICATION.json),
[SITE-FILE-MANIFEST.json](SITE-FILE-MANIFEST.json), and
[SHA256SUMS.txt](SHA256SUMS.txt) for the exact publication identity and bytes.

## Rehosting and recovery

The browser needs no paid API, secret key, or live scientific-data service.
The interactive map requires WebGL2. Browsers or devices that do not make
WebGL2 available receive a clear compatibility requirement with browser,
hardware-acceleration, and alternate-device guidance.
After verifying `SHA256SUMS.txt`, serve the contents of `site/` from any static
host with `site/index.html` as the entry point. Detailed migration instructions
are in [MIGRATION.md](MIGRATION.md).

## Copyright and licensing

Copyright © 2026 John Luikart. All rights reserved.

No license is granted for project-authored code, text, design, branding,
compiled assets, or data compilations except where expressly stated. Public
visibility and GitHub's interface do not make the project open source or open
content. Third-party scientific data and software retain their own licenses
and attribution requirements; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
