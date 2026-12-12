# Drawing nodes

> Source: https://elicitjs.github.io/marks/network/drawing/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`node()` draws a network’s nodes as dots with labels, and any other mark that draws a shape can draw them too, a `face` among them. Links meet the outline the mark draws. For the links themselves, their curves, arrowheads and labels, see [Drawing links](https://elicitjs.github.io/marks/network/links.md).

## API reference

### `node(options)`

Import `plot` from `elicitjs`. A dot with a label, as one mark — a preset over `composite`, so it desugars into an ordinary `point` and `text`. Not network-specific: point it at any table.

JSON keyword: `plot.node`

```ts
node({ channels, dx, dy, shape, size, format, table, edits, id }) → Mark[]
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | `x`/`y` are stated once for both parts. A `text` channel draws the label. Label channels (`fontSize`, `textAnchor`, `dx`, `dy`) go to the text; every other channel (`fill`, `stroke`, `size`, `symbol`) goes to the dot. |
| `dx / dy` | `number \| (d) => number` | `0 / -16` | The label’s offset from the dot in px, positive right and down. Both are label channels, so a field or a function sets them per row. |
| `shape` | `"circle" \| "square"` | `"circle"` | Passed to the dot. |
| `format` | `string \| fn` | `String` | Display formatter for the label: a d3-format string, or `(v) => string`. Display-only. |

Returns / emits: Add the edits you want. Put `move()` on `x`, `editText()` on `text`, and `edit.network.connect()` on a `ports` channel. An edit on `x`/`y` grabs the dot.

## What can be a node

Any mark that draws a shape at an `x` and a `y` can draw the nodes: `point`, `rect`, `text`, a `composite`, and the rest. Point it at the nodes table; channels, scales and edits work as usual. See [Which table a mark draws](https://elicitjs.github.io/schema.md#table).

Links meet the outline the mark draws, and a [`ports`](https://elicitjs.github.io/marks/network/ports.md#ports) channel puts ports on that outline, at the middle of each side:

| mark | a link meets |
| --- | --- |
| `point`, `node` | the dot's circle, or a square symbol's edges |
| `ellipse` | the ellipse, at `rx` and `ry` |
| `shape` | the shape it draws: a triangle's sides, a star's points |
| `rect`, `sticker` | the box's edges and its rounded corners |
| `text` | the box around the measured text, so an emoji or a word works |
| `face`, any `composite` placing parts in its [box](https://elicitjs.github.io/marks/composite.md#box) | its first part that draws a shape, such as a face's head; else the box's circle |
| any other `composite` | its first part that draws a shape |

A glyph puts `ports` on its main shape: its first shape part, else the box's circle. When a glyph draws a shape and a label, links meet the shape, so a `node()`'s links meet its dot. A mark you write yourself hands its outline over with its box (`nodeBox`): a polygon, `round` for an ellipse, or a `cornerRadius`.

### Example: Emoji as nodes

A plain text() mark draws the nodes, with ports on every side of each emoji.

Try: **Hover** an emoji and drag from a port to another to link them. **Drag** an emoji to move it. **Hover** a link and drag its end to re-point it, or into empty space to remove it.

```javascript
const chart = Elicit({
  width: 540, height: 260,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      feelings: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          emoji: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
        },
      },
      leadsTo: {
        role: "links",
        directed: true,
        fields: { source: { type: "source" }, target: { type: "target" } },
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
    link({ curve: "arc", curvature: 0.15, stroke: "#94a3b8", strokeWidth: 1.5, edits: [edit.network.rewire()] }),
    // A plain text mark is the node: its glyph's box is where links meet it.
    text({
      fontSize: 36,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        text: { field: "emoji" },
        ports: { value: true, edit: edit.network.connect() },
      },
    }),
  ],
});
mount(chart.dom());
```

## Faces as nodes

To draw the nodes with [`face`](https://elicitjs.github.io/marks/face.md), give it `x` and `y` columns on the nodes table and put the `ports` channel on it. Here a link leaves by the right or the bottom and arrives by the left or the top. The face keeps its own edits: `move` on the head, and `slide` on the mouth.

### Example: Whose mood rubs off on whom

face() over a network's nodes table, with ports out on the right and bottom and in on the left and top.

Try: **Hover** a face and drag from a port to another face to link them. **Drag** a mouth to change the mood, or a face to move it.

```javascript
const chart = Elicit({
  width: 540, height: 320,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      people: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
          valence: { type: "quantitative", domain: [-1, 1] },
          arousal: { type: "quantitative", domain: [-1, 1] },
        },
      },
      sways: {
        role: "links",
        // Whose mood rubs off on whom.
        directed: true,
        fields: { source: { type: "source" }, target: { type: "target" } },
      },
    },
  },
  data: {
    people: [
      { id: "ana", x: 16, y: 72, valence: 0.7, arousal: 0.3 },
      { id: "ben", x: 50, y: 22, valence: -0.6, arousal: 0.5 },
      { id: "cy", x: 84, y: 72, valence: 0.1, arousal: -0.4 },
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
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        mouthCurve: { field: "valence", edit: slide({ axis: "y", increase: "up" }) },
        eyeScale: { field: "arousal" },
        // A link leaves a face on the right or below, and arrives on the left or above.
        ports: {
          value: { out: ["right", "bottom"], in: ["left", "top"] },
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```
