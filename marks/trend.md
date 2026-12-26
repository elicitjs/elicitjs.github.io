# Trend + Band

> Source: https://elicitjs.github.io/marks/trend/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`trend` elicits a **parametric line** from one row `{ intercept, slope }`, drawn as `y = intercept + slope·x` across the plot. An intercept handle at `anchor`, which defaults to `x = 0`, moves the line up and down. A slope grip at each end turns the line about the anchor. `trendBand` draws the uncertainty around the line: a range on the intercept, a range on the slope, and every line between the two ranges.

## API reference

### `trend(options)`

Import `plot` from `elicitjs`. `trend` draws a parametric line from one row. The line takes no pointer events. Each handle draws a circle that the edit on the handle’s parameter claims.

JSON keyword: `plot.trend`

```ts
trend({ channels, anchor, grip, probe, handles, handleSize, handleColor, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `anchor` | `number` | `0 (if in x domain), else the first domain end` | Sets the x position of the intercept handle, which is also the pivot that a slope drag turns the line about. At 0, the handle sits on the y-intercept. When the line lies outside the plot at that x, the handle sits on the line's nearest point inside the plot, and the line turns about that point. |
| `grip` | `"end" \| "probe"` | `"end"` | Sets where the slope grips sit. `"end"` puts a grip on each end of the drawn line. `"probe"` puts one grip at `x = probe`, or on the line’s nearest point in the plot when the line leaves the plot before that column. With either value, a drag turns the line through the pointer, so a drag reaches any slope. Elicit.js leaves out an end grip that would sit on the intercept handle. |
| `probe` | `number` | `the other x-domain end` | Sets the x column of the slope grip, under `grip: "probe"` only. Setting `probe` under the default grip triggers a warning. |
| `handles` | `boolean \| "hit"` | `true with an edit` | When `handles` is unset, each grip draws where an edit reaches the row. `true` always draws the grips, as ink on a trend with no edit. Set `false` when a plane edit drives the line. `"hit"` keeps the grips grabbable and draws nothing. |
| `handleSize` | `number` | `5` | Sets the radius of each handle circle, in px. |
| `handleColor` | `string` | `the mark's fill` | Sets the fill of each handle circle. Without `handleColor`, the handles take the mark’s `fill`. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x, y` | `field` | Name the plot’s axes, not columns of the row. Declare the domains of `x` and `y` in the schema. |
| `intercept` | `field \| datum` | Sets the line’s value at `x = 0`. Elicit.js reads `intercept` without a scale, in its own units, and draws the value through the y scale. |
| `slope` | `field \| datum` | Sets the line’s slope, in y units per x unit, read without a scale. Pin either parameter with `{ datum: 0 }`, and no edit writes the parameter. |

Returns / emits: A **mark** that draws the `line` from edge to edge of the plot, plus handle `circle`s tagged `intercept` or `slope`: one at the anchor, and one at each end of the line under the default grip. When the chart leaves `axes` unset, the axes cross at the origin. Set `axes: { origin: true | false }` to choose the frame.

### `trendBand(options)`

Import `plot` from `elicitjs`. `trendBand` draws the uncertainty around a parametric line: every line that the row’s ranges allow. `render` draws the family as one envelope, a stack of nested envelopes, or a fan of sampled lines. `trendBand` adds no edits by itself: put each edit on a channel of the band or of the line.

JSON keyword: `plot.trendBand`

```ts
trendBand({ channels, render, levels, samples, seed, sigma, distribution, anchor, grip, probe, handles, handleSize, handleColor, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `render` | `"region" \| "gradient" \| "samples"` | `"region"` | `"region"` draws one exact envelope polygon. `"gradient"` stacks nested envelopes, so the ink darkens toward the line. `"samples"` draws individual lines sampled from the family. |
| `levels` | `number` | `5` | Sets the number of nested envelopes, under `render: "gradient"` only. The opacities of the envelopes compound to `fillOpacity` at the centre. |
| `samples` | `number` | `60` | Sets the number of lines drawn from the family, under `render: "samples"` only. |
| `seed` | `number` | `7` | Seeds the random draws under `render: "samples"`, so the fan keeps the same lines on every render. |
| `distribution` | `"normal" \| "uniform"` | `"normal"` | Sets how `render: "samples"` draws lines. `"normal"` places the bounds `sigma` standard deviations from the line. `"uniform"` draws every line between the bounds with equal likelihood. |
| `sigma` | `number` | `1.96` | Sets the band’s half-width in standard deviations, under `distribution: "normal"`. At the default 1.96, about 95% of the sampled lines fall inside the band. |
| `grip` | `"end" \| "probe"` | `"end"` | Takes the same values as on `trend`. `"end"` puts the `slopeSpread` grips on the ends of the band’s upper edge. `"probe"` puts one grip at `x = probe` on that edge. |
| `handles` | `boolean \| "hit"` | `true with an edit` | Draws a grip for each spread on the band’s upper edge: the `interceptSpread` grip at the anchor, and the `slopeSpread` grips where `grip` places them. A grip whose point lies outside the plot sits on the edge’s nearest point inside the plot. When `handles` is unset, the grips draw when the band has an edit. `false` hides the grips, and `"hit"` keeps the grips grabbable and draws nothing. |
| `handleSize` | `number` | `5` | Sets the radius of each handle circle, in px. |
| `handleColor` | `string` | `theme` | Sets the fill of each handle circle. Without `handleColor`, the handles take the band’s `fill`. |
| `fillOpacity` | `number` | `0.18` | Sets the opacity of the filled envelope under `"region"` and `"gradient"`. `"gradient"` divides the opacity across `levels`, so the stack compounds back to `fillOpacity` at the centre. |
| `strokeOpacity` | `number` | `0.15` | Sets the opacity of each line in the fan under `"samples"`. Raising `samples` darkens the overlap, and lowering `strokeOpacity` lightens the fan. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x, y, intercept, slope` |   | Take the same meaning as on `trend`: the axes, and the line that the band surrounds. |
| `interceptSpread, slopeSpread` | `field` | Set the half-widths of symmetric ranges, in each field’s own units. A spread edit writes a half-width from one pointer position. |
| `intercept1 / intercept2, slope1 / slope2` | `field` | Set asymmetric ranges by their ends, with the same `1`/`2` suffixes that `area` and `rect` use. When both forms are declared, the ends win. |

Returns / emits: A **mark** that draws one `path` under `"region"`, `levels` paths under `"gradient"`, or `samples` `line`s under `"samples"`. Elicit.js paints the band in the background layer and gives the band no pointer events. The mark also draws the spread handles when `handles` calls for them.

### `edit.trend.*`

The edits for `trend` and `trendBand`. Each edit converts the pointer back into data values through the `x` and `y` scales, solves for the edit’s parameter, and writes the column that the parameter’s channel names. `edit.trend.slope()` also rewrites `intercept`, so the line keeps its value at the pivot. A pinned parameter keeps its constant.

JSON keyword: `edit.trend.intercept`, `edit.trend.slope`, `edit.trend.interceptSpread`, `edit.trend.slopeSpread`

```ts
edit.trend.intercept({ anchor, ...EditOptions }) → Edit
edit.trend.slope({ anchor, ...EditOptions }) → Edit
edit.trend.interceptSpread({ anchor, ...EditOptions }) → Edit
edit.trend.slopeSpread({ anchor, ...EditOptions }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `anchor` | `number` | `where the mark draws its intercept handle` | Sets the pivot: the x at which a slope drag holds the line’s value, and at which an intercept drag puts the line under the pointer. `edit.trend.slope()` and `edit.trend.slopeSpread()` measure at the pointer’s own x, so the line or the band’s edge passes through the pointer. |

Returns / emits: An **Edit** with `scope: "trend"` that claims the handle tagged with the edit’s own channel. `trend()` adds no edits by itself: declare each edit on its channel, with a stage, a renamed column or a plane pick as needed.

## Naming the axes with x and y

A trend's `x` and `y` channels name the plot's **axes**, not columns of the trend's row. Declare the domains of `x` and `y` in the schema. Domains that span both sides of zero put the intercept handle in the middle of the frame.

When `axes` is unset, a chart with a trend crosses its axes at the origin. Set `axes: { origin: true | false }` to choose the frame yourself. `origin: false` draws the ordinary frame on the left and bottom edges. See [Axis, Grid & Rule](https://elicitjs.github.io/marks/axes.md#global).

## Setting a trend through its parameters

A trend line is **parametric**: `intercept` and `slope` set the line's position. A click gives an `x` and a `y`, and neither converts into an intercept or a slope. A plane `create` on a trend mints a row only when `create`'s `defaults` or a schema `default` sets both the `intercept` field and the `slope` field. The new row draws a second line from those values. The new row also holds the pointer's position in columns named `x` and `y`. When either field has no seeded value, Elicit.js warns with `edit-never-fires`, and a click mints no row. See the [create matrix](https://elicitjs.github.io/editing/existence.md#what-can-create). Set a trend by editing its parameters.

## Adding edits to a trend

`trend()` with no edit draws the line without handles and writes nothing. Like every mark, a trend writes only through an `edit` that names the column a gesture sets: `edit.trend.intercept()` on the `intercept` channel, and `edit.trend.slope()` on the `slope` channel. Set a stage on the edit, as on any other edit: `edit.trend.slope({ stage: 1 })`.

### Example: A trend line drawn without edits

The trend has no edit, so the line draws without handles and the row keeps its values.

Try: **Drag** the line. The row keeps its values.

```javascript
const chart = Elicit({
  width: 360,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  schema: {
    x: {
      type: "quantitative",
      domain: [-10, 10],
    },
    y: {
      type: "quantitative",
      domain: [-10, 10],
    },
    intercept: { type: "quantitative" },
    slope: { type: "quantitative" },
  },
  data: [{ intercept: 2, slope: 0.5 }],
  marks: [
    // The trend has no edit, so the line draws without
    // handles and no gesture changes the row.
    trend({
      channels: {
        intercept: { field: "intercept" },
        slope: { field: "slope" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Setting the intercept, then the slope

In stage 0, drag the intercept handle to set the line's level. In stage 1, drag either end grip to set the slope, which turns the line about the anchor.

`intercept` and `slope` are channels, and they default to the columns `intercept` and `slope`. Rename a parameter's column with `channels: { slope: { field: "r" } }`, or pin a parameter to a constant with `{ datum }`. Elicit.js reads both parameters without a scale, in their own units, and draws the line through the `x` and `y` scales.

### Example: A trend line set in two stages

The axes cross at the origin because the chart leaves axes unset. The line runs from edge to edge of the plot.

Try: **Drag** the centre dot to set the intercept, press **Next**, then **drag** an end dot to set the slope.

```javascript
const chart = Elicit({
  width: 360,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  schema: {
    x: {
      type: "quantitative",
      domain: [-10, 10],
    },
    y: {
      type: "quantitative",
      domain: [-10, 10],
    },
    intercept: { type: "quantitative" },
    slope: { type: "quantitative" },
  },
  data: [{ intercept: 0, slope: 0.6 }],
  marks: [
    // Each edit sets its own stage: the intercept
    // handle is active in stage 0, and the slope grips
    // are active in stage 1.
    trend({
      channels: {
        intercept: {
          field: "intercept",
          edit: edit.trend.intercept({ stage: 0 }),
        },
        slope: {
          field: "slope",
          edit: edit.trend.slope({ stage: 1 }),
        },
      },
    }),
  ],
});
mount(chart.dom());
const btn = document.createElement("button");
btn.textContent = "Next: set the slope";
btn.style.marginTop = "8px";
btn.onclick = () => {
  chart.nextStage();
  btn.disabled = true;
};
mount(btn);
```

### Example: A trend line with both handles active at once

The edits set no stage, so both handles stay active in every stage.

```javascript
const chart = Elicit({
  width: 360,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  schema: {
    x: {
      type: "quantitative",
      domain: [-10, 10],
    },
    y: {
      type: "quantitative",
      domain: [-10, 10],
    },
    intercept: { type: "quantitative" },
    slope: { type: "quantitative" },
  },
  data: [{ intercept: 2, slope: 0.5 }],
  marks: [
    // The edits set no stage, so both handles stay
    // active. Each edit claims its own handle, so a
    // drag on one handle leaves the other parameter as
    // it was.
    trend({
      channels: {
        intercept: {
          field: "intercept",
          edit: edit.trend.intercept(),
        },
        slope: {
          field: "slope",
          edit: edit.trend.slope(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

`axes` moves only the axis lines. `anchor` and `probe` place the handles. `anchor` defaults to 0 when 0 lies in the x domain, and to the domain's start otherwise. On an x domain that starts at 0 or above, the intercept handle therefore sits on a y-axis drawn at the left edge. Add `grip: "probe"` for a single slope handle at the domain's far end.

### Example: A trend in a frame on the left and bottom edges

axes: { origin: false } draws the frame on the left and bottom edges, and the x domain starts at 0. The intercept handle sits on the y-axis, and grip: "probe" puts the single slope handle on the right edge.

```javascript
const chart = Elicit({
  width: 360,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  // A chart with a trend and no `axes` crosses its axes
  // at the origin. `origin: false` draws the axes on
  // the left and bottom edges instead.
  axes: { origin: false },
  schema: {
    // The x domain starts at 0, so the default anchor
    // at 0 puts the intercept handle on the y-axis at
    // the left edge.
    x: {
      type: "quantitative",
      domain: [0, 20],
    },
    y: {
      type: "quantitative",
      domain: [0, 20],
    },
    intercept: { type: "quantitative" },
    slope: { type: "quantitative" },
  },
  data: [{ intercept: 2, slope: 0.5 }],
  marks: [
    trend({
      // `grip: "probe"` puts one slope handle at the
      // far end of the x domain, or where the line
      // leaves the plot first. A drag turns the line
      // about the intercept handle through the pointer.
      grip: "probe",
      channels: {
        intercept: {
          field: "intercept",
          edit: edit.trend.intercept(),
        },
        slope: {
          field: "slope",
          edit: edit.trend.slope(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Rotating the line

The slope grips sit on the ends of the line. Dragging a grip turns the line through the pointer, so the line can rotate a full turn: drag an end up and over the anchor, and the line swings past vertical and down the other side. Both ends carry the same edit, and Elicit.js keeps each end inside the plot at every angle. When an end would sit on the intercept handle, Elicit.js leaves that grip out, and the other end turns the line.

Elicit.js keeps every handle inside the plot. When the line leaves the plot before reaching the anchor, the intercept handle sits on the line's nearest point inside the plot, and the line turns about that point. Dragging that intercept handle puts the line under the pointer at the handle's x.

A vertical line has no finite slope. While the pointer is within 1 px of the intercept handle's column, the slope edit leaves the line unchanged, and `slope` grows without bound as the pointer nears that column. Bound `slope` with a `clamp` on its column, as for any field.

`grip: "probe"` puts a single grip at `x = probe` instead. When the line leaves the plot before that column, the grip sits where the line leaves the plot. Dragging the probe grip turns the line through the pointer, as the end grips do, so the probe grip reaches any slope.

### Example: A trend line that swings past vertical

Both edits are active, and a clamp keeps slope between −20 and 20.

Try: **Drag** an end dot up and across the middle of the plot. The line keeps turning past vertical.

```javascript
const chart = Elicit({
  width: 340,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 40,
  },
  schema: {
    x: {
      type: "quantitative",
      domain: [-10, 10],
    },
    y: {
      type: "quantitative",
      domain: [-10, 10],
    },
    intercept: { type: "quantitative" },
    slope: { type: "quantitative" },
  },
  data: [{ intercept: 0, slope: 0.6 }],
  // The slope grows without bound as the line nears
  // vertical, so a `clamp` bounds the `slope` column.
  constraints: [
    clamp({
      field: "slope",
      min: -20,
      max: 20,
    }),
  ],
  marks: [
    trend({
      channels: {
        intercept: {
          field: "intercept",
          edit: edit.trend.intercept(),
        },
        slope: {
          field: "slope",
          edit: edit.trend.slope(),
        },
      },
    }),
  ],
});
mount(chart.dom());
const out = document.createElement("div");
out.style.cssText =
  "font:12px ui-monospace,monospace;margin-top:6px";
const show = () => {
  const d = chart.getData()[0] || {};
  out.textContent =
    "intercept " +
    d.intercept.toFixed(2) +
    "   slope " +
    d.slope.toFixed(2);
};
chart.on("change", show);
show();
mount(out);
```

## The band around the line

`trendBand` takes the same two parameters, plus a **spread** on each: `interceptSpread` and `slopeSpread`, as half-widths in the field’s own units. `trendBand` draws every line that the two ranges allow. The envelope is exact and piecewise linear, with one kink at `x = 0`, where only the intercept range sets the width. On a log or pow axis, the band and its sampled lines bend with the line.

`trend` and `trendBand` draw the same row. Put a plane or probe edit on the band or on the line, but not on both, because an edit on both runs twice per gesture. The band's spread channels take `edit.trend.interceptSpread()` and `edit.trend.slopeSpread()`, as the second example below shows.

### Example: A band around the line

The band draws every line whose intercept lies within aSd of intercept and whose slope lies within bSd of slope.

```javascript
const chart = Elicit({
  width: 360,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  axes: { origin: false },
  schema: {
    x: {
      type: "quantitative",
      domain: [-10, 10],
    },
    y: {
      type: "quantitative",
      domain: [-10, 10],
    },
    // The schema declares the four columns that the
    // chart elicits.
    intercept: { type: "quantitative" },
    slope: { type: "quantitative" },
    aSd: { type: "quantitative" },
    bSd: { type: "quantitative" },
  },
  data: [
    { intercept: 1, slope: 0.4, aSd: 1.5, bSd: 0.25 },
  ],
  marks: [
    trendBand({
      fill: "#50AEB7",
      channels: {
        interceptSpread: { field: "aSd" },
        slopeSpread: { field: "bSd" },
      },
    }),
    // The edits sit on the line. The band re-derives
    // from the same row, so the band follows the line
    // without an edit of its own.
    trend({
      stroke: "#50AEB7",
      channels: {
        intercept: {
          field: "intercept",
          edit: edit.trend.intercept(),
        },
        slope: {
          field: "slope",
          edit: edit.trend.slope(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

For an asymmetric band, name the ends instead: `intercept1`/`intercept2` and `slope1`/`slope2`, with the same `1`/`2` suffixes that [`area`](https://elicitjs.github.io/marks/area.md#band) and `rect` use. When both forms are declared, the ends win over the spread. Pair the ends with an `ordering` constraint to keep each pair in order.

### Example: Editing the band

The spread edits draw a handle for each spread on the band's upper edge. The intercept spread's handle sits at the anchor, and the slope spread's handles sit on the ends of the edge.

Try: **Drag** a band handle to widen or narrow the band, then **drag** the line's own handles beneath the band.

```javascript
const chart = Elicit({
  width: 360,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  axes: { origin: false },
  schema: {
    x: {
      type: "quantitative",
      domain: [-10, 10],
    },
    y: {
      type: "quantitative",
      domain: [-10, 10],
    },
    intercept: { type: "quantitative" },
    slope: { type: "quantitative" },
    aSd: { type: "quantitative" },
    bSd: { type: "quantitative" },
  },
  data: [
    { intercept: 1, slope: 0.4, aSd: 2, bSd: 0.3 },
  ],
  marks: [
    // The spread edits sit on the band's channels, so
    // the band draws a handle for each spread.
    trendBand({
      fill: "#8A78C0",
      channels: {
        interceptSpread: {
          field: "aSd",
          edit: edit.trend.interceptSpread(),
        },
        slopeSpread: {
          field: "bSd",
          edit: edit.trend.slopeSpread(),
        },
      },
    }),
    trend({
      stroke: "#8A78C0",
      channels: {
        intercept: {
          field: "intercept",
          edit: edit.trend.intercept(),
        },
        slope: {
          field: "slope",
          edit: edit.trend.slope(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Drawing the band three ways

`render` sets how `trendBand` draws the family of lines:

- `region`, the default, draws one polygon: the exact envelope.
- `gradient` stacks `levels` nested envelopes, so the ink darkens toward the line.
- `samples` draws individual lines sampled from the family.

`distribution` sets how `samples` draws lines. With `normal`, the default, the band's bounds sit `sigma` standard deviations from the line, so about 95% of the sampled lines fall inside the band at the default `sigma: 1.96`. With `uniform`, every line in the range is equally likely.

`region` and `gradient` take `fillOpacity`, which defaults to `0.18`. `samples` applies `strokeOpacity`, which defaults to `0.15`, to each line, so the fan darkens as you raise `samples`. Lower `strokeOpacity` to lighten the fan.

### Example: One band drawn as a region, a gradient and samples

Three charts draw the same row, and each chart sets a different render.

```javascript
const belief = [
  { intercept: 1, slope: 0.4, aSd: 1.5, bSd: 0.25 },
];
const spreads = {
  interceptSpread: { field: "aSd" },
  slopeSpread: { field: "bSd" },
};
const lineParams = {
  intercept: {
    field: "intercept",
    edit: edit.trend.intercept(),
  },
  slope: {
    field: "slope",
    edit: edit.trend.slope(),
  },
};

for (const render of [
  "region",
  "gradient",
  "samples",
]) {
  mount(
    Elicit({
      width: 200,
      height: 170,
      margins: {
        top: 10,
        right: 10,
        bottom: 22,
        left: 26,
      },
      axes: { origin: false },
      schema: {
        x: {
          type: "quantitative",
          domain: [-10, 10],
        },
        y: {
          type: "quantitative",
          domain: [-10, 10],
        },
        intercept: { type: "quantitative" },
        slope: { type: "quantitative" },
        aSd: { type: "quantitative" },
        bSd: { type: "quantitative" },
      },
      data: belief,
      marks: [
        trendBand({
          render,
          levels: 6,
          samples: 80,
          fill: "#1B3F60",
          stroke: "#1B3F60",
          channels: spreads,
        }),
        // The three charts draw the same row, so each
        // chart takes the same edits.
        trend({
          stroke: "#1B3F60",
          channels: lineParams,
        }),
      ],
    }).dom(),
  );
}
```

## Eliciting a correlation with a pinned trend

To elicit a correlation, pin the intercept at the origin and limit the slope to `[-1, 1]`. The constant channel `intercept: { datum: 0 }` pins the intercept: the channel names no column, so no edit writes the intercept. A `clamp` on the slope's column limits the slope.

In stage 0, the reader aims the line. Under the [`probe`](https://elicitjs.github.io/editing/probe.md) pick, the line turns about the origin to pass through the pointer, and a click commits the slope and advances to stage 1. In stage 1, the reader opens the band: `slopeSpread` takes the difference in slope between the line through the pointer and the committed line, so the edge of the fan sits under the pointer.

Both axes span `[-1, 1]` over a square plot, so the line's angle on screen matches its slope: `r = 1` draws at 45°. [`widgets.lineCone`](https://elicitjs.github.io/widgets.md#linecone) builds the same interface in one call.

### Example: A correlation line and cone built from trend and trendBand

The first click commits the line's slope, and the second click commits the cone's spread.

Try: **Move** the pointer and **click** to set the line, then **move** and **click** again to set the cone.

```javascript
const chart = Elicit({
  width: 300,
  height: 300,
  margins: {
    top: 14,
    right: 14,
    bottom: 14,
    left: 14,
  },
  axes: false,
  schema: {
    // Both axes take the same standardized domain, so a
    // slope of 1 draws at 45°.
    x: {
      type: "quantitative",
      domain: [-1, 1],
    },
    y: {
      type: "quantitative",
      domain: [-1, 1],
    },
    r: {
      type: "quantitative",
      domain: [-1, 1],
      default: 0,
    },
    spread: {
      type: "quantitative",
      domain: [0, 1],
      default: 0,
    },
  },
  data: [{ r: 0, spread: 0 }],
  // The clamps keep `r` in [-1, 1] and `spread` in [0,
  // 1], which makes the trend a correlation.
  constraints: [
    clamp({
      field: "r",
      min: -1,
      max: 1,
    }),
    clamp({
      field: "spread",
      min: 0,
      max: 1,
    }),
  ],
  marks: [
    trendBand({
      render: "samples",
      samples: 80,
      channels: {
        // `{ datum: 0 }` pins the intercept at the
        // origin.
        intercept: { datum: 0 },
        slope: { field: "r" },
        slopeSpread: { field: "spread" },
      },
    }),
    trend({
      handles: false,
      stroke: "#F2B94B",
      strokeWidth: 5,
      channels: {
        intercept: { datum: 0 },
        slope: {
          field: "r",
          edit: edit.trend.slope({
            pick: "probe",
            stage: 0,
          }),
        },
        slopeSpread: {
          field: "spread",
          edit: edit.trend.slopeSpread({
            pick: "probe",
            stage: 1,
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
const out = document.createElement("div");
out.style.cssText =
  "font:12px ui-monospace,monospace;margin-top:6px";
const show = () => {
  const d = chart.getData()[0] || {};
  out.textContent =
    "stage " +
    chart.getStage() +
    "  ·  r=" +
    (d.r ?? 0).toFixed(2) +
    "  spread=" +
    (d.spread ?? 0).toFixed(2);
};
chart.on("change", show);
chart.on("stage", show);
show();
mount(out);
```
