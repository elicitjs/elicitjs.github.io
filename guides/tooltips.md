# Tooltips & crosshair

> Source: https://elicitjs.github.io/guides/tooltips/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`guides.tip` shows the values of the row under the pointer, and `guides.crosshair` shows the value on each axis at the pointer. `tip: true` on a mark adds a tip for that mark. Both guides follow the pointer and pass every gesture through to the marks, so you can drag a mark while the mark's tip is showing.

## API reference

### `guides.tip(options) · tip (on a mark)`

Draws a tooltip of the row under the pointer. A tip writes no data, so gestures pass through the tip, and a tip also shows on read-only rows. Every mark takes `tip` as a shorthand for a tip bound to that mark.

JSON keyword: `guides.tip`

```ts
barY({ tip: true, … })                 // every column of the row
barY({ tip: ["city", "rain"], … })    // these columns
barY({ tip: (d) => `${d.city}: ${d.rain}`, … })
guides.tip({ mark, text, anchor, dx, dy, fill, stroke, fontSize, format, touch }) → Guide
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `mark` | `string` | `any mark` | The `id` of the mark whose rows the tip reads. When unset, the tip reads the topmost mark under the pointer. |
| `text` | `string[] \| (row, ctx) => string \| string[]` | `every column` | The columns to show as `column: value` lines, or a function of the row that returns a string or an array of lines. When unset, the tip shows every column that holds a number, a string, a boolean or a date. |
| `anchor` | `'pointer' \| 'mark' \| (ctx) => …` | `'pointer'` | Where the box sits: beside the pointer, or beside the mark's centre. The box flips to the other side of its anchor to stay inside the plot. |
| `dx / dy` | `number \| (ctx) => number` | `12 / 12` | The box's offset from its anchor, in px. |
| `fill / stroke` | `string \| (ctx) => string` | `theme background / axis stroke` | The box's fill and border colour. |
| `fontSize` | `number \| (ctx) => number` | `theme.font.labelSize ?? theme.font.size + 1` | The text size, in px. `fontSize` defaults to the theme’s `font.labelSize`. When the theme sets no `labelSize`, `fontSize` defaults to `font.size + 1`, which gives 11 px in the default theme. |
| `format` | `string \| (v) => string` |   | How a number prints: a d3 format specifier or a function of the value. Without `format`, numbers round to three decimals. |
| `touch` | `boolean \| (ctx) => boolean` | `true` | With `true`, the tip shows for a finger while the finger is on the chart. `false` shows the tip only for a mouse. |

### `guides.crosshair(options)`

Draws rules through the pointer across the plot, and labels each rule with its axis value at the pointer. The rules are drawn only while the pointer is inside the plot.

JSON keyword: `guides.crosshair`

```ts
guides.crosshair({ x, y, readout, stroke, strokeDash, fontSize, format, touch }) → Guide
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `x / y` | `boolean` | `true / true` | Which rules to draw: the vertical rule reads `x`, and the horizontal rule reads `y`. Elicit.js reads `x` and `y` once, when the guide is made. |
| `readout` | `boolean \| (ctx) => boolean` | `true` | Labels each rule with its axis value, at the plot's bottom and left edges. |
| `stroke / strokeDash` | `string \| (ctx) => string` | `theme.guide.rule / '3 3'` | The rules' colour and dash pattern. |
| `fontSize` | `number \| (ctx) => number` | `theme.font.labelSize ?? theme.font.size + 1` | The readout size, in px. `fontSize` defaults to the theme’s `font.labelSize`. When the theme sets no `labelSize`, `fontSize` defaults to `font.size + 1`, which gives 11 px in the default theme. |
| `format` | `string \| (v) => string` |   | How a label prints: a d3 format specifier or a function of the value. Without `format`, numbers round to two decimals. |
| `touch` | `boolean \| (ctx) => boolean` | `true` | With `true`, the rules follow a finger while the finger is on the chart. `false` draws the rules only for a mouse. |

## Tooltips

`tip: true` on a mark shows a tooltip for the row under the pointer, with one `column: value` line for each column that holds a number, a string, a boolean or a date. Pass a list of columns, `tip: ["city", "rain"]`, to show only those columns. Pass a function of the row, `tip: (d) => string`, to write your own text.

A tip is a guide, so gestures pass through the tooltip to the bar beneath. A tip also shows on read-only rows, such as a locked seed or a [context row](https://elicitjs.github.io/editing/existence.md#context).

### Example: A tip on every bar

The barY sets tip: true and a move() edit on rain. The tooltip follows the pointer, and a drag on the bar beneath the tooltip changes rain.

Try: **Hover** a bar to read its values. **Drag** the bar while the tip is showing.

```javascript
const chart = Elicit({
  width: 400,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 40,
  },
  schema: {
    city: {
      type: "categorical",
      domain: ["Lima", "Oslo", "Pune", "Rome"],
    },
    rain: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { city: "Lima", rain: 12 },
    { city: "Oslo", rain: 64 },
    { city: "Pune", rain: 78 },
    { city: "Rome", rain: 41 },
  ],
  marks: [
    barY({
      fill: "#50AEB7",
      // `tip: true` shows a tooltip of the row's
      // columns. A drag on the bar beneath the tooltip
      // still changes `rain`.
      tip: true,
      channels: {
        x: { field: "city" },
        y: {
          field: "rain",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

`guides.tip()` declares a tip in `guides: [...]` and takes every tip option. `text` takes a list of columns, or a function of the row that returns a string or an array of lines. `anchor: "mark"` places the box beside the mark's centre in place of the pointer. `mark` limits the tip to the mark with that `id`. `format` sets how numbers print, as a d3 format specifier or a function. Without `format`, numbers round to three decimals.

On a touch screen, the tip shows while your finger is on the chart. Set `touch: false` to show the tip only for a mouse. See [Mobile & touch](https://elicitjs.github.io/mobile.md#hover).

### Example: A tip in your own words

guides.tip({ anchor: "mark", text: (d) => [...] }) writes two lines beside the point: the party and its share of the vote.

Try: **Hover** a point to read the party's share. **Drag** the point up or down to change the share.

```javascript
const chart = Elicit({
  width: 400,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 40,
  },
  schema: {
    party: {
      type: "categorical",
      domain: ["Green", "Labour", "Liberal", "Other"],
    },
    share: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  data: [
    { party: "Green", share: 12 },
    { party: "Labour", share: 38 },
    { party: "Liberal", share: 31 },
    { party: "Other", share: 9 },
  ],
  guides: [
    guides.tip({
      anchor: "mark",
      text: (d) => [
        `${d.party}`,
        `${d.share.toFixed(0)}% of the vote`,
      ],
    }),
  ],
  marks: [
    point({
      fill: "#7DB86B",
      size: 8,
      channels: {
        x: { field: "party" },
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

## Crosshair

`guides.crosshair()` draws a dashed vertical rule and a dashed horizontal rule through the pointer, across the plot. Each rule is labelled with its axis value at the pointer: the x value at the plot's bottom edge, and the y value at the plot's left edge. Set `x: false` or `y: false` to draw one rule. Set `readout: false` to draw the rules without labels. `format` sets how the labels print. Without `format`, numbers round to two decimals.

The rules are drawn only while the pointer is inside the plot. Gestures pass through the rules to the marks. On a touch screen, the rules follow your finger while the finger is down. Set `touch: false` to draw the rules only for a mouse.

### Example: A crosshair with readouts

guides.crosshair({ format: ".1f" }) labels the hours and the score at the pointer, to one decimal.

Try: **Move** the pointer over the plot to read both axes. **Drag** a point and read the labels to set the point to an exact value.

```javascript
const chart = Elicit({
  width: 420,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 40,
  },
  schema: {
    hours: {
      type: "quantitative",
      domain: [0, 12],
    },
    score: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { hours: 2, score: 35 },
    { hours: 4, score: 52 },
    { hours: 7, score: 68 },
    { hours: 10, score: 81 },
  ],
  guides: [guides.crosshair({ format: ".1f" })],
  marks: [
    point({
      fill: "#EE7B5E",
      size: 6,
      channels: {
        x: { field: "hours" },
        y: { field: "score" },
      },
      edits: [move({ channels: ["x", "y"] })],
    }),
  ],
});
mount(chart.dom());
```
