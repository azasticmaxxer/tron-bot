<div align="center">

# TRON BOT

### A Single-File Autonomous AI Coding & Workspace Agent in Your Browser

[![Live App](https://img.shields.io/badge/LIVE_DEMO-OPEN_TRON_BOT-0284c7?style=for-the-badge)](https://azasticmaxxer.github.io/tron-bot/)
[![Download Release](https://img.shields.io/badge/DOWNLOAD-v1.0.0_SINGLE_FILE-059669?style=for-the-badge)](https://github.com/azasticmaxxer/tron-bot/releases/latest)
[![Zero Backend](https://img.shields.io/badge/BACKEND-NONE_(100%25_CLIENT_SIDE)-4f46e5?style=for-the-badge)](#privacy--security)
[![License: MIT](https://img.shields.io/badge/LICENSE-MIT-334155?style=for-the-badge)](LICENSE)

**Zero install. Zero Node/Python dependencies. One HTML file.**  
Plan tasks, read & edit real files on your computer, analyze images/PDFs/code, run sandboxed JavaScript, and preview live HTML apps — right inside Chrome or Edge.

</div>

---

## Why TRON BOT?

Most AI chat interfaces only give you text you have to copy-paste by hand. Heavy desktop/CLI coding agents require terminal setup, package managers, and API billing infrastructure.

**TRON BOT** packs an autonomous multi-step agent loop into **one self-contained `index.html` file** (~57 KB):

| Feature | TRON BOT | Standard Web Chat | Heavy CLI / IDE Agents |
| :--- | :---: | :---: | :---: |
| **Setup Time** | **0 sec** (open URL or HTML file) | Login required | Install Node/Python/CLI + config |
| **Reads & Edits Real Local Files** | **Yes** (`Open Folder` API) | Manual upload only | Yes |
| **Live Multi-Step Plan & Tool Trace** | **Yes** (visible step checklist) | No | Yes |
| **Live HTML / Code Artifact Preview** | **Yes** (`Preview` / `Source` toggle) | Limited | Separate browser needed |
| **Image, PDF & Text/Code Upload** | **Yes** (video blocked for speed) | Yes | Varies |
| **Saved Previous Chats** | **Yes** (`Chats` drawer in browser) | Cloud-stored | Local logs |
| **Backend Server / Account Required** | **No** (100% local browser) | Yes (cloud account) | Local daemon |

---

## Quick Start for Beginners (Takes 60 Seconds)

### Option 1: Use Online (Recommended)
1. Open **[https://azasticmaxxer.github.io/tron-bot/](https://azasticmaxxer.github.io/tron-bot/)** in **Google Chrome** or **Microsoft Edge**.
2. Get a free Gemini API key at **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)** and paste it in the top bar.
3. *(Optional)* Click **Sync Models** to load all models enabled for your key (defaults to **`gemini-3.5-flash-lite`**).
4. Type any request and press **Enter**!

### Option 2: Download & Run Locally
1. Download **`index.html`** (or `tron-bot-v1.0.0.zip`) from [**Releases**](https://github.com/azasticmaxxer/tron-bot/releases/latest).
2. Run a local static server (required by Chrome for `Open Folder` file access):
   ```bash
   python3 -m http.server 8090
   ```
3. Visit `http://localhost:8090`.

---

## What Can You Use It For?

- **Code & Debug Local Projects:** Click **Open Folder**, pick any project directory, and tell TRON BOT *"Find bugs in `app.js` and fix them"* or *"Add dark mode to `index.html`"*.
- **Build Instant Prototypes:** Ask *"Build a responsive pricing page / calculator / dashboard"* — TRON BOT writes it and renders a live interactive preview in the **Artifact** tab (`Download` in 1 click).
- **Analyze Screenshots, Docs & Data:** Click **`+ Attach`** to upload **images, PDFs, CSVs, logs, or code files** and ask questions, extract tables, or debug UI screenshots.
- **Fetch Live Public APIs & Verify Logic:** Pulls JSON from public APIs (like GitHub or Wikipedia) and tests JavaScript logic safely inside an isolated iframe.

---

## Built-in Agent Tools (22 Tools)

| Tool | What It Does |
| :--- | :--- |
| `update_steps` | Displays a live task checklist (`pending` → `in_progress` → `done`) above the chat |
| `list_files`, `read_file`, `search_files` | Inspects & searches files inside your mounted workspace folder |
| `write_file`, `edit_file`, `delete_file`, `rename_file` | Full local workspace file management |
| `diff_preview` | Renders a color-coded green/red line diff in the Artifact pane |
| `create_artifact` | Renders live HTML (`Preview` / `Source`), Markdown, or code in the right pane |
| `generate_qr`, `generate_barcode`, `scan_code` | Generates scannable QR codes & barcodes (`CODE128`/`EAN13`) and decodes uploaded QR/barcode images |
| `run_js` | Executes JavaScript safely in a sandboxed iframe and returns `console.log` / output |
| `search_web` | Searches **GitHub**, **npm**, **PyPI**, and **Wikipedia** live |
| `fetch_url` | Fetches public CORS-enabled URLs and JSON APIs |
| `save_memory`, `read_memory` | Persistent `localStorage` notes remembered across `+ New Chat` sessions |
| `export_zip` | Bundles generated multi-file projects into a 1-click `.zip` download |
| `github_api` | Lists repos, reads/writes repo files, creates issues/gists via your GitHub token |
| `gmail_api` | Reads, searches, or sends emails via your Gmail OAuth token |
| `send_webhook` | Posts updates directly to your Discord or Slack webhook |

---

## UI Controls & Shortcuts

- **`Chats` / `+ New Chat`:** Previous conversations auto-save locally in your browser (`localStorage`). Switch or delete anytime.
- **`✕ Close` / `Show Panel`:** Collapse the Workspace/Artifact panel for full-screen chat focus.
- **`Light Mode` / `TRON Dark`:** Switch between Executive Light and Neon TRON Dark themes.
- **`Export`:** Download the full conversation and tool trace as JSON.
- **Shortcuts:** `Enter` to send · `Shift + Enter` for newline · `↑ / ↓` for prompt history · **`Stop`** to abort mid-run.

---

## Privacy & Security

- **No backend, no tracking, no accounts:** Everything runs inside your browser tab.
- **Your API key stays on your device:** Stored strictly in `localStorage` and sent only to Google's official `generativelanguage.googleapis.com` endpoint.
- **Explicit folder permission:** Browser File System Access API only lets TRON BOT touch the specific folder you choose in **Open Folder**.

---

<div align="center">
Made by <a href="https://github.com/azasticmaxxer">azasticmaxxer</a> · Released under the <a href="LICENSE">MIT License</a>
</div>
