# Warnings

> Source: https://elicitjs.github.io/warnings/ · Elicit.js 0.9.0-alpha.0

Elicit.js logs a warning when a spec asks for something that the chart cannot do, and the chart still draws. Each warning carries a stable code, a message that names the fix, and the warning's path in the spec. Read the warnings in the console, or receive the warnings as records with `onWarning`.

## API reference

### `setWarnings(on)`

Turns warnings on or off. Warnings are on unless `process.env.NODE_ENV` is `"production"`. Each call clears the record of warnings already printed, so a spec that is still wrong warns again.

No JSON form: this is called in JavaScript.

```ts
setWarnings(on: boolean) → void
```

### `onWarning(listener)`

Calls `listener` with each warning as a record, before its console line. Return `false` from the listener to skip the warning’s console line. A listener receives no warnings while warnings are off.

No JSON form: this is called in JavaScript.

```ts
onWarning((warning) => boolean | void) → unsubscribe
warning: { code, message, path?, hint, key }
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `code` | `WarningCode` | A stable kebab-case code from the table below. |
| `message` | `string` | The sentence printed after the code. The message names the option, the mark and the fix. |
| `path` | `string` | The warning’s place in the spec, from the spec’s root: `marks[1].table`, `constraints[0]`. Elicit.js sets `path` for every warning from a spec built with `compile()`, and for a mark, guide or constraint once the chart is built. |
| `hint` | `string` | What to do, in a few words. |
| `key` | `string` | The string that identifies the warning. Each key warns once until setWarnings is called again. |

Returns / emits: A function that removes the listener.

## The console line

Each warning prints once, as `[elicit] <code>: <message>`:

```text
[elicit] unknown-option: bar({ gapp: … }) is not an option this mark reads, so it is ignored. Mark options are: …
```

A warning prints again only after `setWarnings` is called. Warnings are off when `process.env.NODE_ENV` is `"production"`. `setWarnings(true)` turns warnings back on.

## Warnings as records

`onWarning` passes each warning to your listener as `{ code, message, path, hint, key }`. Use `onWarning` to show warnings in your own interface, to fail a test, or to send the warnings to an agent.

```js
import { Elicit, compile, onWarning } from "elicitjs";

const seen = [];
const off = onWarning((w) => {
  seen.push(w);
  // `false` keeps the warning out of the console.
  return false;
});

compile({ marks: [{ type: "barY", gapp: 2 }] });
// seen[0] is { code: "unknown-option", path: "marks[0].gapp",
//             hint: "Fix the spelling or remove it.", message: "bar({ gapp: … }) …", key: "opt:bar:gapp" }
off();
```

Elicit.js sets `path` for a spec built with `compile()`, and for a mark, guide or constraint once the chart is built. A factory called directly in JavaScript, such as `plot.barY({ gapp: 2 })`, runs before its result has a place in a spec, so the factory's warning carries no `path`.

## Codes

The table lists every warning code, what triggers the code, and the fix.

| Code | Triggered by | What to do |
| --- | --- | --- |
| `unknown-option` | An option, spec key or channel option that nothing reads, such as `barY({ gapp: 2 })` or `spec.scales.z`. Elicit.js ignores the key. | Fix the spelling, or use the option the message lists. |
| `invalid-value` | A value an option does not take: the wrong type, such as `point({ opacity: "half" })`, or an unknown choice, such as `ordering({ strategy: "block" })`. For an unknown choice, Elicit.js uses the default. For most values of the wrong type, Elicit.js draws the chart with the value as written. | Use a value or a type that the message lists. |
| `ignored-option` | A valid option that does nothing here, such as `move({ mode: "relative" })` with a plane `pick`, or `axes.x.grid` beside your own grid. | Remove the option, or change the setup that the message names. |
| `missing-option` | A required option is missing: `maintainSum()` with no `total`, `plot.image()` with no `src`. | Add the option. |
| `ignored-channel` | A channel the mark does not draw, such as `series` on a bar or `angle` on a needle. | Remove the channel, or use the channel that the message names. |
| `implicit-channel` | A mark reads a column that no channel names, such as a bar's category axis with no `x` channel. | Name the column in `channels`. |
| `channel-form` | A channel written in a form it cannot use: `{ value }` on a category axis, `{ expr }` outside `compile()`, an edit on a constant or derived channel. | Use `field`, `value` or `datum` as the message says. |
| `no-schema` | `data` with no `schema`. Elicit.js infers the types and the domains. | Declare the schema. The message prints a schema inferred from the data. |
| `undeclared-data` | The data has a column or table the schema does not declare. | Declare the column or table in the schema, or drop the column or table from the data. |
| `unknown-column` | A spec or call names a column the table does not declare: a constraint's `field`, `chart.set(field)`. | Name a declared column, or declare the column. |
| `unknown-table` | A spec or call names a table the schema does not declare: a mark's or edit's `table`. | Name a declared table. |
| `schema-incomplete` | A field or table lacks what a feature needs: a `type`, a domain, a `default`, a `key: true` column, a `ref` target. | Add what the message names. |
| `type-mismatch` | A value contradicts its field's declared type. | Fix the value, or declare the type the data has. |
| `out-of-domain` | A value outside its field's domain, in the seed rows or a write. | Widen the domain, fix the value, or declare the field `open: true`. |
| `seed-rows` | Seeded rows break a declared rule: a constraint, `multi: false`, a reference to a missing node. Elicit.js keeps the rows. | Fix the data or the rule. |
| `scale-mismatch` | A channel resolves to a scale kind the mark, edit or layout cannot use, such as a bar on a continuous category axis. | Declare the field's type so the right scale resolves. |
| `structure-mismatch` | A feature needs a links table, or one declared a tree: `link()`, `layout.network.tree()`, `ports`, `fold`. | Declare the table in `schema.tables`. |
| `degraded-drawing` | The mark draws, but not as asked: bars overlap, a layout overflows the plot, a curve falls back to straight sides. | Change the data, the size or the option the message names. |
| `edit-never-fires` | An edit no gesture can reach, or one that can write nothing: an edit on a channel whose scale cannot invert, a `pick` no driver claims, `create` on an axis, a `create` on a trend whose `intercept` and `slope` have no seeded value, a `create` on a rect drawn only from spans. | Move the edit to a channel or mark that the edit can act on. |
| `edit-conflict` | Two edits or marks compete for one gesture or column, such as a plane edit on two marks over the same rows. | Keep one edit, or tell the edits apart with `when`. |
| `write-refused` | A gesture or call could not write: a closed domain is full, a constraint refused a layout. | Loosen the constraint or domain the message names. |
| `unknown-name` | No edit, event, theme, design, icon or renderer has this name, or an `expr` reads a name its context does not have: `chart.control("nope")`, `theme: "nope"`. | Use one of the names that the message lists, or register the name. |
| `bad-call` | A chart, dataset or `ui` call got arguments or a state it cannot act on, such as a call on a destroyed chart. The call changes nothing. | Make the call as the message shows. |
| `renderer-unsupported` | The renderer cannot draw what the spec asks, such as a shader look on SVG. | Switch renderer, or drop the option. |
| `load-failed` | An image or a WebGL context did not load. | Check the URL, CORS or the browser's WebGL support. |
| `function-threw` | A function in the spec threw: a channel's `fn`, `layout.custom`. Elicit.js uses a fallback. | Fix the function. |
| `authoring` | A custom mark, constraint, layout or look breaks its contract, such as a constraint that returns neither rows nor a boolean. | See [Custom marks](https://elicitjs.github.io/authoring.md) for what the custom feature must return. |
