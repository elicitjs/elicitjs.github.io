# Point

> Source: https://elicitjs.github.io/marks/point/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`point` draws one dot per row at the row's `x` and `y`, for scatter plots and for points that you add by clicking. `size` sets the radius in px, and `fill`, `stroke` and `angle` encode fields as on any mark. `shape` defaults to `'circle'`. `shape: 'square'` draws a square of side `2 × size`, centred on the point. An `angle` channel rotates the square about the square's centre.

## API reference

### `point(options)`

Import `plot` from `elicitjs`. `point` draws a circle or a square for each row. Each channel converts its field through the chart’s scale for that channel, as on any mark.

JSON keyword: `plot.point`

```ts
point({ channels, shape, edits, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | The channels. See **Channels**. |
| `image` | `string \| (d) => string \| ChannelSpec` |   | A background image: Elicit.js paints the image at a URL inside each dot in place of the fill. The channel takes `fit`, `position` and `repeat` params, as in CSS. See [Image](https://elicitjs.github.io/marks/image.md#settings). |
| `shape` | `'circle' \| 'square'` | `'circle'` | Sets the dot’s shape. `'square'` draws a centred square of side `2 × size`, which an `angle` channel rotates. Any other value logs a warning and draws a circle. |
| `edits` | `Edit[]` |   | The edits that act on the whole mark. An edit on one channel goes in `channels`. |
| `tip` | `true \| string[] \| (d) => string` |   | Shows a tooltip for the row under the pointer, as on every mark. `true` lists every column, an array lists the named columns, and a function returns your own text. See [Tooltips](https://elicitjs.github.io/guides/tooltips.md#tips). |
| `motion` | `boolean` | `false` | Eases the drawing, as on every mark. When the rows change, the mark's shapes travel to their new places. On a channel with a band or point scale, a grabbed row follows the pointer and eases into the row's slot on release. Elicit.js eases only the drawing: the rows take their new values at once. See [Ranking](https://elicitjs.github.io/widgets.md#ranking). |
| `where` | `(d, i, rows) => boolean` |   | Selects the rows that the mark draws, as on every mark. The mark draws, hit-tests and measures only the rows for which `where` returns `true`. See [Several marks drawing one dataset](https://elicitjs.github.io/concepts.md#one-dataset). |
| `fill, stroke, size, angle, …` | `style` | `fill: 'steelblue'` | Constant styles for every dot, set on the mark. `size` and `angle` take constants the same way. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x` | `linear \| band` | The horizontal position. Without an `x` channel, the dot sits at the horizontal centre of the plot. |
| `y` | `linear \| band` | The vertical position. Without a `y` channel, the dot sits at the vertical centre of the plot. |
| `size` | `linear` | The circle’s radius, or half the square’s side, in px. Defaults to `5`. A theme’s `marks.point.size` replaces the default, and each house theme, such as `nyt`, sets one. Put `edit: resize()` on `size` to drag the radius. |
| `angle` | `linear` | The rotation in math degrees: 0° points along +x, and angles increase counter-clockwise. Put `edit: rotate({ pivot: 'mark', fold: false, pick: 'direct' })` on `angle` to spin each dot. Squares and symbols rotate, and a circle looks the same at every angle. |
| `fill` | `const \| field` | The fill colour. A categorical field takes an `ordinal` scale, and a quantitative field a `sequential` scale. |
| `stroke, strokeWidth, opacity` | `const \| field` | A constant, or a field converted through the channel’s scale. |
| `symbol` | `const \| field` | Draws the point as a text glyph, such as an emoji or a unicode shape, sized by `size`. Elicit.js logs a warning for an SVG path. Use [`plot.shape()`](https://elicitjs.github.io/marks/shape.md) for path shapes. |

Returns / emits: A **mark** that draws one `circle` or `rect` per row, or one text glyph per row when a `symbol` channel is set.

## Size and colour channels

A quantitative field can set both the radius, on `size`, and the colour, on `fill` with a `sequential` scale. On `fill`, a categorical field takes an `ordinal` scale, which gives each category its own hue. One mark can mix constant channels and field channels.

### Example: Dots coloured and sized by weight

weight sets both the fill colour, through a sequential scale, and the radius of each dot.

```javascript
const chart = Elicit({
  width: 340,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 34,
  },
  data: [
    { h: 150, weight: 48 },
    { h: 160, weight: 57 },
    { h: 170, weight: 66 },
    { h: 180, weight: 78 },
    { h: 190, weight: 92 },
    { h: 165, weight: 61 },
  ],
  schema: {
    h: {
      type: "quantitative",
      domain: [140, 200],
    },
    weight: {
      type: "quantitative",
      domain: [40, 100],
    },
  },
  marks: [
    point({
      channels: {
        x: { field: "h" },
        y: { field: "weight" },
        // `weight` is quantitative, so `fill` takes a
        // sequential scale and `size` a radius in px.
        fill: { field: "weight" },
        size: { field: "weight" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Dots styled by constant options

fill, opacity and size on the mark give every dot the same colour, transparency and radius.

```javascript
const chart = Elicit({
  width: 340,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 12, y: 40 },
    { x: 30, y: 22 },
    { x: 48, y: 55 },
    { x: 66, y: 33 },
    { x: 80, y: 68 },
    { x: 22, y: 60 },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 80],
    },
  },
  marks: [
    point({
      fill: "#F2B94B",
      opacity: 0.85,
      size: 9,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
    }),
  ],
});
mount(chart.dom());
```

A `symbol` channel draws each point as a text glyph, such as an emoji or a unicode shape, sized by `size`. See [Symbol](https://elicitjs.github.io/marks/symbol.md). `point` draws the symbol as text, so Elicit.js logs a warning when a symbol is an SVG path string. For path shapes, use [`plot.shape()`](https://elicitjs.github.io/marks/shape.md).

`tip: true` shows a tooltip for the row under the pointer, on `point` and on every other mark. A drag on a dot still edits the row while the tooltip shows. See [Tooltips](https://elicitjs.github.io/guides/tooltips.md#tips).

## A heatmap of circles or squares

With a categorical field on both `x` and `y`, each dot centres where the row's two categories meet, and the dots form a grid. `fill` encodes the value as colour, and `size` encodes the same value as radius. `shape: 'square'` draws centred squares in place of circles. Use `rect` for filled cells that tile the plot. `resize()` on `size` converts the dragged radius back through the `size` scale into a new value. The dot's colour re-derives from the same field.

### Example: A grid of dots sized and coloured by load

day on x and slot on y place each dot. size and fill both encode load.

Try: **Drag** a dot's edge outward or inward. The radius sets load, and the colour follows.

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
    // `size` and `fill` both encode `load`. `resize()`
    // converts the dragged radius back into `load`, and
    // the colour re-derives from the new value.
    point({
      channels: {
        x: { field: "day" },
        y: { field: "slot" },
        size: {
          field: "load",
          edit: edit.resize(),
        },
        fill: { field: "load" },
      },
    }),
    legendColor({
      anchor: "right",
      title: "load",
    }),
  ],
});
mount(chart.dom());
```

## Moving points in 2D

When one `move()` edit covers both `x` and `y`, a drag converts the pointer back through both positional scales and writes both fields.

### Example: Dragging a dot in two dimensions

move(["x", "y"]) in edits writes both x and y of the dot you drag.

Try: **Drag** a dot anywhere in the plot. The dot's x and y follow the pointer.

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
    { x: 20, y: 30 },
    { x: 50, y: 62 },
    { x: 78, y: 40 },
  ],
  schema: {
    x: [0, 100],
    y: [0, 100],
  },
  marks: [
    point({
      fill: "#50AEB7",
      opacity: 0.85,
      size: 9,
      channels: {
        x: "x",
        y: "y",
      },
      edits: [move(["x", "y"])],
    }),
  ],
});
mount(chart.dom());
```

## Adding points

`create()` on a `point` converts the pointer back through the `x` and `y` scales and mints a row at that position. In this example, `move()` on the same mark takes drags, so `create()` takes `gesture: "dblclick"` to keep the two gestures apart. [Create · Remove · Anchors](https://elicitjs.github.io/editing/existence.md) explains creation in full and lists the marks that can create rows.

### Example: Adding a point with a double-click

create({ gesture: "dblclick" }) mints a row at the pointer. The new row takes group from the schema default, and count({ max: 10 }) caps the dataset at 10 rows.

Try: **Double-click** empty space to add a point, then **drag** the point to move it.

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
    { x: 25, y: 40, group: "a" },
    { x: 60, y: 70, group: "a" },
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
    group: {
      type: "categorical",
      default: "a",
    },
  },
  constraints: [count({ max: 10 })],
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
      // `gesture: "dblclick"` keeps creation apart from
      // the `move()` drag on the same mark. The new row
      // takes `group` from the schema default.
      edits: [create({ gesture: "dblclick" })],
    }),
  ],
});
mount(chart.dom());
```

## Rotating squares and ticks

An `angle` channel rotates a mark about the mark's centre. `angle` takes degrees in the math convention: 0° points along +x, and angles increase counter-clockwise. `rotate()` converts the pointer's angle about the pivot back through the `angle` scale. Draw squares with `point({ shape: 'square' })`. A `tickX` or `tickY` with `length` draws a short segment that rotates the same way, as a direction marker on a scatter.

A nearest pick measures the distance to a rotated tick as drawn. Hover and selection outlines turn with the mark.

### Example: Scatter of rotatable squares

shape: 'square' draws squares. rotate({ pivot: 'mark', fold: false, pick: 'direct' }) on angle spins the square you grab about the square's own centre, through the full circle.

Try: **Drag** a square to spin it. The square's theta follows the pointer's angle.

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
    { x: 20, y: 30, theta: -20 },
    { x: 50, y: 62, theta: 35 },
    { x: 78, y: 40, theta: 70 },
    { x: 35, y: 75, theta: -55 },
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
    theta: {
      type: "quantitative",
      domain: [-180, 180],
    },
  },
  marks: [
    point({
      shape: "square",
      fill: "#50AEB7",
      size: 10,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        angle: {
          field: "theta",
          scale: { range: [-180, 180] },
          edit: rotate({
            pivot: "mark",
            fold: false,
            pick: "direct",
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Scatter of rotatable ticks

tickX with length: 36 centres a short vertical segment on each row's x and y. angle rotates the segment about its midpoint, so each tick shows a direction.

Try: **Drag** a tick to spin it.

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
    { x: 20, y: 30, theta: -20 },
    { x: 50, y: 62, theta: 35 },
    { x: 78, y: 40, theta: 70 },
    { x: 35, y: 75, theta: -55 },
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
    theta: {
      type: "quantitative",
      domain: [-180, 180],
    },
  },
  marks: [
    tickX({
      length: 36,
      stroke: "#50AEB7",
      strokeWidth: 4,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        angle: {
          field: "theta",
          scale: { range: [-180, 180] },
          edit: rotate({
            pivot: "mark",
            fold: false,
            pick: "direct",
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Grabbing a spun tick from nearby

pick: 'nearest' grabs a tick within 12 px of the pointer, and guide: { catchment: true } draws that 12 px reach. Elicit.js measures the distance to each tick as drawn, so you grab the flat tick along its horizontal arm.

Try: **Drag** from a few pixels off either tick, including past the end of the flat tick, far from where an unrotated tick would stand. The tick moves up or down with the pointer.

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
    { x: 22, y: 32, theta: 90 },
    { x: 74, y: 68, theta: 20 },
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
    theta: {
      type: "quantitative",
      domain: [-180, 180],
    },
  },
  marks: [
    tickX({
      length: 36,
      stroke: "#50AEB7",
      strokeWidth: 4,
      channels: {
        x: { field: "x" },
        // A 4 px tick is a small target, so `pick:
        // "nearest"` grabs the nearest tick within 12
        // px. Elicit.js measures the distance to the
        // tick as drawn, so you grab the flat left tick
        // off either end.
        y: {
          field: "y",
          edit: move({
            channels: ["y"],
            pick: "nearest",
            threshold: 12,
            guide: { catchment: true },
          }),
        },
        angle: {
          field: "theta",
          scale: { range: [-180, 180] },
        },
      },
    }),
  ],
});
mount(chart.dom());
```
