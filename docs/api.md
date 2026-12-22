# API reference

Every address of the server, with its fields.

JSON in, JSON out. Send `Authorization: Bearer <token>` with everything except health, register and login. An error is `{"error": "…"}` with a 4xx status. Error messages are in French for now.

## Account

| Request | Body | Answer |
| --- | --- | --- |
| `GET /api/health` | | `{ok, name, version, signup, api}` |
| `POST /api/register` | `{email, password, device?}` | `{token, email}` |
| `POST /api/login` | `{email, password, device?}` | `{token, email}` |
| `POST /api/logout` | | `{ok}`, and the token stops working |
| `GET /api/me` | | `{email, created}` |

Passwords have at least 8 characters. After 10 failures in 15 minutes for one email or one address, or 10 accounts created from one address, the server answers `429`.

## Tasks

| Request | What it does |
| --- | --- |
| `GET /api/v1/tasks` | Open tasks. `?filter=` takes any [filter](/docs/filters/), `?project_id=` one project |
| `GET /api/v1/tasks/{id}` | One task |
| `POST /api/v1/tasks` | Adds one. `content` is read like [quick add](/docs/quick-add/) |
| `PATCH /api/v1/tasks/{id}` | Changes the fields you send |
| `POST /api/v1/tasks/{id}/close` | Finishes it. A repeating task moves to its next date |
| `POST /api/v1/tasks/{id}/reopen` | Opens it again |
| `DELETE /api/v1/tasks/{id}` | Deletes it and its sub-tasks |

Fields for `POST` and `PATCH`:

| Field | Value |
| --- | --- |
| `content` | The title. In `POST`, a quick add sentence |
| `description` | Text, Markdown allowed |
| `project_id` | A project's `id`, or `inbox` |
| `parent_id` | Makes it a sub-task |
| `priority` | `1` to `4`, 1 being the highest |
| `labels` | A list of names, without `@` |
| `due` | `"2026-12-25"`, `"tomorrow 3pm"`, `"every monday"` or `null` |

```sh
curl -X POST "$TASKS_URL/api/v1/tasks" \
  -H "Authorization: Bearer $TASKS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"content": "Book the photo studio friday 2pm for 1h p1 @calls"}'
```

A project named in `content` has to exist. If it doesn't, the task goes to the Inbox.

## Projects and labels

| Request | What it does |
| --- | --- |
| `GET /api/v1/projects` | All projects |
| `POST /api/v1/projects` | `{name, color?, favorite?}`, color from 0 to 19 |
| `GET /api/v1/labels` | All labels |

## Calendar feed

`GET /api/v1/calendar_url` answers `{"path": "/api/v1/calendar/<secret>.ics"}`. Add `?reset=1` for a new address.

## Full sync

`POST /api/sync` takes `{"state": …}`, merges it and returns the result. It is what the app uses. Agents should prefer the requests above.
