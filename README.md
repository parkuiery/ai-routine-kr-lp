# AI Routine Coach — KR Landing Pages

Static landing pages for the Korea validation loop.

- `index-a.html` — Focus/Study recovery (primary)
- `index-b.html` — Screen‑time rebound (secondary)

## Local Preview

- `npx serve .` or `python3 -m http.server -d . 5173`
- Open `http://localhost:5173/index-a.html` or `index-b.html`

## Analytics (Loop 01)

- GA4 intentionally omitted for this loop (see DPC-109 decision on 2026-03-15).
- Use Airtable (form exports) + channel UTMs as source of truth.

## Publish on GitHub Pages

1) Create repo `ai-routine-kr-lp` in your org.
2) Push these files to the repo root (`main`).
3) In repo Settings → Pages → Deploy from `main` (root).
4) Public URL will be `https://<org>.github.io/ai-routine-kr-lp/index-a.html`.

