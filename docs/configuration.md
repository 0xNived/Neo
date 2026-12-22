# Configuration

Copy `.env.example` to `.env` and edit the copy. Neo reads these values when a process starts, so restart the API and worker after changes. `.env` is ignored by Git; it must remain private.

## Model provider

Set `LLM_PROVIDER` to one active provider. `LLM_MODEL`, when non-empty, overrides that provider's model variable. A model must support Neo's chat/tool protocol well enough to choose tools and use their results; a small local model may answer ordinary chat but fail at tool use.

| Provider | Set these values |
| --- | --- |
| Ollama | `LLM_PROVIDER=ollama`, `OLLAMA_BASE_URL`, `OLLAMA_MODEL` |
| Groq | `LLM_PROVIDER=groq`, `GROQ_API_KEY`, `GROQ_MODEL` |
| Cerebras | `LLM_PROVIDER=cerebras`, `CEREBRAS_API_KEY`, `CEREBRAS_MODEL` |
| OpenRouter | `LLM_PROVIDER=openrouter`, `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` |
| Compatible API | `LLM_PROVIDER=openai_compatible`, `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL` |

For a custom compatible endpoint, `LLM_BASE_URL` can be the API base ending in `/v1` or the full `/v1/chat/completions` URL. `LLM_REASONING_EFFORT` is optional and only useful for providers that accept it; start with it blank if requests fail. `MAX_TOOL_ROUNDS` bounds each agent turn.

```dotenv
LLM_PROVIDER=openai_compatible
LLM_BASE_URL=https://provider.example/v1
LLM_API_KEY=your_key_here
LLM_MODEL=provider-model-id
```

Do not copy another service's claimed model limits into Neo's configuration. The endpoint and model name must be real for your account; a wrong name typically returns HTTP 404, and quota or rate limits have their own provider errors.

## Workspace

`DATABASE_URL` selects PostgreSQL and enables the full Organizer. Without it, Neo falls back to `NEO_DATABASE_PATH` for basic sessions, memory, and reminders; Organizer endpoints are unavailable. `NEO_OWNER_NAME` is the single owner identifier and `NEO_OWNER_TIMEZONE` controls local time interpretation. `NEO_MEMORY_TTL_DAYS` configures memory retention. Treat a database backup as private data.

`NEO_OWNER_API_KEY` protects the web API when set. Configure it before making the gateway reachable outside localhost. `ALLOW_EXTERNAL_WRITES=false` is the conservative default; changing it does not remove all action-level checks. `NEO_ENV=development` may expose detailed diagnostics, so do not use it for an internet-facing deployment.

## Integrations

| Connection | Current scope and setup |
| --- | --- |
| Discord | Official bot only. Set `DISCORD_MODE=bot`, `DISCORD_BOT_TOKEN`, and optionally `DISCORD_ALLOWED_GUILD_IDS`. No user-token automation. |
| Telegram | Set `TELEGRAM_API_ID` and `TELEGRAM_API_HASH`, then complete an interactive first sign-in. Protect `TELEGRAM_SESSION_PATH` as a credential. |
| Public browser | Install the `browser` extra and Chromium, then set `NEO_BROWSER_ENABLED=true`. `NEO_BROWSER_HEADLESS` and `NEO_BROWSER_TIMEOUT_SECONDS` tune it. |
| Obsidian | Set `OBSIDIAN_VAULT_PATH`, then call the Organizer export endpoint. This is a Markdown export, not two-way sync. |
| Voice | Browser speech uses browser support. Python voice packages are optional experiments, not required for web chat. |

The settings catalog can report that credentials are present without proving that the remote account signed in successfully. Email, image understanding, desktop actions, and MCP server registration remain future work. `VISION_*` variables reserve configuration but do not make image uploads work yet.

See [setup](setup.md) for installation and [security](security.md) before enabling remote access.
