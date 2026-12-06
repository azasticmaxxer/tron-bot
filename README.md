# TRON BOT

Single-file autonomous workspace agent (`index.html`) inspired by Antigravity — featuring Light Executive & TRON Dark modes, live execution steps, workspace file editing, sandboxed JS execution, HTML artifact previews, and Web Serial ESP32 LCD integration.

## Live Demo
Open on GitHub Pages (HTTPS enables `Open Folder` and `ESP32 LCD` Web Serial):
`https://azasticmaxxer.github.io/tron-bot/`

## Built-in Agent Tools
- `update_steps` — Live task checklist & progress counter
- `list_files`, `read_file`, `write_file`, `edit_file`, `search_files` — Local folder access via Chrome File System Access API
- `create_artifact` — Live HTML / Code / Markdown preview pane
- `run_js` — Sandboxed JavaScript execution iframe
- `fetch_url` — Public URL/API fetcher
- `send_to_esp32` — Push 16x2 frames to ESP32 via Web Serial

## Local Run
```bash
python3 -m http.server 8090 -d .
```
Open `http://localhost:8090`, paste your Gemini API key, and assign a task.
