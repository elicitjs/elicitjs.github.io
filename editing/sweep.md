# Mark-specific & path edits

> Source: https://elicitjs.github.io/editing/sweep/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

The `edit.line.*` and `edit.stack.*` edits change a line or a stack as a whole. `edit.line.sweep()` repaints a line's points across the columns that a drag crosses, and `edit.line.anchor()` adds points to a line. `edit.stack.edge()` and `edit.stack.cut()` move value between the slices of a pie or a stacked bar.

## API reference

### `edit.line.sweep(options)`

Repaints the value of every point that the pointer crosses during a drag, as in a you-draw-it chart. `edit.line.sweep()` builds a `move` with `pick: "sweep"`, so the edit converts the pointer through the channel’s scale.

JSON keyword: `edit.line.sweep`

```ts
edit.line.sweep({ guide, when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `guide` | `boolean` | `true` | Draws tracking indicators along the column that the pointer sweeps. |
| `mode` | `'absolute'` | `'absolute'` | A sweep paints the pointer’s position. `mode: "relative"` logs a warning, and the sweep stays `absolute`. |

Returns / emits: An **Edit** with `scope: "line"`. The edit requires a mark that groups points into series.

### `edit.line.draw(options)`

Draws a line with a drag. On a mark with `connect: "sequence"`, such as `path`, the drag records a freehand path. On a mark that connects points in domain order, the drag writes one value for each `samples` column that the pointer crosses. A press within `threshold` of a line reshapes that line.

JSON keyword: `edit.line.draw`

```ts
edit.line.draw({ along, value, samples, minDist, series, threshold, into }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `along / value` | `'x' \| 'y'` | `'x' / 'y'` | `along` sets the axis that the line runs along, and `value` sets the axis that carries each point’s value. |
| `samples` | `number \| any[]` | `the scale's ticks` | The domain positions that the drawn value snaps to: a count, a list of positions, or a time interval. Elicit.js lays a count or an interval on the field's declared domain, so a zoom keeps the grid in place. |
| `minDist` | `number` | `8` | The distance in pixels that the pointer travels before Elicit.js samples another freehand point. |
| `series` | `string` | `the mark's series field` | The column that holds the series key. Set `series` when the drawn line groups by a column other than the field of the mark’s grouping channel. |
| `into` | `'nearest' \| 'new'` | `'nearest'` | `'nearest'` reshapes the line within `threshold` of the press, and draws a new line from a press in empty space. `'new'` always draws a new line. |

### `edit.line.anchor(options)`

Adds one anchor point to a line at each click.

JSON keyword: `edit.line.anchor`

```ts
edit.line.anchor({ into, series, gesture, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `into` | `'nearest' \| 'new'` | `'nearest'` | `'nearest'` adds the point to the closest line within `threshold`. `'new'` starts a new series. Under `'nearest'`, a click with no line within `threshold` also starts a new series. |
| `series` | `string` | `the mark's series field` | The column that receives the new point's series key. |

### `edit.line.newSeries(options)`

Seeds a whole line at once on a double-click: one anchor at each sampled domain position, all at the pointer’s value. Pair `newSeries` with `sweep` to shape the flat line.

JSON keyword: `edit.line.newSeries`

```ts
edit.line.newSeries({ along, value, samples, series }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `along / value` | `'x' \| 'y'` | `'x' / 'y'` | `along` sets the axis that the line runs along, and `value` sets the axis that carries the line’s value. |
| `samples` | `number \| any[]` | `the scale's ticks` | The domain positions that receive an anchor: a count, a list of positions, or a time interval. Elicit.js lays a count or an interval on the field's declared domain, so a zoom keeps the anchors in place. |
| `series` | `string` | `the mark's series field` | The column that receives the new series key. |

### `edit.line.removeSeries(options)`

Deletes a whole line. A click on any point of the line reads the point’s series key and deletes every row with that key. `remove`, by contrast, deletes one anchor.

JSON keyword: `edit.line.removeSeries`

```ts
edit.line.removeSeries({ series, gesture, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `series` | `string` | `the mark's series field` | The column that identifies the line. |
| `gesture / when` | `string / (ctx) => boolean` | `'click' / —` | When another click edit shares the mark, give each edit a `when`, so a modifier key chooses between removing one point and removing the whole line. |

### `edit.line.moveSeries(options)`

Moves a whole line with a drag. A press on a line, or inside a closed line, moves every row of the line’s series by the pointer’s travel. Each vertex stays inside its field’s domain. A press away from every line goes to the mark’s other edits, so `moveSeries` can share a mark with `move` on the handles and with a `draw` that sets `when: when.far`.

JSON keyword: `edit.line.moveSeries`

```ts
edit.line.moveSeries({ channels, threshold, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `string[]` | `['x', 'y']` | The positional channels that the drag moves. |
| `threshold` | `number` | `6` | The distance in pixels within which a press counts as on an open line. A press anywhere inside a closed line also grabs the line. |

### `edit.stack.cut(options)`

Splits a stacked segment in two at a click inside the segment. The new segment’s category goes in the field of the mark’s `stack` channel, and comes from the schema domain of that field. On a mark with no `stack` channel, `cut` logs a warning and writes nothing.

JSON keyword: `edit.stack.cut`

```ts
edit.stack.cut({ label, defaults, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` |   | The placeholder name for a new segment on an `open` domain, which lists no next category. |
| `defaults` | `object` | `{}` | Values for the other fields of the new row, applied over the schema's defaults. |

### `edit.stack.edge(options)`

Moves value between the two segments on either side of a dragged boundary. One segment grows by the amount that the other segment loses, and the other segments keep their values, so the group’s total stays the same.

JSON keyword: `edit.stack.edge`

```ts
edit.stack.edge(options?) → Edit
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `—` | `EditOptions` | The options that every edit takes. Elicit.js finds the dragged boundary from the mark's layout. |

### `edit.stack.merge(options)`

Fuses the two segments on either side of a boundary into one segment on a double-click, which reverses a `cut`. The lower row takes the pair’s whole magnitude and the upper row is removed, so the total stays the same.

JSON keyword: `edit.stack.merge`

```ts
edit.stack.merge(options?) → Edit
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `—` | `EditOptions` | `merge` takes the options that every edit takes. `merge` removes a row and leaves the domain unchanged, so a later `cut` can bring the removed row’s category back. |

## Sweeping a line

`edit.line.sweep()` sets each point's value as the pointer crosses the point's column, as in a you-draw-it chart. The `x` positions stay fixed, and the curve follows the drag. `edit.line.sweep()` builds `move({ pick: "sweep", guide: true })` and limits the edit to marks that group points into series. The first two examples write the `move` form.

### Example: Shaping a curve with a sweep

The y channel carries move({ pick: "sweep", guide: true }). A horizontal drag sets the y value of each point that the pointer passes.

Try: **Sweep** left to right across the chart. Each point takes the pointer's height as the pointer crosses the point's column.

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

## Sweeping one line among several

When several lines share a plot, a sweep takes the line nearest the press and paints only that line's series. The other series keep their values.

### Example: Two lines swept independently

The sweep takes the series closest to the press and paints only that series for the whole drag.

Try: **Sweep** over one line to reshape the line. The other line keeps its values.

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
    x: {
      type: "quantitative",
      domain: [0, 3],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
    // `g` names each line's group, so the schema
    // declares `g` categorical.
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
        stroke: { field: "g" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Sweeping a band

Put `edit.line.sweep()` on both edges of an `areaY` band, `y1` and `y2`. A sweep takes the edge whose handle lies nearest the press and paints only that edge. The other edge keeps its values. A vertical drag from a handle changes only that handle's point, and a drag across columns paints each point of the same edge that the pointer crosses.

### Example: Sweeping the two edges of an uncertainty band

y1 and y2 each carry edit.line.sweep(), so each sweep paints one edge. The ordering constraint keeps lo at or below hi.

Try: **Sweep** from near the upper edge to reshape the upper edge, then from near the lower edge. When you sweep the lower edge above the upper edge, the ordering constraint pushes the upper edge up with the lower edge.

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
    { x: 0, lo: 40, hi: 60 },
    { x: 1, lo: 38, hi: 62 },
    { x: 2, lo: 35, hi: 66 },
    { x: 3, lo: 32, hi: 70 },
    { x: 4, lo: 28, hi: 74 },
    { x: 5, lo: 25, hi: 78 },
    { x: 6, lo: 22, hi: 82 },
    { x: 7, lo: 20, hi: 85 },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 7],
    },
    lo: {
      type: "quantitative",
      domain: [0, 100],
    },
    hi: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  constraints: [ordering({ field: ["lo", "hi"] })],
  marks: [
    areaY({
      fill: "#2B5D87",
      curve: "catmullRom",
      channels: {
        x: { field: "x" },
        // Each edge carries its own sweep. A drag
        // paints the edge nearest the press.
        y1: {
          field: "lo",
          edit: edit.line.sweep(),
        },
        y2: {
          field: "hi",
          edit: edit.line.sweep(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

Place the sweep on the channel that the sweep paints. A mark-level `edits: [edit.line.sweep()]` names no channel, so the sweep writes nothing, and Elicit.js logs a warning. A sweep finds its target among the mark's handles. With `handles: false`, the sweep finds no target, and Elicit.js also logs a warning. Use `handles: 'hit'` to hide the handles and keep the handles as targets.

## Adding anchors and drawing freehand paths

`edit.line.anchor()` adds a point to the nearest line on a click. On a mark with a `series` field, a click farther than `threshold` pixels from every line starts a new series. On a mark with no `series` field, every click adds a point to the one line. `edit.line.draw()` samples the pointer during a drag and records the samples as a freehand stroke.

### Example: Adding an anchor to a line by clicking

The line has no series field, so edit.line.anchor({ into: "nearest" }) appends a point to the line at every click on empty space. move() on the y channel drags an existing point up or down.

Try: **Drag** an existing point, or **click** empty space to append an anchor.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { step: 1, val: 20 },
    { step: 2, val: 50 },
    { step: 3, val: 35 },
  ],
  schema: {
    step: {
      type: "quantitative",
      domain: [1, 6],
    },
    val: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    line({
      stroke: "#50AEB7",
      channels: {
        x: { field: "step" },
        y: {
          field: "val",
          edit: move(),
        },
      },
      edits: [edit.line.anchor({ into: "nearest" })],
    }),
  ],
});
mount(chart.dom());
```

## Splitting and resizing pie slices and stacked segments

On a partition, such as a pie `arc`, a `donut` or a stacked `barY`, `edit.stack.edge()` and `edit.stack.cut()` change the proportions and keep the total.

With `edit.stack.edge()`, drag the boundary between two segments to move value from one segment to the other. With `edit.stack.cut()`, click inside a segment to split the segment at the pointer. The new segment takes an unused category from the domain of the mark's `stack` field.

### Example: Cutting a stacked bar into asset categories

edit.stack.cut() splits a segment of the 100% bar at a click, and edit.stack.edge() moves share across a boundary on a drag. Each new segment takes an unused asset from the schema's domain.

Try: **Click** inside the bar to cut a new asset category from a segment. **Drag** a boundary to move share from one segment to the other.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 40,
  },
  data: [{ year: "2024", share: 100, asset: "Stocks" }],
  schema: {
    year: {
      type: "categorical",
      domain: ["2024"],
    },
    asset: {
      type: "categorical",
      domain: [
        "Stocks",
        "Bonds",
        "Cash",
        "Real Estate",
      ],
    },
    share: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    barY({
      channels: {
        x: { field: "year" },
        y: { field: "share" },
        stack: { field: "asset" },
        fill: { field: "asset" },
      },
      edits: [edit.stack.cut(), edit.stack.edge()],
    }),
  ],
});
mount(chart.dom());
```

### Example: Moving share between neighbouring pie slices

edit.stack.edge() on the arc mark moves val from one slice to the neighbouring slice on a drag of the boundary between the two slices.

Try: **Drag** a boundary between two slices. One slice grows by the share that the other slice loses.

```javascript
const chart = Elicit({
  width: 300,
  height: 260,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [
    { cat: "A", val: 50 },
    { cat: "B", val: 30 },
    { cat: "C", val: 20 },
  ],
  schema: {
    cat: { type: "categorical" },
    val: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    arc({
      outerRadius: 95,
      edits: [edit.stack.edge()],
      channels: {
        theta: { field: "val" },
        fill: { field: "cat" },
      },
    }),
  ],
});
mount(chart.dom());
```
