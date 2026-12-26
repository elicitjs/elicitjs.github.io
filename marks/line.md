# Line

> Source: https://elicitjs.github.io/marks/line/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`line` draws a path through the points of each series, with a draggable handle on each point when the mark carries an edit. One `line` mark draws a you-draw-it curve, a chart of several series or a connected scatter. The `series` channel groups rows into lines, and the `order` channel or the `connect` option orders the points of each line. `edit.line.anchor`, `edit.line.newSeries` and `edit.line.draw` add points and whole lines. `lineY` and `lineX` fix the value axis, and `path` defaults to `connect: "sequence"`.

## API reference

### `line(options) · lineY(options) · lineX(options) · path(options) · polygon(options)`

Import `plot` from `elicitjs`. `line` draws one path per series and, above the paths, one draggable `circle` handle per row. The path takes no pointer events, so a press reaches the handles. `lineY` and `lineX` fix the value axis, and `path` defaults to `connect: "sequence"`. `polygon` builds a `path` with `closed: true`.

JSON keyword: `plot.line`, `plot.lineY`, `plot.lineX`, `plot.path`, `plot.polygon`

```ts
line({ channels, orientation, curve, connect, handles, handleSize, handleColor, edits, id }) → Mark
lineY(options) → Mark   // value on y (time series)
path(options) → Mark   // connect: "sequence"
polygon(options) → Mark   // path with closed: true
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | The channel map. See **Channels**. |
| `orientation` | `'vertical' \| 'horizontal'` | `auto` | The axis the value runs along. `'vertical'` puts the value on y. When `orientation` is unset, the value runs along the axis opposite a band scale, else along the one bound positional channel, else along y. `lineY` and `lineX` set `orientation`. |
| `channels.series` | `channel` | `auto` | The column that groups points into lines. `series` is a **channel** because it names a column. Defaults to the field on `fill`, then `stroke`, then `strokeDash`, so a chart coloured by a field draws one line per colour. |
| `channels.order` | `channel` |   | The column that sorts the points of each series, in place of `connect`. `order` is a channel because it names a column, such as a route’s `stop` number, that orders the line and encodes nothing else. |
| `connect` | `'domain' \| 'sequence'` | `'domain'` | How `line` orders the points of a series when no `order` channel is set. `'domain'` sorts the points along the domain axis, and `'sequence'` keeps row order. `connect` takes a mode rather than a column, so `connect` is an option. |
| `closed` | `boolean` | `false (true on polygon)` | Joins each line’s last point to its first and fills the inside with the `fill` you set, or else a tint of the stroke. `edit.line.moveSeries()` drags the region by its inside. |
| `curve` | `string` | `'linear'` | The interpolation between points, such as `"catmullRom"` or `"step"`. |
| `handles` | `boolean \| 'hit'` | `true with an edit` | `true` draws a grabbable circle on every row. `'hit'` draws an invisible circle that still takes a grab. `false` draws no circle, so a sweep or a nearest pick finds no target. Defaults to `true` when the mark carries an edit, else `false`. |
| `handleSize` | `number` | `5` | The radius of each handle, in px. |
| `handleColor` | `string` | `theme` | The fill of every handle. Defaults to the colour of the handle’s series, so each handle matches its line. The theme’s `handleStroke` sets the ring around each handle. |
| `edits, id` |   |   | The edits and the id, as on every mark. The edits that add points and lines are under `edit.line.*`. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x` | `linear \| band \| time` | The domain axis or the value axis. lineY, lineX or orientation sets which, else Elicit.js infers it. |
| `y` | `linear \| band \| time` | The other axis. Put the handles' edit on the value axis. |
| `stroke` | `const \| field` | The line’s colour. A field on `stroke` also groups rows into lines when `series` and `fill` are unset. |
| `strokeWidth, opacity` | `const \| field` | The width and opacity of the path. |
| `strokeDash` | `const \| field` | The dash pattern. A constant takes an SVG dash array, such as `'4 2'`. A field assigns each category a dash pattern through an ordinal scale. Takes `legend: true`. |

Returns / emits: A **mark** with `supportsSeries: true`, which lets the `edit.line.*` edits act on its series. The mark draws one `path` per series, with `pointerEvents: "none"`, and one `circle` handle per row, tagged with the row’s index and `series`.

## A line & its curve

`lineY` draws the value on `y` against a domain on `x`, as in a time series. `curve` sets the interpolation between points and defaults to `"linear"`. `curve` takes `linear`, `catmullRom`, `natural`, `step`, `stepAfter`, `stepBefore`, `basis`, `cardinal`, `monotoneX` or `monotoneY`.

### Example: A line smoothed by the catmullRom curve

curve: "catmullRom" draws a smooth path through the six points. Set curve to "linear" or "step" for straight or stepped segments.

```javascript
const chart = Elicit({
  width: 400,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 0, y: 40 },
    { x: 1, y: 62 },
    { x: 2, y: 48 },
    { x: 3, y: 78 },
    { x: 4, y: 60 },
    { x: 5, y: 84 },
  ],
  schema: {
    // `s` is the series key. Declaring `s` lets an edit
    // that adds a line mint a key for the new line.
    s: { type: "categorical" },
    x: {
      type: "quantitative",
      domain: [0, 5],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    lineY({
      stroke: "#50AEB7",
      strokeWidth: 3,
      curve: "catmullRom",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Missing values

A row whose value is `null`, `undefined` or `NaN` breaks the line at that row. The segments on either side draw separately, and the row gets no handle. A row with a missing domain value, such as no `x` on a `lineY`, is left out, and the line joins the rows on either side.

### Example: A gap where a value is missing

The row at x = 3 has y: null, so the line stops and starts again.

Try: **Drag** a handle on either side of the gap. The gap stays at x = 3.

```javascript
const chart = Elicit({
  width: 400,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 0, y: 40 },
    { x: 1, y: 52 },
    { x: 2, y: 48 },
    // This row has no y value, so the line breaks here.
    { x: 3, y: null },
    { x: 4, y: 66 },
    { x: 5, y: 60 },
    { x: 6, y: 74 },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 6],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    lineY({
      stroke: "#50AEB7",
      strokeWidth: 3,
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Dashed lines

`strokeDash` sets the dash pattern of a line. A constant takes an SVG dash array, such as `strokeDash: '4 2'`. A field assigns each category a dash pattern in domain order: solid, dashed, dotted, dash-dot, then long dash. `stroke` assigns each category a colour the same way. Set `legend: true` on the channel to draw a key of dashed segments.

### Example: An observed line and a dashed forecast line

series: { field: "kind" } splits the rows into two lines, and strokeDash: { field: "kind" } draws the forecast line dashed.

Try: **Drag** a forecast point up or down. The dashed line follows the point.

```javascript
const chart = Elicit({
  width: 420,
  height: 250,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  axes: { x: { tickFormat: "d" } },
  data: [
    { year: 2020, v: 42, kind: "observed" },
    { year: 2021, v: 48, kind: "observed" },
    { year: 2022, v: 45, kind: "observed" },
    { year: 2023, v: 55, kind: "observed" },
    { year: 2023, v: 55, kind: "forecast" },
    { year: 2024, v: 60, kind: "forecast" },
    { year: 2025, v: 64, kind: "forecast" },
    { year: 2026, v: 70, kind: "forecast" },
  ],
  schema: {
    year: {
      type: "quantitative",
      domain: [2020, 2026],
    },
    v: {
      type: "quantitative",
      domain: [0, 100],
    },
    kind: {
      type: "categorical",
      domain: ["observed", "forecast"],
    },
  },
  marks: [
    lineY({
      stroke: "#1B3F60",
      strokeWidth: 2.5,
      channels: {
        x: { field: "year" },
        y: {
          field: "v",
          edit: move(),
        },
        series: { field: "kind" },
        // A field assigns each category a dash pattern
        // in domain order: solid, then dashed.
        strokeDash: { field: "kind" },
      },
    }),
  ],
});
mount(chart.dom());
```

The `series` field groups rows into lines. Without a `series` channel, the field on `fill`, `stroke` or `strokeDash` groups the rows, in that order, so a `strokeDash` field alone also splits the lines.

## You-draw-it (sweep)

Set `edit: move({ pick: "sweep" })` on the value channel to make a you-draw-it line. A sweep writes each point's `y` as the pointer crosses the point's column, so one horizontal drag reshapes the whole line. The sweep leaves `x` unchanged.

### Example: Sweep to draw the curve

The y channel carries move({ pick: "sweep" }), and guide: true draws the edit's guide.

Try: **Sweep** left to right across the chart. Each point jumps to the pointer's height as the pointer crosses the point's column. **Drag** one handle to move one point.

```javascript
const chart = Elicit({
  width: 420,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 0, y: 50 },
    { x: 1, y: 50 },
    { x: 2, y: 50 },
    { x: 3, y: 50 },
    { x: 4, y: 50 },
    { x: 5, y: 50 },
    { x: 6, y: 50 },
    { x: 7, y: 50 },
  ],
  schema: {
    // `s` is the series key. Declaring `s` lets an edit
    // that adds a line mint a key for the new line.
    s: { type: "categorical" },
    x: {
      type: "quantitative",
      domain: [0, 7],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    lineY({
      stroke: "#50AEB7",
      strokeWidth: 3,
      curve: "catmullRom",
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move({
            pick: "sweep",
            guide: true,
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Hiding the handles

When `handles` is unset, `line` draws a handle only on a row that an edit can move. A line with no edit draws no handles. A `lock`ed row, a `context` row and a line whose edits wait for a later `stage` draw no handles either.

- `handles: true` draws a handle on every row, with or without an edit.
- `handles: 'hit'` draws invisible handles that still take a grab, so a sweep or a nearest pick still finds the line.
- `handles: false` draws no handles. An edit that picks by proximity, such as a sweep or a nearest pick, then finds no target, and Elicit.js logs a warning.

`handleSize` sets the radius of a visible handle, in px.

### Example: A line with hidden handles that still takes a sweep

handles: 'hit' hides the handles. The sweep on y still finds each point.

Try: **Sweep** across the chart. The line follows the pointer, and no handles appear.

```javascript
const chart = Elicit({
  width: 400,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 0, y: 50 },
    { x: 1, y: 50 },
    { x: 2, y: 50 },
    { x: 3, y: 50 },
    { x: 4, y: 50 },
    { x: 5, y: 50 },
    { x: 6, y: 50 },
    { x: 7, y: 50 },
  ],
  schema: {
    // `s` is the series key. Declaring `s` lets an edit
    // that adds a line mint a key for the new line.
    s: { type: "categorical" },
    x: {
      type: "quantitative",
      domain: [0, 7],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    lineY({
      stroke: "#8A78C0",
      strokeWidth: 3,
      curve: "catmullRom",
      // `'hit'` hides the handles, and a sweep still
      // finds them.
      handles: "hit",
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move({
            pick: "sweep",
            guide: true,
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Multiple lines (series)

The `series` channel groups points into separate lines, so one mark draws several series. Without `series`, the field on `fill`, `stroke` or `strokeDash` groups the points. A `stroke` field both groups the points and colours each line from the ordinal palette. A sweep picks the line nearest the press and paints only that line until the drag ends.

### Example: Two lines that a sweep reshapes one at a time

stroke: { field: "g" } groups the rows into the plan and actual lines and gives each line its own colour.

Try: **Sweep** over one line. The sweep reshapes that line, and the other line keeps its values.

```javascript
const chart = Elicit({
  width: 420,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { g: "plan", x: 0, y: 30 },
    { g: "plan", x: 1, y: 45 },
    { g: "plan", x: 2, y: 40 },
    { g: "plan", x: 3, y: 60 },
    { g: "actual", x: 0, y: 70 },
    { g: "actual", x: 1, y: 62 },
    { g: "actual", x: 2, y: 75 },
    { g: "actual", x: 3, y: 68 },
  ],
  schema: {
    // `s` is the series key. Declaring `s` lets an edit
    // that adds a line mint a key for the new line.
    s: { type: "categorical" },
    x: {
      type: "quantitative",
      domain: [0, 3],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
    // `g` identifies a group, so the schema declares
    // `g` categorical.
    g: { type: "categorical" },
  },
  marks: [
    lineY({
      strokeWidth: 3,
      curve: "catmullRom",
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move({
            pick: "sweep",
            guide: true,
          }),
        },
        // The `stroke` field groups the rows into lines
        // and colours each line.
        stroke: { field: "g" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Connected scatter (connect: sequence)

With `connect: "sequence"`, `line` joins points in row order instead of domain order, which draws a connected scatter or a free 2D path. In this example, `move` writes both `x` and `y`, so each point moves in 2D and the path follows. `edit.line.anchor()` appends a point where you click, so the path grows in click order.

### Example: A 2D path that you reshape and extend

path defaults to connect: "sequence", so the points join in row order. move() on x and y drags a point in 2D, and edit.line.anchor() appends a point at each click.

Try: **Drag** a point anywhere, or **click** empty space. A click adds a point at the end of the path.

```javascript
const chart = Elicit({
  width: 420,
  height: 300,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { s: 0, x: 20, y: 30 },
    { s: 0, x: 45, y: 70 },
    { s: 0, x: 70, y: 40 },
    { s: 0, x: 85, y: 80 },
  ],
  schema: {
    // `s` is the series key. Declaring `s` lets an edit
    // that adds a line mint a key for the new line.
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
    path({
      stroke: "#1B3F60",
      strokeWidth: 3,
      channels: {
        series: { field: "s" },
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [
        move({
          channels: ["x", "y"],
          pick: "nearest",
          threshold: 40,
        }),
        edit.line.anchor({
          into: "nearest",
          channels: ["x", "y"],
          series: "s",
          threshold: 80,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Closed regions (polygon)

`closed: true` joins a path's last point to its first and fills the inside. `polygon` builds a `path` with `closed: true`. Each vertex comes from one row, so `move` drags a vertex by its handle and `remove` deletes a vertex. `edit.line.moveSeries()` drags the whole region by its inside. On an open line, `moveSeries` drags the line when you press within 6 px of the line.

The inside takes the `fill` you set, or else a tint of the stroke. The `linear`, `catmullRom`, `basis` and `cardinal` curves run round a closed path. Any other curve draws the region with straight sides and logs a warning.

### Example: A region that you reshape and move

The data holds one row per vertex, five in all. Every vertex stays inside the schema's x and y domains.

Try: **Drag** a vertex to reshape the region, or **drag** the inside to move the whole region.

```javascript
const chart = Elicit({
  width: 420,
  height: 300,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  // Each row holds one vertex. `polygon` joins the
  // vertices in row order.
  data: [
    { x: 25, y: 30 },
    { x: 70, y: 22 },
    { x: 82, y: 62 },
    { x: 48, y: 80 },
    { x: 18, y: 60 },
  ],
  schema: {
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
    polygon({
      stroke: "#50AEB7",
      strokeWidth: 2,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [
        // `move` drags one vertex by its handle.
        move({ channels: ["x", "y"] }),
        // `moveSeries` drags the whole region by its
        // inside.
        edit.line.moveSeries(),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Seeding a flat line (samples)

`edit.line.newSeries()` adds a whole line at once, flat at the value under a double-click. `newSeries` places one point at each sample position on the domain axis. `samples` defaults to the scale's ticks, and also takes a count, a list of positions or a time interval such as `{ every: "month" }`. Double-click empty space to add a line, then sweep the line into shape.

### Example: A line seeded by a double-click and shaped by a sweep

edit.line.newSeries({ samples: 6 }) adds six evenly spaced points at the value under the double-click. move({ pick: "sweep" }) on y then reshapes the line.

Try: **Double-click** empty space to add a flat line, then **sweep** across the line to shape it.

```javascript
const chart = Elicit({
  width: 420,
  height: 300,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [],
  schema: {
    // `s` is the series key. Declaring `s` lets an edit
    // that adds a line mint a key for the new line.
    s: { type: "categorical" },
    x: {
      type: "quantitative",
      domain: [0, 10],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    lineY({
      stroke: "#50AEB7",
      strokeWidth: 3,
      curve: "catmullRom",
      channels: {
        series: { field: "s" },
        x: { field: "x" },
        y: {
          field: "y",
          edit: move({
            pick: "sweep",
            guide: true,
          }),
        },
      },
      edits: [
        edit.line.newSeries({
          along: "x",
          value: "y",
          series: "s",
          samples: 6,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Drawing a line in one drag (draw)

`edit.line.draw()` creates lines by dragging. On a line ordered by domain, a drag in empty space draws a new line. As the pointer crosses each sample column, `draw` writes a point at the pointer's value, so one stroke draws the whole curve. On a `path`, a drag appends a point each time the pointer moves `minDist` px, 8 by default.

A later drag within `threshold` of a drawn line reshapes that line, as a sweep does. A drag farther away draws another line. `threshold` defaults to 40 px. Set `into: "new"` to draw a new line on every drag.

### Example: Draw, then reshape

edit.line.draw({ samples: 8 }) starts on an empty line. The first drag draws all eight points. A drag over the line reshapes the line, and a drag in empty space starts a new line.

Try: **Press and drag** to draw a line. **Drag over the line** to reshape the line, or **drag elsewhere** to draw a new line.

```javascript
const chart = Elicit({
  width: 420,
  height: 300,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [],
  schema: {
    // `s` is the series key. Declaring `s` lets an edit
    // that adds a line mint a key for the new line.
    s: { type: "categorical" },
    x: {
      type: "quantitative",
      domain: [0, 10],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    lineY({
      stroke: "#50AEB7",
      strokeWidth: 3,
      curve: "catmullRom",
      channels: {
        series: { field: "s" },
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [
        edit.line.draw({
          along: "x",
          value: "y",
          series: "s",
          samples: 8,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```
