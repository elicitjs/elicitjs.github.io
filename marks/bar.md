# Bar

> Source: https://elicitjs.github.io/marks/bar/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`bar` draws one rectangle per row. A categorical **band** on one axis places each bar, and a **value** on the other axis sets the bar's length from the baseline, or a span from `x1` to `x2` or from `y1` to `y2`. `barY` draws vertical bars and `barX` horizontal bars. `bar` infers the orientation from the span channels, then from the axis that has a band scale. For a rectangle placed by values on both axes, use [`rect`](https://elicitjs.github.io/marks/rect.md) with `brushRect()`.

## API reference

### `bar(options) · barY(options) · barX(options)`

Import `plot` from `elicitjs`. `barY` draws vertical bars and `barX` horizontal bars. `bar` infers the orientation from the span channels, then from the axis that has a band scale. All three take these options.

JSON keyword: `plot.bar`, `plot.barY`, `plot.barX`

```ts
bar({ channels, orientation, cornerRadius, gradient, edits, id }) → Mark
barY(options) → Mark   // orientation: "vertical"
barX(options) → Mark   // orientation: "horizontal"
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | The channels: a band axis for the category, and a linear axis for the value or the span. See **Channels**. |
| `image` | `string \| (d) => string \| ChannelSpec` |   | A background image: Elicit.js paints the image at a URL inside each bar in place of the fill. The channel takes `fit`, `position` and `repeat` params, as in CSS. See [Image](https://elicitjs.github.io/marks/image.md#settings). |
| `orientation` | `'vertical' \| 'horizontal'` | `auto` | Sets the direction of the bars on `bar`. `barY` sets `'vertical'`, and `barX` sets `'horizontal'`. |
| `handles / handleSize / handleColor` | `boolean \| 'hit' / number / string` | `true with a stack edit / 5 / theme` | The dots on the boundaries of a stacked bar. When `handles` is unset, Elicit.js draws the boundary handles if the mark carries an `edit.stack.*` edit. `true` draws the handles on every stacked bar, as plain ink when no edit grabs them. `'hit'` keeps the handles grabbable and draws nothing. `false` removes the handles. `handleSize` sets the handle radius in px, and `handleColor` the handle fill. |
| `gradient` | `{ stops, direction }` |   | Fills each bar with a linear gradient over the bar’s own box, in place of a flat `fill`. `stops` lists `[offset, colour]` pairs, with offsets from 0 to 1. `direction` defaults to `'vertical'`, from bottom to top. `'horizontal'` runs from left to right. |
| `cornerRadius` | `number \| (d) => number` | `theme (0)` | Sets the corner radius in px for every bar. A function of the row, or a `cornerRadius` channel, sets the radius per row. Defaults to the theme’s `marks.bar.cornerRadius`. |
| `edits` | `Edit[]` |   | The edits that act on the whole mark. An edit on one channel goes in `channels[ch].edit`. A stacked bar also takes `edit.stack.cut()`, `edit.stack.edge()` and `edit.stack.merge()`. |
| `fill, stroke, …` | `style` | `fill: 'steelblue'` | Constant styles for every bar, set on the mark. A style that encodes a field goes in `channels`. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x` | `band \| linear` | The category on a band scale for vertical bars, or the value on a linear scale for horizontal bars. |
| `y` | `band \| linear` | The value on a linear scale for vertical bars, or the category on a band scale for horizontal bars. Put `edit: move()` on the value channel to drag the bars. |
| `y1 / y2` | `linear` | The ends of a vertical span on `barY`: each bar runs from `y1` to `y2`. With one end given, the other end sits at the baseline. |
| `x1 / x2` | `linear` | The ends of a horizontal span on `barX`: each bar runs from `x1` to `x2`, as in a Gantt chart. With one end given, the other end sits at the baseline. |
| `xOffset / yOffset` | `band` | Splits each `x` (or `y`) category into one sub-band per value of a second categorical field, for grouped bars. |
| `stack` | `categorical \| ordinal field` | Stacks the rows that share a band. The field names each segment and orders the segments by the field’s schema domain, then by first appearance. `edit.stack.cut()` writes the new segment’s category to the field. Declare a schema domain on the value field that covers the stacked total. |
| `cornerRadius` | `px` | Sets each bar’s corner radius in px. A field on `cornerRadius` gives the radius in px directly. To convert the field through a scale, give the channel `scale: { range }` in px. |
| `fill, stroke, strokeWidth, opacity` | `const \| field` | A constant, or a field converted through the channel’s scale. On `fill` and `stroke`, a categorical field takes an `ordinal` scale and a quantitative field a `sequential` scale. |

Returns / emits: A **mark** that draws one `rect` per row, and one handle circle per stack boundary when boundary handles are drawn.

## A band axis and a value axis

A `band` scale on the category axis divides the axis into one slot per category, and each bar fills the slot of its category. A `linear` scale on the value axis sets each bar's length from the baseline.

### Example: A vertical bar chart

x encodes the categorical field cat on a band scale. y encodes the quantitative field n on a linear scale.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { cat: "A", n: 30 },
    { cat: "B", n: 55 },
    { cat: "C", n: 22 },
    { cat: "D", n: 44 },
  ],
  schema: {
    cat: ["A", "B", "C", "D"],
    n: [0, 60],
  },
  marks: [
    bar({
      fill: "#50AEB7",
      channels: {
        x: "cat",
        y: "n",
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Bars coloured by a field

fill: "kind" inside channels colours each bar by its kind. A fill option on the mark sets one colour for every bar.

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
    { cat: "A", n: 34, kind: "low" },
    { cat: "B", n: 58, kind: "high" },
    { cat: "C", n: 22, kind: "low" },
    { cat: "D", n: 47, kind: "high" },
  ],
  schema: {
    cat: ["A", "B", "C", "D"],
    n: [0, 60],
    kind: ["low", "high"],
  },
  marks: [
    bar({
      channels: {
        x: "cat",
        y: "n",
        fill: "kind",
      },
    }),
  ],
});
mount(chart.dom());
```

`gradient: { stops, direction }` fills each bar with a linear gradient over the bar's own box. `stops` lists `[offset, colour]` pairs, with `offset` from 0 to 1. `direction` defaults to `'vertical'`, which runs from offset 0 at the bottom of the bar to 1 at the top. `'horizontal'` runs from left to right. `area` and `rect` take the same option.

### Example: Bars filled with a vertical gradient

The stops run from a pale colour at offset 0 to teal at offset 1, so each bar shades from pale at the bottom to teal at the top.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { cat: "A", n: 30 },
    { cat: "B", n: 55 },
    { cat: "C", n: 22 },
    { cat: "D", n: 44 },
  ],
  schema: {
    cat: ["A", "B", "C", "D"],
    n: [0, 60],
  },
  marks: [
    bar({
      // Offset 0 sits at the bottom of each bar and
      // offset 1 at the top.
      gradient: {
        stops: [
          [0, "#EDF7F8"],
          [1, "#50AEB7"],
        ],
      },
      channels: {
        x: "cat",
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

## Horizontal bars (barX)

Put the band on `y` and the value on `x` to draw horizontal bars. `barX` sets the horizontal orientation. `bar` infers the horizontal orientation when `y` has a band scale and `x` does not.

### Example: Horizontal bars drawn with barX

y places each region on a band scale. x sets each bar's length rightward from the baseline, on a linear scale.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 14,
    right: 16,
    bottom: 26,
    left: 60,
  },
  data: [
    { region: "North", sales: 42 },
    { region: "South", sales: 68 },
    { region: "East", sales: 30 },
    { region: "West", sales: 54 },
  ],
  schema: {
    region: ["North", "South", "East", "West"],
    sales: [0, 80],
  },
  marks: [
    barX({
      fill: "#1B3F60",
      channels: {
        y: "region",
        x: "sales",
      },
    }),
  ],
});
mount(chart.dom());
```

## Stacked bars

The `stack` channel places the rows that share a band end to end. Each segment starts at the running total of the segments below it in the band. Rows with the same `x` value stack together, or rows with the same `y` value for `barX`. Declare a schema domain on the value field that covers the stacked total.

The `stack` field names each segment. Declare the `stack` field `categorical` or `ordinal`. Elicit.js logs a warning for any other data type. Segments follow the order of the `stack` field's schema domain, so a category takes the same place in the stack in every band. Values outside the declared domain, or every value when the field declares no domain, follow in the order in which they first appear in the rows. To colour each segment by category, bind `fill` to the same field as `stack`.

`xOffset` places the rows of a band side by side, and `stack` places the rows end to end. With neither channel, rows that share a band draw over each other, and Elicit.js logs a warning. Elicit.js skips the warning when the bars are translucent, with a constant `opacity` or `fillOpacity` below 1. A span (`x1`/`x2` or `y1`/`y2`) sets each bar's own ends, so Elicit.js ignores `stack` on a spanned bar and logs a warning.

### Example: A stacked bar chart

stack and fill both encode asset. The schema declares pct from 0 to 100, which covers each year's total.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 40,
  },
  data: [
    { year: "2023", asset: "stocks", pct: 50 },
    { year: "2023", asset: "bonds", pct: 30 },
    { year: "2023", asset: "cash", pct: 20 },
    { year: "2024", asset: "stocks", pct: 65 },
    { year: "2024", asset: "bonds", pct: 20 },
    { year: "2024", asset: "cash", pct: 15 },
  ],
  schema: {
    year: ["2023", "2024"],
    asset: ["stocks", "bonds", "cash"],
    pct: [0, 100],
  },
  legends: true,
  marks: [
    bar({
      channels: {
        x: "year",
        y: "pct",
        stack: "asset",
        fill: "asset",
      },
    }),
  ],
});
mount(chart.dom());
```

## Grouped bars (xOffset, yOffset)

`xOffset` splits each `x` category into one sub-band per value of a second field, so the bars of one category sit side by side. `yOffset` splits each `y` category the same way, for grouped `barX` bars. An offset channel requires a categorical field on its parent axis. On a continuous parent axis, Elicit.js ignores the offset and logs a warning. An offset channel draws no axis, so colour the groups with `fill` on the same field and turn on the `fill` legend.

An offset channel's `padding` defaults to `0`, so the sub-bands touch. The padding of the `x` band scale sets the gap between categories. `scale: { padding }` on the offset channel opens a gap between the bars of each group. `yOffset` places the first value of its domain at the bottom of the slot, as a band `y` axis does.

### Example: Grouped bars

xOffset: "year" splits each region into three sub-bands. The move() edit on y writes the sales of the bar you drag.

Try: **Drag** any bar up or down to set its sales.

```javascript
const chart = Elicit({
  width: 400,
  height: 250,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 36,
  },
  data: [
    { region: "North", year: "2022", sales: 40 },
    { region: "North", year: "2023", sales: 55 },
    { region: "North", year: "2024", sales: 62 },
    { region: "South", year: "2022", sales: 30 },
    { region: "South", year: "2023", sales: 34 },
    { region: "South", year: "2024", sales: 48 },
    { region: "West", year: "2022", sales: 52 },
    { region: "West", year: "2023", sales: 47 },
    { region: "West", year: "2024", sales: 58 },
  ],
  schema: {
    region: ["North", "South", "West"],
    year: ["2022", "2023", "2024"],
    sales: [0, 80],
  },
  marks: [
    barY({
      channels: {
        x: "region",
        xOffset: "year",
        y: {
          field: "sales",
          edit: move(),
        },
        fill: {
          field: "year",
          legend: {
            anchor: "top",
            title: false,
          },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

Elicit.js draws a bar for a row only when the row holds both a category and a group. With both `xOffset` and `stack`, each sub-band holds its own stack. `create()` and `toggle()` read the category and the group from the click position, on a grouped `barY` and on a grouped `barX`. `move({ channels: ["x", "xOffset"] })` drags a bar into another category and group.

### Example: Estimating 2024 beside a fixed 2023 bar in each region

context marks the 2023 rows as given, so the 2023 rows are locked and left out of getData(). You drag the 2024 bar beside each 2023 bar.

Try: **Drag** a teal 2024 bar to your estimate. The grey 2023 bars stay fixed.

```javascript
// `given` holds the 2023 sales of each region. Each
// region also gets a 2024 row that starts at the same
// value, for you to set.
const regions = ["North", "South", "West", "East"];
const given = {
  North: 55,
  South: 34,
  West: 47,
  East: 40,
};
const chart = Elicit({
  width: 400,
  height: 250,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 36,
  },
  data: regions.flatMap((region) => [
    { region, year: "2023", sales: given[region] },
    { region, year: "2024", sales: given[region] },
  ]),
  context: (d) => d.year === "2023",
  schema: {
    region: {
      type: "categorical",
      domain: regions,
    },
    year: {
      type: "categorical",
      domain: ["2023", "2024"],
    },
    sales: {
      type: "quantitative",
      domain: [0, 80],
    },
  },
  constraints: [clamp({ min: 0 })],
  marks: [
    barY({
      channels: {
        x: { field: "region" },
        xOffset: {
          field: "year",
          scale: { padding: 0.1 },
        },
        y: {
          field: "sales",
          edit: move(),
        },
        fill: {
          field: "year",
          scale: { range: ["#BCC9D4", "#50AEB7"] },
          legend: {
            anchor: "top",
            title: false,
          },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Slicing a stack

A stacked bar divides one total among the rows of a band. Three edits reshape the stack, and the same three edits reshape a [pie or donut](https://elicitjs.github.io/marks/arc.md#slice):

- `edit.stack.cut()` divides a segment in two at the point you **click** inside the segment.
- `edit.stack.edge()` moves value across a boundary as you **drag** the boundary. Only the two segments on either side of the boundary change.
- `edit.stack.merge()` joins the two segments on either side of a boundary into one when you **double-click** the boundary.

All three edits keep the band's total. A cut splits one row's value between two rows. A boundary drag moves value from one row to the next. A merge adds the upper row's value to the lower row and removes the upper row.

Elicit.js draws a handle on each boundary when the mark carries an `edit.stack.*` edit. The `handles`, `handleSize` and `handleColor` options style the boundary handles. With `pick: "nearest"`, a press near a boundary grabs the boundary, which makes thin segments easier to reach. A focused boundary handle moves one step with each arrow key.

A cut mints a row and writes a category from the `stack` field's schema domain into the new row, so you build a stack without typing a name. Elicit.js picks a category that sorts next to the cut segment's category, so the other segments keep their places. A **closed** domain, the default, hands out the categories that the band does not use yet. When the band uses every category, Elicit.js refuses the cut and logs a warning. Each band draws on the whole domain, so a cut in 2023 and a cut in 2024 can both take `bonds`.

### Example: Cutting a stack into parts

Each year starts as one stocks segment at 100%. The asset domain declares four categories, so each band takes three cuts before the domain runs out.

Try: **Click** inside a segment to cut the segment. **Drag** a boundary to move value between two segments, or **double-click** a boundary to merge the two segments.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 40,
  },
  data: [
    { year: "2023", asset: "stocks", pct: 100 },
    { year: "2024", asset: "stocks", pct: 100 },
  ],
  schema: {
    year: {
      type: "categorical",
      domain: ["2023", "2024"],
    },
    asset: {
      type: "categorical",
      domain: ["stocks", "bonds", "cash", "gold"],
    },
    pct: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  legends: true,
  marks: [
    bar({
      channels: {
        x: { field: "year" },
        y: { field: "pct" },
        stack: { field: "asset" },
        fill: { field: "asset" },
      },
      edits: [
        edit.stack.cut(),
        edit.stack.edge(),
        edit.stack.merge(),
      ],
    }),
  ],
});
mount(chart.dom());
```

With `open: true` on the field's schema entry, the declared domain becomes a starting set. A cut that finds no free category adds a new category to the domain. The cut's `label` option names the new category, followed by a number, and `label` defaults to `"Category"`. Rename a new category with `edit.scale.categories()`. A `stack` field with no declared domain takes new categories the same way.

Elicit.js skips the out-of-domain check on an open field's seed rows. The scale of an open field lists the declared categories first, then every other value in the rows, in order of first appearance.

### Example: Adding holdings to an open domain

The schema declares holding with open: true, so each cut adds a new category to the domain. cut({ label: "Holding" }) names the new categories Holding 2, Holding 3 and so on.

Try: **Click** inside a segment to add a holding.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 40,
  },
  data: [{ year: "2024", holding: "VTI", pct: 100 }],
  schema: {
    year: {
      type: "categorical",
      domain: ["2024"],
    },
    holding: {
      type: "categorical",
      domain: ["VTI"],
      open: true,
    },
    pct: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  legends: true,
  marks: [
    bar({
      channels: {
        x: { field: "year" },
        y: { field: "pct" },
        stack: { field: "holding" },
        fill: { field: "holding" },
      },
      edits: [
        edit.stack.cut({ label: "Holding" }),
        edit.stack.edge(),
        edit.stack.merge(),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Explicit spans (x1/x2, y1/y2)

With two endpoint channels on the value axis, `x1`/`x2` for `barX` or `y1`/`y2` for `barY`, each bar runs from one endpoint to the other. With one endpoint given, the other end sits at the baseline. Use a span for a range per category, as in a Gantt chart. `x1` and `x2` share the x scale, and `y1` and `y2` share the y scale. The shared scale takes its type and domain from the endpoint fields that the schema declares. Declare both endpoint fields, because Elicit.js logs a warning for an endpoint field that the schema leaves out.

### Example: Years active per person

barX draws each person's bar from start on x1 to end on x2. y places each person on a band scale.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
  margins: {
    top: 14,
    right: 16,
    bottom: 26,
    left: 60,
  },
  data: [
    { person: "Ada", start: 1830, end: 1852 },
    { person: "Grace", start: 1930, end: 1992 },
    { person: "Alan", start: 1931, end: 1954 },
  ],
  schema: {
    person: {
      type: "categorical",
      domain: ["Ada", "Grace", "Alan"],
    },
    start: {
      type: "quantitative",
      domain: [1820, 2000],
    },
    end: {
      type: "quantitative",
      domain: [1840, 2000],
    },
  },
  marks: [
    barX({
      fill: "#8A78C0",
      channels: {
        y: { field: "person" },
        x1: { field: "start" },
        x2: { field: "end" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: A span resized by its edges and moved by its body

brushSpan() resizes one end when you grab within edgeInset pixels of that end, and moves the whole span when you grab the body. When you drag one edge past the other, Elicit.js swaps start and end on release, so start stays at or below end and the bar keeps its place.

Try: **Drag** an edge to resize the bar, or the body to move the whole bar. Drag one edge past the other, and the bar keeps its place as start and end swap.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
  margins: {
    top: 14,
    right: 16,
    bottom: 26,
    left: 60,
  },
  data: [
    { person: "Ada", start: 1830, end: 1852 },
    { person: "Grace", start: 1930, end: 1992 },
    { person: "Alan", start: 1931, end: 1954 },
  ],
  schema: {
    person: {
      type: "categorical",
      domain: ["Ada", "Grace", "Alan"],
    },
    start: {
      type: "quantitative",
      domain: [1820, 2000],
    },
    end: {
      type: "quantitative",
      domain: [1840, 2000],
    },
  },
  marks: [
    barX({
      fill: "#50AEB7",
      channels: {
        y: { field: "person" },
        x1: { field: "start" },
        x2: { field: "end" },
      },
      edits: [
        brushSpan({
          channels: ["x1", "x2"],
          threshold: 40,
          edgeInset: 10,
          guide: true,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Editing bars

With `edit: move()` on the value channel, a drag on a bar writes a new value to the bar's row. With `pick: "nearest"`, a press anywhere in a bar's column grabs the bar, which makes thin bars easier to reach. A press beside the column also grabs the bar when the press lies within `threshold` px of the column, and `threshold` defaults to 40. A bar dragged to the baseline draws at zero length and keeps a grab target at least 12 px thick, with either pick, so you can drag the bar back up.

### Example: Dragging a bar to a new value

The move() edit on y converts the pointer's position through the y scale into a new value of y.

Try: **Drag** a bar up or down. The bar's y value follows the pointer.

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
    x: ["A", "B", "C", "D"],
    y: [0, 100],
  },
  marks: [
    bar({
      fill: "#50AEB7",
      channels: {
        x: "x",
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

### Example: Grabbing a bar from anywhere in its column

pick: "nearest" grabs the bar nearest the pointer, within the 40-pixel threshold. guide: true draws the catchment ring that shows the threshold.

Try: **Drag** from anywhere in a column to grab that column's bar.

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
    bar({
      fill: "#50AEB7",
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move({
            pick: "nearest",
            threshold: 40,
            guide: true,
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```
