# Tick

> Source: https://elicitjs.github.io/marks/tick/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`tick` draws a line at a value on one axis, across the other axis. On a band axis, the line crosses the band of the row's category. On an axis with no band, the line crosses the whole plot, as in a rug or strip plot. `tickY` puts the value on y and `tickX` on x, and `tick` infers the value axis from the channels and scales. `inset` shortens each end of the line in px, and `length` sets a fixed, centred length in px.

## API reference

### `tick(options) · tickY(options) · tickX(options)`

Import `plot` from `elicitjs`. `tickY` draws the value on y, across the x band. `tickX` draws the value on x, across the y band. `tick` infers the value axis from the channels and scales. All three take these options.

JSON keyword: `plot.tick`, `plot.tickY`, `plot.tickX`

```ts
tick({ channels, orientation, inset, length, edits, id }) → Mark
tickY(options) → Mark   // value on y
tickX(options) → Mark   // value on x
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | The channels: a band axis that the tick crosses, and a linear axis for the value. See **Channels**. |
| `orientation` | `'vertical' \| 'horizontal'` | `auto` | Sets the value axis: `'vertical'` puts the value on y, and `'horizontal'` on x. When `orientation` is unset, `tick` infers the value axis from the span channels, then from the axis that has a band scale, then from the single bound axis. `tickY` and `tickX` set the orientation. |
| `inset` | `number` | `0` | Shortens each end of the tick by this many px. `length` takes precedence over `inset`. |
| `length` | `number` |   | Sets a fixed tick length in px. On a band axis, the tick centres in the band. When the crossing axis also has a channel, as in a scatter with `x` and `y`, the tick centres on that channel’s position, so a short tick sits on the row’s point. |
| `edits` | `Edit[]` |   | The edits that act on the whole mark. An edit on one channel goes in `channels`. |
| `stroke, strokeWidth, …` | `style` | `stroke:'steelblue'` | Constant styles for every tick, set on the mark. `strokeWidth` defaults to `2`. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x` | `band \| linear` | The category on a band scale for `tickY`, or the value on a linear scale for `tickX`. |
| `y` | `band \| linear` | The value on a linear scale for `tickY`, or the category on a band scale for `tickX`. Put `edit: move()` on the value channel to drag the tick. |
| `stroke, strokeWidth, opacity` | `const \| field` | A constant, or a field converted through the channel’s scale. |

Returns / emits: A **mark** that draws one `line` per row.

## A value marker across bands

`tickY` draws a horizontal line at the row's `y` value, across the band of the row's `x` category. `tickY` takes the same `x` and `y` channels as `barY`, and `move()` on `y` drags a tick as `move()` drags a bar.

### Example: Ticks over a band axis

Each row draws one tick across the band of its category x, at its y value.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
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
    tickY({
      stroke: "#50AEB7",
      strokeWidth: 3,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Dragging a tick to a new value

move() on y drags the tick as move() drags a bar. pick: "nearest" grabs the tick nearest the pointer, so a press anywhere in a column grabs the tick in that column.

Try: **Drag** up or down from anywhere in a column. The column's tick follows the pointer.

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
    tickY({
      stroke: "#50AEB7",
      strokeWidth: 3,
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move({ pick: "nearest" }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## A rug or strip plot

When the other axis has no band, each tick crosses the whole plot, and the ticks form a strip at the rows' positions. `inset` shortens both ends of each tick, so the strip stays clear of the plot's edges.

### Example: A distribution strip drawn with tickX

tickX draws each value of v as a vertical line across the plot. inset: 10 shortens each end of the line by 10 px.

```javascript
const chart = Elicit({
  width: 400,
  height: 200,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 16,
  },
  data: [
    { v: 12 },
    { v: 18 },
    { v: 21 },
    { v: 34 },
    { v: 39 },
    { v: 41 },
    { v: 55 },
    { v: 58 },
    { v: 63 },
    { v: 71 },
    { v: 84 },
  ],
  schema: {
    v: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    tickX({
      stroke: "#1B3F60",
      strokeWidth: 2,
      inset: 10,
      channels: { x: { field: "v" } },
    }),
  ],
});
mount(chart.dom());
```
