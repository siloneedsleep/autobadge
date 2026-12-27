# AutoBadge

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Voice Gateway](https://img.shields.io/badge/Discord%20Voice%20Gateway-v8%20%2F%20v9-5865F2?logo=discord&logoColor=white)](https://discord.com/developers/docs/topics/voice-connections)
[![DAVE E2EE](https://img.shields.io/badge/DAVE%20E2EE-MLS%20Enabled-22C55E)](#features)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

[Tiếng Việt](README.md) | **English**

Headless Python automation suite for Discord profile activity badges — **Game Time**, **Game Variety**, and **Go Live Streaming** — featuring full Discord Gateway, Voice/Stream RTC (`v8`/`v9`), DAVE E2EE, and automatic FFmpeg media streaming.

---

## Features

| Module | Script | Target Badges | How It Works | Risk Profile |
| :--- | :--- | :--- | :--- | :---: |
| **Game Telemetry** | [`games.py`](games.py) | Game Time & Game Variety | Dispatches batched game activity telemetry via Discord's `/science` pipeline with Windows executable fingerprint support | ![Games Risk](assets/risk_games.svg) |
| **Live Streamer** | [`stream.py`](stream.py) | Streaming Hours | Connects to Gateway + Voice + dedicated Stream RTC (`v8`/`v9`), performs UDP discovery & DAVE MLS E2EE, and pumps live H.264 video + Opus audio | ![Stream Risk](assets/risk_stream.svg) |

### Key Highlights
- **Voice Gateway v8 & v9 Support** — Automatically negotiates `/?v=8` (with `v=9` / `v=7` fallback on HTTP `404`), tracks `seq_ack` across JSON and 2-byte big-endian binary frames, and sends compliant heartbeats.
- **Zero-Config FFmpeg** — Uses system `ffmpeg` if available in `PATH`, and automatically falls back to the bundled binary from `imageio-ffmpeg` (with `libx264` and `libopus`).
- **DAVE End-to-End Encryption** — Built-in MLS session negotiation and frame encryption (`dave.py` + `cryptography`).
- **Built-in Alt Viewer** — Optional secondary account watcher (Opcode 20 `STREAM_WATCH`) so your Go Live session always has an active viewer.

---

## Quick Start

### Prerequisites
- **Python 3.10+**
- **pip**

### Installation

```bash
git clone https://github.com/siloneedsleep/autobadge.git
cd autobadge
pip install -r requirements.txt
```

> **Note:** `imageio-ffmpeg` is included in `requirements.txt`, so you do not need to manually install FFmpeg or configure system `PATH`.

---

## Usage

### 1. Live Streamer (`stream.py`)

```bash
python stream.py
```

Interactive menu options:
1. **Start Live Stream** — Joins a voice channel, creates a Go Live stream (Opcode 18), connects to `stream_rtc`, and broadcasts `assets/video.mp4`.
2. **Inspect Discord Profile & Badges** — Displays your account info and current badges.
3. **Configure Alt Viewer Token** — Adds an optional alt account that automatically joins/watches your stream.
4. **Refresh Auth** — Updates token & cookie state.
5. **Reset Main / Alt Token** — Clears or replaces stored credentials in local `session.json`.

> **Requirements for Discord to count streaming hours:**
> 1. **At least 1 viewer must be in the voice channel** (an alt account via Option `3`, or a friend). Streaming alone in an empty channel does not accumulate hours.
> 2. **Personalization must be enabled** in Discord: `User Settings → Data & Privacy → Use data to personalize my Discord experience` = **ON**.

### 2. Game Time & Variety (`games.py`)

```bash
python games.py
```

Interactive menu options:
1. **Claim Games** — Logs playtime across Discord's detectable game catalog.
2. **Inspect Discord Profile & Badges** — Checks your current profile badges.
3. **Refresh Credentials & Cookie** — Re-authenticates your session.
4. **Configure Executable Fingerprint** — Sets local Discord executable metadata (Windows).

---

## Project Structure

```text
autobadge/
├── stream.py            # Headless Gateway + Voice/Stream RTC (v8/v9) + DAVE E2EE + FFmpeg pump
├── games.py             # Game Time & Game Variety telemetry engine
├── requirements.txt     # Python dependencies (cryptography, dave.py, imageio-ffmpeg)
├── README.md            # Documentation (Vietnamese)
├── README.en.md         # Documentation (English)
├── assets/
│   ├── video.mp4        # Loopable source video for Go Live broadcast
│   ├── risk_games.svg   # Risk indicator badge for games.py
│   └── risk_stream.svg  # Risk indicator badge for stream.py
├── .github/workflows/
│   └── scorecard.yml    # OpenSSF Scorecard security workflow
├── .gitignore           # Excludes session.json, __pycache__, and local secrets
└── LICENSE              # GNU GPL v3.0 License
```

> **Security:** Local credentials are stored in `session.json`, which is ignored by `.gitignore`. Never share or commit your `session.json` or Discord tokens.

---

## Troubleshooting

| Issue | Cause & Fix |
| :--- | :--- |
| `ws connect failed: handshake rejected: HTTP/1.1 404 Not Found` | Caused by deprecated Voice Gateway `v=7` endpoints. Fixed in this repo via automatic `v=8` → `v=9` → `v=7` negotiation and `urlsplit` endpoint parsing. |
| `failed to start ffmpeg pump: [WinError 2]` | FFmpeg was missing from `PATH`. Run `pip install -r requirements.txt` to install `imageio-ffmpeg` (auto-detected by `stream.py`). |
| Stream hours not increasing | Make sure at least 1 other user/alt is in the voice channel and **Personalization** is enabled in Discord Data & Privacy settings. |

---

## Disclaimer

This project is provided for **educational and research purposes only**. Automating user accounts (self-botting) and spoofing client telemetry violates [Discord's Terms of Service](https://discord.com/terms) and may result in account warnings, restrictions, or termination. Use at your own risk.
