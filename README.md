# Geofence User Guide — Publish Bundle

Self-contained, multi-locale customer-facing guide for adding and managing geofences in the Lightmetrics RIDEVIEW Fleet Portal.

Generated **2026-05-07** from `geofence-user-guide/draft-v1.html`.

---

## What's in this build

- **10 locales** (toggle via the language dropdown in the header — selection persists in `localStorage`):
  en-US (primary) · en-GB · es-ES · es-419 · fr-FR · fr-CA · pt-PT · pt-BR · ja-JP · ko-KR
- **6 stages + troubleshooting** following the LightMetrics process-workflow pattern:
  - Stage 0 — Before you start
  - Stage 1 — Bulk Import (up to 500 geofences from a CSV / KML / GeoJSON file)
  - Stage 2 — Find the location
  - Stage 3 — Draw the boundary (Square · Circle · Draw)
  - Stage 4 — Name and save
  - Stage 5 — Geofence Settings (color & alert behaviour, including the buffer-zone explainer)
  - Stage 6 — Troubleshooting (4 common errors)

## File layout

```
geofence-workflow.github.io/
├── index.html               (~436 KB — all CSS, JS, and 10-locale content inlined)
├── assets/
│   ├── brand/
│   │   ├── brand_lightmetrics-logo.webp   (header logo)
│   │   └── brand_rideview-logo.svg
│   ├── stg0_0…stg5_3*.png                 (26 stage screenshots)
│   └── exc_*.png                          (5 exception/error screenshots)
└── README.md
```

**33 files total.** Self-contained — no external CSS, no JS bundle, no font CDN required. Inter font falls back to system sans-serif if Google Fonts is blocked.

## Source-of-truth

The HTML is generated from per-locale Markdown files (`final_content.md` + `final_content_<locale>.md`) and an `image-manifest.json` describing every screenshot's section and alt text. Regeneration:

```
python3 build.py   # in the geofence-user-guide/ project folder
```

To update content, edit the Markdown source — never edit `index.html` directly.

## Hosting

Deployed via the repository's default Pages source. Open `index.html` locally for an offline preview; the relative `./assets/...` paths work in both contexts.

## Source project

`Projects/Lightmetrics/geofence-user-guide/` in the [claude-workspace](https://github.com/Gromgrosh/claude-workspace) repo (private). Process and structure follow the `web-document-generator` skill's 8-phase workflow.
