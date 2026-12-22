# Quick add

Everything a sentence can say about a task.

Press `Q` anywhere, write a sentence, press `Enter`. The words that are understood take a color as you type. English and French both work, in the same sentence if you like.

| Write | To set |
| --- | --- |
| `tomorrow`, `friday`, `15 march`, `in 3 days` | The date |
| `3pm`, `15:30`, `at 9am` | The time |
| `every monday`, `every 2 weeks` | A repeat |
| `{friday}` | The deadline, apart from the date |
| `for 1h`, `for 30 min`, `[1h 30m]` | How long it takes |
| `p1` to `p4` | The priority, p1 being the highest |
| `#Clients` | The project |
| `/Next` | The section in that project |
| `@calls` | A label |
| `!30min`, `!1h`, `!1d` | A reminder, that long before |

One line can hold all of them:

```text
Send the report {friday} tomorrow 14:00 for 1h #Clients @deep p2 !30m !10m
```

## Good to know

- `#`, `@`, `/` and `!` open suggestions. Use `↑` `↓` and `Enter`.
- A project that doesn't exist is only created when you pick "Create the project" in the suggestions.
- `#1234` stays in the title, because it looks like a ticket number.
- Paste several lines into an empty field and you can get one task per line.
- A title that starts with `* ` is a divider. It has no checkbox and isn't counted.
- Date words can be switched off in Settings › General › Smart date recognition.
