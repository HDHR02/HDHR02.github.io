# Connect an agent

Give an AI agent or a script its own access to your tasks.

An agent works through the [sync server](/docs/sync-and-server/). Anything it adds or changes there reaches the app at its next sync.

## 1. Get a token

```sh
curl -X POST https://tasks.example.com/api/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"you@example.com","password":"…","device":"my-agent"}'
```

The answer holds a `token`. It gives full access to the account and ends after 90 days without use, so store it as a secret. `POST /api/logout` with that token ends it.

## 2. Tell the agent

Paste this in its instructions and set the two variables where it runs:

```text
You manage my tasks over HTTP.
Base address: $TASKS_URL
Send this header with every request: Authorization: Bearer $TASKS_TOKEN
Read the filter words and the fields in the documentation before the first call.
Add a task with POST /api/v1/tasks {"content": "<one sentence with date, p1-p4, @label, #project>"}.
Find tasks with GET /api/v1/tasks?filter=<filter>.
Finish one with POST /api/v1/tasks/{id}/close.
Ask me before you delete anything.
```

Every page here is also plain Markdown: add `.md` to its address. [`/llms.txt`](/llms.txt) lists them.

## 3. Try it

```sh
curl -G "$TASKS_URL/api/v1/tasks" \
  -H "Authorization: Bearer $TASKS_TOKEN" \
  --data-urlencode 'filter=today | overdue'
```

## Be told instead of asking

[Webhooks](/docs/webhooks/) call your agent when a task is added, changed or finished.

## Not there yet

An MCP server, your own model key, a space per agent, an approval step and a history of what an agent did are planned. Today an agent has the same rights as you, so keep [a backup](/docs/sync-and-server/#back-up).
