# PosterMaking

Minimal, standalone local studio for creating **1280×720 YouTube Posters**, **auto-filled 1920×1080 WebP backgrounds**, **vocal-synced sing-along lyric videos (1080p MP4)**, and **.SRT subtitles** — completely separate from the main Vrindopnisad platform.

## Features

- **Drop ANY Photo → Auto-Fill 16:9**: Automatically analyzes dimensions & dominant edge hues via `ffmpeg`, extracts 5 harmonized color swatches, and blends portrait/square/wide images seamlessly into `1920×1080` WebP plates (`cwebp -q 92`) with zero harsh seams.
- **7 Devotional Poster Styles**: `Mehfil Shama`, `Nikunj Shringar`, `Malhar Megh`, `Braj Pothi`, `Sadhak Lotus`, `Kripa Mantra`, and `Talhati Dark` — with matra-safe Devanagari typography (`Noto Serif Devanagari`, `Laila`, `Yatra One`, `Rozha One`).
- **3-Tier Sing-Along Cinema Engine**: `58–64px` dual-layer `clip-path` vocal sweep (preserves Devanagari conjuncts & matras), prev/next context lines, vertical progress bar, lotus hairline, and mood atmospheres (`monsoon-rain`, `diya-bokeh`, `golden-pollen`).
- **Lyrics, `.SRT` & Local Whisper Sync**: Import/export `.srt`, nudge timings, auto-space lyrics evenly, or run local Apple Silicon Metal `whisper-cli` vocal alignment.
- **Minimal Responsive UI**: Only essential controls upfront with expert tweaks neatly tucked inside `More Options ▾` drawers, in both light and dark modes.

## Prerequisites

- **Node.js** `>= 18`
- **ffmpeg / ffprobe** and **cwebp** (`brew install ffmpeg webp`)
- **Playwright Chromium** (`npm install && npx playwright install chromium`)
- *(Optional)* **whisper-cli** + `ggml-large-v3-turbo-q5_0.bin` in `~/.cache/whisper/` for local vocal alignment

## Quick Start

```bash
npm install
npx playwright install chromium
npm start
```

Or on macOS, double-click **`Vaani Studio.command`**.

The studio runs locally at `http://127.0.0.1:4321`.

## Structure

- `studio-core.mjs` — Shared single-source-of-truth engine (palette analysis, 16:9 mastering, 7 poster styles, SRT parser, auto-compose, recipe builder)
- `studio-server.mjs` — Local API server with HTTP Range audio/video scrubbing, JPG/PNG poster export, SSE Whisper align & MP4 render streams
- `render-video.mjs` — Deterministic `1920×1080 @ 24fps` Chromium → `ffmpeg` MP4 + `.srt` renderer
- `template.html` — Live sing-along video canvas with `postMessage` hot-reload bridge
- `studio-ui/` — Minimal, responsive client (`index.html`, `studio.css`, `studio.js`)
- `assets/` — Official logo assets

Generated uploads, plates, saved projects, and exported posters/videos are stored locally in `workspace/` (gitignored).
