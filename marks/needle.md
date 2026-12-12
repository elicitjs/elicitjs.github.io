# Needle

> Source: https://elicitjs.github.io/marks/needle/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`needle` draws a pointer for a gauge or dial: one shape, a round hub at the pivot that tapers to the tip. Its value is on the `theta` channel, and the `theta` scale's `range` sets the sweep in degrees: the default `[180, 0]` runs left to right through the top. A companion `axisRadial` draws the same `theta` scale, so give it the needle's range. `x`/`y` place the pivot, for many small needles in one chart.

## API reference

### `needle(options)`

Import `plot` from `elicitjs`. One needle per datum: a round hub at the pivot that tapers to the tip.

JSON keyword: `plot.needle`

```ts
needle({ channels, length, handleSize, baseWidth, tipWidth, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | Must include `theta` — the polar angular position. (`angle` is a mark’s rotation in place and is not read here.) Optional `x`/`y` place the pivot (default: plot centre). |
| `length` | `number` | `40% of min(w,h)` | Needle length in px. Or drive via the `size` channel. |
| `handleSize` | `number` | `5` | Radius of the hub in px. The hub is part of the needle’s one shape and takes its `fill` and `stroke`. `0` draws the bare taper. |
| `baseWidth` | `number` | `10` | Width of the needle base in px. |
| `tipWidth` | `number` | `0` | Width of the needle tip in px. `0` tapers to a point. Set it equal to `baseWidth` for a bar of even width, such as a limb you grab far from its pivot. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `theta` | `linear \| point (deg)` | The elicited value, mapped to degrees by its scale. Default range `[180, 0]`. |
| `x / y` | `linear \| point` | Optional pivot position — categorical or quantitative. |
| `fill / stroke` | `style` | Needle colour. |

Returns / emits: A **mark** emitting one filled `path` per datum, hub and body together.

## Semicircle gauge + centre text

A gauge combines `axisRadial` for the ticks, `needle`, and `text`. The default range `[180, 0]` puts 0 on the left and the maximum on the right.

### Example: Quantitative gauge

Domain [0, 100] maps to [180°, 0°] (left → right). Drag the needle.

Try: **Drag** the needle left or right.

```javascript
const chart = Elicit({
  width: 320, height: 200,
  margins: { top: 24, right: 16, bottom: 16, left: 16 },
  axes: false,
  data: [{ n: 62 }],
  schema: { n: { type: "quantitative", domain: [0, 100] } },
  marks: [
    composite({
      id: "gauge",
      parts: [
        axisRadial({
          outerRadius: 100, ticks: 5,
          channels: { theta: { field: "n", scale: { range: [180, 0] } } },
        }),
        needle({
          length: 90, fill: "#50AEB7",
          channels: {
            theta: {
              field: "n",
              scale: { range: [180, 0] },
              edit: rotate({ pivot: "mark", fold: false, pick: "direct" }),
            },
          },
        }),
        text({
          fontSize: 22, dy: 28,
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

### Example: Right-facing

Same data; the needle and axisRadial share the theta range [-90, 90].

```javascript
const chart = Elicit({
  width: 240, height: 280,
  margins: { top: 16, right: 28, bottom: 16, left: 16 },
  axes: false,
  data: [{ n: 62 }],
  schema: { n: { type: "quantitative", domain: [0, 100] } },
  marks: [
    axisRadial({
      outerRadius: 100, ticks: 5,
      channels: { theta: { field: "n", scale: { range: [-90, 90] } } },
    }),
    needle({
      length: 90, fill: "#50AEB7",
      channels: {
        theta: {
          field: "n",
          scale: { range: [-90, 90] },
          edit: rotate({ pivot: "mark", fold: false, pick: "direct" }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Many needles on x × y

Each row is a pivot: `x` is categorical, `y` quantitative, and `theta` a third numeric answer. Drag a needle to write that row only.

### Example: Small needles in a scatter of pivots

Group on x, layer on y, answer on theta. Cartesian axes frame the pivots.

Try: **Drag** any small needle to change that cell’s answer.

```javascript
const chart = Elicit({
  width: 420, height: 280,
  margins: { top: 16, right: 16, bottom: 36, left: 40 },
  data: [
    { g: "A", layer: 1, belief: 35 },
    { g: "B", layer: 1, belief: 62 },
    { g: "C", layer: 1, belief: 48 },
    { g: "A", layer: 2, belief: 70 },
    { g: "B", layer: 2, belief: 44 },
    { g: "C", layer: 2, belief: 81 },
  ],
  schema: {
    g:      { type: "categorical", domain: ["A", "B", "C"] },
    layer:  { type: "quantitative", domain: [0.5, 2.5] },
    belief: { type: "quantitative", domain: [0, 100] },
  },
  axes: {
    x: { title: "group" },
    y: { title: "layer", ticks: 2 },
  },
  marks: [
    // A mini radial axis rings each pivot, so every needle shows the 0→100 span
    // it encodes. Same x/y channels as the needle → one ring per row.
    axisRadial({
      outerRadius: 22, ticks: 0, tickSize: 0, tickPadding: 6, fontSize: 7,
      stroke: "#BCC9D4",
      channels: {
        x: { field: "g" },
        y: { field: "layer" },
        theta: { field: "belief", scale: { range: [180, 0] } },
      },
    }),
    needle({
      length: 24, handleSize: 3, baseWidth: 6,
      channels: {
        x: { field: "g" },
        y: { field: "layer" },
        theta: {
          field: "belief",
          scale: { range: [180, 0] },
          edit: rotate({ pivot: "mark", fold: false, pick: "direct" }),
        },
        fill: { field: "g" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Full-circle dial

For a full 360° knob, set the `theta` range to `[-180, 180]` on the needle and on `axisRadial`. `rotate({ fold: false })` lets the needle travel the whole circle.

### Example: Quantitative dial

Rotate anywhere around the hub.

Try: **Drag** around the dial.

```javascript
const chart = Elicit({
  width: 280, height: 280,
  margins: { top: 20, right: 20, bottom: 20, left: 20 },
  axes: false,
  data: [{ n: 0.35 }],
  schema: { n: { type: "quantitative", domain: [0, 1] } },
  marks: [
    axisRadial({
      outerRadius: 95, ticks: 8,
      channels: { theta: { field: "n", scale: { range: [-180, 180] } } },
    }),
    needle({
      length: 80, fill: "#20555A",
      channels: {
        theta: {
          field: "n",
          scale: { range: [-180, 180] },
          edit: rotate({ pivot: "mark", fold: false, pick: "direct" }),
        },
      },
    }),
    text({
      fontSize: 18, format: ".0%",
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

## Gauge with a track

A [`track`](https://elicitjs.github.io/marks/track.md) draws a value as a length along a route, so a gauge's fill is a `track` on the needle's field. Give the track an arc about the pivot that spans the needle's `theta` range, and the end of the fill sits where the needle points. A second `track` with no `length` draws the whole route as the groove beneath it.

The span here is a 270° arc with a gap at the bottom: `225` (about 7 o'clock) round the top to `-45` (about 5 o'clock). The needle carries `rotate({ pivot: "mark", fold: false, pick: "direct" })`, and the fill re-derives as you drag.

### Example: Gauge

A needle and a track over one quantitative field. Drag the needle and the fill follows.

Try: **Drag** the needle around the arc.

```javascript
// A gauge: a needle and a track over one field.
// The route is a 270° arc about the plot's centre, from 225° (about 7 o'clock)
// round the top to -45° (about 5 o'clock). The needle's theta range is the same
// span, so the end of the track sits where the needle points.
const START = 225;
const END = -45;
// The plot is 212 x 196 px inside the margins, so its centre is (106, 98).
const cx = 106, cy = 98, r = 82;
const at = (deg) => {
  const a = (deg * Math.PI) / 180;
  return `${cx + r * Math.cos(a)} ${cy - r * Math.sin(a)}`;
};
const route = `M ${at(START)} A ${r} ${r} 0 1 1 ${at(END)}`;

const chart = Elicit({
  width: 260, height: 280,
  margins: { top: 40, right: 24, bottom: 44, left: 24 },
  axes: false,
  theme: { background: "#14283A", ink: "#94A5B3" },
  data: [{ level: 25 }],
  schema: { level: { type: "quantitative", domain: [0, 100] } },
  marks: [
    text({
      fontSize: 13, dy: -108,
      channels: {
        text: { value: "Gauge" },
        fill: { value: "#94A5B3" },
        textAnchor: { value: "middle" },
        lineAnchor: { value: "middle" },
      },
    }),
    // The groove: the whole route.
    track({
      path: route,
      channels: {
        stroke: { value: "#24425C" }, strokeWidth: { value: 12 },
      },
    }),
    // The value: as much of the route as `level` fills.
    track({
      path: route,
      channels: {
        length: { field: "level" },
        stroke: { value: "#50AEB7" }, strokeWidth: { value: 12 },
      },
    }),
    needle({
      length: 70, baseWidth: 4, tipWidth: 3, handleSize: 7,
      fill: "#D5DEE5", stroke: "#D5DEE5",
      channels: {
        theta: {
          field: "level",
          scale: { range: [START, END] },
          edit: rotate({ pivot: "mark", fold: false, pick: "direct" }),
        },
      },
    }),
    text({
      fontSize: 14, dy: 108,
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

A discrete `theta` field uses a point scale, so a drag snaps to the nearest category. `axisRadial({ bands: true })` draws the coloured bands.

### Example: Likelihood gauge

Seven ordered categories across a top-facing arc.

Try: **Drag** the needle across categories.

```javascript
const chart = Elicit({
  width: 360, height: 220,
  margins: { top: 40, right: 70, bottom: 20, left: 70 },
  axes: false,
  // Let the long band labels ("VERY LIKELY D" …) spill into the margin instead of
  // being clipped by the plot edge.
  overflow: "visible",
  data: [{ chance: "LEANING D" }],
  schema: {
    chance: {
      type: "ordinal",
      domain: ["VERY LIKELY D", "LIKELY D", "LEANING D", "TOSSUP",
               "LEANING R", "LIKELY R", "VERY LIKELY R"],
    },
  },
  marks: [
    axisRadial({
      outerRadius: 110, bands: true, bandWidth: 22,
      tickSize: 0, tickPadding: 18, fontSize: 8,
      channels: {
        theta: { field: "chance", scale: { range: [180, 0] } },
        // A 7-class diverging palette: D (left) blue, R (right) red.
        fill: { field: "chance", scale: { scheme: "dddiverging" } },
      },
    }),
    needle({
      length: 95, fill: "#EE7B5E",
      channels: {
        theta: {
          field: "chance",
          scale: { range: [180, 0] },
          edit: rotate({ pivot: "mark", fold: false, pick: "direct" }),
        },
      },
    }),
    text({
      fontSize: 14, dy: 32,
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

A quantitative `theta` field moves the needle smoothly across its span. Here `rep` is the chance a Republican wins: `0` points left, a sure Democratic win, and `1` points right. The coloured arc is an [`arc`](https://elicitjs.github.io/marks/arc.md) over a second table of thin, equal slices, each coloured by its place on the same span. `tickFormat` labels each side with its party.

### Example: Chance of winning

A Democrat-versus-Republican needle over a continuous 0–1 span, in steps of 1%.

Try: **Drag** the needle toward either party.

```javascript
// Chance of winning, read as one continuous needle: left is a sure Democratic
// win, right a sure Republican one. `rep` is the chance the Republican wins.
// The coloured arc is a pie over a second table of thin, equal slices, each
// coloured by where it sits on the same 0–1 span.
const SLICES = 180;
const pct = (v) => Math.round(Math.max(v, 1 - v) * 100);

const chart = Elicit({
  width: 360, height: 240,
  margins: { top: 50, right: 40, bottom: 10, left: 40 },
  axes: false,
  overflow: "visible",
  schema: {
    structure: "table",
    tables: {
      data: { rep: { type: "quantitative", domain: [0, 1] } },
      bands: {
        t: { type: "quantitative", domain: [0, 1] },
        w: { type: "quantitative" },
      },
    },
  },
  data: {
    data: [{ rep: 0.74 }],
    bands: Array.from({ length: SLICES }, (_, i) => ({ t: (i + 0.5) / SLICES, w: 1 })),
  },
  constraints: [snap({ step: 0.01 })],
  marks: [
    arc({
      table: "bands",
      outerRadius: 120, innerRadius: 84, start: 180, end: 0,
      channels: {
        theta: { field: "w" },
        fill: { field: "t", scale: { scheme: "rdbu", reverse: true } },
        stroke: { field: "t", scale: { scheme: "rdbu", reverse: true } },
      },
    }),
    axisRadial({
      outerRadius: 120, tickSize: 0, tickPadding: 10, fontSize: 10,
      tickValues: [0, 0.25, 0.5, 0.75, 1],
      tickFormat: (v) => (v === 0.5 ? "50%" : `${pct(v)}% ${v < 0.5 ? "D" : "R"}`),
      channels: { theta: { field: "rep", scale: { range: [180, 0] } } },
    }),
    needle({
      length: 112, baseWidth: 8, handleSize: 7,
      channels: {
        theta: {
          field: "rep",
          scale: { range: [180, 0] },
          edit: rotate({ pivot: "mark", fold: false, pick: "direct" }),
        },
      },
    }),
    text({
      fontSize: 15, dy: 30,
      format: (v) => (pct(v) === 50 ? "Tossup" : `${pct(v)}% chance ${v < 0.5 ? "Democrat" : "Republican"}`),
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
