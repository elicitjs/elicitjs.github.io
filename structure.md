# Structure

> Source: https://elicitjs.github.io/structure/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A dataset’s `structure` says which tables it holds. A **network** is a table of nodes and one or more links tables. A **hierarchy** is a network whose links form a tree. The schema states facts about the links, and each chart says how it draws them, so one dataset can be drawn as a network and as a hierarchy.

For diagrams built on these tables, such as flowcharts, data models and statecharts, see [Diagrams](https://elicitjs.github.io/diagrams.md).

## Tables

Leave `structure` out and the dataset is one table, whose columns are the schema itself. `structure: "network"` declares several tables under `tables`, each with its own columns:

```js
schema: {
  structure: "network",
  tables: {
    nodes: {
      id: { type: "categorical", key: true, open: true },
      label: { type: "categorical", open: true },
    },
    links: {
      directed: true,
      fields: { from: { type: "source" }, to: { type: "target" } },
    },
  },
}
```

The nodes table has a `key: true` column that identifies each node. A links table has one row per link. A table that states a fact, such as `directed`, puts its columns under `fields`.

For a network, `getData()` and `onChange` report arrays keyed by table name. You can also pass this shape to `data` and `setData()`. A bare array supplies the primary table. Omitted tables start empty.

A table called `nodes` needs no `role`. Give a table another name with one: `claims: { role: "nodes", fields: { … } }`. A table with end columns, or a fact, is a links table without the `role`.

## The ends of a link

A links table names its two ends by column type, so the column names and their order are yours:

- `source` and `target` on any links table.
- `parent` and `child` on a tree.

Each end is a reference to the nodes table’s key, so its values are node identities and its domain is the key column’s values. A row that names a missing node is reported when you seed it. Delete a node and its links go with it.

## Facts about links

A links table states facts about its links as keys beside `fields`:

| Fact | Says | | --- | --- | | `directed` | A link runs from its source to its target. `false` treats a pair as unordered. Left out, neither applies. | | `multi` | A pair of nodes may hold more than one link. | | `selfLoops` | A link may join a node to itself. | | `tree` | Every node has at most one parent, and no node sits under itself. `nesting` is the same fact under its other name. |

A fact brings what it implies. A tree is directed, with one link between two nodes and no loops, so stating the opposite beside it (`directed: false`, `multi: true`, `selfLoops: true`) throws.

The facts hold for every edit: `edit.network.connect`, `rewire` and `edit.hierarchy.nest` add only the links a table’s facts allow. [Network types](https://elicitjs.github.io/marks/network/types.md) has an example of each kind.

## A network

A nodes table and a links table. `link()` draws the links table and `node()` draws the nodes.

### Example: What makes you late

A nodes table, and a directed links table whose ends are the columns from and to.

Try: **Shift-drag** from Missed alarm to Late to work to add a cause. **Drag** a factor to move it.

```javascript
const chart = Elicit({
  width: 460, height: 260,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      // One row per factor.
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
      },
      // One row per cause. A fact, directed, and two ends named by type.
      links: {
        directed: true,
        fields: {
          from: { type: "source" },
          to: { type: "target" },
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "rain", label: "Rain", x: 15, y: 75 },
      { id: "traffic", label: "Traffic", x: 50, y: 75 },
      { id: "late", label: "Late to work", x: 85, y: 45 },
      { id: "alarm", label: "Missed alarm", x: 40, y: 18 },
    ],
    links: [
      { from: "rain", to: "traffic" },
      { from: "traffic", to: "late" },
    ],
  },
  marks: [
    link({ inset: 3, stroke: "#94A5B3", strokeWidth: 1.5 }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [edit.network.connect({ when: when.shift })],
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], when: when.noShift }) },
        y: { field: "y" },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```

See [Network](https://elicitjs.github.io/marks/network.md) for the marks, ports, edits and layouts.

## A hierarchy

A nodes table and a links table declared `nesting: true`, with one row per containment. This chart draws the tree as boxes inside boxes: `layout.hierarchy.contain` keeps a node’s contents inside it, and `edit.hierarchy.nest` drops a node into a box or out of one.

### Example: Cities in regions

nesting: true on the links table makes it a tree. layout.hierarchy.contain draws it as boxes.

Try: **Drag** Montréal into East. **Drag** Vancouver out of West and watch its `nesting` row go.

```javascript
const chart = Elicit({
  width: 460, height: 260,
  margins: { top: 24, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["region", "city"] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 130 },
        h: { type: "quantitative", domain: [0, 400], default: 70 },
      },
      // The fact that makes this a hierarchy: the links form a tree.
      nesting: {
        nesting: true,
        fields: {
          parent: { type: "parent" },
          child: { type: "child" },
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "west", label: "West", kind: "region", x: 27, y: 55, w: 130, h: 70 },
      { id: "east", label: "East", kind: "region", x: 73, y: 55, w: 130, h: 70 },
      { id: "van", label: "Vancouver", kind: "city", x: 27, y: 55, w: 90, h: 26 },
      { id: "tor", label: "Toronto", kind: "city", x: 73, y: 55, w: 90, h: 26 },
      { id: "mtl", label: "Montréal", kind: "city", x: 50, y: 12, w: 90, h: 26 },
    ],
    nesting: [
      { parent: "west", child: "van" },
      { parent: "east", child: "tor" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "region" }),
  ],
  // This chart draws the tree as boxes inside boxes.
  layout: [
    layout.hierarchy.contain({ padding: 12, fit: true }),
    layout.dodge(),
  ],
  marks: [
    rect({
      cornerRadius: 6,
      stroke: "#46596B",
      edits: [
        move({ channels: ["x", "y"], mode: "relative" }),
        edit.hierarchy.nest(),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
        fill: { fn: (d) => (d.kind === "region" ? "#EDF7F8" : "#EBD6AD") },
      },
    }),
    text({
      fontSize: 11,
      fill: "#20555A",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: { fn: (d) => (d.kind === "region" ? -d.h / 2 - 8 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

See [Hierarchy](https://elicitjs.github.io/marks/hierarchy.md) for containers, arrangements, folding and its UI.

## Each chart draws its own way

The schema says only what the links are. Each chart declares how it draws them:

- `layout.hierarchy.contain()`, or a mark’s `contains`, draws a tree as containers: a node’s contents stay inside it and move with it.
- `link()` draws any links table as connectors, a tree included.
- A chart with neither leaves every node where its columns put it.

Several charts can share one [dataset](https://elicitjs.github.io/dataset.md), so the same rows can be drawn both ways at once. Give each chart its own position columns when the drawings should differ.

## Nested and linked

A dataset can hold a tree and a plain links table together, so nodes sit inside each other and link across. It then has two links tables, so name the one you mean: `link({ table: "links" })` draws the links and meets a container at its edge. A `ports` channel and `edit.network.connect({ table: "links" })` work on the node mark.

### Example: Systems and their parts

A hierarchy with a links table: parts link across group borders.

Try: **Hover** a box and **drag** from a dot to another box to link them. **Drag** Cache into Backend. **Alt-click** a link to delete it.

```javascript
const chart = Elicit({
  width: 560, height: 360,
  margins: { top: 20, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["system", "part"] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 120 },
        h: { type: "quantitative", domain: [0, 400], default: 80 },
      },
      nesting: {
        nesting: true,
        fields: {
          child: { type: "child" },
          parent: { type: "parent" },
        },
      },
      links: {
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "front", label: "Frontend", kind: "system", x: 22, y: 55, w: 120, h: 80 },
      { id: "back", label: "Backend", kind: "system", x: 72, y: 55, w: 120, h: 80 },
      { id: "ui", label: "UI", kind: "part", x: 22, y: 68, w: 70, h: 26 },
      { id: "state", label: "State", kind: "part", x: 22, y: 42, w: 70, h: 26 },
      { id: "api", label: "API", kind: "part", x: 64, y: 68, w: 70, h: 26 },
      { id: "db", label: "Database", kind: "part", x: 82, y: 42, w: 70, h: 26 },
      { id: "cache", label: "Cache", kind: "part", x: 48, y: 12, w: 70, h: 26 },
    ],
    nesting: [
      { child: "ui", parent: "front" },
      { child: "state", parent: "front" },
      { child: "api", parent: "back" },
      { child: "db", parent: "back" },
    ],
    links: [
      { source: "ui", target: "state" },
      { source: "state", target: "api" },
      { source: "api", target: "db" },
      { source: "front", target: "back" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "system" }),
  ],
  layout: [
    layout.hierarchy.contain({ padding: 16, fit: true }),
    layout.dodge(),
  ],
  marks: [
    rect({
      cornerRadius: 6,
      stroke: "#46596B",
      edits: [
        move({ channels: ["x", "y"], mode: "relative" }),
        edit.hierarchy.nest(),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
        fill: { fn: (d) => (d.kind === "system" ? "#EDF7F8" : "#B2CEE6") },
        // A dot on each edge while you hover: drag from one to another node.
        ports: { value: true, edit: edit.network.connect({ table: "links" }) },
      },
    }),
    link({ table: "links", stroke: "#20555A", strokeWidth: 1.5, edits: [remove({ when: when.alt })] }),
    text({
      fontSize: 11,
      fill: "#20555A",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: { fn: (d) => (d.kind === "system" ? -d.h / 2 - 8 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

## One tree, two drawings

The first chart below declares `layout.hierarchy.contain()` and draws boxes inside boxes. The second declares no containment, so each node stays where its columns put it, and `link()` draws the same nesting table from each container to what it holds. Each chart has its own position columns.

Both charts have a [`fold`](https://elicitjs.github.io/marks/hierarchy/fold.md) channel. The fold is a column, so folding a node in one chart folds it in the other, and the network hides the links below it.

### Example: Fold in two charts

One nesting table drawn two ways: layout.hierarchy.contain() in the first chart, link() in the second. Each has fold: { field: "folded", edit: edit.hierarchy.fold() }.

Try: **Click** the **−** on Backend in either chart: both fold it. **Drag** a part in the network: the boxes stay where they are.

```javascript
// One dataset, two charts, one nesting table. The first chart draws it as boxes
// inside boxes, the second as links. Each draws the nodes at its own position
// columns: the boxes at x and y, the network at nx and ny.
const ds = Elicit.dataset({
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["system", "part"] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 110 },
        h: { type: "quantitative", domain: [0, 400], default: 34 },
        nx: { type: "quantitative", domain: [0, 100] },
        ny: { type: "quantitative", domain: [0, 100] },
        folded: { type: "boolean" },
      },
      nesting: {
        nesting: true,
        fields: {
          child: { type: "child" },
          parent: { type: "parent" },
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "front", label: "Frontend", kind: "system", x: 22, y: 55, w: 120, h: 80, nx: 20, ny: 80, folded: false },
      { id: "back", label: "Backend", kind: "system", x: 72, y: 55, w: 120, h: 80, nx: 70, ny: 80, folded: false },
      { id: "ui", label: "UI", kind: "part", x: 22, y: 68, w: 70, h: 26, nx: 8, ny: 30, folded: false },
      { id: "state", label: "State", kind: "part", x: 22, y: 42, w: 70, h: 26, nx: 32, ny: 30, folded: false },
      { id: "api", label: "API", kind: "part", x: 64, y: 68, w: 70, h: 26, nx: 58, ny: 30, folded: false },
      { id: "db", label: "Database", kind: "part", x: 82, y: 42, w: 70, h: 26, nx: 82, ny: 30, folded: false },
      { id: "cache", label: "Cache", kind: "part", x: 50, y: 10, w: 70, h: 26, nx: 95, ny: 72, folded: false },
    ],
    nesting: [
      { child: "ui", parent: "front" },
      { child: "state", parent: "front" },
      { child: "api", parent: "back" },
      { child: "db", parent: "back" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "system" }),
  ],
});

// The hierarchy as boxes inside boxes.
const boxes = ds.chart({
  width: 560, height: 300,
  margins: { top: 24, right: 16, bottom: 16, left: 16 },
  axes: false,
  layout: [
    layout.hierarchy.contain({ padding: 16, fit: true }),
    layout.dodge(),
  ],
  marks: [
    rect({
      cornerRadius: 6,
      stroke: "#46596B",
      edits: [
        move({ channels: ["x", "y"], mode: "relative" }),
        edit.hierarchy.nest(),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
        fill: { fn: (d) => (d.kind === "system" ? "#EDF7F8" : "#B2CEE6") },
        fold: { field: "folded", edit: edit.hierarchy.fold() },
      },
    }),
    text({
      fontSize: 11,
      fill: "#20555A",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: { fn: (d) => (d.kind === "system" && !d.folded ? -d.h / 2 - 8 : 0) },
      },
    }),
  ],
});

// The same nesting table as a network. This chart declares no containment, so
// each node stays where nx and ny put it. `link()` draws the dataset's only
// links table, the nesting, from each system to its parts.
const network = ds.chart({
  width: 560, height: 260,
  margins: { top: 24, right: 40, bottom: 24, left: 40 },
  axes: false,
  marks: [
    link({ stroke: "#20555A", strokeWidth: 1.5, arrow: "none" }),
    node({
      // The label below the dot, clear of the fold button.
      dy: 26,
      fill: (d) => (d.kind === "system" ? "#EDF7F8" : "#B2CEE6"),
      stroke: "#46596B",
      channels: {
        x: { field: "nx", edit: move({ channels: ["nx", "ny"] }) },
        y: { field: "ny" },
        size: { fn: (d) => (d.kind === "system" ? 16 : 10) },
        text: { field: "label" },
        fold: { field: "folded", edit: edit.hierarchy.fold() },
      },
    }),
  ],
});

mount(boxes.dom());
mount(network.dom());
```

## Several links tables

A dataset can declare several links tables, one tree among them, and tables with no role. A mark, edit or layout that works from a links table takes the only one. With several, name it with `table`:

```js
link({ table: "links" })
edit.network.connect({ table: "links" })
layout.network.layered({ table: "links" })
```

`layout.network.tree()` and the hierarchy features find the tree by its fact, so they need no `table`. A dataset holds one tree table.
