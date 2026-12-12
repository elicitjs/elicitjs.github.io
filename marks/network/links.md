# Drawing links

> Source: https://elicitjs.github.io/marks/network/links/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`link()` draws one line per row of a links table, between the two nodes the row references. `curve` sets the line’s shape, `arrow`, `sourceArrow` and `targetArrow` its ends, and the link row’s own columns drive its style and its label.

## API reference

### `link(options)`

Import `plot` from `elicitjs`. One line per row of the links table, drawn between the two nodes it references.

JSON keyword: `plot.link`

```ts
link({ channels, curve, curvature, spread, arrow, sourceArrow, targetArrow, arrowSize, inset, sourceInset, targetInset, loopRadius, cornerRadius, sourceSide, targetSide, sourceOffset, targetOffset, dock, gap, labelBackground, labelPadding, labelRadius, labelOpacity, format, handles, handleSize, handleColor, table, edits, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | All optional. The links table’s schema names the two ends, so no channel does. `x`/`y` say how a *node* is positioned (default: the node table’s `x` and `y`). `text` draws a label on the path. `curve`, `arrow`, `sourceArrow`, `targetArrow` and `arrowSize` take a column, so one mark can draw several kinds of connector. Style channels (`stroke`, `strokeWidth`, `strokeDash`, `opacity`) read the link row. `sourceSide`/`targetSide` and `sourceOffset`/`targetOffset` with a `field` name the columns a connection writes its sides and places to. |
| `curve` | `"line" \| "step" \| "stepBefore" \| "stepAfter" \| "orthogonal" \| "arc" \| "bezier"` | `"line"` | The connector’s shape. `step` and its two variants are right-angled elbows drawn between node centres; `orthogonal`is the flowchart elbow, docked to each node’s box edge. `arc` is a quadratic bow and `bezier` a cubic with square tangents. A link whose source and target are the same node draws a loop whatever you set here. |
| `curvature` | `number \| "auto"` | `"auto"` | How far a link bows, as a fraction of its length. `"auto"` reads it off the data: links sharing a pair of nodes fan apart, and a pair joined by one link stays straight. A number bows every link by that amount. |
| `spread` | `number` | `0.16` | The gap between adjacent links of one pair under `curvature: "auto"`. |
| `arrow` | `"auto" \| "none" \| "target" \| "source" \| "both"` | `"auto"` | Which ends carry a marker. `"auto"` draws one at the target end when the links table declares `directed: true`, and none otherwise. `true` and `false` are accepted for `"target"` and `"none"`. |
| `sourceArrow / targetArrow` | `"triangle" \| "open" \| "dot" \| "circle" \| "diamond" \| "bar" \| "one" \| "onlyOne" \| "zeroOrOne" \| "many" \| "oneOrMany" \| "zeroOrMany"` | `"triangle"` | The marker an end draws, where `arrow` puts one. Reads per row; as a channel, from a categorical column whose values are marker names. An unknown name logs a warning and draws a triangle. See [Arrowheads and markers](#markers). |
| `arrowSize` | `number` | `8` | A marker’s size in px: a triangle’s length and width. Every marker is drawn on it. Reads per row. The line stops where a solid marker begins, so the tip touches the node’s outline. |
| `loopRadius` | `number` | `22` | How far a self-loop reaches out from its node, in px. More loops on one node take other edges, then nest. |
| `inset` | `number` | `0` | The connection buffer: how far from a node’s outline a link stops, in px, along the link’s own direction there. `sourceInset` and `targetInset` set each end separately. An end at a port touches the port. With no node mark, it is measured from the node’s position. |
| `cornerRadius` | `number` | `8` | Rounds the turns of a `"orthogonal"` connector, in px. `0` draws square corners. |
| `sourceSide` | `"auto" \| "top" \| "right" \| "bottom" \| "left"` | `"auto"` | Which side the connector leaves the source node by. `"auto"` (the default) leaves it unpinned: it meets the facing port, or a node without ports as `dock` says. A named side pins it there. `targetSide` does the same for the other end. Both read per row like `curve`. As a channel with a `field`, the column is also what `connect` and `rewire` write. |
| `sourceOffset` | `number \| channel` | `unset` | Where along its side the source end sits, as a fraction of the side from its middle, `-0.5` to `0.5` (the corners); the node’s outline stops it at its edge. Positive runs clockwise around the box. Unset, ends sharing a side spread `gap` px apart. `targetOffset` does the same for the other end. Both read per row like a side, and neither writes to the dataset. |
| `dock` | `"auto" \| "side" \| "slide" \| channel` | `"auto"` | How an unpinned end meets a node without ports. `"side"`: on the side facing the other node. `"slide"`: on the outline, where the line toward the other end leaves it. `"auto"` is `"side"` for `"orthogonal"` and `"slide"` for the other curves. Reads per row like `curve`; see [Where a link meets a node](https://elicitjs.github.io/marks/network/ports.md#routing). |
| `gap` | `number` | `10` | The space kept between links, in px. Ends sharing a side of a node spread this far apart, ordered so they don’t cross by the node, and parallel legs of `"orthogonal"` links run this far apart. `0` puts them on one line. |
| `labelBackground` | `boolean \| string` | `true` | A plate behind `channels.text`, so a label sitting on its own connector stays readable. `true` uses the theme’s backdrop, which reads as a gap in the line; a colour string sets it outright; `false` draws the text alone. |
| `labelOpacity` | `number` | `0.9` | The plate’s fill opacity — lower it to let the connector show through. |
| `labelPadding` | `number` | `3` | Space between the label and the plate’s edge, in px. |
| `labelRadius` | `number` | `3` | The plate’s corner radius, in px. |
| `sourceInset / targetInset` | `number` | `inset` | Override `inset` for one end only. |
| `targetOffset` | `number \| channel` | `unset` | Where along its side the target end sits; see `sourceOffset`. |
| `targetSide` | `"auto" \| "top" \| "right" \| "bottom" \| "left"` | `"auto"` | Which side the connector enters the target node by; see `sourceSide`. |
| `format` | `string \| fn` | `String` | Display formatter for `channels.text`: a d3-format string, or `(v) => string`. It formats the label; the column keeps its value. |
| `handles` | `boolean \| 'hit'` | `true` | Endpoint grips, drawn where a channel carries an edit. `'hit'` keeps the grip grabbable and invisible. |
| `handleSize` | `number` | `5` | Pixel radius of each endpoint grip. |
| `handleColor` | `string` | `theme` | Grip fill. Defaults to the theme’s `handle` colour. |
| `table` | `string` | `the only links table` | Which links table to draw, by name. A dataset with one needs no `table`, whatever you called it. With several, a nesting table among them, a `link` that names none warns and draws nothing. |

## Connector styles

`curve` sets a link's shape:

| `curve` | shape |
| --- | --- |
| `"line"` | straight segment (the default) |
| `"step"` | right-angled elbow, turning midway |
| `"stepBefore"` / `"stepAfter"` | elbow turning at the source / at the target |
| `"orthogonal"` | elbow that leaves each node square out of one of its edges |
| `"arc"` | quadratic bow to one side |
| `"bezier"` | cubic with square tangents |

The `"step"` kinds turn on the straight line between two node positions. `"orthogonal"` leaves and arrives perpendicular to an edge of the node's shape, and routes round the nodes in its way; see [Orthogonal routing](https://elicitjs.github.io/marks/network/ports.md#orthogonal). `cornerRadius` rounds its turns (default `8`; `0` is square).

Give `curve` a column to mix shapes in one mark:

```js
link({ channels: { curve: { field: "kind" } } })
```

Any column works, or `{ fn: d => … }` to map one. `arrow` reads a column the same way, so one field can drive both shape and arrowheads. Each marker sits on its end along the line's own direction there, on every curve.

`curvature` sets how far a link bows. The default, `"auto"`, fans out links that share a pair of nodes and keeps a lone link straight. On a directed network every link bows to the same side of its direction, so `a → b` and `b → a` separate. Pass a number to bow every link equally, and `spread` to change the gap `"auto"` leaves between siblings.

Under `"auto"`, a lone `"arc"` draws straight. A `"line"` with curvature draws as an arc, so links sharing a pair fan apart on a plain `link()`.

A link whose source and target are the same node draws a loop; see [Parallel links and loops](https://elicitjs.github.io/marks/network/types.md#multi).

A `click` edit such as `reverse` or `remove` responds anywhere along the line.

### Example: Connector shapes

One link() mark, a kind column driving curve, at a fixed curvature: 0.1.

Try: **Click** a connector to step it to the next shape in the `kind` domain. The label is the column, so it changes with it — and stepping one to `line` draws an arc, since this mark sets a curvature.

```javascript
const chart = Elicit({
  width: 460, height: 330,
  margins: { top: 18, right: 34, bottom: 18, left: 34 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
      },
      links: {
        source: { type: "source" },
        target: { type: "target" },
        kind: {
          type: "categorical",
          domain: ["line", "step", "stepBefore", "stepAfter", "orthogonal", "arc", "bezier"],
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "l1", x: 6, y: 92 }, { id: "r1", x: 94, y: 82 },
      { id: "l2", x: 6, y: 73 }, { id: "r2", x: 94, y: 63 },
      { id: "l3", x: 6, y: 54 }, { id: "r3", x: 94, y: 44 },
      { id: "l4", x: 6, y: 35 }, { id: "r4", x: 94, y: 25 },
      { id: "l5", x: 6, y: 16 }, { id: "r5", x: 94, y: 6 },
    ],
    links: [
      { source: "l1", target: "r1", kind: "step" },
      { source: "l2", target: "r2", kind: "stepBefore" },
      { source: "l3", target: "r3", kind: "stepAfter" },
      { source: "l4", target: "r4", kind: "arc" },
      { source: "l5", target: "r5", kind: "bezier" },
    ],
  },
  marks: [
    link({
      motion: true,
      inset: 4,
      stroke: "#50AEB7",
      strokeWidth: 2,
      // A fixed bow. These links share no pair of nodes, so "auto" would leave
      // every one of them flat — including the arc, whose only parameter this is.
      curvature: 0.1,
      fontSize: 11,
      channels: {
        curve: { field: "kind" },
        text: { field: "kind" },
      },
      edits: [cycle({ channels: ["curve"] })],
    }),
    point({ size: 4, fill: "#94A5B3", channels: { x: { field: "x" }, y: { field: "y" } } }),
  ],
});
mount(chart.dom());
```

## Arrowheads and markers

`arrow` says which ends carry a marker: `"target"`, `"source"`, `"both"` or `"none"`. `"auto"` (the default) puts one at the target end when the links table is `directed: true`.

`sourceArrow` and `targetArrow` name the marker each end draws (default `"triangle"`):

| name | marker |
| --- | --- |
| `"triangle"` | a filled arrowhead |
| `"open"` | an open V |
| `"dot"` / `"circle"` | a filled / a hollow circle |
| `"diamond"` | a filled diamond |
| `"bar"` | a bar across the line, against the node |
| `"one"` / `"onlyOne"` / `"zeroOrOne"` | crow’s foot ends: one bar, two bars, a ring and a bar |
| `"many"` / `"oneOrMany"` / `"zeroOrMany"` | crow’s foot ends: a foot, a bar and a foot, a ring and a foot |

A crow’s foot reads from the node out: the symbol against the node is the most rows (a bar is one, a foot is many), the one further out the fewest (a ring is zero, a bar is one).

Both read per row, like `curve`. To read them from the data, give the links table a categorical column whose domain is marker names, and name it on the channel with no scale:

```js
links: { fields: { source: { type: "source" }, target: { type: "target" },
  end: { type: "categorical", domain: ["one", "many"] } } }

link({ arrow: "target", channels: { targetArrow: { field: "end" } } })
```

An unknown name logs a warning and draws a triangle. `arrowSize` sets the marker’s size in px (default `8`), and reads per row too. Every marker is drawn on that one size, so a triangle and a crow’s foot match. The line stops where a solid marker begins and runs on under a crow’s foot, and the marker’s tip touches the node’s outline.

### Example: Markers

One link() mark, an end column driving targetArrow, at arrowSize: 10.

Try: **Drag** a block to turn a link: its marker turns with it.

```javascript
// Every marker name, one link each: six arrowheads, then the crow's foot ends.
const names = [
  "triangle", "open", "dot", "circle", "diamond", "bar",
  "one", "onlyOne", "zeroOrOne", "many", "oneOrMany", "zeroOrMany",
];

const chart = Elicit({
  width: 520, height: 280,
  margins: { top: 20, right: 20, bottom: 20, left: 20 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
      },
      links: {
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          end: { type: "categorical", domain: names },
        },
      },
    },
  },
  // Two columns of six. Each link runs left to right into a small block.
  data: {
    nodes: names.flatMap((name, i) => {
      const x = i < 6 ? 0 : 56;
      const y = 95 - (i % 6) * 18;
      return [
        { id: name + ".from", x: x + 2, y },
        { id: name, x: x + 40, y },
      ];
    }),
    links: names.map((name) => ({ source: name + ".from", target: name, end: name })),
  },
  marks: [
    link({
      arrow: "target",
      arrowSize: 10,
      strokeWidth: 1.5,
      fontSize: 11,
      channels: {
        targetArrow: { field: "end" },
        text: { field: "end" },
      },
    }),
    rect({
      fill: "#E2E8F0",
      stroke: "#64748B",
      cornerRadius: 2,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"] }) },
        y: { field: "y" },
        width: { value: 10 },
        height: { value: 26 },
      },
    }),
  ],
});
mount(chart.dom());
```

## Link attributes

A link row is a row like any other. Give the links table columns, then encode them on `link()`'s style channels or edit them with `set`, `cycle` and `editText`.

`stroke` and `strokeWidth` paint the connector and its markers. `strokeDash` dashes the connector: a dash string such as `"4 2"`, or a categorical column, which takes a dash pattern per value. `opacity` fades the whole link. Each takes a constant, a column or a `{ fn }`, as on any mark:

```js
link({
  channels: {
    strokeWidth: { field: "trust", scale: { range: [1, 6] } },
    strokeDash: { field: "kind" },
  },
})
```

### Example: Link attributes

A link's own columns drive its width, its colour and its label.

Try: **Double-click** a connector to retype its label. **Drag** a name to move it — the connectors and their labels follow.

```javascript
const chart = Elicit({
  width: 460, height: 290,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      people: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          name: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
        },
      },
      ties: {
        role: "links",
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          note: { type: "categorical", open: true },
          trust: { type: "quantitative", domain: [0, 1] },
        },
      },
    },
  },
  data: {
    people: [
      { id: "a", name: "Ana", x: 18, y: 70 },
      { id: "b", name: "Ben", x: 80, y: 72 },
      { id: "c", name: "Cleo", x: 50, y: 20 },
    ],
    ties: [
      { source: "a", target: "b", note: "worked together", trust: 0.9 },
      { source: "b", target: "c", note: "met once", trust: 0.25 },
    ],
  },
  marks: [
    link({
      inset: 3,
      fontSize: 11,
      channels: {
        strokeWidth: { field: "trust", scale: { range: [1, 6] } },
        stroke: { field: "trust", scale: { scheme: "ddramp" } },
        text: { field: "note" },
      },
      edits: [editText()],
    }),
    node({
      size: 10,
      fill: "#20555A",
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"] }) },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Labels

`channels.text` draws a label on the connector. `fill` paints it (default: the theme's ink), and `format` formats it for display while the column keeps its value. The label takes `editText()` as a `text` mark does: double-click anywhere along the connector to open the editor, as in [Link attributes](#attributes) above.

A label sits on its connector’s longest straight stretch, a level one first, since it reads along it. It keeps clear of nodes, markers, other labels and the other links’ lines, sliding along its connector to find room. Along its own line it keeps a few px more from a marker, so a plate never touches a crow’s foot. Where there is none, it sits at the connector’s middle.

A plate behind the label masks the line, so the label reads as a gap in it. `labelBackground` sets it: `true` (the default) uses the theme's backdrop, a colour string any other plate, and `false` draws the text alone. On a theme with a transparent backdrop, `true` uses the theme's `handleStroke`, the colour it sets for the page behind a handle. A hollow marker, such as `circle` or the ring of `zeroOrMany`, is filled with the same colour:

```js
link({ labelBackground: "#EDE9FE", labelRadius: 8, channels: { text: { field: "note" } } })
```

`labelOpacity` (default `0.9`) sets how much of the connector shows through. `labelPadding` and `labelRadius` size the plate.

## Where a link meets its node

A link meets the outline its node mark draws, and a marker’s tip touches it. `inset` stops the link short of the outline, in px (default `0`); `sourceInset` and `targetInset` set each end.

`dock` sets where an end sits on a node without ports: `"slide"` where the line toward the other end leaves the outline, `"side"` on the side that faces the other node. The default, `"auto"`, is `"side"` for an `"orthogonal"` curve and `"slide"` for every other. Ends sharing a side spread `gap` px apart (default `10`), ordered so they don’t cross by the node.

`sourceSide` and `targetSide` pin an end to `"top"`, `"right"`, `"bottom"` or `"left"`, and `sourceOffset` and `targetOffset` place it along that side. Ports, recording sides in the data and placing ends by hand are on [Ports and routing](https://elicitjs.github.io/marks/network/ports.md#routing).

### Example: Ends on the facing side

Stickers, and bezier links with dock: "side" and gap: 14.

Try: **Drag** *Test* above *Plan*: its link moves from *Plan*’s right side to its top. **Drag** *Build* below *Test* and the ends on *Plan*’s right side spread to make room.

```javascript
const chart = Elicit({
  width: 460, height: 300,
  margins: { top: 20, right: 20, bottom: 20, left: 20 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      steps: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
        },
      },
      flows: {
        role: "links",
        directed: true,
        fields: { source: { type: "source" }, target: { type: "target" } },
      },
    },
  },
  data: {
    steps: [
      { id: "Plan", x: 18, y: 50 },
      { id: "Build", x: 78, y: 86 },
      { id: "Test", x: 78, y: 50 },
      { id: "Ship", x: 78, y: 14 },
    ],
    flows: [
      { source: "Plan", target: "Build" },
      { source: "Plan", target: "Test" },
      { source: "Plan", target: "Ship" },
      { source: "Build", target: "Test" },
    ],
  },
  marks: [
    link({
      motion: true,
      curve: "bezier",
      // Each end sits on the side that faces the other node.
      dock: "side",
      // Ends sharing a side sit 14px apart.
      gap: 14,
      // Stop 3px short of the outline.
      inset: 3,
      stroke: "#7A8B99",
      strokeWidth: 1.5,
    }),
    sticker({
      fill: "#EDF7F8",
      stroke: "#37919B",
      cornerRadius: 6,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        width: { value: 84 },
        height: { value: 40 },
        text: { field: "id" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Motion

With `motion: true` on the link, a link that changes shape eases into the new one in about 140 ms, its markers and label carried with it: a new `curve`, an end moving to another side, an orthogonal route gaining or losing a turn. The node in your hand and the end you drag follow the pointer at once; only the change of shape eases. The examples in [Connector styles](#curves) and [Where a link meets its node](#ends) set it: click a connector in the first to watch one change.
