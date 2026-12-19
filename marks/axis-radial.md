# Radial axis

> Source: https://elicitjs.github.io/marks/axis-radial/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`axisRadial()` draws the `theta` scale as a **radial axis**: an arc spine with ticks and labels, and a coloured band for each category when `bands` is `true`. The arc spans the `theta` scale's `range`, which defaults to `[180, 0]`, left to right over the top. With `channel: 'radius'`, the axis draws the radius scale as concentric rings. The axis takes no edits, so pair the axis with a `needle` to take an answer.

## API reference

### `axisRadial(options)`

Import `elements` from `elicitjs`. `axisRadial` draws a polar scale as an arc spine with ticks and labels, with optional coloured bands behind the spine. The axis takes no edits: `edit`, `edits`, `field` and `table` each warn and are ignored.

JSON keyword: `elements.axisRadial`

```ts
axisRadial({ channel, outerRadius, bands, ticks, tickPadding, fill, … }) → ChartElement
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `'theta' \| 'radius'` | `'theta'` | The scale that the axis draws. `'radius'` draws concentric rings at the radius scale’s ticks, as a key for an arc with a `radius` channel. |
| `outerRadius` | `number` | `42% of min(w,h)` | The arc’s radius in px. The arc spans the `theta` scale’s `range`. With `channel: 'radius'`, the axis ignores `outerRadius` and warns, and draws each ring at the radius scale’s own value. |
| `bands` | `boolean` | `false` | Fills one annular sector per category when the `theta` scale is discrete. |
| `bandWidth` | `number` | `18` | The radial thickness of each band in px, when `innerRadius` is 0. |
| `innerRadius` | `number` | `0` | The inner edge of the bands in px. A non-zero value replaces bandWidth, so each band runs from innerRadius to the arc. |
| `ticks / tickValues / tickFormat` | `…` | `5` | The tick options of a Cartesian axis: a tick count, a list of tick values, and a d3-format string or a function. On a discrete scale, the axis labels every category and ignores `ticks`. `ticks: 0` on a continuous scale draws no ticks and no labels. |
| `tickSize / tickPadding` | `number` | `theme (6) / 14` | The tick length in px, drawn inward from the rim, and the label's distance beyond the rim in px. tickSize: 0 draws the labels without tick lines. |
| `fontSize / fill` | `…` | `theme (10 / '#374151')` | The tick labels' font size and colour. |
| `stroke / strokeWidth` | `…` | `theme ('#6b7280') / 1.25` | `stroke` colours the spine and the ticks. `strokeWidth` sets the spine’s width, and the ticks stay 1 px wide. An unset option takes the theme’s `axis` token, as on `axis`. |
| `title` | `string` |   | A caption that the axis draws below the arc. With channel: 'radius', the caption sits at the top of the plot. |
| `channels` | `object` | `{}` | Placement and colour channels. `x` and `y` place one axis per row, and `fill` colours the bands. The axis draws a scale and writes no field, so these channels take no edits. |
| `id` | `string` |   | An identifier that stays the same across renders, as on every mark. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `theta` | `linear \| point` | The angular position. Encode the same field and range as the needle that the axis keys. |
| `fill` | `ordinal` | Colours the bands when `bands` is `true`. Set a palette with `scale: { scheme: "…" }` or `scale: { range: [...] }`. `reverse: true` flips the palette. |
| `x / y` | `linear \| point` | The axis centre, which defaults to the plot centre. When x or y encodes a field, the axis draws one arc per row, around small-multiple needles. |

Returns / emits: A chart **element** that draws its paths, lines, circles and labels in the background layer, under the marks.

## Continuous radial ticks

On a quantitative `theta` scale, `axisRadial()` draws a spine and a tick at each tick value. `theta` encodes a polar angular position, the channel that a `needle` encodes. `angle` rotates a mark in place, and Elicit.js draws no axis for `angle`.

### Example: Semi-circle axis

The chart draws only the axis. The n scale runs from 0 on the left to 100 on the right, over the top.

```javascript
const chart = Elicit({
  width: 300,
  height: 180,
  margins: {
    top: 28,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [{ n: 50 }],
  schema: {
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    axisRadial({
      outerRadius: 90,
      ticks: 6,
      title: "score",
      channels: {
        theta: {
          field: "n",
          scale: { range: [180, 0] },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Coloured categorical bands

With `bands: true` and a discrete `theta` scale, `axisRadial()` fills one annular sector per category. The `fill` channel colours the sectors through an ordinal scale. When the axis has no `fill` channel, the sectors take the default categorical palette. `bandWidth` sets the radial thickness of each sector, and a non-zero `innerRadius` sets the sector's inner edge in place of `bandWidth`.

### Example: Banded likelihood arc

The seven categories of chance fill seven sectors across the top half of the circle. The dddiverging scheme runs from blue to coral, and reverse: true flips the scheme, so the sectors run from coral at VERY LIKELY D to blue at VERY LIKELY R.

```javascript
const chart = Elicit({
  width: 360,
  height: 210,
  margins: {
    top: 36,
    right: 64,
    bottom: 16,
    left: 64,
  },
  axes: false,
  // `overflow: "visible"` lets the long labels draw
  // into the margin.
  overflow: "visible",
  data: [{ chance: "TOSSUP" }],
  schema: {
    chance: {
      type: "ordinal",
      domain: [
        "VERY LIKELY D",
        "LIKELY D",
        "LEANING D",
        "TOSSUP",
        "LEANING R",
        "LIKELY R",
        "VERY LIKELY R",
      ],
    },
  },
  marks: [
    axisRadial({
      outerRadius: 110,
      bands: true,
      bandWidth: 28,
      tickPadding: 16,
      fontSize: 8,
      channels: {
        theta: {
          field: "chance",
          scale: { range: [180, 0] },
        },
        // `dddiverging` runs from blue to coral.
        // `reverse: true` flips the scheme, so VERY
        // LIKELY D takes coral.
        fill: {
          field: "chance",
          scale: {
            scheme: "dddiverging",
            reverse: true,
          },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Setting ticks and labels

`axisRadial()` takes the tick options of a Cartesian `axis`. `ticks` sets the tick count, `tickValues` lists the tick values, and `tickFormat` takes a d3-format string or a function. `fontSize` and `fill` style the labels, and `stroke` colours the spine and the ticks. An unset style option takes the theme's `axis` token, as on `axis`.

### Example: Percent ticks at chosen values

tickValues places a tick at every quarter of p, and tickFormat: ".0%" labels each tick as a percentage. fill sets the label colour, and stroke sets the spine and tick colour.

```javascript
const chart = Elicit({
  width: 300,
  height: 190,
  margins: {
    top: 30,
    right: 24,
    bottom: 16,
    left: 24,
  },
  axes: false,
  overflow: "visible",
  data: [{ p: 0.5 }],
  schema: {
    p: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    axisRadial({
      outerRadius: 95,
      tickValues: [0, 0.25, 0.5, 0.75, 1],
      tickFormat: ".0%",
      fill: "light-dark(#20555A, #7FC4CB)",
      fontSize: 11,
      stroke: "#B7DEE1",
      tickSize: 8,
      channels: {
        theta: {
          field: "p",
          scale: { range: [180, 0] },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Rings for a radius scale

`axisRadial({ channel: 'radius' })` draws the `radius` scale in place of `theta`. The axis draws a concentric ring at each tick and labels each ring where the ring crosses the vertical above the centre. Use the rings as a key for an [arc](https://elicitjs.github.io/marks/arc.md#radius) whose slices take their rim from a `radius` field. The radius scale's range runs from the arc's `innerRadius` to its `outerRadius`, and the rings follow that range. With `channel: 'radius'`, the axis ignores its own `outerRadius` option and warns. `ticks`, `tickValues` and `tickFormat` set the rings the same way that they set the ticks on the angular axis.

### Example: Rings for a radius scale

axisRadial({ channel: "radius", ticks: 4 }) draws rings behind an arc. The arc sets the rim of each slice with radius: { field: "n" }.

```javascript
const chart = Elicit({
  width: 300,
  height: 280,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  data: [
    { month: "Jan", n: 30 },
    { month: "Feb", n: 45 },
    { month: "Mar", n: 70 },
    { month: "Apr", n: 90 },
    { month: "May", n: 60 },
    { month: "Jun", n: 40 },
  ],
  schema: {
    month: { type: "categorical" },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  elements: [
    // The axis draws a ring at each tick of the radius
    // scale and labels the ring above the centre.
    axisRadial({
      channel: "radius",
      ticks: 4,
      tickFormat: "d",
    }),
  ],
  marks: [
    arc({
      start: -270,
      end: 50,
      outerRadius: 110,
      padAngle: 1.5,
      channels: {
        theta: { value: 1 },
        radius: { field: "n" },
        fill: { field: "month" },
      },
    }),
  ],
});
mount(chart.dom());
```
