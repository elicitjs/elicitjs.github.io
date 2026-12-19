# Drawing links

> Source: https://elicitjs.github.io/marks/network/links/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`link()` draws one line per row of a links table, between the two nodes that the row references. `curve` sets the line’s shape, and `arrow`, `sourceArrow` and `targetArrow` set the markers at its ends. Channels encode the link row’s own columns as the line’s style and label.

## API reference

### `link(options)`

Import `plot` from `elicitjs`. `link()` draws one line per row of the links table, between the two nodes that the row references.

JSON keyword: `plot.link`

```ts
link({ channels, curve, curvature, spread, arrow, sourceArrow, targetArrow, arrowSize, inset, sourceInset, targetInset, loopRadius, cornerRadius, sourceSide, targetSide, sourceOffset, targetOffset, dock, gap, labelBackground, labelPadding, labelRadius, labelOpacity, format, handles, handleSize, handleColor, table, edits, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | Every channel is optional. The schema of the links table names the two ends, so no channel names them. `x` and `y` set how a *node* is positioned, and default to the `x` and `y` columns of the nodes table. `text` draws a label on the path. `curve`, `arrow`, `sourceArrow`, `targetArrow` and `arrowSize` take a column, so one mark can draw several kinds of connector. The style channels, `stroke`, `strokeWidth`, `strokeDash` and `opacity`, read the link row. When `sourceSide`, `targetSide`, `sourceOffset` or `targetOffset` names a `field`, a connection writes the end’s side or place to that column. |
| `curve` | `"line" \| "step" \| "stepBefore" \| "stepAfter" \| "orthogonal" \| "arc" \| "bezier"` | `"line"` | Sets the connector’s shape. `step` and its two variants draw right-angled elbows between the node positions. `orthogonal` draws a flowchart elbow that docks to an edge of each node’s box. `arc` draws a quadratic curve, and `bezier` draws a cubic curve whose ends leave along the horizontal or the vertical. A link whose source and target name the same node draws a loop, whatever `curve` says. |
| `curvature` | `number \| "auto"` | `"auto"` | Sets how far a link bows, as a fraction of its length. `"auto"` sets the bow from the rows: links that share a pair of nodes fan apart, and a pair joined by one link stays straight. A number bows every link by that amount. |
| `spread` | `number` | `0.16` | Sets the gap between adjacent links of one pair under `curvature: "auto"`. |
| `arrow` | `"auto" \| "none" \| "target" \| "source" \| "both"` | `"auto"` | Sets which ends carry a marker. `"auto"` draws a marker at the target end when the links table declares `directed: true`, and no marker otherwise. `true` stands for `"target"`, and `false` stands for `"none"`. |
| `sourceArrow / targetArrow` | `"triangle" \| "open" \| "dot" \| "circle" \| "diamond" \| "bar" \| "hollowTriangle" \| "hollowDiamond" \| "one" \| "onlyOne" \| "zeroOrOne" \| "many" \| "oneOrMany" \| "zeroOrMany"` | `"triangle"` | Names the marker that an end draws, at each end where `arrow` puts a marker. The option reads per row. As a channel, the option reads a categorical column whose values are marker names. An unknown name logs a warning and draws a triangle. See [Arrowheads and markers](#markers). |
| `arrowSize` | `number` | `8` | Sets a marker’s size in px: a triangle’s length and width. Elicit.js draws every marker at this size, and reads the size per row. The line stops where a solid marker begins, and the marker’s tip touches the node’s outline. |
| `loopRadius` | `number` | `22` | Sets how far a self-loop reaches out from its node, in px. Further loops on one node take the other edges, then nest. |
| `inset` | `number` | `0` | Sets how far from a node’s outline a link stops, in px, measured along the link’s direction at that end. `sourceInset` and `targetInset` set each end separately. An end at a port touches the port. With no node mark, Elicit.js measures the inset from the node’s position. |
| `cornerRadius` | `number` | `8` | Rounds the turns of an `"orthogonal"` connector, in px. `0` draws square corners. |
| `sourceSide` | `"auto" \| "top" \| "right" \| "bottom" \| "left"` | `"auto"` | Sets the side by which the connector leaves the source node. `"auto"` leaves the end unpinned: the end meets the facing port, or meets a node without ports as `dock` sets. A named side pins the end to that side. `targetSide` does the same for the other end. Both options read per row, as `curve` does. As a channel with a `field`, the option names the column that `connect` and `rewire` write. |
| `sourceOffset` | `number \| channel` | `unset` | Sets where along its side the source end sits, as a fraction of the side from the side’s middle, from `-0.5` to `0.5` (the corners). The node’s outline can clamp the end further. A positive offset runs clockwise around the box. When the offset is unset, ends that share a side spread `gap` px apart. `targetOffset` does the same for the other end. Both options read per row, as a side does. When both the side channel and the offset channel of an end name a `field`, `connect` and `rewire` write the offset where an end lands on an edge. |
| `dock` | `"auto" \| "side" \| "slide" \| channel` | `"auto"` | Sets how an unpinned end meets a node without ports. `"side"` places the end on the side that faces the other node. `"slide"` places the end on the outline, where the line toward the other end leaves the outline. `"auto"` picks `"side"` for `"orthogonal"` and `"slide"` for the other curves. The option reads per row, as `curve` does. See [Where a link meets a node](https://elicitjs.github.io/marks/network/ports.md#routing). |
| `gap` | `number` | `10` | Sets the space kept between links, in px. Ends that share a side of a node spread `gap` apart, in an order that keeps the links from crossing next to the node. Parallel legs of `"orthogonal"` links run `gap` apart. `0` puts the ends on one side at one point and draws legs that share a line on top of each other. With `0`, orthogonal links between one pair of nodes still part by their `curvature`. |
| `labelBackground` | `boolean \| string` | `true` | Draws a plate behind `channels.text`, so a label that sits on its own connector stays readable. `true` fills the plate with the theme’s backdrop, which reads as a gap in the line. A colour string fills the plate with that colour. `false` draws the text without a plate. |
| `labelOpacity` | `number` | `0.9` | Sets the plate’s fill opacity. Lower the opacity to let the connector show through the plate. |
| `labelPadding` | `number` | `3` | Sets the space between the label and the plate’s edge, in px. |
| `labelRadius` | `number` | `3` | Sets the plate’s corner radius, in px. |
| `sourceInset / targetInset` | `number` | `inset` | Sets the inset of one end, in place of `inset`. |
| `targetOffset` | `number \| channel` | `unset` | Sets where along its side the target end sits, as `sourceOffset` does for the source end. |
| `targetSide` | `"auto" \| "top" \| "right" \| "bottom" \| "left"` | `"auto"` | Sets the side by which the connector enters the target node, as `sourceSide` does for the source end. |
| `format` | `string \| fn` | `String` | Formats `channels.text` for display: a d3-format string, or `(v) => string`. The label shows the formatted text, and the column keeps its value. |
| `handles` | `boolean \| 'hit'` | `true` | Draws a grip at each end that an edit writes. `'hit'` keeps the grip grabbable and invisible, and `false` removes the grip. |
| `handleSize` | `number` | `5` | Sets the radius of each endpoint grip, in px. |
| `handleColor` | `string` | `theme` | Sets the fill of each endpoint grip. Defaults to the theme’s `handle` colour. |
| `table` | `string` | `the only links table` | Names the links table to draw. When a dataset declares one links table, `link()` draws that table under any name. When a dataset declares several, a nesting table among them, a `link()` without `table` logs a warning and draws nothing. |

## Connector styles

`curve` sets the shape of a link:

| `curve` | shape |
| --- | --- |
| `"line"` | a straight segment (the default) |
| `"step"` | a right-angled elbow that turns midway |
| `"stepBefore"` / `"stepAfter"` | an elbow that turns at the source / at the target |
| `"orthogonal"` | an elbow that leaves and enters each node at a right angle to one of the node's edges |
| `"arc"` | a quadratic curve that bows to one side |
| `"bezier"` | a cubic curve whose ends leave along the horizontal or the vertical, whichever the link spans more |

The three `"step"` curves turn on the straight line between the two node positions. `"orthogonal"` leaves and enters each node at a right angle to an edge of the node's shape, and routes around the nodes in its path, as [Orthogonal routing](https://elicitjs.github.io/marks/network/ports.md#orthogonal) describes. `cornerRadius` rounds the turns of an `"orthogonal"` link and defaults to `8`. `cornerRadius: 0` draws square turns.

To draw several shapes with one mark, encode a column on the `curve` channel:

```js
link({ channels: { curve: { field: "kind" } } });
```

The `curve` channel takes any column, or `{ fn: d => … }` to compute the shape from the row. The `arrow` channel reads a column the same way, so one field can set both the shape and the arrowheads. On every curve, each marker points along the line's direction at its end.

`curvature` sets how far a link bows, as a fraction of the link's length. `curvature` defaults to `"auto"`, which fans out the links that share a pair of nodes and keeps a lone link straight. On a directed network, every link bows to the same side of its own direction, so `a → b` and `b → a` separate. A number bows every link by the same amount. `spread` sets the gap that `"auto"` leaves between the links of one pair.

Under `"auto"`, a lone `"arc"` draws straight. A `"line"` with a bow draws as an arc, so the links that share a pair fan apart on a plain `link()`.

A link whose source and target name the same node draws a loop, as [Parallel links and loops](https://elicitjs.github.io/marks/network/types.md#multi) describes.

A `click` edit, such as `reverse` or `remove`, fires on a click anywhere along the line.

### Example: Connector shapes

One link() mark encodes the kind column on curve, and curvature: 0.1 bows every link by the same amount.

Try: **Click** a connector to step its `kind` to the next shape in the domain. The label shows `kind`, so the label changes with the shape. A connector stepped to `line` draws as an arc, because the mark sets a curvature.

```javascript
const chart = Elicit({
  width: 460,
  height: 330,
  margins: {
    top: 18,
    right: 34,
    bottom: 18,
    left: 34,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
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
      },
      links: {
        source: { type: "source" },
        target: { type: "target" },
        kind: {
          type: "categorical",
          domain: [
            "line",
            "step",
            "stepBefore",
            "stepAfter",
            "orthogonal",
            "arc",
            "bezier",
          ],
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "l1", x: 6, y: 92 },
      { id: "r1", x: 94, y: 82 },
      { id: "l2", x: 6, y: 73 },
      { id: "r2", x: 94, y: 63 },
      { id: "l3", x: 6, y: 54 },
      { id: "r3", x: 94, y: 44 },
      { id: "l4", x: 6, y: 35 },
      { id: "r4", x: 94, y: 25 },
      { id: "l5", x: 6, y: 16 },
      { id: "r5", x: 94, y: 6 },
    ],
    links: [
      { source: "l1", target: "r1", kind: "step" },
      {
        source: "l2",
        target: "r2",
        kind: "stepBefore",
      },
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
      // Each link joins its own pair of nodes, so
      // `"auto"` would give every link a bow of 0 and
      // draw the arc straight. `curvature: 0.1` bows
      // every link by the same amount.
      curvature: 0.1,
      fontSize: 11,
      channels: {
        curve: { field: "kind" },
        text: { field: "kind" },
      },
      edits: [cycle({ channels: ["curve"] })],
    }),
    point({
      size: 4,
      fill: "#94A5B3",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Arrowheads and markers

`arrow` sets which ends carry a marker: `"target"`, `"source"`, `"both"` or `"none"`. `arrow` defaults to `"auto"`, which puts a marker at the target end when the links table declares `directed: true`.

`sourceArrow` and `targetArrow` name the marker that each end draws, and both default to `"triangle"`:

| name | marker |
| --- | --- |
| `"triangle"` | a filled arrowhead |
| `"open"` | an open V |
| `"dot"` / `"circle"` | a filled / a hollow circle |
| `"diamond"` | a filled diamond |
| `"hollowTriangle"` / `"hollowDiamond"` | a hollow triangle / a hollow diamond, as UML draws inheritance and aggregation; the line stops at its base |
| `"bar"` | a bar across the line, against the node |
| `"one"` / `"onlyOne"` / `"zeroOrOne"` | crow’s foot ends: one bar, two bars, a ring and a bar |
| `"many"` / `"oneOrMany"` / `"zeroOrMany"` | crow’s foot ends: a foot, a bar and a foot, a ring and a foot |

Read a crow’s foot from the node outward. The symbol against the node gives the most rows: a bar means one, and a foot means many. The symbol further out gives the fewest rows: a ring means zero, and a bar means one.

`sourceArrow` and `targetArrow` read per row, as `curve` does. To read the markers from the data, give the links table a categorical column whose domain lists marker names, and encode the column on the channel. The channel reads each marker name without a scale:

```js
links: { fields: { source: { type: "source" }, target: { type: "target" },
  end: { type: "categorical", domain: ["one", "many"] } } }

link({ arrow: "target", channels: { targetArrow: { field: "end" } } })
```

An unknown marker name logs a warning and draws a triangle. `arrowSize` sets the marker’s size in px, reads per row, and defaults to `8`. Elicit.js draws every marker at that one size, so a triangle and a crow’s foot match. The line stops where a solid marker begins and runs on under a crow’s foot. The marker’s tip touches the node’s outline.

### Example: Markers

One link() mark encodes the end column on targetArrow and draws every marker at arrowSize: 10.

Try: **Drag** a block to turn a link. The link’s marker turns with the line.

```javascript
// The chart draws one link for each of twelve marker
// names: six arrowheads, then six crow's foot ends.
const names = [
  "triangle",
  "open",
  "dot",
  "circle",
  "diamond",
  "bar",
  "one",
  "onlyOne",
  "zeroOrOne",
  "many",
  "oneOrMany",
  "zeroOrMany",
];

const chart = Elicit({
  width: 520,
  height: 280,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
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
      },
      links: {
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          end: {
            type: "categorical",
            domain: names,
          },
        },
      },
    },
  },
  // The nodes sit in two columns of six. Each link runs
  // left to right into a small block.
  data: {
    nodes: names.flatMap((name, i) => {
      const x = i < 6 ? 0 : 56;
      const y = 95 - (i % 6) * 18;
      return [
        { id: name + ".from", x: x + 2, y },
        { id: name, x: x + 40, y },
      ];
    }),
    links: names.map((name) => ({
      source: name + ".from",
      target: name,
      end: name,
    })),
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
        x: {
          field: "x",
          edit: move({ channels: ["x", "y"] }),
        },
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

A link row holds columns like any other row. Encode the columns of the links table on the style channels of `link()`, or edit the columns with `set`, `cycle` and `editText`.

`stroke` and `strokeWidth` paint the connector and its markers. `strokeDash` dashes the connector, from a dash string such as `"4 2"` or from a categorical column, which assigns a dash pattern to each value. `opacity` fades the whole link. Each of the four channels takes a constant, a column or a `{ fn }`, as on any mark:

```js
link({
  channels: {
    strokeWidth: {
      field: "trust",
      scale: { range: [1, 6] },
    },
    strokeDash: { field: "kind" },
  },
});
```

### Example: Link attributes

The trust column sets the width and the colour of each link, and the note column sets the link's label.

Try: **Double-click** a connector to retype its label. **Drag** a dot to move the person, and the connectors and their labels follow.

```javascript
const chart = Elicit({
  width: 460,
  height: 290,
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
          name: {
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
      ties: {
        role: "links",
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          note: {
            type: "categorical",
            open: true,
          },
          trust: {
            type: "quantitative",
            domain: [0, 1],
          },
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
      {
        source: "a",
        target: "b",
        note: "worked together",
        trust: 0.9,
      },
      {
        source: "b",
        target: "c",
        note: "met once",
        trust: 0.25,
      },
    ],
  },
  marks: [
    link({
      inset: 3,
      fontSize: 11,
      channels: {
        strokeWidth: {
          field: "trust",
          scale: { range: [1, 6] },
        },
        stroke: {
          field: "trust",
          scale: { scheme: "ddramp" },
        },
        text: { field: "note" },
      },
      edits: [editText()],
    }),
    node({
      size: 10,
      fill: "#20555A",
      channels: {
        x: {
          field: "x",
          edit: move({ channels: ["x", "y"] }),
        },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Labels

`channels.text` draws a label on the connector. `fill` paints the label and defaults to the theme’s ink. `format` formats the label for display, and the column keeps its value. The label takes `editText()` as a `text` mark does: double-click anywhere along the connector to open the editor, as in [Link attributes](#attributes) above.

Elicit.js places each label on the longest straight stretch of its connector, and counts a horizontal stretch double, because a label reads along the line. The label slides along its connector to keep clear of nodes, markers, other labels and the lines of other links. Along its own line, the label keeps 4 px more from a marker, so a plate never touches a crow’s foot. When the connector has no clear stretch, the label sits at the connector’s middle.

A plate behind the label masks the line, so the label reads as a gap in the line. `labelBackground` sets the plate and defaults to `true`, which fills the plate with the theme’s backdrop. A colour string fills the plate with that colour, and `false` draws the text without a plate. On a theme with a transparent backdrop, `true` uses the theme’s `handleStroke`, the page colour that the theme sets behind a handle. Elicit.js fills a hollow marker, such as `circle` or the ring of `zeroOrMany`, with the same colour:

```js
link({
  labelBackground: "#EDE9FE",
  labelRadius: 8,
  channels: { text: { field: "note" } },
});
```

`labelOpacity` sets the plate’s fill opacity and defaults to `0.9`. Lower `labelOpacity` to let more of the connector show through the plate. `labelPadding` sets the space between the label and the plate’s edge, and `labelRadius` sets the plate’s corner radius. Both are in px and default to `3`.

## Where a link meets its node

A link meets the outline that its node mark draws, and a marker’s tip touches the outline. `inset` stops the link short of the outline, in px, and defaults to `0`. `sourceInset` and `targetInset` set the inset of one end.

`dock` sets where an unpinned end sits on a node without ports:

- `"slide"` places the end where the line toward the other end leaves the outline.
- `"side"` places the end on the side that faces the other node.
- `"auto"`, the default, picks `"side"` for an `"orthogonal"` curve and `"slide"` for every other curve.

Ends that share a side spread `gap` px apart, in an order that keeps the links from crossing next to the node. `gap` defaults to `10`.

`sourceSide` and `targetSide` pin an end to `"top"`, `"right"`, `"bottom"` or `"left"`. `sourceOffset` and `targetOffset` place an end along its side. [Ports and routing](https://elicitjs.github.io/marks/network/ports.md#routing) covers ports, sides recorded in the data and ends placed by hand.

### Example: Ends on the facing side

Stickers draw the steps. The bezier links set dock: "side", so each end sits on the side that faces the other node, and gap: 14 spaces the ends on one side 14 px apart.

Try: **Drag** *Test* above *Plan*: the link from *Plan* to *Test* moves from *Plan*’s right side to *Plan*’s top. **Drag** *Build* below *Test*, and the ends on *Plan*’s right side change order, so the three links leave *Plan* without crossing.

```javascript
const chart = Elicit({
  width: 460,
  height: 300,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      steps: {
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
        },
      },
      flows: {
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
      // Each end sits on the side that faces the other
      // node.
      dock: "side",
      // Ends that share a side sit 14 px apart.
      gap: 14,
      // Each link stops 3 px short of the outline.
      inset: 3,
      stroke: "#7A8B99",
      strokeWidth: 1.5,
    }),
    sticker({
      fill: "#EDF7F8",
      stroke: "#37919B",
      cornerRadius: 6,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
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

With `motion: true` on `link()`, a link that changes shape eases into the new shape, and the link’s markers and label move with the line. The change of shape takes 0.65 of the spec’s `motion.duration`: about 140 ms at the default of 220 ms. A link changes shape when the link takes a new `curve`, when an end moves to another side, or when an orthogonal route gains or loses a turn. The node and the end that you drag follow the pointer at once, and only the change of shape eases. The examples in [Connector styles](#curves) and [Where a link meets its node](#ends) set `motion: true`. Click a connector in the first example to watch the shape change.
