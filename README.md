# Lecture Audio Automation System

An automated pipeline that transcribes lecture recordings, generates structured notes and quiz questions, saves them to Obsidian, and emails the result to Gmail — without any manual steps after the recording ends.

[English](README.md) | [繁體中文](README.zh-TW.md)


## Table of Contents

- [Motivation](#motivation)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Requirements](#requirements)
- [Install](#install)
- [Configuration](#configuration)
- [Core Mechanisms](#core-mechanisms)
- [Usage](#usage)
- [File Structure](#file-structure)
- [Troubleshooting](#troubleshooting)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

## Motivation

There is never enough time to organize notes after class, and recorded audio sitting idle on a phone is a waste. Once a recording finishes, this system handles everything: transcription, note generation, Obsidian storage, and Gmail delivery — zero manual intervention required.

## System Architecture

```
recorder.py (Windows)
    ↓  MKV recording → remux to m4a
audio_input/
    ↓  Syncthing sync (phone or laptop)
n8n Schedule Trigger (polls every minute)
    ↓  find detects new audio file
.processing flag (prevents duplicate processing)
    ↓
FFmpeg segmentation (10-minute WAV chunks)
    ↓
Loop → Whisper ASR (local GPU) → hallucination filter → accumulate results
    ↓
Gemini 2.5 Flash (generate notes + quiz questions)
    ↓
Write to Obsidian + send via Gmail
    ↓
Clear .processing flag
```

```mermaid
flowchart TD
    A[recorder.py\nWindows Host] -->|MKV recording, remux to m4a| B[audio_input/]
    B -->|Syncthing sync| B
    C[n8n Schedule Trigger\nevery minute] --> B
    B --> D[.processing flag check\n180 min auto-timeout]
    D -->|BUSY| Z[Stop]
    D -->|Idle| E[FFmpeg segmentation\n600s WAV segments]
    E --> F[Initialize wfStatic]
    F --> G[Loop splitInBatches]
    G -->|Each chunk| H[Whisper ASR]
    H -->|On Error: Continue| I[Hallucination filter + accumulate]
    I --> G
    G -->|Done| J[Combine full transcript]
    J --> K[Gemini 2.5 Flash]
    K --> L[Write to Obsidian]
    K --> M[Send via Gmail]
    L --> N[Clear .processing flag]
    M --> N
```

## Technology Stack

| Component | Purpose |
|-----------|---------|
| n8n (custom image with FFmpeg 7.0.2) | Automation engine |
| fedirz/faster-whisper-server:latest-cuda | Local GPU ASR server |
| Systran/faster-whisper-large-v3 | ASR model |
| Gemini 2.5 Flash | Note and quiz generation |
| Obsidian (local vault) | Note storage |
| Gmail (n8n OAuth2) | Note delivery |
| Syncthing | Cross-device audio sync |
| Docker + Docker Compose + WSL2 | Containerized deployment |
| Python 3 (tkinter + ffmpeg dshow) | Recording frontend |

## Requirements

- Windows 10/11 with WSL2 (Ubuntu)
- Docker Desktop with WSL2 Integration enabled
- NVIDIA Driver 580.88 or newer
- NVIDIA GPU with CUDA support (developed on RTX 4060 8GB)
- RAM: 16 GB minimum
- Disk: ~3 GB for model cache

## Install

```bash
# 1. Clone the repository
git clone <repo-url>
cd lecture-autopilot

# 2. Create required directories
mkdir -p n8n_data audio_input whisper_models

# 3. Copy and edit the configuration
cp docker-compose.example.yml docker-compose.yml
# Edit docker-compose.yml — set your Obsidian vault path

# 4. Build and start (first run downloads static FFmpeg, ~1–2 min)
docker compose up -d --build

# 5. Verify container status
docker compose ps

# 6. Pre-load the Whisper model (required on first run to avoid timeout)
# Open http://localhost:9000/docs
# Execute POST /api/ps/Systran%2Ffaster-whisper-large-v3
# A 409 "Model already loaded" response means success

# 7. Open n8n
# Open http://localhost:5678
# Import workflow.json, then link Gmail and Gemini credentials
```

## Configuration

### docker-compose.yml

Replace `YOUR_OBSIDIAN_VAULT_PATH` with the actual path to your local Obsidian vault:

```yaml
volumes:
  - "YOUR_OBSIDIAN_VAULT_PATH:/data/obsidian_vault"
```

Other variables:

| Parameter | Purpose | Value |
|-----------|---------|-------|
| `user: "root"` | Bypasses WSL2 ACL restrictions when mounting Windows drives | `"root"` |
| `N8N_USER_FOLDER` | Must point to `/home/node` after switching to root; otherwise workflows disappear | `/home/node` |
| `NODES_EXCLUDE` | Exposes Execute Command and other nodes hidden by default | `[]` |
| `N8N_RESTRICT_FILE_ACCESS_TO` | n8n file access whitelist | `/root/.n8n-files` |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Gives SQLite WAL time to checkpoint before shutdown, preventing data loss | `30` (seconds) |

### recorder.py

Open the file and modify the variables near the top:

```python
# To find device names, run in CMD:
# ffmpeg -list_devices true -f dshow -i dummy > devices.txt 2>&1
MIC_DEVICE = "YOUR_MIC_DEVICE_NAME"
SYSTEM_DEVICE = "YOUR_SYSTEM_AUDIO_DEVICE_NAME"

# Audio output path
base_save_path = r"C:\YOUR_PATH\audio_input"

# Obsidian vault path (used when creating new category folders)
# Modify inside the add_category function
obsidian_vault_path = r"C:\YOUR_OBSIDIAN_VAULT"
```

### n8n Workflow Setup

After importing `workflow.json`:

1. **Link Gmail credentials** — find all Gmail nodes and connect your OAuth2 account.
2. **Link Gemini credentials** — find all Gemini nodes and enter your Google PaLM API Key.
3. **Set recipient address** — update the `sendTo` field in all Gmail nodes to your email address.
4. **Activate the workflow** — toggle it to Active in the top-right corner.

## Core Mechanisms

### Duplicate Processing Prevention

The system uses `/root/.n8n-files/.processing` as a lock file to prevent the same audio from triggering the pipeline more than once. The lock includes a 180-minute automatic timeout to prevent a permanent hang if the workflow is interrupted.

Manual removal:

```bash
# Windows — double-click clear_flag.bat
# Or in WSL:
docker exec n8n_core rm -f /root/.n8n-files/.processing
```

### Why MKV for Recording

The m4a format writes its index table (moov atom) at the end of the file. If FFmpeg is interrupted before that point, the entire file is unrecoverable (Error `0xC00D3707`). MKV is a streaming format; an interruption loses at most the last few seconds. After recording, the file is remuxed to m4a using `-c copy` — no re-encoding, and the process takes about 10–30 seconds for a 3-hour file.

### Whisper Hallucination Suppression

Silent or noisy audio segments can push Whisper into a repetition loop, producing large amounts of meaningless text. Two layers of defense are used:

**API parameters:**
```
vad_filter=true
condition_on_previous_text=false
temperature=0
compression_ratio_threshold=2.4
```

**JavaScript post-processing:**
```javascript
function cleanHallucinations(text) {
  let cleaned = text.replace(/(.{2,10}?)\1{3,}/g, '$1');
  cleaned = cleaned.replace(/(.)\\1{5,}/g, '$1');
  return cleaned.trim();
}
```

### Why Schedule Trigger Instead of Local File Trigger

When files are written to a WSL2 Docker volume from the Windows host, Linux inotify events are not triggered. This completely breaks n8n's Local File Trigger. Using a Schedule Trigger that runs a `find` command every minute requires no external dependencies and is fully reliable.

## Usage

Start a lecture recording with `recorder.py` on Windows. When the recording ends, the pipeline transcribes it, writes notes to Obsidian and emails them to you; no further steps are needed.

### Startup script

Run `start_automation.bat` after each reboot. It will:

1. Check whether Docker Desktop is running and start it if not.
2. Run `docker compose up -d` from the correct project directory.
3. Poll until n8n is ready.
4. Open `http://localhost:5678` in the browser.

> **Note:** The `.bat` script must `cd` into the project root before running `docker compose`. Running it from another directory causes Docker to mount volumes against `%USERPROFILE%`, creating a fresh empty database and erasing all workflows.

## File Structure

```
lecture-autopilot/
├── Dockerfile                  # Custom n8n image with static FFmpeg
├── docker-compose.yml          # Service configuration (edit Obsidian path)
├── docker-compose.example.yml  # Template
├── recorder.py                 # Windows recording frontend (edit device names)
├── workflow.json               # Exported n8n workflow
├── start_automation.bat        # One-click startup script
├── start_automation.sh         # Startup logic (called by the .bat)
├── clear_flag.bat              # Manually clear the .processing flag
├── categories.txt.example      # Course category template
├── .gitignore
└── README.md
```

Directories (not under version control):

```
├── n8n_data/                   # n8n database and settings
├── audio_input/                # Audio input directory
├── whisper_models/             # Whisper model cache
└── backups/                    # Automatic SQLite backups
```

## Troubleshooting

**Whisper API returns 500**

The model is not pre-loaded, or a completely silent chunk was passed. Run `POST /api/ps/Systran%2Ffaster-whisper-large-v3` via Swagger UI to pre-load. Silent chunk crashes are expected behavior — set the n8n Whisper node Settings → On Error to **Continue (using error output)** to skip them.

**ASR outputs large amounts of repeated text**

`compression_ratio_threshold` is set too low (must be `2.4`, not `1.0`), or the binary field name in n8n is inconsistent. Add this to the Code node:
```javascript
binary: { data: Object.values(item.binary)[0] }
```

**`find` command does not detect Syncthing-synced files**

Syncthing preserves original modification timestamps, so a newly synced file may have a timestamp older than the reference point. Use `-mmin` instead of `-newer`:
```bash
find /root/.n8n-files -name "*.wav" -not -path "*/temp_chunks/*" -mmin -2 | head -1
```

**Workflows disappear after reboot**

Confirm `docker-compose.yml` has `N8N_USER_FOLDER=/home/node`, and that the startup script `cd`s into the project directory first. Compare the size of `database.sqlite` inside the container — a few hundred MB is correct; a few hundred KB means a new empty database was mounted.

**Whisper container CUDA error**

After a WSL2 crash, restoring the GPU context requires a full Windows reboot, not just waking from sleep. After rebooting, re-verify the WSL Integration setting in Docker Desktop.

**Microphone shows signal but recording is silent**

The laptop's hardware privacy shortcut (Fn + Mic key) was likely triggered, cutting microphone input at the OS level. Press the shortcut again to restore it.

## Known Limitations

- Severe noise or total silence can still produce minor hallucinations even with dual-layer filtering.
- The Schedule Trigger introduces a maximum 60-second delay before processing begins.
- Gemini node retry intervals cannot be set below 5 seconds due to n8n constraints (60 seconds would be ideal).
- Meeting mode has no Speaker Diarization support.
- Requires an NVIDIA GPU; the container will not start without CUDA support.

## Contributing

Questions, bug reports and pull requests are welcome. Please [open an issue](https://github.com/3rskine/lecture-autonoter/issues) first to discuss larger changes.

## License

Apache-2.0 license — see [LICENSE](LICENSE) for details.
