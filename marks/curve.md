# Curve

> Source: https://elicitjs.github.io/marks/curve/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`curve` draws a segment bowed off its chord. The `curvature` channel sets how far the segment bends and in which direction, so the bend is an elicited number. `curveY` draws the chord along `x` and places it on `y`. `curveX` draws the chord along `y` and places it on `x`. `curve` takes its orientation from the channels you declare.

## API reference

### `curve(options) · curveX · curveY`

Import `plot` from `elicitjs`. A curve draws a segment that **bends**. A `tick` draws a straight line between two points. A curve draws the same span bowed off its chord by the `curvature` channel, so the size and direction of the bend become an elicited number. `curveY` draws the chord along x and places it on y. `curveX` draws the chord along y and places it on x. `curve` takes its orientation from the declared channels.

JSON keyword: `plot.curve`, `plot.curveX`, `plot.curveY`

```ts
curve({ channels, orientation, length, edits, id }) → Mark
curveY(options) → Mark   // value on y (chord along x)
curveX(options) → Mark   // value on x (chord along y)
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `Channels` | `{}` | The ends of the chord (`x1`/`x2` or `y1`/`y2`), the position on the other axis, `curvature`, `angle` and the standard style channels. With one end given, the other end sits at the baseline. |
| `orientation` | `'vertical' \| 'horizontal'` | `auto` | Sets the axis that places the chord. `'vertical'` places the chord on y and draws it along x. When `orientation` is unset, Elicit.js infers it from the declared endpoint pair, then from a band scale, then from a lone `x` or `y` channel, and otherwise uses `'vertical'`. `curveY` and `curveX` fix it. |
| `length` | `number` | `min(w,h)·0.25` | Sets the chord’s length in px, centred on the channel of the axis that the chord runs along. Elicit.js reads `length` only when no endpoint pair is declared. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `curvature` | `linear` | Sets how far the apex sits off the chord, as a fraction of the half-chord. At `0` the curve draws a straight segment, and at ±1 the apex sits half the chord’s length off the chord. The range defaults to `[-1, 1]`. Positive values bow the curve to the **left of travel**, so a rightward chord bows up. The offset scales with the chord, so a glyph’s curve keeps its shape when the glyph resizes. Edit `curvature` with `slide({ axis: 'y' })`. |
| `x1, x2 (curveY)` | `linear \| band \| point` | Set the two ends of the chord. Without `x1` and `x2`, the chord runs `length` px, centred on the `x` channel. |
| `y (curveY)` | `linear` | Places the chord. `curveX` swaps the axes: `y1`/`y2` set the ends, and `x` places the chord. |
| `angle` | `linear` | Tilts the curve about its chord midpoint, in math degrees. Elicit.js applies the tilt to the path’s points, so the tilt draws the same on SVG and canvas. Edit `angle` with `slide({ axis: 'x' })`. `rotate({ pivot: 'mark', pick: 'direct' })` also writes `angle`, but a grab near the chord midpoint swings `rotate` through most of a half-turn in a few pixels. |

Returns / emits: A **mark** that draws two `path` nodes per row: the visible curve, and a wide transparent **hit path** over the curve, so the pointer can grab a thin stroke. The hit path leaves `pointerEvents` unset. On a curve with no edit, Elicit.js turns the hit path’s pointer events off, so the curve passes drags to the marks beneath it.

## Eliciting how far a curve bends

`curvature` sets the apex's offset from the chord, as a fraction of the **half-chord**. At `0` the curve draws a straight segment, and at ±1 the apex sits half the chord's length off the chord. The offset scales with the chord, so a face's mouth keeps its expression when the head is resized.

Positive curvature bows the curve to the left of travel, from the first endpoint to the second, so a chord that runs rightward bows up. Set the direction on the scale: with a descending `range`, a larger value bows a rightward chord further down.

### Example: Three fixed chords, each bent by its convexity

The ends of each chord stay fixed. The reader sets one number per option, convexity, which bends the curve between the ends.

Try: **Drag** a curve up to arch it, or down to cup it.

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
    { option: "A", convexity: 0.6 },
    { option: "B", convexity: -0.3 },
    { option: "C", convexity: 0.0 },
  ],
  schema: {
    option: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    convexity: {
      type: "quantitative",
      domain: [-1, 1],
    },
  },
  marks: [
    // A straight curve means the value grows steadily
    // between the two ends. A bow means the growth is
    // front-loaded or back-loaded. The chord stays
    // fixed, and `convexity` sets the bend.
    curveY({
      length: 110,
      channels: {
        x: { field: "option" },
        // No field encodes y, so `{ value }` places
        // every chord at a constant 150 px, without a
        // scale.
        y: { value: 150 },
        // Positive curvature bows a left-to-right chord
        // up. With an ascending range and `increase:
        // "up"`, a drag up arches the curve and a drag
        // down cups the curve.
        curvature: {
          field: "convexity",
          scale: { range: [-0.8, 0.8] },
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
        stroke: { value: "#50AEB7" },
        strokeWidth: { value: 3 },
      },
    }),
  ],
});
mount(chart.dom());
```

## Bending and tilting one curve

`angle` tilts the whole curve about its chord midpoint.

One curve takes both edits because the two edits read different components of one drag: `slide({ axis: "y" })` on `curvature` and `slide({ axis: "x" })` on `angle`. Two edits that read the same component conflict, unless `when` gates one of them (see [Shape](https://elicitjs.github.io/marks/shape.md#path)). Put `slide` on `angle`, not `rotate`. The pointer grabs the curve near its pivot, so a few pixels of travel swing `rotate` through most of a half-turn and pin the value to an extreme.

### Example: A chord from x1 to x2, bent by curvature and tilted by angle

x1 and x2 set the ends of the chord. curvature bends the chord, and angle tilts it.

Try: **Drag** the curve up or down to bend it, or sideways to tilt it.

```javascript
const chart = Elicit({
  width: 420,
  height: 300,
  margins: {
    top: 20,
    right: 30,
    bottom: 40,
    left: 44,
  },
  axes: {
    x: {},
    y: {},
  },
  data: [
    { from: 15, to: 85, at: 55, bow: 0.5, lean: 12 },
  ],
  schema: {
    from: {
      type: "quantitative",
      domain: [0, 100],
    },
    to: {
      type: "quantitative",
      domain: [0, 100],
    },
    at: {
      type: "quantitative",
      domain: [0, 100],
    },
    bow: {
      type: "quantitative",
      domain: [-1, 1],
    },
    lean: {
      type: "quantitative",
      domain: [-45, 45],
    },
  },
  marks: [
    // `x1` and `x2` set the ends of the chord, and `y`
    // places the chord. The vertical component of a
    // drag bends the curve, and the horizontal
    // component tilts the curve.
    curveY({
      channels: {
        x1: { field: "from" },
        x2: { field: "to" },
        y: { field: "at" },
        curvature: {
          field: "bow",
          scale: { range: [-0.8, 0.8] },
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
        angle: {
          field: "lean",
          scale: { range: [-45, 45] },
          edit: slide({
            axis: "x",
            increase: "right",
          }),
        },
        stroke: { value: "#EE7B5E" },
        strokeWidth: { value: 3 },
      },
    }),
  ],
});
mount(chart.dom());
```

## Grabbing a curve

A curve draws a wide transparent hit path along its stroke, so a drag near the line grabs the curve on both SVG and canvas. Edits measure from the chord midpoint. A curve with no edit passes drags through to the marks beneath it.
