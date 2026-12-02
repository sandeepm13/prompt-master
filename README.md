<div align="center">

<img src="msix/store_assets/app_tile_300x300.png" alt="dotix logo" width="110" />

# dotix.

**System-wide, context-aware prompt rewriting across every Windows text box.**

[![Latest Release](https://img.shields.io/badge/release-v2.1.3-7c3aed?style=flat-square)](https://github.com/sandeepm13/prompt-master/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20(x64)-0ea5e9?style=flat-square)](https://dotix.vercel.app)
[![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-10b981?style=flat-square)](LICENSE)
[![Website](https://img.shields.io/badge/website-dotix.vercel.app-a855f7?style=flat-square)](https://dotix.vercel.app)

[Website](https://dotix.vercel.app) · [Download Installer (.exe)](https://dotix.vercel.app/api/download) · [GitHub Releases](https://github.com/sandeepm13/prompt-master/releases) · [Privacy Policy](https://dotix.vercel.app/privacy.html)

</div>

---

## Overview

**dotix** is a lightweight native Windows utility (formerly *Master Prompt*) that transforms rough, rushed, or voice-dictated drafts into clear, technically accurate prompts **directly inside whatever text box you are typing in**—whether that is Claude, ChatGPT, Gemini, an IDE assistant (VS Code, Cursor, Windsurf, Antigravity), Slack, WhatsApp, or a browser search bar.

No copy-pasting between tabs. No prompt bloat. No cloud middleman.

---

## The Problem vs. Our Solution

### The Problem
1. **Context switching kills momentum:** Writing rough thoughts in an IDE or chat box, copying them to another window to polish, and pasting back breaks flow.
2. **Dictation & fast typing create noisy drafts:** Missing punctuation, typos, filler phrases, and mixed wording lead to weaker LLM responses.
3. **Generic prompt "enhancers" over-engineer:** Most tools turn a 2-line question into a 30-line checklist full of requirements, technologies, and file paths you never asked for.
4. **Desktop clipboard & privacy risks:** Naive automation scripts overwrite your clipboard history or route your text through third-party proxy servers.

### Our Solution
- **In-Place Rewriting via Floating Dot or Global Hotkey (`Ctrl+Alt+P`):** Click the translucent floating dot (or hit the global shortcut) to replace your draft in-place, with a one-click **Undo** pill that stays visible until you send the message.
- **Strict Scope Preservation:** dotix fixes grammar, clarity, and technical precision without inventing unrequested deliverables, tools, or constraints.
- **Atomic Clipboard Preservation:** Pre-existing clipboard contents are backed up and restored automatically after paste (`Ctrl+A` &rarr; `Ctrl+C` &rarr; LLM &rarr; `Ctrl+V` &rarr; restore).
- **Layered, Privacy-Safe Context:** Only minimal relevant signals (active app/domain, recent visible AI chat messages, or active coding session topic when writing follow-ups) are sent—with secrets automatically scrubbed as `[REDACTED]` and source code never read.
- **Zero Intermediary Backend (BYOK):** Your device talks directly to your own configured AI provider (**Groq, Google Gemini, OpenAI, OpenRouter, Anthropic**, or a local **Ollama** instance).

---

## Before & After (Developer Coding Example)

dotix preserves your exact intent, stack, and constraints while turning messy drafts into clean engineering prompts:

### Example 1 — Backend Concurrency & Debugging (`coding` style)

**Before (raw developer draft):**
```text
hey my fast api backend for auth is giveing 500 error sometime when alot of user login same time i think its postgres pool or async session not close properly check why this hapening and fix it without break existing jwt token flow
```

**After (dotix enhanced):**
```text
Context:
I have a FastAPI authentication service backed by PostgreSQL using async database sessions and a JWT token flow.

Task:
Diagnose and fix intermittent HTTP 500 errors occurring under concurrent login traffic, likely caused by connection pool exhaustion or improperly closed async sessions.

Requirements:
- Identify the root cause in the async session lifecycle or database connection pool configuration under concurrency.
- Provide the corrected implementation for session handling and pool settings.
- Preserve the existing JWT token generation and validation behavior without breaking changes.
```

---

## Product Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="msix/store_assets/Screenshot%202026-11-23%20213716.png" alt="dotix context popup over Claude" />
      <br />
      <sub><b>1. Context-Aware Confirmation</b> — Detects <code>claude.ai</code> and visible chat context before rewriting</sub>
    </td>
    <td width="50%" align="center">
      <img src="msix/store_assets/Screenshot%202026-11-23%20213416.png" alt="dotix regenerating pill animation" />
      <br />
      <sub><b>2. In-Place Regeneration</b> — Non-blocking spinner & glass status pill while rewriting</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="msix/store_assets/Screenshot%202026-11-23%20213910.png" alt="Rough draft in IDE before rewrite" />
      <br />
      <sub><b>3. IDE Draft (Before)</b> — Messy draft inside Antigravity IDE triggering regeneration</sub>
    </td>
    <td width="50%" align="center">
      <img src="msix/store_assets/Screenshot%202026-11-23%20213952.png" alt="Clean rewritten prompt in IDE" />
      <br />
      <sub><b>4. IDE Prompt (After)</b> — Clean, grammatically accurate text pasted directly in-place</sub>
    </td>
  </tr>
</table>

---

## Quick Start (End Users)

1. **Download:** Grab the latest Windows installer ([`dotix-Setup-2.1.3.exe`](https://github.com/sandeepm13/prompt-master/releases/latest)) from **[dotix.vercel.app](https://dotix.vercel.app)** or **[GitHub Releases](https://github.com/sandeepm13/prompt-master/releases)**.
2. **Install:** Run the installer (per-user install into `%LOCALAPPDATA%\Programs\dotix`; no administrator privileges required).
3. **Add an API Key:** On first launch, paste a key from Groq (`gsk_...`), Gemini (`AIza...`), OpenRouter (`sk-or-...`), Anthropic (`sk-ant-...`), or OpenAI (`sk-...`). dotix auto-detects the provider, verifies the key, and saves it locally in `%APPDATA%\MasterPrompt\config.toml`.
4. **Use Anywhere:**
   - Click inside any text box, type a rough prompt, click the floating purple dot, and click **Regenerate** — **or** press **`Ctrl+Alt+P`** to rewrite immediately.
   - Click **Undo** next to the dot anytime before sending to restore your original draft.

> **Tray Controls:** Right-click the purple **dotix** icon in your Windows system tray for **`API keys…`** and **`Quit`**.

---

## Developer Setup & Running from Source

### Prerequisites
- **OS:** Windows 10 (build 19041+) or Windows 11 (x64)
  *(Note: `--check`, `--test`, and unit tests can also run on Linux/macOS.)*
- **Python:** 3.11 or newer (with `tkinter` included in the standard Python installer)
- **Dependencies:** Only [`pystray>=0.19`](requirements.txt) and [`Pillow>=10.0`](requirements.txt) — HTTP, Win32 APIs, COM UI Automation, TOML parsing, and UI run purely on Python's standard library + `ctypes`.

### 1. Clone & Set Up Virtual Environment

```powershell
git clone https://github.com/sandeepm13/prompt-master.git
cd prompt-master

python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 2. Configure Locally

Copy the template config and set either an API key or environment variable:

```powershell
copy config.example.toml config.toml
```

Or pass an environment variable (recommended during development):

```powershell
$env:GROQ_API_KEY = "gsk_your_key_here"
# or $env:GEMINI_API_KEY = "AIza_your_key_here"
```

### 3. Verify & Run

```powershell
# 1. Validate config.toml and check configured providers
.\.venv\Scripts\python.exe -m master_prompt --check

# 2. Test prompt rewriting from the terminal (without launching the GUI)
.\.venv\Scripts\python.exe -m master_prompt --test "fix auth bug in fastapi postgres pool" --style coding --kind ide

# 3. Launch the desktop app (visible console logs)
.\run-debug.bat
# Or via Python directly:
.\.venv\Scripts\python.exe -m master_prompt

# 4. Launch silently in background (system tray)
.\run.bat
```

### 4. Run Automated Tests

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

---

## Architecture & Repository Layout

### Execution Pipeline

```text
  Active Window / Caret Focus (Win32 + UI Automation)
         │
         ▼
  Layered Context Discovery (context.py + focus.py)
   ├─ App / Browser Domain / IDE Workspace
   ├─ Visible AI Chat Messages or Recent Coding Agent Session
   └─ Project Stack & README Summary (docs/feature tasks only)
         │
         ▼
  Atomic Clipboard Read & Safe Backup (box.py + winapi.py)
         │
         ▼
  BYOK LLM Gateway (llm.py — sequential provider fallback)
         │
         ▼
  In-Place Paste + Restore Original Clipboard + 1s UIA Undo Watcher
```

### Project Structure

```text
prompt-master/
├── master_prompt/               # Core Python application package
│   ├── __main__.py              # CLI (--check, --test) & single-instance Win32 launcher
│   ├── app.py                   # Main event loop, worker threads, rewrite & undo orchestration
│   ├── winapi.py                # Win32 GDI, UpdateLayeredWindow, DPI, Mutex, Clipboard & UIA COM
│   ├── glass.py                 # Pillow glassmorphic orb, glow & alpha-blended sprite rendering
│   ├── motion.py                # Physics/easing engine for dot drag, hover & ripple animations
│   ├── ui.py                    # Tkinter overlays: FloatDot, ConfirmPopup, KeySetupWindow, Toast
│   ├── box.py                   # Safe clipboard capture/paste & undo verification helpers
│   ├── context.py               # Context layers (IDE sessions, browser domain, chat UIA, notes)
│   ├── focus.py                 # Cursor-in-code guard & active agent detection
│   ├── hotkey.py                # System-wide RegisterHotKey parser & Win32 message listener
│   ├── llm.py                   # Zero-dependency urllib OpenAI-compatible multi-provider client
│   ├── prompts.py               # System prompts & built-in styles (enhance, coding, concise, detailed)
│   ├── config.py                # TOML loader, provider key auto-detection & config writer
│   └── tray.py                  # System tray icon & menu (API keys…, Quit)
├── website/                     # Vercel landing page & serverless download/count API
│   ├── index.html               # Interactive hero page with cursor-tracking background video
│   ├── footer-scrub.mp4         # Cursor-scrubbed WebM/MP4 background animation asset
│   ├── privacy.html             # Hosted Privacy Policy page (dotix.vercel.app/privacy.html)
│   ├── script.js                # Gaze-tracking video scrubber & live /api/count fetcher
│   └── api/
│       ├── download.js          # Dynamic 302 redirect to latest GitHub Release .exe asset
│       └── count.js             # Aggregates GitHub Releases asset download counts
├── msix/                        # Microsoft Store MSIX packaging & visual assets
│   ├── AppxManifest.xml         # Desktop Bridge (runFullTrust) Store manifest
│   └── store_assets/            # Store tile & authentic desktop capture screenshots
├── tests/                       # Cross-platform pytest unit test suite (77 tests)
├── build_release.py             # End-to-end build pipeline (PyInstaller -> Inno Setup -> MSIX)
├── installer.iss                # Inno Setup Win32 per-user installer script
├── MasterPrompt.spec            # PyInstaller bundle specification
├── config.example.toml          # Reference configuration template
├── PRIVACY.md                   # Repository Privacy Policy
└── LICENSE                      # MIT License
```

---

## Building Distributables (`.exe` & `.msix`)

Requires **PyInstaller** (`.venv`), **Inno Setup 6** (`ISCC.exe`), and **Windows 10/11 SDK** (`makeappx.exe`, `signtool.exe`):

```powershell
# Run full automated build pipeline (PyInstaller -> Inno Setup .exe -> Signed .msix -> website sync)
.\build-exe.bat
# Or directly:
.\.venv\Scripts\python.exe build_release.py
```

Outputs are generated in `dist/`:
- `dist/dotix-Setup-<version>.exe` — Win32 per-user installer for GitHub Releases & website downloads
- `dist/dotix-<version>.msix` — Digitally signed Desktop Bridge package for Microsoft Store submission

---

## Configuration Reference

| Key | Default | Description |
| --- | --- | --- |
| `behavior.default_style` | `"enhance"` | Built-in style (`enhance`, `coding`, `concise`, `detailed`) or a custom `[styles.<name>]` key |
| `behavior.timeout_seconds` | `30` | Request timeout per provider before falling back to the next configured provider |
| `behavior.paste_restore_delay_ms` | `600` | Delay after pasting before restoring your original clipboard |
| `behavior.read_chat_messages` | `true` | Enables reading visible AI chat context above the input box (`[REDACTED]` secret scrubbing active) |
| `hotkeys.regenerate` | `"ctrl+alt+p"` | Global shortcut (`ctrl`, `alt`, `shift`, `win` + key). Set to `""` to disable |
| `apps.blocked` | Terminals (`cmd`, `pwsh`, `wsl`, …) | Executables ignored to avoid interfering with `Ctrl+C` |

### Auto-Detected Providers

When you paste an API key into **API keys…**, dotix detects the service automatically by prefix:

| Prefix | Provider | Default Model |
| --- | --- | --- |
| `gsk_` | Groq | `openai/gpt-oss-120b` |
| `AIza` | Google Gemini | `gemini-3.5-flash` |
| `sk-or-` | OpenRouter | `openai/gpt-4o-mini` |
| `sk-ant-` | Anthropic | `claude-sonnet-4-5` |
| `sk-` | OpenAI | `gpt-4o-mini` |
| *Local (`localhost:11434`)* | Ollama | `llama3.2` (no API key required) |

---

## Website & Download Sync

The landing page at **[dotix.vercel.app](https://dotix.vercel.app)** (`website/`) features:
- **Interactive Cursor-Tracked Animation:** Desktop browsers scrub [`website/footer-scrub.mp4`](website/footer-scrub.mp4) in real time based on pointer angle (`gazeFrames` in [`website/script.js`](website/script.js)), with graceful autoplay fallback on mobile/iOS.
- **Zero-Config Dynamic Releases:** [`website/api/download.js`](website/api/download.js) queries GitHub's `/releases/latest` endpoint and redirects users directly to the newest `.exe` installer.
- **Cross-Device Synchronized Counter:** [`website/api/count.js`](website/api/count.js) fetches live asset download totals directly from GitHub Releases without local browser storage drift.

---

## Contributors

| Contributor | Role & Contributions |
| --- | --- |
| **Dharma Teja** | Release Engineering, MSIX / Microsoft Store Packaging & Compliance, Glassmorphic UI & Rebranding (`dotix`), Website & Sync APIs |
| **[Sandeep Mopuri](https://github.com/sandeepm13)** | Core Application Architecture, Win32 & UI Automation Integration, Layered Context Engine, LLM Gateway & Prompt Pipeline |

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
