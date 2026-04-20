# Docksmith

A simplified Docker-like build and runtime system built from scratch in Python.

Docksmith demonstrates three core container concepts:
- **Build caching** with content-addressed, deterministic layer storage
- **Process isolation** using Linux namespaces (`unshare` + `chroot`)
- **Image assembly** from ordered delta layers stored as tar archives

---

## Requirements

| Requirement | Detail |
|-------------|--------|
| **OS** | Linux only (Ubuntu 20.04+ recommended). macOS/Windows: use WSL2 or a Linux VM. |
| **Python** | 3.8 or higher (no third-party packages needed) |
| **Root / sudo** | Required for `unshare --mount --pid` and `chroot` |
| **Docker** | Required **once** during setup to pull and save base images |
| **`unshare`** | Available on all modern Linux systems (`util-linux` package) |

> **Why root?** Mounting namespaces and chrooting require elevated privileges. All build and run operations must be executed with `sudo`.

---

## Project Structure

```
docksmith/
├── docksmith.py            # Main CLI entry point
├── docksmith               # Shell wrapper (chmod +x, add to PATH)
├── docksmith-import.py     # Import a saved Docker tar into local store
├── setup-images.py         # One-time base image download + import
│
├── cmd/
│   └── cli.py              # Argument parsing, command dispatch
│
├── internal/
│   ├── build/
│   │   ├── engine.py       # Build orchestrator (FROM/COPY/RUN/WORKDIR/ENV/CMD)
│   │   ├── parser.py       # Docksmithfile parser
│   │   └── layers.py       # Tar layer creation, glob expansion, filesystem assembly
│   ├── cache/
│   │   └── cache.py        # Cache key computation, hit/miss, index persistence
│   ├── image/
│   │   └── manifest.py     # ImageManifest dataclass + digest computation
│   ├── runtime/
│   │   ├── container.py    # Container runner (filesystem assembly + exec)
│   │   └── isolate.py      # Linux namespace isolation (unshare + chroot)
│   └── store/
│       └── image_store.py  # Read/write manifests and layer files
│
└── sampleapp/
    ├── Docksmithfile       # Demo build file (uses all 6 instructions)
    ├── main.py             # Sample Python app
    └── setup.sh            # Setup script (installs python3, verifies app files)
```

---

## Web Dashboard GUI

Docksmith includes a browser-based GUI built with Flask. It provides real-time build output streaming, image inspection, layer/cache browsing, and container run controls — all without leaving the browser.

### Project Structure (GUI additions)

```
docksmith/
├── gui/
│   ├── server.py          # Flask REST + SSE API (wraps the CLI)
│   ├── requirements.txt   # flask, flask-cors
│   └── static/
│       └── index.html     # Single-page dashboard
└── start-gui.sh           # One-command launcher
```

### Starting the GUI

#### On Linux / WSL2 (bash)

```bash
# From the docksmith/ directory:
./start-gui.sh
```

The script installs `flask` and `flask-cors` automatically if missing, then starts the server.

> Build and Run operations require `sudo` because they call `docksmith.py` internally:
> ```bash
> sudo ./start-gui.sh
> ```

#### On Windows (PowerShell) ✦

Do **not** use `./start-gui.sh` on Windows — it is a bash script and will not run.

```powershell
# From the docksmith/ directory in PowerShell:
./start-gui.ps1
```

This script auto-detects your Python installation and installs dependencies into the **correct interpreter** automatically.

If you still see `ModuleNotFoundError: No module named 'flask'`, the issue is that `pip3` installed flask into a *different* Python than the one running the server. The `.ps1` script fixes this by always using `python -m pip install` with the same interpreter. You can also run manually:

```powershell
# Find which python will be used:
python --version

# Install into that exact interpreter:
python -m pip install flask flask-cors

# Then start the server:
python gui/server.py
```

#### On any platform (manual)

```bash
python3 -m pip install flask flask-cors
python3 gui/server.py
```

Then open **http://127.0.0.1:5000** in your browser.

### GUI Features

| Panel | What it shows |
|---|---|
| **Dashboard** | Live stat cards — image count, layer count, total storage, cache entries |
| **Images** | Full table with name/tag/ID/layers/size/created; click any row for a detail view showing the layer stack, ENV vars, CMD, and full digest |
| **Layers** | All content-addressed `.tar` files stored in `~/.docksmith/layers/` |
| **Cache** | Every cache key → layer digest mapping, with on-disk presence indicator and size |
| **Build** | Dropdown of detected `Docksmithfile` contexts, tag input, `--no-cache` toggle, and **real-time streaming output** with colour-coded `[CACHE HIT]` / `[CACHE MISS]` lines |
| **Run** | Image selector, command override, dynamic `-e KEY=VALUE` env rows, and live streaming container output |

### GUI Dependencies

```
flask>=3.0.0
flask-cors>=4.0.0
```

These are only needed for the GUI server. The core Docksmith CLI has **zero** third-party dependencies.

---

## State Directory Layout

All Docksmith state lives in `~/.docksmith/`:

```
~/.docksmith/
├── images/          # JSON manifest per image  (e.g. myapp_latest.json)
├── layers/          # Content-addressed tar files  (sha256_<hash>.tar)
└── cache/
    └── index.json   # Cache key → layer digest mapping
```

---

## Step 1: One-Time Setup (Download Base Images)

Base images are downloaded **once** and then Docksmith works fully offline.

### Option A — Automated (requires Docker)

```bash
sudo python3 setup-images.py
```

This pulls `alpine-python:3.12`, saves it as a tar, and imports it into `~/.docksmith/`.

### Option B — Manual (if Docker is already available)

```bash
# Pull and save the image
docker pull alpine-python:3.12
docker save -o alpine-python-3.12.tar alpine-python:3.12

# Import into Docksmith local store
sudo python3 docksmith-import.py alpine-python-3.12.tar alpine-python:3.12
```

### Option C — Using a pre-downloaded tar

```bash
sudo python3 docksmith-import.py /path/to/alpine-python-3.12.tar alpine-python:3.12
```

---

## Step 2: Build an Image

```bash
# Cold build (first time) - all steps show [CACHE MISS]
sudo python3 docksmith.py build -t myapp:latest sampleapp/

# Warm build (second time) - all steps show [CACHE HIT]
sudo python3 docksmith.py build -t myapp:latest sampleapp/

# Force rebuild ignoring cache
sudo python3 docksmith.py build -t myapp:latest --no-cache sampleapp/
```

### Expected Build Output (Cold)

```
Step 1/7 : FROM alpine-python:3.12
Step 2/7 : WORKDIR /app
Step 3/7 : ENV APP_ENV=production
Step 4/7 : ENV GREETING=Hello
Step 5/7 : COPY . /app
  [CACHE MISS] 0.11s
Step 6/7 : RUN sh setup.sh
  [CACHE MISS] 4.20s
Step 7/7 : CMD ["sh", "-c", "python3 /app/main.py"]

Successfully built sha256:7ccc5fafcb9f myapp:latest (4.31s)
```

### Expected Build Output (Warm)

```
Step 1/7 : FROM alpine-python:3.12
Step 2/7 : WORKDIR /app
Step 3/7 : ENV APP_ENV=production
Step 4/7 : ENV GREETING=Hello
Step 5/7 : COPY . /app
  [CACHE HIT]
Step 6/7 : RUN sh setup.sh
  [CACHE HIT]
Step 7/7 : CMD ["sh", "-c", "python3 /app/main.py"]

Successfully built sha256:7ccc5fafcb9f myapp:latest (0.00s)
```

---

## Step 3: List Images

```bash
sudo python3 docksmith.py images
```

Output:

```
NAME                 TAG        ID             CREATED
myapp                latest     a3f9b2c1d4e5   2024-01-15T10:30:00+00:00
alpine-python        3.12                 3d81c46cd320   2024-01-15T10:25:00+00:00
```

---

## Step 4: Run a Container

```bash
# Run with image's default CMD
sudo python3 docksmith.py run myapp:latest

# Override the command
sudo python3 docksmith.py run myapp:latest "echo hello from container"

# Override an environment variable
sudo python3 docksmith.py run -e GREETING=Hi myapp:latest
sudo python3 docksmith.py run -e GREETING=Bonjour -e NAME=Alice myapp:latest
```

---

## Step 5: Verify Isolation (Pass/Fail Demo)

This is a **hard pass/fail** requirement: a file written inside a container must **not** appear on the host.

```bash
# Run the container - it writes /tmp/docksmith_isolation_test.txt internally
sudo python3 docksmith.py run myapp:latest

# After the container exits, verify the file does NOT exist on host
ls /tmp/docksmith_isolation_test.txt
# Expected: No such file or directory  
```

If the file exists on the host, isolation is broken. 

---

## Step 6: Remove an Image

```bash
sudo python3 docksmith.py rmi myapp:latest
```

This removes the image manifest **and all associated layer files** from `~/.docksmith/`.

> **Note:** Docksmith does not reference-count layers. If two images share a layer, deleting one image removes that shared layer file, breaking the other image. This is expected behavior per the spec.

---

## Full Demo Sequence

Reproduces all 8 required demo steps:

```bash
# 1. Cold build
sudo python3 docksmith.py build -t myapp:latest sampleapp/

# 2. Warm build (all CACHE HIT)
sudo python3 docksmith.py build -t myapp:latest sampleapp/

# 3. Edit a source file, then rebuild (partial cache invalidation)
echo "# modified" >> sampleapp/main.py
sudo python3 docksmith.py build -t myapp:latest sampleapp/
git checkout sampleapp/main.py  # restore

# 4. List images
sudo python3 docksmith.py images

# 5. Run the container
sudo python3 docksmith.py run myapp:latest

# 6. Run with environment override
sudo python3 docksmith.py run -e GREETING=Howdy myapp:latest

# 7. Verify isolation
ls /tmp/docksmith_isolation_test.txt   # must NOT exist

# 8. Remove image
sudo python3 docksmith.py rmi myapp:latest
```

---

## Docksmithfile Reference

Only these 6 instructions are supported. Any unrecognised instruction fails immediately with a clear error and line number.

| Instruction | Example | Produces Layer? |
|---|---|---|
| `FROM <image>[:<tag>]` | `FROM alpine-python:3.12` | No (inherits base layers) |
| `WORKDIR <path>` | `WORKDIR /app` | No (updates config) |
| `ENV <key>=<value>` | `ENV APP_ENV=production` | No (updates config) |
| `COPY <src> <dest>` | `COPY . /app` | **Yes** |
| `RUN <command>` | `RUN sh setup.sh` | **Yes** |
| `CMD ["exec","arg"]` | `CMD ["python3", "main.py"]` | No (updates config) |

### Example Docksmithfile

```dockerfile
FROM alpine-python:3.12

WORKDIR /app

ENV APP_ENV=production
ENV GREETING=Hello

COPY . /app

RUN sh setup.sh

CMD ["sh", "-c", "python3 /app/main.py"]
```

---

## Cache Mechanics

### What Goes Into a Cache Key

For every `COPY` or `RUN` instruction, the cache key is a SHA-256 hash of:

1. **Previous layer digest** (or base image manifest digest for the first layer-producing step)
2. **Full instruction text** as written in the Docksmithfile
3. **Current `WORKDIR`** value at the time the instruction is reached
4. **Accumulated `ENV` state** — all `key=value` pairs sorted lexicographically
5. **(`COPY` only)** SHA-256 of each source file's bytes, sorted by relative path

### Invalidation Rules

| Trigger | Scope |
|---|---|
| A `COPY` source file changes | That step and all below |
| Instruction text changes | That step and all below |
| `FROM` image changes | All layer-producing steps |
| Layer file missing from disk | That step and all below |
| `--no-cache` flag | All steps |
| `WORKDIR` value changes | That step and all below |
| `ENV` value changes | That step and all below |

### Cascade Rule

Once any step is a cache miss, **all subsequent steps are also misses**, regardless of their own cache key.

---

## Isolation Architecture

The same isolation primitive is used for both `RUN` during build and `docksmith run`:

```
unshare --mount --pid --fork
  └── mount proc/sys/dev inside new namespace
      └── chroot into assembled rootfs
          └── exec user command
```

- **`--mount`**: creates a separate mount namespace — mounts inside do not propagate to the host
- **`--pid --fork`**: creates a separate PID namespace
- `chroot` relocates the filesystem root to the assembled image directory
- The temporary rootfs directory is deleted after the container exits

> If `unshare` is unavailable, Docksmith falls back to `chroot`-only isolation (still requires root).

---

## Reproducible Builds

To ensure identical layer digests across builds:

- Tar entries are added in **lexicographically sorted order** by path
- All file **timestamps are zeroed** (`mtime = 0`, `uid = 0`, `gid = 0`)
- ENV variables are serialized in **lexicographically sorted key order** in cache keys
- The manifest `created` timestamp is **preserved** across all-cache-hit rebuilds

---

## Troubleshooting

### `Permission denied` / `Operation not permitted`

Run all `docksmith.py` commands with `sudo`. Namespace creation and `chroot` require root.

### `base image 'alpine-python:3.12' not found`

Run the setup step first:
```bash
sudo python3 setup-images.py
# or manually:
docker save -o alpine-python-3.12.tar alpine-python:3.12
sudo python3 docksmith-import.py alpine-python-3.12.tar alpine-python:3.12
```

### `unshare: unrecognized option '--fork'`

Your kernel or `util-linux` version is too old. Update with:
```bash
sudo apt-get update && sudo apt-get install -y util-linux
```

### Build fails with `RUN` command not found

Ensure the base image contains `/bin/sh`. Alpine includes it by default.

### `sh: python3: not found` (exit code 127)

Alpine Linux does not include Python by default. The `setup.sh` script installs it automatically via `apk add --no-cache python3` during the `RUN` step. If you see this error it means either:

- You are using an **old version of `setup.sh`** that did not install Python. Pull the latest version.
- The `RUN` step ran **without network access** (unusual for WSL2 but possible in air-gapped environments). In that case, pre-install Python into your base image before importing it.

The correct `setup.sh` includes:

```sh
apk add --no-cache python3
```

This runs inside the container namespace during the build so it affects only the image layer — not your host system.

### `chroot` fails / binary not found inside container

The assembled rootfs must contain the required binaries. Alpine provides a minimal but functional userspace including `sh`, `ls`, `echo`, etc.

---

## Architecture Decisions

| Decision | Rationale |
|---|---|
| Single binary / no daemon | Keeps state on disk; all commands are self-contained |
| Content-addressed layers | Identical content → identical digest → automatic deduplication |
| Delta layers (not snapshots) | Only changed files are stored per layer, matching Docker's design |
| `unshare` + `chroot` | Standard Linux primitives; no external runtimes needed |
| Python (no dependencies) | Runs on any Linux system with Python 3.8+; zero `pip install` required |
| Sorted tar entries + zeroed timestamps | Ensures byte-for-byte reproducible digests across machines and builds |


---

## 📄 License

This project is licensed under the MIT License.
