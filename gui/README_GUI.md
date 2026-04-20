# Docksmith GUI — Grafana-Style Dashboard

A web-based monitoring and control dashboard for Docksmith, providing a Grafana-inspired interface for managing images, layers, cache, builds, and container runs.

## Quick Start

```bash
# From the docksmith project root:
pip install flask flask-cors
python gui/server.py
```

Open **http://localhost:5000** in your browser.

---

## Features

### 📊 Dashboard (Overview)
- **4 stat cards** — Images, Layers, Cache Entries, Disk Usage — with live counts
- **Layer Sizes by Image** — horizontal bar chart showing each layer's byte size
- **Image Composition donut** — SVG donut chart showing relative sizes across all images
- **Recent Images table** — click any row to open the image detail modal
- **Store Health** — green/red status dots for each state directory

### 🖼 Images
- Full table of all images with Name, Tag, ID (12-char digest prefix), Layer count, Size, Created timestamp
- **Detail modal** — shows full digest, working directory, CMD, ENV variables, and a per-layer breakdown with size and existence check
- **rmi button** — removes the image manifest and all associated layer files

### ⬡ Layers
- Table of all `.tar` files in `~/.docksmith/layers/`
- **Size Distribution** — bar chart comparing layer file sizes

### 🔨 Build
- Select build context (auto-detects directories containing a `Docksmithfile`)
- Set image tag, toggle `--no-cache`
- **Streaming output** via Server-Sent Events — output appears line by line as it happens
- **Step Timeline** — live-updating list showing each `Step N/N : INSTRUCTION` with HIT/MISS/running badges
- Color-coded terminal: `[CACHE HIT]` in green, `[CACHE MISS]` in orange, errors in red

### ▶ Run Container
- Select any image from a dropdown
- **Image Config Preview** — shows the image's CMD, WORKDIR, and ENV before running
- Add `-e KEY=VALUE` overrides dynamically
- **Streaming container output** via SSE
- Exit code displayed on completion

### ⚡ Cache
- Total/Valid/Stale entry counts
- **Cache Validity progress bar** — shows percentage of entries with existing layer files
- Full cache index table with short key, digest, and existence status
- **Clear Cache** button (with confirmation)

---

## Architecture

```
gui/
├── server.py          # Flask backend — exposes REST + SSE endpoints
├── requirements.txt   # flask, flask-cors
└── static/
    └── index.html     # Single-file SPA dashboard
```

The server imports Docksmith internals directly (`internal.store.image_store`, `internal.image.manifest`) to read state, and shells out to `docksmith.py` for build, run, and rmi operations.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/stats` | Aggregate counts and disk usage |
| GET | `/api/images` | All image manifests |
| GET | `/api/images/<name>/<tag>` | Single image detail |
| DELETE | `/api/images/<name>/<tag>` | Remove image (rmi) |
| GET | `/api/layers` | All layer files |
| GET | `/api/cache` | Cache index entries |
| DELETE | `/api/cache` | Clear cache index |
| POST | `/api/build` | Start build → SSE stream |
| POST | `/api/run` | Run container → SSE stream |
| GET | `/api/contexts` | Auto-detect build contexts |

## Options

```bash
python gui/server.py --host 0.0.0.0 --port 8080
```

Default: `127.0.0.1:5000`
