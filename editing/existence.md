# Adding, removing & locking rows

> Source: https://elicitjs.github.io/editing/existence/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`create()` converts a click into a new row, and `remove()` deletes the clicked row. `lock` on the spec makes **given** rows read-only, such as the record so far, points already measured or last quarter’s actuals. No gesture can change or delete a locked row. `getData()` still returns locked rows, so declare given rows as [`context`](#context) to leave them out of the answer.

## API reference

### `create(options)`

Mints a new row on a click on the plot. create converts the pointer through each positional channel and fills the other fields from defaults and the schema.

JSON keyword: `edit.create`

```ts
create({ channels, defaults, gesture }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `string[]` | `['x','y','xOffset','yOffset']` | The positional channels that the pointer sets. create uses only the channels that the mark encodes. |
| `defaults` | `object` | `{}` | Values for the non-positional fields of each new row. |
| `gesture` | `'click' \| 'dblclick'` | `'click'` | The gesture on the plot that creates the row. With "commit", create runs only when a control or the UI layer fires the edit. |

### `duplicate(options)`

Alt+drag copies the row of a mark and drags the copy to a new position. The original row stays unchanged. Dragging a mark in a multi-row selection copies every selected row.

JSON keyword: `edit.duplicate`

```ts
duplicate({ channels, defaults, mode, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `string[]` | `positional channels` | The positional channels that the drag moves on the copy. channels defaults to every positional channel that the mark encodes: x, y, x1/x2, y1/y2, lon/lat and the offsets. |
| `defaults` | `object` | `{}` | Field values that replace the copied row's values. |
| `mode` | `'relative' \| 'absolute'` | `'relative'` | 'relative' moves the copy by the pointer's travel since the press, so the copy keeps the grab offset and its spans. 'absolute' puts the copy of a single row at the pointer. |
| `when` | `(ctx) => boolean \| null` | `when.alt` | The predicate that decides when the edit runs. when.alt lets duplicate share a mark with edit.move(). Pass another predicate, or null for a plain drag. |

### `remove(options)`

Deletes the targeted row from the dataset. When the clicked mark belongs to a multi-row selection, remove deletes every selected row that is not locked.

JSON keyword: `edit.remove`

```ts
remove({ pick, threshold, when, gesture, children }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `when` | `(ctx) => boolean` |   | The predicate that decides when the edit runs, such as when.alt, so that Alt+click deletes while a plain click recolours. |
| `gesture` | `string` | `'click'` | The gesture that removes the row. |
| `children` | `'remove' \| 'keep'` | `'remove'` | What happens to the nodes inside a removed tree node. `'remove'` removes the inner nodes with the node. `'keep'` moves the inner nodes up to the removed node’s parent, in the removed node’s place, or makes them top-level nodes when the removed node has no parent. See [Adding and removing nodes](https://elicitjs.github.io/marks/hierarchy/editing.md#add-remove). |

### `lock`

Sets which rows of the dataset are read-only. A lock belongs to the **data**, not to a mark or an edit, so `lock` sits on the dataset spec beside `data` and `schema`. The lock holds for every edit from every mark in every chart.

JSON keyword: `spec`

```ts
lock: "seed" | true | ((datum, index, table?, actor?) => boolean)
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `"seed" / true` | `string \| boolean` | Locks the rows that the chart was **seeded** with, its `data`. Rows that an edit creates stay editable. `setData` re-seeds the chart, so `setData` also moves the lock to the new rows. |
| `(datum, index, table?, actor?) => boolean` | `function` | Locks rows by their fields, table or the active `actor` (`'person'`, `'agent'` or `'seed'`), such as `d => d.kind === "actual"` or `(d, i, t, actor) => d.by !== actor`. In a JSON spec, write `{ "expr": "datum.by != actor" }`. Elicit.js calls the predicate again on every render, so an edit that writes a field can lock a row. |

Returns / emits: A lock acts on the data and on the pointer. **Data:** Elicit.js runs the lock as a dataset invariant on every commit, after every other constraint, so the lock overrides every other repair. A proposal that changes a locked row commits its changes to the free rows and restores the locked row. A proposal that deletes a locked row is rejected. **Pointer:** a locked row’s marks take no grab and show no edit cursor. Proximity picks skip a locked row, so `nearest`, `sweep` and `draw` never target one.

### `context`

Declares seeded rows as reference rows. Elicit.js draws context rows read-only, and leaves them out of getData(), onChange and the indices that the selection and control() count.

JSON keyword: `spec`

```ts
context: true | ((datum, index, table) => boolean)
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `context: true` | `true` | Makes every row in data a context row. Rows you add belong to your answer. |
| `context: (d) => boolean` | `Function` | Makes context rows of the seeded rows that the predicate accepts. The predicate runs once, over the rows in data. |

## Marks that take a create edit

`create()` writes a new **row** to the dataset, so `create()` goes on a data mark with a positional axis whose scale converts a pixel back into a value. A chart element or a guide writes no rows. `trend` draws one line from a row’s `intercept` and `slope`. A click converts the pointer into `x` and `y` only, so a `create` on a trend takes both parameters from `defaults` or the schema.

| Mark | Takes create | How the row is placed |
| --- | --- | --- |
| `point` · `shape` | ✓ | Converts the pointer to x and y values. |
| `tick` · `bar` | ✓ | Converts one axis to a band slot and the other to a value. |
| `rule` | ✓ | Converts the pointer on the rule’s value axis. |
| `rect` | ✓ | Takes the extents (`x1`/`x2` or `y1`/`y2`) from `defaults` or the schema. On a rect drawn only from spans, `channels` names the span channels that the click places. |
| `composite` (glyph) | ✓ | Put the create on one component mark. Every component draws the new row. |
| `line` · `path` | ✓ | `edit.line.anchor()` and `edit.line.draw()` add points to a series. |
| Elements: `axisX` · `gridY` · `legendColor` | ✗ | An element’s edit writes the scale’s domain. Elicit.js warns with `edit-never-fires`, and a click mints no row. |
| Guides: `guides.*` | ✗ | A guide writes no data. |
| `trend` | With `defaults` | A click mints a row only when `defaults` or the schema sets `intercept` and `slope`. The new row draws a second line. Otherwise Elicit.js warns with `edit-never-fires`, and the click mints no row. |

## Adding a row with a click

`create()` converts a click on empty space into a new row and appends the row to the table. Over empty space the cursor turns to `crosshair`, or to `pointer` when the click only picks a band or point slot. A constraint such as `count({ max })` limits the number of rows.

Put a `create` on one mark only, because each mark on the table that carries a `create` appends a row on the same click. A `create` with `gesture: "commit"` runs only when a control or the [UI layer](https://elicitjs.github.io/ui.md) fires the edit, so several marks may each carry one.

In a [hierarchy](https://elicitjs.github.io/marks/hierarchy/editing.md#add-remove), a node created inside a container joins the container, and removing a container removes the nodes inside the container.

### Example: A scatter that adds a point on each click

create({ defaults }) mints a row at the pointer with group set to "a". count({ max: 8 }) keeps at most eight rows, so a ninth click drops the oldest point.

Try: **Click** empty space to add a point, then **drag** the point to move it.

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
  data: [{ x: 30, y: 30, group: "a" }],
  schema: {
    // The schema declares `group`, so every row that
    // `create()` mints has a `group` field.
    group: { type: "categorical" },
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  // `count` keeps at most 8 rows.
  constraints: [count({ max: 8 })],
  marks: [
    point({
      fill: "#1B3F60",
      size: 8,
      channels: {
        x: {
          field: "x",
          edit: move(),
        },
        y: {
          field: "y",
          edit: move(),
        },
      },
      edits: [create({ defaults: { group: "a" } })],
    }),
  ],
});
mount(chart.dom());
```

## Copying a row with Alt+drag

`edit.duplicate()` copies a row when you `Alt`+drag the row’s mark, and drags the copy into place. The original row stays unchanged. If the schema declares a `key` field, the copy receives a new key. Pass `defaults` to override fields on the copy, or `when` to change the modifier.

Pair `edit.duplicate()` with `edit.move()` on the same mark: a plain drag moves the mark, and `Alt`+drag copies the mark. When several rows are selected, `Alt`+dragging a selected mark copies every selected row in one undo step. The cursor turns to `copy` while you hold `Alt` over a mark.

### Example: Points that move on a drag and copy on Alt+drag

edit.move() moves a point on a plain drag. edit.duplicate() copies the point, group included, on Alt+drag and drags the copy.

Try: **Drag** a dot to move it. **`Alt`+drag** a dot to copy the dot with its group and colour.

```javascript
const chart = Elicit({
  width: 400,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 40,
  },
  data: [
    { x: 25, y: 70, group: "A" },
    { x: 50, y: 50, group: "B" },
    { x: 75, y: 30, group: "A" },
  ],
  schema: {
    x: [0, 100],
    y: [0, 100],
    group: ["A", "B"],
  },
  marks: [
    point({
      size: 9,
      channels: {
        x: "x",
        y: "y",
        fill: "group",
      },
      edits: [edit.move(["x", "y"]), edit.duplicate()],
    }),
  ],
});
mount(chart.dom());
```

## Splitting create, move and remove by gesture

`remove()` deletes a row on a plain click. When several edits share a mark, give each edit its own gesture with `gesture` or `when`: for example, double-click to add, drag to move and `Alt`+click to remove.

### Example: A point mark that adds, moves and removes points

create({ gesture: "dblclick" }) adds a point on a double-click. remove({ when: when.alt }) deletes a point on Alt+click, and move() moves a point on a drag.

Try: **Double-click** empty space to add a point. **`Alt`+click** a point to delete it, and **drag** a point to move it.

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
    { x: 30, y: 40 },
    { x: 65, y: 65 },
  ],
  schema: {
    // The schema declares `s`, so each row that
    // `create()` mints has an `s` field.
    s: { type: "categorical" },
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    point({
      fill: "#1B3F60",
      size: 8,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [
        move({ channels: ["x", "y"] }),
        create({ gesture: "dblclick" }),
        remove({ when: when.alt }),
      ],
    }),
  ],
});
mount(chart.dom());
```

### Example: Dots that recolour on a click and delete on Alt+click

cycle({ when: when.noAlt }) on fill steps a dot through the groups on a plain click. remove({ when: when.alt }) deletes the dot on Alt+click.

Try: **Click** a dot to change its colour. **`Alt`+click** a dot to delete it.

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
    { x: 25, y: 40, group: "alpha" },
    { x: 55, y: 65, group: "beta" },
    { x: 80, y: 30, group: "gamma" },
  ],
  schema: {
    // The schema declares `s`, though no mark here
    // encodes `s`.
    s: { type: "categorical" },
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
    group: {
      type: "categorical",
      domain: ["alpha", "beta", "gamma"],
    },
  },
  marks: [
    point({
      size: 10,
      channels: {
        x: {
          field: "x",
          edit: move(),
        },
        y: {
          field: "y",
          edit: move(),
        },
        fill: {
          field: "group",
          edit: cycle({ when: when.noAlt }),
        },
      },
      edits: [remove({ when: when.alt })],
    }),
  ],
});
mount(chart.dom());
```

## Locking the seed rows

`lock: "seed"` locks the rows that you pass as `data`. Rows that a `create` mints afterwards stay editable. One dataset then holds both the observed points and your answer.

### Example: Observed points and your own points in one scatter

The five grey points are the seed, and lock: "seed" keeps them in place. Click to add your own points, which you can move and delete.

Try: **Click** empty space to add a point. **Drag** one of your points to move it, or **`Alt`+click** one of your points to remove it. The grey points stay where they are.

```javascript
const chart = Elicit({
  width: 400,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 40,
  },
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 10],
    },
    y: {
      type: "quantitative",
      domain: [0, 10],
    },
    // The schema `default` fills `source` on every row
    // that an edit mints, so each point you add has
    // `source: "yours"`.
    source: {
      type: "categorical",
      domain: ["observed", "yours"],
      default: "yours",
    },
  },
  data: [
    { x: 1.2, y: 2.4, source: "observed" },
    { x: 2.6, y: 3.1, source: "observed" },
    { x: 3.4, y: 4.6, source: "observed" },
    { x: 4.1, y: 4.2, source: "observed" },
    { x: 5.3, y: 6.0, source: "observed" },
  ],
  // `lock: "seed"` locks the observed rows, the rows
  // given in `data`.
  lock: "seed",
  axes: {
    x: { grid: true },
    y: { grid: true },
  },
  marks: [
    point({
      size: 7,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        fill: {
          field: "source",
          scale: { range: ["#94A5B3", "#50AEB7"] },
        },
      },
      edits: [
        // A click on empty space adds a point.
        create({ when: when.noAlt }),
        // A drag moves one of your points on x and y.
        move({ channels: ["x", "y"] }),
        // Alt+click removes one of your points.
        remove({ when: when.alt }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Locking rows by what they are

Pass a predicate to `lock` to lock rows by their fields. In this example, the quarters that already happened are actuals, and the other quarters are your forecast. One bar mark draws both from one dataset.

The predicate receives `(datum, index, table, actor)`. `actor` names who attempts the write (`"person"` for pointer and keyboard gestures, `"agent"` for co-authoring writes through [`ds.apply`](https://elicitjs.github.io/dataset.md#set) or [`exchange(chart)`](https://elicitjs.github.io/agents/co-authoring.md#exchange)). A predicate such as `(d, i, table, actor) => d.by !== actor` locks agent-authored rows against pointer edits while letting the agent revise those rows. In a JSON spec, write `{ "expr": "datum.by != actor" }`.

### Example: Locked actuals beside an editable forecast

lock: (d) => d.kind === "actual" locks Q1 and Q2, the two grey bars. A drag changes only the forecast bars, Q3 and Q4.

Try: **Drag** Q3 or Q4, the teal bars. Q1 and Q2 stay at their reported values.

```javascript
const chart = Elicit({
  width: 400,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 44,
  },
  schema: {
    q: {
      type: "categorical",
      domain: ["Q1", "Q2", "Q3", "Q4"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
    kind: {
      type: "categorical",
      domain: ["actual", "forecast"],
    },
  },
  data: [
    { q: "Q1", n: 42, kind: "actual" },
    { q: "Q2", n: 55, kind: "actual" },
    { q: "Q3", n: 50, kind: "forecast" },
    { q: "Q4", n: 50, kind: "forecast" },
  ],
  // The predicate reads `kind` on each row, so the
  // row's own data decides the lock.
  lock: (d) => d.kind === "actual",
  marks: [
    barY({
      channels: {
        x: { field: "q" },
        y: {
          field: "n",
          edit: move({ guide: true }),
        },
        fill: {
          field: "kind",
          scale: { range: ["#94A5B3", "#50AEB7"] },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Context rows

A locked row stays part of your answer, so `getData()` returns the locked row. When the given rows serve only as reference, declare them **context** instead. `context: true` makes every row in `data` a context row. A predicate makes context rows of the rows it accepts, as in `context: (d) => d.year <= 2020`. The `context` and `lock` predicates both receive a copy of each row they test.

Context rows belong to the same table, so context rows share the table’s columns and schema. Every mark that draws the table draws the context rows, and no gesture can change a context row, as with a locked row. `getData()` and `onChange` leave context rows out, so a chart with one table still reports a plain array of your answers. The selection API and `control()` count only reported rows, so `getData()[i]` and `select(i)` name the same row.

The predicate runs once, over the rows in `data`. A row that you add or drag later stays part of your answer, even when the predicate would accept the row. `setData(rows)` replaces your answers and keeps the context rows. Constraints see context rows too, because context rows belong to the table. `count` and `maintainSum` leave context rows out: `count`’s `max` limits the answer rows, and `maintainSum`’s `total` is the sum of the answers.

When the reference rows carry other columns, such as an observed `price` beside your `lo` and `hi`, declare every column in the schema. Each row fills its own columns, and a mark skips a row whose value is missing. Draw reference data that has no relation to the answer as a [guide](https://elicitjs.github.io/guides/rules.md).

### Example: A record drawn as context beside a forecast you drag

context: (d) => d.year <= 2020 makes the record from 2010 to 2020 context rows, which the line draws read-only. getData() returns only the four forecast years.

Try: **Drag** a forecast point, from 2022 to 2030. The record stays in place.

```javascript
const chart = Elicit({
  width: 440,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 40,
  },
  axes: { x: { tickFormat: "d" } },
  schema: {
    year: {
      type: "quantitative",
      domain: [2010, 2030],
    },
    rate: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  // The rows from 2010 to 2020 hold the record. The
  // rows from 2022 to 2030 hold your forecast.
  data: [
    { year: 2010, rate: 4.2 },
    { year: 2012, rate: 4.8 },
    { year: 2014, rate: 5.1 },
    { year: 2016, rate: 4.6 },
    { year: 2018, rate: 5.5 },
    { year: 2020, rate: 6.1 },
    { year: 2022, rate: 6.1 },
    { year: 2025, rate: 6.1 },
    { year: 2028, rate: 6.1 },
    { year: 2030, rate: 6.1 },
  ],
  // `context` makes the record rows context rows. The
  // line draws them, and `getData()` leaves them out.
  context: (d) => d.year <= 2020,
  guides: [
    guides.region({
      x: [2010, 2020],
      fill: "#94A5B3",
      opacity: 0.12,
    }),
  ],
  marks: [
    lineY({
      stroke: "#50AEB7",
      strokeWidth: 2,
      channels: {
        x: { field: "year" },
        y: {
          field: "rate",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## A “You Draw It” chart

This example recreates the New York Times’ “You Draw It” (2017): the chart shows the record up to 1990, and you draw the rest. Both halves use the same dataset, line mark and `deaths` field. `lock: "seed"` locks the record and leaves the later years free. Proximity picks skip locked rows, so a drag that starts beside the record draws new points instead of grabbing the record.

`edit.line.draw({ stage: 0 })` draws the missing years in stage 0. `chart.nextStage()` moves the chart to stage 1, which turns the draw edit off and shows the answer key.

### Example: A line drawn over the missing years

edit.line.draw({ samples: d3.range(1991, 2017) }) writes one point per year as the pointer crosses the year’s column. If you drag back over the record, the lock restores the record’s rows and keeps the rest of the stroke.

Try: **Drag** left to right across the empty half to draw 1991–2016, then **drag** again to adjust the line. Press **Show me how I did.** to see the answer.

```javascript
// `record` holds U.S. motor-vehicle deaths per year
// from NHTSA FARS, rounded, for 1968 to 1990. You draw
// the years after 1990.
const record = [
  [1968, 52725],
  [1969, 53543],
  [1970, 52627],
  [1971, 52542],
  [1972, 54589],
  [1973, 54052],
  [1974, 45196],
  [1975, 44525],
  [1976, 45523],
  [1977, 47878],
  [1978, 50331],
  [1979, 51093],
  [1980, 51091],
  [1981, 49301],
  [1982, 43945],
  [1983, 42589],
  [1984, 44257],
  [1985, 43825],
  [1986, 46087],
  [1987, 46390],
  [1988, 47087],
  [1989, 45582],
  [1990, 44599],
].map(([year, deaths]) => ({
  year,
  deaths,
}));

const truth = [
  [1991, 41508],
  [1992, 39250],
  [1993, 40150],
  [1994, 40716],
  [1995, 41817],
  [1996, 42065],
  [1997, 42013],
  [1998, 41501],
  [1999, 41717],
  [2000, 41945],
  [2001, 42196],
  [2002, 43005],
  [2003, 42884],
  [2004, 42836],
  [2005, 43510],
  [2006, 42708],
  [2007, 41259],
  [2008, 37423],
  [2009, 33883],
  [2010, 32999],
  [2011, 32479],
  [2012, 33782],
  [2013, 32893],
  [2014, 32744],
  [2015, 35485],
  [2016, 37806],
].map(([year, deaths]) => ({
  year,
  deaths,
}));

const chart = Elicit({
  width: 560,
  height: 340,
  margins: {
    top: 20,
    right: 24,
    bottom: 32,
    left: 56,
  },
  schema: {
    year: {
      type: "quantitative",
      domain: [1968, 2016],
    },
    deaths: {
      type: "quantitative",
      domain: [0, 60000],
    },
  },
  data: record,
  // `lock: "seed"` locks the record, so no drag, sweep
  // or pick changes the record's rows.
  lock: "seed",
  axes: {
    x: {
      tickFormat: "d",
      grid: true,
    },
    y: {
      tickFormat: "~s",
      grid: true,
    },
  },
  // In stage 0 you draw. In stage 1 the chart shows the
  // answer, and the draw edit is off.
  stageLabels: ["draw", "revealed"],
  guides: [
    // The grey region marks the years that the chart
    // gives, as in the NYT original.
    guides.region({
      x: [1968, 1990],
      fill: "#94A5B3",
      opacity: 0.12,
    }),
    // This guide labels the record's first and last
    // values.
    guides.custom(({ data, scales, theme }) =>
      [1968, 1990]
        .map((y) => data.find((d) => d.year === y))
        .filter(Boolean)
        .map((d) => ({
          type: "text",
          text: d3.format(",")(d.deaths),
          x: scales.x.encode(d.year),
          y: scales.y.encode(d.deaths) - 12,
          fontSize: 12,
          textAnchor: "middle",
          fill: theme.ui.ink,
        })),
    ),
    // The answer key is a guide, not data, so
    // `getData()` leaves the answer key out. The guide
    // draws the true line from stage 1 on.
    guides.custom(({ scales, stage }) =>
      stage < 1
        ? []
        : [
            {
              type: "path",
              fill: "none",
              stroke: "#F2B94B",
              strokeWidth: 2.5,
              points: truth.map((d) => [
                scales.x.encode(d.year),
                scales.y.encode(d.deaths),
              ]),
            },
          ],
    ),
  ],
  marks: [
    lineY({
      stroke: "#50AEB7",
      strokeWidth: 3,
      curve: "catmullRom",
      handleSize: 3,
      channels: {
        x: { field: "year" },
        y: { field: "deaths" },
      },
      // The draw edit writes one point per year column.
      // `stage: 0` turns the edit off when the chart
      // moves to stage 1.
      edits: [
        edit.line.draw({
          samples: d3.range(1991, 2017),
          stage: 0,
        }),
      ],
    }),
  ],
});
mount(chart.dom());

const btn = mount(document.createElement("button"));
btn.textContent = "Show me how I did.";
btn.onclick = () => chart.nextStage();
```
