# Filters

The query language behind saved filters and the API.

A filter is a question about your tasks. Save one under **Filters and labels**, or [try one on the home page](/#query). The [API](/docs/api/) accepts the same words.

## Combine

| Sign | Meaning | Example |
| --- | --- | --- |
| `&` | and | `today & p1` |
| `\|` | or | `p1 \| p2` |
| `!` | not | `!@errands` |
| `( )` | group | `(p1 \| p2) & 7 days` |
| `,` | separate lists | `overdue, today` |

`&` is read before `|`.

## Words

| Write | Tasks that |
| --- | --- |
| `today`, `tomorrow`, `overdue` | are due then |
| `7 days`, `next 3 days` | are due within that time |
| `last 7 days` | were due in that time |
| `no date`, `no time` | have none |
| `due before: friday`, `due after: 15 march` | are due before or after that day |
| `created: today`, `created after: 2026-12-01` | were created then |
| `recurring` | repeat |
| `subtask` | belong to another task |
| `p1`, `p2`, `p3`, `p4`, `no priority` | have that priority |
| `#Clients` | are in that project |
| `/Next` | are in that section |
| `@calls`, `no labels` | have that label, or none |
| `search: invoice` | contain that word |

`*` stands for any letters in a name: `@home*`, `#Client*`.

## Examples

```text
(overdue | today) & !@errands
#Clients & (p1 | no date)
@calls & 7 days
```

A filter with a mistake names the word it didn't understand and can't be saved. Deadlines and shared tasks can't be filtered yet.
