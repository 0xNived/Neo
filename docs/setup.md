# Set up Neo

This guide uses Windows PowerShell, the project's primary development environment. Run commands from the repository root. Neo needs Python 3.11+, PostgreSQL for the full Organizer, and a reachable chat model.

## Install

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -e ".[api,production,dev]"
Copy-Item .env.example .env
```

Edit `.env` locally. At minimum, set a PostgreSQL connection and one model provider. For example:

```dotenv
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@127.0.0.1:5432/neo
NEO_OWNER_NAME=YourName
NEO_OWNER_TIMEZONE=Asia/Calcutta

LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://127.0.0.1:11434
OLLAMA_MODEL=your-installed-chat-model
```

Create the `neo` database in PostgreSQL before starting the gateway. If you choose Ollama, install and pull the model named in `OLLAMA_MODEL`; the name in `.env` must match an installed model. For a cloud provider, use the variables in [configuration](configuration.md) instead. Never commit `.env`.

## Run

Start the API in one terminal:

```powershell
.\.venv\Scripts\python.exe -m apps.api.run
```

Open <http://127.0.0.1:8000>. Start the background worker in a second terminal:

```powershell
.\.venv\Scripts\python.exe -m apps.worker.main
```

The API serves chat and the web interface and also checks due reminders. The worker independently processes due jobs and, with a configured API-backed extractor, retries memory candidates. It normally stays quiet while idle. For development auto-reload, set `$env:NEO_RELOAD = "true"` before launching the API; leave it off for ordinary use.

### One terminal with two process views

If you have Node.js, install `mprocs` once and use the included dashboard:

```powershell
npm install --global mprocs
.\.venv\Scripts\python.exe start.py
```

The dashboard starts both services. Select `api` or `worker` with the arrow keys to view its output. `start.py` needs `mprocs` on your `PATH`; without it, use the two commands above.

## Optional browser and voice dependencies

Neo's lightweight public-page fetcher works without a browser. For pages that render content in JavaScript:

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[browser]"
.\.venv\Scripts\python.exe -m playwright install chromium
```

Then set `NEO_BROWSER_ENABLED=true` in `.env` and restart the API. This browser uses an isolated profile. It does not carry your signed-in sessions or see account- or delivery-specific product availability.

The web microphone uses browser speech support; it does not require Neo's Python `voice` extra. Local Python speech experiments live under `apps/voice` and need `pip install -e ".[voice]"`. Browser microphone access normally requires localhost or HTTPS.

## Access from a phone

The web UI is responsive, but the phone must reach the gateway. For a temporary test, run `cloudflared tunnel --url http://127.0.0.1:8000` and open the printed URL. Quick-tunnel addresses change. Set `NEO_OWNER_API_KEY` and review [security](security.md) before exposing the gateway; use a trusted authenticated path for regular access.

## Verify

Ask Neo a short question, then create a reminder and confirm it appears in the Actions panel. If a model call fails, open the technical details in chat and use [troubleshooting](troubleshooting.md). Run the test suite with:

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```
