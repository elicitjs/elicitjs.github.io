# Guides

> Source: https://elicitjs.github.io/guides/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **guide** draws a statement about the chart: what a gesture is allowed to do, or what is left to do. A guide reads the chart's state, such as the rows, the scales and the pointer, and writes no data, so a guide takes no channels, no table and no `edit`. Declare guides in `guides: [...]`, or set `guide:` on an edit to have the edit draw its own rules. Elicit.js rebuilds every guide on each render, and every gesture passes through a guide to the marks beneath it. For hovered, selected and grabbed feedback, see [Effects](https://elicitjs.github.io/effects.md).

## API reference

### `guides.custom(build)`

`guides.custom` calls `build` with the guide context on each render and draws the nodes that `build` returns. Each namespace names its author-built form `custom`: `edit.custom`, `constraints.custom` and `guides.custom`.

JSON keyword: `guides.custom`

```ts
guides.custom((ctx) => FeatureNode[], { tracksPointer }) → Guide
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `object` |   | The guide context: `{ data, scales, constraints, features, featureNodes, ui, effects, theme, width, height, margins, stage }`. |
| `return` | `FeatureNode[]` |   | The nodes to draw. Elicit.js draws every node with `pointerEvents: 'none'`, so gestures pass through a custom guide. |
| `tracksPointer` | `boolean` | `false` | With `true`, Elicit.js draws the guide again each time the pointer moves over the chart, so `build` can read `ctx.ui.pointer` and `ctx.ui.hit`. |
| `node.background` | `boolean` | `false` | With `true`, Elicit.js draws the node behind the gridlines and marks, as for a track or a cell grid. |

### `Instrument affordances`

Guides that draw the chrome of a survey instrument. Pass these guides in `guides: [...]` like any other guide. The built-in [widgets](https://elicitjs.github.io/widgets.md) draw with these guides, so an instrument that you build by hand takes the same look.

JSON keyword: `guides.prompt`, `guides.options`, `guides.cellGrid`, `guides.sliderTrack`, `guides.quadrants`

```ts
guides.prompt(text, { y }) → Guide            // the question, in the top margin
guides.options({ labelOffset, size, control }) → Guide   // a choice's options
guides.cellGrid({ padding }) → Guide          // a matrix's cells + headers
guides.sliderTrack({ format }) → Guide        // a track with end labels
guides.quadrants({ xTitle, yTitle }) → Guide            // centred axes + four end labels
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `prompt.y` | `number` | `-18` | The prompt’s position in px, relative to the top of the plot. `y` defaults to `-18`. A lower value lifts the prompt clear of column headers or an axis title. |
| `options.size / labelOffset` | `number` | `design / 30` | `size` sets the ring’s radius in px. `labelOffset` sets the distance from the ring’s centre down to the label, in px. |
| `options.control` | `"radio" \| "check"` | `"radio"` | The control that a box design draws in each option: `"radio"` for one answer, `"check"` for several. |
| `cellGrid.padding` | `number` | `3` | Each cell's inset from its band, in px. |
| `sliderTrack.format` | `fn` | `String` | Formats the two end labels. |
| `quadrants.xTitle / yTitle` | `string` |   | The variable name that labels the high and low ends of each axis. |

## Choosing where to declare a guide

A guide is declared in one of two places: on an edit, or in the spec's `guides` list.

**`guide:` on an edit** draws the edit's own rules. The edit already knows its channel, its scale and the constraints that apply to it, so you repeat none of them. Use `guide:` to show what a gesture is allowed to do. See [Edit guides](https://elicitjs.github.io/guides/edit.md).

**`guides: [...]` on the spec** draws a statement that you choose, computed from the guide context:

- `guides.rule`, `guides.region`, `guides.image`, `guides.remaining` and `guides.proximity` draw reference lines, shaded bands, a picture behind the marks, the remainder of a budget and the reach of a proximity pick. See [Rules, regions & counts](https://elicitjs.github.io/guides/rules.md).
- `guides.tip` and `guides.crosshair` follow the pointer and show the values under it. See [Tooltips & crosshair](https://elicitjs.github.io/guides/tooltips.md).
- `guides.annotate` writes a note that says what to do or what a piece means. See [Annotations](https://elicitjs.github.io/guides/annotate.md).
- `guides.prompt`, `guides.options`, `guides.cellGrid`, `guides.sliderTrack` and `guides.quadrants` draw the chrome of the survey widgets. See [Widget guides](#widget-guides).
- `guides.custom` draws nodes that you build. With `{ tracksPointer: true }`, Elicit.js draws a custom guide again each time the pointer moves, so the guide can read `ui.pointer` and `ui.hit`.

Use an edit's `guide:` when the edit already knows what you want to draw. A `guides.rule` at a `clamp` limit repeats the limit in a second place, and a later change to the `clamp` leaves the rule at the old value.

## Guides derived from the data

A guide option takes a literal or a function of the guide context, `{ data, scales, features, ui, width, height, stage }`, so a guide can read the rows that it describes. Elicit.js calls a function option again on every frame.

A few options are read once, when the guide is made: `mark` on a tip or a proximity ring, a crosshair's `x` and `y`, and an annotation's `side`, `line`, `show`, `yield`, `width` and `fontSize`. A `format`, a tip's `text` and a remaining's `label` take a function of the value or the row, not of the context.

In this example, one rule draws a fixed target at 50, and a second rule draws the mean of `y`. Elicit.js rebuilds the guides on each render, so the mean line moves after every commit. The band spans the lowest to the highest `y` in the same way.

### Example: A rule drawn at the mean of the bars

The mean rule's y is a function of the guide context, ({ data }) => d3.mean(data, (d) => d.y). The target rule's y is the literal 50.

Try: **Drag** a bar. The target line stays at 50, and the mean line and the band move to the new values.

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
    // A literal `y` draws a fixed reference line.
    guides.rule({
      y: 50,
      label: "target 50",
    }),
    // `y` is a function of the guide context. Elicit.js
    // calls the function on every render, so the band
    // spans the current rows.
    guides.region({
      y: ({ data }) => [
        d3.min(data, (d) => d.y),
        d3.max(data, (d) => d.y),
      ],
      fill: "#50AEB7",
      opacity: 0.1,
    }),
    guides.rule({
      y: ({ data }) => d3.mean(data, (d) => d.y),
      label: "mean",
      stroke: "light-dark(#A33C25, #EE7B5E)",
    }),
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
  data: [
    { x: "A", y: 30 },
    { x: "B", y: 55 },
    { x: "C", y: 45 },
    { x: "D", y: 70 },
  ],
  constraints: [
    clamp({
      field: "y",
      min: 0,
      max: 100,
    }),
  ],
  marks: [
    bar({
      fill: "#50AEB7",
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

## Widget guides

The [widgets](https://elicitjs.github.io/widgets.md) draw their chrome with the guides below, and you can put the same guides in your own spec:

- `guides.prompt(text, { y })` draws the question in the top margin. `y` sets the prompt's position in px, relative to the top of the plot, and defaults to `-18`.
- `guides.options({ labelOffset, size, control })` draws one option for each category of a choice, in the theme's [design](https://elicitjs.github.io/widgets.md#designs). The default design, `ring`, draws a ring and a label for each option, and joins the rings with a track when the options run in a row. `size` sets a ring's radius in px.
- `guides.cellGrid({ padding })` draws a matrix's cells and headers. `padding` insets each cell, in px, and defaults to `3`.
- `guides.sliderTrack({ format })` draws a slider's track and labels the two ends of the domain. `format` formats the two labels.
- `guides.quadrants({ xTitle, yTitle })` draws axes through the centre of the plot and a label at each of the four ends.

The five widget guides read their colours from `theme.widget`.
