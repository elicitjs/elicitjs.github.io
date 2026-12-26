# Axes and view: rescale, zoom & pan

> Source: https://elicitjs.github.io/editing/axis/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

An `edit` on an axis writes the field's **domain** on the schema, where an edit on a mark writes a value in a row. `edit.axis.scale()` lets you drag the ends of a numeric axis, and `edit.scale.categories()` adds, renames and removes the categories of a categorical axis. The edits in the chart's `view` zoom and pan the whole plot, `chart.view` drives the same zoom and pan from your own controls, and `chart.setDomain(field, domain)` writes a single field's domain directly.

## API reference

### `edit.axis.scale(options)`

Lets you drag a handle at either end of a numeric or temporal axis. The drag writes a new `[min, max]` domain for the axis’s fields, and the opposite end keeps its value.

JSON keyword: `edit.axis.scale`

```ts
edit.axis.scale({ field, mode }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `string` | `all on axis` | The schema field whose domain the edit writes. Defaults to every field on the axis’s scale, such as the `mean`, `lo` and `hi` of an error bar. |
| `mode` | `'rescale'\|'grow'` | `'rescale'` | `rescale` keeps the chart’s size, so the marks move closer together or further apart. `grow` keeps the pixels per unit and resizes the chart instead. |

Returns / emits: An **Edit** with `target: "domain"`. The edit’s `apply` returns `{ domains, resize? }`. Elicit.js writes the new domain to the schema, and in grow mode also resizes the chart.

### `edit.scale.categories(options)`

Adds, renames and removes the categories of a categorical or ordinal scale, from any element that draws the scale: an axis or a legend. Double-click the ＋ to type a new category, double-click a label or a swatch to type a new name, and click the × beside a label to remove its category. A rename or a removal writes every column on the scale, in every table that the scale draws.

JSON keyword: `edit.scale.categories`

```ts
edit.scale.categories({ field, mode }) → Edit[]
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `string` | `every field on the axis` | The categorical field whose domain the edit writes, with the field's rows on a rename or a removal. Defaults to every field on the scale. |
| `mode` | `'rescale'\|'grow'` | `'rescale'` | `rescale` keeps the chart’s size, so each band narrows as you add a category. `grow` keeps each band’s pixel width and resizes the chart by one band per category, such as when a 5-point Likert scale grows to 7 points. |

Returns / emits: An **array of three Edits**, each with `type: "scale.categories"` and `target: "domain"`. Each edit’s `action` names its control: `"add"`, `"rename"` or `"remove"`. A rename relabels the rows in the category, and a removal deletes those rows. An add creates no rows. In grow mode, an add or a removal also resizes the chart.

### `view`

A spec option that holds the edits on the view: `edit.view.zoom()` and `edit.view.pan()`. The view edits move the `x` and `y` domains as a window, and on a map the `lon` and `lat` domains. A view edit reads no axis, so the view zooms and pans a chart with `axes: false`.

```ts
Elicit({ view: { edits: [edit.view.zoom(), edit.view.pan()] }, … })
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `edits` | `Edit[]` | The view's edits. A view edit placed on a mark or an axis logs an edit-never-fires warning. Place every view edit here. |

### `edit.view.zoom(options)`

Narrows or widens the view on the mouse wheel, about the value under the pointer. The zoom writes the schema’s domains, and every row keeps its values. Declare the zoom in the view: `view: { edits: [edit.view.zoom()] }`.

JSON keyword: `edit.view.zoom`

```ts
edit.view.zoom({ channels, factor, limit, minSpan, min, max, mode, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `('x' \| 'y')[]` | `['x', 'y']` | The axes that the zoom moves. With both axes, one factor scales both domains. |
| `factor` | `number` | `1.2` | The factor by which one wheel notch, 100 px of wheel travel, scales the span. Scrolling up divides the span by `factor`, and scrolling down multiplies the span by `factor`. |
| `limit` | `'declared' \| [lo, hi] \| false` | `'declared'` | The widest domain that a zoom-out reaches: the field’s domain as declared in the schema, an explicit `[lo, hi]`, or `false` for no limit. |
| `minSpan` | `number` |   | The narrowest span that a zoom-in reaches, in data units. Use `minSpan` with one channel. With both channels, use `max`. |
| `min` | `number` |   | The lowest zoom level, as a multiple of the declared view. `0.5` shows twice the declared span and also requires `limit: false`. |
| `max` | `number` |   | The highest zoom level, as a multiple of the declared view. `8` stops at eight times the declared size. |
| `mode` | `'domain' \| 'magnify'` | `'domain'` | `domain` moves positions and keeps every pixel size. `magnify` also scales sizes, text, strokes and layout gaps with the view. |
| `when` | `(ctx) => boolean` |   | Runs the zoom only when `when` returns `true`, such as `when.alt` for a wheel with Alt held. Declare one zoom per channel, with `when.alt` on one and `when.noAlt` on the other, to zoom the axes separately. |

Returns / emits: An **Edit** scoped to `view`. The zoom acts on continuous scales, numeric or temporal. Elicit.js records a burst of wheel ticks as one undo step.

### `edit.view.pan(options)`

Moves the view when you drag the plot. The pan writes the schema’s domains, and every row keeps its values. Declare the pan beside `edit.view.zoom()`: `view: { edits: [edit.view.zoom(), edit.view.pan()] }`.

JSON keyword: `edit.view.pan`

```ts
edit.view.pan({ channels, limit, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `('x' \| 'y')[]` | `['x', 'y']` | The axes that the pan moves. |
| `limit` | `'declared' \| [lo, hi] \| false` | `'declared'` | The bound on the pan: the field’s domain as declared in the schema, an explicit `[lo, hi]`, or `false` for no limit. At the bound, the view stops and keeps its span. |
| `when` | `(ctx) => boolean` |   | Runs the pan only when `when` returns `true`, such as `when.shift` to pan only with Shift held. |

Returns / emits: An **Edit** scoped to `view`. The pan acts on continuous scales, numeric or temporal. A press on a mark with an edit of its own runs that mark’s edit. Elicit.js records one drag as one undo step.

### `clip`

A spec option that clips the marks to the plot area, axis to axis. Only the part of a mark inside the clip takes a press or shows a tip. Guides drawn at data positions are clipped with the marks. Axes, legends, tooltips and marks with `clip: false` draw in the margins.

```ts
Elicit({ clip: true | false, … })
Elicit({ clip: { padding: 6 }, … })
Elicit({ clip: { padding: { top: 4, bottom: 4 } }, … })
text({ clip: false, … })   // on a mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `clip` | `boolean \| { padding }` | `on with zoom or pan` | Defaults to on when the view declares `edit.view.zoom()` or `edit.view.pan()`, and to off otherwise. The object form turns clipping on. |
| `padding` | `number \| { top, right, bottom, left }` | `0` | How far past the plot area the marks still draw, in pixels: one number for every side, or a number per side. |
| `clip (on a mark)` | `boolean` | `follows the chart` | `false` draws the mark past the clip. On a `composite`, `clip: false` applies to every part. |

### `chart.view`

Zooms, pans, resets and reads the plot’s view from outside the chart, using the same clamping and focal-point math as `edit.view.zoom()` and `edit.view.pan()`. Every write commits all affected axes in one undo step and one `change` event.

No JSON form: this is called in JavaScript.

```ts
chart.view.zoomBy(factor, aboutOrOptions?) → boolean
chart.view.panBy(dx, dy, options?) → boolean
chart.view.reset(options?) → boolean
chart.view.get() → ViewState
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `zoomBy(factor, aboutOrOptions?)` | `(number, Point \| ViewZoomByOptions) → boolean` | Scales the view by `factor` (`> 1` zooms in, `< 1` zooms out). The second argument takes a focal point `{ x, y }` in plot pixels (default: the plot’s centre) or `{ channels, about, limit, minSpan, min, max }`. Omitted options inherit from the chart’s declared `edit.view.zoom()`, falling back to `channels: ['x', 'y']` and `limit: 'declared'`. |
| `panBy(dx, dy, options?)` | `(number, number, ViewPanByOptions) → boolean` | Slides the view by `dx` and `dy` plot pixels, matching the direction of `edit.view.pan()`. `options` accepts `{ channels, limit }` and inherits from the chart’s declared `edit.view.pan()` when omitted. |
| `reset(options?)` | `({ channels? }) → boolean` | Restores the moved axes (or only `options.channels`) to their declared schema domains in one undo step. |
| `get()` | `() → ViewState` | Returns `{ level, levels, domains, zoomed }`. `level` reports the zoom multiple relative to the declared view, `levels` and `domains` hold cloned per-axis values (`x` and `y`, or `lon` and `lat` on a map), and `zoomed` reports whether any axis differs from its declared domain. |

Returns / emits: `zoomBy`, `panBy` and `reset` return `true` when any domain changed and `false` otherwise. Invalid arguments or calls on a destroyed chart return `false` and log a warning.

### `chart.setDomain(field, domain, options)`

Writes a field’s domain from outside the chart, such as from a zoom button or a reset control. The write commits as a wheel tick or a pan does: as one undo step that fires `change`, and every chart on the dataset redraws.

No JSON form: this is called in JavaScript.

```ts
chart.setDomain("x", [20, 40])   // → true
chart.setDomain("x", null)       // restore the declared domain
chart.setDomain("weight", [0, 5], { table: "links" })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `string` |   | The schema field whose domain `setDomain` writes. `setDomain` writes that one field, with the domain as given. |
| `domain` | `any[] \| null` |   | The new domain, or `null` for the domain declared in the schema. On a field declared with no domain, `null` removes a domain that an earlier call wrote. |
| `options.table` | `string` | `the primary table` | The table that declares the field. |

Returns / emits: `true` when `setDomain` writes the domain. `false`, with a warning, when the table declares no such field or the domain does not fit the field’s type: `[min, max]` for a numeric or temporal field, a list of distinct values for a categorical one. `false`, with no warning, when the domain already matches, or when `null` finds no domain to restore or remove.

## Dragging a numeric axis to rescale it

`axisX({ edit: edit.axis.scale() })` adds a draggable handle at each end of the axis. Drag a handle toward the middle to widen the domain, so the marks move closer together in the same chart. Drag the handle outward to narrow the domain. The opposite end keeps its value. The grid, guides and marks redraw on the new domain, and every row keeps its values.

`mode: "grow"` keeps the pixels per unit and resizes the chart instead.

### Example: An x-axis rescaled in place by its end handles

Dragging a handle writes a new domain for x to the schema. The grid and the points redraw on the new domain.

Try: **Drag** the blue handle at either end of the x-axis. The opposite end keeps its value, and the points move to the new scale.

```javascript
const chart = Elicit({
  width: 420,
  height: 280,
  margins: {
    top: 16,
    right: 18,
    bottom: 40,
    left: 44,
  },
  data: [
    { x: 20, y: 30 },
    { x: 55, y: 65 },
    { x: 90, y: 20 },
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
  axes: false,
  marks: [
    gridX(),
    axisY(),
    axisX({
      title: "x",
      edit: edit.axis.scale(),
    }),
    point({
      fill: "#8A78C0",
      size: 7,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: An axis drag that resizes the chart

With mode: 'grow', the axis keeps its pixels per unit, so the chart grows or shrinks to fit the new domain.

Try: **Drag** the handle at the right end of the x-axis. The chart grows or shrinks, and the points keep their spacing.

```javascript
const chart = Elicit({
  width: 360,
  height: 260,
  margins: {
    top: 16,
    right: 18,
    bottom: 40,
    left: 44,
  },
  data: [
    { x: 20, y: 30 },
    { x: 90, y: 55 },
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
  axes: false,
  marks: [
    axisY(),
    axisX({
      title: "x",
      edit: edit.axis.scale({ mode: "grow" }),
    }),
    point({
      fill: "#315228",
      size: 7,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Adding, renaming and removing categories

`axisX({ edit: edit.scale.categories() })` adds three controls to a categorical axis:

- Double-click a label to type a new name. The rename also relabels every row in that category.
- Click the × beside a label to remove the category. The removal also deletes every row in that category.
- Double-click the ＋ after the last label to type a new category. The new category starts with no rows.

`edit.scale.categories()` returns an array of three edits, and each edit's `action` names its control: `"add"`, `"rename"` or `"remove"`. Pass a subset, and the axis draws only those controls. `edit.scale.categories().filter((e) => e.action !== "add")` renames and removes, and draws no ＋.

The edit writes the domain of the **scale**, so a [legend](https://elicitjs.github.io/editing/legend.md#domain-authoring) that draws the same scale takes the same edit. When one scale draws several columns or tables, a rename or a removal writes all of them.

### Example: A category axis with controls to add, rename and remove

axisX takes edit.scale.categories(), so each fruit's label can be renamed or removed, and the ＋ adds a fruit.

Try: **Double-click** ＋ to add a category, **double-click** a label to rename the category, or **click** × to remove the category and its bar.

```javascript
const chart = Elicit({
  width: 420,
  height: 280,
  margins: {
    top: 16,
    right: 18,
    bottom: 48,
    left: 44,
  },
  data: [
    { cat: "Apples", v: 6 },
    { cat: "Pears", v: 9 },
    { cat: "Plums", v: 4 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["Apples", "Pears", "Plums"],
    },
    v: {
      type: "quantitative",
      domain: [0, 12],
    },
  },
  axes: false,
  marks: [
    axisY(),
    axisX({ edit: edit.scale.categories() }),
    bar({
      fill: "#50AEB7",
      channels: {
        x: { field: "cat" },
        y: { field: "v" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: A Likert scale that widens the chart as points are added

With mode: 'grow', each band keeps its width, and the chart grows by one band for each point you add. A 5-point scale extends to 7 points at the same bar width.

Try: **Double-click** ＋ to add a point. The chart widens, and the bars keep their width. **Click** × to remove a point and narrow the chart again.

```javascript
const chart = Elicit({
  width: 320,
  height: 240,
  margins: {
    top: 16,
    right: 18,
    bottom: 46,
    left: 40,
  },
  data: [
    { step: "1", n: 3 },
    { step: "2", n: 6 },
    { step: "3", n: 9 },
    { step: "4", n: 5 },
    { step: "5", n: 2 },
  ],
  schema: {
    step: {
      type: "ordinal",
      domain: ["1", "2", "3", "4", "5"],
    },
    n: {
      type: "quantitative",
      domain: [0, 12],
    },
  },
  axes: false,
  marks: [
    axisY(),
    axisX({
      edit: edit.scale.categories({ mode: "grow" }),
    }),
    bar({
      fill: "#2B5D87",
      channels: {
        x: { field: "step" },
        y: { field: "n" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Zooming with the wheel

`edit.view.zoom()` zooms the plot on the mouse wheel. Declare the zoom in the spec's `view`: `view: { edits: [edit.view.zoom()] }`. Scroll up to zoom in and down to zoom out. The value under the pointer keeps its position.

`edit.view.zoom()` scales the `x` and `y` domains by one factor. Set `channels: ["x"]` or `channels: ["y"]` to zoom one axis and keep the other axis's domain. A view edit reads no axis, so a chart with `axes: false` zooms in the same way.

`limit` sets the widest domain that a zoom-out reaches, and defaults to `"declared"`, the domain that the schema declares. With the default, you can always scroll back to the full declared view and no further. Set `limit` to `[lo, hi]` for another bound, or to `false` for none. `min` and `max` set the lowest and highest zoom levels, as multiples of the declared view: `max: 8` stops at eight times the declared size.

Elicit.js records a burst of wheel ticks as one step in [history](https://elicitjs.github.io/editing/history.md), so one undo restores the domain from before you scrolled. Each tick fires `change`, and `chart.getSchema()` returns the current domain. The dataset holds the schema, so [charts that share a dataset](https://elicitjs.github.io/dataset.md) zoom together.

Zoom acts on numeric and temporal axes, and on [a map](https://elicitjs.github.io/marks/geo.md#zoom-pan), where the zoom moves the `lon` and `lat` domains. An edit on a mark converts the pointer through the zoomed scale, so a drag writes the value under the pointer at every zoom level. A zoom changes only the drawn window. The declared domain still bounds each value, so you can drag a point past the edge of the window, and the plot clips the point at the edge. The buttons in this example call `chart.view.zoomBy` and `chart.view.reset` (see [below](#programmatic-view)).

### Example: Zooming both axes with the wheel and with buttons

The view declares edit.view.zoom(). Zoom in and Zoom out scale both axes about the centre of the view, and Reset restores the declared domains.

Try: **Scroll** over the plot, or **click** Zoom in. The axes narrow about the pointer or about the centre. **Drag** a point at any zoom level to move it.

```javascript
const chart = Elicit({
  width: 420,
  height: 280,
  margins: {
    top: 16,
    right: 18,
    bottom: 32,
    left: 40,
  },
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
  data: [
    { x: 12, y: 20 },
    { x: 24, y: 42 },
    { x: 38, y: 35 },
    { x: 47, y: 58 },
    { x: 55, y: 51 },
    { x: 63, y: 70 },
    { x: 71, y: 64 },
    { x: 86, y: 82 },
  ],
  // The wheel zooms x and y by one factor, about the
  // value under the pointer.
  view: { edits: [edit.view.zoom()] },
  marks: [
    point({
      fill: "#8A78C0",
      size: 6,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [move({ channels: ["x", "y"] })],
    }),
  ],
});
mount(chart.dom());

// `chart.view` zooms and resets both axes in one undo
// step, reusing the view's `edit.view.zoom()` limits.
const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;gap:8px;margin-top:10px;font:12px system-ui";
const addButton = (label, onclick) => {
  const b = document.createElement("button");
  b.textContent = label;
  b.onclick = onclick;
  b.style.cssText =
    "padding:4px 10px;border:1px solid #BCC9D4;border-radius:6px;background:transparent;color:inherit;cursor:pointer";
  controls.append(b);
};
addButton("Zoom in", () => chart.view.zoomBy(2));
addButton("Zoom out", () => chart.view.zoomBy(0.5));
addButton("Reset", () => chart.view.reset());
mount(controls);
```

## Panning by dragging

`edit.view.pan()` moves the view when you drag the plot. Declare the pan in `view.edits` beside the zoom. The view follows the pointer on both axes, and `channels: ["x"]` pans along `x` only.

A press on a mark with an edit of its own still edits that mark. A press anywhere else on the plot pans.

A pan stops at the declared domain and keeps the span of the view. `limit` takes the same values as on `edit.view.zoom()`. Elicit.js records one drag as one undo step.

Zoom and pan write the same domains, so each starts from the domain that the other left. You can scroll to zoom in the middle of a pan.

### Example: Zooming and panning a year of weekly rainfall

The view declares edit.view.zoom() and edit.view.pan() with channels: ["x"], so both move the week axis only. The buttons zoom about the centre of the view.

Try: **Scroll**, or **click** Zoom in, to narrow the weeks. **Drag** the plot to pan along the year, or **drag** a point to change its rainfall.

```javascript
// The line shows a year of weekly rainfall. Zoom in,
// then drag the plot to pan along the year.
const data = d3.range(53).map((week) => ({
  week,
  rain: Math.round(
    40 +
      25 * Math.sin(week / 8) +
      10 * Math.cos(week / 3),
  ),
}));

const chart = Elicit({
  width: 460,
  height: 260,
  margins: {
    top: 16,
    right: 18,
    bottom: 32,
    left: 40,
  },
  schema: {
    week: {
      type: "quantitative",
      domain: [0, 52],
    },
    rain: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data,
  // Zoom and pan both write the `week` domain, so each
  // starts from the domain that the other left.
  // `channels: ["x"]` keeps the y domain fixed.
  view: {
    edits: [
      edit.view.zoom({
        channels: ["x"],
        minSpan: 4,
      }),
      edit.view.pan({ channels: ["x"] }),
    ],
  },
  marks: [
    lineY({
      stroke: "#2B5D87",
      strokeWidth: 2,
      channels: {
        x: { field: "week" },
        y: { field: "rain" },
      },
    }),
    point({
      fill: "#2B5D87",
      size: 4,
      channels: {
        x: { field: "week" },
        y: {
          field: "rain",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());

// `chart.view.zoomBy()` inherits `channels: ["x"]` and
// `minSpan: 4` from `edit.view.zoom()` above.
const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;gap:8px;align-items:center;margin-top:10px;font:12px system-ui";
const addButton = (label, onclick) => {
  const b = document.createElement("button");
  b.textContent = label;
  b.onclick = onclick;
  b.style.cssText =
    "padding:4px 10px;border:1px solid #BCC9D4;border-radius:6px;background:transparent;color:inherit;cursor:pointer";
  controls.append(b);
};
addButton("Zoom in", () => chart.view.zoomBy(2));
addButton("Zoom out", () => chart.view.zoomBy(0.5));
addButton("Reset", () => chart.view.reset());
const readout = document.createElement("span");
controls.append(readout);
mount(controls);

const show = () => {
  const [lo, hi] = chart.view.get().domains.x;
  readout.textContent = `weeks ${lo.toFixed(1)} – ${hi.toFixed(1)}`;
};
chart.on("change", show);
show();
```

## Zooming sizes and text

A zoom changes the domain, so in the default mode, `"domain"`, only positions move. A `size`, `width`, `height` or font size in pixels keeps its size on screen at every zoom level.

`edit.view.zoom({ mode: "magnify" })` scales every pixel length with the view. Each size you write applies at the declared domain. At twice the zoom, a box, its text, its stroke and its corner radius all draw twice as large. Axes, legends and `ui` grips keep their size.

A size encoded from a field stays a value in the row. Elicit.js grows the range of each length scale by the zoom level, so a drag converts a drawn length into the same value at any zoom level. For a `width` scale that converts 1 unit to 1 pixel at the declared domain, 40 pixels of grip travel at twice the zoom write 20 units.

A [layout](https://elicitjs.github.io/layout.md) also reads its `gap`, `rankGap` and `padding` at the declared size. Zooming in spreads the rows and grows the gaps by the same factor. The positions that the layout wrote to the rows keep their values.

Use magnify mode on both axes, as `channels` defaults to. With `channels: ["x"]`, widths follow the zoom and heights keep their size, so shapes stretch.

### Example: A board of notes zoomed in magnify mode

edit.view.zoom() takes mode: "magnify", so the notes, their text and the layout's gaps grow with the view. The chart sets axes: false and places the notes with layout.network.layered().

Try: **Scroll** to zoom, and the notes grow with the view. **Drag** the plot to pan, **drag** a note to move the note, or **drag** a grip on a note's side to resize the note.

```javascript
// The nodes are the steps of a process. The layout
// places the steps, and the links follow the steps.
const chart = Elicit({
  width: 520,
  height: 380,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      steps: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
            type: "categorical",
            open: true,
          },
          w: {
            type: "quantitative",
            domain: [70, 220],
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
        },
      },
      flows: {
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
    steps: [
      { id: "ask", label: "Ask the question", w: 120 },
      {
        id: "draw",
        label: "Draw a first guess",
        w: 120,
      },
      { id: "show", label: "Show the data", w: 120 },
      {
        id: "revise",
        label: "Revise the guess",
        w: 120,
      },
      {
        id: "save",
        label: "Save both answers",
        w: 120,
      },
    ],
    flows: [
      { source: "ask", target: "draw" },
      { source: "draw", target: "show" },
      { source: "draw", target: "save" },
      { source: "show", target: "revise" },
      { source: "revise", target: "save" },
    ],
  },
  // `"magnify"` scales boxes, text, strokes and the
  // layout's gaps with the view. `max: 6` stops at six
  // times the declared size.
  view: {
    edits: [
      edit.view.zoom({
        mode: "magnify",
        max: 6,
      }),
      edit.view.pan(),
    ],
  },
  marks: [
    link({
      stroke: "#46596B",
      strokeWidth: 1.5,
      curve: "orthogonal",
    }),
    sticker({
      id: "step",
      fill: "#ECF3F9",
      stroke: "#1D4467",
      cornerRadius: 10,
      maxWidth: 220,
      edits: [editText({ multiline: true })],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        // The `w` field sets the width, so a grip
        // writes the same value at any zoom.
        width: {
          field: "w",
          scale: { range: [70, 220] },
        },
        text: { field: "label" },
      },
    }),
  ],
  layout: [
    layout.network.layered({
      direction: "down",
      gap: 18,
      rankGap: 26,
    }),
  ],
});
mount(chart.dom());

ui.attach(chart, [
  ui.handles({ on: { mark: "step" } }),
]);

// The readout shows the zoom level: the declared span
// divided by the current span.
const readout = document.createElement("div");
readout.style.cssText =
  "margin-top:8px;font:12px system-ui";
mount(readout);
const show = () => {
  const [lo, hi] =
    chart.getSchema().tables.steps.fields.x.domain;
  readout.textContent = `zoom ${Math.round((100 / (hi - lo)) * 100)}%`;
};
chart.on("change", show);
show();
```

## Sizes in data units

In the default `"domain"` mode, a shape still grows with the zoom when its rows store the shape's edges as fields. Each edge is a position, and a position moves with the zoom, so a shape drawn between its edges grows as you zoom in. Elicit.js scales no size in this mode.

A `rect` with `x1`/`x2` and `y1`/`y2` spans those values on the zoomed scales, so the rect grows as you zoom in. A corner radius of at least half the side draws a circle. Give the plot the same pixels per unit on both axes, so a circle stays round. Text and strokes keep their pixel size.

Drag a shape with `move({ channels: ["x1", "x2", "y1", "y2"], mode: "relative" })`. The relative `move` shifts both edges by the same amount on each axis, so the shape keeps its size.

### Example: Boxes and circles in data units

The rect mark draws each shape between the fields x0 and x1 and the fields y0 and y1, and the view declares zoom and pan.

Try: **Scroll** to zoom, and the shapes grow between their edges. **Drag** the plot to pan, or **drag** a shape to move it.

```javascript
// Each shape stores its edges as fields, `x0` to `x1`
// and `y0` to `y1`. The edges are positions, so the
// edges move with the zoom and the shape grows between
// them.
const data = [
  { kind: "box", x0: 10, x1: 40, y0: 60, y1: 85 },
  { kind: "box", x0: 52, x1: 70, y0: 30, y1: 52 },
  { kind: "box", x0: 85, x1: 112, y0: 66, y1: 90 },
  { kind: "circle", x0: 20, x1: 36, y0: 18, y1: 34 },
  { kind: "circle", x0: 76, x1: 86, y0: 10, y1: 20 },
  { kind: "circle", x0: 94, x1: 114, y0: 24, y1: 44 },
];

const chart = Elicit({
  // The plot spans 360 × 300 px for 120 × 100 units,
  // which gives 3 px a unit on both axes. A square in
  // data units draws square on screen.
  width: 400,
  height: 340,
  margins: {
    top: 12,
    right: 8,
    bottom: 28,
    left: 32,
  },
  schema: {
    kind: {
      type: "categorical",
      domain: ["box", "circle"],
    },
    x0: {
      type: "quantitative",
      domain: [0, 120],
    },
    x1: {
      type: "quantitative",
      domain: [0, 120],
    },
    y0: {
      type: "quantitative",
      domain: [0, 100],
    },
    y1: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data,
  view: {
    edits: [
      edit.view.zoom({ max: 8 }),
      edit.view.pan(),
    ],
  },
  marks: [
    rect({
      channels: {
        x1: { field: "x0" },
        x2: { field: "x1" },
        y1: { field: "y0" },
        y2: { field: "y1" },
        fill: {
          field: "kind",
          scale: { range: ["#E8D3A9", "#A9CFC4"] },
        },
        // A corner radius of at least half the side
        // draws a circle.
        cornerRadius: {
          fn: (d) => (d.kind === "circle" ? 999 : 6),
        },
      },
      stroke: "#5E6E7C",
      strokeWidth: 1,
      // `mode: "relative"` keeps the shape's offset
      // from the point you grabbed.
      edits: [
        move({
          channels: ["x1", "x2", "y1", "y2"],
          mode: "relative",
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Clipping to the plot

A chart that zooms or pans clips its marks to the plot area, axis to axis. Elicit.js hides the part of a mark past an axis, and only the part inside the plot takes a press or shows a tip. Guides drawn at data positions are clipped with the marks: reference lines, regions and edit guides, with their labels. Axes, legends and tooltips still draw in the margins.

`clip` defaults to on when the view declares `edit.view.zoom()` or `edit.view.pan()`, and to off otherwise. Set `clip: false` on the spec to turn clipping off, or `clip: true` to clip a chart with neither edit.

`clip: { padding: 6 }` clips to the plot area grown by 6 pixels, so a point on the edge of the domain draws whole. Pass one number for every side, or `{ top, right, bottom, left }` for each side. The object form turns clipping on.

Set `clip: false` on a mark to draw the mark past the clip, such as a label in the margin. Outside the plot, the mark also takes a press and shows a tip. On a `composite`, `clip: false` applies to every part.

### Example: A padded clip and a label drawn in the margin

The spec sets clip: { padding: 6 }, so a point at 0 or 40 draws whole. The text mark sets clip: false, so the latest reading's label draws in the right margin.

Try: **Scroll** to zoom and **drag** the plot to pan. **Drag** the last point, and the label in the margin follows the point's value.

```javascript
// The daily highs reach both ends of the domain, 0 and
// 40. `padding` lets a point on the edge draw whole.
//     `clip: false` on the text mark draws the latest
//     reading's label in the margin.
const data = d3.range(30).map((day) => ({
  day,
  high: Math.max(
    0,
    Math.min(
      40,
      Math.round(
        20 + 18 * Math.sin(day / 3) + 6 * Math.cos(day),
      ),
    ),
  ),
}));

const W = 460,
  H = 260;
const margins = {
  top: 16,
  right: 72,
  bottom: 32,
  left: 40,
};

const chart = Elicit({
  width: W,
  height: H,
  margins,
  schema: {
    day: {
      type: "quantitative",
      domain: [0, 29],
    },
    high: {
      type: "quantitative",
      domain: [0, 40],
    },
  },
  data,
  // The clip spans the plot, grown by 6 px on every
  // side.
  clip: { padding: 6 },
  view: {
    edits: [
      edit.view.zoom({
        channels: ["x"],
        minSpan: 5,
      }),
      edit.view.pan({ channels: ["x"] }),
    ],
  },
  marks: [
    lineY({
      stroke: "#EE7B5E",
      strokeWidth: 2,
      channels: {
        x: { field: "day" },
        y: { field: "high" },
      },
    }),
    point({
      fill: "#EE7B5E",
      size: 6,
      channels: {
        x: { field: "day" },
        y: {
          field: "high",
          edit: move(),
        },
      },
    }),
    // The label sits 8 px past the plot's right edge,
    // at the latest day's value. `clip: false` lets the
    // label draw in the margin.
    text({
      clip: false,
      textAnchor: "start",
      fontSize: 12,
      fill: "light-dark(#A33C25, #EE7B5E)",
      channels: {
        x: {
          value: W - margins.left - margins.right + 8,
        },
        y: { field: "high" },
        text: {
          fn: (d, i, rows) =>
            i === rows.length - 1
              ? `${d.high}° today`
              : "",
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## One axis at a time

A plain wheel runs every `edit.view.zoom()` in the view. To zoom one axis at a time, declare one zoom per axis with `channels`, and give each zoom a `when` that tests a modifier key: `when.noAlt` on one and `when.alt` on the other.

`minSpan` sets the narrowest span that a zoom-in reaches, in data units. In this example, the month axis stops at a span of three months, and the value axis at ten units.

### Example: Zooming time with the wheel and values with Alt

The view declares one zoom on x with when.noAlt and one zoom on y with when.alt. minSpan sets how far each zoom narrows its axis.

Try: **Scroll** to zoom the months, or **Alt + scroll** to zoom the values. **Drag** a point on the line to change its value.

```javascript
// The line shows a forecast over 24 months. The plain
// wheel zooms the months, and Alt + wheel zooms the
// values.
const data = d3.range(25).map((m) => ({
  month: m,
  value: 50 + 20 * Math.sin(m / 4) + m * 0.8,
}));

const chart = Elicit({
  width: 440,
  height: 260,
  margins: {
    top: 16,
    right: 18,
    bottom: 32,
    left: 40,
  },
  schema: {
    month: {
      type: "quantitative",
      domain: [0, 24],
    },
    value: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data,
  view: {
    edits: [
      edit.view.zoom({
        channels: ["x"],
        when: when.noAlt,
        minSpan: 3,
      }),
      edit.view.zoom({
        channels: ["y"],
        when: when.alt,
        minSpan: 10,
      }),
    ],
  },
  marks: [
    lineY({
      stroke: "#1B3F60",
      strokeWidth: 2,
      channels: {
        x: { field: "month" },
        y: {
          field: "value",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Zooming and panning from your own controls

`chart.view` drives the plot's view from buttons, keyboard shortcuts or host code, using the same domain math as `edit.view.zoom()` and `edit.view.pan()`. Each call writes every moved axis atomically as one undo step and fires `change` once, and every chart on the dataset redraws.

- `chart.view.zoomBy(factor, aboutOrOptions?)` scales the view by `factor`: a value above `1` zooms in, and a value below `1` zooms out. Pass a `{ x, y }` point in plot pixels as the second argument to zoom about that pixel instead of the centre of the plot, or pass an options object `{ channels, about, limit, minSpan, min, max }`. Any omitted option inherits from the chart's declared `edit.view.zoom()`, falling back to `channels: ["x", "y"]` and `limit: "declared"`.
- `chart.view.panBy(dx, dy, options?)` shifts the view by `dx` and `dy` plot pixels, in the same direction as `edit.view.pan()`: a positive `dx` moves the marks right and slides the domain left. Pass `{ channels, limit }` to override the declared `edit.view.pan()` options.
- `chart.view.reset(options?)` restores every moved axis to its declared domain in one undo step. Pass `{ channels }` to reset only `["x"]` or `["y"]`.
- `chart.view.get()` returns `{ level, levels, domains, zoomed }` without mutating the chart. `level` reports the zoom multiple relative to the declared view (`1` at the declared view), `levels` and `domains` report each axis (`x` and `y`, or `lon` and `lat` on a map), and `zoomed` reports whether any axis differs from its declared domain.

`chart.view` moves the domains even when the spec omits `view.edits`, so you can attach zoom buttons to a chart that leaves the wheel free for page scrolling. `zoomBy`, `panBy` and `reset` return `true` when at least one domain changed, and `false` when the view already sat at its bound or declared domain.

```js
chart.view.zoomBy(2);
chart.view.zoomBy(1.5, {
  x: 120,
  y: 80,
});
chart.view.panBy(-40, 0);
const { level, zoomed } = chart.view.get();
chart.view.reset();
```

## Setting a domain from outside the chart

`chart.setDomain(field, domain)` writes one field's domain directly when you know the exact domain you want, or when the field is categorical. The write commits as a wheel tick, a pan or a `chart.view` call does: as one undo step that fires `change`, and every chart on the dataset redraws. Pass `null` to restore the domain declared in the schema.

On a numeric or temporal field, an edit accepts any value in the smallest interval that holds both the declared domain and the current domain. A narrower domain zooms in and keeps the declared bound on values. A wider domain lets values reach its ends.

If the domain already matches, `setDomain` returns `false` without a warning, a `change` event or an undo step.

`setDomain` returns `false` and logs a warning when the table declares no such field, or when the domain does not fit the field's type. A numeric or temporal field takes `[min, max]`. A categorical or ordinal field takes a list of distinct values. Pass `{ table }` to name a field of a table other than the primary one.

```js
chart.setDomain("week", [10, 26]);
chart.setDomain("week", null);
```
