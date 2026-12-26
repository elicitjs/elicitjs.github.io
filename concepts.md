# Core concepts

> Source: https://elicitjs.github.io/concepts/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

An Elicit.js chart draws one dataset. The `schema` declares each field's data type and domain, and each mark encodes fields on channels. An `edit` on a channel converts a gesture into a new value through the channel's scale and writes the value to the row.

## Several marks drawing one dataset

A chart draws one dataset. Each mark draws rows of the dataset and encodes some of their fields on visual channels. A channel with an `edit` writes its field back to the row. When two marks draw the same rows, an edit on one mark commits to the dataset, and both marks redraw from the committed rows. Several charts can share one dataset the same way: see [Datasets & linked charts](https://elicitjs.github.io/dataset.md).

### Example: A bar mark and a point mark drawing the same rows

A bar mark and a point mark draw the same rows of cat and n. The point mark's y channel carries move(), which writes n.

Try: **Drag** a point. The bar and the point both redraw from the new value of n.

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
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  marks: [
    // Both marks draw the same rows.
    bar({
      fill: "#EDF7F8",
      channels: {
        x: { field: "cat" },
        y: { field: "n" },
      },
    }),
    point({
      fill: "#50AEB7",
      size: 7,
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

A mark draws every row of its table unless you set `where: (d, i, rows) => boolean`. The mark draws, sizes and answers gestures for only the rows for which `where` returns `true`. Each node keeps its row's `index` in the dataset. Every mark accepts `where`, and a composite passes its `where` to each part that sets none. `line` and `area` join their rows into one path, so `where` on them warns and the mark draws every row. Split a line's rows into separate paths with the `series` channel instead. On a stacked mark, rows that `where` leaves out still take their place in the stack.

### Example: Two point marks that split the rows by kind

The first point mark selects the rows whose kind is known and draws them grey. The second selects the rows whose kind is guess and carries move() on y.

Try: **Drag** a teal point to change n for 2024 or 2025. The grey points have no edit.

```javascript
const known = (d) => d.kind === "known";
const guess = (d) => d.kind === "guess";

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
    { year: 2020, n: 22, kind: "known" },
    { year: 2021, n: 30, kind: "known" },
    { year: 2022, n: 27, kind: "known" },
    { year: 2023, n: 36, kind: "known" },
    { year: 2024, n: 40, kind: "guess" },
    { year: 2025, n: 44, kind: "guess" },
  ],
  schema: {
    year: {
      type: "ordinal",
      domain: [2020, 2021, 2022, 2023, 2024, 2025],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
    kind: {
      type: "categorical",
      domain: ["known", "guess"],
    },
  },
  marks: [
    // The measured years draw grey and take no edit.
    point({
      where: known,
      fill: "#94A3B8",
      size: 6,
      channels: {
        x: { field: "year" },
        y: { field: "n" },
      },
    }),
    // Drag a point for a future year to set its value.
    point({
      where: guess,
      fill: "#50AEB7",
      size: 7,
      channels: {
        x: { field: "year" },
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

## Data types and domains

The `schema` declares each field's **data type** (`quantitative`, `temporal`, `categorical`, `ordinal` or `boolean`) and its **domain**, the input values the field's scales accept. Elicit.js builds scales from the schema, so a chart with no rows still draws its axes, and a `create` edit can mint rows into the chart. When a channel has no `scale` option, Elicit.js infers the scale type from the data type and the mark. See [Data schema](https://elicitjs.github.io/schema.md) and [Scales & channels](https://elicitjs.github.io/scales.md).

### Example: Scale types inferred from the schema

The schema declares cat categorical and n quantitative, and no channel sets scale. The bar draws cat on a band scale and n on a linear scale.

Try: **Drag** a bar. The linear scale converts the pixel into a new value of n.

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
  // The schema declares each field's data type and
  // domain.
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

## Channels

A mark's `channels` option assigns a field or a constant to each channel, such as `x`, `y`, `fill`, `stroke` or `size`. Inside `channels`, a string names a field: `channels: { fill: "kind" }` colours each row by its kind. A style option on the mark itself, such as `fill: "teal"`, draws the same value for every row.

- `"n"` or `{ field: "n" }` encodes the field n through the channel's scale.
- `{ value: 25 }` draws the same visual value for every row, without the scale. On `y`, the value is pixel 25.
- `{ datum: 25 }` converts the data value 25 through the scale. On `y`, the mark draws at the position of 25 on the axis.
- `{ field: "n", scale: null }` draws the value of n as-is, as a pixel or a colour.
- `{ fn }` computes a visual value from each row. See [Derived channels](#derived).

### Example: Colour by a categorical field

channels: { fill: "kind" } encodes kind through an ordinal scale, which assigns each category its own hue.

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

### Example: Style options on the mark

fill, opacity and size on the point mark draw the same value for every row, without a scale.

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

### Example: Rules placed by value and by datum

The solid teal rule sets y: { datum: 40 } and draws at n = 40 through the y scale. The dashed gold rule sets y: { value: 28 } and draws 28 pixels below the top of the plot.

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
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  marks: [
    bar({
      fill: "#EDF7F8",
      channels: {
        x: { field: "cat" },
        y: { field: "n" },
      },
    }),
    // `datum` takes data units and converts them
    // through the y scale, so the rule draws at n = 40.
    ruleY({
      stroke: "#50AEB7",
      strokeWidth: 2,
      channels: { y: { datum: 40 } },
    }),
    // `value` takes pixels and uses no scale, so the
    // rule draws 28 px below the top of the plot.
    ruleY({
      stroke: "#F2B94B",
      strokeWidth: 2,
      strokeDash: "4 3",
      channels: { y: { value: 28 } },
    }),
  ],
});
mount(chart.dom());
```

## Derived channels

A **derived channel** computes a visual value from each row with a function: `fill: { fn: d => d.x > 50 ? "red" : "blue" }`. On a mark, the style option `fill: d => …` expands to `{ fn }`. Elicit.js uses the function's return value as-is, without a scale. On `y`, the return value is a pixel.

A derived channel takes no `edit`. Elicit.js warns about an `edit` on a `{ fn }` channel and drops the edit. Put the edit on the channel of the field the function reads, here `x`. Each mark re-derives its derived channels from the committed rows on every render, so the colour changes as the drag moves x. On a `line` or `area` mark, a `fill` or `stroke` function runs once per **series**, on the series' first row.

### Example: A fill derived from x

fill: { fn } colours a point coral when x is above 50 and teal otherwise. The move() edit sits on the x channel.

Try: **Drag** a point across the dashed line at x = 50. The point changes colour.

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
  data: [
    { x: 25, y: 50 },
    { x: 75, y: 50 },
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
    // A dashed rule marks x = 50, in data units.
    ruleX({
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      strokeDash: "4 3",
      channels: { x: { datum: 50 } },
    }),
    point({
      size: 10,
      channels: {
        x: {
          field: "x",
          edit: move(),
        },
        y: { field: "y" },
        // The function returns a colour for each row,
        // and the mark draws the colour as-is. The edit
        // sits on `x`, so the colour changes as you
        // drag.
        fill: {
          fn: (d) => (d.x > 50 ? "#EE7B5E" : "#50AEB7"),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Marks, elements and guides

Three kinds of feature draw on a chart: marks, elements and guides.

| Kind | Namespace | Spec key | Draws a node for each | Writes | | --- | --- | --- | --- | --- | | **mark** | `plot.*` | `marks` | a row | rows | | **element** | `elements.*` | `elements` | a tick or swatch | the schema's domain | | **guide** | `guides.*` | `guides` | a value computed from the chart | nothing |

A mark draws rows. An element, such as `axisX`, `gridY` or `legendColor`, draws a scale. An element takes a singular `channel` in place of a `channels` map, and an edit on an element changes the field's domain. A guide draws chart state: a target line, a range to stay inside, or the part of a budget still unallocated.

A guide writes nothing. A guide has no `table`, no `channels` and no `edit`. Most guide options take a literal or a function of the chart context, and Elicit.js calls the function on each render. `guides.rule({ y: ({ data }) => d3.mean(data, d => d.y) })` draws the mean of y and moves with the rows. A [derived channel](#derived) computes one value per row on a mark that can carry edits. A guide's functions compute one value for the whole chart.

`guides.remaining({ field: "y" })` reads its total from the chart's `maintainSum` constraint when you pass no `total`. The guide then shows the same total the constraint enforces.

## Edits

An **edit** converts a gesture into a new value through the channel's scale and writes the value to the row. An encoding converts a data value into a visual value, and an edit converts in the other direction through the same scale. Put an edit on a channel, `y: { field: "n", edit: move() }`, to write one field. Put edits in the mark's `edits: [...]` for a gesture that writes several fields at once. [Editing](https://elicitjs.github.io/editing.md) lists every edit.

### Example: A drag that writes both x and y

edits: [move(["x", "y"])] on the point mark writes both fields from one drag.

Try: **Drag** a point in any direction. The drag writes x and y together.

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
      // Each drag writes both `x` and `y`.
      edits: [move(["x", "y"])],
    }),
  ],
});
mount(chart.dom());
```

## Constraints

A **constraint** checks each proposed change to the dataset. The constraint rejects the change or returns corrected rows. You declare constraints once, in `constraints: [...]` on the spec, so each constraint applies to every edit from every mark. [Constraints](https://elicitjs.github.io/constraints.md) lists every constraint.

### Example: A drag bounded by clamp

clamp keeps n between 10 and 50. move({ guide: true }) draws the bounds during the drag.

Try: **Drag** a bar. The bar stops at 10 and at 50.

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
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  // Constraints check every edit, from any mark.
  constraints: [
    clamp({
      field: "n",
      min: 10,
      max: 50,
    }),
  ],
  marks: [
    bar({
      fill: "#50AEB7",
      channels: {
        x: { field: "cat" },
        y: {
          field: "n",
          edit: move({ guide: true }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Where next

- **[Marks](https://elicitjs.github.io/marks/bar.md)**: every mark factory, from bars and points to glyphs and maps.
- **[Editing](https://elicitjs.github.io/editing.md)**: drag, create and remove, pick modes, stages and history. [`control()`](https://elicitjs.github.io/editing/external-controls.md) runs named edits from outside the chart.
- **[Scales & channels](https://elicitjs.github.io/scales.md)**: inferred scale types, the `scale` option and colour scales.
- **[Widgets](https://elicitjs.github.io/widgets.md)**: survey instruments built from the same marks and edits.
- **[Authoring SDK](https://elicitjs.github.io/authoring.md)**: custom marks, edits and drivers.
