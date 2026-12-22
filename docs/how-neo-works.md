# How Neo works

Neo is an agent gateway, not a single prompt attached to a chat box. The gateway owns sessions, tools, and permissions. The model chooses among the tools the gateway exposes; the gateway validates each request and returns the result to the model before the final reply. Tool rounds have a configured limit (`MAX_TOOL_ROUNDS`) so one message cannot run indefinitely.

```text
message -> load session and owner context -> model
        -> tool request? -> validate and authorize -> execute -> return result
        -> final reply -> save session
```

The web interface, browser voice, and future channels should enter through the same gateway. An integration is useful only when it can accurately report its capabilities and enforce its own boundaries. See [adding an integration](adding-an-integration.md).

## Three kinds of stored context

| Kind | Purpose | How it is read |
| --- | --- | --- |
| Conversation | The messages in a particular session, including follow-up references. | Session history. |
| Owner memory | Durable facts and preferences about the owner. | Structured memory lookup and profile context. |
| Organizer | Notes, tasks, links, collections, and diary entries. | Exact database queries, text search, and optional semantic search. |

These are deliberately different. A message in chat is not automatically a preference, and an Organizer note is not automatically a fact about the owner. Embeddings help rank related Organizer records; they do not decide whether a statement is true or whether Neo may write to another service.

### How a memory is captured

Neo currently uses a quick phrase check to select owner messages that might contain a durable fact or a confirmation. The extractor sees that message and a small number of prior turns. It proposes structured facts with a category, stable key, confidence, and source session. The owner statement or confirmation must support the fact; an assistant guess alone is not evidence.

If extraction returns no durable fact, the candidate is dismissed. If the provider fails, the candidate remains retryable and is deferred so other candidates can progress. The worker checks pending candidates periodically. This is not a complete transcript summarizer: phrasing outside the selection check may be missed, and older conversations are not automatically backfilled. The sidebar shows what was actually saved; Neo should not claim persistence based only on its conversational acknowledgment.

## Scheduled work

Reminders are stored as scheduled jobs. The API and worker can advance due jobs; the web client displays ready in-app notifications and acknowledges delivery. A job may carry a task prompt, content, or link, but it does not grant permission to run arbitrary commands or send messages through an integration. Future delivery channels need explicit handlers and permissions.

## Permission boundary

Read-only research and retrieval can run within their configured scope. Writes and other sensitive actions are checked by gateway policy; some require an approval card in the Actions panel. Approval applies to the prepared tool input, not to a vague promise in chat. A model saying “done” is not proof of a write: the tool result and stored record are the source of truth.

Neo is intended as a single-owner workspace, not a multi-user service. [Security](security.md) covers private files, exposed gateways, and external integrations.
