# Neo

Neo is a self-hosted personal agent that can hold a conversation and work with the things you save: reminders, tasks, notes, links, and preferences. It uses a model to decide when to call a tool, checks the result, and continues the conversation. Actions that change data or reach outside the workspace go through explicit permissions and, when required, approval.

The project is under active development. Neo is useful as a local workspace today, but it is not a general-purpose computer operator or a replacement for a password manager.

[Get started](docs/setup.md) · [How Neo works](docs/how-neo-works.md) · [Configuration](docs/configuration.md) · [Troubleshooting](docs/troubleshooting.md)

## What works today

| Area | Current behavior |
| --- | --- |
| Chat | Saved conversations, titles, and a web interface that works on desktop and mobile browsers. |
| Memory | Separate owner facts and preferences, extracted from selected conversations and shown in the sidebar. Acknowledging something in chat does not guarantee it was saved. |
| Organizer | PostgreSQL-backed notes, links, diary entries, collections, and task lists. Search uses text matching and optional local embeddings for fuzzy recall. |
| Reminders | Persistent scheduled jobs and in-app delivery. The background worker handles due jobs and memory retries. |
| Research | Public web search, link previews, and optional rendered-page reading for JavaScript-heavy sites. |
| Voice | Browser speech input and spoken replies where the browser supports them. |
| Models | Ollama, Groq, Cerebras, OpenRouter, and custom OpenAI-compatible endpoints. |

Neo can also search accessible Discord server messages through an official bot, search an authorized Telegram account, and export Organizer content as Markdown for Obsidian. These connections need their own setup; adding credentials does not grant Neo unlimited access to an account.

Discord user-token self-bots are not supported. Email, desktop control, image understanding, and MCP server connections are not available yet. See [configuration](docs/configuration.md) for the current integration boundaries.

## Try it locally

You need Python 3.11 or newer, PostgreSQL for the full workspace, and one configured model provider. On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[api,production,dev]"
Copy-Item .env.example .env
```

Set `DATABASE_URL` and your model credentials in the ignored `.env` file, then start the gateway:

```powershell
.\.venv\Scripts\python.exe -m apps.api.run
```

Open <http://127.0.0.1:8000>. In another terminal, start the worker for background memory retries and scheduled-job processing:

```powershell
.\.venv\Scripts\python.exe -m apps.worker.main
```

For an example `.env`, provider choices, optional dependencies, and the one-command development dashboard, follow the [setup guide](docs/setup.md). SQLite can run the basic gateway, but the Organizer and its search require PostgreSQL.

## How it fits together

```text
Web chat / browser voice
          |
          v
     FastAPI gateway -- session and owner context
          |
          v
     model + bounded tool loop -- permissions / approvals
          |                         |
          v                         v
  research and integrations   PostgreSQL workspace
                                    |
                                    v
                            background worker
```

The model can request tools, but the gateway decides which tools exist and whether an action may run. PostgreSQL holds durable sessions, memory, Organizer records, and scheduled jobs. Exact records are read from structured data; embeddings help find related notes and links, not authorize actions or invent facts. [How Neo works](docs/how-neo-works.md) explains the agent loop, memory capture, and worker responsibilities.

## Safety and scope

Neo is intended for one owner's workspace. Keep `.env`, database backups, and Telegram session files private. Do not store passwords, seed phrases, API keys, or other credentials in chat memory or Organizer notes. An exposed web gateway needs owner authentication and a trusted access path; a temporary public tunnel is not a security boundary.

Read the [security notes](docs/security.md) before connecting external services or making Neo reachable from another device. The [integration guide](docs/adding-an-integration.md) covers new tool boundaries.

## Development

```powershell
.\.venv\Scripts\python.exe -m pytest tests -q
.\.venv\Scripts\ruff.exe check --select F src apps tests
```

Windows is the current primary development target. The [architecture notes](docs/architecture.md), [API](apps/api/README.md), and [worker](apps/worker/README.md) provide more detail.
