# Validate and repair a spec

> Source: https://elicitjs.github.io/agents/sdk/validation/ · Elicit.js 0.7.0-alpha.2

Check the JSON that the model returns before you draw a chart. Send any remaining errors back to the model with their paths.

[Install the SDK](https://elicitjs.github.io/agents/sdk.md#install) before running the example.

## Validating, repairing and patching a spec

`validateSpec(json, options)` walks a whole JSON spec without throwing on the first error and runs without a DOM. The return object holds `valid`, `errors`, `warnings` and `notes`. Each issue names a JSON path, a machine-readable `code`, a message, an optional `hint` and fuzzy `suggestions` for mistyped keywords or options.

```js
import {
  repairSpec,
  validateSpec,
} from "elicitjs/agent";

const { spec, repairs } = repairSpec(modelOutput);
const check = validateSpec(spec, { card: true });
if (!check.valid) {
  // Return every error to the model in one turn.
  const feedback = check.errors.map(
    (e) => `${e.path}: ${e.message}`,
  );
}
```

`repairSpec(input, options)` returns `{ spec, repairs, unfixed }` without mutating `input`. In default mode (`lossy: false`), `repairSpec` fixes only unambiguous structural slips:

- singular root keys such as `mark` or `constraint` renamed to `marks` or `constraints`;
- a bare descriptor object in `marks`, `constraints`, `guides`, `elements`, `looks`, `layout` or `view.edits` wrapped in an array;
- misplaced `constraints` inside a mark hoisted to the root, and misplaced `domain` inside a channel hoisted into `schema`;
- string shorthands such as `edit: "move"` or `widget: "slider"` expanded to `{ type: "move" }`, and keyword casing normalised;
- Vega-Lite and D3 channel aliases (`color` renamed to `fill` or `stroke`, and `r` renamed to `size`).

Pass `{ lossy: true, maxWidth }` to also rescale seed values for `maintainSum`, clamp seed values to declared domains and shrink `width` to `maxWidth`. `catalog.compile(json, { repair: true })` runs repair, catalog validation and `compile()` in one call, returning `{ spec, json, repairs, validation }`.

`auditSpec(input)` runs the pre-flight elicitation quality checks directly, either statically on a JSON spec or on a mounted chart. The checks catch missing `options` or `questions` on choice widgets, missing `title` and `caption`, seed values that break `maintainSum`, `clamp`, `ordering`, `monotonic`, `snap` or schema domains, overlapping starting `point` handles without a layout, and charts wider than `CARD_WIDTH` (600 px) when `card: true`.

When a model revises a spec after feedback, `patchSpec(spec, ops)` applies an RFC 6902 JSON Patch and returns a new copy. Each path segment can address an array item by index, `id`, `name` or unique `type`, such as `/marks/barY/channels/y` or `/constraints/maintainSum/total`.

## API reference

### `validateSpec(json, options) · auditSpec(input)`

Checks a JSON spec statically without a DOM and returns every error, warning and design note in one pass. `auditSpec` runs the pre-flight elicitation quality checks alone, either statically or on a mounted chart.

No JSON form: this is called in JavaScript.

```ts
validateSpec(json, { functions?, card?, maxWidth?, catalog? }) → { valid, errors, warnings, notes }
auditSpec({ json?, spec?, chart?, data?, controls?, card?, maxWidth? }) → { fix, notes }
CARD_WIDTH // 600
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `functions` | `Record<string, Function>` | `{}` | Named callbacks available to `{ fn }` references in the JSON spec. |
| `card / maxWidth` | `boolean / number` | `false / 600` | When `card: true`, flags a chart wider than `maxWidth` (default `CARD_WIDTH`, 600 px). |
| `catalog` | `Pick<AgentCatalog, "allow">` |   | Restricts allowed keywords to the catalog’s allowlist and reports disallowed keywords as `catalog-disallowed` errors. |

Returns / emits: `validateSpec` returns `{ valid, errors, warnings, notes }`. Each issue carries `code`, `path`, `message`, and optional `hint` and `suggestions`. `valid` is `true` when `errors` is empty.

### `repairSpec(input, options) · patchSpec(spec, ops)`

`repairSpec` normalises common LLM slips in a JSON spec without mutating the input. `patchSpec` applies an RFC 6902 JSON Patch whose paths can address array items by `id`, `name` or unique `type`.

No JSON form: this is called in JavaScript.

```ts
repairSpec(input, { lossy?, maxWidth? }) → { spec, repairs, unfixed }
patchSpec(spec, ops) → spec
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `lossy` | `boolean` | `false` | When `false`, repairs only unambiguous structural slips: singular root keys, bare objects in array slots, misplaced `constraints` or channel `domain`, string edit or widget shorthands, keyword casing, and `color`/`r` aliases. When `true`, also rescales seed values to satisfy `maintainSum`, clamps out-of-range seeds and shrinks `width` to `maxWidth`. |
| `maxWidth` | `number` | `600` | Width ceiling used when `lossy: true`. |
| `ops` | `JsonPatchOp[]` | `required` | Array of RFC 6902 operations (`add`, `remove`, `replace`, `move`, `copy`, `test`). Path segments can name an array element by index, `id`, `name` or unique `type`, such as `/marks/barY/channels/y`. |

Returns / emits: `repairSpec` returns `{ spec, repairs, unfixed }`; each entry in `repairs` records `path`, `action`, `message` and `lossy`. `patchSpec` returns a new patched copy of `spec`.
