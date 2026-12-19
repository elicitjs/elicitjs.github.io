# Read an answer

> Source: https://elicitjs.github.io/agents/sdk/readback/ · Elicit.js 0.7.0-alpha.2

Save the initial rows with `const seed = chart.getData()` before the first edit. Compare the current rows with that snapshot when the person submits the chart.

[Install the SDK](https://elicitjs.github.io/agents/sdk.md#install) before running the example.

## Reading answers back to a model

`readback(options)` turns the current rows into a compact summary for an LLM context window: changed cells, added or removed rows, untouched seed rows, the active stage, and the full rows while the total count stays at or below `ROWS_LIMIT` (50).

```js
import {
  answerText,
  changes,
  keyFields,
  readback,
} from "elicitjs/agent";

const keys = keyFields(chart.getSchema());
const diffLines = changes(seed, chart.getData(), keys);
const payload = readback({
  start: seed,
  now: chart.getData(),
  keys,
  touched: chart.getTouched(),
  title: "Split the budget",
});
const message = answerText({
  now: chart.getData(),
  keys,
  title: "Split the budget",
});
```

`keyFields(schema)` reads each table's `key: true` column so `changes` and `unchanged` match rows by identity rather than array index. `unchanged(start, now, keys, touched)` lists rows that still sit at their seed values and have no entry in `touched`. `answerText` formats a short single-line message suitable for a Submit button.

## API reference

### `readback(options) · changes · unchanged · answerText`

Builds compact, model-readable diffs and summaries of elicited rows without a DOM. Uses `touched` entries from `chart.getTouched()` when supplied so a person moving a handle away and back still counts as answered.

No JSON form: this is called in JavaScript.

```ts
keyFields(schema) → Record<string, string>
changes(start, now, keys?) → string[]
unchanged(start, now, keys?, touched?) → string[] | null
answerText({ now, keys?, fields?, title?, chartId? }) → string
readback({ start, now, keys?, touched?, stage?, stageLabel?, title?, specId?, chartId?, synced?, library?, submitted? }) → ReadbackPayload
ROWS_LIMIT // 50
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `start / now` | `Datum[] \| Record<string, Datum[]>` | `required` | The starting seed rows and the current rows, as returned by `getData()`. |
| `keys` | `Record<string, string>` | `{}` | Map from table name to key field, returned by `keyFields(chart.getSchema())`. Tables with a key column diff by key rather than row position. |
| `touched` | `TouchedEntry[]` |   | Entries from `chart.getTouched()`. `unchanged` excludes rows that appear in `touched` even when their values match `start`. |

Returns / emits: `readback` returns `{ content: [{ type: "text", text }], structuredContent }`, including full rows while the total count stays at or below `ROWS_LIMIT` (50).
