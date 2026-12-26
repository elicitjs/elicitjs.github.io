# Track

> Source: https://elicitjs.github.io/marks/track/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`track()` draws a value as a length along a route, as a bar that wraps, coils or curls round a circle. The `path` option sets the route as an SVG path. The `length` channel sets how much of the route the bar covers, and `move()` on `length` drags the end of the bar along the route.

## API reference

### `track(options)`

Draws a value as a length along a route. The `path` option sets the route, and the `length` channel sets the fraction of the route that the bar covers. Each row draws its whole route as an invisible grab area, then draws its bar.

JSON keyword: `plot.track`

```ts
track({ path, join, channels, edits, id, table, tip }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `string \| (d, i, data) => string` |   | The route: an SVG path, or a function of the row that returns one. Each `M` starts a lane, and only lanes hold value. The path takes plot pixels, or unit form when `x`, `y` or `size` is bound. A path that Elicit.js can’t read draws nothing and logs a warning. |
| `join` | `'round' \| 'straight' \| 'none'` | `'none'` | What `track` draws between one lane and the next. A join holds no value. `'round'` draws a curve that leaves along one lane and arrives along the next. |
| `channels` | `object` | `{}` | The channel map. See **Channels**. |
| `edits` | `Edit[]` |   | Edits on the whole mark. `move()` on `length` moves the end of the bar along the route as far as the pressed point travels. `mode: "absolute"` puts the end at the pointer. `slide()` adds to the value as you drag along one axis. |
| `stroke, strokeWidth, opacity, …` | `style` | `stroke: theme ink, strokeWidth: 2` | Shorthands for constant channels. track draws the bar as a stroke, and a fill channel logs a warning and draws nothing. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `length` | `linear` | How much of the route the bar covers. The scale’s range is `[0, 1]`, so the schema’s domain spans the whole route. Without `length`, the bar covers the whole route. A row with no value draws no bar, and the row’s route still takes a grab. Put `move()` on `length` to drag the bar. |
| `x / y` | `linear \| point` | The centre of a unit-form path. Binding `x` or `y` places the path. |
| `size` | `linear` | The radius of the box that a unit-form path fits, in px. Defaults to 6. |
| `angle` | `linear` | The rotation of a unit-form path, in degrees counter-clockwise from east. |
| `stroke / strokeWidth / strokeDash / opacity` | `const \| field` | The bar's paint. |

## A route for every row

The `length` scale converts the schema's domain to the whole route: the domain's maximum draws the whole route, and the domain's midpoint draws half the route. Each row draws a fraction of its own route, so two rows compare by length only when their routes have the same length.

`path` takes coordinates in plot pixels. A function of the row, `(d, i, data) => string`, gives each row its own route. When `x`, `y` or `size` is bound, Elicit.js reads the path in unit form and places the path as [`shape`](https://elicitjs.github.io/marks/shape.md) does: centred at `x` and `y`, fitted to a box of radius `size` and turned by `angle`. One path then draws a route for every row. On a path in plot pixels, an `angle` channel logs a warning and turns nothing.

`move()` on `length` drags the bar along its route. The point you press follows the pointer along the route, and the end of the bar moves the same distance. A press alone leaves the value unchanged. The drag follows the stretch of route under the pointer, even where another part of the route passes close by. To carry a bar onto its next lane, drag round the turn. To empty or fill a bar, keep dragging past the end of the route. A press anywhere on the route grabs the bar, even where no bar is drawn, so a bar at zero can still be grabbed.

`move({ mode: "absolute" })` instead puts the end of the bar at the point of the route nearest the pointer, so a press moves the end to the pointer. During the drag, the end follows the route from its last position. `slide()` on `length` adds to the value as you drag along one axis.

`guide: { track: true }` on the edit draws the whole route faintly beneath the bar, in the bar's own colour, so a reader sees where the bar can go. The route guide is off by default, and `guide: true` leaves the route guide off. `track: { color, width, opacity, dash }` restyles the route guide.

With `motion: true` on the mark, the bar grows or shrinks along its route to a new value instead of jumping to the value. Elicit.js eases only the drawing, and the row takes the new value at once.

### Example: Project progress

One circular path draws a ring for each project: x places the ring, and size sets the ring's radius. move() on length writes done, and the edit's guide draws each full circle faintly.

Try: **Drag any part of a ring** round its circle. To grab a ring at zero, press on the faint circle past the ring's end.

```javascript
// One route serves every row: a unit circle that starts
// at the top and runs clockwise. x, y and size place
// the circle, so each row draws its own ring.
const ring = "M0,-1 A1,1 0 1 1 -0.001,-1";

const chart = Elicit({
  width: 460,
  height: 200,
  margins: {
    top: 10,
    right: 10,
    bottom: 40,
    left: 10,
  },
  axes: false,
  schema: {
    project: { type: "categorical" },
    done: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { project: "Survey", done: 80 },
    { project: "Interviews", done: 35 },
    { project: "Report", done: 10 },
  ],
  constraints: [snap({ step: 1 })],
  marks: [
    track({
      path: ring,
      channels: {
        x: { field: "project" },
        size: { value: 50 },
        y: { value: 75 },
        // `guide: { track: true }` draws the full
        // circle faintly under each ring.
        length: {
          field: "done",
          edit: move({ guide: { track: true } }),
        },
        stroke: { value: "#50AEB7" },
        strokeWidth: { value: 12 },
      },
    }),
    text({
      channels: {
        x: { field: "project" },
        y: { value: 75 },
        text: { fn: (d) => `${d.done}%` },
        fontSize: { value: 16 },
      },
    }),
    text({
      channels: {
        x: { field: "project" },
        y: { value: 160 },
        text: { field: "project" },
        fontSize: { value: 12 },
      },
    }),
  ],
});
mount(chart.dom());
```

## Lanes and joins

Each `M` in the path starts a **lane**. Only lanes hold value, so the gap between two lanes adds nothing to the length. `join` sets what `track` draws across each gap:

- `"round"` draws a curve that leaves along one lane and arrives along the next, so two lanes that run opposite ways join with a half circle.
- `"straight"` draws a line across the gap.
- `"none"`, the default, leaves the gap empty.

Elicit.js draws a join once the bar reaches the next lane.

A route with one lane, such as a coil with square corners, needs no `join`, because every pixel of the route holds value.

### Example: One value drawn with each of the three joins

Three charts draw one dataset. Each chart draws the same value along the same three lanes, with a different join.

Try: **Drag the end of any bar** round a turn. The other two charts redraw with the new value.

```javascript
// Each chart draws the same value along the same route:
// three lanes, each started by an `M`. Each chart sets
// a different `join`.
const route =
  "M110,20L410,20 M410,42L110,42 M110,64L410,64";

const ds = Elicit.dataset({
  schema: {
    value: {
      type: "quantitative",
      domain: [0, 90],
    },
  },
  data: [{ value: 50 }],
  constraints: [snap({ step: 1 })],
});

for (const join of ["round", "straight", "none"]) {
  const chart = ds.chart({
    width: 460,
    height: 90,
    margins: {
      top: 0,
      right: 0,
      bottom: 0,
      left: 0,
    },
    axes: false,
    marks: [
      track({
        path: route,
        join,
        channels: {
          length: {
            field: "value",
            edit: move(),
          },
          stroke: { value: "#50AEB7" },
          strokeWidth: { value: 8 },
        },
      }),
      text({
        channels: {
          x: { value: 20 },
          y: { value: 42 },
          text: { value: `join: "${join}"` },
          textAnchor: { value: "start" },
          fontSize: { value: 12 },
        },
      }),
    ],
  });
  mount(chart.dom());
}
```

[Du Bois's wrapped bars](https://elicitjs.github.io/case-studies/du-bois-wrapped.md) builds wrapped bars with `track`. [Du Bois's coil and spiral](https://elicitjs.github.io/case-studies/du-bois-spiral.md) draws a coil and a spiral with `track`.
