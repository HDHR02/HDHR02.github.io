# Webhooks

Let the server call you when a task changes.

```sh
curl -X POST "$TASKS_URL/api/v1/webhooks" \
  -H "Authorization: Bearer $TASKS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://agent.example.com/tasks", "events": ["item:added", "item:completed"]}'
```

The answer has an `id` and a `secret`. Keep the secret to check that a call comes from your server.

| Event | When |
| --- | --- |
| `item:added` | A task is created |
| `item:updated` | One is changed |
| `item:completed` | One is finished |
| `item:uncompleted` | One is opened again |
| `item:deleted` | One is deleted |
| `project:added` | A project is created |

Leave `events` empty to get them all.

## What you receive

A `POST` with `X-Yata-Event`, `X-Yata-Secret` and this body:

```json
{
  "event_name": "item:completed",
  "user_id": "…",
  "event_data": { "id": "…", "content": "Book the photo studio" },
  "triggered_at": "…"
}
```

Compare `X-Yata-Secret` with the secret you kept before you trust the call.

The address has to be public and start with `https://`. `GET /api/v1/webhooks` lists yours and `DELETE /api/v1/webhooks/{id}` removes one.
