# Network layouts

> Source: https://elicitjs.github.io/marks/network/layouts/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`layout.network.layered`, `layout.network.tree` and `layout.network.force` place a network’s nodes from the links between them. Declare a layout in the spec’s `layout` array. `place` sets whether a layout moves only new rows or every row.

## API reference

### `layout.network.*`

Place nodes from the links between them. Each layout places the nodes that one links table joins. `layered` and `force` take the dataset’s only links table, and `tree` takes the links table declared `tree: true` or `nesting: true`. Name the table with `table` when several tables fit.

JSON keyword: `layout.network.layered`, `layout.network.tree`, `layout.network.force`

```ts
layout.network.layered({ direction?, gap?, rankGap?, place?, where?, table? }) → Layout
layout.network.tree({ direction?, gap?, rankGap?, place?, where?, table? }) → Layout
layout.network.force({ length?, gap?, place?, where?, table? }) → Layout
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `direction` | `'down' \| 'right' \| 'up' \| 'left' (tree also 'radial')` | `'down'` | Sets the way links run in `layered`, or the way the tree grows from its root in `tree`. |
| `gap` | `number` | `24 (layered), 12 (tree), 8 (force)` | Sets the space in px between neighbouring boxes. |
| `rankGap` | `number` | `48 (layered), 40 (tree)` | Sets the space in px between ranks or depths. In `layered`, a gap that link labels cross grows to fit the largest of those labels, plus room on each side. |
| `force.length` | `number` | `100` | Sets the distance in px between the centres of two linked nodes. |
| `place` | `'new' \| 'all'` | `'new'` | `"new"` positions only rows with no position. `"all"` redraws every row when the nodes or links change. Locked rows keep their places under both settings. |
| `where` | `(d, i, rows) => boolean` | `every node (the top-level rows in a chart that draws containers)` | Picks the nodes that the layout places. The other nodes stay where they are. In a chart that draws containers, a link from a row inside a placed container counts as a link from the container. |
| `table` | `string` | `the only table that fits` | Names the links table that the layout follows. `tree` draws a tree from any links table you name, and leaves out the links that break the tree. |

## Network layouts

Each `layout.network.*` layout places the nodes that one links table joins. `layered` and `force` take the dataset's only links table, and `tree` takes the links table declared `tree: true` or `nesting: true`. When several tables fit, name one with `table`. When no table fits, the layout logs a warning and places nothing. `where` picks the nodes that the layout places.

- `layout.network.layered({ direction, gap, rankGap, place, where, table })` places nodes in ranks, for flowcharts and causal maps. Every link runs in one `direction`: `"down"`, `"right"`, `"up"` or `"left"`. Elicit.js orders the nodes in each rank to cut crossings. Each node lines up with a node that it links to wherever no other link is in the way, so a chain runs straight down. A link already drawn straight stays straight, so the yes branches of a flowchart, drawn as one line, stay one line. One link in each cycle points back against `direction`, because a cycle cannot run one way.
- `layout.network.tree({ direction, gap, rankGap, place, where, table })` places nodes as a tidy tree, for trees and mind maps. Each parent sits centred on its children, and siblings keep the order in which the drawing shows them. Siblings with no position yet keep the order of their rows. `direction: "radial"` puts the root in the middle and places each depth on a ring. The root is the node that no link points to. Name any links table with `table` to draw a tree from that table. Elicit.js leaves out of the layout every link that makes a cycle or gives a node a second parent, and logs a warning.
- `layout.network.force({ length, gap, place, where, table })` spreads the nodes of a concept map. Linked nodes sit about `length` px apart, and `length` defaults to `100`. Other pairs of nodes sit farther apart the more links lie between them. Elicit.js draws each group of linked nodes on its own, and packs the groups round the middle of the plot, biggest first, `gap` px apart. The same rows always give the same drawing, and a settled drawing stays in place when the layout runs again. Nodes stay inside the plot. When the plot is too small for `length`, the links come out shorter and Elicit.js logs a warning.

A layout runs when an edit commits: on release after a drag, or when you finish typing. While you type a node’s name, the node grows in place, and the other nodes keep their places until you commit the name.

`gap` sets the space in px between neighbouring boxes, and `rankGap` sets the space between ranks or depths. When a `link` mark draws labels on the links, `layered` widens each gap between two ranks to fit the largest label that crosses the gap, plus a little room on each side. `layered` also keeps labels that sit side by side apart. `force` draws a labelled link longer than `length` when the label needs more room between the two boxes. A link without a label keeps the spacing that `rankGap` and `length` set.

In a chart that draws containers, a layout places whole containers. A link from a row inside a container counts as a link from the nearest row that the layout places. With no `where`, the layout places the top-level rows, so links between the fields of two tables place the two tables. A placed container moves its contents with it. See [Lists inside nodes](https://elicitjs.github.io/marks/hierarchy/arrange.md#lists).

### Example: A causal map laid out in ranks

layout.network.layered places the factors, which have no position, and curve: "orthogonal" runs each link at right angles between the ranks. The cycle through Supply has one link that points back up.

Try: **Drag** a factor anywhere, and the factor stays where you drop it. **Drag** from a port to another factor to add a cause.

```javascript
const chart = Elicit({
  width: 560,
  height: 440,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      factors: {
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
      causes: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // No row has a position, so the layout places every
  // row.
  data: {
    factors: [
      { id: "rates", label: "Interest rates" },
      { id: "mort", label: "Mortgage cost" },
      { id: "wages", label: "Wages" },
      { id: "migr", label: "Migration" },
      { id: "demand", label: "Demand" },
      { id: "rents", label: "Rents" },
      { id: "price", label: "House prices" },
      { id: "build", label: "Construction" },
      { id: "supply", label: "Supply" },
    ],
    causes: [
      { source: "rates", target: "mort" },
      { source: "mort", target: "demand" },
      { source: "wages", target: "demand" },
      { source: "migr", target: "demand" },
      { source: "migr", target: "rents" },
      { source: "demand", target: "price" },
      { source: "rents", target: "price" },
      { source: "price", target: "build" },
      { source: "build", target: "supply" },
      { source: "supply", target: "price" },
    ],
  },
  layout: [
    layout.network.layered({
      direction: "down",
      gap: 20,
      rankGap: 28,
    }),
  ],
  marks: [
    link({
      arrow: true,
      curve: "orthogonal",
      motion: true,
      stroke: "#7D8B99",
    }),
    sticker({
      fill: "#ECF3F9",
      stroke: "#1D4467",
      cornerRadius: 8,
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

### Example: A mind map as a tidy tree

layout.network.tree({ direction: "right", place: "all" }) redraws the tree on every change.

Try: **Drag** Hiking below Museums and let go, and Hiking and Museums swap places.

```javascript
const chart = Elicit({
  width: 560,
  height: 440,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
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
      // `tree: true` declares that each idea has one
      // parent, so `layout.network.tree` takes this
      // table.
      branches: {
        tree: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  data: {
    ideas: [
      { id: "trip", label: "Trip", x: 50, y: 50 },
      { id: "travel", label: "Travel", x: 20, y: 80 },
      { id: "stay", label: "Stay", x: 80, y: 85 },
      { id: "budget", label: "Budget", x: 85, y: 20 },
      { id: "acts", label: "Activities", x: 25, y: 20 },
      { id: "flights", label: "Flights", x: 45, y: 90 },
      { id: "train", label: "Train", x: 8, y: 55 },
      { id: "hotel", label: "Hotel", x: 95, y: 55 },
      { id: "friends", label: "Friends", x: 70, y: 65 },
      { id: "hike", label: "Hiking", x: 50, y: 15 },
      { id: "museum", label: "Museums", x: 8, y: 8 },
      { id: "cap", label: "Daily cap", x: 68, y: 35 },
    ],
    branches: [
      { source: "trip", target: "travel" },
      { source: "trip", target: "stay" },
      { source: "trip", target: "acts" },
      { source: "trip", target: "budget" },
      { source: "travel", target: "flights" },
      { source: "travel", target: "train" },
      { source: "stay", target: "hotel" },
      { source: "stay", target: "friends" },
      { source: "acts", target: "hike" },
      { source: "acts", target: "museum" },
      { source: "budget", target: "cap" },
    ],
  },
  layout: [
    layout.network.tree({
      direction: "right",
      gap: 8,
      place: "all",
    }),
  ],
  marks: [
    link({ stroke: "#7D8B99" }),
    sticker({
      fill: "#F3F0FA",
      stroke: "#4B3D78",
      cornerRadius: 8,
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
      },
    }),
  ],
});
mount(chart.dom());
```

## Placing new rows or every row

`place` sets which rows a network layout moves.

- `place: "new"`, the default, positions only rows that have no `x` or `y` value yet: rows in the seed data, rows from a `setData` call, or rows added from outside the chart. Every row that has a position keeps the position, so Elicit.js never redraws a participant’s arrangement. In `layered` and `tree`, a new row keeps the offset that the drawing gives it from the placed row nearest to it by links, inside the plot. A group of new rows linked to no placed row goes into free room beside the placed rows.
- `place: "all"` redraws every row whenever the nodes or links change. The layout starts from the current drawing, so a dragged node changes the node’s rank order, sibling order or starting point instead of springing back.

Locked rows keep their places under both settings.

### Example: New concepts placed around the ones already drawn

layout.network.force({ length: 80 }) places the seven concepts that have no position. The three placed concepts stay where they are.

Try: **Drag** any concept, and the other concepts keep their places.

```javascript
const chart = Elicit({
  width: 560,
  height: 360,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      concepts: {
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
      relations: {
        role: "links",
        directed: false,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // Three concepts have a position. The other seven
  // have none, so the layout places them.
  data: {
    concepts: [
      { id: "co2", label: "CO₂", x: 50, y: 55 },
      {
        id: "temp",
        label: "Temperature",
        x: 75,
        y: 55,
      },
      { id: "emis", label: "Emissions", x: 25, y: 55 },
      { id: "energy", label: "Energy" },
      { id: "coal", label: "Coal" },
      { id: "solar", label: "Solar" },
      { id: "forest", label: "Forests" },
      { id: "ice", label: "Ice melt" },
      { id: "sea", label: "Sea level" },
      { id: "ocean", label: "Oceans" },
    ],
    relations: [
      { source: "energy", target: "coal" },
      { source: "energy", target: "solar" },
      { source: "coal", target: "emis" },
      { source: "emis", target: "co2" },
      { source: "forest", target: "co2" },
      { source: "co2", target: "temp" },
      { source: "temp", target: "ice" },
      { source: "ice", target: "sea" },
      { source: "temp", target: "ocean" },
      { source: "ocean", target: "co2" },
    ],
  },
  layout: [layout.network.force({ length: 80 })],
  marks: [
    link({ stroke: "#7D8B99" }),
    sticker({
      fill: "#EDF7F1",
      stroke: "#22573A",
      cornerRadius: 8,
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
      },
    }),
  ],
});
mount(chart.dom());
```

## Layouts and link shapes together

A layout places the nodes, and the `link` mark’s `curve` draws the links between the nodes. `sourceSide` and `targetSide` pin where a link leaves and arrives, so the link’s ends follow the layout’s direction. Ends that share a side of a node spread `gap` px apart. An `"orthogonal"` link routes around the nodes in its way. Every other curve takes its shape from its two ends alone, so a long link in a layered drawing can pass close to the nodes that the link skips.
