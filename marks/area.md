# Area

> Source: https://elicitjs.github.io/marks/area/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`area` fills the region between a series and the baseline. `area` groups and orders rows as [`line`](https://elicitjs.github.io/marks/line.md) does, and takes the same handles, drags and sweeps. `areaY` fills down to the `y` baseline, and `areaX` fills across to the `x` baseline. With an endpoint pair on the value axis, such as `y1` and `y2`, the area fills between the two fields as an **uncertainty band** that you edit by both edges.

## API reference

### `area(options) · areaY(options) · areaX(options)`

Import `plot` from `elicitjs`. `area` draws one filled path per series, and a draggable handle per row when handles are drawn. `areaY` fills to the y baseline, and `areaX` to the x baseline. `area` infers the value axis.

JSON keyword: `plot.area`, `plot.areaY`, `plot.areaX`

```ts
area({ channels, orientation, curve, connect, handles, handleSize, handleColor, edits, id }) → Mark
areaY(options) → Mark   // value on y
areaX(options) → Mark   // value on x
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | The channels. See **Channels**. |
| `image` | `string \| (d) => string \| ChannelSpec` |   | A background image: Elicit.js paints the image at a URL inside each area in place of the fill. The channel takes `fit`, `position` and `repeat` params, as in CSS. See [Image](https://elicitjs.github.io/marks/image.md#settings). |
| `orientation` | `'vertical' \| 'horizontal'` | `auto` | Sets the value axis: `'vertical'` puts the value on y, and `'horizontal'` on x. When `orientation` is unset, `area` infers the value axis from an endpoint pair, then from a band scale, then from the single bound channel. `areaY` and `areaX` set the orientation. |
| `channels.series` | `channel` | `auto` | Names the column that groups rows into separate areas. Defaults to the field of `fill`, then of `stroke`, then of `strokeDash`. |
| `channels.order` | `channel` |   | Names the column that orders the points of each series. Use `order` when neither the domain axis nor the row order gives the right sequence. |
| `connect` | `'domain' \| 'sequence'` | `'domain'` | Sets how points join when no `order` channel is given. `'domain'` sorts the points by the domain axis, and `'sequence'` keeps the row order. |
| `curve` | `string` | `'linear'` | Sets the interpolation between points, such as `"catmullRom"` or `"step"`. |
| `handles` | `boolean \| 'hit'` | `true with an edit` | `true` draws a grabbable circle on each row. `'hit'` keeps the grab target and draws nothing. `false` removes the handles, so a sweep or a nearest pick has no target. When `handles` is unset, Elicit.js draws handles on the edges that an edit reaches, and none when the mark carries no edit. |
| `handleSize` | `number` | `5` | Sets the radius of each handle in px. |
| `handleColor` | `string` | `theme` | Sets the handle fill. Defaults to the area’s own colour: the stroke, else the fill. The theme’s `handleStroke` colours the ring. |
| `gradient` | `{ stops, direction }` |   | Fills the area with a linear gradient over the area’s own box, in place of a flat `fill`. `stops` lists `[offset, colour]` pairs, with offsets from 0 to 1. `direction` defaults to `'vertical'`, from bottom to top. `'horizontal'` runs from left to right. |
| `edits, id` |   |   | As on every mark. The authoring edits for `area` come from `edit.line.*`, which `area` shares with `line`. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x / y` | `linear \| point \| time` | The domain axis and the value axis, as on `line`. |
| `y1 / y2 · x1 / x2` | `linear` | An endpoint **pair** on the value axis. The area fills between the two fields in place of the baseline, as in a confidence band or a fan chart. The pair draws through the value axis’s scale, as `y` does, and the pair alone sets the value axis. With one end given, the other end sits at the baseline. When `handles` is unset, each edge that an edit reaches gets handles. `bar` and `rect` spell spans the same way. |
| `fill / stroke` | `const \| field` | The area’s fill and outline. `fillOpacity` defaults to `0.35`. A field on `fill` or `stroke` also groups rows into series when no `series` channel is set. |
| `strokeDash` | `const \| field` | Sets the outline’s dash pattern: an SVG dash array such as `'4 2'`, or a field converted to a set of dash patterns. Takes `legend: true`. A field on `strokeDash` also groups rows into series. |

Returns / emits: A mark that draws one filled path per series, and a handle circle per row when handles are drawn.

## Filled series

Drag a handle to reshape the area. Each handle takes the area's colour: the stroke, else the fill. When `handles` is unset, Elicit.js draws handles only on the edges that an edit reaches. `handles: true` draws a handle on every row, with or without an edit.

### Example: Editable area

areaY fills the region under n, and move() on y draws a handle on each row.

Try: **Drag** a handle to reshape the area.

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
    { t: 1, n: 20 },
    { t: 2, n: 45 },
    { t: 3, n: 35 },
    { t: 4, n: 60 },
    { t: 5, n: 50 },
  ],
  schema: {
    t: {
      type: "quantitative",
      domain: [1, 5],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    areaY({
      fill: "#50AEB7",
      channels: {
        x: { field: "t" },
        y: {
          field: "n",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Invisible handles

`handles: 'hit'` keeps the handles grabbable and draws nothing, as on `line` and `arc`. `handles: false` removes the handles. A sweep or a nearest pick finds its target among the handles, so with `handles: false` the edit has nothing to grab, and Elicit.js logs a warning.

### Example: An area with invisible handles

The area matches the editable area above. handles: 'hit' hides the handles and keeps them grabbable.

Try: **Drag** the upper edge at a data point, where a hidden handle sits. The area reshapes as the handle moves.

```javascript
// `handles: 'hit'` keeps the handles grabbable and
// draws nothing, as on `line` and `arc`.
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
    { t: 1, n: 20 },
    { t: 2, n: 45 },
    { t: 3, n: 35 },
    { t: 4, n: 60 },
    { t: 5, n: 50 },
  ],
  schema: {
    t: {
      type: "quantitative",
      domain: [1, 5],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    areaY({
      handles: "hit",
      fill: "#50AEB7",
      channels: {
        x: { field: "t" },
        y: {
          field: "n",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Gradient fill

`gradient: { stops, direction }` fills the area with a linear gradient in place of a flat `fill`. `stops` lists `[offset, colour]` pairs, with `offset` from 0 to 1 across the area's own box. `direction` defaults to `'vertical'`, which runs from offset 0 at the bottom to 1 at the top. `'horizontal'` runs from left to right. `bar` and `rect` take the same option.

### Example: An area filled with a vertical gradient

The stops run from a pale colour at offset 0 to teal at offset 1, so the area fades toward its baseline.

Try: **Drag** a handle. The gradient stretches over the area's new box.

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
    { t: 1, n: 20 },
    { t: 2, n: 45 },
    { t: 3, n: 35 },
    { t: 4, n: 60 },
    { t: 5, n: 50 },
  ],
  schema: {
    t: {
      type: "quantitative",
      domain: [1, 5],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    areaY({
      fillOpacity: 0.9,
      // Offset 0 sits at the bottom of the area's box
      // and offset 1 at the top.
      gradient: {
        stops: [
          [0, "#EDF7F8"],
          [1, "#50AEB7"],
        ],
        direction: "vertical",
      },
      channels: {
        x: { field: "t" },
        y: {
          field: "n",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Uncertainty band

With an endpoint pair on the value axis, the area fills between the two fields, as in a confidence interval or a fan chart. Each edge that carries an edit gets handles, so you set the interval by dragging the band's ends. Add the [ordering](https://elicitjs.github.io/constraints.md#ordering) constraint to keep the low edge below the high edge. When you drag the low edge above the high edge, `ordering` pushes the high edge up ahead of the low edge, so the edge you grab follows the pointer.

### Example: An editable confidence band

areaY fills between lo on y1 and hi on y2. ordering keeps lo at or below hi.

Try: **Drag** either edge. Push the low edge past the high edge, and the high edge moves up ahead of the pointer.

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
    { year: 2025, lo: 20, hi: 45 },
    { year: 2026, lo: 25, hi: 60 },
    { year: 2027, lo: 22, hi: 72 },
    { year: 2028, lo: 18, hi: 85 },
  ],
  schema: {
    year: {
      type: "quantitative",
      domain: [2025, 2028],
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
  // `ordering` keeps `lo` at or below `hi`, whichever
  // edge you drag.
  constraints: [ordering({ field: ["lo", "hi"] })],
  marks: [
    areaY({
      fill: "#50AEB7",
      channels: {
        x: { field: "year" },
        // The `y1` and `y2` pair makes y the value
        // axis, so the area fills between `lo` and `hi`
        // in place of the baseline. Each edge carries
        // its own `move()`, so each edge gets handles.
        y1: {
          field: "lo",
          edit: move({ channels: ["y1"] }),
        },
        y2: {
          field: "hi",
          edit: move({ channels: ["y2"] }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

A row whose value is `null`, `undefined` or `NaN` breaks the area or band at that row, as on a [line](https://elicitjs.github.io/marks/line.md#gaps), and draws no handle. With `edit.line.sweep()` on `y1` and `y2`, one drag repaints the edge whose handle lies nearest the press, and the other edge keeps its values. See [Sweeping a band](https://elicitjs.github.io/editing/sweep.md#band).
