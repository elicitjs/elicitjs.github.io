# Ellipse

> Source: https://elicitjs.github.io/marks/ellipse/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`ellipse` draws a dot with two radii, `rx` and `ry`. Each radius is a channel with its own field and its own edit, so one ellipse elicits two numbers. `size` sets each radius that has no channel of its own.

## API reference

### `ellipse(options)`

Import `plot` from `elicitjs`. `ellipse` draws a dot with **two independent radii**. `point` has one `size` channel because a circle has one radius. `ellipse` splits the radius into `rx` and `ry`, so each radius can carry its own field and its own edit, and one shape elicits two numbers.

JSON keyword: `plot.ellipse`

```ts
ellipse({ channels, edits, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `Channels` | `{}` | `x`, `y`, `rx`, `ry`, `angle` and the standard style channels. |
| `image` | `string \| (d) => string \| ChannelSpec` |   | The shape's background image: a URL painted inside each shape in place of the fill. Takes `fit`, `position` and `repeat` as channel params, as in CSS. See [Image](https://elicitjs.github.io/marks/image.md#settings). |
| `size` | `number \| ChannelSpec` | `5` | Sets each radius that has no channel of its own. `ellipse({ size: 6 })` draws a circle of radius 6. |
| `fill, stroke, …` | `style` | `theme ink` | The style options that every mark takes. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x, y` | `linear \| band \| point` | Place the centre. Without an `x` or `y` channel, the centre sits at the middle of the plot on that axis. |
| `rx` | `size` | Sets the horizontal radius in px. The range defaults to `[3, 18]`. Edit the radius with `slide({ axis: 'x' })`. |
| `ry` | `size` | Sets the vertical radius in px. The range defaults to `[3, 18]`. Edit the radius with `slide({ axis: 'y' })`. `rx` and `ry` both fall back to `size`. |
| `angle` | `linear` | Tilts the ellipse about its centre, in math degrees. Elicit.js hit-tests a tilted ellipse in its own rotated frame, so the pointer grabs the ellipse where it is drawn. |

Returns / emits: A **mark** that draws one `ellipse` node per row.

## Eliciting an uncertainty on each axis

Use an ellipse for an estimate with a separate uncertainty on each axis. The centre places the estimate, and each radius encodes the uncertainty along its axis.

Both radius edits sit on the same mark, so one diagonal drag reshapes the ellipse. `slide({ axis: 'x' })` reads the horizontal component of the drag, and `slide({ axis: 'y' })` reads the vertical component, so one drag fires both edits without a conflict.

### Example: An ellipse for each region, with a spread on each axis

rx encodes costSd and ry encodes benefitSd. Each radius carries its own slide edit.

Try: **Drag** an ellipse right to widen it and raise its cost spread, or down to make it taller and raise its benefit spread.

```javascript
const chart = Elicit({
  width: 480,
  height: 320,
  margins: {
    top: 20,
    right: 24,
    bottom: 40,
    left: 44,
  },
  axes: {
    x: {},
    y: {},
  },
  data: [
    {
      region: "North",
      cost: 30,
      benefit: 62,
      costSd: 8,
      benefitSd: 16,
    },
    {
      region: "South",
      cost: 66,
      benefit: 34,
      costSd: 17,
      benefitSd: 6,
    },
  ],
  schema: {
    cost: {
      type: "quantitative",
      domain: [0, 100],
    },
    benefit: {
      type: "quantitative",
      domain: [0, 100],
    },
    costSd: {
      type: "quantitative",
      domain: [2, 30],
    },
    benefitSd: {
      type: "quantitative",
      domain: [2, 30],
    },
    region: {
      type: "categorical",
      domain: ["North", "South"],
    },
  },
  marks: [
    // The centre places each region's estimate. `rx`
    // and `ry` encode separate uncertainties on cost
    // and on benefit, and one diagonal drag sets both.
    ellipse({
      channels: {
        x: { field: "cost" },
        y: { field: "benefit" },
        rx: {
          field: "costSd",
          scale: { range: [6, 64] },
          edit: slide({
            axis: "x",
            increase: "right",
          }),
        },
        ry: {
          field: "benefitSd",
          scale: { range: [6, 64] },
          edit: slide({
            axis: "y",
            increase: "down",
          }),
        },
        fill: { field: "region" },
        fillOpacity: { value: 0.35 },
        stroke: { field: "region" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Moving and resizing one ellipse

Two edits on one mark conflict when both read the same component of a drag: a `move()` on the centre and a `slide` on a radius would both fire. Gate one of the two edits with `when`, for example `when.shift`, as on [Shape](https://elicitjs.github.io/marks/shape.md#path). Or give each edit its own mark in a [composite](https://elicitjs.github.io/marks/composite.md): an `ellipse` that resizes, and a `point` at its centre that moves. `move()` and `slide()` both default to `pick: "direct"`, so each drag goes to the topmost mark under the pointer.

### Example: An ellipse that moves by its centre dot and resizes by its body

The ellipse carries the radius edit, and a small dot at its centre carries the move. Both marks draw and write the same row.

Try: **Drag** the dot to move the ellipse. **Drag** the ellipse sideways to resize it.

```javascript
const chart = Elicit({
  width: 420,
  height: 320,
  margins: {
    top: 20,
    right: 24,
    bottom: 40,
    left: 44,
  },
  axes: {
    x: {},
    y: {},
  },
  data: [{ cost: 40, benefit: 55, sd: 14 }],
  schema: {
    cost: {
      type: "quantitative",
      domain: [0, 100],
    },
    benefit: {
      type: "quantitative",
      domain: [0, 100],
    },
    sd: {
      type: "quantitative",
      domain: [2, 30],
    },
  },
  marks: [
    // A `move()` and a `slide` on one mark would both
    // fire on one drag. The composite gives each edit
    // its own mark, and a drag goes to the topmost mark
    // under the pointer.
    composite({
      id: "blob",
      parts: [
        ellipse({
          channels: {
            x: { field: "cost" },
            y: { field: "benefit" },
            rx: {
              field: "sd",
              scale: { range: [6, 64] },
              edit: slide({
                axis: "x",
                increase: "right",
              }),
            },
            ry: {
              field: "sd",
              scale: { range: [6, 64] },
            },
            fill: { value: "#50AEB7" },
            fillOpacity: { value: 0.28 },
            stroke: { value: "#37919B" },
          },
        }),
        point({
          channels: {
            x: {
              field: "cost",
              edit: move({ channels: ["x", "y"] }),
            },
            y: { field: "benefit" },
            size: { value: 5 },
            fill: { value: "#20555A" },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Inside a glyph

A [face](https://elicitjs.github.io/marks/face.md) draws its eyes with `ellipse`. The eye's `rx` sets how wide the eye opens, and its `ry` sets the squint. Both radii are set as fractions of the glyph's frame, so the eyes scale with the head. See [composite](https://elicitjs.github.io/marks/composite.md#box) for how a mark places itself in a glyph's local coordinates.
