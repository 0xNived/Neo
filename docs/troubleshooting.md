# Troubleshooting

Start with the API terminal and the error's **Technical details** panel in chat. Copy the status code and message, but remove tokens, private URLs, and personal data before sharing a log. A model-provider error is not the same as a Neo tool failure.

| Symptom | What to check |
| --- | --- |
| Page does not load | Confirm `apps.api.run` is still running. Check `http://127.0.0.1:8000/v1/status` locally, with the owner key if authentication is enabled. |
| Provider HTTP 404 | Check `LLM_BASE_URL`, `LLM_MODEL`, and that the model is actually available at that endpoint. For Ollama, compare with `ollama list`. |
| Provider HTTP 401 or 403 | Check the active provider and credential. An inactive provider's key does not apply to the selected one. |
| Provider HTTP 429 | Check the provider's response and retry information. This is a provider quota or rate response, not proof that Neo's database failed. |
| Provider timeout or 5xx | Check network reachability and the provider's status. Try a smaller request or another configured provider; do not assume the action completed. |
| Organizer is unavailable | Set `DATABASE_URL`, confirm PostgreSQL is running and the database exists, then restart Neo. SQLite is only a basic fallback. |
| Neo says it saved something but the sidebar is empty | Check the actual Memory, Preferences, or Organizer record. A chat acknowledgment is not a database write; the memory selector can miss phrasing. |
| Reminder does not appear | Check its scheduled time and timezone, the API/worker output, and the Actions panel. In-app delivery needs an open authenticated web client to display and acknowledge it. |
| Web microphone does nothing | Use a browser with speech-recognition support, allow microphone permission, and use localhost or HTTPS. Python `voice` packages do not enable browser speech. |
| Public page cannot be read | Check whether the site blocks automated access or needs a login or selected location. The isolated browser cannot reuse your signed-in tab. |

## Verify the local services

```powershell
.\.venv\Scripts\python.exe -m pytest tests -q
.\.venv\Scripts\ruff.exe check --select F src apps tests
```

Run tests against `tests/` explicitly; a local `other-agents/` reference checkout may contain unrelated platform-specific tests. The focused Ruff command checks undefined names and similar correctness rules. A full `ruff check .` currently reports existing style debt in unchanged source files.

If startup fails, run the API and worker in separate terminals so their logs are visible. `start.py` uses `mprocs` when installed; it is a dashboard, not a different runtime. See [setup](setup.md) for the exact commands.

Do not paste `.env` into a bug report. If a key or database password has been exposed, revoke or rotate it with its provider and update your local file.
