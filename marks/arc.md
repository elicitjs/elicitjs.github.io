# Arc · Pie · Donut

> Source: https://elicitjs.github.io/marks/arc/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`arc` and `donut` draw **pie** and **donut** slices. Elicit.js stacks each row's magnitude, on the `theta` channel, and normalises the stack to a full circle or a partial arc. `edit.stack.edge()`, `edit.stack.cut()` and `edit.stack.merge()` reshape the slices and keep the total fixed. Bind `x` or `y` to a field to draw one donut per value, and bind `radius` to give each slice its own rim for a rose plot.

## API reference

### `arc(options) · donut(options)`

Import `plot` from `elicitjs`. `donut` calls `arc` with a default inner radius of 0.55 times the outer radius. `arc()` with no options draws a full pie.

JSON keyword: `plot.arc`, `plot.donut`

```ts
arc({ channels, outerRadius, innerRadius, padAngle, arc, start, end, handles, handleSize, handleColor, edits, id }) → Mark
donut(options) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `outerRadius` | `number` | `fits the slot` | Sets the outer radius in px for every donut. Without `outerRadius`, a `size` channel sets each donut’s radius. With neither, the radius fits the slot: 0.42 of a band cell, 0.14 of the smaller plot dimension for several donuts in a scatter, or 0.4 of it for a single donut. |
| `innerRadius` | `number` | `0` | Sets the inner radius. A value above 0 draws a donut. A value in `(0, 1]` sets a **ratio** of the outer radius, so a fitted or `size`-driven donut keeps its proportions. A value above 1 sets px, capped at 0.95 of the outer radius. `donut()` defaults `innerRadius` to 0.55 of the outer radius. |
| `padAngle` | `number` | `0` | Sets the gap between slices, in degrees. |
| `arc` | `'semi' \| 'full'` | `'full'` | Sets the angular span of the whole pie. `'semi'` draws the top half, from left to right. |
| `start / end` | `number` | `-180 / 180` | Set the span in degrees, measured counter-clockwise from 3 o’clock: 0° points right and 90° points up. The sign of the span sets the direction: `start: 90, end: -270` runs clockwise from 12 o’clock. When both are given, `start` and `end` override `arc`. |
| `edits` | `Edit \| Edit[]` |   | Takes the slice edits `edit.stack.cut()`, `edit.stack.edge()` and `edit.stack.merge()`. A stack edit draws a handle on each interior boundary, so *n* slices take *n* − 1 handles. The seam at the start of the span has no handle and stays fixed. |
| `handles` | `boolean \| 'hit'` | `true with a stack edit` | When `handles` is unset, the boundary dots draw once the arc has an `edit.stack.*` edit. `true` always draws the dots, as ink on a pie with no edit. `'hit'` keeps each boundary grabbable and draws no dot. `false` neither draws the dots nor lets the pointer grab a boundary. |
| `handleSize` | `number` | `5` | Sets the radius of each boundary handle, in px. |
| `handleColor` | `string` | `theme` | Sets the fill of the boundary handles. `handleColor` defaults to the theme’s `handle` colour. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `theta` | `magnitude field` | Sets each slice’s size in data units. Elicit.js divides each value by the sum over the donut’s rows. A negative or non-finite value draws no slice. `theta` is the polar position channel, as in Vega-Lite. `angle` rotates a mark in place, and `{ value }` sets a visual constant on any channel. `arc` reads `theta` without a scale, so the arc draws no radial axis and no legend for `theta`. |
| `stack` | `categorical \| ordinal field` | Optional. Names each slice and orders the slices by the field’s schema domain, or by first appearance when the schema declares no domain. Without `stack`, the slices follow data order. `edit.stack.cut()` writes the new slice’s category into the `stack` field, so a cut requires the channel. |
| `fill` | `ordinal \| const` | Sets each slice's colour. |
| `x / y` | `field \| const` | Place the donut’s centre. Bind a field to draw one donut per distinct value, in a band of the axis or at a scatter position. Unbound, `x` and `y` place one donut at the plot’s centre. |
| `size` | `field \| const` | Optional. Sets each donut’s outer radius through the size scale, for example from turnout. An explicit `outerRadius` overrides `size`. |
| `radius` | `linear \| sqrt` | Sets each slice’s outer radius, for a rose plot, through a radius scale whose range runs from `innerRadius` to `outerRadius`. `scale: 'sqrt'` makes a slice’s area grow with the value. `edit: move()` lets the reader drag a slice’s rim. `radius` overrides `size`. `axisRadial({ channel: 'radius' })` draws a key for the radius scale. |

Returns / emits: A **mark** that draws one filled `path` per row, and one handle per interior boundary when the arc has a stack edit.

## Pie

`arc` with no `innerRadius` draws a pie: the slices fill the whole circle from the centre.

### Example: Three party shares drawn as a pie

theta encodes share, so each party's slice takes its share of the total.

```javascript
const chart = Elicit({
  width: 300,
  height: 280,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [
    { party: "D", share: 48 },
    { party: "R", share: 45 },
    { party: "O", share: 7 },
  ],
  schema: {
    party: { type: "categorical" },
    share: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    arc({
      outerRadius: 100,
      channels: {
        theta: { field: "share" },
        fill: { field: "party" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Donut

`donut` draws the same slices around an inner hole, which leaves room for a label in the centre.

### Example: A donut with a label in its centre

The donut has no edit. A separate text mark draws the label in the centre.

```javascript
const chart = Elicit({
  width: 300,
  height: 280,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [
    { party: "D", share: 48, label: "48%" },
    { party: "R", share: 45, label: "" },
    { party: "O", share: 7, label: "" },
  ],
  schema: {
    party: { type: "categorical" },
    share: {
      type: "quantitative",
      domain: [0, 100],
    },
    label: { type: "categorical" },
  },
  marks: [
    donut({
      outerRadius: 100,
      innerRadius: 55,
      channels: {
        theta: { field: "share" },
        fill: { field: "party" },
      },
    }),
    text({
      fontSize: 22,
      channels: {
        text: { value: "100%" },
        textAnchor: { value: "middle" },
        lineAnchor: { value: "middle" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Editable slice boundaries

`edit.stack.edge()` draws a handle on every interior boundary, so *n* slices take *n* − 1 handles. The seam where the last slice meets the first sits at the start of the span and has no handle, so the pie keeps its orientation.

Dragging a boundary moves value between the two slices on either side of the boundary. One slice grows by the amount that the other slice loses, so the total stays the same.

### Example: A pie with a handle on each boundary

Each handle moves share between the two slices beside the handle. The other slices keep their values.

Try: **Drag** a dot on a slice boundary. The two slices beside the dot change size.

```javascript
const chart = Elicit({
  width: 300,
  height: 280,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [
    { party: "D", share: 40 },
    { party: "R", share: 35 },
    { party: "O", share: 25 },
  ],
  schema: {
    party: { type: "categorical" },
    share: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    arc({
      outerRadius: 100,
      edits: [edit.stack.edge()],
      channels: {
        theta: { field: "share" },
        fill: { field: "party" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: A donut with four slices and three handles

The four slices take three boundary handles, and handleSize sets each handle's radius to 6 px.

Try: **Drag** a handle. The two slices beside the handle change size, and the total stays at 100.

```javascript
const chart = Elicit({
  width: 300,
  height: 280,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [
    { cat: "A", v: 20 },
    { cat: "B", v: 20 },
    { cat: "C", v: 20 },
    { cat: "D", v: 40 },
  ],
  schema: {
    cat: { type: "categorical" },
    v: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    donut({
      outerRadius: 100,
      innerRadius: 50,
      edits: [edit.stack.edge()],
      handleSize: 6,
      channels: {
        theta: { field: "v" },
        fill: {
          field: "cat",
          scale: { scheme: "dd" },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Cutting and merging slices

A pie divides one total among its rows, as a stacked `bar` does along an axis. The same three edits apply to both marks:

- `edit.stack.cut()`: **click** inside a slice to divide the slice in two at the pointer's angle.
- `edit.stack.edge()`: **drag** a boundary to move value across the boundary.
- `edit.stack.merge()`: **double-click** a boundary to fuse the two slices beside the boundary into one.

All three edits keep the pie's total. Each edit's `pick` defaults to `"direct"`, which takes the slice or boundary under the pointer. With `pick: "nearest"`, the edit takes the slice or boundary closest to the pointer, within `threshold` px, which defaults to 40.

`edit.stack.cut()` requires a `stack` channel. The cut writes the new slice's category into the `stack` field, taking an unused value from the field's schema domain, so the reader types nothing. A pie always stacks its rows, so on `arc` the `stack` channel names the slices and orders the slices by the field's domain. Without a `stack` channel, the slices follow data order.

With a closed domain, each cut takes a value that the pie does not use yet, and Elicit.js rejects the cut once every value is in use. With `open: true` on the schema field, each cut adds a new value to the domain. See [Slicing a stack](https://elicitjs.github.io/marks/bar.md#slice) for the same edits on a bar.

### Example: A pie that starts as one slice and takes cuts

The pie starts as one full circle. The category domain declares five values, so the pie takes four cuts.

Try: **Click** inside a slice to cut the slice, **drag** a boundary to move share, or **double-click** a boundary to merge two slices.

```javascript
const chart = Elicit({
  width: 300,
  height: 300,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [{ category: "housing", share: 100 }],
  schema: {
    category: {
      type: "categorical",
      domain: [
        "housing",
        "food",
        "transport",
        "savings",
        "other",
      ],
    },
    share: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  legends: true,
  marks: [
    arc({
      outerRadius: 100,
      channels: {
        theta: { field: "share" },
        stack: { field: "category" },
        fill: { field: "category" },
      },
      edits: [
        edit.stack.cut(),
        edit.stack.edge(),
        edit.stack.merge(),
      ],
    }),
  ],
});
mount(chart.dom());
```

## A grid of donuts

Bind `x`, `y` or both to a field, and Elicit.js draws one donut at each distinct position, called a **slot**. The rows at a slot are the slices of the slot's donut, so the encoding groups the rows. A `size` channel sets each donut's outer radius separately, and `outerRadius` sets one radius for every donut. With neither, the radius fits the slot.

In this example, `x: { field: 'state' }` draws on a band axis, so `IL`, `NY` and `NC` each take a donut of the party shares in that state. A boundary drag moves share inside one state, and the other states keep their shares.

### Example: A donut of party shares for each state

x places one donut in each band of the state axis. A boundary drag moves share between parties within one state.

Try: **Drag** a boundary in one state. Only that state’s shares change.

```javascript
const chart = Elicit({
  width: 520,
  height: 260,
  margins: {
    top: 20,
    right: 20,
    bottom: 30,
    left: 20,
  },
  data: [
    { state: "IL", party: "D", share: 55 },
    { state: "IL", party: "R", share: 38 },
    { state: "IL", party: "O", share: 7 },
    { state: "NY", party: "D", share: 60 },
    { state: "NY", party: "R", share: 33 },
    { state: "NY", party: "O", share: 7 },
    { state: "NC", party: "D", share: 47 },
    { state: "NC", party: "R", share: 48 },
    { state: "NC", party: "O", share: 5 },
  ],
  schema: {
    party: { type: "categorical" },
    share: {
      type: "quantitative",
      domain: [0, 100],
    },
    state: {
      type: "categorical",
      domain: ["IL", "NY", "NC"],
    },
  },
  marks: [
    donut({
      edits: [edit.stack.edge()],
      handleSize: 6,
      channels: {
        // x is a band axis, so each state gets one
        // donut.
        x: { field: "state" },
        // theta encodes each party's share within its
        // state.
        theta: { field: "share" },
        fill: { field: "party" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Rose plots (radius)

The `radius` channel gives each slice its own outer radius, between `innerRadius` and `outerRadius`, for a rose or radial plot. `theta` still sets each slice's angular width. `theta: { value: 1 }` gives every slice the same width, so only the rim encodes the value. With no `outerRadius`, the radius scale's range ends at 40% of the smaller plot dimension.

With `scale: 'sqrt'`, a slice's area grows with its value. With the default linear scale, the slice's radius grows with the value. Put `edit: move()` on the channel to drag a slice's rim in or out. `axisRadial({ channel: 'radius' })` draws concentric rings as a key for the radius scale.

### Example: A rose plot with a draggable rim on each slice

radius encodes speed on a sqrt scale and takes a move edit. theta: { value: 1 } gives the eight slices equal widths.

Try: **Drag** a slice's rim outward or inward to change its speed.

```javascript
const chart = Elicit({
  width: 320,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  data: [
    { dir: "N", speed: 12 },
    { dir: "NE", speed: 8 },
    { dir: "E", speed: 5 },
    { dir: "SE", speed: 9 },
    { dir: "S", speed: 18 },
    { dir: "SW", speed: 24 },
    { dir: "W", speed: 15 },
    { dir: "NW", speed: 10 },
  ],
  schema: {
    dir: { type: "categorical" },
    speed: {
      type: "quantitative",
      domain: [0, 30],
    },
  },
  elements: [
    axisRadial({
      channel: "radius",
      ticks: 3,
    }),
  ],
  marks: [
    arc({
      innerRadius: 12,
      outerRadius: 120,
      padAngle: 2,
      // The span runs clockwise and centres the N slice
      // at the top.
      start: 112.5,
      end: -247.5,
      fill: "#1B3F60",
      fillOpacity: 0.85,
      channels: {
        // Every slice takes the same width, so only the
        // radius encodes the value.
        theta: { value: 1 },
        // A sqrt scale makes a slice's area grow with
        // the value.
        radius: {
          field: "speed",
          scale: "sqrt",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

When both `radius` and `size` are bound, `radius` wins and Elicit.js warns that it ignores `size`. On a grid of donuts, every slot uses the extent of a single ring, and Elicit.js warns.
