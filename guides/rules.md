# Rules, regions & counts

> Source: https://elicitjs.github.io/guides/rules/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`guides.rule` draws a reference line, `guides.region` shades a band, and `guides.image` draws a picture behind the marks. Elicit.js converts each guide's data values through the chart's scales, so each guide keeps its data position while you drag the marks. `guides.remaining` writes how much of a total is left to place.

## API reference

### `guides.rule · guides.region · guides.remaining · guides.proximity`

Import `guides` from `elicitjs` and pass each guide in the chart’s `guides: [...]`. `guides.rule` and `guides.region` convert their values through the same scales that the marks use, so a value can be a number, a date or a category, as the scale’s domain holds. Gestures pass through every guide to the marks beneath.

JSON keyword: `guides.rule`, `guides.region`, `guides.remaining`, `guides.proximity`

```ts
guides.rule({ x?, y?, label, stroke, strokeDash, strokeWidth, opacity }) → Guide
guides.region({ x?, y?, fill, opacity }) → Guide
guides.remaining({ field?, total?, unit?, format?, anchor?, label?, fill?, fontSize? }) → Guide
guides.proximity({ mark, stroke, strokeDash, strokeWidth, opacity }) → Guide
guides.custom((ctx) => FeatureNode[]) → Guide

// an option may be a function of the guide context, read every frame:
guides.rule({ y: ({ data }) => d3.mean(data, (d) => d.y), label: "mean" })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `rule.x / y` | `any \| (ctx) => any` |   | The value at which to draw the line: a number, a category, or a function of the guide context. Give both `x` and `y` to draw a vertical and a horizontal line. |
| `rule.label` | `string \| (ctx) => string` |   | Text drawn beside the line, in the theme’s `font.labelSize`, which defaults to the font size + 1. |
| `rule.stroke / strokeDash / strokeWidth / opacity` | `style` | `theme.guide.rule` | The line’s paint. To restyle every rule at once, set `theme.guide.rule`. |
| `region.x / y` | `[a, b] \| (ctx) => [a, b]` |   | The two values to shade between on that axis. Give both `x` and `y` to shade a vertical band and a horizontal band, which cross. |
| `region.fill / opacity` | `style` | `#64748b / 0.1` | The band’s fill and opacity. A `label` names the band at its top-left corner, in the theme’s `font.labelSize`. A `stroke` outlines the band. |
| `remaining.field / total` | `string \| (ctx) => string  ·  number \| (ctx) => number` | `the maintainSum's column · from constraints` | `field` names the column being allocated, and `total` sets the target sum. When `field` is unset, the guide reads the `maintainSum`’s field, else the one column that the chart’s edits write, else `y`. When `total` is unset, the guide reads the target from the `maintainSum`, so the guide shows the total that the constraint enforces. With neither a `total` nor a `maintainSum`, the guide draws nothing and Elicit.js logs a warning. |
| `remaining.unit / anchor / label` | `string · string · (remaining, used, total) => string` | `— · 'top-right' · —` | `unit` names the counted thing, as in “3 tokens left”. `anchor` sets the corner. `label` returns your own wording in place of the default text. |
| `remaining.format` | `string \| fn` | `auto` | Formats the number: a d3 format specifier or a function. Without `format`, the number rounds to two decimals. |
| `remaining.fill / fontSize` | `string / number` | `theme / theme font size + 1` | The text's colour and size. |
| `proximity.mark` | `string` |   | The `id` of the mark whose catchment the guide draws: a dashed ring at the pointer, with the radius within which the mark’s proximity pick resolves the pointer to a row. Without `mark`, the guide draws nothing and Elicit.js logs a warning. Prefer `guide: { catchment: true }` on the edit, which needs no `id`. |
| `proximity.stroke / strokeDash / strokeWidth / opacity` | `style` | `theme catchment` | The ring's paint. |
| `id` | `string` |   | A stable id, which every guide takes. |

Returns / emits: Each factory returns a **Guide**, an object with `views: 'state'` and a `build` function. Elicit.js calls `build` on every render, so the guide follows the current rows.

### `guides.image(options)`

Draws a picture behind the gridlines and marks, as a CSS background image on the plot. With no `x` or `y`, the picture fills the plot. With `x` and `y`, Elicit.js places the picture in data space, and the picture moves with the scales.

JSON keyword: `guides.image`

```ts
guides.image({ src, x?, y?, fit?, position?, repeat?, opacity? }) → Guide
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `string \| (ctx) => string` |   | The picture’s URL. `guides.image` requires `src`. Without `src`, the guide draws nothing and Elicit.js logs a warning. |
| `x / y` | `[a, b] \| (ctx) => [a, b]` | `the plot` | The picture's extent on that axis, in data units. When unset, the picture spans the plot on that axis. |
| `fit` | `'fill' \| 'cover' \| 'contain' \| 'none' \| 'scale-down' \| (ctx) => …` | `'fill'` | How the picture is sized in its box, as CSS `object-fit`. `'fill'` stretches the picture to the box, so data positions line up with the picture. |
| `position` | `string \| (ctx) => string` | `'center'` | Where the picture sits in its box, as CSS `background-position`: keywords and percentages. |
| `repeat` | `'no-repeat' \| 'repeat' \| 'repeat-x' \| 'repeat-y' \| (ctx) => …` | `'no-repeat'` | Whether the picture repeats, as CSS `background-repeat`. |
| `opacity` | `number \| (ctx) => number` | `1` | The picture's opacity. |

## Rule and region

`guides.rule` draws a line at a value on `x` or `y`, and `guides.region` shades the band between two values. Both guides convert their values through the same scales that the marks use, so the line and the band keep their data positions while you drag the points. Give a rule both `x` and `y` to draw a vertical and a horizontal line. Give a region both `x` and `y` to shade a vertical and a horizontal band.

### Example: A target band with a rule

guides.region shades y from 40 to 60. guides.rule draws a line at the midpoint, 50.

Try: **Drag** a dot in and out of the target band.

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
  guides: [
    guides.region({
      y: [40, 60],
      fill: "#1B3F60",
      opacity: 0.14,
    }),
    guides.rule({
      y: 50,
      label: "target 50",
    }),
  ],
  data: [
    { x: 20, y: 30 },
    { x: 50, y: 55 },
    { x: 80, y: 70 },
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
    point({
      fill: "#1B3F60",
      size: 9,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [move({ channels: ["x", "y"] })],
    }),
  ],
});
mount(chart.dom());
```

## An image behind the marks

`guides.image({ src })` draws a picture behind the gridlines and marks, as a CSS background image on the plot. With no `x` or `y`, the picture fills the plot. Give `x: [lo, hi]` and `y: [lo, hi]` in data units to place the picture. Elicit.js converts both pairs through the scales, so the picture moves when a scale changes. An axis left unset spans the plot.

`fit` defaults to `'fill'`, which stretches the picture to its box, so a point on the picture reads in the units of the axes. `fit`, `position` and `repeat` take the same values as on the [`image` channel](https://elicitjs.github.io/marks/image.md#settings), so `fit: 'none', repeat: 'repeat'` tiles a texture. `opacity` sets the picture's opacity.

### Example: A floor plan for placing a router and a speaker

guides.image places the plan over x from 0 to 40 and y from 0 to 30, so each point's x and y are metres on the plan.

Try: **Drag** the router and the speaker to where you would put them.

```javascript
const chart = Elicit({
  width: 440,
  height: 340,
  margins: {
    top: 14,
    right: 14,
    bottom: 30,
    left: 34,
  },
  data: [
    { item: "router", x: 6, y: 24 },
    { item: "speaker", x: 30, y: 6 },
  ],
  schema: {
    item: { type: "categorical" },
    x: {
      type: "quantitative",
      domain: [0, 40],
    },
    y: {
      type: "quantitative",
      domain: [0, 30],
    },
  },
  guides: [
    // The plan spans 40 × 30 m, so a point's x and y
    // read in metres on the plan.
    guides.image({
      src: "/images/floorplan.svg",
      x: [0, 40],
      y: [0, 30],
    }),
  ],
  marks: [
    point({
      fill: "#2B5D87",
      size: 8,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [move({ channels: ["x", "y"] })],
    }),
    text({
      fill: "#14283A",
      dy: -16,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "item" },
      },
    }),
  ],
});
mount(chart.dom());
```

To draw a picture for each row, or a picture inside a mark, see [Image](https://elicitjs.github.io/marks/image.md).

## The remainder of a budget

`guides.remaining()` writes how much of a budget is still unallocated. A reader needs that count while placing tokens or splitting a total.

```js
// Writes "3 tokens left".
guides.remaining({
  field: "y",
  total: 20,
  unit: "token",
});
// Writes "45 of 100 left".
guides.remaining({
  field: "y",
  total: 100,
});
```

When `total` is unset, `guides.remaining` reads the target from the dataset's `maintainSum` constraint, so the guide shows the total that the constraint enforces. With neither a `total` nor a `maintainSum` for the field, the guide draws nothing and Elicit.js logs a warning.

- `field` names the column being allocated. When `field` is unset, the guide reads the `maintainSum`'s field, else the one column that the chart's edits write, else `y`.
- `unit` names the counted thing, so the text reads "3 tokens left".
- `anchor` sets the corner: `"top-right"` (default), `"top-left"`, `"bottom-right"` or `"bottom-left"`.
- `label` takes a function of `(remaining, used, total)` that returns your own wording.

### Example: A budget with its remainder

guides.remaining sets no total, so the guide reads the target of 100 from the maintainSum constraint.

Try: **Drag** a bar. The count of points left changes with the total.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 26,
    right: 14,
    bottom: 26,
    left: 34,
  },
  // `guides.remaining` sets no `total`, so the guide
  // reads the target from the `maintainSum` constraint.
  guides: [
    guides.remaining({
      field: "y",
      unit: "point",
    }),
  ],
  data: [
    { x: "A", y: 25 },
    { x: "B", y: 20 },
    { x: "C", y: 15 },
    { x: "D", y: 10 },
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
  constraints: [
    clamp({ min: 0 }),
    maintainSum({
      total: 100,
      strategy: "cap",
    }),
  ],
  marks: [
    barY({
      fill: "#8A78C0",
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
