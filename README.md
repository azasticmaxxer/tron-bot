# TRON BOT

A single-file autonomous AI coding and workspace agent (`index.html`) that runs directly in your browser — plan tasks, read/search/edit local project files, run JavaScript checks, fetch APIs, and preview live code or HTML artifacts.

## Live App
Open directly on GitHub Pages (HTTPS enables local folder access via **Open Folder**):
`https://azasticmaxxer.github.io/tron-bot/`

## Download & Run Locally
Download `index.html` or `tron-bot-v1.0.0.zip` from [**Releases**](https://github.com/azasticmaxxer/tron-bot/releases/latest) and run:
```bash
python3 -m http.server 8090
```
Open `http://localhost:8090`, paste your Gemini API key from `aistudio.google.com`, click **Open Folder** to mount a project, and start assigning tasks.

## Built-in Agent Tools
- `update_steps` — Live multi-step execution plan
- `list_files`, `read_file`, `search_files` — Inspect local project files
- `write_file`, `edit_file` — Create and edit project files directly
- `create_artifact` — Render live HTML (`Preview`/`Source`), Code, or Markdown artifacts
- `run_js` — Run sandboxed JavaScript checks/scripts
- `fetch_url` — Query public JSON APIs and web endpoints
