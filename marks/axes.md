# Axis, Grid & Rule

> Source: https://elicitjs.github.io/marks/axes/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

An axis draws a scale's spine, ticks and labels, and a grid draws a line across the plot at each tick. Axes and grids are **chart elements**, which draw a scale in place of rows. Configure axes and grids with the spec's `axes: {…}` option, or compose `elements.axisX` and `elements.gridY` yourself. `ruleY` is a data mark that draws a reference line at a value.

## API reference

### `axes (on Elicit)`

The spec’s `axes` key builds the `axis` and `grid` elements below for each positional channel. An axis or grid that you compose yourself replaces the one that `axes` would build on that channel.

JSON keyword: `axis`

```ts
axes: false                                  // no axes at all
axes: { x, y, count, origin }                // per-channel config
axes: { y: { grid: true, ticks: 8 } }        // any axis option
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `x / y` | `object \| false` | `{}` | Options for the channel’s axis: any option in the axis table below, plus `grid`. `false` removes the channel’s axis and grid. |
| `count` | `boolean \| object` | `false` | Draws the `count` axis of a counting mark, such as [waffle](https://elicitjs.github.io/marks/waffle.md) or [dotStack](https://elicitjs.github.io/marks/dotstack.md). The count axis sits on the side along which the mark stacks. Pass an object to set the usual axis options. |
| `origin` | `boolean` | `auto` | Crosses both axes at zero, in place of the frame on the left and bottom. When the spec has no `axes` key and the chart has a [trend](https://elicitjs.github.io/marks/trend.md) mark, `origin` defaults to `true`. Set `origin` to `true` or `false` to override the default. |

Returns / emits: The `axis` and `grid` elements that `axes` adds, drawn in the background layer behind the data marks.

### `axis · axisX · axisY`

Draws a spine, ticks, labels and an optional title for one channel’s scale. Import `elements` from `elicitjs`, or configure the axis through the `axes` key above.

JSON keyword: `elements.axis`, `elements.axisX`, `elements.axisY`

```ts
axisX({ ticks, tickFormat, title, anchor, transform, grid, … }) → ChartElement
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `'x' \| 'y'` | `'x'` | The channel whose scale the axis draws. `axisX` and `axisY` set `channel`. |
| `anchor` | `'bottom'\|'top'\|'left'\|'right'` | `per axis` | The side the axis sits on. `anchor` defaults to `'bottom'` on x and `'left'` on y. |
| `transform` | `(ctx) => {x?,y?}` |   | Returns `{ x?, y? }` to replace the axis’s position, for an axis that crosses at the origin or a centred one-dimensional axis. An axis with a `transform` reserves no margin. |
| `ticks` | `number \| interval` | `5` | The approximate number of ticks on a continuous scale. A temporal scale also takes a d3 time interval, such as `d3.timeMonth`, and draws a tick at the start of each interval. |
| `tickValues` | `any[]` |   | The exact tick values. `tickValues` overrides `ticks`. |
| `tickFormat` | `string \| fn` | `auto` | A d3-format string or a formatter function. On a temporal scale, a string is a d3-time-format specifier, such as `"%b %Y"`. A `\n` in a label starts a second line. |
| `tickSize` | `number \| (v, i) => number` | `theme (6)` | The tick length in px. `0` draws no ticks. A function `(v, i) => number` sets each tick’s length. |
| `tickPadding` | `number` | `theme (3)` | Gap between a tick's end and its label, in pixels. |
| `labelAngle` | `number` | `theme (0)` | The rotation of the tick labels in degrees, counter-clockwise like a mark’s `angle`. The axis reserves the room that the turned labels need. |
| `title` | `string` |   | The axis title, centred along the axis past the tick labels. A y title turns to run along the axis. |
| `titleAngle` | `number` | `90 left · -90 right` | The title’s rotation in degrees. `0` lays a y title flat. An x title stays flat unless `titleAngle` is set. |
| `stroke / strokeWidth / line` | `style` | `theme (#6b7280 / 1 / true)` | The colour and width of the spine and ticks. `line: false` removes the spine. `stroke` also takes `(v, i) => colour` for each tick. |
| `fill / fontSize / fontFamily / fontWeight` | `style` | `theme (#374151 / 10)` | The paint of the tick labels. A label is text, so `fill` sets the label’s colour. `fill` and `fontWeight` also take a function for each tick. |
| `titleFill / titleFontSize / titleFontWeight / titlePadding` | `style` | `theme (label fill / fontSize + 1 / — / 0)` | The title’s paint, and `titlePadding`, the extra gap in px between the labels and the title. |
| `labelAlign / labelOffset` | `'start' \| 'middle' \| 'end' / number` | `theme (side's own / 0)` | `labelAlign` sets each tick label’s text-anchor, and `labelOffset` moves every label along the axis, in px. With a negative `tickPadding`, `labelAlign: 'start'` on a left axis puts the labels inside the plot. |
| `titleAnchor` | `'start' \| 'middle' \| 'end'` | `theme ('middle')` | Where the title sits along the axis. `'end'` places the title at the right of an x axis or the top of a y axis. A flat y title at either end sits beyond that end of the axis, above or below the plot, so leave room in that margin. |
| `offset` | `number` | `0` | Moves the axis away from the plot by this many px. |
| `grid` | `boolean \| grid options` | `false` | In the `axes` key, `grid: true` adds a grid at the axis’s ticks, and an object also styles the grid, as with `strokeDash` or `zero`. On an axis that you compose yourself, `grid` draws nothing and logs a warning: add `elements.gridX()` or `elements.gridY()` beside the axis. |
| `edit / edits` | `Edit / Edit[]` |   | An axis takes no gesture until you give the axis an edit. `edit.axis.scale()` changes the domain when you drag an end of the axis. See [editing the scale](https://elicitjs.github.io/editing/axis.md). |
| `field` | `string` | `every field on the scale` | Names the one field whose domain an edit on this axis writes. Without `field`, an edit on the axis writes the domain of every field on the axis’s scale. |
| `table` | `string` | `the primary table` | The name of the table that an edit on this axis writes. |
| `handleColor / handleSize` | `string / number` | `theme / 5` | The colour and size of the grips that an axis edit draws. An axis without an edit draws no grips. |
| `id` | `string` |   | Gives the axis one identity across renders, as on every mark. |

Returns / emits: A chart **element** that draws `line` and `text` nodes in the background layer, and redraws when the domain changes.

### `grid · gridX · gridY`

Draws a line across the whole plot at each tick of one channel's scale.

JSON keyword: `elements.grid`, `elements.gridX`, `elements.gridY`

```ts
gridY({ ticks, tickValues, stroke, strokeWidth }) → ChartElement
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `'x' \| 'y'` | `'x'` | The channel whose scale sets the lines. `gridX` and `gridY` set `channel`. |
| `ticks` | `number` | `5` | The approximate number of lines on a continuous scale. |
| `tickValues` | `any[]` |   | The exact values at which lines draw. `tickValues` overrides `ticks`. |
| `stroke / strokeWidth / strokeDash / opacity` | `style` | `theme (#e5e7eb / 1)` | The paint of the lines. `stroke`, `strokeWidth` and `strokeDash` also take `(v, i) => value` for each line. |
| `zero` | `boolean \| { stroke, strokeWidth, strokeDash }` | `theme (none)` | Draws an emphasised line at 0 on a continuous scale whose domain contains 0. `true` takes the theme’s `grid.zero` style, and an object sets a style of its own. |
| `bandPosition` | `number` | `theme (0.5)` | On a band scale, the position of each line within its band, from `0` at the band’s start edge to `1` at its end. `0` draws the lines between the categories. |
| `id` | `string` |   | Gives the grid one identity across renders, as on every mark. |

Returns / emits: A chart **element** that draws one `line` across the plot at each tick.

### `rule · ruleX · ruleY`

Draws a straight reference line across the plot at a value on one axis. With a pair of endpoint channels, a rule draws a **span**: a segment at a category, such as a lollipop stem or an error-bar whisker. Put an `edit` on an endpoint channel to make that end draggable. Elicit.js sets `pointerEvents: "none"` on a rule with no edit, so a whisker passes drags through to the handles beside it.

JSON keyword: `plot.rule`, `plot.ruleX`, `plot.ruleY`

```ts
ruleY({ channels: { y: { datum: 50 } } }) → Mark   // reference line at y = 50
ruleX({ channels: { x, y1, y2 } }) → Mark          // span per datum
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | The value channel takes `{ datum }` for one constant rule, or `{ field }` for one rule per row. A `y1`/`y2` or `x1`/`x2` channel switches the rule to span mode. |
| `orientation` | `'vertical' \| 'horizontal'` | `auto` | The axis that carries the reference value: `'vertical'` places the value on y. Elicit.js infers `orientation` from the channels, and `ruleY` and `ruleX` set it. |
| `edits` | `Edit[]` |   | Mark-level edits, as on any mark. An `edit` on an endpoint channel makes that endpoint draggable. |
| `discreteScale` | `'band' \| 'point'` |   | The scale type, `'band'` or `'point'`, of a categorical axis that the rule sits on. `discreteScale` stays unset by default, so a composite can set its own. |
| `strokeDash` | `string` |   | The dash pattern of the line, such as `"4 3"`. |
| `stroke, strokeWidth, opacity` | `style` | `stroke: the theme's ink` | The line's colour, width and opacity. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x / y` | `datum \| field` | The reference value. `{ datum: 50 }` takes data units and converts them through the scale. `{ value: 50 }` draws at 50 px. |
| `y1 / y2` | `linear` | The ends of a vertical span. With one endpoint, the span starts at the baseline of the value axis. |
| `x1 / x2` | `linear` | The ends of a horizontal span. |

Returns / emits: A **mark** that draws one `line` per row, across the plot or as a span. A rule whose channels read no field draws one line.

## Chart elements and data marks

The `elements` namespace holds `axis`, `grid`, `legend` and `axisRadial`. Pass a chart element in the spec's `elements: […]` list or in `marks`. See [the mark and element contracts](https://elicitjs.github.io/concepts/contracts.md).

A data mark encodes the dataset's fields through a `channels` map. A chart element draws one scale, which a singular `channel` option names, such as `'x'`, `'fill'` or `'theta'`. A chart element encodes no fields of its own. The exception, `axisRadial`, takes `x` and `y` channels to place one ring per row.

An element takes `stroke`, `fill` and `fontSize` as plain options, which paint the element's spine and labels.

An edit on a data mark writes a row. An `edit.axis.*` edit on an axis writes the scale's domain. When a `create` sits on a chart element, Elicit.js warns with `edit-never-fires`, and a click mints no row. Put `create` on a data mark. An element's edit writes the element's `field` option when set, else the first field that the element's scale encodes. A legend picker writes that field in the legend's target row.

A legend reserves space on its side of the chart. An axis reserves space for its tick labels and its title, including turned or multi-line labels, and the plot shrinks to fit.

The spec builds chart elements from two keys: `axes` for the positional scales, and [`legends`](https://elicitjs.github.io/marks/legend.md#legends-key) for the other scales.

## Composing elements in the spec

Compose axes and grids with `elements.axisX`, `elements.axisY` and `elements.gridY`, and pass them in the spec's `elements: […]` list or in `marks`. A composed axis replaces the implicit axis on its channel. A composed grid replaces only the implicit grid, so the implicit axis still draws unless `axes` turns the axis off.

### Example: A bar chart with axes and a grid composed in elements

axes: false turns off the implicit axes, and elements lists axisX, axisY and gridY. barY is the only data mark.

Try: **Drag** a bar to change n.

```javascript
// The spec's `elements` list takes chart elements from
// the `elements` namespace. A chart element also draws
// when listed in `marks`.
const chart = Elicit({
  width: 420,
  height: 220,
  margins: {
    top: 16,
    right: 16,
    bottom: 42,
    left: 52,
  },
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { cat: "A", n: 40 },
    { cat: "B", n: 70 },
    { cat: "C", n: 55 },
  ],
  axes: false,
  elements: [
    elements.axisX({
      ticks: 3,
      title: "category",
    }),
    elements.axisY({
      ticks: 4,
      title: "n",
    }),
    elements.gridY(),
  ],
  marks: [
    barY({
      channels: {
        x: { field: "cat" },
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

## Configuring axes with the axes key

`axes` takes an options object for each channel, which sets the ticks, the format and the title, or a `transform` that moves the axis. `axes: false` removes every implicit axis.

### Example: Axes configured with a grid, a tick count, a format and titles

The y axis sets grid: true, tickFormat: ".0%" and a title. The x axis sets ticks: 4 and a title.

```javascript
const chart = Elicit({
  width: 380,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 42,
    left: 62,
  },
  axes: {
    x: {
      ticks: 4,
      title: "Funnel step",
    },
    y: {
      grid: true,
      tickFormat: ".0%",
      title: "Conversion",
    },
  },
  data: [
    { step: "Visit", rate: 1.0 },
    { step: "Signup", rate: 0.62 },
    { step: "Active", rate: 0.41 },
    { step: "Paid", rate: 0.18 },
  ],
  schema: {
    step: {
      type: "categorical",
      domain: ["Visit", "Signup", "Active", "Paid"],
    },
    rate: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    bar({
      channels: {
        x: { field: "step" },
        y: { field: "rate" },
      },
    }),
  ],
});
mount(chart.dom());
```

`origin: true` crosses both axes at zero, in place of a `transform` on each channel. When `axes` is unset and the chart has a [`trend`](https://elicitjs.github.io/marks/trend.md) mark, `origin` defaults to `true`. `origin: false` keeps the axes on the left and bottom. A channel's own `transform` takes precedence over `origin`. Use a per-channel `transform` to cross at a value other than zero, or to move one axis only.

### Example: Axes crossing at the origin

axes: { origin: true } crosses the two axes at zero, with no transform written by hand.

```javascript
const chart = Elicit({
  width: 360,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 24,
    left: 28,
  },
  axes: {
    origin: true,
    x: { ticks: 5 },
    y: { ticks: 5 },
  },
  data: [
    { x: -8, y: 6 },
    { x: 5, y: -3 },
    { x: -4, y: -7 },
    { x: 9, y: 4 },
    { x: 2, y: 8 },
    { x: -6, y: 2 },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [-10, 10],
    },
    y: {
      type: "quantitative",
      domain: [-10, 10],
    },
  },
  marks: [
    point({
      size: 5,
      fill: "#50AEB7",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: A slider axis centred in a one-dimensional chart

The point encodes v on x only. A transform pins the x axis to the vertical centre, and y: false removes the y axis.

Try: **Drag** a dot along the axis to set v.

```javascript
const chart = Elicit({
  width: 360,
  height: 200,
  margins: {
    top: 16,
    right: 20,
    bottom: 24,
    left: 20,
  },
  axes: {
    x: {
      transform: ({ height }) => ({ y: height / 2 }),
      ticks: 5,
      title: "Belief (0-100)",
    },
    y: false, // `false` removes the implicit y axis.
  },
  data: [{ v: 20 }, { v: 55 }, { v: 80 }],
  schema: {
    v: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    point({
      size: 8,
      fill: "#1B3F60",
      channels: { x: { field: "v" } },
      edits: [move({ channels: ["x"] })],
    }),
  ],
});
mount(chart.dom());
```

## Axis titles and band order

`title` labels an axis. An x title sits centred below the tick labels. A y title on the left runs along the axis, reading bottom to top, and sits past the widest tick label, so the title clears every label. The plot shrinks to make room for the title.

A band or point y axis lists `domain[0]` at the bottom, in the direction that values increase. Set `scale: { reverse: true }` on the channel to list the categories from the top down, as Vega-Lite and Observable Plot do for a horizontal bar chart.

### Example: Titles along the axis

axes sets a title on x and on y. scale: { reverse: true } on the band y scale lists Sleep at the top.

Try: **Drag** a bar to change its hours.

```javascript
const chart = Elicit({
  width: 400,
  height: 240,
  margins: {
    top: 12,
    right: 16,
    bottom: 40,
    left: 96,
  },
  axes: {
    x: { title: "Hours per week" },
    // The y title runs along the axis, past the widest
    // label.
    y: { title: "Activity" },
  },
  data: [
    { activity: "Sleep", h: 52 },
    { activity: "Work", h: 40 },
    { activity: "Screens", h: 24 },
    { activity: "Exercise", h: 4 },
  ],
  schema: {
    activity: {
      type: "categorical",
      domain: ["Sleep", "Work", "Screens", "Exercise"],
    },
    h: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  marks: [
    barX({
      fill: "#1B3F60",
      channels: {
        // A band y axis puts `domain[0]` at the bottom.
        // `reverse` lists the categories from the top
        // down.
        y: {
          field: "activity",
          scale: { reverse: true },
        },
        x: {
          field: "h",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

`titleAngle` sets the title's rotation in degrees. `titleAngle: 0` lays a y title flat, for a short unit label.

### Example: A flat y title

axes: { y: { title: "°C", titleAngle: 0 } } lays the y title flat.

```javascript
const chart = Elicit({
  width: 400,
  height: 220,
  margins: {
    top: 14,
    right: 16,
    bottom: 28,
    left: 58,
  },
  axes: {
    y: {
      title: "°C",
      titleAngle: 0,
    },
  },
  data: [
    { m: 1, t: 4 },
    { m: 2, t: 6 },
    { m: 3, t: 10 },
    { m: 4, t: 14 },
    { m: 5, t: 18 },
    { m: 6, t: 22 },
  ],
  schema: {
    m: {
      type: "quantitative",
      domain: [1, 6],
    },
    t: {
      type: "quantitative",
      domain: [0, 30],
    },
  },
  marks: [
    lineY({
      stroke: "#EE7B5E",
      strokeWidth: 2,
      channels: {
        x: { field: "m" },
        y: {
          field: "t",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Styling an axis

`line`, `tickSize`, `tickPadding`, `labelAngle` and the paint options default to the [theme's](https://elicitjs.github.io/theming.md#chrome) `axis` token of the same name, so set an option once in a theme, or on one axis here. `line: false` removes the spine, and `tickSize: 0` removes the ticks. `tickPadding` sets the gap from tick to label, and `offset` moves the whole axis away from the plot. `labelAngle` turns the tick labels, and the axis reserves the room that the turned labels need. A `\n` in a formatted label starts a second line.

### Example: Turned labels

labelAngle: 40 turns the x labels, and tickSize: 0 removes the x ticks. The y grid takes strokeDash: "2 3".

Try: **Drag** a bar to change v.

```javascript
// `labelAngle` turns the tick labels, and the axis
// reserves room for the turned labels. A `\n` in a
// formatted label starts a second line.
const chart = Elicit({
  width: 460,
  height: 280,
  margins: {
    top: 16,
    right: 16,
    bottom: 20,
    left: 40,
  },
  axes: {
    x: {
      labelAngle: 40,
      tickSize: 0,
    },
    y: { grid: { strokeDash: "2 3" } },
  },
  data: [
    { brand: "Northwind Traders", v: 42 },
    { brand: "Contoso", v: 30 },
    { brand: "Fabrikam Fiber", v: 25 },
    { brand: "Adventure Works", v: 18 },
    { brand: "Tailspin Toys", v: 12 },
  ],
  schema: {
    brand: {
      type: "categorical",
      domain: [
        "Northwind Traders",
        "Contoso",
        "Fabrikam Fiber",
        "Adventure Works",
        "Tailspin Toys",
      ],
    },
    v: {
      type: "quantitative",
      domain: [0, 50],
    },
  },
  marks: [
    barY({
      channels: {
        x: { field: "brand" },
        y: {
          field: "v",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

`tickSize`, `stroke`, `fill` and `fontWeight` also take a function `(value, index) => …` that styles each tick, and so do a grid's `stroke`, `strokeWidth` and `strokeDash`. Use a function to mark a period boundary, such as the start of each year.

### Example: Ticks and gridlines styled by month

Each January takes a long tick, a bold two-line label and a solid gridline. The other months take short ticks and dashed gridlines.

Try: **Drag** a point on the line to change price.

```javascript
// Functions of each tick's value give every January a
// long tick, a bold two-line label and a solid
// gridline. The other months take short ticks and
// dashed lines.
const months = d3.timeMonths(
  new Date(2006, 0, 1),
  new Date(2008, 0, 2),
);
const isJan = (d) => d.getMonth() === 0;
const chart = Elicit({
  width: 520,
  height: 260,
  margins: {
    top: 16,
    right: 20,
    bottom: 20,
    left: 40,
  },
  axes: {
    x: {
      tickValues: months,
      tickFormat: (d) =>
        isJan(d)
          ? d3.timeFormat("%b\n%Y")(d)
          : d3.timeFormat("%b")(d)[0],
      tickSize: (d) => (isJan(d) ? 14 : 4),
      fontWeight: (d) => (isJan(d) ? "bold" : null),
      line: false,
      // The paired grid takes the axis's `tickValues`,
      // and `strokeDash` takes a function per line too.
      grid: {
        strokeDash: (d) => (isJan(d) ? null : "2 3"),
      },
    },
  },
  data: months.map((date, i) => ({
    date,
    price: 420 + 140 * Math.sin(i / 4) + i * 8,
  })),
  schema: {
    date: {
      type: "temporal",
      domain: [months[0], months[months.length - 1]],
    },
    price: {
      type: "quantitative",
      domain: [200, 800],
    },
  },
  marks: [
    lineY({
      channels: {
        x: { field: "date" },
        y: {
          field: "price",
          edit: move(),
        },
      },
      handles: true,
    }),
  ],
});
mount(chart.dom());
```

`labelAlign` sets each label's text-anchor, and `labelOffset` moves every label along the axis, in pixels. A negative `tickPadding` with `labelAlign: "start"` puts a left y axis's labels inside the plot. A grid's `bandPosition: 0` draws each line at the start edge of a band, between the categories. `titleAnchor` places the title along the axis. On a left y axis, `titleAnchor: "end"` with `titleAngle: 0` sets the title above the plot at the top left, so leave room in `margins.top`.

### Example: A space-saving axis

The y labels sit inside the plot above each bar, the gridlines run between the bands, and the title sits at the top left.

Try: **Drag** a bar to change n.

```javascript
// The y axis drops its spine and ticks and moves its
// labels inside the plot, above each bar. The gridlines
// run between the bands, and a flat title sits at the
// top left.
const chart = Elicit({
  width: 420,
  height: 230,
  margins: {
    top: 22,
    right: 12,
    bottom: 34,
    left: 6,
  },
  data: [
    { team: "Design", n: 12 },
    { team: "Engineering", n: 31 },
    { team: "Research", n: 8 },
  ],
  schema: {
    team: {
      type: "categorical",
      domain: ["Research", "Engineering", "Design"],
    },
    n: {
      type: "quantitative",
      domain: [0, 40],
    },
  },
  axes: {
    x: { title: "Headcount" },
    y: {
      line: false,
      tickSize: 0,
      tickPadding: -5,
      labelAlign: "start",
      labelOffset: -18,
      title: "Team",
      titleAngle: 0,
      titleAnchor: "end",
      grid: { bandPosition: 0 },
    },
  },
  marks: [
    rectX({
      cornerRadius: 2,
      channels: {
        y: {
          field: "team",
          scale: { padding: 0 },
        },
        x: {
          field: "n",
          edit: move(),
        },
        height: { value: 22 },
      },
    }),
  ],
});
mount(chart.dom());
```

## Composing axes, grids and rules in marks

Turn the implicit axes off with `axes: false`, and compose axes, grids and rules in `marks`. Axes and grids draw in the background layer, beneath every data mark, in the order you list them. A rule is a data mark, so a rule draws in list order among the other data marks.

### Example: A scatter with a grid, two axes and a rule composed in marks

The marks list composes a grid under the dots, a dashed ruleY at y = 50, and two axes with titles.

```javascript
const chart = Elicit({
  width: 380,
  height: 280,
  margins: {
    top: 16,
    right: 16,
    bottom: 42,
    left: 50,
  },
  axes: false, // The marks list composes the axes.
  data: [
    { x: 15, y: 30 },
    { x: 40, y: 62 },
    { x: 65, y: 44 },
    { x: 88, y: 74 },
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
    gridY({ ticks: 5 }),
    // `datum` takes data units and converts them
    // through the y scale, so the rule draws at y = 50.
    // `{ value: 50 }` would draw at 50 px.
    ruleY({
      channels: { y: { datum: 50 } },
      stroke: "#EE7B5E",
      strokeDash: "4 3",
    }),
    point({
      fill: "#50AEB7",
      size: 8,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
    }),
    axisX({
      title: "x",
      ticks: 5,
    }),
    axisY({
      title: "y",
      ticks: 5,
    }),
  ],
});
mount(chart.dom());
```
