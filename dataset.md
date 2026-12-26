# Datasets & linked charts

> Source: https://elicitjs.github.io/dataset/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`Elicit.dataset(spec)` creates a dataset, which holds the rows, the schema, the constraints and the undo history. `ds.chart(spec)` creates a chart that draws the dataset, and `Elicit.charts(spec)` builds one or more linked charts from a single spec. `Elicit(spec)` builds a dataset and one chart from a single spec.

## API reference

### `Elicit.dataset(spec)`

Creates a dataset that any number of charts read and write. The dataset holds the rows, the schema, the constraints, the undo history and the selection. `ds.chart(spec)` creates a chart that draws the dataset.

JSON keyword: `spec`

```ts
Elicit.dataset({ schema, data?, constraints?, lock?, context?, onChange? }) → Dataset
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `SchemaInput` | `required` | Each field’s data type and domain. See [Data schema](https://elicitjs.github.io/schema.md). |
| `data` | `Datum[] \| Record<string, Datum[]>` | `[]` | The rows the dataset starts with. |
| `constraints` | `Constraint[]` | `[]` | Rules that check every edit from every chart, and every `set`. A rule rejects the change or returns corrected rows. See [Constraints](https://elicitjs.github.io/constraints.md). |
| `lock / context` | `LockSpec / ContextSpec` |   | `lock` declares rows that no gesture can change. `context` declares reference rows that every chart draws and `getData()` leaves out. See [Locked rows](https://elicitjs.github.io/editing/existence.md#seed) and [Context rows](https://elicitjs.github.io/editing/existence.md#context). |
| `onChange` | `(data, info) => void` |   | Receives the committed data and a `ChangeInfo` object (`{ actor, step, source, ops? }`) once per commit, from any chart. |

Returns / emits: A **Dataset**: `chart`, `getData`, `getTouched`, `getSchema`, `getStructure`, `setData`, `setDomain`, `set`, `apply`, `undo` / `redo` / `canUndo` / `canRedo`, `transaction`, `hover` / `getHover`, `on("change" | "select" | "hover")` and the [selection](https://elicitjs.github.io/editing/selection.md) methods. [Getting started](https://elicitjs.github.io/start.md#api) describes each method.

### `Elicit.charts(spec)`

Builds one or more charts over a shared dataset from one spec, in JavaScript or JSON. Accepts a multi-chart spec (`charts: ChartSpec[]` beside the dataset keys) or any single-chart or widget spec, and always returns `{ dataset, charts, destroy }`.

JSON keyword: `spec`

```ts
Elicit.charts({ schema, data?, constraints?, charts: [...] }) → ChartGroup
Elicit.charts(compile(jsonSpec)) → { dataset, charts, destroy }
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `charts` | `ChartSpec[]` | Chart specs wired onto the root dataset. Each entry accepts any `ds.chart` key plus an optional `id` (defaults to `"chart-0"`, `"chart-1"`, and so on). Omit `charts` to wrap a single-chart or widget spec in the same return shape. |

Returns / emits: A **ChartGroup**: `dataset` (the shared **Dataset**), `charts` (a record of **Chart** instances keyed by `id` in declaration order) and `destroy()` (destroys every chart in the group).

### `ds.chart(spec)`

Creates a chart that draws the dataset. The chart spec takes the keys that `Elicit.dataset` does not: `id`, `marks`, `elements`, size, `axes`, `theme`, `guides`, `effects`, `layout` and stages. Setting `id` exposes `chart.id` and stamps `data-elicit-chart` on `chart.dom()`. Append `chart.dom()` to the page.

JSON keyword: `spec`

```ts
ds.chart({ id?, marks, width?, height?, … }) → Chart
parent.append(chart.dom())
```

Returns / emits: A **Chart**: `id`, `dom()`, `dataset`, `control`, `emit`, `on("stage" | "render" | "destroy")`, the [stage](https://elicitjs.github.io/editing/probe.md#basics) methods, the [read methods](https://elicitjs.github.io/editing/external-controls.md#reading) and `destroy()`, plus the dataset’s methods.

### `ds.set(field, value, options?)`

Writes one cell from outside any chart. The write runs the dataset’s constraints, then the lock. Each call is one undo step, fires `change` and redraws every chart. A closed categorical domain rejects a value outside the domain and logs a warning. A numeric or temporal domain clamps the value to the domain’s ends.

No JSON form: this is called in JavaScript.

```ts
ds.set("share", 40)                      // row 0 of the primary table
ds.set("share", "40", { index: 2 })      // stores the number 40
ds.set("weight", 3, { index: 0, table: "links" })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `index` | `number` | `0` | The row’s position in the rows `getData()` reports, which leave out context rows. |
| `table` | `string` | `the primary table` | The table that holds the row. |
| `actor` | `'person' \| 'agent' \| 'seed'` | `'person'` | Attributes the write on `ChangeInfo`, `getTouched()` and actor-aware `lock` predicates. |

Returns / emits: `true` when the write commits. `false` when a constraint rejects the value or the value is unchanged. `false` with a warning when the row is locked, the field is undeclared, the index is out of range or the field’s type cannot hold the value.

### `ds.apply(ops, options?)`

Applies one or more row operations (`add`, `set` or `remove`) in a single atomic, undoable transaction. Key uniqueness, reference targets, `onDelete` policies, constraints and actor-aware locks are checked across the finished batch, so adding a link and its target node together succeeds in either order.

No JSON form: this is called in JavaScript.

```ts
ds.apply({ op: "add", row: { cat: "E", n: 20 } }) → boolean
ds.apply({ op: "set", key: "A", values: { n: 40 } }, { actor: "agent" }) → boolean
ds.apply([{ op: "remove", index: 2 }], { actor: "agent" }) → boolean
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `ops` | `RowOp \| RowOp[]` | `required` | Each operation sets `op` to `"add"`, `"set"` or `"remove"`, with an optional `table` (defaults to the primary table). `add` takes `row`. `set` targets a row by `index` or `key` and writes `values` or `field` and `value`. `remove` targets a row by `index` or `key`. |
| `actor` | `'person' \| 'agent' \| 'seed'` | `'person'` | Attributes the transaction on `ChangeInfo`, `getTouched()` and actor-aware `lock` predicates. |

Returns / emits: `true` when the operations commit. `false` when a constraint rejects the change, the rows stay unchanged or an operation logs a warning.

### `ds.getStructure()`

Returns a read-only summary of the dataset’s tables, key columns, references and links tables. Each chart exposes the same method as `chart.getStructure()`.

No JSON form: this is called in JavaScript.

```ts
ds.getStructure() → { structure, primary, nodes, tables, keys, refs, links }
```

Returns / emits: A `DatasetStructure` object with the table names, each table’s key column, every resolved `ref` edge (including `onDelete`) and every links table’s ends and facts (`directed`, `multi`, `selfLoops`, `acyclic`, `tree`, `sets`).

### `ds.getTouched()`

Returns every row and field edited since the dataset was seeded or reset with `setData()`. A row stays touched even when a later drag returns the cell to its starting value. `undo()` and `redo()` restore the touched state with each snapshot.

No JSON form: this is called in JavaScript.

```ts
ds.getTouched() → Array<{ table, index, key?, fields, actor }>
```

Returns / emits: An array of `TouchedEntry` objects naming the `table`, the reported row `index`, the row’s `key` when the schema declares one, the sorted `fields` edited and the last `actor`.

### `ds.hover(row) / ds.getHover()`

Sets and reads the dataset’s hovered row, which every chart with a [linked hover](#hover) outlines. A hover fires no `change` event and adds no undo step. A row of the primary table is named by its index, and a row of another table by `{ table, index }`, as in the [selection](https://elicitjs.github.io/editing/selection.md).

No JSON form: this is called in JavaScript.

```ts
ds.hover(2)                           // hover row 2 of the primary table
ds.hover({ table: "links", index: 0 }) // a row of another table
ds.hover(null)                        // clear the hover
ds.getHover()                         // 2, { table, index }, or null
ds.on("hover", (row) => { … })
```

Returns / emits: `hover` returns `true` when the hovered row changes.

## Several charts drawing one dataset

To draw one dataset in several charts, split the spec in two. `Elicit.dataset` takes `schema`, `data`, `constraints`, `lock`, `context` and `onChange`. `ds.chart` takes the other keys, such as `marks`, the size, `axes`, `theme` and `guides`. Append each chart's `chart.dom()` to the page.

```js
const ds = Elicit.dataset({ schema, data, constraints });
const split = ds.chart({ marks: [barX({ … })] });
const people = ds.chart({ marks: [waffleY({ … })] });
document.body.append(split.dom(), people.dom());
```

Give each chart the gesture that suits its mark. In this example, a stacked bar of 100 patients takes `edit.stack.edge()`: drag the edge between two outcomes to move patients from one outcome to the other. A waffle chart of the same counts takes `edit.waffle.fill()`: paint a block to set how many patients have that outcome. An edit in either chart commits to the dataset, and both charts redraw from the new rows. The dataset declares `maintainSum`, so the total stays at 100 in both charts.

### Example: Outcomes for 100 patients, set on a bar and on a waffle

The bar moves patients between neighbouring outcomes. The waffle sets the count of one outcome, and maintainSum with strategy: "redistribute" rescales the other counts.

Try: **Drag** an edge in the bar, or **paint** a block of people. The other chart redraws with the new counts.

```javascript
// Each row holds one of four outcomes and the number of
// the 100 patients who have the outcome. `maintainSum`
// keeps the counts summing to 100.
const outcomes = [
  "Recovers",
  "Improves",
  "No change",
  "Worse",
];
const ds = Elicit.dataset({
  schema: {
    cohort: {
      type: "categorical",
      domain: ["100 patients"],
    },
    outcome: {
      type: "categorical",
      domain: outcomes,
    },
    count: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    {
      cohort: "100 patients",
      outcome: "Recovers",
      count: 40,
    },
    {
      cohort: "100 patients",
      outcome: "Improves",
      count: 30,
    },
    {
      cohort: "100 patients",
      outcome: "No change",
      count: 20,
    },
    {
      cohort: "100 patients",
      outcome: "Worse",
      count: 10,
    },
  ],
  constraints: [
    clamp({
      min: 0,
      field: "count",
    }),
    maintainSum({
      total: 100,
      field: "count",
      strategy: "redistribute",
    }),
  ],
});

// A stacked bar of the 100 patients. Drag the edge
// between two outcomes to move patients from one
// outcome to the other.
const split = ds.chart({
  width: 440,
  height: 140,
  margins: {
    top: 8,
    right: 16,
    bottom: 26,
    left: 16,
  },
  axes: { y: false },
  elements: [legendColor({ anchor: "top" })],
  marks: [
    barX({
      channels: {
        y: { field: "cohort" },
        x: { field: "count" },
        stack: { field: "outcome" },
        fill: { field: "outcome" },
      },
      edits: [edit.stack.edge()],
    }),
  ],
});

// A waffle draws the same counts as people. Paint a
// block to set how many patients have that outcome.
const people = ds.chart({
  width: 440,
  height: 170,
  margins: {
    top: 8,
    right: 16,
    bottom: 26,
    left: 16,
  },
  marks: [
    waffleY({
      multiple: 10,
      channels: {
        x: { field: "outcome" },
        count: {
          field: "count",
          edit: edit.waffle.fill(),
        },
        fill: { field: "outcome" },
      },
    }),
  ],
});

mount(split.dom());
mount(people.dom());
```

## Declaring several charts in one spec

`Elicit.charts(spec)` builds a dataset and a keyed record of linked charts from one object, in JavaScript or from a JSON spec passed to `compile(json)`. Put the shared dataset keys at the root (`schema`, `data`, `constraints`, `lock`, `context`) and list each chart under `charts`.

```js
const { dataset, charts, destroy } = Elicit.charts(
  compile(jsonSpec),
);
leftPane.append(charts.budget.dom());
rightPane.append(charts.tradeoff.dom());
```

Each entry in `charts` takes any `ds.chart` option plus an optional `id`. When an entry omits `id`, Elicit.js assigns `"chart-0"`, `"chart-1"` and so on in declaration order. Elicit.js exposes the resolved name on `chart.id` and stamps `data-elicit-chart` on `chart.dom()`.

`Elicit.charts(spec)` also accepts a single-chart or widget spec and returns the same `{ dataset, charts, destroy }` shape with one entry. A host that renders arbitrary JSON specs can mount `Object.values(charts)` without checking whether the spec declared one chart or several.

The spec declares no page layout. Mount each `chart.dom()` inside your own CSS Grid, flexbox row, sidebar or tabs, and set `responsive: "reflow"` on any chart whose container resizes. Call `destroy()` to tear down every chart in the group.

### Example: A budget bar chart and a trade-off scatter from one Elicit.charts spec

Both charts share one dataset and maintainSum constraint. Each chart mounts by id inside a plain flex container.

Try: **Drag** a bar to redistribute the budget, or **drag** a dot in the scatter to change both budget and impact.

```javascript
// One spec holds the shared dataset, constraints and a
// `charts` list. `Elicit.charts(spec)` returns `{
// dataset, charts, destroy }` with each chart keyed by
// its `id`.
const { charts } = Elicit.charts({
  schema: {
    project: {
      type: "categorical",
      key: true,
      domain: ["Search", "Mobile", "Infra"],
    },
    budget: {
      type: "quantitative",
      domain: [0, 100],
    },
    impact: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { project: "Search", budget: 40, impact: 75 },
    { project: "Mobile", budget: 35, impact: 50 },
    { project: "Infra", budget: 25, impact: 85 },
  ],
  constraints: [
    clamp({
      min: 0,
      max: 100,
      field: "budget",
    }),
    maintainSum({
      total: 100,
      field: "budget",
      strategy: "redistribute",
    }),
  ],
  charts: [
    {
      id: "budget",
      title: "Budget share (%)",
      width: 240,
      height: 210,
      margins: {
        top: 34,
        right: 16,
        bottom: 32,
        left: 38,
      },
      marks: [
        barY({
          channels: {
            x: { field: "project" },
            y: {
              field: "budget",
              edit: edit.move({ guide: true }),
            },
            fill: { field: "project" },
          },
        }),
      ],
    },
    {
      id: "tradeoff",
      title: "Budget vs. impact",
      width: 260,
      height: 210,
      margins: {
        top: 34,
        right: 16,
        bottom: 32,
        left: 38,
      },
      marks: [
        point({
          size: 8,
          channels: {
            x: { field: "budget" },
            y: { field: "impact" },
            fill: { field: "project" },
          },
          edits: [edit.move({ channels: ["x", "y"] })],
        }),
      ],
    },
  ],
});

// Mount each chart container by `id` inside your own
// layout.
const row = document.createElement("div");
row.style.cssText =
  "display:flex;flex-wrap:wrap;gap:16px;align-items:flex-start;";
row.append(charts.budget.dom(), charts.tradeoff.dom());
mount(row);
```

## Charts that write the same fields

A chart writes the fields its channels encode, so two charts that encode one field both write that field. In this example, two line charts each draw one field over `year`: `unemployment` in the first chart and `inflation` in the second. `move({ pick: "sweep" })` writes the field as you sweep across the chart. A third chart plots `unemployment` against `inflation` with a dot for each year, and `path` joins the dots in year order. `move({ channels: ["x", "y"] })` on the dots writes both fields of the dragged year.

Draw the two lines over time, and the scatter shows the trade-off that the lines imply. Drag a year in the scatter, and both lines change at that year.

### Example: Two line charts and a scatter that write unemployment and inflation

Each line chart writes one field. The scatter writes both fields of the year you drag.

Try: **Sweep** across a line chart to draw its line, or **drag** a year in the scatter.

```javascript
// Each row holds a year, from 2026 to 2032, with the
// unemployment and inflation you forecast for that
// year.
const ds = Elicit.dataset({
  schema: {
    year: {
      type: "quantitative",
      domain: [2026, 2032],
    },
    unemployment: {
      type: "quantitative",
      domain: [3, 8],
    },
    inflation: {
      type: "quantitative",
      domain: [1, 6],
    },
  },
  data: [
    { year: 2026, unemployment: 7.4, inflation: 1.6 },
    { year: 2027, unemployment: 6.6, inflation: 1.9 },
    { year: 2028, unemployment: 5.8, inflation: 2.4 },
    { year: 2029, unemployment: 5.1, inflation: 3.0 },
    { year: 2030, unemployment: 4.6, inflation: 3.7 },
    { year: 2031, unemployment: 4.3, inflation: 4.4 },
    { year: 2032, unemployment: 4.1, inflation: 5.0 },
  ],
});

// Each line chart draws one field over time. Sweep
// across the chart to draw the line.
const overTime = (field, title, stroke) =>
  ds.chart({
    width: 440,
    height: 150,
    margins: {
      top: 10,
      right: 16,
      bottom: 26,
      left: 44,
    },
    axes: {
      x: { tickFormat: "d" },
      y: { title },
    },
    marks: [
      lineY({
        stroke,
        strokeWidth: 2.5,
        channels: {
          x: { field: "year" },
          y: {
            field,
            edit: move({ pick: "sweep" }),
          },
        },
      }),
    ],
  });

// The scatter draws a dot for each year, with a path
// that joins the dots in year order. Drag a dot to set
// the year's unemployment and inflation together.
const tradeOff = ds.chart({
  width: 440,
  height: 260,
  margins: {
    top: 14,
    right: 16,
    bottom: 34,
    left: 44,
  },
  axes: {
    x: { title: "Unemployment (%)" },
    y: { title: "Inflation (%)" },
  },
  marks: [
    path({
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      channels: {
        x: { field: "unemployment" },
        y: { field: "inflation" },
      },
    }),
    point({
      fill: "#1B3F60",
      size: 6,
      channels: {
        x: { field: "unemployment" },
        y: { field: "inflation" },
      },
      edits: [move({ channels: ["x", "y"] })],
    }),
    text({
      dx: 10,
      dy: -8,
      fontSize: 11,
      textAnchor: "start",
      format: "d",
      channels: {
        x: { field: "unemployment" },
        y: { field: "inflation" },
        text: { field: "year" },
      },
    }),
  ],
});

mount(
  overTime(
    "unemployment",
    "Unemployment (%)",
    "#50AEB7",
  ).dom(),
);
mount(
  overTime(
    "inflation",
    "Inflation (%)",
    "#EE7B5E",
  ).dom(),
);
mount(tradeOff.dom());
```

## Charts that draw different tables

A dataset with `structure: "network"` holds a `nodes` table and a `links` table. Each mark draws one table, which the mark's `table` option names. In this example, the network chart draws both tables, and a bar chart draws the `nodes` table alone. When you add a factor in the network chart, the bar chart draws a bar for the new factor. The factor's circle grows with the importance you set on the factor's bar.

`create()` gives each new node a key: `"Item 1"`, then `"Item 2"`, and so on. A new node starts with the `default` that the schema declares for `importance`.

### Example: A causal map with a bar for each factor's importance

The network chart writes the nodes and links tables. The bar chart writes the importance of each node.

Try: **Shift-drag** from one factor to another to add a cause. **Click** empty space to add a factor. **Drag** a bar to set the factor's importance.

```javascript
// The nodes table holds the factors, and the links
// table holds which factor causes which.
const ds = Elicit.dataset({
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: {
          type: "categorical",
          key: true,
          open: true,
        },
        x: {
          type: "quantitative",
          domain: [0, 100],
        },
        y: {
          type: "quantitative",
          domain: [0, 100],
        },
        importance: {
          type: "quantitative",
          domain: [0, 10],
          default: 5,
        },
      },
      links: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  data: {
    nodes: [
      {
        id: "Interest rates",
        x: 16,
        y: 80,
        importance: 8,
      },
      { id: "Migration", x: 16, y: 20, importance: 5 },
      { id: "New supply", x: 50, y: 88, importance: 6 },
      {
        id: "Speculation",
        x: 50,
        y: 12,
        importance: 3,
      },
      {
        id: "House prices",
        x: 84,
        y: 50,
        importance: 9,
      },
    ],
    links: [
      {
        source: "Interest rates",
        target: "House prices",
      },
      { source: "Migration", target: "House prices" },
    ],
  },
});

// The network chart draws both tables. Drag a factor to
// move the factor. Shift-drag from one factor to
// another to add a cause. Click empty space to add a
// factor.
const graph = ds.chart({
  width: 440,
  height: 260,
  margins: {
    top: 24,
    right: 44,
    bottom: 24,
    left: 44,
  },
  axes: false,
  marks: [
    link({
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
    }),
    node({
      fill: "#50AEB7",
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            when: when.noShift,
          }),
        },
        y: { field: "y" },
        size: {
          field: "importance",
          scale: { range: [4, 16] },
        },
        text: { field: "id" },
      },
      edits: [
        edit.network.connect({ when: when.shift }),
        create(),
      ],
    }),
  ],
});

// The bar chart draws the nodes table. Drag a bar to
// set a factor's importance.
const weights = ds.chart({
  width: 440,
  height: 200,
  margins: {
    top: 10,
    right: 16,
    bottom: 30,
    left: 100,
  },
  axes: { x: { title: "Importance" } },
  marks: [
    barX({
      table: "nodes",
      fill: "#50AEB7",
      channels: {
        y: { field: "id" },
        x: {
          field: "importance",
          edit: move(),
        },
      },
    }),
  ],
});

mount(graph.dom());
mount(weights.dom());
```

## Charts without edits

A chart with no edits draws the dataset and redraws after every commit, like any other chart. In this example, you set a rent change for each Vancouver local area on the bars, and the map colours each area by your estimate. Both charts colour by `change` on a diverging scale, so each bar takes the colour of its area on the map.

### Example: A bar chart that sets rent changes and a map that shows the changes

The bars carry a move() edit. The map has no edits.

Try: **Drag** a bar left or right. The bar's area on the map changes colour.

```javascript
// Each row holds a Vancouver local area's outline and
// your estimate of the area's rent change.
const guess = {
  Kitsilano: -3,
  "West Point Grey": -4,
  "Dunbar-Southlands": -3,
  Kerrisdale: -5,
  "Arbutus Ridge": -4,
  Shaughnessy: -6,
  Fairview: 1,
  "West End": 2,
  Downtown: 3,
  "South Cambie": 0,
  Oakridge: -1,
  Marpole: 2,
  "Riley Park": 3,
  "Mount Pleasant": 5,
  Strathcona: 7,
  "Grandview-Woodland": 6,
  "Kensington-Cedar Cottage": 4,
  Sunset: 3,
  "Victoria-Fraserview": 4,
  "Hastings-Sunrise": 6,
  "Renfrew-Collingwood": 5,
  Killarney: 4,
};
const areas = vancouver.features
  .map((f) => ({
    area: f.properties.name,
    geometry: f.geometry,
    change: guess[f.properties.name] ?? 0,
  }))
  .sort((a, b) => a.area.localeCompare(b.area));

const ds = Elicit.dataset({
  schema: {
    area: { type: "categorical" },
    geometry: { type: "categorical" },
    change: {
      type: "quantitative",
      domain: [-10, 10],
    },
  },
  data: areas,
});

const colour = {
  field: "change",
  scale: {
    type: "diverging",
    scheme: "dddiverging",
  },
};

// Drag a bar to set the area's estimate.
const bars = ds.chart({
  width: 440,
  height: 400,
  margins: {
    top: 10,
    right: 16,
    bottom: 30,
    left: 160,
  },
  axes: { x: { title: "Rent change next year (%)" } },
  marks: [
    barX({
      channels: {
        y: {
          field: "area",
          scale: { reverse: true },
        },
        x: {
          field: "change",
          edit: move(),
        },
        fill: colour,
      },
    }),
  ],
});

// The map has no edits and recolours after every
// change.
const map = ds.chart({
  width: 440,
  height: 300,
  margins: {
    top: 8,
    right: 8,
    bottom: 8,
    left: 8,
  },
  projection: {
    type: "mercator",
    domain: vancouver,
    inset: 6,
  },
  marks: [
    geoPolygon({
      stroke: "#fff",
      strokeWidth: 1,
      channels: {
        geometry: {
          field: "geometry",
          scale: null,
        },
        fill: colour,
      },
    }),
  ],
});

mount(map.dom());
mount(bars.dom());
```

## Writing from outside a chart

`ds.set(field, value, { index, table })` writes one cell from your own code, such as a slider, an input or a script. `index` counts rows from 0, in the order `getData()` reports them, and defaults to 0. `table` defaults to the primary table. Elicit.js stores the value as the field's type, so a slider's `"40"` becomes the number `40`.

`ds.set` and the `set()` and `editText()` edits treat a value outside the field's declared domain the same way:

- A closed categorical or ordinal domain rejects the value and logs a warning.
- A quantitative or temporal domain clamps the value to the domain's ends, as a drag does. A zoom keeps the declared ends. A domain set wider than the declared domain moves the ends out. An end written as `null` sets no limit, so `[0, null]` clamps only below 0.
- An `open` domain accepts the value, and the scale gives the value its own place while a row holds the value.

`ds.set` runs the dataset's constraints and then the lock, as an edit does. An edit's own `constrain` option does not run, because no edit takes part. Each `set` call is one undo step, fires `change` once and redraws every chart.

`set` returns `true` when the write commits. `set` returns `false` when a constraint rejects the value or the value is unchanged. `set` also returns `false`, and logs a warning, when the row is locked, the field is undeclared, the index is out of range or the field's type cannot hold the value.

`set` changes cells on rows that already exist. To add, update or remove rows in one undoable step, call `ds.apply(ops, { actor })` with `{ op: "add", row }`, `{ op: "set", index | key, values }` or `{ op: "remove", index | key }`. `ds.apply` validates keys, references, `onDelete` policies, constraints and locks across the finished batch, so adding a link and its target node in one batch commits in either order, and an invalid reference rejects the batch without writing. `ds.set`, `ds.setDomain`, `ds.apply` and `ds.transaction` all accept `{ actor }` (`"person"`, `"agent"` or `"seed"`), which attributes writes on `ChangeInfo`, `ds.getTouched()` and actor-aware [`lock`](https://elicitjs.github.io/editing/existence.md#predicate) predicates. To replace every row and clear the undo history, call `setData`. To run a named edit through a chart's scales, use [`chart.control`](https://elicitjs.github.io/editing/external-controls.md).

### Example: A slider beside two charts

The slider calls ds.set("share", value, { index: 0 }), and maintainSum rescales the other shares.

Try: **Move** the slider, or **drag** a bar. The pie, the bars and the slider show the same shares.

```javascript
// The three shares always sum to 100. The dataset
// declares `maintainSum`, so the sum holds for a drag
// in either chart and for the slider.
const ds = Elicit.dataset({
  schema: {
    party: ["D", "R", "O"],
    share: [0, 100],
  },
  data: [
    { party: "D", share: 45 },
    { party: "R", share: 40 },
    { party: "O", share: 15 },
  ],
  constraints: [
    clamp({
      min: 0,
      field: "share",
    }),
    maintainSum({
      total: 100,
      strategy: "redistribute",
    }),
  ],
});

const pie = ds.chart({
  width: 340,
  height: 200,
  margins: {
    top: 10,
    right: 10,
    bottom: 10,
    left: 10,
  },
  axes: false,
  marks: [
    arc({
      outerRadius: 85,
      channels: {
        theta: "share",
        fill: "party",
      },
    }),
  ],
});
const bars = ds.chart({
  width: 340,
  height: 180,
  margins: {
    top: 10,
    right: 16,
    bottom: 28,
    left: 36,
  },
  marks: [
    barY({
      channels: {
        x: "party",
        y: {
          field: "share",
          edit: move(),
        },
        fill: "party",
      },
    }),
  ],
});
mount(pie.dom());
mount(bars.dom());

// A plain HTML slider. `ds.set` writes the share of row
// 0, the constraints correct the other rows, and both
// charts redraw.
const label = document.createElement("label");
label.style.cssText =
  "display:flex;gap:10px;align-items:center;margin-top:10px;font:13px system-ui";
label.textContent = "D's share";
const slider = document.createElement("input");
slider.type = "range";
slider.min = 0;
slider.max = 100;
slider.step = 1;
slider.oninput = () =>
  ds.set("share", slider.value, { index: 0 });
label.append(slider);
mount(label);

// A drag in either chart moves the slider too.
const sync = () => {
  slider.value = ds.getData()[0].share;
};
ds.on("change", sync);
sync();
```

## Shared undo history and selection

The dataset keeps the undo history. A gesture in any chart adds one step, and `ds.undo()` reverts the last gesture, whichever chart it happened in. `setData` clears the history.

In this example, click the map to add a place you expect to flood, and the bar chart adds a bar for the place. Drag the bar to set the flood depth, and the place's circle on the map grows. Undo reverts the depth first, then the new place, in both charts. `count({ max: 8 })` caps the number of places at 8.

### Example: Places added on a map, with depths set on bars

The map writes lon and lat, and the bars write depth. ds.undo() reverts the last edit from either chart.

Try: **Click** the map to add a place, **drag** the place's bar, then press **Undo** twice.

```javascript
// Each row holds a place you expect to flood and the
// flood's depth there.
const ds = Elicit.dataset({
  schema: {
    id: {
      type: "categorical",
      key: true,
    },
    lon: {
      type: "quantitative",
      domain: [-123.27, -123.02],
    },
    lat: {
      type: "quantitative",
      domain: [49.2, 49.32],
    },
    depth: {
      type: "quantitative",
      domain: [0, 3],
      default: 0.5,
    },
  },
  data: [
    {
      id: "Item 1",
      lon: -123.115,
      lat: 49.272,
      depth: 1.2,
    },
    {
      id: "Item 2",
      lon: -123.13,
      lat: 49.206,
      depth: 0.8,
    },
  ],
  constraints: [count({ max: 8 })],
});

// Click the map to add a place, and drag a pin to move
// the place. The circle grows with the depth you set on
// the bars.
const map = ds.chart({
  width: 440,
  height: 300,
  margins: {
    top: 8,
    right: 8,
    bottom: 8,
    left: 8,
  },
  projection: {
    type: "mercator",
    domain: vancouver,
    inset: 6,
  },
  marks: [
    geoBasemap({
      geojson: vancouver,
      fill: "#EDF7F8",
      stroke: "#6F8294",
      strokeWidth: 0.7,
    }),
    geoPoint({
      fill: "#2B5D87",
      fillOpacity: 0.7,
      stroke: "#fff",
      strokeWidth: 1.5,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
        size: {
          field: "depth",
          scale: { range: [3, 18] },
        },
      },
      edits: [edit.geo.move(), edit.geo.create()],
    }),
    geoText({
      dy: -14,
      fontSize: 11,
      fill: "#20555A",
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
        text: { field: "id" },
      },
    }),
  ],
});

// The bar chart draws a bar for each place as soon as
// the place exists. Drag a bar to set the depth.
const depths = ds.chart({
  width: 440,
  height: 200,
  margins: {
    top: 10,
    right: 16,
    bottom: 30,
    left: 56,
  },
  axes: { x: { title: "Flood depth (m)" } },
  marks: [
    barX({
      fill: "#2B5D87",
      channels: {
        y: { field: "id" },
        x: {
          field: "depth",
          edit: move(),
        },
      },
    }),
  ],
});

mount(map.dom());
mount(depths.dom());

// Both charts share the dataset's undo history.
const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;gap:8px;margin-top:10px;font:12px system-ui";
const undo = document.createElement("button");
const redo = document.createElement("button");
undo.textContent = "↶ Undo";
redo.textContent = "↷ Redo";
undo.onclick = () => ds.undo();
redo.onclick = () => ds.redo();
const sync = () => {
  undo.disabled = !ds.canUndo();
  redo.disabled = !ds.canRedo();
};
ds.on("change", sync);
sync();
controls.append(undo, redo);
mount(controls);
```

The dataset also keeps the selection. Select a row in one chart, and every chart outlines the row. `ds.on("select")` fires once per change of selection. See [Selection](https://elicitjs.github.io/editing/selection.md).

## Linked hover

Charts that draw one dataset link their hover. Point at a row in one chart, and every chart outlines that row and fades the other rows. A chart with no edits takes part, because every mark that draws rows responds to the pointer. Hover writes no data and adds no undo step.

### Example: Rent and income by district, hovered across two charts

Neither chart sets effects: the hover links by default. The bars carry a move() edit, and the dots have no edit.

Try: **Hover** a bar or a dot. The other chart outlines the same district.

```javascript
// Each row holds a district's rent and income.
const ds = Elicit.dataset({
  schema: {
    district: [
      "Ash",
      "Birch",
      "Cedar",
      "Dale",
      "Elm",
      "Fern",
    ],
    rent: [0, 3000],
    income: [0, 100],
  },
  data: [
    { district: "Ash", rent: 2400, income: 82 },
    { district: "Birch", rent: 1500, income: 48 },
    { district: "Cedar", rent: 1900, income: 71 },
    { district: "Dale", rent: 900, income: 35 },
    { district: "Elm", rent: 2100, income: 55 },
    { district: "Fern", rent: 1200, income: 62 },
  ],
});

// Neither chart sets `effects`, because charts that
// draw one dataset link their hover by default.
const bars = ds.chart({
  width: 440,
  height: 200,
  margins: {
    top: 10,
    right: 16,
    bottom: 30,
    left: 44,
  },
  axes: { y: { title: "Rent" } },
  marks: [
    bar({
      fill: "#50AEB7",
      channels: {
        x: "district",
        y: {
          field: "rent",
          edit: move(),
        },
      },
    }),
  ],
});

// The scatter has no edits and still takes part in the
// linked hover.
const scatter = ds.chart({
  width: 440,
  height: 220,
  margins: {
    top: 10,
    right: 16,
    bottom: 36,
    left: 44,
  },
  axes: {
    x: { title: "Income" },
    y: { title: "Rent" },
  },
  marks: [
    point({
      fill: "#F4A259",
      size: 7,
      channels: {
        x: "income",
        y: "rent",
      },
    }),
  ],
});

mount(bars.dom());
mount(scatter.dom());
```

`effects.hovered.link` sets how a chart takes part in the linked hover:

- `true` sends the chart's hover to the other charts and shows their hover.
- `"receive"` shows the other charts' hover and sends none.
- `false` keeps the hover inside the chart.

`link` defaults to `true` when two or more charts draw the dataset.

```js
ds.chart({
  marks,
  effects: { hovered: { link: "receive" } },
});
```

`effects.hovered.others` styles the faded rows, and `others: false` draws the outline alone. See [Highlight and mute](https://elicitjs.github.io/effects.md#mute).

`ds.getHover()` returns the hovered row, and `ds.on("hover", cb)` fires when the hovered row changes. A row of the primary table is named by its index, and a row of another table by `{ table, index }`, as in the selection. `ds.hover(row)` sets the hovered row from outside a chart, such as from a table beside the charts. `ds.hover(null)` clears the hover.

For a highlight that stays after the pointer leaves, use the selection: put `edit.select()` on the mark and set `effects: { selected: { others: { opacity: 0.25 } } }`.

## What each chart keeps

Every chart that draws a dataset shares:

- the rows, the schema and the schema's domains, so a zoom in one chart zooms every chart;
- `constraints`, `lock` and `context`;
- the undo history, the selection and the [linked hover](#hover);
- `onChange` and `on("change")`, which fire once per commit from any chart.

Each chart keeps its own marks, size, `theme`, `guides`, `effects` and stages. `chart.on("stage")` and the stage methods belong to the chart. `chart.control` and `chart.emit` replay a gesture on the chart, through the chart's edits and scales.

A chart also carries the dataset's methods, so `chart.getData()` and `chart.undo()` work on a chart from `Elicit(spec)`. `chart.dataset` returns the dataset. If you pass a dataset key such as `constraints` to `ds.chart()`, Elicit.js ignores the key and logs a warning that points to `Elicit.dataset`.

TypeScript infers the type of `getData()`, and of a `change` listener's argument, from your schema. A bare field map, or a single table named `data`, gives an array. A network, or a renamed table, gives rows keyed by table name. For a schema built at run time, call `Array.isArray(rows)` to tell the two shapes apart.

Each event passes these arguments to its listener:

- `change` (and `onChange`) pass the committed rows, then a `ChangeInfo` object (`{ actor, step, source, ops? }`). `actor` names who initiated the write (`"person"`, `"agent"` or `"seed"`), `step` counts commits from 1, and `source` names the write path (`"edit"`, `"set"`, `"domain"`, `"apply"`, `"undo"` or `"redo"`).
- `select` passes the first selected row reference or `null`, then the array of all selected references.
- `hover` passes one row reference or `null`.
- `stage` passes the stage index, then the stage's label or `null`.
- `render` and `destroy` pass no arguments.

`ds.getTouched()` returns the rows and fields edited since the seed or last `setData()`, each with its `table`, reported `index`, optional `key`, `fields` and last `actor`. A row stays touched even when a drag returns the row to its starting value. `undo()` and `redo()` restore the touched list with each snapshot.

`ds.getStructure()` returns a read-only summary of the dataset’s structure: `structure`, `primary`, `nodes`, `tables`, `keys`, `refs` and `links`. Use `getStructure()` in custom UI or host code instead of inspecting raw schema objects.

`chart.destroy()` fires `destroy` once, removes the listeners added through `chart.on()` and stops the chart from drawing. Later calls to `chart.on()` do nothing. Listeners added through `ds.on()` stay active.

The other charts keep working after one chart is destroyed. The destroyed chart's dataset methods still reach the shared rows, domains, history, selection and hover, so `chart.undo()` on a destroyed chart changes the charts still on screen. Keep a reference to `ds` for work that outlasts one chart.

A chart draws the dataset's rows as they are, and a [chart without edits](#view) draws the same rows another way. To draw a summary of the rows, such as a histogram of another chart's points, compute the summary in a `change` listener and give the summary its own dataset.

A [hierarchy](https://elicitjs.github.io/marks/hierarchy.md) fits its node boxes to one chart's pixels: the chart where the last gesture happened. After seed data, `setData` or `set`, the boxes fit the first chart that draws them. The other charts draw the stored boxes unchanged.
