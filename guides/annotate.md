# Annotations

> Source: https://elicitjs.github.io/guides/annotate/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`guides.annotate(text, { at })` writes a short note on the chart that says what to do or what a piece means. The annotation sits beside the plot, with a line to the piece that `at` names. While the pointer is on an editable piece, or while a press is held, the annotation fades out. An edit draws its own annotation with `guide: { annotate: true }`.

## API reference

### `guides.annotate(text, options) · guide: { annotate } (on an edit)`

Writes a short annotation about the chart, outside the plot on one side or inside the plot, with a line to the piece that the annotation points at. An annotation beside the plot reserves a band of the margin. An edit’s `guide: { annotate }` draws an annotation that points at the edit’s mark.

JSON keyword: `guides.annotate`

```ts
guides.annotate(text, { at, side, line, show, yield, width, fill, stroke, fontSize }) → Guide
move({ guide: { annotate: true } })                // says the gesture: "Drag"
move({ guide: { annotate: "Drag a bar" } })
move({ guide: { annotate: { text, at, side, … } } })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `at` | `{ mark, index } \| { x, y } \| (ctx) => …` | `the plot (an edit's annotation: its mark)` | What the annotation points at. `{ mark, index }` points at the piece that draws that row. `{ mark }` alone points at the mark’s piece nearest the annotation’s side, or at the whole mark with `side: 'inside'`. `{ x, y }` points at a point in data values, and an omitted `x` or `y` takes the middle of the plot. |
| `side` | `'top' \| 'right' \| 'bottom' \| 'left' \| 'inside'` | `'right'` | Where the annotation sits. On a side outside the plot, the annotation reserves a band of the margin on that side, outside the axes and legends. `'inside'` puts the annotation inside the plot beside its point, on a backing. |
| `line` | `'elbow' \| 'straight' \| false` | `'elbow'` | The shape of the line from the annotation to the piece it points at. The line ends in a dot. |
| `show` | `'always' \| 'until-used' \| 'hover'` | `'always'` | `'until-used'` removes the annotation once an edit of its mark has changed the data. An annotation at no mark waits for any edit, and an edit’s annotation waits for that edit. `'hover'` draws the annotation only while the pointer is on the chart. |
| `yield` | `boolean` | `true` | With `true`, the annotation fades out while the pointer is on an editable piece or a press is held. |
| `width` | `number` | `140 beside, 240 above or below` | Where the text wraps, in px. |
| `fill / stroke` | `string \| (ctx) => string` | `theme.guide.annotate, else the axis colours` | `fill` sets the text’s colour and `stroke` the line’s colour. |
| `fontSize` | `number` | `theme.guide.annotate.fontSize (12)` | The text size, in px. |
| `text` | `string` | `the gesture` | The text of an edit’s annotation. With `annotate: true`, the text is the edit’s gesture: Drag, Click, Double-click or Scroll. |

## Placing an annotation

An annotation sits outside the plot on its `side`: `'right'` (default), `'top'`, `'bottom'` or `'left'`. A line joins the annotation to the piece that the annotation points at. The chart reserves a band of its margin on that side for the annotation, outside the axes and legends, and the plot shrinks to fit. `side: 'inside'` puts the annotation inside the plot beside its point, on a backing, and reserves no band.

`at` sets what the annotation points at:

```js
// Points at the piece that draws row 3 of "bars".
guides.annotate("Drag 2025", {
  at: {
    mark: "bars",
    index: 3,
  },
});
// Points at the bar nearest the annotation's side.
guides.annotate("Drag a bar", { at: { mark: "bars" } });
// Points at x = 100, y = 50, in data values.
guides.annotate("Break-even", {
  at: {
    x: 100,
    y: 50,
  },
});
// With no `at`, the annotation points at the plot.
guides.annotate("Your forecast");
```

`line` sets the line's shape: `'elbow'` (default), `'straight'`, or `false` for no line. The text wraps at `width` px, which defaults to 140 beside the plot and 240 above or below the plot. `fill` sets the text's colour, `stroke` the line's colour and `fontSize` the text size. Set the three for every annotation in `theme.guide.annotate`.

## Showing and hiding an annotation

`show` sets when the annotation is drawn, and defaults to `'always'`. `'until-used'` removes the annotation once an edit has changed the data. An annotation at a mark waits for an edit of that mark, and an annotation at no mark waits for any edit. The annotation's band stays reserved, so the plot keeps its size. `'hover'` draws the annotation only while the pointer is on the chart.

While the pointer is on an editable piece, or while a press is held, the annotation fades out. The annotation fades back in when the pointer moves off. Set `yield: false` to keep the annotation drawn.

### Example: Annotations that say what to do

The right annotation has show: "until-used", so the annotation is removed once a bar is dragged. The top annotation stays.

Try: **Point** at a bar, and both annotations fade out. **Drag** a bar, and the right annotation is removed.

```javascript
const chart = Elicit({
  width: 520,
  height: 280,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 36,
  },
  schema: {
    year: {
      type: "categorical",
      domain: ["2022", "2023", "2024", "2025"],
    },
    share: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { year: "2022", share: 34 },
    { year: "2023", share: 41 },
    { year: "2024", share: 47 },
    { year: "2025", share: 50 },
  ],
  guides: [
    // This annotation says what to do, beside the plot.
    // `show: "until-used"` removes the annotation once
    // a bar is dragged.
    guides.annotate("Drag 2025 to your guess", {
      at: {
        mark: "bars",
        index: 3,
      },
      side: "right",
      show: "until-used",
    }),
    // This annotation says what a bar means, above the
    // plot.
    guides.annotate(
      "Last year: the most recent count",
      {
        at: {
          mark: "bars",
          index: 2,
        },
        side: "top",
      },
    ),
  ],
  marks: [
    barY({
      id: "bars",
      fill: "#50AEB7",
      channels: {
        x: { field: "year" },
        y: {
          field: "share",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## An edit's annotation

An edit draws its own annotation with `guide: { annotate }`. The annotation points at the edit's mark, so set `at` only to pick a row (`{ index }`) or a point. `annotate: true` writes the edit's gesture: `Drag`, `Click`, `Double-click` or `Scroll`. A string sets the text. An object takes `text` and the options above. On an edit's annotation, `show: 'until-used'` waits for that edit.

### Example: An edit annotating its own gesture

guide: { annotate: true } on the move edit writes Drag beside the dot nearest the right side. The Break-even annotation sits inside the plot, with line: false.

Try: **Drag** a dot. The Drag annotation fades out while the pointer is on a dot.

```javascript
const chart = Elicit({
  width: 420,
  height: 280,
  margins: {
    top: 14,
    right: 14,
    bottom: 28,
    left: 32,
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
    { x: 20, y: 30 },
    { x: 45, y: 62 },
    { x: 78, y: 70 },
  ],
  guides: [
    guides.rule({ y: 50 }),
    // `side: "inside"` draws the annotation inside the
    // plot, at a point in data values.
    guides.annotate("Break-even", {
      at: {
        x: 100,
        y: 50,
      },
      side: "inside",
      line: false,
    }),
  ],
  marks: [
    point({
      fill: "#1B3F60",
      size: 9,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      // `annotate: true` writes the edit's gesture,
      // Drag, beside the dot nearest the right side.
      edits: [
        move({
          channels: ["x", "y"],
          guide: { annotate: true },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```
