# Needle

> Source: https://elicitjs.github.io/marks/needle/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`needle` draws a pointer for a gauge or dial: one shape with a round hub at the pivot that tapers to the tip. The `theta` channel encodes the needle's value, and the `theta` scale's `range` sets the sweep in degrees. The default range `[180, 0]` runs from left to right over the top. An `axisRadial` beside the needle draws the chart's one `theta` scale, which the needle shares. State the range on one of the two marks, or the same range on both. When the two ranges differ, Elicit.js uses the first mark's range and warns. `x` and `y` place the pivot, so one chart can hold many small needles.

## API reference

### `needle(options)`

Import `plot` from `elicitjs`. `needle` draws one needle per row: a round hub at the pivot that tapers to the tip.

JSON keyword: `plot.needle`

```ts
needle({ channels, length, handleSize, baseWidth, tipWidth, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | Requires `theta`, the polar angular position. `needle` ignores `angle`, which rotates other marks in place, and warns when `angle` is set without `theta`. Optional `x` and `y` place the pivot, which defaults to the plot’s centre. |
| `length` | `number` | `40% of min(w,h)` | Sets the needle’s length in px. Without `length`, the `size` channel sets the length. |
| `handleSize` | `number` | `5` | Sets the radius of the hub in px. The hub belongs to the needle’s single shape and takes the needle’s `fill` and `stroke`. `0` draws the taper without a hub. |
| `baseWidth` | `number` | `10` | Sets the width of the needle's base in px. |
| `tipWidth` | `number` | `0` | Sets the width of the needle’s tip in px. `0` tapers the needle to a point. Set `tipWidth` equal to `baseWidth` for a bar of even width, such as a limb that the reader grabs far from its pivot. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `theta` | `linear \| point (deg)` | Encodes the elicited value. The `theta` scale converts the value to degrees, and the range defaults to `[180, 0]`. |
| `x / y` | `linear \| point` | Optional. Place the pivot, from a categorical or a quantitative field. |
| `fill / stroke` | `style` | Set the needle's colour. |

Returns / emits: A **mark** that draws one filled `path` per row, with the hub and the body in one shape.

## A semicircle gauge with a value in its centre

A gauge layers three marks: `axisRadial` draws the ticks, `needle` draws the pointer, and `text` draws the value. The default range `[180, 0]` puts the start of the domain on the left and the end on the right.

### Example: A gauge over a quantitative field

The theta scale converts the domain [0, 100] to the range [180°, 0°], from left to right.

Try: **Drag** the needle left or right.

```javascript
const chart = Elicit({
  width: 320,
  height: 200,
  margins: {
    top: 24,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  data: [{ n: 62 }],
  schema: {
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    composite({
      id: "gauge",
      parts: [
        axisRadial({
          outerRadius: 100,
          ticks: 5,
          channels: {
            theta: {
              field: "n",
              scale: { range: [180, 0] },
            },
          },
        }),
        needle({
          length: 90,
          fill: "#50AEB7",
          channels: {
            theta: {
              field: "n",
              scale: { range: [180, 0] },
              edit: rotate({
                pivot: "mark",
                fold: false,
                pick: "direct",
              }),
            },
          },
        }),
        text({
          fontSize: 22,
          dy: 28,
          format: ".0f",
          channels: {
            text: { field: "n" },
            textAnchor: { value: "middle" },
            lineAnchor: { value: "middle" },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

### Example: A gauge that faces right

The needle and axisRadial both set the theta range [-90, 90], so the arc opens to the right.

```javascript
const chart = Elicit({
  width: 240,
  height: 280,
  margins: {
    top: 16,
    right: 28,
    bottom: 16,
    left: 16,
  },
  axes: false,
  data: [{ n: 62 }],
  schema: {
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    axisRadial({
      outerRadius: 100,
      ticks: 5,
      channels: {
        theta: {
          field: "n",
          scale: { range: [-90, 90] },
        },
      },
    }),
    needle({
      length: 90,
      fill: "#50AEB7",
      channels: {
        theta: {
          field: "n",
          scale: { range: [-90, 90] },
          edit: rotate({
            pivot: "mark",
            fold: false,
            pick: "direct",
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Placing many needles on x and y

Each row draws one needle at its own pivot. In this example, `x` encodes a category, `y` encodes a quantity, and `theta` encodes a third, numeric answer. A drag on a needle writes that needle's row only.

### Example: Small needles placed at pivots in a scatter

x encodes the group, y encodes the layer, and theta encodes the answer. The x and y axes frame the pivots.

Try: **Drag** any small needle to change that needle’s answer.

```javascript
const chart = Elicit({
  width: 420,
  height: 280,
  margins: {
    top: 16,
    right: 16,
    bottom: 36,
    left: 40,
  },
  data: [
    { g: "A", layer: 1, belief: 35 },
    { g: "B", layer: 1, belief: 62 },
    { g: "C", layer: 1, belief: 48 },
    { g: "A", layer: 2, belief: 70 },
    { g: "B", layer: 2, belief: 44 },
    { g: "C", layer: 2, belief: 81 },
  ],
  schema: {
    g: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    layer: {
      type: "quantitative",
      domain: [0.5, 2.5],
    },
    belief: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  axes: {
    x: { title: "group" },
    y: {
      title: "layer",
      ticks: 2,
    },
  },
  marks: [
    // The radial axis takes the needle's `x` and `y`
    // channels, so the axis draws a small ring around
    // each pivot. Each ring shows the 0 to 100 span of
    // `belief`.
    axisRadial({
      outerRadius: 22,
      ticks: 0,
      tickSize: 0,
      tickPadding: 6,
      fontSize: 7,
      stroke: "#BCC9D4",
      channels: {
        x: { field: "g" },
        y: { field: "layer" },
        theta: {
          field: "belief",
          scale: { range: [180, 0] },
        },
      },
    }),
    needle({
      length: 24,
      handleSize: 3,
      baseWidth: 6,
      channels: {
        x: { field: "g" },
        y: { field: "layer" },
        theta: {
          field: "belief",
          scale: { range: [180, 0] },
          edit: rotate({
            pivot: "mark",
            fold: false,
            pick: "direct",
          }),
        },
        fill: { field: "g" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Full-circle dial

For a full 360° dial, set the `theta` range to `[-180, 180]` on the needle and on `axisRadial`. `rotate({ fold: false })` lets the needle turn through the whole circle.

### Example: A full-circle dial over a quantitative field

The needle turns through the full circle, from 0 to 1.

Try: **Drag** around the dial.

```javascript
const chart = Elicit({
  width: 280,
  height: 280,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [{ n: 0.35 }],
  schema: {
    n: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    axisRadial({
      outerRadius: 95,
      ticks: 8,
      channels: {
        theta: {
          field: "n",
          scale: { range: [-180, 180] },
        },
      },
    }),
    needle({
      length: 80,
      fill: "#20555A",
      channels: {
        theta: {
          field: "n",
          scale: { range: [-180, 180] },
          edit: rotate({
            pivot: "mark",
            fold: false,
            pick: "direct",
          }),
        },
      },
    }),
    text({
      fontSize: 18,
      stroke: "light-dark(white, #132536)",
      strokeWidth: 3,
      format: ".0%",
      channels: {
        text: { field: "n" },
        textAnchor: { value: "middle" },
        lineAnchor: { value: "middle" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Drawing a gauge's fill with a track

A [`track`](https://elicitjs.github.io/marks/track.md) draws a value as a length along a route, so a `track` on the needle's field draws a gauge's fill. Give the track an arc about the pivot that spans the needle's `theta` range, and the end of the fill sits where the needle points. A second `track` with no `length` draws the whole route as the groove beneath the fill.

In this example, the route is a 270° arc with a gap at the bottom, from `225` (about 7 o'clock) over the top to `-45` (about 5 o'clock). The needle carries `rotate({ pivot: "mark", fold: false, pick: "direct" })`, and the fill re-derives as you drag.

### Example: A gauge whose fill follows the needle

A needle and a track both encode level. Dragging the needle writes level, and the track redraws its fill.

Try: **Drag** the needle around the arc.

```javascript
// The route runs a 270° arc about the plot's centre,
// from 225° (about 7 o'clock) over the top to -45°
// (about 5 o'clock). The needle's `theta` range spans
// the same angles, so the fill ends where the needle
// points.
const START = 225;
const END = -45;
// The plot is 212 x 196 px inside the margins, so its
// centre is (106, 98).
const cx = 106,
  cy = 98,
  r = 82;
const at = (deg) => {
  const a = (deg * Math.PI) / 180;
  return `${cx + r * Math.cos(a)} ${cy - r * Math.sin(a)}`;
};
const route = `M ${at(START)} A ${r} ${r} 0 1 1 ${at(END)}`;

const chart = Elicit({
  width: 260,
  height: 280,
  margins: {
    top: 40,
    right: 24,
    bottom: 44,
    left: 24,
  },
  axes: false,
  theme: {
    background: "#14283A",
    ink: "#94A5B3",
  },
  data: [{ level: 25 }],
  schema: {
    level: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    text({
      fontSize: 13,
      dy: -108,
      channels: {
        text: { value: "Gauge" },
        fill: { value: "#94A5B3" },
        textAnchor: { value: "middle" },
        lineAnchor: { value: "middle" },
      },
    }),
    // The groove track draws the whole route.
    track({
      path: route,
      channels: {
        stroke: { value: "#24425C" },
        strokeWidth: { value: 12 },
      },
    }),
    // The fill track draws the share of the route that
    // `level` sets.
    track({
      path: route,
      channels: {
        length: { field: "level" },
        stroke: { value: "#50AEB7" },
        strokeWidth: { value: 12 },
      },
    }),
    needle({
      length: 70,
      baseWidth: 4,
      tipWidth: 3,
      handleSize: 7,
      fill: "#D5DEE5",
      stroke: "#D5DEE5",
      channels: {
        theta: {
          field: "level",
          scale: { range: [START, END] },
          edit: rotate({
            pivot: "mark",
            fold: false,
            pick: "direct",
          }),
        },
      },
    }),
    text({
      fontSize: 14,
      dy: 108,
      format: (v) => `${Math.round(v)} %`,
      channels: {
        text: { field: "level" },
        fill: { value: "#94A5B3" },
        textAnchor: { value: "middle" },
        lineAnchor: { value: "middle" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Categorical needle

A discrete `theta` field takes a point scale, so a drag snaps the needle to the nearest category. `axisRadial({ bands: true })` draws a coloured band for each category.

### Example: A gauge over seven likelihood categories

The ordinal field chance places seven categories on an arc over the top.

Try: **Drag** the needle across the categories.

```javascript
const chart = Elicit({
  width: 360,
  height: 220,
  margins: {
    top: 40,
    right: 70,
    bottom: 20,
    left: 70,
  },
  axes: false,
  // `overflow: "visible"` draws the long band labels,
  // such as "VERY LIKELY D", into the margin.
  overflow: "visible",
  data: [{ chance: "LEANING D" }],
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
      bandWidth: 22,
      tickSize: 0,
      tickPadding: 18,
      fontSize: 8,
      channels: {
        theta: {
          field: "chance",
          scale: { range: [180, 0] },
        },
        // The 7-class diverging palette colours the D
        // side blue and the R side red.
        fill: {
          field: "chance",
          scale: { scheme: "dddiverging" },
        },
      },
    }),
    needle({
      length: 95,
      fill: "#EE7B5E",
      channels: {
        theta: {
          field: "chance",
          scale: { range: [180, 0] },
          edit: rotate({
            pivot: "mark",
            fold: false,
            pick: "direct",
          }),
        },
      },
    }),
    text({
      fontSize: 14,
      dy: 32,
      channels: {
        text: { field: "chance" },
        textAnchor: { value: "middle" },
        lineAnchor: { value: "middle" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Continuous needle

A quantitative `theta` field moves the needle continuously across its span. In this example, `rep` holds the chance that the Republican wins: `0` points left, for a sure Democratic win, and `1` points right. An [`arc`](https://elicitjs.github.io/marks/arc.md) over a second table draws the coloured band from thin, equal slices, and each slice takes the colour of its position on the same span. `tickFormat` labels each side of the axis with its party.

### Example: A needle for the chance of winning

The needle sets rep on a continuous 0–1 span, and snap rounds rep to steps of 1%.

Try: **Drag** the needle toward either party.

```javascript
// `rep` holds the chance that the Republican wins: the
// needle points left for a sure Democratic win and
// right for a sure Republican win. An arc over the
// `bands` table draws the coloured band from thin,
// equal slices.
const SLICES = 180;
const pct = (v) => Math.round(Math.max(v, 1 - v) * 100);

const chart = Elicit({
  width: 360,
  height: 240,
  margins: {
    top: 50,
    right: 40,
    bottom: 10,
    left: 40,
  },
  axes: false,
  overflow: "visible",
  schema: {
    structure: "table",
    tables: {
      data: {
        rep: {
          type: "quantitative",
          domain: [0, 1],
        },
      },
      bands: {
        t: {
          type: "quantitative",
          domain: [0, 1],
        },
        w: { type: "quantitative" },
      },
    },
  },
  data: {
    data: [{ rep: 0.74 }],
    bands: Array.from({ length: SLICES }, (_, i) => ({
      t: (i + 0.5) / SLICES,
      w: 1,
    })),
  },
  constraints: [snap({ step: 0.01 })],
  marks: [
    arc({
      table: "bands",
      outerRadius: 120,
      innerRadius: 84,
      start: 180,
      end: 0,
      channels: {
        theta: { field: "w" },
        fill: {
          field: "t",
          scale: {
            scheme: "rdbu",
            reverse: true,
          },
        },
        stroke: {
          field: "t",
          scale: {
            scheme: "rdbu",
            reverse: true,
          },
        },
      },
    }),
    axisRadial({
      outerRadius: 120,
      tickSize: 0,
      tickPadding: 10,
      fontSize: 10,
      tickValues: [0, 0.25, 0.5, 0.75, 1],
      tickFormat: (v) =>
        v === 0.5
          ? "50%"
          : `${pct(v)}% ${v < 0.5 ? "D" : "R"}`,
      channels: {
        theta: {
          field: "rep",
          scale: { range: [180, 0] },
        },
      },
    }),
    needle({
      length: 112,
      baseWidth: 8,
      handleSize: 7,
      channels: {
        theta: {
          field: "rep",
          scale: { range: [180, 0] },
          edit: rotate({
            pivot: "mark",
            fold: false,
            pick: "direct",
          }),
        },
      },
    }),
    text({
      fontSize: 15,
      dy: 30,
      format: (v) =>
        pct(v) === 50
          ? "Tossup"
          : `${pct(v)}% chance ${v < 0.5 ? "Democrat" : "Republican"}`,
      channels: {
        text: { field: "rep" },
        textAnchor: { value: "middle" },
        lineAnchor: { value: "middle" },
      },
    }),
  ],
});
mount(chart.dom());
```
