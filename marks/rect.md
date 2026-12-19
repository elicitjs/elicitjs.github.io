# Rect

> Source: https://elicitjs.github.io/marks/rect/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`rect` draws one rectangle per row and sets the extent on each axis separately: a **span** from `x1` to `x2` or from `y1` to `y2`, a fixed pixel **size** (`width`, `height`) centred on `x` or `y`, a categorical **band**, or a length from the baseline to a value. Use `rect` for heatmap cells, 2-D regions, binned histograms and annotation boxes, and edit a rect with `brushRect()`. `rectY` draws y from the baseline to the value, and `rectX` draws x from the baseline to the value. When one axis is a band and the other a value, use [`bar`](https://elicitjs.github.io/marks/bar.md).

## API reference

### `rect(options) · rectX(options) · rectY(options)`

Import `plot` from `elicitjs`. `rect` sets the extent on each axis from that axis’s channels. `rectX` draws x from the baseline to the value, and `rectY` draws y from the baseline to the value. All three take these options.

JSON keyword: `plot.rect`, `plot.rectX`, `plot.rectY`

```ts
rect({ channels, orientation, width, height, cornerRadius, gradient, edits, id }) → Mark
rectX(options) → Mark   // value on x
rectY(options) → Mark   // value on y
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | The channels. Each axis takes a span (`x1`/`x2`, `y1`/`y2`), a band, a size or a single value. See **Channels**. |
| `image` | `string \| (d) => string \| ChannelSpec` |   | A background image: Elicit.js paints the image at a URL inside each rect in place of the fill. The channel takes `fit`, `position` and `repeat` params, as in CSS. See [Image](https://elicitjs.github.io/marks/image.md#settings). |
| `orientation` | `'vertical' \| 'horizontal'` |   | Draws one axis from the baseline to the value: `'vertical'` draws y, and `'horizontal'` draws x. `rectY` and `rectX` set the orientation. Without `orientation`, `rect` reads each axis from that axis’s channels: a span, a size, a band or a value. |
| `width / height` | `number` |   | Sets a fixed size in px for every rect, centred on the row’s `x` or `y`. A size takes precedence over a band and over a length from the baseline. The `width` and `height` channels set the size per row. |
| `cornerRadius` | `number \| (d) => number` | `theme (0)` | Sets the corner radius in px for every rect. A function of the row, or a `cornerRadius` channel, sets the radius per row. Defaults to the theme’s `marks.rect.cornerRadius`. |
| `gradient` | `{ stops, direction }` |   | Fills each rect with a linear gradient over the rect’s own box, in place of a flat `fill`. `stops` lists `[offset, colour]` pairs, with offsets from 0 to 1. `direction` defaults to `'vertical'`, from bottom to top. `'horizontal'` runs from left to right. `bar` and `area` take the same option. |
| `edits` | `Edit[]` |   | The edits that act on the whole mark. An edit on one channel goes in `channels[ch].edit`. Use `brushRect()` to resize a rect by its edges and corners and to move the rect by its body. |
| `fill, stroke, …` | `style` | `fill: 'steelblue'` | Constant styles for every rect, set on the mark. A style that encodes a field goes in `channels`. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x1 / x2` | `linear` | The ends of a horizontal span. `x1` and `x2` draw through the x scale. With one end given, the other end sits at the baseline. |
| `y1 / y2` | `linear` | The ends of a vertical span. `y1` and `y2` draw through the y scale. With one end given, the other end sits at the baseline. |
| `x / y` | `band \| linear` | A value drawn from the baseline, or a band cell when the axis is categorical. With no channel on an axis, the rect spans the whole plot along that axis. For a heatmap, add `scale: { padding: 0 }` so the cells touch. |
| `width / height` | `px` | Sets each rect’s size in px, centred on the row’s `x` or `y`. A size takes precedence over a band and over a length from the baseline. A field gives the size in px directly. To convert the field through a scale, give the channel `scale: { range }` in px. |
| `cornerRadius` | `px` | Sets each rect’s corner radius in px. A field on `cornerRadius` gives the radius in px directly. To convert the field through a scale, give the channel `scale: { range }` in px. |
| `fill, stroke, strokeWidth, opacity` | `const \| field` | A constant, or a field converted through the channel’s scale. On `fill` and `stroke`, a categorical field takes an `ordinal` scale and a quantitative field a `sequential` scale. |

Returns / emits: A **mark** that draws one `rect` per row.

## Spans on both axes

With endpoints on both axes, each row draws a rectangle from `x1` to `x2` and from `y1` to `y2`.

### Example: Region boxes

x1, x2, y1 and y2 place each rect. fill encodes the categorical field kind.

```javascript
const chart = Elicit({
  width: 360,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { x1: 1, x2: 4, y1: 1, y2: 3, kind: "a" },
    { x1: 5, x2: 8, y1: 4, y2: 7, kind: "b" },
    { x1: 3, x2: 6, y1: 6, y2: 9, kind: "a" },
  ],
  schema: {
    x1: {
      type: "quantitative",
      domain: [0, 10],
    },
    x2: {
      type: "quantitative",
      domain: [0, 10],
    },
    y1: {
      type: "quantitative",
      domain: [0, 10],
    },
    y2: {
      type: "quantitative",
      domain: [0, 10],
    },
    kind: {
      type: "categorical",
      domain: ["a", "b"],
    },
  },
  marks: [
    rect({
      fillOpacity: 0.6,
      channels: {
        x1: { field: "x1" },
        x2: { field: "x2" },
        y1: { field: "y1" },
        y2: { field: "y2" },
        fill: { field: "kind" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Heatmap cells on two categorical axes

With a categorical field on both `x` and `y`, each row draws one cell where the row's two categories meet, and the cells form a heatmap. On `fill`, a quantitative field takes a `sequential` scale and a categorical field an `ordinal` scale. A band scale leaves a gap between cells by default. Set `scale: { padding: 0 }` on each axis so the cells touch.

A drag converts back into a value through a positional scale only, so set a cell's value through the legend. `select()` on the cells makes the clicked cell the target row. `legendColor({ edit: edit.legend.value() })` then sets the target row's value as you drag the legend handle along the ramp.

### Example: Cells coloured by load

day on x and slot on y place each cell. fill encodes the quantitative field load, and padding: 0 on both axes makes the cells touch.

Try: **Click** a cell to select it, then **drag** the legend handle to set the cell's load.

```javascript
const chart = Elicit({
  width: 420,
  height: 260,
  margins: {
    top: 16,
    right: 84,
    bottom: 30,
    left: 56,
  },
  data: [
    { day: "Mon", slot: "AM", load: 4 },
    { day: "Mon", slot: "PM", load: 9 },
    { day: "Mon", slot: "Eve", load: 6 },
    { day: "Tue", slot: "AM", load: 7 },
    { day: "Tue", slot: "PM", load: 14 },
    { day: "Tue", slot: "Eve", load: 8 },
    { day: "Wed", slot: "AM", load: 12 },
    { day: "Wed", slot: "PM", load: 20 },
    { day: "Wed", slot: "Eve", load: 11 },
    { day: "Thu", slot: "AM", load: 6 },
    { day: "Thu", slot: "PM", load: 16 },
    { day: "Thu", slot: "Eve", load: 10 },
  ],
  schema: {
    day: {
      type: "categorical",
      domain: ["Mon", "Tue", "Wed", "Thu"],
    },
    slot: {
      type: "categorical",
      domain: ["AM", "PM", "Eve"],
    },
    load: {
      type: "quantitative",
      domain: [0, 20],
    },
  },
  marks: [
    // `scale: { padding: 0 }` removes the gap between
    // bands, so the cells touch. `select()` makes the
    // clicked cell the row that the legend edits.
    rect({
      edits: [edit.select()],
      channels: {
        x: {
          field: "day",
          scale: { padding: 0 },
        },
        y: {
          field: "slot",
          scale: { padding: 0 },
        },
        fill: { field: "load" },
      },
    }),
    // `edit.legend.value()` sets the selected cell's
    // `load` as you drag the handle along the ramp.
    legendColor({
      anchor: "right",
      title: "load",
      edit: edit.legend.value(),
    }),
  ],
});
mount(chart.dom());
```

## Fixed-size boxes (width/height)

With `width` on x or `height` on y, each rect takes a fixed size in px, centred on the row's `x` or `y` position. A size takes precedence over a band and over a length from the baseline. A span on the same axis takes precedence over a size. A field on `width` or `height` gives the size in px directly. To convert the field through a scale, set `scale: { range: [min, max] }` on the channel. `x` and `y` stay positional channels, so `move()` on both moves the whole box.

### Example: Boxes at data points

x and y place the centre of each box. width and height set every box to 28 × 28 px.

Try: **Drag** a box to move it. The box keeps its 28 px size.

```javascript
const chart = Elicit({
  width: 420,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 40,
  },
  data: [
    { x: 1, y: 8, tag: "a" },
    { x: 3, y: 3, tag: "b" },
    { x: 5, y: 6, tag: "c" },
    { x: 7, y: 2, tag: "d" },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 8],
    },
    y: {
      type: "quantitative",
      domain: [0, 10],
    },
    tag: {
      type: "categorical",
      domain: ["a", "b", "c", "d"],
    },
  },
  marks: [
    // `width` and `height` are in px, so each rect
    // draws as a 28 x 28 box centred on its `x` and
    // `y`. `move()` on `x` and `y` converts the pointer
    // through both scales, so the whole box moves.
    rect({
      fill: "#50AEB7",
      fillOpacity: 0.8,
      channels: {
        x: {
          field: "x",
          edit: edit.move(),
        },
        y: {
          field: "y",
          edit: edit.move(),
        },
        width: { value: 28 },
        height: { value: 28 },
      },
    }),
  ],
});
mount(chart.dom());
```

## Binned histogram (rectY)

`rectY` draws a histogram. `x1` and `x2` place each bin's edges on a quantitative x scale, and `y` draws the count from the baseline. Pass rows that are already binned, with one row for each bin. Use `barY` when the bins have categorical labels in place of numeric edges.

### Example: Pre-binned counts

x1 and x2 place each bin's edges on the x scale. y draws n, the count in the bin.

```javascript
const chart = Elicit({
  width: 400,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { x1: 0, x2: 2, n: 4 },
    { x1: 2, x2: 4, n: 12 },
    { x1: 4, x2: 6, n: 18 },
    { x1: 6, x2: 8, n: 9 },
    { x1: 8, x2: 10, n: 3 },
  ],
  schema: {
    x1: {
      type: "quantitative",
      domain: [0, 10],
    },
    x2: {
      type: "quantitative",
      domain: [0, 10],
    },
    n: {
      type: "quantitative",
      domain: [0, 24],
    },
  },
  marks: [
    rectY({
      fill: "#50AEB7",
      fillOpacity: 0.75,
      channels: {
        x1: { field: "x1" },
        x2: { field: "x2" },
        y: { field: "n" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Editable bin heights

move() on y sets each bin's count n. clamp keeps n between 0 and 24, and guide: true draws the clamp's limits.

Try: **Drag** a bin up or down. The bin's top follows the pointer, and n changes.

```javascript
const chart = Elicit({
  width: 400,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { x1: 0, x2: 2, n: 4 },
    { x1: 2, x2: 4, n: 12 },
    { x1: 4, x2: 6, n: 18 },
    { x1: 6, x2: 8, n: 9 },
    { x1: 8, x2: 10, n: 3 },
  ],
  schema: {
    x1: {
      type: "quantitative",
      domain: [0, 10],
    },
    x2: {
      type: "quantitative",
      domain: [0, 10],
    },
    n: {
      type: "quantitative",
      domain: [0, 24],
    },
  },
  constraints: [
    clamp({
      min: 0,
      max: 24,
      field: "n",
    }),
  ],
  marks: [
    rectY({
      fill: "#1B3F60",
      fillOpacity: 0.75,
      channels: {
        x1: { field: "x1" },
        x2: { field: "x2" },
        y: {
          field: "n",
          edit: move({ guide: true }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Resizing and moving with brushRect()

`brushRect()` writes all four span fields of a rect: `x1`, `x2`, `y1` and `y2`. Drag an edge to resize one side, a corner to resize two sides, or the body to move the whole rect. `edgeInset` sets how close to an edge, in px, a press must land to resize that edge.

- `resize` sets which axes resize: `'both'` (the default), `'x'`, `'y'` or `'none'`.
- `move` turns the body drag on or off, and defaults to `true`.

When `move` is on, a press on an edge that cannot resize moves the rect. `resize: 'x'` resizes only the width, `resize: 'none'` only moves the rect, and `move: false` only resizes the rect.

### Example: A rect resized by its edges and corners and moved by its body

brushRect() with its defaults resizes both axes and moves the body. edgeInset: 12 sets a 12-pixel edge zone.

Try: **Drag** an edge to resize a side, a corner to resize two sides, or the body to move the rect.

```javascript
const chart = Elicit({
  width: 360,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [{ x1: 2, x2: 6, y1: 2, y2: 6 }],
  schema: {
    x1: {
      type: "quantitative",
      domain: [0, 10],
    },
    x2: {
      type: "quantitative",
      domain: [0, 10],
    },
    y1: {
      type: "quantitative",
      domain: [0, 10],
    },
    y2: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  marks: [
    rect({
      fill: "#50AEB7",
      fillOpacity: 0.5,
      channels: {
        x1: { field: "x1" },
        x2: { field: "x2" },
        y1: { field: "y1" },
        y2: { field: "y2" },
      },
      edits: [brushRect({ edgeInset: 12 })],
    }),
  ],
});
mount(chart.dom());
```

### Example: A rect that resizes only along x

brushRect({ resize: "x" }) resizes the left and right edges. A drag on the body, or on the top or bottom edge, moves the rect.

Try: **Drag** the left or right edge to resize the width, or the body to move the rect.

```javascript
const chart = Elicit({
  width: 360,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [{ x1: 2, x2: 6, y1: 2, y2: 6 }],
  schema: {
    x1: {
      type: "quantitative",
      domain: [0, 10],
    },
    x2: {
      type: "quantitative",
      domain: [0, 10],
    },
    y1: {
      type: "quantitative",
      domain: [0, 10],
    },
    y2: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  marks: [
    rect({
      fill: "#1B3F60",
      fillOpacity: 0.5,
      channels: {
        x1: { field: "x1" },
        x2: { field: "x2" },
        y1: { field: "y1" },
        y2: { field: "y2" },
      },
      edits: [
        brushRect({
          resize: "x",
          edgeInset: 12,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

### Example: A rect that only moves

brushRect({ resize: "none" }) turns off every resize zone, so a drag anywhere on the rect moves the whole rect.

Try: **Drag** anywhere in the rect, edges included, to move the rect.

```javascript
const chart = Elicit({
  width: 360,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [{ x1: 3, x2: 7, y1: 3, y2: 7 }],
  schema: {
    x1: {
      type: "quantitative",
      domain: [0, 10],
    },
    x2: {
      type: "quantitative",
      domain: [0, 10],
    },
    y1: {
      type: "quantitative",
      domain: [0, 10],
    },
    y2: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  marks: [
    rect({
      fill: "#8A78C0",
      fillOpacity: 0.5,
      channels: {
        x1: { field: "x1" },
        x2: { field: "x2" },
        y1: { field: "y1" },
        y2: { field: "y2" },
      },
      edits: [brushRect({ resize: "none" })],
    }),
  ],
});
mount(chart.dom());
```

## Creating rects

`create()` adds a rect as it adds a row to any data mark. See [Create · Remove · Anchors](https://elicitjs.github.io/editing/existence.md). A click gives one point, and a rect needs a size, so a new rect needs a seeded extent. A rect that takes a band or a length from the baseline gets its size from the axis, and creates as a `bar` does. `create()` converts the click through `x`, `y`, `xOffset` and `yOffset` by default. A rect with spans on both axes encodes none of those channels, so a click mints no row, and Elicit.js warns with `edit-never-fires`. Name the span channels that the click places, and seed every endpoint field in `defaults`: with `create({ channels: ["x1", "y1"], defaults })`, the click replaces the seeded values of the fields on `x1` and `y1`, and the fields on `x2` and `y2` keep their seeded values. `brushRect()` then shapes the new rect.

When an endpoint field takes no value from the click, from `defaults` or from a schema `default`, Elicit.js warns with `schema-incomplete`, and the new row draws at zero size. On a map, `edit.geo.createRect()` mints a box around the click, 10° wide and 6° high by default.
