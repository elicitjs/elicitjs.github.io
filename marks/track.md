# Track

> Source: https://elicitjs.github.io/marks/track/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`track()` draws a value as a length along a route: a bar that wraps, coils or curls round a circle. The route is the `path` option, an SVG path. The `length` channel is how much of it is drawn, and `move()` on `length` drags the end of the bar along the route.

## API reference

### `track(options)`

A value drawn as a length along a route. The route is the `path` option, and the `length` channel is the fraction of it drawn. Each row draws its route as an invisible grab area, then its bar.

JSON keyword: `plot.track`

```ts
track({ path, join, channels, edits, id, table, tip }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `string \| (d, i, data) => string` |   | The route: an SVG path, or a function of the row returning one. Each `M` starts a lane, and only lanes hold value. In plot pixels, or in unit form when `x`, `y` or `size` is bound. A path that can’t be read draws nothing and logs a warning. |
| `join` | `'round' \| 'straight' \| 'none'` | `'none'` | What connects one lane to the next. It holds no value. `'round'` leaves along one lane and arrives along the next. |
| `channels` | `object` | `{}` | Channel map — see **Channels**. |
| `edits` | `Edit[]` |   | Mark-level edits. `move()` on `length` walks the bar along the route from where you grab it (`mode: "absolute"` puts the end at the pointer); `slide()` adds to it along one axis. |
| `stroke, strokeWidth, opacity, …` | `style` | `stroke: theme ink, strokeWidth: 2` | Shorthands for constant channels. The bar is a stroke and is never filled. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `length` | `linear` | How much of the route is drawn. Its range is `[0, 1]`, so the schema’s domain spans the whole route. Omitted, the whole route is drawn. Pair with `move()`. |
| `x / y` | `linear \| point` | Where a unit-form path is centred. Binding either one places the path. |
| `size` | `linear` | The radius of the box a unit-form path fits, in px (default 6). |
| `angle` | `linear` | Rotation of a unit-form path in degrees, counter-clockwise from east. |
| `stroke / strokeWidth / strokeDash / opacity` | `const \| field` | The bar's paint. |

## A route for every row

The schema's domain spans the whole route: the domain's maximum draws all of it, and half of it draws half. Rows read on one scale when every row's route is the same length.

`path` is in plot pixels. A function of the row, `(d, i, data) => string`, gives each row its own route. When `x`, `y` or `size` is bound, the path is in unit form and placed the way [`shape`](https://elicitjs.github.io/marks/shape.md) places one: centred at `x`/`y`, fitted to a box of radius `size`, turned by `angle`. One path then draws a route for every row.

`move()` on `length` drags the bar along its route. The point you press walks along the route after the pointer, and the end of the bar moves as far. A press writes nothing, and the bar never jumps to a part of the route that only passes close by. To carry a bar onto its next lane, drag round the turn. To empty a bar or fill it, keep dragging past the end of the route. You can press anywhere on the route, even where no bar is drawn, so a bar at zero can still be grabbed.

`move({ mode: "absolute" })` puts the end of the bar at the point of the route nearest the pointer instead, so a press moves the end there. During a drag the end follows the route from where it was. `slide()` on `length` also works: it adds to the value as you drag along one axis.

`guide: { track: true }` on the edit draws the whole route faintly beneath the bar, in the bar's own ink, so a reader can see where the bar can go. It is off by default. `track: { color, width, opacity, dash }` restyles it.

With `motion: true` on the mark, the bar fills along its route to a new value instead of jumping there. Only the drawing is eased: the data has the new value at once.

### Example: Project progress

One circular path, placed per row by x and size. move() on length writes done, and its guide draws each full circle faintly.

Try: **Drag any part of a ring** round its circle · start on the faint circle past its end to grab a ring at zero.

```javascript
// How far along is each project? Drag the end of a ring round its circle.
// One route for every row: a circle from the top, clockwise, in unit form.
// x, y and size place it, so each row draws its own ring.
const ring = "M0,-1 A1,1 0 1 1 -0.001,-1";

const chart = Elicit({
  width: 460, height: 200,
  margins: { top: 10, right: 10, bottom: 40, left: 10 },
  axes: false,
  schema: {
    project: { type: "categorical" },
    done: { type: "quantitative", domain: [0, 100] },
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
        x: { field: "project" }, size: { value: 50 }, y: { value: 75 },
        // The guide draws the full circle, faint, under each ring.
        length: { field: "done", edit: move({ guide: { track: true } }) },
        stroke: { value: "#50AEB7" }, strokeWidth: { value: 12 },
      },
    }),
    text({ channels: {
      x: { field: "project" }, y: { value: 75 },
      text: { fn: (d) => `${d.done}%` }, fontSize: { value: 16 },
    } }),
    text({ channels: {
      x: { field: "project" }, y: { value: 160 },
      text: { field: "project" }, fontSize: { value: 12 }, fill: { value: "#555555" },
    } }),
  ],
});
mount(chart.dom());
```

## Lanes and joins

Each `M` in the path starts a **lane**. Only lanes hold value, so the gap from one lane to the next adds nothing to the length. `join` draws what connects them: `"round"` turns through a curve that leaves along one lane and arrives along the next, so two lanes running opposite ways get a half circle. `"straight"` draws a line across the gap. `"none"` (the default) leaves it empty. A join is drawn once the bar reaches the next lane.

A route with one lane, such as a coil with square corners, needs no `join`: every pixel of it holds value.

### Example: Three joins

Three charts over one dataset. Each draws the same value along the same three lanes, with a different join.

Try: **Drag the end of any bar** round a turn · the other two charts follow.

```javascript
// One value, drawn three ways. Each chart takes the same route, three lanes
// with one `M` each, and a different `join` for what connects them.
const route = "M110,20L410,20 M410,42L110,42 M110,64L410,64";

const ds = Elicit.dataset({
  schema: { value: { type: "quantitative", domain: [0, 90] } },
  data: [{ value: 50 }],
  constraints: [snap({ step: 1 })],
});

for (const join of ["round", "straight", "none"]) {
  const chart = ds.chart({
    width: 460, height: 90,
    margins: { top: 0, right: 0, bottom: 0, left: 0 },
    axes: false,
    marks: [
      track({
        path: route,
        join,
        channels: {
          length: { field: "value", edit: move() },
          stroke: { value: "#50AEB7" }, strokeWidth: { value: 8 },
        },
      }),
      text({ channels: {
        x: { value: 20 }, y: { value: 42 },
        text: { value: `join: "${join}"` }, textAnchor: { value: "start" }, fontSize: { value: 12 },
      } }),
    ],
  });
  mount(chart.dom());
}
```

[Du Bois's wrapped bars](https://elicitjs.github.io/case-studies/du-bois-wrapped.md) builds wrapped bars with `track`, and [his coil and spiral](https://elicitjs.github.io/case-studies/du-bois-spiral.md) draw a coil and a spiral with it.
