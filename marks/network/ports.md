# Ports and routing

> Source: https://elicitjs.github.io/marks/network/ports/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A link ends on the outline that the node mark draws. `dock` sets where an unpinned end meets the outline, and `gap` spreads the ends that share a side. A `ports` channel draws dots on a node’s sides where links start and end, and `sourceSide` and `targetSide` pin or record the side that each end uses.

## API reference

### `channels.ports`

A channel on the mark that draws the nodes: `point`, `ellipse`, `rect`, `shape`, `image`, `text`, `sticker`, `node`, `face` or a `composite`. The channel puts a dot on each side that a link may use, on the outline that the mark draws. Put `edit.network.connect()` on the channel to drag new links from the dots.

```ts
ports: { value | fn | field, edit }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `true \| side \| side[] \| { out, in }` |   | Sets the sides that get a dot. `true` puts a dot on all four sides, for links in either direction. A side or a list of sides puts dots on those sides, for links in either direction. `{ out, in }` splits the sides on a directed network: links leave by `out` and arrive by `in`. `false` draws no dots. Use `fn` or `field` to set the sides per node. |
| `edit` | `Edit` | `none` | `edit.network.connect()` starts a link from a dot. With no edit, the dots appear only while you drag a link’s end with `edit.network.rewire()`, as places to drop the end. |

Returns / emits: The dots show where a link can start and end. Hover a node to show the dots that a link can leave by. During a drag, only the dots that accept the link show.

## Where a link meets a node

A link ends on the **outline** that the node mark draws: a dot's circle, an ellipse, a rect's edges and rounded corners, a sticker's box, a shape's triangle or star, a face's head. Port dots sit on the same outline, and a link dropped on a node's body connects only inside the outline. A link needs a mark that draws the nodes, because the `x` and `y` scales of that mark place each end. With no node mark, every end sits at one point, so Elicit.js draws no links and logs a `missing-option` warning that asks for a mark that draws the nodes table.

Elicit.js places each end of a link by the first of these rules that applies:

- **Pinned.** `sourceSide` or `targetSide` names the end's side.
- **At a port.** The node has [ports](#ports), and the end takes the usable port that faces the other node.
- **On a side.** With `dock: "side"`, the end sits on the side that faces the other node.
- **Sliding.** With `dock: "slide"`, the end sits where the line toward the other end leaves the outline. A sliding end moves smoothly as the nodes move.

`dock` sets how an unpinned end meets a node without ports. `dock` takes a mark option or a channel, so each row can set its own value:

| `dock` | Where an unpinned end sits |
| --- | --- |
| `"auto"` (default) | as `"side"` with `curve: "orthogonal"`, and as `"slide"` with every other curve |
| `"side"` | on the side that faces the other node, spread apart from the other ends on that side |
| `"slide"` | on the outline, where the line toward the other end leaves the outline |

The side that **faces** the other node depends on the space between the two boxes. When the boxes are apart on x only, the end takes the left or right side. When the boxes are apart on y only, the end takes the top or bottom side. When the boxes are apart on both axes, the end follows the axis along which the other links at the link's two nodes run. A left-to-right flow then uses left and right sides, and a top-down tree uses top and bottom sides. Only the links at those two nodes count, so moving one node never changes the sides of a link between two other nodes. An end changes side only where one box stops overlapping the other on an axis. Ports follow the same rule: an end takes the facing port, else the facing port on the other axis.

An end on a side sits where a line from that side of the node's box, moving inward, first touches the outline. On a triangle, the `top` end sits on the apex.

`gap` sets the space between links in px, and defaults to `10`. Ends on the same side of a node, at the side's middle or at a port, spread `gap` px apart. Elicit.js orders the ends by where each link heads, so the links leave the node without crossing. A straight link heads toward its other end, and a curve heads toward its bend. When the side is too short, the ends pack closer than `gap`. `gap: 0` puts the ends on one side at one point, except that orthogonal links between one pair of nodes still part by their `curvature`.

`sourceOffset` and `targetOffset` place an end along its side, as a fraction of the side measured from the side's middle. `-0.5` and `0.5` are the corners. Positive offsets run clockwise: right along the top, down the right side, left along the bottom and up the left side. An offset past the outline's reach on that side stops where the outline ends. An end with an offset keeps the offset and takes no place in the spread. On a sliding end, the offset moves the end along the side that the end slid to.

### Example: Docking on the outline

A shape mark draws the nodes, and the dock column sets how each link docks. The hub's two links slide, and the other links sit on the sides that face each other, spread 8px apart by gap: 8.

Try: **Drag** the circle round the triangle, and the link between them slides round both outlines. **Drag** the square straight above the triangle, and the two links into the square move from the square's left side to its bottom side and spread there. The arrowheads touch the shapes.

```javascript
const chart = Elicit({
  width: 520,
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
            domain: [
              "circle",
              "triangle",
              "star",
              "diamond",
              "square",
            ],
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
          // `dock` sets how each link's unpinned ends
          // meet their nodes.
          dock: {
            type: "categorical",
            domain: ["slide", "side"],
          },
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
            range: [
              "circle",
              "triangle",
              "star",
              "diamond",
              "square",
            ],
          },
        },
        fill: {
          field: "kind",
          scale: {
            range: [
              "#50AEB7",
              "#7DB86B",
              "#F2C14E",
              "#EE7B5E",
              "#9C8ADE",
            ],
          },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

`inset` sets how far from a node's outline a link stops, in px, and defaults to `0`. `sourceInset` and `targetInset` set the inset of one end. An end at a port touches the port and takes no inset. The line stops where an arrowhead begins, and the arrowhead's tip sits where the inset ends: on the outline when `inset` is `0`. The inset and the arrowhead both back off along the link's own direction at that end.

`curve: "line"` and `curve: "bezier"` also end on the outline. A `"bezier"` link leaves an end on a side square to that side. An `"orthogonal"` link routes between its ends. See [Orthogonal routing](#orthogonal).

When a node mark sets `angle`, the node's sides and ports turn with the node, and a side name such as `"top"` names the node's own turned side. `curve: "orthogonal"` routes on the screen's axes, so on a turned node it takes a side to mean the side of the screen space that the node covers. The end still touches the turned outline, and Elicit.js logs a warning.

## Orthogonal routing

A link with `curve: "orthogonal"` leaves each end square to its side, runs a short stub straight out, and joins the two stubs with the fewest turns that keep clear of every node in the way:

- Two ends that face each other and nearly line up slide along the flat part of their sides to meet in one straight leg. Each of the two ends must be alone on its side and not at a port.
- Ends farther apart join with a Z, whose middle leg runs halfway between the two nodes.
- A node in the way sends the link round the node. The leg that passes the node keeps a stub’s length away from the node, so where the leg crosses another link’s stub, the leg misses that link’s marker.

A route depends only on its two ends and the nodes near the route. Moving a node changes only the routes of links that the node blocked or starts to block. A link changes shape only where an end changes side or a node starts or stops blocking the link. When two nodes share a centre, neither node has a side that faces the other, so Elicit.js draws no link between them and logs a warning.

With `motion: true` on the `link` mark, a link that changes shape eases into the new shape, and the link's markers and label move with the route. The change of shape takes 0.65 of the spec's `motion.duration`: about 140 ms at the default of 220 ms. The node you drag and the end you drag follow the pointer at once. Only the change of shape eases.

`gap`, which defaults to `10`, also sets the space between parallel links. Legs of different links on one line spread `gap` px apart, in the order that lets the links part without crossing. Where two links must cross, they cross away from the nodes.

When two boxes overlap on one axis and a link must leave both boxes by sides on that axis, both ends take the same side: the side where the two boxes’ edges line up more closely. The link then loops round beside the two boxes instead of crossing between them. Ports on the left and right of the field rows in two stacked tables make a link leave both tables by a left or right side, so the link takes one shared side.

In a chart that draws [containers](https://elicitjs.github.io/marks/hierarchy/containers.md), a link crosses the walls of the containers that hold its two ends, by the shortest way out. Every other container blocks the link like a node, and so does every row inside a container that the link enters. See [A data model](https://elicitjs.github.io/diagrams.md#data-model).

`cornerRadius` sets the radius of the turns in px, and defaults to `8`. `cornerRadius: 0` draws square turns.

### Example: Orthogonal links routed around notes

A sticker mark draws notes without ports, and the link mark sets curve: "orthogonal". The link from Collect to Score is straightened, the link from Score to Publish detours around Legal review, and the link from Publish to Ship leaves the right side of Publish and enters the left side of Ship as a Z.

Try: **Drag** *Legal review* out of the way, and the link from *Score* to *Publish* takes the direct route. **Drag** *Score* sideways, and the link from *Collect* eases from a straight line to a Z. **Drag** *Ship* in a circle round *Publish*, and each end moves to the side that faces the other note.

```javascript
const chart = Elicit({
  width: 520,
  height: 360,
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
          label: {
            type: "categorical",
            open: true,
          },
          x: {
            type: "quantitative",
            domain: [0, 480],
          },
          y: {
            type: "quantitative",
            domain: [0, 320],
          },
          w: {
            type: "quantitative",
            domain: [40, 200],
          },
          h: {
            type: "quantitative",
            domain: [24, 200],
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
      // Collect sits 8px out of line with Score, close
      // enough for the link to straighten.
      {
        id: "collect",
        label: "Collect",
        x: 60,
        y: 220,
        w: 92,
        h: 40,
      },
      {
        id: "score",
        label: "Score",
        x: 68,
        y: 110,
        w: 92,
        h: 40,
      },
      // Legal review stands between Score and Publish.
      {
        id: "review",
        label: "Legal review",
        x: 200,
        y: 150,
        w: 72,
        h: 180,
      },
      // Ship is down and to the right of Publish, so
      // the link from Publish to Ship takes a Z.
      {
        id: "publish",
        label: "Publish",
        x: 314,
        y: 120,
        w: 80,
        h: 40,
      },
      {
        id: "ship",
        label: "Ship",
        x: 438,
        y: 46,
        w: 80,
        h: 40,
      },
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
      // A route that changes shape eases into the new
      // one.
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
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        width: {
          field: "w",
          scale: null,
        },
        height: {
          field: "h",
          scale: null,
        },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Ports

A **port** is a dot on the outline at the middle of a node's side, where a link starts or ends. Declare ports with a `ports` channel on the mark that draws the nodes, which can be any mark in [What can be a node](https://elicitjs.github.io/marks/network/drawing.md#node-marks). Put `edit.network.connect()` on the `ports` channel:

```js
sticker({
  channels: {
    x: {
      field: "x",
      edit: move({
        channels: ["x", "y"],
        mode: "relative",
      }),
    },
    y: { field: "y" },
    text: { field: "label" },
    ports: {
      value: {
        out: ["right"],
        in: ["left"],
      },
      edit: edit.network.connect(),
    },
  },
});
```

The channel's value sets which sides a link may use. Use `fn` or `field` in place of `value` to set the sides per node.

| `value` | Ports drawn |
| --- | --- |
| `true` | all four sides, for links in either direction |
| `"right"` or `["left", "right"]` | the listed sides, for links in either direction |
| `{ out: ["right"], in: ["left"] }` | links leave by the right side and arrive by the left side (directed networks) |
| `false` | no ports |

On an undirected links table (the default, `directed: false`), Elicit.js uses every side in `out` and `in` for links in either direction, and logs a warning.

Hover a node to show the ports that a link can leave by. During a drag, only the ports that accept the link show. Both sets follow the `out` and `in` sides and the dataset's constraints.

Drag from a port, and a dashed link follows the pointer. Release on a port to connect there, or on a node's body to connect at the node's facing port. Release on empty space to cancel. Drag a node's body to move the node.

### Example: Connecting from ports

A sticker mark draws the notes, and the ports value { out, in } makes links leave by the right side and arrive by the left side.

Try: **Hover** a note to show its one port, on the right side. **Drag** from the port, and only the ports on left sides appear. Drop on one, and `getData()` gains a link row with both sides.

```javascript
const chart = Elicit({
  width: 520,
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
      notes: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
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
      flows: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          // The side each end meets. `null` leaves the
          // end unpinned, so it meets the facing port.
          fromSide: {
            type: "categorical",
            domain: ["top", "right", "bottom", "left"],
          },
          toSide: {
            type: "categorical",
            domain: ["top", "right", "bottom", "left"],
          },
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
      {
        source: "idea",
        target: "draft",
        fromSide: "right",
        toSide: "left",
      },
      {
        source: "draft",
        target: "review",
        fromSide: "right",
        toSide: "left",
      },
    ],
  },
  marks: [
    link({
      motion: true,
      curve: "orthogonal",
      stroke: "#50AEB7",
      strokeWidth: 2,
      // `connect` and `rewire` write these columns.
      channels: {
        sourceSide: { field: "fromSide" },
        targetSide: { field: "toSide" },
      },
      edits: [
        edit.network.rewire(),
        remove({ when: when.alt }),
      ],
    }),
    sticker({
      fill: "#EDF7F8",
      stroke: "#37919B",
      cornerRadius: 6,
      maxWidth: 110,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
        // Links leave by the right side and enter by
        // the left side.
        ports: {
          value: {
            out: ["right"],
            in: ["left"],
          },
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

`ports: true` lets a link join any side of one node to any side of another, which suits a diagram that you lay out freely.

### Example: Links joining any side to any side

The links table is undirected, and every note has ports on all four sides. Two links pin their sides in the data, and the other two meet whichever port faces the other note.

Try: **Drag** *What is at stake* above *Trust in forecasts*, and the unpinned link between the two notes moves to the facing ports. **Drag** from any port to any other note. **Click** empty space to add an idea, and **double-click** an idea to rename it.

```javascript
const chart = Elicit({
  width: 560,
  height: 340,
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
      ideas: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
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
        directed: false,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          fromSide: {
            type: "categorical",
            domain: ["top", "right", "bottom", "left"],
          },
          toSide: {
            type: "categorical",
            domain: ["top", "right", "bottom", "left"],
          },
        },
      },
    },
  },
  data: {
    ideas: [
      {
        id: "trust",
        label: "Trust in forecasts",
        x: 50,
        y: 50,
      },
      {
        id: "past",
        label: "Past accuracy",
        x: 14,
        y: 18,
      },
      {
        id: "source",
        label: "Who made it",
        x: 86,
        y: 18,
      },
      {
        id: "range",
        label: "Shown as a range",
        x: 14,
        y: 84,
      },
      {
        id: "stakes",
        label: "What is at stake",
        x: 86,
        y: 84,
      },
    ],
    ties: [
      {
        source: "trust",
        target: "past",
        fromSide: "top",
        toSide: "right",
      },
      {
        source: "trust",
        target: "source",
        fromSide: "right",
        toSide: "bottom",
      },
      // These two links have no side, so each end meets
      // the port that faces the other note.
      {
        source: "trust",
        target: "range",
        fromSide: null,
        toSide: null,
      },
      {
        source: "trust",
        target: "stakes",
        fromSide: null,
        toSide: null,
      },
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
      edits: [
        edit.network.rewire(),
        remove({ when: when.alt }),
      ],
    }),
    sticker({
      fill: "#EDF7F8",
      stroke: "#6B5AA2",
      cornerRadius: 8,
      maxWidth: 120,
      edits: [
        editText(),
        create({ defaults: { label: "New idea" } }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
        // `true` puts a port on every side, for links
        // in either direction.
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

## Recording sides

To record the side that each end uses, give the `link` mark `sourceSide` and `targetSide` channels that name columns. Declare the columns in the links table as `categorical`, with the domain `"top"`, `"right"`, `"bottom"` and `"left"`:

```js
link({
  channels: {
    sourceSide: { field: "fromSide" },
    targetSide: { field: "toSide" },
  },
});
```

The network edits write those columns along with the links table's `source` and `target` columns:

| Gesture | Change to the links table |
| --- | --- |
| port to port | a new row with both sides |
| port to a node’s body | a new row with a `null` target side |
| a link’s end to another place on its own node | the link’s row gets the end’s new side, and the new offset when an offset column exists |
| a link’s end to another node | the link’s row points the end at the new node, with the end’s new side |
| a link’s end to empty space | the link’s row is removed |

An end with a `null` side is unpinned. An unpinned end meets the facing port, or, on a node without ports, meets the node as [`dock`](#routing) sets. Without a side channel or a [side option](#sides), every end is unpinned. To also record where along the side each end sits, see [Placing ends on an edge](#placing).

`edit.network.rewire()` in the `link` mark's `edits` draws a handle on each end of a link while you hover the link. Drag a handle to another node to reconnect that end, or into empty space to remove the link. `rewire({ channels: ["target"] })` draws a handle on the target end only.

### Example: Reconnecting and removing links

A node() mark draws dots with ports on the left and right sides, and the link mark carries rewire.

Try: **Drag** from a port to another node’s port. **Hover** a link, then drag one of the link’s ends onto another node to reconnect the end, or into empty space to remove the link.

```javascript
const chart = Elicit({
  width: 460,
  height: 280,
  margins: {
    top: 28,
    right: 24,
    bottom: 24,
    left: 24,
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
      links: {
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          sourceSide: {
            type: "categorical",
            domain: ["left", "right"],
          },
          targetSide: {
            type: "categorical",
            domain: ["left", "right"],
          },
        },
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
      {
        source: "a",
        target: "c",
        sourceSide: "right",
        targetSide: "left",
      },
      {
        source: "c",
        target: "b",
        sourceSide: "right",
        targetSide: "left",
      },
    ],
  },
  marks: [
    link({
      motion: true,
      curve: "bezier",
      arrow: "none",
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      channels: {
        sourceSide: { field: "sourceSide" },
        targetSide: { field: "targetSide" },
      },
      // `rewire` shows a handle at each end of a
      // hovered link.
      edits: [edit.network.rewire()],
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      channels: {
        x: {
          field: "x",
          edit: move({ channels: ["x", "y"] }),
        },
        y: { field: "y" },
        text: { field: "name" },
        ports: {
          value: ["left", "right"],
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

The dataset's constraints decide which ports show. In this example, a constraint allows each step one outgoing link, so a step shows its `out` port until the step has an outgoing link.

### Example: Showing only the ports that accept a link

The end step has only a port for incoming links, and a constraint allows each step one outgoing link.

Try: **Hover** *Ask*: no port shows, because *Ask* already has an outgoing link. **Hover** *Done*: no port shows, because an end step sends no links out. **Drag** from *Check*, and only the left ports of the other steps appear. **Drag** the end of *Ask*’s link into empty space to remove the link, and *Ask*’s port shows again.

```javascript
const chart = Elicit({
  width: 520,
  height: 300,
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
      steps: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
            type: "categorical",
            open: true,
          },
          kind: {
            type: "categorical",
            domain: ["step", "end"],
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
      next: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          fromSide: {
            type: "categorical",
            domain: ["top", "right", "bottom", "left"],
          },
          toSide: {
            type: "categorical",
            domain: ["top", "right", "bottom", "left"],
          },
        },
      },
    },
  },
  data: {
    steps: [
      {
        id: "ask",
        label: "Ask",
        kind: "step",
        x: 12,
        y: 50,
      },
      {
        id: "check",
        label: "Check",
        kind: "step",
        x: 42,
        y: 20,
      },
      {
        id: "fix",
        label: "Fix",
        kind: "step",
        x: 42,
        y: 80,
      },
      {
        id: "done",
        label: "Done",
        kind: "end",
        x: 86,
        y: 50,
      },
    ],
    next: [
      {
        source: "ask",
        target: "check",
        fromSide: "right",
        toSide: "left",
      },
    ],
  },
  // The constraint allows each step one outgoing link.
  constraints: [
    constraints.custom(
      ({ data }) => {
        const sources = data.map((d) => d.source);
        return new Set(sources).size === sources.length;
      },
      { table: "links" },
    ),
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
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
        fill: {
          field: "kind",
          scale: { range: ["#F9F4EC", "#F0F7EE"] },
        },
        // An end step takes links in but sends none
        // out.
        ports: {
          fn: (d) =>
            d.kind === "end"
              ? { in: ["left"] }
              : {
                  out: ["right"],
                  in: ["left"],
                },
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Placing ends on an edge

To record where along its side each end sits, add `sourceOffset` and `targetOffset` channels to the `link` mark. Declare their columns as `quantitative` over `[-0.5, 0.5]`: the fraction of the side, measured from the side's middle (see [`sourceOffset`](#routing)). When an end has both a side column and an offset column, the place where you drop the end sets what Elicit.js writes:

| Drop on | Side written | Offset written | Where the end sits |
| --- | --- | --- | --- |
| a port | the port’s side | `null` | at the port |
| a node’s edge | the nearest side | the nearest point on that side | where you dropped the end |
| a node’s body | `null` | `null` | where [`dock`](#routing) places the end |

A node’s **edge** covers the band within 8px of the node’s outline, outside or inside the outline. On a small node, the band reaches less far inside the outline, so the node keeps a body in the middle. An edge drop snaps to the side’s middle or a quarter point (offsets `0`, `-0.25` and `0.25`) when the drop comes within 6px of the point, or within a tenth of a short side. Elsewhere, the drop keeps the exact place, rounded to a thousandth. While you drag, the dashed link ends where a release would place the end. On a node with ports, an edge drop lands only on a side that the ports allow. Without an offset column, a drop on the edge inside the outline counts as a body drop, and a drop outside the outline connects to nothing.

Drag an end along its own node’s edge to place the end again. Drop the end on its own node’s body to write `null` to both columns, so the end follows `dock` again.

### Example: Placing ends by hand

The stickers have ports on every side, and the link mark records a side and an offset for each end.

Try: **Hover** a link and drag one of its ends along the edge of its note. The end stays where you let go, and `getData()` shows the end’s new side and offset. Drop the end near a corner, and the end keeps the exact place. Drop the end near a quarter point, and the end snaps to the quarter point. Drop the end in the middle of the note, and both columns go back to `null`. **Drag** *Hub* around, and the placed ends keep their places.

```javascript
const chart = Elicit({
  width: 520,
  height: 320,
  margins: {
    top: 28,
    right: 28,
    bottom: 28,
    left: 28,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      parts: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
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
      wires: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          fromSide: {
            type: "categorical",
            domain: ["top", "right", "bottom", "left"],
          },
          toSide: {
            type: "categorical",
            domain: ["top", "right", "bottom", "left"],
          },
          // The offset sets where the end sits along
          // its side. `-0.5` and `0.5` are the side's
          // corners.
          fromAt: {
            type: "quantitative",
            domain: [-0.5, 0.5],
          },
          toAt: {
            type: "quantitative",
            domain: [-0.5, 0.5],
          },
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
      {
        source: "sensor",
        target: "hub",
        fromSide: "right",
        toSide: "left",
        fromAt: null,
        toAt: 0.25,
      },
      {
        source: "hub",
        target: "screen",
        fromSide: "bottom",
        toSide: "top",
        fromAt: 0.25,
        toAt: null,
      },
      {
        source: "hub",
        target: "log",
        fromSide: null,
        toSide: null,
        fromAt: null,
        toAt: null,
      },
    ],
  },
  marks: [
    link({
      motion: true,
      curve: "orthogonal",
      cornerRadius: 8,
      stroke: "#50AEB7",
      strokeWidth: 2,
      // The link records a side and an offset for each
      // end.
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
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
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

## Pinned sides

As mark options, `sourceSide` and `targetSide` pin the ends of every link to `"top"`, `"right"`, `"bottom"` or `"left"`, so a diagram reads in the same direction wherever the boxes sit. Both options default to `"auto"`, which leaves the ends unpinned. A pinned end leaves its side square to the side, and routes around its own box when the other node sits behind the box. Pinned ends on one side spread `gap` px apart.

The two options change only the drawing, and the edits write no side to the data. Set an option to `{ fn: d => … }` to compute a side from a column you already have. To record sides in the data, use channels: see [Recording sides](#recording).

### Example: Links that leave by the right and enter by the left

The link mark sets curve: "orthogonal", sourceSide: "right" and targetSide: "left", so the flow reads left to right.

Try: **Drag** a stage anywhere. Every link still leaves a right side and enters a left side, and `getData()` changes only `x` and `y`.

```javascript
const chart = Elicit({
  width: 460,
  height: 320,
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
      stages: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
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
          w: {
            type: "quantitative",
            domain: [40, 200],
          },
          h: {
            type: "quantitative",
            domain: [24, 120],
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
    stages: [
      {
        id: "a",
        label: "Collect",
        x: 22,
        y: 76,
        w: 92,
        h: 40,
      },
      {
        id: "b",
        label: "Score",
        x: 70,
        y: 76,
        w: 92,
        h: 40,
      },
      {
        id: "c",
        label: "Publish",
        x: 46,
        y: 22,
        w: 92,
        h: 40,
      },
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
      // Every flow leaves the right side of its stage
      // and enters the left side of the next stage,
      // wherever the two boxes sit. Remove the two
      // options to let the positions choose the sides.
      sourceSide: "right",
      targetSide: "left",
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
        width: {
          field: "w",
          scale: null,
        },
        height: {
          field: "h",
          scale: null,
        },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```
