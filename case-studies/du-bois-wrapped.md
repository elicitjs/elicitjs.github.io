# Du Bois's wrapped bars

> Source: https://elicitjs.github.io/case-studies/du-bois-wrapped/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

W. E. B. Du Bois's charts for the 1900 Paris Exposition fold a bar that is too long for the page back on itself, so a large value and a small value share one scale. This page builds the Du Bois wrapped bar chart step by step, then rebuilds two of Du Bois's charts with the same parts. A [`track`](https://elicitjs.github.io/marks/track.md) draws each bar as a length along a route, and `move()` on the track's `length` writes the value. [The next page](https://elicitjs.github.io/case-studies/du-bois-spiral.md) rebuilds Du Bois's coil and spiral.

## Building a wrapped bar chart step by step

The Du Bois wrapped bar chart (Karduni et al., CHI 2020) makes Du Bois's fold a fixed rule. A bar runs to a **threshold**, turns down, and runs back. In this example every lane runs the full width, so each lane holds a value equal to the threshold.

**1. Declare the answer.** The data holds one row per bar. The `schema` declares the data type and domain of `value`.

```js
data: [
  { name: "A", value: 3000 },
  { name: "B", value: 1750 } /* … */,
],
schema: {
  name: { type: "categorical" },
  value: {
    type: "quantitative",
    domain: [0, MAX],
  },
},
```

**2. Choose the threshold and the wrap.** The first lane holds `THRESH`. Each later lane runs back to `WRAP * THRESH`, so each later lane holds `LANE`. With `WRAP = 0`, a lane runs back to zero and holds `THRESH`. Each wrap steps down `STEP` of a row.

```js
const THRESH = 1500,
  WRAP = 0,
  MAX = 6000;
const LANE = (1 - WRAP) * THRESH; // 1,500
const STEP = 0.3;
```

**3. Convert data units to pixels.** Two linear functions convert the route: `x` spreads `[0, THRESH]` across the plot, and `y` gives each level one row. `x` is linear, so every lane spends the same number of pixels per unit.

```js
const x = (v) => X0 + (v / THRESH) * W;
const y = (level) => TOP + level * ROW;
```

**4. Give each row a level.** `levelOf` counts the rows before a row, plus the steps that the wraps of those rows take. `levelOf` reads the current rows, so when a bar wraps into another lane, the rows below the bar move down.

```js
const wraps = (v) =>
  v > THRESH
    ? Math.ceil((v - THRESH) / LANE - 1e-9)
    : 0;
const levelOf = (i, rows) =>
  rows
    .slice(0, i)
    .reduce(
      (level, d) => level + 1 + STEP * wraps(d.value),
      0,
    );
```

**5. Write the route.** The **route** traces the longest bar that a row allows, as an SVG path. Each `M` starts a lane. The route runs right to `THRESH`, steps down, runs back to `WRAP * THRESH`, and repeats until the lanes hold `MAX`. Only the lanes hold value, so the steps between lanes add nothing to the bar's length.

```js
function routeOf(i, rows) {
  let level = levelOf(i, rows),
    from = 0,
    to = THRESH,
    held = THRESH;
  let d = `M${x(from)},${y(level)}L${x(to)},${y(level)}`;
  while (held < MAX) {
    level += STEP;
    [from, to] = [
      to,
      to === THRESH ? WRAP * THRESH : THRESH,
    ];
    d += `M${x(from)},${y(level)}L${x(to)},${y(level)}`;
    held += LANE;
  }
  return d;
}
```

**6. Draw the bar along the route.** A `track` takes the route as `path`. The track's `length` channel encodes `value`, and the schema's domain spans the whole route, so 6,000 fills all four lanes and 750 fills half of the first lane. `join: "round"` draws each step down as a half circle that bulges outward. `stroke` colours each bar by value, from teal to red.

```js
track({
  path: (d, i, rows) => routeOf(i, rows),
  join: "round",
  channels: {
    length: { field: "value", edit: move() },
    stroke: { field: "value", scale: { range: ["teal", "red"] } },
    strokeWidth: { value: 7 },
  },
}),
```

**7. Drag the end of the bar.** `move()` on `length` puts the end of the bar at the point of the route nearest the pointer. During a drag, `move()` follows the route from the bar's current end, so drag round a turn to carry the bar into the next lane. The track draws a hit path over the whole route, so you can press anywhere on a row's route and grab a bar at zero. Each redraw reads the new value, so the bar, the bar's colour and the rows below all follow the drag.

`constraints: [snap({ step: 1 })]` rounds each answer to a whole number.

**8. Add the axis.** A `guides.custom` draws the x axis over `[0, THRESH]`.

### Example: A wrapped bar chart

Eight bars share one scale. A bar over 1,500 turns down and runs back, and the rows below the bar move down.

Try: **Drag the end of a bar** along the bar’s row. Past the right edge, the bar turns down and the rows below move down. **Press** further along a bar’s lane to move the bar’s end to that point.

```javascript
// The route wraps a bar at a threshold. In data units,
// X is the value and Y is a level, one per row. A bar
// runs right to THRESH, steps down, runs back left to
// WRAP * THRESH, and steps down again. Each `M` starts
// a lane, and the steps between lanes hold no value.
const THRESH = 1500,
  WRAP = 0,
  MAX = 6000;
// `LANE` is the value that each lane after the first
// holds.
const LANE = (1 - WRAP) * THRESH;
// `STEP` sets how far down a wrap steps, in levels.
const STEP = 0.3;

// Two linear functions convert the route to pixels. `x`
// spreads [0, THRESH] across the plot, and `y` gives
// each level one row.
const X0 = 70,
  W = 470,
  TOP = 30,
  ROW = 36;
const x = (v) => X0 + (v / THRESH) * W;
const y = (level) => TOP + level * ROW;

// `wraps` counts the times a value wraps, which sets
// the number of extra levels that the row takes.
const wraps = (v) =>
  v > THRESH
    ? Math.ceil((v - THRESH) / LANE - 1e-9)
    : 0;
// `levelOf` returns the level where a row starts: the
// rows before the row, plus their wraps. The level
// changes as you drag, so the rows below a wrapping bar
// move down.
const levelOf = (i, rows) =>
  rows
    .slice(0, i)
    .reduce(
      (level, d) => level + 1 + STEP * wraps(d.value),
      0,
    );

// `routeOf` traces the longest bar that a row allows,
// one lane per `M`. The lanes hold MAX in total.
function routeOf(i, rows) {
  let level = levelOf(i, rows),
    from = 0,
    to = THRESH,
    held = THRESH;
  let d = `M${x(from)},${y(level)}L${x(to)},${y(level)}`;
  while (held < MAX) {
    level += STEP;
    [from, to] = [
      to,
      to === THRESH ? WRAP * THRESH : THRESH,
    ];
    d += `M${x(from)},${y(level)}L${x(to)},${y(level)}`;
    held += LANE;
  }
  return d;
}

// The guide draws the x axis over [0, THRESH].
const xAxis = guides.custom(({ theme }) =>
  [0, 250, 500, 750, 1000, 1250, 1500].flatMap((v) => [
    {
      type: "line",
      x1: x(v),
      x2: x(v),
      y1: TOP - 14,
      y2: 420,
      stroke: theme.axis.stroke,
      strokeWidth: 0.75,
      background: true,
    },
    {
      type: "text",
      x: x(v),
      y: 432,
      text: v.toLocaleString("en-US"),
      fontSize: 10,
      fill: theme.axis.labelFill,
      textAnchor: "middle",
    },
  ]),
);

const chart = Elicit({
  width: 640,
  height: 450,
  margins: {
    top: 0,
    right: 0,
    bottom: 0,
    left: 0,
  },
  data: [
    { name: "A", value: 3000 },
    { name: "B", value: 1750 },
    { name: "C", value: 500 },
    { name: "D", value: 2300 },
    { name: "E", value: 300 },
    { name: "F", value: 800 },
    { name: "G", value: 50 },
    { name: "H", value: 150 },
  ],
  schema: {
    name: { type: "categorical" },
    value: {
      type: "quantitative",
      domain: [0, MAX],
    },
  },
  constraints: [snap({ step: 1 })],
  guides: [xAxis],
  marks: [
    track({
      path: (d, i, rows) => routeOf(i, rows),
      join: "round",
      channels: {
        length: {
          field: "value",
          edit: move(),
        },
        stroke: {
          field: "value",
          scale: { range: ["teal", "red"] },
        },
        strokeWidth: { value: 7 },
      },
    }),
    text({
      channels: {
        x: { value: X0 - 16 },
        y: { fn: (d, i, rows) => y(levelOf(i, rows)) },
        text: { field: "name" },
        textAnchor: { value: "end" },
        fontSize: { value: 13 },
      },
    }),
    text({
      channels: {
        x: { value: X0 + W + 16 },
        y: { fn: (d, i, rows) => y(levelOf(i, rows)) },
        text: {
          fn: (d) => d.value.toLocaleString("en-US"),
        },
        textAnchor: { value: "start" },
        fontSize: { value: 11 },
      },
    }),
  ],
});
mount(chart.dom());
```

## Du Bois's charts

The two charts below use the same `track` and the same `move()` on `length`, and only the route differs. Both charts draw wrapped bars in data units, with `WRAP = 0` and one row per level. Drag the end of a bar along the bar's route.

Every row's route holds the same total length, so the rows share one scale.

## A bar that folds back and forth

This chart wraps each bar at a threshold of 900 students, over three lanes. A bar runs right, turns down through a half circle, runs left, and turns again. The turns hold no students. Industrial, at 2,252, fills two lanes and part of a third.

### Example: Courses of study

The data holds Du Bois's count of Black students in each course of study in Georgia schools. A bar longer than one lane folds back.

Try: **Drag the end of Normal** right, round the turn and back, or **drag the end of Industrial** back to unfold the bar.

```javascript
// The route folds a bar back and forth. In data units,
// X counts students along a lane and Y is a level, one
// per row. A lane holds 900. Each `M` starts a lane,
// and the turns hold no value.
const THRESH = 900,
  MAX = 2700;
// `STEP` sets how far down a turn steps, in levels.
const STEP = 0.35;

// Two linear functions convert the route to pixels. `x`
// spreads [0, THRESH] across the plot, and `y` gives
// each level one row.
const X0 = 190,
  W = 400,
  TOP = 28,
  ROW = 74;
const x = (v) => X0 + (v / THRESH) * W;
const y = (level) => TOP + level * ROW;

// `routeOf` traces the longest bar that a row allows:
// three lanes that run right, left and right.
function routeOf(i) {
  let d = "";
  for (let lane = 0; lane < MAX / THRESH; lane++) {
    const [from, to] =
      lane % 2 === 0 ? [0, THRESH] : [THRESH, 0];
    const level = i + lane * STEP;
    d += `M${x(from)},${y(level)}L${x(to)},${y(level)}`;
  }
  return d;
}

const chart = Elicit({
  width: 640,
  height: 470,
  margins: {
    top: 0,
    right: 0,
    bottom: 0,
    left: 0,
  },
  theme: { background: "#ecdcc6" },
  // Each row counts the Black students taking a course
  // of study in Georgia schools.
  data: [
    { course: "Business", students: 12 },
    { course: "Classical", students: 98 },
    { course: "Professional", students: 152 },
    { course: "Scientific", students: 161 },
    { course: "Normal", students: 383 },
    { course: "Industrial", students: 2252 },
  ],
  schema: {
    course: { type: "categorical" },
    students: {
      type: "quantitative",
      domain: [0, MAX],
    },
  },
  constraints: [snap({ step: 1 })],
  marks: [
    track({
      path: (d, i) => routeOf(i),
      join: "round",
      channels: {
        length: {
          field: "students",
          edit: move(),
        },
        stroke: { value: "#5c4a3d" },
        strokeWidth: { value: 9 },
      },
    }),
    text({
      channels: {
        x: { value: 20 },
        y: { fn: (d, i) => y(i) },
        text: { fn: (d) => d.course.toUpperCase() },
        textAnchor: { value: "start" },
        fontSize: { value: 12 },
        fill: { value: "#3b2f27" },
      },
    }),
    text({
      channels: {
        x: { value: X0 - 14 },
        y: { fn: (d, i) => y(i) },
        text: { field: "students" },
        textAnchor: { value: "end" },
        fontSize: { value: 12 },
        fill: { value: "#3b2f27" },
      },
    }),
  ],
});
mount(chart.dom());
```

## A tight turn

This chart builds the same kind of route with two lanes. A lane holds 85,000 men. The turn spans 12px, so the returning lane sits between two rows. Du Bois bracketed fifteen smaller trades together, and the last row holds the sum of those trades.

### Example: Occupations of Georgia men

The data counts Black men over ten in Georgia by occupation in 1890. The bar for agricultural laborers runs past the first lane and turns back under that lane.

Try: **Drag the end of any bar** past 85,000 and round the turn to fold the bar back.

```javascript
// The route runs one lane, then turns tightly back. In
// data units, X counts men along a lane and Y is a
// level, one per row. A lane holds 85,000. A longer bar
// turns down and runs back under the first lane.
const THRESH = 85000,
  MAX = 170000;
// `STEP` sets how far down the turn steps, in levels.
const STEP = 0.375;

// Two linear functions convert the route to pixels. `x`
// spreads [0, THRESH] across the plot, and `y` gives
// each level one row.
const X0 = 236,
  W = 380,
  TOP = 22,
  ROW = 32;
const x = (v) => X0 + (v / THRESH) * W;
const y = (level) => TOP + level * ROW;

// `routeOf` traces the longest bar that a row allows:
// one lane right, then one lane back left, one step
// down.
const routeOf = (i) =>
  `M${x(0)},${y(i)}L${x(THRESH)},${y(i)}` +
  `M${x(THRESH)},${y(i + STEP)}L${x(0)},${y(i + STEP)}`;

const chart = Elicit({
  width: 640,
  height: 290,
  margins: {
    top: 0,
    right: 0,
    bottom: 0,
    left: 0,
  },
  theme: { background: "#ecdcc6" },
  // Each row counts Black men over ten in Georgia in an
  // occupation, in 1890. The last row sums the fifteen
  // smaller trades that Du Bois bracketed together.
  data: [
    { occupation: "Agricultural laborers", men: 98400 },
    { occupation: "Farmers and planters", men: 83012 },
    { occupation: "Laborers", men: 28723 },
    {
      occupation: "Steam railway employees",
      men: 7440,
    },
    { occupation: "Servants", men: 7000 },
    { occupation: "Draymen, hackmen", men: 4390 },
    { occupation: "Carpenters and joiners", men: 3761 },
    { occupation: "Fifteen other trades", men: 15897 },
  ],
  schema: {
    occupation: { type: "categorical" },
    men: {
      type: "quantitative",
      domain: [0, MAX],
    },
  },
  constraints: [snap({ step: 1 })],
  marks: [
    track({
      path: (d, i) => routeOf(i),
      join: "round",
      channels: {
        length: {
          field: "men",
          edit: move(),
        },
        stroke: { value: "#d1213f" },
        strokeWidth: { value: 7 },
      },
    }),
    text({
      channels: {
        x: { value: 14 },
        y: { fn: (d, i) => y(i) },
        text: { fn: (d) => d.occupation.toUpperCase() },
        textAnchor: { value: "start" },
        fontSize: { value: 10 },
        fill: { value: "#3b2f27" },
      },
    }),
    text({
      channels: {
        x: { value: X0 - 10 },
        y: { fn: (d, i) => y(i) },
        text: {
          fn: (d) => d.men.toLocaleString("en-US"),
        },
        textAnchor: { value: "end" },
        fontSize: { value: 10 },
        fill: { value: "#3b2f27" },
      },
    }),
  ],
});
mount(chart.dom());
```

Du Bois's other charts wind in place of folding. [The next page](https://elicitjs.github.io/case-studies/du-bois-spiral.md) writes a coil and a spiral as routes in pixels.
