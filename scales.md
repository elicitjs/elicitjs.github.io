# Scales & channels

> Source: https://elicitjs.github.io/scales/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **scale** converts a value from a field's domain into a visual value: a pixel position, a colour or a radius. Elicit.js picks the scale type from the field's data type, declared on the [schema](https://elicitjs.github.io/schema.md), and from the mark that draws the field. Set `scale` on a channel to pick the scale yourself. A positional scale also converts a pixel back into a data value, which lets an `edit` on the channel turn a drag into a new value in the row.

## API reference

### `Channel spec`

One entry in a mark’s `channels`: a field, a constant or a function, with an optional `edit`. A field’s domain is declared on the schema.

JSON keyword: `channel`

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `string` |   | The data field to draw through the channel’s scale. |
| `value` | `any` |   | A constant in visual space, drawn without the scale. `fill: "red"` is shorthand for `fill: { value: "red" }`. |
| `datum` | `any` |   | A constant in data space, drawn through the scale. `y: { datum: 25 }` draws at the data value 25. |
| `fn` | `(d, i, data) => any` |   | A function of `(d, i, data)` that returns a visual value for each row, drawn without the scale. `fill: d => …` is shorthand. A function channel takes no `edit`: put the edit on the channel of the field the function reads. The function reruns on every render, so its value follows each edit. |
| `type` | `MeasureType` | `from schema` | The field’s data type, for a field the schema leaves out. Declare data types on the schema. |
| `scale` | `string \| ScaleSpec \| d3 scale \| null` | `derived` | A scale type, a scale spec or a d3 scale. `null` draws the field value as-is, as a pixel or a colour. See **Scale forms**. |
| `frame` | `number \| [lo, hi] \| boolean` |   | Places this channel inside the enclosing [composite](https://elicitjs.github.io/marks/composite.md)’s box and switches the composite to box mode. Shorthand for a `frame` scale. |
| `legend` | `boolean \| object \| null` |   | Draws a key for this encoding, on a colour, size or other non-positional channel. The axis is the key for x and y. See [Legend](https://elicitjs.github.io/marks/legend.md). |
| `edit` | `Edit` |   | An edit that writes this channel back through the same scale. |

Returns / emits: Each axis has one scale across all marks. `x`, `x1` and `x2` share the x scale, and the x domain spans the schema domains of every field on x. An error bar’s `mean`, `lo` and `hi` share one y axis. A mark’s `build` reads the scales as `scales.x`, `scales.y`, ….

### `Scale forms`

The scale option takes four kinds of value, and each kind replaces the derived scale. Elicit.js uses a d3 scale as you built it. On a positional channel, the d3 scale takes the plot’s pixel range. A colour or size d3 scale keeps its own range.

```ts
scale: "log"                                  // by name
scale: { type: "sqrt", range: [4, 20] }       // by spec
scale: d3.scaleBand().padding(0.3)            // a live d3 scale
scale: null                                   // unscaled passthrough
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `ScaleSpec.type` | `ScaleType` | `derived` | `linear`, `log`, `symlog`, `pow`, `sqrt`, `time`, `band`, `point`, `ordinal`, `sequential`, `diverging`. |
| `ScaleSpec.constant` | `number` | `1` | For `symlog`: the width of the region around zero where values stay evenly spaced. `symlog` compresses large values like `log` and accepts zero and negative values. Edits invert `symlog` like any continuous scale. |
| `ScaleSpec.pivot` | `number` | `0, or the domain midpoint` | For `diverging`: the data value that takes the middle colour. Each side of the pivot has its own scale, so the pivot keeps the middle colour on a lopsided domain such as `[-2, 10]`. Defaults to 0 when the domain contains 0, else to the domain midpoint. `diverging` and `sequential` are colour scales and take no `edit`. |
| `ScaleSpec.range` | `any[]` | `from geometry` | The output values: pixels, radii or colours. A positional range defaults to the plot’s extent. |
| `ScaleSpec.scheme` | `string` |   | A named colour scheme, such as `"RdBu"` or `"Tableau10"`. A `range` overrides the scheme. |
| `ScaleSpec.reverse` | `boolean` | `false` | Reverses the range: a scheme from dark to light, or an axis that counts down. |
| `ScaleSpec.padding` | `number` | `0.1 / 0.5` | The padding of a band scale (0.1) or a point scale (0.5). |
| `ScaleSpec.nice / clamp` | `boolean` | `false` | For continuous scales. nice extends the domain to round values. clamp keeps the output inside the range. |
| `ScaleSpec.base / exponent` | `number` | `10 / 1` | The base of a `log` scale and the exponent of a `pow` scale. |
| `spec.scales` | `Record<channel, ScaleSpec>` |   | Scale specs for the whole chart, keyed by channel. An entry overrides the channel’s own `scale`. |

Returns / emits: Elicit.js tags each scale with two flags, read from the scale object itself: `kind` (`band`, `point`, `continuous` or `discrete`) and `invertible`. Marks and edits read the flags, so edits invert a d3 scale the same way as a built-in scale. On a map, `lon` and `lat` are `paired`: the projection places them together. `chart.scale('lon')` encodes a longitude with its latitude and inverts a whole point.

## Derived scales

When a channel has no `scale` option, the field's data type and the channel set the scale type:

| Data type | Position or size | Colour (`fill`, `stroke`) | | --- | --- | --- | | `quantitative` | `linear` | `sequential` | | `temporal` | `time` | `sequential` | | `categorical`, `ordinal`, `boolean` | `band` or `point` | `ordinal` |

For a categorical position, the mark picks `band` or `point`. A `band` scale divides the axis into one slot of equal width per category, and `bar`, `rect` and `arc` draw into those slots. A `point` scale places each category at a single position, and `point`, `line`, `text` and most other marks draw there.

In this example, the schema declares `cat` categorical and `n` quantitative. The bar draws `cat` on a `band` scale and `n` on a `linear` scale. Change `bar` to `point`, and x becomes a `point` scale.

### Example: Band and linear scales inferred from the data types

cat is categorical, so x is a band scale. n is quantitative, so y is a linear scale.

Try: **Drag** a bar. The linear scale turns the pixel into a new value of n.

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
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  data: [
    { cat: "A", n: 34 },
    { cat: "B", n: 58 },
    { cat: "C", n: 22 },
    { cat: "D", n: 47 },
  ],
  marks: [
    bar({
      fill: "#50AEB7",
      channels: {
        // `cat` is categorical and the mark is a bar,
        // so x takes a band scale.
        x: { field: "cat" },
        // `n` is quantitative, so y takes a linear
        // scale.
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

## Categorical position

A `point` scale places each category of a field at one tick on the axis, in domain order. With categorical fields on both `x` and `y`, the dots fall on a grid of cells. In this example, the schema declares `y` as `ordinal` because Low, Mid and High run in order.

### Example: Dots placed on two categorical axes

x and y both encode categories on point scales, so each dot sits on a cell of the (x, y) grid.

```javascript
const chart = Elicit({
  width: 360,
  height: 300,
  schema: {
    x: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    y: {
      type: "ordinal",
      domain: ["Low", "Mid", "High"],
    },
    group: {
      type: "categorical",
      domain: ["alpha", "beta", "gamma"],
    },
  },
  data: [
    { x: "A", y: "Low", group: "alpha" },
    { x: "B", y: "Mid", group: "beta" },
    { x: "C", y: "High", group: "gamma" },
  ],
  marks: [
    point({
      size: 12,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        fill: { field: "group" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Colour and size

On `fill` or `stroke`, a quantitative field takes a `sequential` scale, which interpolates a colour ramp across the field's domain. On `size`, a quantitative field takes a `linear` scale whose range is a radius in pixels. Set the smallest and largest radius with `scale: { range: [min, max] }`.

### Example: A field encoded by both colour and radius

The quantitative field weight sets both the fill colour and the radius of each dot.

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
  data: [
    { h: 150, weight: 48 },
    { h: 160, weight: 57 },
    { h: 170, weight: 66 },
    { h: 180, weight: 78 },
    { h: 190, weight: 92 },
    { h: 165, weight: 61 },
  ],
  marks: [
    point({
      channels: {
        x: { field: "h" },
        y: { field: "weight" },
        // `fill` takes a sequential scale: a colour
        // ramp across the domain of `weight`.
        fill: { field: "weight" },
        // The size scale's range sets the radius in px.
        size: {
          field: "weight",
          scale: { range: [4, 16] },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Categorical colour

On `fill` or `stroke`, a categorical field takes an `ordinal` scale, which assigns each category its own hue from a palette, in domain order.

### Example: A distinct hue for each category

kind has two categories, so the bars take two hues.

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
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
    kind: {
      type: "categorical",
      domain: ["low", "high"],
    },
  },
  data: [
    { cat: "A", n: 34, kind: "low" },
    { cat: "B", n: 58, kind: "high" },
    { cat: "C", n: 22, kind: "low" },
    { cat: "D", n: 47, kind: "high" },
  ],
  marks: [
    bar({
      channels: {
        x: { field: "cat" },
        y: { field: "n" },
        fill: { field: "kind" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Ordinal colour

The colours of a discrete field follow its data type. An `ordinal` field takes swatches sampled from one ramp, light to dark in domain order. A `categorical` field takes distinct hues. Declare a Likert field `ordinal`, and its colours run from least to most agreement.

```js
agree: { type: "ordinal",     domain: ["disagree", "neutral", "agree", "strongly agree"] }
team:  { type: "categorical", domain: ["north", "south", "east"] }
```

### Example: Ordinal and categorical colour

The ordinal field agree takes a ramp. The categorical field team takes distinct hues.

```javascript
const rows = [
  { q: "Q1", agree: "disagree", team: "north" },
  { q: "Q2", agree: "neutral", team: "south" },
  { q: "Q3", agree: "agree", team: "north" },
  { q: "Q4", agree: "strongly agree", team: "east" },
];
const chart = Elicit({
  width: 420,
  height: 210,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  schema: {
    q: {
      type: "categorical",
      domain: ["Q1", "Q2", "Q3", "Q4"],
    },
    // `agree` is ordinal, so its colours run light to
    // dark in domain order.
    agree: {
      type: "ordinal",
      domain: [
        "disagree",
        "neutral",
        "agree",
        "strongly agree",
      ],
    },
    // `team` is categorical, so each team takes a
    // distinct hue.
    team: {
      type: "categorical",
      domain: ["north", "south", "east"],
    },
  },
  data: rows,
  legends: true,
  marks: [
    point({
      size: 13,
      channels: {
        x: { field: "q" },
        y: { value: 60 },
        fill: { field: "agree" },
      },
    }),
    point({
      size: 13,
      channels: {
        x: { field: "q" },
        y: { value: 110 },
        fill: { field: "team" },
      },
    }),
  ],
});
mount(chart.dom());
```

Declare a group identifier, such as a series key, `categorical`, even when its domain lists the groups in a fixed order.

## A colour scale for each encoding

Elicit.js builds one colour scale per **encoding**, the pairing of a channel with a field, such as `fill` with `kind`. Each encoding gets its own domain and legend.

When two marks colour by the same field, they share one scale, so one colour stands for one value on both marks. When two marks colour by different fields, each field gets its own scale. The second scale draws its default colours from a different scheme family, so the two legends use different colours.

Positional channels share one scale per axis across all marks. `x`, `x1` and `x2` draw through the x scale, and the x domain spans the schema domains of every field on x.

## Choosing a scale

`scale` takes four forms:

- a scale type: `scale: "log"`
- a scale spec: `scale: { type: "sqrt", range: [5, 16] }`
- a d3 scale: `scale: d3.scaleOrdinal([...])`
- `null`: the field value is drawn as-is, as a pixel or a colour

Elicit.js keeps a d3 scale's settings, with two changes. If the d3 scale's domain is unset, Elicit.js sets it to the schema's domain. On a positional channel, Elicit.js sets the d3 scale's range to the plot's pixel extent. Edits invert a positional d3 scale the same way as a built-in scale.

To set a scale for the whole chart, use `spec.scales`, keyed by channel. An entry in `spec.scales` overrides the channel's `scale`.

### Example: A log x scale, a sqrt size scale and a d3 fill scale

x is a log scale, size is a sqrt scale, and fill is a d3 ordinal scale.

Try: **Drag** a dot up or down to change w. The radius follows w.

```javascript
const chart = Elicit({
  width: 380,
  height: 250,
  margins: {
    top: 14,
    right: 14,
    bottom: 30,
    left: 40,
  },
  schema: {
    t: {
      type: "quantitative",
      domain: [1, 1000],
    },
    w: {
      type: "quantitative",
      domain: [0, 100],
    },
    g: {
      type: "categorical",
      domain: ["a", "b", "c"],
    },
  },
  data: [
    { t: 2, w: 20, g: "a" },
    { t: 20, w: 55, g: "b" },
    { t: 120, w: 40, g: "c" },
    { t: 700, w: 80, g: "a" },
  ],
  marks: [
    point({
      channels: {
        x: {
          field: "t",
          scale: "log",
        },
        y: {
          field: "w",
          edit: move(),
        },
        size: {
          field: "w",
          scale: {
            type: "sqrt",
            range: [5, 16],
          },
        },
        fill: {
          field: "g",
          scale: d3.scaleOrdinal([
            "#50AEB7",
            "#2B5D87",
            "#EE7B5E",
            "#F2B94B",
          ]),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Values that cross zero

Elicited values are often differences: a revision, an error, a surprise. Differences can be negative and can span orders of magnitude. Two scale types draw these values legibly:

- `symlog` spaces values near zero evenly and compresses large values logarithmically, on both sides of zero. `constant` sets the width of the even region around zero. Use `symlog` in place of `log`, which has no value at zero or below.
- `diverging` colours each value by its distance from `pivot`. The two sides of the pivot are scaled separately, so the pivot keeps the middle colour on a lopsided domain such as `[-100, 1000]`.

### Example: A symlog x scale and a diverging fill scale

delta runs from -100 to 1000. x is a symlog scale, and fill is a diverging scale around 0.

Try: **Drag** a dot across zero. The dot stays readable at ±3 and at ±400, and the colour changes side at 0.

```javascript
const chart = Elicit({
  width: 440,
  height: 220,
  margins: {
    top: 16,
    right: 24,
    bottom: 34,
    left: 88,
  },
  schema: {
    metric: {
      type: "categorical",
      domain: [
        "Signups",
        "Revenue",
        "Churn",
        "Support load",
      ],
    },
    delta: {
      type: "quantitative",
      domain: [-100, 1000],
    },
  },
  data: [
    { metric: "Signups", delta: 400 },
    { metric: "Revenue", delta: 25 },
    { metric: "Churn", delta: -60 },
    { metric: "Support load", delta: 3 },
  ],
  marks: [
    point({
      size: 9,
      channels: {
        y: { field: "metric" },
        // The deltas cross zero and span orders of
        // magnitude, so x takes a `symlog` scale.
        // `constant` sets the width of the even region
        // around zero.
        x: {
          field: "delta",
          scale: {
            type: "symlog",
            constant: 10,
          },
          edit: move(),
        },
        // A `diverging` scale colours each delta by its
        // distance from `pivot`. The scale treats each
        // side of `pivot` separately, so 0 keeps the
        // middle colour on a lopsided domain.
        fill: {
          field: "delta",
          scale: {
            type: "diverging",
            pivot: 0,
            range: ["#EE7B5E", "#EAF0F4", "#50AEB7"],
          },
        },
      },
    }),
    // A rule marks zero. `datum: 0` draws the rule at x
    // = 0 through the symlog scale.
    ruleX({
      channels: { x: { datum: 0 } },
      stroke: "#94A5B3",
      strokeDash: "3 3",
    }),
  ],
});
mount(chart.dom());
```
