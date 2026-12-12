# Network layouts

> Source: https://elicitjs.github.io/marks/network/layouts/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`layout.network.layered`, `tree` and `force` place a network’s nodes from its links. Declare them in `layout: [...]` on the spec. `place` decides whether a layout moves only new rows or every row.

## API reference

### `layout.network.*`

Place nodes from their links. Each places the nodes a links table joins. `layered` and `force` take the only links table, and `tree` the table declared a tree. Name the table with `table` when several fit.

JSON keyword: `layout.network.layered`, `layout.network.tree`, `layout.network.force`

```ts
layout.network.layered({ direction?, gap?, rankGap?, place?, where?, table? }) → Layout
layout.network.tree({ direction?, gap?, rankGap?, place?, where?, table? }) → Layout
layout.network.force({ length?, gap?, place?, where?, table? }) → Layout
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `direction` | `'down' \| 'right' \| 'up' \| 'left' (tree also 'radial')` | `'down'` | Which way links run (`layered`) or the tree grows from its root (`tree`). |
| `gap` | `number` | `24 (layered), 12 (tree), 8 (force)` | Space in px between neighbouring boxes. |
| `rankGap` | `number` | `48 (layered), 40 (tree)` | Space in px between ranks or depths. On `layered`, a gap that a link label crosses grows to fit the largest such label, plus room each side. |
| `force.length` | `number` | `100` | Distance in px between the centres of two linked nodes. |
| `place` | `'new' \| 'all'` | `'new'` | `"new"` positions only rows with no position; `"all"` redraws every row when the nodes or links change. Locked rows stay put. |
| `where` | `(d, i, rows) => boolean` | `every node (the top-level rows in a chart that draws containers)` | Picks the nodes the layout places. The others stay where they are. In a chart that draws containers, a link from a row inside a placed container counts as a link from that container. |
| `table` | `string` | `the only table that fits` | The links table the layout follows. `tree` draws the tree in any links table you name, and leaves out the links that break one. |

## Network layouts

`layout.network.*` places nodes from their links. Each one places the nodes a links table joins. `layered` and `force` take the dataset's only links table, and `tree` takes the table declared `tree: true` or `nesting: true`. When several tables fit, name one with `table`. With none to take, a layout logs a warning and does nothing. `where` picks the nodes it places.

- `layout.network.layered({ direction, gap, rankGap, place, where, table })` draws ranks for flowcharts and causal maps. Every link runs one way (`direction`: `"down"`, `"right"`, `"up"` or `"left"`), and nodes in a rank are ordered to cut crossings. Each node lines up with a node it links to wherever no other link is in the way, so a chain runs straight down. A link already drawn straight stays straight, so the yes branches of a flowchart drawn as one line stay one line. A cycle has to break somewhere, so one link in each loop points back.
- `layout.network.tree({ direction, gap, rankGap, place, where, table })` draws a tidy tree for trees and mind maps. Each parent sits centred on its children, and siblings keep the order you drew them in. `direction: "radial"` puts the root in the middle with a ring per depth. The root is a node no link points to. Name any links table with `table` to draw the tree in it: links that make a cycle or give a node two parents are left out of the layout, with a warning.
- `layout.network.force({ length, gap, place, where, table })` spreads a concept map. Linked nodes sit about `length` px apart (default `100`), and other pairs sit farther apart the more links lie between them. Groups of nodes with no links between them are drawn one by one and packed round the middle of the plot, biggest first, `gap` apart. The same rows always give the same drawing, and a settled drawing stays where it is when the layout runs again. Nodes stay inside the plot: when it is too small for `length`, the links come out shorter and a warning is logged.

A layout runs when an edit commits: on release after a drag, or when you finish typing. While you type a node’s name, the node grows in place and the rest stay put until the name is committed.

`gap` is the space in px between neighbouring boxes, and `rankGap` the space between ranks or depths. When a link mark draws a label on the links, `layered` widens the gap between two ranks to fit the largest label it crosses, plus a little room each side, and keeps labels side by side apart. `force` draws a labelled link longer than `length` when its label needs the room between the two boxes. Links without labels are drawn as before.

In a chart that draws containers, a layout places whole containers. A link from a row inside a container counts as a link from the nearest row the layout places. With no `where`, that is the top-level row, so links between the fields of two tables place the tables. A placed container carries its contents. See [Lists inside nodes](https://elicitjs.github.io/marks/hierarchy/arrange.md#lists).

### Example: A causal map laid out in ranks

layout.network.layered places factors that have no position, and curve: "orthogonal" runs each link at right angles between the ranks. The loop through Supply points one link back up.

Try: **Drag** a factor anywhere: it stays where you drop it. **Drag** from a port to another factor to add a cause.

```javascript
const chart = Elicit({
  width: 560, height: 440,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      factors: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          label: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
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
  // No row has a position: the layout places them all.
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
    layout.network.layered({ direction: "down", gap: 20, rankGap: 28 }),
  ],
  marks: [
    link({ arrow: true, curve: "orthogonal", motion: true, stroke: "#7D8B99" }),
    sticker({
      fill: "#ECF3F9",
      stroke: "#1D4467",
      cornerRadius: 8,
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

### Example: A mind map as a tidy tree

layout.network.tree({ direction: "right", place: "all" }) redraws the tree on every change.

Try: **Drag** Hiking below Museums and let go: the two swap places.

```javascript
const chart = Elicit({
  width: 560, height: 440,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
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
      // A tree: each idea has one parent. The tree layout finds this table.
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
    layout.network.tree({ direction: "right", gap: 8, place: "all" }),
  ],
  marks: [
    link({ stroke: "#7D8B99" }),
    sticker({
      fill: "#F3F0FA",
      stroke: "#4B3D78",
      cornerRadius: 8,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Placing new rows or every row

`place` decides which rows a network layout moves.

- `place: "new"` (the default) positions only rows with no `x` or `y` yet: the seed, a `setData` call, or rows added from outside. Every row that has a position stays where it is, so a participant's arrangement is never redrawn. In `layered` and `tree`, a new row sits where the drawing puts it next to the placed row nearest it by links, kept inside the plot. A group linked to no placed row goes into free room beside them.
- `place: "all"` redraws every row whenever the nodes or links change. It starts from the current drawing, so a dragged node changes its rank order, sibling order or starting point instead of springing back.

Locked rows stay put under both.

### Example: New concepts placed around the ones already drawn

layout.network.force({ length: 80 }) places the seven concepts with no position. The three placed ones stay where they are.

Try: **Drag** any concept: nothing else moves.

```javascript
const chart = Elicit({
  width: 560, height: 360,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      concepts: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          label: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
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
  // Three concepts are placed; the rest arrive with no position.
  data: {
    concepts: [
      { id: "co2", label: "CO₂", x: 50, y: 55 },
      { id: "temp", label: "Temperature", x: 75, y: 55 },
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
  layout: [
    layout.network.force({ length: 80 }),
  ],
  marks: [
    link({ stroke: "#7D8B99" }),
    sticker({
      fill: "#EDF7F1",
      stroke: "#22573A",
      cornerRadius: 8,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Layouts and link shapes together

A layout places the nodes, and the link mark's `curve` draws the links between them. `sourceSide` and `targetSide` pin where a link leaves and arrives, so its ends follow the layout's direction. Links are drawn one at a time, so several can end at one point on a node, and long links in a layered drawing pass close to the nodes they skip.
