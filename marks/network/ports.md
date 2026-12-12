# Ports and routing

> Source: https://elicitjs.github.io/marks/network/ports/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A link meets the outline its node mark draws. `dock` says how an end finds its place on it, `gap` spreads ends that share a side, a `ports` channel puts dots on a node’s sides where links start and end, and `sourceSide` and `targetSide` pin or record which side each end uses.

## API reference

### `channels.ports`

A channel on the mark that draws the nodes — `point`, `ellipse`, `rect`, `text`, `sticker`, `node`, `face` or a `composite`. It puts a dot on the edges a link may use, on the shape the mark draws. Put `edit.network.connect()` on it to drag new links from the dots.

```ts
ports: { value | fn | field, edit }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `true \| side \| side[] \| { out, in }` |   | Which edges get a dot. `true` is all four, either way. A side or a list of sides is those edges, either way. `{ out, in }` splits them on a directed network: links leave by `out` and arrive by `in`. `false` is none. Use `fn` or `field` to vary it per node. |
| `edit` | `Edit` | `none` | `edit.network.connect()` starts a link from a dot. With no edit, the dots appear while you drag a link’s end, as places to drop it. |

Returns / emits: Dots show where a link can go. Hover a node to see the edges a link can leave by. During a drag, the dots that accept the link light up.

## Where a link meets a node

A link meets the **outline** the node mark draws: a dot's circle, an ellipse, a rect's edges and rounded corners, a sticker's paper, a shape's triangle or star, a face's head. Port dots sit on the same outline, and a link dropped on a node lands only inside it. With no node mark, a link ends at each node's position.

Each end of a link is in one of four states, the first that applies:

- **Pinned.** `sourceSide` or `targetSide` names its side.
- **At a port.** The node has [ports](#ports). The end takes the usable port that faces the other node.
- **On a side.** `dock` is `"side"`. The end sits on the side that faces the other node.
- **Sliding.** `dock` is `"slide"`. The end sits where the line toward the other end leaves the outline, and moves smoothly as the nodes move.

`dock` sets how an unpinned end meets a node without ports:

| `dock` | an unpinned end |
| --- | --- |
| `"auto"` (default) | `"side"` for `curve: "orthogonal"`, `"slide"` for every other curve |
| `"side"` | on the side facing the other node, spread with the other ends on that side |
| `"slide"` | on the outline, where the line toward the other end leaves it |

The side that **faces** the other node depends on the space between the two boxes. Apart on x only, it is the left or right side; apart on y only, the top or bottom. Apart on both, the side follows the axis the other links at its two nodes run along, so a left-to-right flow uses left and right sides and a top-down tree uses top and bottom. Only those links count, so moving one node never turns the ends of a link between two others. An end changes side only where one box stops overlapping the other on an axis. Ports use the same rule: an end takes the facing port, else the facing port on the other axis.

To place a side end, the link starts on that side of the node's box and moves inward until it touches the outline. `top` on a triangle is its apex.

`gap` is the space kept between links, in px (default `10`). Ends on the same side of a node, at its middle or at its port, spread `gap` px apart. They are ordered by where each link heads, so links don't cross by the node: toward the other end, or for a curve, toward its bend. They pack closer when the side is too short. `gap: 0` puts them on one point.

`sourceOffset` and `targetOffset` place an end along its side, as a fraction of the side from its middle, from `-0.5` to `0.5` (the corners). Positive runs clockwise: right along the top, down the right, left along the bottom, up the left. An end placed past the outline's reach on that side stops at its edge. An end with an offset keeps it and is left out of the spread. On a sliding end, the offset moves it along the side it slid to.

### Example: Docking on the outline

Shape nodes. The hub's two links slide; the rest sit on the sides that face each other, spread 8px apart.

Try: **Drag** the circle round the triangle: its link slides round both outlines. **Drag** the square straight above the triangle: the two links into it move from its left side to its bottom, and spread there. The arrowheads touch the shapes.

```javascript
const chart = Elicit({
  width: 520, height: 320,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      stations: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          kind: { type: "categorical", domain: ["circle", "triangle", "star", "diamond", "square"] },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
        },
      },
      feeds: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          // How each link's unpinned ends meet their nodes.
          dock: { type: "categorical", domain: ["slide", "side"] },
        },
      },
    },
  },
  data: {
    stations: [
      { id: "hub", kind: "circle", x: 12, y: 50 },
      { id: "north", kind: "triangle", x: 46, y: 70 },
      { id: "south", kind: "star", x: 46, y: 22 },
      { id: "sink", kind: "square", x: 88, y: 66 },
      { id: "east", kind: "diamond", x: 88, y: 26 },
    ],
    feeds: [
      { source: "hub", target: "north", dock: "slide" },
      { source: "hub", target: "south", dock: "slide" },
      { source: "north", target: "east", dock: "side" },
      { source: "north", target: "sink", dock: "side" },
      { source: "south", target: "sink", dock: "side" },
      { source: "south", target: "east", dock: "side" },
    ],
  },
  marks: [
    link({
      motion: true,
      stroke: "#7A8B99",
      strokeWidth: 1.5,
      // Ends sharing a side sit 8px apart.
      gap: 8,
      channels: { dock: { field: "dock" } },
    }),
    shape({
      size: 22,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        symbol: { field: "kind", scale: { range: ["circle", "triangle", "star", "diamond", "square"] } },
        fill: { field: "kind", scale: { range: ["#50AEB7", "#7DB86B", "#F2C14E", "#EE7B5E", "#9C8ADE"] } },
      },
    }),
  ],
});
mount(chart.dom());
```

`inset` sets how far from a node's outline a link stops, in px (default `0`). `sourceInset` and `targetInset` set each end. An end at a port touches the port. An arrowhead fits in the gap, its tip on the outline. Both back off along the link's own direction at that end.

`"line"` and `"bezier"` connectors meet the outline too, and a bezier leaves a side end square-on. An `"orthogonal"` connector routes between its ends; see [Orthogonal routing](#orthogonal).

A node turned by `angle` turns its sides and ports with it, and a side names the node's own side. An `"orthogonal"` connector runs on the screen's axes, so a side on a turned node is the side of the space it takes on screen, and the end still touches the turned outline.

## Orthogonal routing

An `"orthogonal"` connector leaves each end square to its side, runs a short stub straight out, and joins the two stubs with the fewest turns that keep clear of every node in the way:

- Two facing ends nearly in line, each alone on its side and not at a port, slide along the flat part of their sides to meet in one straight leg.
- Ends further apart join with a Z, its middle leg halfway between the two nodes.
- A node in the way sends the link round it. The leg that passes it keeps a stub’s length off, so where it crosses another link’s stub it misses that link’s marker.

A route depends only on its two ends and the nodes near it. Moving a node redraws only the links it was in the way of, and a link changes shape only where an end changes side or a node starts or stops blocking it. Two nodes with the same centre have no side facing each other, so no link is drawn between them, and a warning says so.

With `motion: true` on the link, a link that changes shape eases into the new one in about 140 ms, its markers and label carried with it. The node in your hand and the end you drag follow the pointer at once; only the change of shape eases.

`gap` (default `10`) is also the space between parallel links. Legs of different links on one line spread `gap` px apart, in the order that lets them part without crossing. Where two links must cross, they cross away from the nodes.

Where two boxes overlap on one axis and a link must leave both by sides on that axis, as ports on the left and right of field rows in stacked tables do, both ends take the same side, the one where the boxes’ edges are closer. The link loops round beside them instead of crossing between them.

In a chart that draws [containers](https://elicitjs.github.io/marks/hierarchy/containers.md), a link crosses the walls of the containers that hold its two ends and leaves them by the shortest way. Every other container is a node in its way, and so is every row inside a container the link enters. See [A data model](https://elicitjs.github.io/diagrams.md#data-model).

`cornerRadius` rounds the turns (default `8`; `0` is square).

### Example: Routing

Notes without ports: one connector straightened, one detouring around a node, one taking the perpendicular sides.

Try: **Drag** *Legal review* out of the way and the long connector takes the direct route. **Drag** *Score* sideways and its connector from *Collect* eases from straight to a Z. **Drag** *Ship* in a circle round *Publish* and watch each end move to the side that faces the other note.

```javascript
const chart = Elicit({
  width: 520, height: 360,
  margins: { top: 20, right: 20, bottom: 20, left: 20 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      steps: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          label: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 480] },
          y: { type: "quantitative", domain: [0, 320] },
          w: { type: "quantitative", domain: [40, 200] },
          h: { type: "quantitative", domain: [24, 200] },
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
      // Collect sits 8px out of line with Score: close enough to join straight.
      { id: "collect", label: "Collect", x: 60, y: 220, w: 92, h: 40 },
      { id: "score", label: "Score", x: 68, y: 110, w: 92, h: 40 },
      // Review stands in the corridor between Score and Publish.
      { id: "review", label: "Legal review", x: 200, y: 150, w: 72, h: 180 },
      // Ship is down and to the right of Publish.
      { id: "publish", label: "Publish", x: 314, y: 120, w: 80, h: 40 },
      { id: "ship", label: "Ship", x: 438, y: 46, w: 80, h: 40 },
    ],
    flows: [
      { source: "collect", target: "score" },
      { source: "score", target: "publish" },
      { source: "publish", target: "ship" },
    ],
  },
  marks: [
    link({
      curve: "orthogonal",
      // A route that changes shape eases into the new one.
      motion: true,
      inset: 4,
      stroke: "#50AEB7",
      strokeWidth: 2,
    }),
    sticker({
      fill: "#EDF7F8",
      stroke: "#37919B",
      cornerRadius: 6,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Ports

A **port** is a dot at the middle of a node's side, on its outline, where a link starts or ends. Declare ports with a `ports` channel on the mark that draws the nodes (any mark in [What can be a node](https://elicitjs.github.io/marks/network/drawing.md#node-marks)), and put `edit.network.connect()` on it:

```js
sticker({
  channels: {
    x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
    y: { field: "y" },
    text: { field: "label" },
    ports: {
      value: { out: ["right"], in: ["left"] },
      edit: edit.network.connect(),
    },
  },
})
```

The value sets which edges a link may use. Use `fn` or `field` instead of `value` to vary it per node.

| `value` | ports |
| --- | --- |
| `true` | all four edges, either way |
| `"right"` or `["left", "right"]` | those edges, either way |
| `{ out: ["right"], in: ["left"] }` | links leave by the right and arrive by the left (directed networks) |
| `false` | none |

Hover a node to see the ports a link can leave by. Start a drag and the ports that accept it light up. Both follow the `out` and `in` edges and the dataset's constraints.

Drag from a port and a dashed connector follows the pointer. Release on a port to connect there, or on a node's body to connect at its facing port. Release on empty space to cancel. Drag the body to move the node.

### Example: Connecting from ports

Stickers whose links leave by the right and arrive by the left.

Try: **Hover** a note: one port, on the right. **Drag** from it and only left-hand ports appear. Drop on one and `getData()` gains a row with both sides.

```javascript
const chart = Elicit({
  width: 520, height: 320,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      notes: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          label: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
        },
      },
      flows: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          // The edge each end meets, or null to slide along the box.
          fromSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
          toSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
        },
      },
    },
  },
  data: {
    notes: [
      { id: "idea", label: "Idea", x: 14, y: 72 },
      { id: "draft", label: "Draft", x: 48, y: 72 },
      { id: "review", label: "Review", x: 84, y: 24 },
      { id: "ship", label: "Ship", x: 84, y: 80 },
    ],
    flows: [
      { source: "idea", target: "draft", fromSide: "right", toSide: "left" },
      { source: "draft", target: "review", fromSide: "right", toSide: "left" },
    ],
  },
  marks: [
    link({
      motion: true,
      curve: "orthogonal",
      stroke: "#50AEB7",
      strokeWidth: 2,
      // The columns a connection writes.
      channels: {
        sourceSide: { field: "fromSide" },
        targetSide: { field: "toSide" },
      },
      edits: [edit.network.rewire(), remove({ when: when.alt })],
    }),
    sticker({
      fill: "#EDF7F8",
      stroke: "#37919B",
      cornerRadius: 6,
      maxWidth: 110,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        text: { field: "label" },
        // Links leave by the right edge and enter by the left.
        ports: {
          value: { out: ["right"], in: ["left"] },
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

`ports: true` lets any edge connect to any edge, for a diagram you lay out freely.

### Example: Any side to any side

An undirected concept map. Two ties are pinned to edges; two meet whichever port faces the other note.

Try: **Drag** *What is at stake* above *Trust in forecasts*: its unpinned tie moves to the facing ports. **Drag** from any port to any other note. **Click** empty space for a new idea, **double-click** one to rename it.

```javascript
const chart = Elicit({
  width: 560, height: 340,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      ideas: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          label: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
        },
      },
      ties: {
        role: "links",
        directed: false,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          fromSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
          toSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
        },
      },
    },
  },
  data: {
    ideas: [
      { id: "trust", label: "Trust in forecasts", x: 50, y: 50 },
      { id: "past", label: "Past accuracy", x: 14, y: 18 },
      { id: "source", label: "Who made it", x: 86, y: 18 },
      { id: "range", label: "Shown as a range", x: 14, y: 84 },
      { id: "stakes", label: "What is at stake", x: 86, y: 84 },
    ],
    ties: [
      { source: "trust", target: "past", fromSide: "top", toSide: "right" },
      { source: "trust", target: "source", fromSide: "right", toSide: "bottom" },
      // Unpinned: each end meets the port facing the other note.
      { source: "trust", target: "range", fromSide: null, toSide: null },
      { source: "trust", target: "stakes", fromSide: null, toSide: null },
    ],
  },
  marks: [
    link({
      motion: true,
      curve: "bezier",
      stroke: "#8A78C0",
      strokeWidth: 1.5,
      channels: {
        sourceSide: { field: "fromSide" },
        targetSide: { field: "toSide" },
      },
      edits: [edit.network.rewire(), remove({ when: when.alt })],
    }),
    sticker({
      fill: "#EDF7F8",
      stroke: "#6B5AA2",
      cornerRadius: 8,
      maxWidth: 120,
      edits: [editText(), create({ defaults: { label: "New idea" } })],
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        text: { field: "label" },
        // Every edge, either way.
        ports: { value: true, edit: edit.network.connect() },
      },
    }),
  ],
});
mount(chart.dom());
```

## Recording sides

To record which edge each end uses, name the columns in `sourceSide` and `targetSide` channels on the `link` mark. Declare them in the links table as `categorical` over `"top"`, `"right"`, `"bottom"` and `"left"`:

```js
link({
  channels: {
    sourceSide: { field: "fromSide" },
    targetSide: { field: "toSide" },
  },
})
```

The gestures write those columns, and write the links table's `source` and `target` columns:

| gesture | the links table |
| --- | --- |
| port to port | a new row, with both sides |
| port to a node’s body | a new row; the target side is `null` |
| a link’s end to another place on its own node | that row, with that end’s new side (and offset) |
| a link’s end to another node | that row re-pointed, with its new side |
| a link’s end to empty space | that row removed |

A `null` side is unpinned. It meets the facing port, or meets a node that has no ports as [`dock`](#routing) says. With no side channel or [side option](#sides), every end is unpinned. To record where along the edge each end sits too, see [Placing ends on an edge](#placing).

`edit.network.rewire()` in the `link` mark's `edits` puts a handle on each end while you hover the connector. Drag one to another node to reconnect it, or into empty space to disconnect it. `rewire({ channels: ["target"] })` handles one end only.

### Example: Reconnect and disconnect

node() dots with ports on the left and right, and rewire on the link.

Try: **Drag** from a port to another node’s port. **Hover** a connector, then drag its end onto another node to reconnect it, or into space to disconnect it.

```javascript
const chart = Elicit({
  width: 460, height: 280,
  margins: { top: 28, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        name: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
      },
      links: {
        source: { type: "source" },
        target: { type: "target" },
        sourceSide: { type: "categorical", domain: ["left", "right"] },
        targetSide: { type: "categorical", domain: ["left", "right"] },
      },
    },
  },
  data: {
    nodes: [
      { id: "a", name: "Ana", x: 16, y: 70 },
      { id: "b", name: "Ben", x: 84, y: 70 },
      { id: "c", name: "Cleo", x: 50, y: 20 },
    ],
    links: [
      { source: "a", target: "c", sourceSide: "right", targetSide: "left" },
      { source: "c", target: "b", sourceSide: "right", targetSide: "left" },
    ],
  },
  marks: [
    link({
      motion: true,
      curve: "bezier",
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      channels: {
        sourceSide: { field: "sourceSide" },
        targetSide: { field: "targetSide" },
      },
      // Hover a connector for a handle at each end.
      edits: [edit.network.rewire()],
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"] }) },
        y: { field: "y" },
        text: { field: "name" },
        ports: { value: ["left", "right"], edit: edit.network.connect() },
      },
    }),
  ],
});
mount(chart.dom());
```

Constraints decide which ports show. Here each step shows an `out` port until it has one outgoing link.

### Example: Only usable ports

An end step takes links in but sends none out, and a constraint allows each step one outgoing link.

Try: **Hover** *Ask*: no port, since it already leads somewhere. **Hover** *Done*: no port either. **Drag** from *Check* and only the left-hand ports of the other steps appear. Drag the end of *Ask*’s link into space and its port comes back.

```javascript
const chart = Elicit({
  width: 520, height: 300,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      steps: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          label: { type: "categorical", open: true },
          kind: { type: "categorical", domain: ["step", "end"] },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
        },
      },
      next: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          fromSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
          toSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
        },
      },
    },
  },
  data: {
    steps: [
      { id: "ask", label: "Ask", kind: "step", x: 12, y: 50 },
      { id: "check", label: "Check", kind: "step", x: 42, y: 20 },
      { id: "fix", label: "Fix", kind: "step", x: 42, y: 80 },
      { id: "done", label: "Done", kind: "end", x: 86, y: 50 },
    ],
    next: [{ source: "ask", target: "check", fromSide: "right", toSide: "left" }],
  },
  // Each step leads to one next step.
  constraints: [
    constraints.custom(({ data }) => {
      const sources = data.map((d) => d.source);
      return new Set(sources).size === sources.length;
    }, { table: "links" }),
  ],
  marks: [
    link({
      motion: true,
      curve: "orthogonal",
      stroke: "#6F8294",
      strokeWidth: 1.5,
      channels: {
        sourceSide: { field: "fromSide" },
        targetSide: { field: "toSide" },
      },
      edits: [edit.network.rewire()],
    }),
    sticker({
      cornerRadius: 6,
      maxWidth: 100,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        text: { field: "label" },
        fill: { field: "kind", scale: { range: ["#F9F4EC", "#F0F7EE"] } },
        // An end step takes links in but sends none out.
        ports: {
          fn: (d) => (d.kind === "end" ? { in: ["left"] } : { out: ["right"], in: ["left"] }),
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Placing ends on an edge

To record where along the edge each end sits, add `sourceOffset` and `targetOffset` channels. Declare them as `quantitative` over `[-0.5, 0.5]`, the fraction of the side from its middle (see [`sourceOffset`](#routing)). With a side and an offset column for an end, where you drop it decides what is written:

| drop on | side | offset | the end |
| --- | --- | --- | --- |
| a port | that side | `null` | sits at the port |
| a node’s edge | the nearest side | the nearest point on it | stays where you put it |
| a node’s body | `null` | `null` | follows [`dock`](#routing) |

The **edge** is the band within 8px of the node’s outline, outside it or inside it. On a small node it reaches less far in, so the middle stays body. An edge drop snaps to the side’s middle and to its quarter points (offsets `0`, `-0.25` and `0.25`) when it comes within 6px of one, or within a tenth of a short side. Anywhere else it keeps the exact place, to a thousandth. While you drag, the dashed link already ends where a release would put it. On a node with ports, an edge drop takes only a side the ports allow. Without an offset column, a drop on the edge inside the outline is a body drop and one outside it lands nowhere.

Dragging an end along its own node’s edge re-places it, and dropping it on that node’s body makes it automatic again.

### Example: Placing ends by hand

Stickers with ports on every side; the link records a side and an offset for each end.

Try: **Hover** a connector and drag its end along the edge of its note: it stays where you let go, and `getData()` gains its side and offset. Drop it near a corner, then on a quarter point, and watch it snap. Drop it in the middle of the note and both columns go back to `null`. **Drag** *Hub* about: placed ends keep their place.

```javascript
const chart = Elicit({
  width: 520, height: 320,
  margins: { top: 28, right: 28, bottom: 28, left: 28 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      parts: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          label: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
        },
      },
      wires: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          fromSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
          toSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
          // Where along the side: -0.5 and 0.5 are its corners.
          fromAt: { type: "quantitative", domain: [-0.5, 0.5] },
          toAt: { type: "quantitative", domain: [-0.5, 0.5] },
        },
      },
    },
  },
  data: {
    parts: [
      { id: "sensor", label: "Sensor", x: 14, y: 72 },
      { id: "hub", label: "Hub", x: 50, y: 40 },
      { id: "screen", label: "Screen", x: 86, y: 72 },
      { id: "log", label: "Log", x: 86, y: 14 },
    ],
    wires: [
      { source: "sensor", target: "hub", fromSide: "right", toSide: "left", fromAt: null, toAt: 0.25 },
      { source: "hub", target: "screen", fromSide: "bottom", toSide: "top", fromAt: 0.25, toAt: null },
      { source: "hub", target: "log", fromSide: null, toSide: null, fromAt: null, toAt: null },
    ],
  },
  marks: [
    link({
      motion: true,
      curve: "orthogonal",
      cornerRadius: 8,
      stroke: "#50AEB7",
      strokeWidth: 2,
      // A side and a place along it, for each end.
      channels: {
        sourceSide: { field: "fromSide" },
        targetSide: { field: "toSide" },
        sourceOffset: { field: "fromAt" },
        targetOffset: { field: "toAt" },
      },
      edits: [edit.network.rewire()],
    }),
    sticker({
      fill: "#EDF7F8",
      stroke: "#37919B",
      cornerRadius: 6,
      minWidth: 96,
      minHeight: 48,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        text: { field: "label" },
        ports: { value: true, edit: edit.network.connect() },
      },
    }),
  ],
});
mount(chart.dom());
```

## Pinned sides

As options, `sourceSide` and `targetSide` pin every link's ends to `"top"`, `"right"`, `"bottom"` or `"left"`, so a diagram reads the same way however the boxes are arranged. Both default to `"auto"`, unpinned. A pinned end leaves its side square-on, and routes around its own box if the other node is behind it. Pinned ends on one side spread `gap` px apart.

The options set how links draw and write nothing to the data. Give one `{ fn: d => … }` to derive a side from a column you already have. To record sides in the data, use channels; see [Recording sides](#recording).

### Example: Pinned sides

curve: orthogonal with sourceSide and targetSide fixed, so flow reads left to right.

Try: **Drag** a stage anywhere. Every connector still leaves the right edge and enters the left one, and `getData()` changes only `x` and `y`.

```javascript
const chart = Elicit({
  width: 460, height: 320,
  margins: { top: 20, right: 20, bottom: 20, left: 20 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      stages: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          label: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
          w: { type: "quantitative", domain: [40, 200] },
          h: { type: "quantitative", domain: [24, 120] },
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
    stages: [
      { id: "a", label: "Collect", x: 22, y: 76, w: 92, h: 40 },
      { id: "b", label: "Score", x: 70, y: 76, w: 92, h: 40 },
      { id: "c", label: "Publish", x: 46, y: 22, w: 92, h: 40 },
    ],
    flows: [
      { source: "a", target: "b" },
      { source: "b", target: "c" },
    ],
  },
  marks: [
    link({
      motion: true,
      curve: "orthogonal",
      cornerRadius: 10,
      inset: 4,
      stroke: "#50AEB7",
      strokeWidth: 2,
      // Every flow leaves the right of its stage and enters the left of the next,
      // wherever the two boxes end up. Drop the two sides to let position choose.
      sourceSide: "right",
      targetSide: "left",
    }),
    sticker({
      fill: "#EDF7F8",
      stroke: "#37919B",
      cornerRadius: 6,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```
