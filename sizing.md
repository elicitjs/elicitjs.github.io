# Responsive sizing

> Source: https://elicitjs.github.io/sizing/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A chart draws at the `width` and `height` you give it, in pixels. `width` defaults to 600 and `height` to 400. The `responsive` option fits the chart to its parent element. `responsive: "scale"` stretches one drawing to the container through a **viewBox** and keeps the aspect ratio. `responsive: "reflow"` **redraws at native pixels** when the container resizes: text stays crisp, the width follows the container, and the height stays fixed. `responsive: true` equals `"reflow"`. In every mode, the `width` and `height` you pass set the design size.

## API reference

### `Elicit({ responsive, width, height, … })`

The `responsive` option on the `ElicitSpec` sets how the chart fits its parent element. Marks, edits and scales read the chart’s inner size after any resize, so the whole chart lays out again at the new size.

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `responsive` | `'fixed' \| 'scale' \| 'reflow' \| true` | `'fixed'` | `'fixed'` draws at `width` and `height` in pixels. `'scale'` draws the chart once in a viewBox, which the browser stretches to the parent’s width while keeping the aspect ratio. `'reflow'`, or `true`, redraws the chart at the parent’s measured width each time the parent resizes. |
| `width / height` | `number` | `600 / 400` | The design size: the exact pixels in `"fixed"`, the viewBox in `"scale"`, and the starting width and the fixed height in `"reflow"`. |

Returns / emits: The same **Chart**. A `"reflow"` chart also watches its parent with a `ResizeObserver`. In every mode, `chart.destroy()` stops the chart’s observers, detaches the chart from its dataset and releases its renderer. Call `chart.destroy()` when you unmount the chart.

## Scale (viewBox)

`responsive: "scale"` keeps the chart's aspect ratio and stretches the drawing to fill the parent's width. Text and strokes grow and shrink with the drawing. In this example, the chart keeps its 480×300 aspect ratio and fills the column. Use `"scale"` when a chart should follow its container's width and its text may change size with the drawing.

### Example: Fills the parent width

With responsive: "scale", the SVG stretches to the width of this card through a viewBox.

```javascript
const cats = ["A", "B", "C", "D", "E"];
const chart = Elicit({
  width: 480,
  height: 300,
  responsive: "scale",
  margins: {
    top: 16,
    right: 12,
    bottom: 28,
    left: 34,
  },
  data: cats.map((c, i) => ({
    cat: c,
    value: [30, 80, 45, 60, 20][i],
  })),
  schema: {
    cat: {
      type: "categorical",
      domain: cats,
    },
    value: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  scales: { x: { type: "band" } },
  marks: [
    barY({
      fill: "#50AEB7",
      channels: {
        x: { field: "cat" },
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

## Reflow (ResizeObserver)

`responsive: "reflow"` redraws the chart at native pixels whenever the container's width changes. In this example, the width follows the card and the height stays 300. Resize the window, and Elicit.js lays the bars out again at full sharpness. A reflow chart watches its container with a `ResizeObserver`, so call `chart.destroy()` when you unmount the chart.

### Example: Redraws to the parent width

With responsive: "reflow", the chart redraws at the width of this card each time the window resizes.

Try: **Resize** the window. The bars lay out again at the new width. **Drag** a bar to set its value.

```javascript
const cats = ["A", "B", "C", "D", "E"];
const chart = Elicit({
  width: 480,
  height: 300,
  responsive: "reflow",
  margins: {
    top: 16,
    right: 12,
    bottom: 28,
    left: 34,
  },
  data: cats.map((c, i) => ({
    cat: c,
    value: [30, 80, 45, 60, 20][i],
  })),
  schema: {
    cat: {
      type: "categorical",
      domain: cats,
    },
    value: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  scales: { x: { type: "band" } },
  marks: [
    barY({
      fill: "#2B5D87",
      channels: {
        x: { field: "cat" },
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

## Fixed (default)

With no `responsive` option, or with `responsive: "fixed"`, a chart draws at exactly its `width` and `height` at any container width. The chart below measures 320×240 pixels. Use `"fixed"` when a chart must be a precise size.

### Example: A chart drawn at exactly 320×240 pixels

With the default sizing, the chart draws at 320×240 pixels whatever the width of its parent.

```javascript
const cats = ["A", "B", "C", "D", "E"];
const chart = Elicit({
  width: 320,
  height: 240,
  margins: {
    top: 16,
    right: 12,
    bottom: 28,
    left: 34,
  },
  data: cats.map((c, i) => ({
    cat: c,
    value: [30, 80, 45, 60, 20][i],
  })),
  schema: {
    cat: {
      type: "categorical",
      domain: cats,
    },
    value: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  scales: { x: { type: "band" } },
  marks: [
    barY({
      fill: "#6F8294",
      channels: {
        x: { field: "cat" },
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
