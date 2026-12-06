# TRON BOT

Single-file autonomous workspace agent (`index.html`) inspired by Antigravity — featuring Light Executive & TRON Dark modes, live execution steps, workspace file editing, sandboxed JS execution, HTML artifact previews, and Web Serial ESP32 LCD integration.

## Live App (Recommended)
Open directly over HTTPS (enables **Open Folder** and **ESP32 LCD** Web Serial):
`https://azasticmaxxer.github.io/tron-bot/`

## Easy Download (GitHub Releases)
Download `index.html` or `tron-bot-v1.0.0.zip` from the [**Releases**](https://github.com/azasticmaxxer/tron-bot/releases/latest) page and serve locally:
```bash
python3 -m http.server 8090
```
Then open `http://localhost:8090`, paste your Gemini API key from `aistudio.google.com`, and click **Sync Models** (defaults to `gemini-3.5-flash-lite`).

## Built-in Agent Tools (10 Tools)
- `update_steps` — Live task checklist & progress counter
- `list_files`, `read_file`, `write_file`, `edit_file`, `search_files` — Local folder access via Chrome File System Access API
- `create_artifact` — Live HTML (`Preview`/`Source` toggle), Code, and Markdown pane
- `run_js` — Sandboxed JavaScript execution iframe
- `fetch_url` — Public URL/API fetcher
- `send_to_esp32` — Push 16x2 frames to ESP32 via Web Serial
