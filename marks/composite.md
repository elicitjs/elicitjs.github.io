# Composite

> Source: https://elicitjs.github.io/marks/composite/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **composite** groups ordinary marks, its `parts`, into one glyph, and every part draws the same rows of the dataset. A part with an `edit` on one of its channels becomes a handle, and the other parts redraw from the edited row. When a part has a `frame:` channel, the composite places its parts inside a box drawn for each row.

## API reference

### `composite(options)`

Groups marks into a glyph that draws the rows of one dataset. Import `plot` from `elicitjs`. `composite()` returns an **array of marks**, which `Elicit` flattens into its `marks` list. A `frame:` channel on a part switches the composite to **box mode**: the composite’s `x` and `y` place a box for each row, `size` sets the box’s half-size, and the parts sit inside the box.

JSON keyword: `plot.composite`

```ts
composite({ parts, channels, edits, discreteScale, id }) → Mark[]
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `parts` | `Mark[]` | `[]` | The marks that make up the glyph, in paint order. A later part paints over an earlier one, so list the drawn parts first and the handles last. Each part is an ordinary mark with its own `channels` and style shorthands, such as an arm’s length, a stroke, or a tip’s `size`. A part with an `edit` becomes a handle. Elicit.js sets `pointerEvents: "none"` on a part without an edit, so a drag passes through the part to the handle beneath. |
| `channels` | `object` | `{}` | Channels that every part takes, such as `x`, `y`, `angle` or `fill`. When a part sets a channel of the same name, the part’s channel replaces the composite’s. An `edit` on a composite channel goes to the last part only. In box mode, the composite keeps `x`, `y` and `size` to place the box, and passes its other channels to the parts. |
| `fill, angle, …` | `shorthand` |   | Constant shorthands that Elicit.js turns into composite channels. Every part takes a shorthand unless the part sets its own. Parts keep their own shorthands too, so a composite can set `angle` while each part sets its own `stroke`. |
| `edits` | `Edit[]` |   | Mark-level edits. Elicit.js puts mark-level edits on the **last** part only, because an edit such as `create` on every part would fire once per part. In box mode, Elicit.js puts the edits on the **box**, whose channels hold the fields of the glyph’s `x`, `y` and `size`. |
| `discreteScale` | `'band' \| 'point'` | `'band'` | The scale type of a categorical axis, for every part that sets none. A glyph usually sits in a band slot. |
| `id` | `string` | `'composite'` | The prefix of the parts’ ids (`id/0`, `id/1`, …), so each part keeps one identity across renders. In box mode, the box’s id is `id/frame`. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `frame: -0.4  (on x / y)` | `local position` | Places the part in box units from `-1` to `1`, with `0` at the box’s centre and y increasing upward. `{ frame: -0.4 }` on `x` sits 40% of the way from the centre to the left edge. A part with a `frame:` channel and no `x` or `y` sits at the centre, so the parts need not repeat the composite’s position. Long form: `{ datum: -0.4, scale: "frame" }`. |
| `frame: 1  (on size / rx / ry / strokeWidth)` | `local magnitude` | Sets the magnitude as a fraction of the box’s half-size, from `0` to `1`, so the part scales with the glyph. |
| `frame: [lo, hi]  (with a field)` | `field → box` | Converts the field’s **schema domain** into the slice of the box from `lo` to `hi`. The channel sets the range and the schema declares the domain, as on every other channel. Long form: `scale: { type: "frame", range: […] }`. |
| `frame: [lo, hi]  (with a categorical field)` | `categories → stops` | A `categorical` or `ordinal` field spreads its categories evenly from `lo` to `hi`, the first category at `lo`. An edit on the channel snaps to the nearest category. |
| `{ fn, frame: true }` | `derived local` | `fn(d)` returns box units, the units of `{ frame: -0.4 }`. Use a function to place a part at the point that another part’s value sets, such as a forearm at the end of an upper arm. A function channel writes no field, so the channel takes no `edit`. |
| `frame on angle / curvature` | `private scale` | Keeps the channel’s own units: degrees for `angle`, half-chords for `curvature`. Elicit.js still builds a separate scale for each part, so two mirrored parts can take opposite ranges for one field. |

Returns / emits: An **array of marks**: the parts, each with an id and with the composite’s channels merged in. In box mode, the **box** comes first. The box carries the composite’s `x`, `y` and `size` and draws an invisible circle that covers the glyph, so a `move()` or `resize()` on those channels picks the glyph up from anywhere on the glyph. Each part draws as an ordinary mark over the one dataset.

## Lollipop

A lollipop composite has two parts: a `ruleX` stem and a `point` tip. The stem spans from the baseline to `value` and carries no edit, so the pointer passes through the stem. The tip carries `move()` on `y`, which writes `value`. When you drag a tip, the stem re-derives from the same row.

### Example: A lollipop with a draggable tip

The ruleX stem spans from the baseline to value. The point tip carries move() on y and writes value.

Try: **Drag** a lollipop tip up or down. The stem follows the tip.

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
    { g: "A", value: 40 },
    { g: "B", value: 62 },
    { g: "C", value: 48 },
    { g: "D", value: 75 },
  ],
  schema: {
    g: { type: "categorical" },
    value: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    composite({
      id: "lollipop",
      parts: [
        ruleX({
          stroke: "#94A5B3",
          strokeWidth: 2,
          channels: {
            x: { field: "g" },
            y2: { field: "value" },
          },
        }),
        point({
          fill: "#50AEB7",
          size: 7,
          channels: {
            x: { field: "g" },
            y: {
              field: "value",
              edit: move(),
            },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Error bar

In an error bar, each row holds three editable fields: the dot draws `mean`, and the two caps draw `lo` and `hi`. Each of the three parts carries `move()` on its own `y` channel, so dragging a cap moves only that end. The whisker is a `ruleX` that spans from `lo` to `hi`. The whisker reads the same row as the caps, so the whisker follows the caps.

### Example: An error bar with a handle for each field

The dot, the low cap and the high cap each carry move() on y. The ruleX whisker spans from lo to hi and follows the caps.

Try: **Drag** the centre dot to move the mean, or a cap to move an end.

```javascript
const chart = Elicit({
  width: 380,
  height: 280,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { g: "A", mean: 50, lo: 35, hi: 65 },
    { g: "B", mean: 62, lo: 55, hi: 72 },
    { g: "C", mean: 44, lo: 28, hi: 58 },
  ],
  // `lo`, `mean` and `hi` all draw on y, so the y
  // domain spans the schema domains of all three
  // fields.
  schema: {
    g: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    lo: {
      type: "quantitative",
      domain: [0, 60],
    },
    mean: {
      type: "quantitative",
      domain: [0, 80],
    },
    hi: {
      type: "quantitative",
      domain: [20, 100],
    },
  },
  marks: [
    composite({
      id: "errorbar",
      parts: [
        // The whisker carries no edit, so the pointer
        // passes through the whisker.
        ruleX({
          stroke: "#6F8294",
          strokeWidth: 1.5,
          channels: {
            x: { field: "g" },
            y1: { field: "lo" },
            y2: { field: "hi" },
          },
        }),
        point({
          fill: "#50AEB7",
          size: 6,
          channels: {
            x: { field: "g" },
            y: {
              field: "mean",
              edit: move(),
            },
          },
        }),
        tick({
          stroke: "#20555A",
          strokeWidth: 2,
          channels: {
            x: { field: "g" },
            y: {
              field: "lo",
              edit: move(),
            },
          },
        }),
        tick({
          stroke: "#20555A",
          strokeWidth: 2,
          channels: {
            x: { field: "g" },
            y: {
              field: "hi",
              edit: move(),
            },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

### Example: An error bar that moves as a whole from its dot

The dot's edit.custom sets mean from the pointer and shifts lo and hi by the same amount, so the whole bar moves. A constraint on the spec keeps mean between lo and hi. The constraint checks the edits of every part, so a cap stops at the dot whichever handle you drag.

Try: **Drag** the dot, and the whole bar moves. **Drag** a cap past the dot, and the cap stops at the dot.

```javascript
const chart = Elicit({
  width: 380,
  height: 280,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { g: "A", mean: 50, lo: 35, hi: 65 },
    { g: "B", mean: 62, lo: 55, hi: 72 },
  ],
  schema: {
    g: {
      type: "categorical",
      domain: ["A", "B"],
    },
    lo: {
      type: "quantitative",
      domain: [0, 100],
    },
    mean: {
      type: "quantitative",
      domain: [0, 100],
    },
    hi: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  // The constraint keeps `mean` between `lo` and `hi`.
  // The constraint sits on the spec, so the constraint
  // checks the dot's drags and the caps' drags alike.
  constraints: [
    constraints.custom(({ active }) =>
      active
        ? {
            hi: Math.max(active.hi, active.mean),
            lo: Math.min(active.lo, active.mean),
          }
        : undefined,
    ),
  ],
  marks: [
    composite({
      id: "errorbar",
      parts: [
        ruleX({
          stroke: "#6F8294",
          strokeWidth: 1.5,
          channels: {
            x: { field: "g" },
            y1: { field: "lo" },
            y2: { field: "hi" },
          },
        }),
        point({
          fill: "#50AEB7",
          size: 6,
          channels: {
            x: { field: "g" },
            // The dot's edit moves `lo` and `hi` by the
            // same amount as `mean`.
            y: {
              field: "mean",
              edit: edit.custom((ctx) => {
                const d = ctx.datum;
                const s = ctx.channels[0].scale;
                const mean = s.invertValue(
                  ctx.pointer.y,
                );
                const delta = mean - d.mean;
                return {
                  ...d,
                  mean,
                  lo: d.lo + delta,
                  hi: d.hi + delta,
                };
              }),
            },
          },
        }),
        tick({
          stroke: "#20555A",
          strokeWidth: 2,
          channels: {
            x: { field: "g" },
            y: {
              field: "lo",
              edit: move(),
            },
          },
        }),
        tick({
          stroke: "#20555A",
          strokeWidth: 2,
          channels: {
            x: { field: "g" },
            y: {
              field: "hi",
              edit: move(),
            },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Sharing channels between parts

A composite's `channels` pass down to every part. In these examples, the composite sets `x`, `y` and `angle`, so every part of the glyph takes one position and one orientation. Each part also declares its own channels and shorthands, such as an arm's `length` and `stroke`, or a hub's `fill` and `size`. When a part and the composite both set a channel, the part's channel replaces the composite's. An `edit` on a composite channel goes to the last part only, so one `rotate()` spins the whole glyph once.

### Example: A plus sign whose arms share a position and an angle

A horizontal tickY and a vertical tickX draw each plus sign. The composite sets x, y and angle once, and each tick sets its own stroke and length. The tickX is the last part, so the tickX takes the rotate() edit from the composite's angle channel.

Try: **Drag** the darker, vertical arm of a plus sign to spin the sign.

```javascript
const chart = Elicit({
  width: 380,
  height: 280,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 25, y: 35, theta: -15 },
    { x: 55, y: 60, theta: 40 },
    { x: 78, y: 28, theta: 75 },
    { x: 40, y: 78, theta: -50 },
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
    theta: {
      type: "quantitative",
      domain: [-180, 180],
    },
  },
  marks: [
    composite({
      id: "plus",
      discreteScale: "point",
      // Every part takes these channels unless the part
      // sets its own.
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        angle: {
          field: "theta",
          scale: { range: [-180, 180] },
          edit: rotate({
            pivot: "mark",
            fold: false,
            pick: "direct",
          }),
        },
      },
      parts: [
        // The horizontal arm sets its own stroke and
        // length. The arm takes x, y and angle from the
        // composite, without the edit.
        tickY({
          length: 28,
          stroke: "#B7DEE1",
          strokeWidth: 5,
        }),
        // The vertical arm is the last part, so the
        // vertical arm keeps the composite's
        // `rotate()`.
        tickX({
          length: 28,
          stroke: "#50AEB7",
          strokeWidth: 5,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

### Example: A crosshair with a square hub

A square point hub is the third part. The hub takes x, y and angle from the composite and sets its own shape, fill and size. The hub is the last part, so the hub carries the rotate() edit.

Try: **Drag** the hub to spin the whole glyph.

```javascript
const chart = Elicit({
  width: 380,
  height: 280,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 30, y: 40, theta: 20 },
    { x: 60, y: 65, theta: -35 },
    { x: 75, y: 25, theta: 55 },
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
    theta: {
      type: "quantitative",
      domain: [-180, 180],
    },
  },
  marks: [
    composite({
      id: "crosshair",
      discreteScale: "point",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        angle: {
          field: "theta",
          scale: { range: [-180, 180] },
          edit: rotate({
            pivot: "mark",
            fold: false,
            pick: "direct",
          }),
        },
      },
      parts: [
        tickY({
          length: 32,
          stroke: "#94A5B3",
          strokeWidth: 3,
        }),
        tickX({
          length: 32,
          stroke: "#94A5B3",
          strokeWidth: 3,
        }),
        // The hub sets its own shape, fill and size,
        // and takes x, y and angle from the composite.
        // The hub is the last part, so the hub keeps
        // `rotate()`.
        point({
          shape: "square",
          size: 6,
          fill: "#F2B94B",
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Creating a whole glyph at once

A `create` edit mints one row, and every part of the glyph draws the new row, so one gesture adds a whole composite. Put `create` on one part only, such as the tip. Each gesture then appends one row, in place of one row per part. The stem re-derives from the new row, so the stem and the tip appear together. See [what can be created](https://elicitjs.github.io/editing/existence.md#what-can-create).

### Example: Adding a lollipop with a double-click

The tip carries create() with gesture: "dblclick", and the stem re-derives from the new row. count({ max: 8 }) caps the dataset at eight rows.

Try: **Double-click** empty space to add a lollipop, then **drag** a tip to move the lollipop.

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
    { x: 20, value: 45 },
    { x: 55, value: 70 },
    { x: 80, value: 30 },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    value: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  constraints: [count({ max: 8 })],
  marks: [
    composite({
      id: "lollipop",
      parts: [
        // The stem carries no edit, so the pointer
        // passes through the stem.
        ruleX({
          stroke: "#94A5B3",
          strokeWidth: 2,
          channels: {
            x: { field: "x" },
            y2: { field: "value" },
          },
        }),
        // Only the tip carries `create`. A gesture on
        // empty space reaches every part, so `create`
        // on one part appends one row. Both parts draw
        // that row, so a whole lollipop appears.
        // `create` takes a double-click because the
        // tip's `move()` takes the drag.
        point({
          fill: "#50AEB7",
          size: 7,
          channels: {
            x: { field: "x" },
            y: {
              field: "value",
              edit: move(),
            },
          },
          edits: [
            create({
              gesture: "dblclick",
              channels: ["x", "y"],
            }),
          ],
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## A glyph with its own units

The parts above draw through the chart's x and y scales. Some glyphs place parts in the glyph's own units instead. A face's eye, for example, sits above the face's centre by 16% of the face's half-size, wherever the face is drawn.

When a part has a `frame:` channel, the composite switches to **box mode**. A `frame:` channel on the composite itself, on any channel other than `x`, `y` and `size`, also switches box mode on. The composite's `x` and `y` set the centre of each row's box, and `size` sets the box's half-size. A `frame:` channel places its part inside the box:

- `x` and `y` run from `-1` to `1` across the box, with `0` at the centre and y increasing upward. `{ frame: -0.4 }` on `x` places the part 40% of the way from the centre to the left edge.
- `size`, `rx`, `ry` and `strokeWidth` run from `0` to `1`, as a fraction of the half-size.
- `angle` and `curvature` keep the channel's own units: degrees for `angle`, and half-chords for `curvature`. Elicit.js builds a separate scale for each part, so two parts can map one field onto opposite ranges.
- `{ field: "f", frame: [lo, hi] }` converts the field's schema domain into the slice of the box from `lo` to `hi`. The schema declares the domain, and the channel sets the range.
- A categorical or ordinal field spreads its categories evenly from `lo` to `hi`, and an edit on the channel snaps to the nearest category.
- `{ fn: (d) => …, frame: true }` returns a value in the box's units. Use `{ fn, frame: true }` to place a part at the point that another part's value sets, such as a forearm at the end of an upper arm.

In box mode, the composite keeps `x`, `y` and `size` for the box and passes its other channels down to the parts. A part that sets no `x` or `y` sits at the box's centre. `{ value }` encodes a constant in pixels, so use `frame:` for any size or position that should scale with the glyph.

### Example: A dial drawn for each row

The composite's x, y and size place a box for each row. The dial sets no position, so the dial sits at the box's centre with a radius of the full half-size. The needle spans the dial in box units and rotates through the needle's own angle scale.

Try: **Drag** a needle around its centre. The rotation writes a new load.

```javascript
const chart = Elicit({
  width: 480,
  height: 300,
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
    { site: "North", capacity: 30, load: 0.7 },
    { site: "South", capacity: 72, load: 0.3 },
  ],
  schema: {
    site: {
      type: "categorical",
      domain: ["North", "South"],
    },
    capacity: {
      type: "quantitative",
      domain: [0, 100],
    },
    load: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    // A part has a `frame:` channel, so the composite
    // switches to box mode. The composite's `x` and `y`
    // place a box for each row, and `size` sets the
    // box's half-size. Inside the box, x and y run from
    // -1 to 1 with y up, and magnitudes are fractions
    // of the half-size.
    composite({
      id: "gauge",
      channels: {
        x: { field: "capacity" },
        y: { value: 150 },
        size: { value: 46 },
      },
      parts: [
        // The dial's radius equals the box's half-size.
        // The dial sets no position, so the dial sits
        // at the box's centre.
        point({
          channels: {
            size: { frame: 1 },
            fill: { value: "#EDF7F8" },
            stroke: { value: "#6F8294" },
          },
        }),
        // The needle is a tick that spans most of the
        // box's width, and `load` sets the needle's
        // angle. The angle takes a frame scale of the
        // needle's own, so the needle's degrees stay
        // apart from other marks' angles. `rotate`
        // converts a drag back into `load` through the
        // same scale.
        tickY({
          channels: {
            x1: { frame: -0.85 },
            x2: { frame: 0.85 },
            angle: {
              field: "load",
              frame: [-80, 80],
              edit: rotate({
                pivot: "mark",
                pick: "direct",
              }),
            },
            stroke: { value: "#EE7B5E" },
            strokeWidth: { frame: 0.09 },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

For a gauge with a fill and a needle, see [a gauge with a track](https://elicitjs.github.io/marks/needle.md#track) on the needle page.

## Edits inside a box

Elicit.js builds a scale for each `frame:` channel, once per row, so the ordinary edits run inside a box. `move`, `slide`, `rotate` and `resize` convert a gesture back into a data value through the same scale that placed the part. The `.accepts()` method of an [external control](https://elicitjs.github.io/editing/external-controls.md) reads the frame scale of the control's row, row 0 by default, so `.accepts()` reports the field's domain.

Elicit.js leaves `frame:` channels out of the chart's x and y scales. An eye at `{ frame: -0.4 }` changes neither the x domain nor the axes.

## Resizing a glyph and its parts

A `frame:` channel measures a part as a fraction of the box, so resizing the box resizes every part inside the box. An edit on an inner part still writes the part's own field within that field's domain.

An edit on the composite's `x`, `y` or `size` moves or resizes the whole glyph. The box draws an invisible circle under the glyph, so you can grab the glyph anywhere, including between the parts. A part with its own edit sits above the box and takes the drags that start on the part.

### Example: A glyph whose parts grow with its box

The outer disc's radius equals the box's half-size, and the inner disc's radius runs from 0 to 0.8 of the half-size. The composite's size channel carries resize(), so dragging the outer ring grows the whole glyph and leaves share unchanged.

Try: **Drag** the inner disc up to raise share, or **drag** the outer ring outward to grow the glyph.

```javascript
const chart = Elicit({
  width: 480,
  height: 300,
  margins: {
    top: 20,
    right: 24,
    bottom: 40,
    left: 44,
  },
  axes: {
    x: {},
    y: false,
  },
  data: [
    { town: "Ayr", weight: 26, share: 0.7 },
    { town: "Bede", weight: 58, share: 0.3 },
    { town: "Cara", weight: 40, share: 0.5 },
  ],
  schema: {
    town: {
      type: "categorical",
      domain: ["Ayr", "Bede", "Cara"],
    },
    weight: {
      type: "quantitative",
      domain: [10, 70],
    },
    share: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    composite({
      id: "pip",
      channels: {
        x: { field: "town" },
        // `size` sets the box's half-size, so resizing
        // the box resizes every part inside the box.
        // `resize()` sits on the composite's channel,
        // so the box takes a drag anywhere on the
        // glyph.
        size: {
          field: "weight",
          scale: { range: [18, 54] },
          edit: resize(),
        },
      },
      parts: [
        // The outer disc fills the box. The outer disc
        // carries no edit, so a drag on the disc
        // reaches the box beneath.
        point({
          channels: {
            size: { frame: 1 },
            fill: { value: "#EDF7F8" },
            stroke: { value: "#6F8294" },
          },
        }),
        // The inner disc's radius runs from 0 to 0.8 of
        // the half-size, so the inner disc grows with
        // the glyph. The disc's `slide()` still writes
        // `share` within the domain [0, 1].
        point({
          channels: {
            size: {
              field: "share",
              frame: [0, 0.8],
              edit: slide({
                axis: "y",
                increase: "up",
              }),
            },
            fill: { value: "#50AEB7" },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## What box mode returns

In box mode, `composite()` returns the box first, then the parts, all as plain marks. The box carries the composite's `x`, `y` and `size`, so the fields on those channels still set the chart's scales and axes. When those channels carry no edit and the composite has no `edits`, the pointer passes through the box.

Two limits apply to a part with a `frame:` channel:

- Elicit.js calls a `{ fn }` channel as `(d, i, data)`, with the row's index and the whole table, as on any mark. The function returns pixels. Add `frame: true` to return box units instead.
- Elicit.js builds a line-family part one row at a time, so the part draws no series across rows, and Elicit.js logs a warning. To connect rows, place the line on the chart's scales, or move the line out of the composite.

A part with no `frame:` channel draws through the chart's scales, so one part of a glyph can still reach a data value on an axis.

## Building a face with one brow

[`face()`](https://elicitjs.github.io/marks/face.md) returns a composite in box mode with a `point` head, two [`ellipse`](https://elicitjs.github.io/marks/ellipse.md) eyes, two `tickY` brows and a [`curveY`](https://elicitjs.github.io/marks/curve.md) mouth. You can build a different face from the same parts. The face in this example has one brow across both eyes.

The brow and the mouth are both [`curveY`](https://elicitjs.github.io/marks/curve.md) marks. `curvature` sets the apex's offset from the chord as a fraction of the half-chord, so the bend scales with the glyph. Positive curvature bows to the left of the direction from `x1` to `x2`, so a chord drawn left to right arches upward. A descending `frame:` range lowers the curvature as the field rises: a rising `grump` dips the brow, and a rising `mood` deepens the smile.

### Example: A face with one brow drawn as a curve

Every part sits in the box's units. The brow and the mouth are both curveY marks with descending frame ranges: grump bends the brow and mood bends the mouth.

Try: **Drag** a brow down to make the face grumpier, or **drag** a mouth up to make the face happier.

```javascript
const chart = Elicit({
  width: 520,
  height: 300,
  margins: {
    top: 20,
    right: 24,
    bottom: 40,
    left: 24,
  },
  axes: {
    x: {},
    y: false,
  },
  data: [
    { who: "Ada", grump: 0.15, mood: 0.85 },
    { who: "Brun", grump: 0.55, mood: 0.5 },
    { who: "Cyd", grump: 0.95, mood: 0.1 },
  ],
  schema: {
    who: {
      type: "categorical",
      domain: ["Ada", "Brun", "Cyd"],
    },
    grump: {
      type: "quantitative",
      domain: [0, 1],
    },
    mood: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    // `face()` returns a composite in box mode, so a
    // face with one brow takes one brow part. Two
    // `curveY` parts set the expression: a brow across
    // both eyes and a mouth below the eyes.
    composite({
      id: "unibrow",
      // `x` places each face, and `size` sets the
      // face's half-size in px. The parts take neither
      // channel.
      channels: {
        x: { field: "who" },
        size: { value: 56 },
      },
      parts: [
        // The head fills the box: radius 1 in box
        // units, at the centre.
        point({
          channels: {
            size: { frame: 1 },
            fill: { value: "#F2B94B" },
            stroke: { value: "#C99128" },
          },
        }),
        // Each eye sits at a fixed point in the box.
        // The eye's radius is a fraction of the
        // half-size.
        point({
          channels: {
            x: { frame: -0.34 },
            y: { frame: 0.12 },
            size: { frame: 0.11 },
            fill: { value: "#20555A" },
          },
        }),
        point({
          channels: {
            x: { frame: 0.34 },
            y: { frame: 0.12 },
            size: { frame: 0.11 },
            fill: { value: "#20555A" },
          },
        }),
        // The brow spans both eyes. `curvature` sets
        // the apex's offset from the chord as a
        // fraction of the half-chord. Positive
        // curvature bows to the left of the direction
        // from `x1` to `x2`, so this left-to-right
        // chord arches up. The descending range turns a
        // rising `grump` into a brow that dips toward
        // the nose.
        curveY({
          channels: {
            x1: { frame: -0.6 },
            x2: { frame: 0.6 },
            y: { frame: 0.46 },
            curvature: {
              field: "grump",
              frame: [0.45, -0.35],
              edit: slide({
                axis: "y",
                increase: "down",
              }),
            },
            stroke: { value: "#20555A" },
            strokeWidth: { frame: 0.1 },
          },
        }),
        // The mouth also takes a descending range, so a
        // rising `mood` bows the mouth down into a
        // smile.
        curveY({
          channels: {
            x1: { frame: -0.34 },
            x2: { frame: 0.34 },
            y: { frame: -0.36 },
            curvature: {
              field: "mood",
              frame: [0.6, -0.6],
              edit: slide({
                axis: "y",
                increase: "up",
              }),
            },
            stroke: { value: "#20555A" },
            strokeWidth: { frame: 0.06 },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

The [face page](https://elicitjs.github.io/marks/face.md#build) writes out the parts of `face()` in the same way.
