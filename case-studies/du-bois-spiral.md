# Du Bois's coil and spiral

> Source: https://elicitjs.github.io/case-studies/du-bois-spiral/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

Two of Du Bois's charts for the 1900 Paris Exposition wind a long bar into a square coil or a spiral, in place of folding the bar back and forth. A coil and a spiral follow a geometric shape, so each route is written in pixels in place of data units. Each chart uses the same [`track`](https://elicitjs.github.io/marks/track.md) with `move()` on the track's `length` as the [wrapped bars page](https://elicitjs.github.io/case-studies/du-bois-wrapped.md), and only the route differs. Every row's route holds the same length, so the rows share one scale.

## A square coil

The route runs right along the bottom, up, back left and down, then turns inward one step and goes round again. Each side runs one step shorter than the previous side on the same axis. The route forms one lane, so the corners hold value too, and every pixel of the coil holds about 1,750 people.

### Example: Religion of Black Americans

The chart draws 14,517 Catholics beside 2,659,460 Protestants. The Protestant bar coils inward to fit the page.

Try: **Drag the end of the green coil** to wind the coil further in, or **drag the end of the red bar** along the coil to grow the red bar.

```javascript
// The route draws a square coil. The coil runs right
// along the bottom, up, back left and down, then steps
// inward. The route forms one lane that includes the
// corners, so every pixel of the coil holds value.
const START = 130,
  W = 440,
  H = 140,
  STEP = 30;
const baseY = (i) => 160 + i * 180;

function routeOf(i) {
  const dirs = [
    [1, 0],
    [0, -1],
    [-1, 0],
    [0, 1],
  ];
  let [x, y] = [START, baseY(i)];
  let d = `M${x},${y}`;
  for (let k = 0; ; k++) {
    const len =
      k % 2 === 0
        ? W - (k / 2) * STEP
        : H - ((k - 1) / 2) * STEP;
    if (len <= STEP) break;
    x += dirs[k % 4][0] * len;
    y += dirs[k % 4][1] * len;
    d += `L${x},${y}`;
  }
  return d;
}

const COLOURS = ["#c8243b", "#1f7a45"];

const chart = Elicit({
  width: 600,
  height: 370,
  margins: {
    top: 0,
    right: 0,
    bottom: 0,
    left: 0,
  },
  theme: { background: "#ecdcc6" },
  // The rows count Black Americans by church, from Du
  // Bois's chart.
  data: [
    { church: "Catholics", members: 14517 },
    { church: "Protestants", members: 2659460 },
  ],
  schema: {
    church: { type: "categorical" },
    members: {
      type: "quantitative",
      domain: [0, 4000000],
    },
  },
  constraints: [snap({ step: 1 })],
  marks: [
    track({
      path: (d, i) => routeOf(i),
      channels: {
        length: {
          field: "members",
          edit: move(),
        },
        stroke: { fn: (d, i) => COLOURS[i] },
        strokeWidth: { value: 20 },
      },
    }),
    text({
      channels: {
        x: { value: 14 },
        y: { fn: (d, i) => baseY(i) },
        text: { field: "church" },
        textAnchor: { value: "start" },
        fontSize: { value: 12 },
        fill: { value: "#3b2f27" },
      },
    }),
    text({
      channels: {
        x: { value: START - 10 },
        y: { fn: (d, i) => baseY(i) - 20 },
        text: {
          fn: (d) => d.members.toLocaleString("en-US"),
        },
        textAnchor: { value: "end" },
        fontSize: { value: 11 },
        fill: { value: "#3b2f27" },
      },
    }),
  ],
});
mount(chart.dom());
```

## A spiral

Each year's spiral starts at the top and runs clockwise. The spiral's radius shrinks by six bands a turn, so the turns of all six years nest without touching. The value sets the length of the spiral, so an outer turn holds more value than an inner turn. Each year's spiral stops at the same length, which holds $1,600,000.

### Example: Furniture owned by Black Georgians

The chart draws the assessed value of household and kitchen furniture from 1875 to 1899. Each year draws one band of the spiral.

Try: **Drag the end of a band** to wind the band further round, or **drag the short pink band** at the top clockwise to grow 1875.

```javascript
// The route draws a spiral. Each year's spiral starts
// at the top and runs clockwise. The radius shrinks by
// six bands a turn, so the turns of all six years nest
// without touching.
const CX = 330,
  CY = 290,
  R0 = 230,
  BAND = 12,
  PITCH = 6 * BAND;
// Every year's spiral runs LENGTH px, so the years
// share one scale.
const MAX = 1600000,
  LENGTH = 1227;
const radius = (i) => R0 - i * BAND;

function routeOf(i) {
  let d = "",
    run = 0,
    prev = null;
  for (let deg = 0; run < LENGTH; deg += 3) {
    const t = (deg * Math.PI) / 180,
      r = radius(i) - (PITCH * deg) / 360;
    const p = [
      CX + r * Math.sin(t),
      CY - r * Math.cos(t),
    ];
    if (prev)
      run += Math.hypot(p[0] - prev[0], p[1] - prev[1]);
    d += `${prev ? "L" : "M"}${p[0].toFixed(1)},${p[1].toFixed(1)}`;
    prev = p;
  }
  return d;
}

const COLOURS = [
  "#e8a2a2",
  "#8e9fd3",
  "#b39b7d",
  "#f0b02c",
  "#d6ccb8",
  "#dc1f45",
];

const chart = Elicit({
  width: 580,
  height: 540,
  margins: {
    top: 0,
    right: 0,
    bottom: 0,
    left: 0,
  },
  theme: { background: "#ecdcc6" },
  // Each row holds the assessed value, in dollars, of
  // the household and kitchen furniture that Black
  // Georgians owned in a year.
  data: [
    { year: 1875, value: 21186 },
    { year: 1880, value: 498532 },
    { year: 1885, value: 736170 },
    { year: 1890, value: 1173624 },
    { year: 1895, value: 1322694 },
    { year: 1899, value: 1434975 },
  ],
  schema: {
    year: { type: "ordinal" },
    value: {
      type: "quantitative",
      domain: [0, MAX],
    },
  },
  constraints: [snap({ step: 1 })],
  marks: [
    track({
      path: (d, i) => routeOf(i),
      channels: {
        length: {
          field: "value",
          edit: move(),
        },
        stroke: { fn: (d, i) => COLOURS[i] },
        strokeWidth: { value: 9 },
      },
    }),
    text({
      channels: {
        x: { value: CX - 12 },
        y: { fn: (d, i) => CY - radius(i) },
        text: {
          fn: (d) =>
            `${d.year} — $${d.value.toLocaleString("en-US")}`,
        },
        textAnchor: { value: "end" },
        fontSize: { value: 11 },
        fill: { value: "#3b2f27" },
      },
    }),
  ],
});
mount(chart.dom());
```
