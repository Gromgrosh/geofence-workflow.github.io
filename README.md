# Geofence Workflow Guide — Publish Bundle

Self-contained multi-language guide (EN · PT · ES · FR · JA) documenting how to add single and batch geofences in the Lightmetrics RideView Fleet Portal.

Generated on **2026-04-23** from `geofence-workflow/draft-v1.html`.

---

## Contents

```
geofence-workflow-publish/
├── index.html                (225 KB, 2,503 lines — CSS + JS inlined)
└── assets/                   (9 MB total)
    ├── brand_lightmetrics-logo.webp     (header logo)
    ├── stg1_0…stg6_3*.png               (16 stage screenshots)
    └── exc1…exc3*.png                   (3 exception screenshots)
```

**20 files total.** Nothing else is required — the HTML has its CSS and JavaScript inlined and pulls fonts from Google Fonts (optional; gracefully falls back to system fonts if offline).

---

## How to host

Pick whichever path matches the rollout:

### Static file host (GitHub Pages, S3+CloudFront, Netlify, Vercel, etc.)

Drop the entire folder at the document root. `index.html` is the entry point, so deploying to `geofence-guide.example.com/` will serve the page at `/`.

### Internal share drive / email handoff

Zip the folder and share it. Anyone who opens `index.html` in a modern browser will see the full guide. The `assets/` folder must stay alongside `index.html`.

### Offline / no-network

- The Google Fonts link (Inter + Noto Sans JP) is optional — the site remains readable without it using system sans-serif.
- If a fully offline build is required, replace the `<link rel="stylesheet" href="https://fonts.googleapis.com/...">` in `index.html` with locally hosted `@font-face` rules.

---

## Browser support

Tested in recent Chrome, Safari, Firefox, Edge. Uses modern CSS (`clamp()`, flexbox, CSS custom properties) — IE11 is not supported.

- Desktop (≥ 1200px) — sidebar pinned left, scroll progress bar under the header.
- Tablet (640–1199px) — sidebar slides in from the right on hamburger click.
- Mobile (< 640px) — same slide-in sidebar, fluid typography scales down.

---

## Language switching

The language selector sits in the header. Selection persists via `localStorage` under the key `geofence-guide-lang`.

Supported locales:

| Code | Language |
|------|----------|
| `en` | English (default) |
| `pt` | Português |
| `es` | Español |
| `fr` | Français |
| `ja` | 日本語 |

---

## Changelog

- **2026-04-23** — v1.0 publish: Stage 2 rebuilt with location search + Create Geofence flow; Stage 3/4 corrected for pre-placed shape + node-based editing; Stage 5 rewritten with settings profile context (visual, alerting, device config overrides); Exception 3 replaced with 4-scenario guardrails table; single-column image layout; RideView Geofence Workflow branding.

---

## File integrity

SHA-256 checksum of `index.html` (optional verification):

```sh
cd geofence-workflow-publish
shasum -a 256 index.html
```
