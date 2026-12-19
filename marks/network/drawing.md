# Drawing nodes

> Source: https://elicitjs.github.io/marks/network/drawing/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`node()` draws the nodes of a network as dots with labels. Any other mark that draws a shape, `face` among them, can also draw the nodes, and each link meets the outline that the node mark draws. [Drawing links](https://elicitjs.github.io/marks/network/links.md) covers the curves, arrowheads and labels of the links.

## API reference

### `node(options)`

Import `plot` from `elicitjs`. `node()` draws a dot with a label as one mark. `node()` is a preset over `composite` and expands into an ordinary `point` and `text`. `node()` draws the rows of any table, not only a network’s nodes.

JSON keyword: `plot.node`

```ts
node({ channels, dx, dy, shape, size, format, table, edits, id }) → Mark[]
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | You state `x` and `y` once, and both parts use them. A `text` channel draws the label. The label channels, such as `fontSize`, `textAnchor`, `dx` and `dy`, go to the text. Every other channel, such as `fill`, `stroke`, `size` and `symbol`, goes to the dot. |
| `dx / dy` | `number \| (d) => number` | `0 / -16` | The label’s offset from the dot, in px, positive right and down. `dx` and `dy` are label channels, so a field or a function can set the offset per row. |
| `shape` | `"circle" \| "square"` | `"circle"` | The shape of the dot. `node()` passes `shape` to the `point` part. |
| `format` | `string \| fn` | `String` | Formats the label for display: a d3-format string, or `(v) => string`. The column keeps its value. |

Returns / emits: `node()` attaches no edits of its own. Put `move()` on `x`, `editText()` on `text`, and `edit.network.connect()` on a `ports` channel. An edit on `x` or `y` grabs the dot.

## What can be a node

Any mark that draws a shape at an `x` and a `y` can draw the nodes, such as `point`, `rect`, `text` or a `composite`. A mark with no `table` option draws the nodes table, as [Choosing which table a mark draws](https://elicitjs.github.io/schema.md#table) describes. The mark's channels, scales and edits behave as on any other table.

Each link meets the outline that the node mark draws. A [`ports`](https://elicitjs.github.io/marks/network/ports.md#ports) channel puts ports on the same outline, at the middle of each side:

| mark | where a link meets the node |
| --- | --- |
| `point`, `node` | the dot's circle, or a square symbol's edges |
| `ellipse` | the ellipse, at `rx` and `ry` |
| `shape` | the drawn shape: a triangle's sides, a star's points |
| `rect`, `sticker` | the box's edges and its rounded corners |
| `text` | the box around the measured text, so an emoji or a word can be a node |
| `face`, any `composite` placing parts in its [box](https://elicitjs.github.io/marks/composite.md#box) | the first part that draws a shape, such as a face's head, else the circle of the box |
| any other `composite` | the first part that draws a shape, else the box around the first `text` part |

Several marks can draw the nodes, each picking its rows with `where`. A link end meets the outline of a mark whose `where` returns `true` for the node's row. When a shape mark and a `text` mark both draw the row, the link meets the shape. A link meets a node that no mark draws at the node's centre, unless the link sets `curve: "orthogonal"` or pins a side at that end.

A glyph puts `ports` on its main shape: the glyph's first shape part, else the circle of the glyph's box. When a glyph draws a shape and a label, links meet the shape, so the links of a `node()` meet the dot. A mark that you write yourself returns its outline with its box from `nodeBox`: an `outline` polygon, `round` for an ellipse, or a `cornerRadius`.

### Example: Emoji as nodes

A text() mark draws each node as an emoji, and the ports channel puts ports on every side of each emoji.

Try: **Hover** an emoji and drag from a port to another emoji to link the two. **Drag** an emoji to move it. **Hover** a link and drag an end of the link to another emoji to re-point the end, or into empty space to remove the link.

```javascript
const chart = Elicit({
  width: 540,
  height: 260,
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
      feelings: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          emoji: {
            type: "categorical",
            open: true,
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
      leadsTo: {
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
    feelings: [
      { id: "tired", emoji: "😴", x: 12, y: 50 },
      { id: "stressed", emoji: "😟", x: 40, y: 82 },
      { id: "angry", emoji: "😠", x: 68, y: 82 },
      { id: "calm", emoji: "😌", x: 40, y: 18 },
      { id: "happy", emoji: "😀", x: 88, y: 50 },
    ],
    leadsTo: [
      { source: "tired", target: "stressed" },
      { source: "stressed", target: "angry" },
      { source: "tired", target: "calm" },
      { source: "calm", target: "happy" },
    ],
  },
  marks: [
    link({
      curve: "arc",
      curvature: 0.15,
      stroke: "#94a3b8",
      strokeWidth: 1.5,
      edits: [edit.network.rewire()],
    }),
    // A `text` mark draws each node. Links meet the box
    // around the measured emoji.
    text({
      fontSize: 36,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "emoji" },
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

## Faces as nodes

To draw the nodes with [`face`](https://elicitjs.github.io/marks/face.md), encode the `x` and `y` columns of the nodes table on the face, and put the `ports` channel on the face. In this example, a link leaves a face by the right or the bottom side and arrives by the left or the top side. The face keeps its own edits: `move` on `x` drags the face, and `slide` on `mouthCurve` bends the mouth.

### Example: Faces linked by whose mood affects whom

face() draws the people table of a network. Links leave each face by ports on the right and bottom and arrive by ports on the left and top.

Try: **Hover** a face and drag from a port to another face to link the two. **Drag** a mouth to change the mood, or drag a face to move the face.

```javascript
const chart = Elicit({
  width: 540,
  height: 320,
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
      people: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
          valence: {
            type: "quantitative",
            domain: [-1, 1],
          },
          arousal: {
            type: "quantitative",
            domain: [-1, 1],
          },
        },
      },
      sways: {
        role: "links",
        // Each link runs from a person to someone whose
        // mood that person affects.
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  data: {
    people: [
      {
        id: "ana",
        x: 16,
        y: 72,
        valence: 0.7,
        arousal: 0.3,
      },
      {
        id: "ben",
        x: 50,
        y: 22,
        valence: -0.6,
        arousal: 0.5,
      },
      {
        id: "cy",
        x: 84,
        y: 72,
        valence: 0.1,
        arousal: -0.4,
      },
    ],
    sways: [
      { source: "ana", target: "ben" },
      { source: "ben", target: "cy" },
    ],
  },
  marks: [
    link({
      curve: "bezier",
      stroke: "#94a3b8",
      strokeWidth: 1.5,
      edits: [edit.network.rewire()],
    }),
    face({
      size: 34,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        mouthCurve: {
          field: "valence",
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
        eyeScale: { field: "arousal" },
        // A link leaves a face on the right or below,
        // and arrives on the left or above.
        ports: {
          value: {
            out: ["right", "bottom"],
            in: ["left", "top"],
          },
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```
