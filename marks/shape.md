# Shape

> Source: https://elicitjs.github.io/marks/shape/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`shape()` draws one SVG path per row, centred at the row's `x` and `y`: a named shape, a pictogram or any path you write. The `symbol` channel sets the shape. `size` sets the radius of the box that the shape fits, and `angle` turns the shape about its centre. `shape` takes every universal edit, as `point` does.

## API reference

### `shape(options)`

Draws one SVG path per row, centred at `x` and `y`. The `symbol` channel sets the shape. `shape` takes every universal edit and a press anywhere inside its outline, and declares a node box for a [network](https://elicitjs.github.io/marks/network.md).

JSON keyword: `plot.shape`

```ts
shape({ channels, symbol, edits, id, table, tip }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `string \| (d, i, data) => string` | `'circle'` | Sets a constant `symbol` channel: a shape name, an SVG path, or a function of the row that returns either. A string that is neither draws a circle and logs a warning. |
| `image` | `string \| (d) => string \| ChannelSpec` |   | The shape’s background image: a URL that Elicit.js paints inside each shape in place of the fill. The channel takes `fit`, `position` and `repeat` as params, as in CSS. See [Image](https://elicitjs.github.io/marks/image.md#settings). |
| `channels` | `object` | `{}` | The channel map. See **Channels**. |
| `edits` | `Edit[]` |   | Edits on the whole mark. `move`, `resize`, `rotate` and the other universal edits act on a shape as on a `point`. |
| `fill, stroke, size, angle, …` | `style` | `fill: theme ink` | Shorthands for constant channels. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x / y` | `linear \| point` | The shape's centre. On an axis without a channel, the shape sits at the middle of the plot. |
| `symbol` | `ordinal` | The shape for each row. A field takes the named shapes `circle`, `square`, `triangle`, `diamond`, `star`, `cross`, `wye` in domain order, or the names and SVG path strings in `scale: { range: [...] }`. Defaults to `circle`. |
| `size` | `linear` | The radius of the box that the shape fits, in px. Defaults to 6. Put `resize()` on `size` to drag the size. |
| `angle` | `linear` | The rotation about the shape’s centre, in degrees counter-clockwise from east. Put `rotate({ pick: 'direct', pivot: 'mark', fold: false })` on `angle` to turn the shape by dragging. |
| `fill / stroke / strokeWidth / strokeDash / opacity` | `const \| field` | Paint, as on any mark. |
| `ports` | `true \| sides \| { out, in }` | Where links may meet the shape’s outline in a network. Put `edit.network.connect()` on `ports` to draw links from the ports. |

## Named shapes by category

With a categorical field on `symbol`, each category takes a named shape in domain order: `circle`, `square`, `triangle`, `diamond`, `star`, `cross`, then `wye`. `legends: true` draws a key that shows each category's shape.

A press anywhere inside a shape's outline grabs the shape.

### Example: Trees by species

symbol on the categorical field kind gives each species a named shape, and the legend shows each species' shape. cycle() on symbol changes a tree's species on click.

Try: **Drag** a shape to move it, or **click** a shape to change its species to the next one.

```javascript
const chart = Elicit({
  width: 440,
  height: 280,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 36,
  },
  legends: true,
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
    kind: {
      type: "categorical",
      domain: ["oak", "pine", "birch", "maple"],
    },
  },
  data: [
    { x: 18, y: 30, kind: "oak" },
    { x: 30, y: 72, kind: "pine" },
    { x: 46, y: 48, kind: "birch" },
    { x: 62, y: 80, kind: "maple" },
    { x: 74, y: 26, kind: "oak" },
    { x: 86, y: 58, kind: "pine" },
  ],
  marks: [
    shape({
      size: 9,
      fill: "#1B3F60",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        // Each category of `kind` takes a named shape
        // in domain order: circle, square, triangle,
        // then diamond.
        symbol: {
          field: "kind",
          edit: cycle(),
        },
      },
      edits: [move({ channels: ["x", "y"] })],
    }),
  ],
});
mount(chart.dom());
```

## Pictograms from SVG paths

Give `symbol` a `scale: { range: [...] }` of SVG path strings, and each category draws its own pictogram. A path can use any coordinates, and Elicit.js fits the path to the box of radius `size` around the row's position.

The path encodes the category, as a colour does on `fill`. In this example, `move()` on `y` elicits a priority for each category.

### Example: Three pictograms placed by priority

The symbol scale gives each need its own path. move() on y sets each need's priority.

Try: **Drag** a pictogram up or down to set its priority.

```javascript
// Each category takes one hand-written SVG path. A path
// can use any coordinates, because Elicit.js fits each
// path to a box of radius `size` around the row's x and
// y.
const house =
  "M0 10 L10 0 L20 10 L17 10 L17 20 L3 20 L3 10 Z";
const car =
  "M1 12 L4 6 L16 6 L19 12 L19 16 L1 16 Z M4 16 A2 2 0 0 0 8 16 Z M12 16 A2 2 0 0 0 16 16 Z";
const heart =
  "M10 18 L2.5 10 A5 5 0 0 1 10 4.5 A5 5 0 0 1 17.5 10 Z";

const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 20,
    right: 16,
    bottom: 32,
    left: 36,
  },
  schema: {
    need: {
      type: "categorical",
      domain: ["housing", "transport", "health"],
    },
    priority: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  data: [
    { need: "housing", priority: 7 },
    { need: "transport", priority: 4 },
    { need: "health", priority: 8 },
  ],
  marks: [
    shape({
      size: 16,
      channels: {
        x: { field: "need" },
        y: {
          field: "priority",
          edit: move(),
        },
        symbol: {
          field: "need",
          scale: { range: [house, car, heart] },
        },
        fill: {
          field: "need",
          scale: {
            range: ["#4e79a7", "#f28e2b", "#e15759"],
          },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## One path for every row

The `symbol` shorthand sets one shape for every row: a name, an SVG path, or `(d, i, data) => string` to choose a shape for each row. `symbol` defaults to `"circle"`. A string that is neither a shape name nor a readable path draws a circle and logs a warning.

`angle` rotates the shape in degrees, counter-clockwise from east. `rotate()` on `angle` turns the shape about its centre, and `resize()` on `size` grows the shape. Both edits start on a drag, so `when` decides which edit runs. In this example, `when.noShift` gives a plain drag to `rotate()`, and `when.shift` gives a Shift-drag to `resize()`, which sets the arrow's speed.

### Example: Wind arrows

symbol sets one arrow path for every row. rotate() on angle writes dir, and resize() on size writes speed.

Try: **Drag** around an arrow to turn it, or **Shift-drag** outward to lengthen it.

```javascript
// The chart shows the wind at three stations. A drag
// turns an arrow, and a Shift-drag sets the wind speed.
// The arrow path points right, at 0°.
const arrow =
  "M0 7 L12 7 L12 2 L20 10 L12 18 L12 13 L0 13 Z";

const chart = Elicit({
  width: 400,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 36,
  },
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
    dir: {
      type: "quantitative",
      domain: [0, 360],
    },
    speed: {
      type: "quantitative",
      domain: [0, 30],
    },
  },
  data: [
    { x: 22, y: 62, dir: 30, speed: 12 },
    { x: 52, y: 34, dir: 120, speed: 20 },
    { x: 80, y: 70, dir: 300, speed: 6 },
  ],
  constraints: [
    clamp({
      field: "speed",
      min: 2,
      max: 30,
    }),
  ],
  marks: [
    shape({
      symbol: arrow,
      fill: "#50AEB7",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        // `dir` is in degrees, counter-clockwise from
        // east.
        angle: {
          field: "dir",
          scale: { range: [0, 360] },
          edit: rotate({
            pick: "direct",
            pivot: "mark",
            fold: false,
            when: when.noShift,
          }),
        },
        size: {
          field: "speed",
          scale: { range: [4, 28] },
        },
      },
      edits: [
        resize({
          channel: "size",
          when: when.shift,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Shapes as network nodes

A shape declares its outline, so `shape` can draw the nodes of a [network](https://elicitjs.github.io/marks/network.md). Links meet the shape's outline, and a `ports` channel puts connection points on the outline. When `angle` turns a shape, the outline and the ports turn with the shape.

### Example: A supply network

Each station draws the shape of its kind. edit.network.connect() on ports draws a new link from a port, and edit.network.rewire() on the links moves a link's end.

Try: **Drag** a station to move it. **Drag** from a port to another station to link the two, or **drag** a link's end to rewire the link.

```javascript
const chart = Elicit({
  width: 460,
  height: 280,
  margins: {
    top: 24,
    right: 24,
    bottom: 24,
    left: 24,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      stations: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          kind: {
            type: "categorical",
            domain: ["source", "relay", "sink"],
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
        },
      },
      feeds: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  data: {
    stations: [
      { id: "a", kind: "source", x: 10, y: 50 },
      { id: "b", kind: "relay", x: 40, y: 20 },
      { id: "c", kind: "relay", x: 40, y: 80 },
      { id: "d", kind: "relay", x: 68, y: 50 },
      { id: "e", kind: "sink", x: 92, y: 50 },
    ],
    feeds: [
      { source: "a", target: "b" },
      { source: "a", target: "c" },
      { source: "b", target: "d" },
    ],
  },
  marks: [
    link({
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      edits: [edit.network.rewire()],
    }),
    shape({
      size: 14,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        symbol: {
          field: "kind",
          scale: {
            range: ["triangle", "circle", "square"],
          },
        },
        fill: {
          field: "kind",
          scale: {
            range: ["#7DB86B", "#50AEB7", "#EE7B5E"],
          },
        },
        // `edit.network.connect()` draws a link from a
        // port to the station where the drag ends.
        ports: {
          value: true,
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```
