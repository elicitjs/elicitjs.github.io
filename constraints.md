# Constraints

> Source: https://elicitjs.github.io/constraints/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **constraint** checks each proposed change to the dataset. The constraint rejects the change or returns corrected rows. Elicit.js runs every constraint on every edit from every mark, and every mark draws the corrected rows on the next render. Declare constraints in `constraints: [...]` on the `Elicit` spec, or on `Elicit.dataset` to share them across [several charts](https://elicitjs.github.io/dataset.md).

Elicit.js provides these constraints:

- `clamp` bounds a field to `[min, max]`.
- `snap` rounds a field to a grid of spacing `step`.
- `maintainSum` caps or fixes the sum of a field at `total`.
- `count` caps the number of rows.
- `unique` caps the number of rows that share a key.
- `ordering` keeps fields of one row in order, such as lo ≤ mean ≤ hi.
- `monotonic` keeps a field rising, or falling, along another field.
- `spacing` keeps adjacent values of a field a minimum distance apart.
- `follow` moves columns by the amount a lead column moved.
- `symmetric` mirrors one column of a pair about a centre column.
- `contain` limits nesting in a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md).
- `constraints.custom` defines your own rule.

## API reference

### `Built-in constraints`

Import `constraints` from `elicitjs` and list them in `constraints: [...]` on the `Elicit` spec or on `Elicit.dataset`. A constraint there checks every edit from every mark and every `ds.set` write. An edit’s `constrain` option runs a constraint on that edit alone. Constraints read rows and declared domains, never pixels.

JSON keyword: `constraints.clamp`, `constraints.maintainSum`, `constraints.count`, `constraints.unique`, `constraints.snap`, `constraints.ordering`, `constraints.monotonic`, `constraints.spacing`, `constraints.follow`, `constraints.symmetric`, `constraints.contain`

```ts
clamp({ min, max, field, table }) → Constraint
maintainSum({ total, field, strategy, table }) → Constraint
count({ max, strategy, table }) → Constraint
unique({ field, max, strategy, table }) → Constraint
snap({ field, step, origin, table }) → Constraint
ordering({ field, strategy, table }) → Constraint
monotonic({ field, along, direction, series, table }) → Constraint
spacing({ field, min, series, table }) → Constraint
follow({ field, lead, table }) → Constraint
symmetric({ field, about, table }) → Constraint
contain({ parent, child, maxDepth, maxChildren, table }) → Constraint
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `string` | `the primary table` | The table the rule checks, by name or by role. Every constraint takes `table`. `contain` defaults to the schema’s one tree links table. A name that matches no table warns, and the rule runs on the primary table. |
| `clamp.min / max` | `number \| Date` | `field domain` | Bounds every changed cell of `field` to `[min, max]`. An omitted bound defaults to the field’s declared domain. |
| `clamp.field` | `string \| string[]` | `the edited column` | The column or columns to bound. `clamp` bounds every cell the proposed change wrote in those columns, including a neighbour another constraint pushed. |
| `maintainSum.total` | `number` |   | The sum the field’s rows are held to. |
| `maintainSum.field` | `string` | `the edited column` | The column summed. Context rows stay out of the sum and keep their values. |
| `maintainSum.strategy` | `'cap' \| 'normalize' \| 'redistribute'` | `'cap'` | `cap` stops the touched row where the sum reaches `total`, so the sum stays at or below `total`. `normalize` scales every row so the sum equals `total`. `redistribute` keeps the edited value and scales the other rows in proportion to fill the rest. |
| `count.max` | `number` | `required` | The most rows the table holds, context rows uncounted. `count` checks each edit that adds rows. Without `max`, `count` warns and accepts every edit. |
| `count.strategy` | `'replace' \| 'reject'` | `'replace'` | What an edit past `max` does. `replace` removes the oldest rows and keeps the newest `max`, every context row and every locked row. `reject` rejects the edit. |
| `unique.field` | `string \| string[]` | `the edited column` | The key column. A list of columns makes a composite key, such as one key per (x, y) cell. |
| `unique.max / strategy` | `number / string` | `1 / 'reject'` | `max` sets how many rows share a key. `reject` rejects the edit. `replace` keeps the touched row and removes the row already at the key. |
| `snap.step / origin` | `number / number \| Date` | `1 / 0` | `step` sets the grid spacing, and `origin` the value the grid starts from. `snap` rounds the field to the nearest grid value, for slider steps or waffle cells. |
| `snap.field` | `string \| string[]` | `the edited column` | The column or columns to round. `snap` rounds every cell the proposed change wrote in those columns, so both rows of a stack edge land on the grid. A temporal cell stays a `Date`, and `step` counts milliseconds. |
| `ordering.field` | `string[]` |   | The columns of one row, in the order they keep: `["lo", "mean", "hi"]` keeps lo ≤ mean ≤ hi. `ordering` requires at least two columns. |
| `ordering.strategy` | `'push' \| 'reject'` | `'push'` | `push` keeps the dragged field’s value and pushes each field it passes, so the interval moves. `reject` rejects the edit. Use `reject` when the bounds are given and only the estimate between them moves. |
| `monotonic.field / along` | `string` | `the edited column / row order` | `field` sets the column that runs one way, and `along` the column that orders the rows. `ordering` orders the fields of one row; `monotonic` orders one field across rows. A row appended to the table takes its place by its `along` value. Without `along`, `monotonic` reads rows in table order. |
| `monotonic.direction` | `'up' \| 'down'` | `'up'` | `up` keeps the field non-decreasing, as in a CDF. `down` keeps the field non-increasing, as in a survival curve. |
| `spacing.field / min` | `string / number` | `the edited column / 1` | `spacing` keeps adjacent values of `field` at least `min` apart, in data units. The push keeps the values sorted, so a field with `spacing` needs no `ordering`. |
| `follow.field / lead` | `string[] / string` |   | When `lead` moves, each column in `field` moves by the same amount. `follow` skips a column the edit wrote, so a drag on an end moves that end alone. `follow` requires both options. |
| `symmetric.field / about` | `[string, string] / string` |   | When one column of the pair moves, `symmetric` sets the other column to the mirror value about the `about` column. List `symmetric` after `follow` and before `ordering` and `clamp`. |
| `monotonic.series / spacing.series` | `string \| null` | `null` | Groups rows by this field and checks each group alone, such as each line of a multi-series chart. |
| `contain.parent / child` | `(d, i, rows) => boolean` |   | Predicates over the `nodes` table of a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md). `parent` selects the rows that hold others, and `child` the rows that nest inside a container. |
| `contain.maxDepth / maxChildren` | `number` | `∞` | `maxDepth` caps the nesting depth, with a root at 0. `maxChildren` caps the direct children per container. Rows from `data` or `setData()` that break the rule stay, and one warning names them. `contain` rejects an edit only for a break the edit adds. |

Returns / emits: A **Constraint**. Elicit.js runs the constraint on the proposed rows of every edit.

### `constraints.custom(apply, meta?)`

Defines your own constraint, as `edit.custom` and `guides.custom` define an edit and a guide. Every constraint is a descriptor, `{ type, field?, options, apply }`. Without `field`, the rule reads the column the edit writes. `apply` takes a context of rows and domains and returns one of the shapes below. `tables` holds the dataset’s tables, including the rows that the same change writes to other tables. `tablesBefore` holds the tables as they were before the change.

JSON keyword: `constraints.custom`

```ts
constraints.custom(({ data, oldData, activeIndex, active, field, fields, value, domain, table, tables, tablesBefore }) => result, meta?) → Constraint
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `return number` |   |   | Sets the active row’s `field` to the number. |
| `return object` |   |   | Merges the object’s fields into the active row. |
| `return array` |   |   | Replaces the table’s rows, for a rule across rows such as a sum, a key or a row count. |
| `return false` |   |   | Rejects the proposed change. |
| `return true / undefined` |   |   | Accepts the proposed change unchanged. |
| `meta.field` | `string \| string[]` | `the edited column` | The column the rule checks, or an ordered list of columns. Without `field`, the rule reads the column the edit writes. |
| `meta.table` | `string` | `the primary table` | The table the rule checks, by role or name. |
| `meta.type` | `string` | `'custom'` | The rule’s name, reported as the descriptor’s type. |
| `meta.options` | `object` | `{}` | The rule’s settings, stored on the descriptor for a `guide` to read. |
| `meta.guide` | `function` |   | A function that draws the constraint’s bounds when an edit sets `guide: true`. |

Returns / emits: A **Constraint**. In the context, `active` holds the row the gesture touched and `domain` the declared domain of `field`.

## Fixed total

`maintainSum` holds the sum of `field` to `total`. `strategy` sets how:

- `"cap"`, the default, stops the touched row where the sum reaches `total`. The other rows keep their values.
- `"normalize"` scales every row so the sum equals `total`.
- `"redistribute"` keeps the edited value and scales the other rows to fill the rest of `total`.

Elicit.js leaves [context rows](https://elicitjs.github.io/editing/existence.md#context) out of the sum.

`guide: true` on the edit draws a dashed tick over each bar, at the highest value the bar can reach.

### Example: Bars capped by a total

maintainSum caps the dragged bar so y sums to at most 100. clamp keeps y at 0 or above, and a rule guide marks the even split at 25.

Try: **Drag** a bar down, then drag another bar up. The second bar stops at its dashed tick, where the total reaches 100.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  guides: [
    guides.rule({
      y: 25,
      label: "even split (25)",
    }),
  ],
  data: ["A", "B", "C", "D"].map((c) => ({
    x: c,
    y: 25,
  })),
  // Constraints check every edit, from any mark.
  constraints: [
    clamp({
      field: "y",
      min: 0,
    }),
    maintainSum({
      field: "y",
      total: 100,
    }),
  ],
  schema: {
    x: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    bar({
      fill: "#50AEB7",
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move({ guide: true }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Bounds and grids

`clamp` bounds a field to `[min, max]`. `clamp` bounds the column that `field` names. When `field` is omitted, `clamp` bounds the column that the edit writes. An omitted bound defaults to the field's declared domain. `field` also takes a list, so one `clamp` bounds every column of a glyph.

`snap` rounds a field to the nearest multiple of `step` from `origin`. A temporal field stays a `Date`, and `step` counts milliseconds.

`clamp` and `snap` correct every cell the proposed change wrote, including a neighbour that `ordering` or `monotonic` pushed. A stack edge writes two rows, and `snap` rounds both, so the stack keeps its total.

`guide: true` on the edit draws the `clamp` bounds during a drag. With `pick: "nearest"`, the guide also draws the pick's catchment ring.

### Example: A clamped drag that draws its bounds

clamp bounds y to 0–90. guide: true draws the bounds and the catchment ring of the nearest pick.

Try: **Drag** up from anywhere in a bar's column. The bar stops at 90.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: "A", y: 20 },
    { x: "B", y: 45 },
    { x: "C", y: 30 },
    { x: "D", y: 60 },
  ],
  constraints: [
    clamp({
      field: "y",
      min: 0,
      max: 90,
    }),
  ],
  schema: {
    x: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    bar({
      fill: "#50AEB7",
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move({
            pick: "nearest",
            threshold: 40,
            guide: true,
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Unique keys

`unique` caps the number of rows that share a key at `max`, which defaults to 1. `field` names one column as the key, or a list of columns as a composite key. With `field: ["x", "y"]`, each (x, y) cell holds at most `max` rows.

`unique` checks every edit that adds a row to a key, such as a `create` or a `move`. The default `strategy: "reject"` rejects the edit. `"replace"` keeps the touched row and removes the row already at the key.

### Example: At most one bar in each category

create mints a bar wherever you click. unique({ field: "x" }) rejects a second bar in a category.

Try: **Click** an empty column to add a bar. A click above an existing bar adds nothing.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: "A", y: 40 },
    { x: "C", y: 60 },
  ],
  constraints: [
    unique({
      field: "x",
      max: 1,
    }),
  ],
  schema: {
    x: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    bar({
      fill: "#1B3F60",
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move(),
        },
      },
      edits: [create({ defaults: { y: 20 } })],
    }),
  ],
});
mount(chart.dom());
```

### Example: A composite key on a grid of categories

unique({ field: ["x", "y"] }) allows one point per (x, y) cell.

Try: **Drag** a point to an empty cell. A drag onto a filled cell is rejected. **Click** an empty cell to add a point. **`Alt`+click** a point to delete the point.

```javascript
const chart = Elicit({
  width: 400,
  height: 320,
  data: [
    { x: "A", y: "Low", group: "alpha" },
    { x: "B", y: "Mid", group: "beta" },
    { x: "C", y: "High", group: "gamma" },
  ],
  constraints: [
    unique({
      field: ["x", "y"],
      max: 1,
    }),
  ],
  schema: {
    x: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    y: {
      type: "ordinal",
      domain: ["Low", "Mid", "High"],
    },
    group: {
      type: "ordinal",
      domain: ["alpha", "beta", "gamma"],
    },
  },
  marks: [
    point({
      size: 12,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        fill: { field: "group" },
      },
      edits: [
        move({ channels: ["x", "y"] }),
        create({ defaults: { group: "alpha" } }),
        remove({ when: when.alt }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Field order in a row

`ordering` keeps the listed fields of one row in order: `["lo", "mean", "hi"]` keeps lo ≤ mean ≤ hi. An error bar draws its caps and mean as three marks over three fields of one row. `ordering` holds the order whichever of the three handles you drag.

With the default `strategy: "push"`, the dragged field keeps its value and pushes each field it passes. `"reject"` rejects the edit. Use `"reject"` when the bounds are given and only the estimate between them moves.

### Example: An interval that stays in order

ordering({ field: ["lo", "mean", "hi"] }) holds across the rule, the two ticks and the point.

Try: **Drag** the low cap up past the mean. The mean rises with the low cap, and the high cap rises once the low cap reaches the high cap.

```javascript
const chart = Elicit({
  width: 320,
  height: 260,
  margins: {
    top: 20,
    right: 20,
    bottom: 30,
    left: 44,
  },
  axes: {
    y: {},
    x: false,
  },
  schema: {
    q: {
      type: "categorical",
      domain: ["2027 GDP"],
    },
    lo: {
      type: "quantitative",
      domain: [0, 10],
    },
    mean: {
      type: "quantitative",
      domain: [0, 10],
    },
    hi: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  data: [{ q: "2027 GDP", lo: 2, mean: 4, hi: 6 }],
  // `ordering` keeps lo ≤ mean ≤ hi, whichever handle
  // you drag.
  constraints: [
    ordering({ field: ["lo", "mean", "hi"] }),
  ],
  marks: [
    // The rule, the two ticks and the point draw the
    // fields of one row.
    ruleY({
      channels: {
        x: { field: "q" },
        y1: { field: "lo" },
        y2: { field: "hi" },
      },
      stroke: "#94A5B3",
      strokeWidth: 2,
    }),
    tickY({
      channels: {
        x: { field: "q" },
        y: {
          field: "lo",
          edit: move(),
        },
      },
      stroke: "#6F8294",
    }),
    tickY({
      channels: {
        x: { field: "q" },
        y: {
          field: "hi",
          edit: move(),
        },
      },
      stroke: "#6F8294",
    }),
    point({
      size: 7,
      fill: "#50AEB7",
      channels: {
        x: { field: "q" },
        y: {
          field: "mean",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Coupled fields

`follow` moves each column in `field` by the amount the `lead` column moved. With `follow({ field: ['lo', 'hi'], lead: 'mean' })`, a drag on the mean moves the whole interval. A drag on an end moves that end alone, because `follow` skips a column the edit wrote. Each handle has a `move()` edit.

### Example: A range that follows its mean

follow({ field: ["lo", "hi"], lead: "mean" }) moves the ends with the mean. ordering and clamp keep the three fields in order and inside 0–10.

Try: **Drag** the mean. The interval keeps its width. **Drag** a cap. The cap moves alone, so the interval becomes lopsided.

```javascript
const chart = Elicit({
  width: 320,
  height: 260,
  margins: {
    top: 20,
    right: 20,
    bottom: 30,
    left: 44,
  },
  axes: {
    y: {},
    x: false,
  },
  schema: {
    q: {
      type: "categorical",
      domain: ["2027 GDP"],
    },
    lo: {
      type: "quantitative",
      domain: [0, 10],
    },
    mean: {
      type: "quantitative",
      domain: [0, 10],
    },
    hi: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  data: [{ q: "2027 GDP", lo: 2.5, mean: 4, hi: 7 }],
  constraints: [
    // Drag the mean, and `lo` and `hi` move with the
    // mean.
    follow({
      field: ["lo", "hi"],
      lead: "mean",
    }),
    ordering({ field: ["lo", "mean", "hi"] }),
    clamp({ field: ["lo", "mean", "hi"] }),
  ],
  marks: [
    ruleY({
      channels: {
        x: { field: "q" },
        y1: { field: "lo" },
        y2: { field: "hi" },
      },
      stroke: "#94A5B3",
      strokeWidth: 2,
    }),
    tickY({
      channels: {
        x: { field: "q" },
        y: {
          field: "lo",
          edit: move(),
        },
      },
      stroke: "#6F8294",
    }),
    tickY({
      channels: {
        x: { field: "q" },
        y: {
          field: "hi",
          edit: move(),
        },
      },
      stroke: "#6F8294",
    }),
    point({
      size: 7,
      fill: "#50AEB7",
      channels: {
        x: { field: "q" },
        y: {
          field: "mean",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

`symmetric` sets one column of a pair to the mirror of the other column about a centre column. With `symmetric({ field: ['lo', 'hi'], about: 'mean' })`, a drag on one end moves the other end to the same distance on the opposite side of the mean. `field` takes exactly two columns. When the centre column moves, `symmetric` changes nothing.

List the coupling constraints first, in the order `[follow, symmetric, ordering, clamp]`. Elicit.js runs constraints in list order, so `follow` and `symmetric` set the coupled values, then `ordering` and `clamp` correct the result.

### Example: A symmetric interval

The previous chart, with symmetric({ field: ["lo", "hi"], about: "mean" }) added after follow.

Try: **Drag** the low cap down. The high cap rises by the same amount. **Drag** the mean. The interval moves with the mean and stays symmetric.

```javascript
const chart = Elicit({
  width: 320,
  height: 260,
  margins: {
    top: 20,
    right: 20,
    bottom: 30,
    left: 44,
  },
  axes: {
    y: {},
    x: false,
  },
  schema: {
    q: {
      type: "categorical",
      domain: ["2027 GDP"],
    },
    lo: {
      type: "quantitative",
      domain: [0, 10],
    },
    mean: {
      type: "quantitative",
      domain: [0, 10],
    },
    hi: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  data: [{ q: "2027 GDP", lo: 2, mean: 4, hi: 6 }],
  constraints: [
    follow({
      field: ["lo", "hi"],
      lead: "mean",
    }),
    // Drag one end, and the other end mirrors the drag
    // about the mean.
    symmetric({
      field: ["lo", "hi"],
      about: "mean",
    }),
    ordering({ field: ["lo", "mean", "hi"] }),
    clamp({ field: ["lo", "mean", "hi"] }),
  ],
  marks: [
    ruleY({
      channels: {
        x: { field: "q" },
        y1: { field: "lo" },
        y2: { field: "hi" },
      },
      stroke: "#94A5B3",
      strokeWidth: 2,
    }),
    tickY({
      channels: {
        x: { field: "q" },
        y: {
          field: "lo",
          edit: move(),
        },
      },
      stroke: "#6F8294",
    }),
    tickY({
      channels: {
        x: { field: "q" },
        y: {
          field: "hi",
          edit: move(),
        },
      },
      stroke: "#6F8294",
    }),
    point({
      size: 7,
      fill: "#50AEB7",
      channels: {
        x: { field: "q" },
        y: {
          field: "mean",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Monotonic curves

`monotonic` keeps `field` non-decreasing along `along`, or non-increasing with `direction: "down"`. Use `monotonic` for a cumulative distribution, a survival function or a dose–response curve. When a drag moves a point past its neighbours, `monotonic` pushes those neighbours to the point's value.

### Example: A curve that only rises

monotonic({ field: "p", along: "year" }) keeps the cumulative probability p non-decreasing across years. clamp keeps p inside 0–1.

Try: **Drag** a middle point up. The points to the right of the dragged point rise to its value. **Drag** the point down, and the points to its left drop instead.

```javascript
const chart = Elicit({
  width: 420,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 42,
  },
  schema: {
    year: {
      type: "quantitative",
      domain: [2025, 2032],
    },
    p: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  data: [
    { year: 2025, p: 0.05 },
    { year: 2026, p: 0.12 },
    { year: 2027, p: 0.2 },
    { year: 2028, p: 0.34 },
    { year: 2029, p: 0.45 },
    { year: 2030, p: 0.6 },
    { year: 2031, p: 0.72 },
    { year: 2032, p: 0.8 },
  ],
  // A cumulative probability only rises with year.
  // `monotonic` pushes the points a drag crosses, so
  // the curve never dips.
  constraints: [
    monotonic({
      field: "p",
      along: "year",
    }),
    clamp({
      min: 0,
      max: 1,
      field: "p",
    }),
  ],
  marks: [
    lineY({
      stroke: "#50AEB7",
      handleSize: 5,
      channels: {
        x: { field: "year" },
        y: {
          field: "p",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

A [locked](https://elicitjs.github.io/editing/existence.md#seed) row keeps its value. The dragged value stops at the nearest locked row on each side, so the push stops at the locked row.

## Minimum spacing

`spacing` keeps adjacent values of `field` at least `min` apart, in data units. Use `spacing` for values that must stay distinct: the thresholds of a scale, the breakpoints of a piecewise curve, the tiers of a rubric. Two thresholds at one value read as one threshold. The top threshold then takes every press, so the two thresholds can no longer be separated.

### Example: Thresholds that stay apart

spacing({ field: "at", min: 8 }) keeps the grade boundaries at least 8 points apart.

Try: **Drag** a threshold into its neighbour. The dragged threshold pushes the neighbour, and the push carries down the line. The push keeps the values sorted, so `at` needs no `ordering`.

```javascript
const chart = Elicit({
  width: 420,
  height: 170,
  margins: {
    top: 20,
    right: 24,
    bottom: 34,
    left: 24,
  },
  axes: {
    x: {},
    y: false,
  },
  schema: {
    grade: {
      type: "categorical",
      domain: ["D", "C", "B", "A"],
    },
    at: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { grade: "D", at: 50 },
    { grade: "C", at: 65 },
    { grade: "B", at: 78 },
    { grade: "A", at: 90 },
  ],
  // Two thresholds at one value look like one, and the
  // top one catches every later grab. `spacing` keeps
  // them at least `min` apart, in data units, so the
  // gap holds at any chart size.
  constraints: [
    spacing({
      field: "at",
      min: 8,
    }),
    clamp({
      min: 0,
      max: 100,
      field: "at",
    }),
  ],
  marks: [
    tickX({
      strokeWidth: 2,
      stroke: "#50AEB7",
      channels: {
        x: {
          field: "at",
          edit: move(),
        },
      },
    }),
    text({
      dy: -14,
      stroke: "light-dark(white, #132536)",
      strokeWidth: 3,
      fontSize: 11,
      channels: {
        x: { field: "at" },
        text: { field: "grade" },
      },
    }),
  ],
});
mount(chart.dom());
```

`spacing` keeps the whole chain inside the field's domain. With three thresholds beyond the dragged one, the dragged threshold stops `3 × min` from the domain's edge, which leaves room for the three it pushes.
