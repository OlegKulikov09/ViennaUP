# Pipe Recognition — ViennaUP Hackathon Project

Computer-vision service that turns a single buried-pipe inspection photo into a structured, mappable record. Built in 48 hours at **ViennaUP Startup Festival 2025** (hackathon track).

The surveyor uploads a site photo; the backend detects which protective elements are present (warning tape, ducts, wires), reads the GPS watermark stamped by the camera app, and writes the result to an interactive Leaflet map. All records are aggregated in real time so a follow-up team can review findings before excavation.

**Live demo:** [pipe-recognition-client.vercel.app](https://pipe-recognition-client.vercel.app/architecture)

---

## Repository layout

This is a monorepo. Both subprojects are copied here via `git subtree`, so their original commit history is preserved.

- [`server/`](server/) — FastAPI backend: YOLO classification, PaddleOCR for GPS extraction, OpenAI/Gemini vision fallback, SQLite cache, Folium map rendering. Detailed docs in [server/README.md](server/README.md).
- [`client/`](client/) — Nuxt 4 frontend: image upload, recognition report panel, embedded live map, pitch deck on `/architecture`. Detailed docs in [client/README.md](client/README.md).

The originals live at [EgorPichugin/pipe_recognition](https://github.com/EgorPichugin/pipe_recognition) and [EgorPichugin/pipe-recognition-client](https://github.com/EgorPichugin/pipe-recognition-client).

---

## What the pipeline does

```
photo ─▶ perceptual-hash dedup ─▶ YOLO (4 classes) ─▶ PaddleOCR (GPS) ─▶ LLM fallback ─▶ SQLite ─▶ Leaflet map
```

1. **Dedup** — same image (by name or perceptual hash) returns the cached record instantly.
2. **YOLO detection** — custom Ultralytics weights classify `address`, `tape`, `duct`, `wire`. The combination determines a category 1–4 that drives marker colour.
3. **GPS extraction** — top and bottom 40% bands run through PaddleOCR (PP-OCRv5 mobile), then a regex chain parses DMS or decimal coordinates. Results are validated against the Austria bbox.
4. **LLM fallback** — if OCR fails, the image is sent to GPT-4.1 mini or Gemini 2.5 Flash to recover coordinates.
5. **Report assembly** — every result is persisted; `/map` returns an interactive Leaflet map with colour-coded markers, embedded in the frontend.

---

## Key metrics

| Metric | Value | Notes |
|---|---|---|
| **Accuracy at high confidence** | **100%** | Zero errors at YOLO confidence ≥ 90% |
| **Per-photo inference** | **~10 s** | Single-frame end-to-end on the local CV pipeline |
| **Cost per 1 000 photos (this stack)** | **€0** | Self-hosted YOLO + PaddleOCR — no per-call API fees |
| **Cost per 1 000 photos (cloud vision API)** | **€15+** | Same volume routed through a cloud vision LLM |

---

## Tech stack

**Backend:** FastAPI, Ultralytics YOLO (custom-trained), PaddleOCR PP-OCRv5, Folium, OpenAI / Gemini vision APIs, SQLite.
**Frontend:** Nuxt 4, TypeScript, dark-mode UI, embedded Leaflet map, Vercel deploy.
**Infra:** Docker, Railway-deployable backend.

---

## Quick start

See the per-subproject READMEs:

- Backend: [server/README.md](server/README.md) — `python main.py`, listens on `:8000`.
- Frontend: [client/README.md](client/README.md) — `npm run dev`, listens on `:3000`.

The frontend expects the backend at `http://localhost:8000`; CORS is preconfigured.

---

## Team

- **Oleg Kulikov** ([@OlegKulikov09](https://github.com/OlegKulikov09)) — backend pipeline, OCR/GPS extraction, LLM fallback, map rendering.
- **Egor Pichugin** ([@EgorPichugin](https://github.com/EgorPichugin)) — frontend client, deployment, pitch deck.

Built at ViennaUP Startup Festival 2025 in Vienna, Austria.
