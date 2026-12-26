# Structure

> Source: https://elicitjs.github.io/structure/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`structure: "network"` gives a dataset a **nodes** table and one or more **links** tables, each row of which joins two nodes. A **hierarchy** is a network with a links table declared `nesting: true` or `tree: true`. The schema declares facts about each links table, and each chart sets how the chart draws the links, so one dataset can draw as a network in one chart and as nested boxes in another.

For flowcharts, data models, statecharts and other diagrams built on network tables, see [Diagrams](https://elicitjs.github.io/diagrams.md).

## Tables

Without `structure`, a dataset holds one table, and the schema's keys declare the table's columns. `structure: "network"` declares named tables under `tables`, each with its own columns:

```js
schema: {
  structure: "network",
  tables: {
    nodes: {
      id: {
        type: "categorical",
        key: true,
        open: true,
      },
      label: {
        type: "categorical",
        open: true,
      },
    },
    links: {
      directed: true,
      fields: {
        from: { type: "source" },
        to: { type: "target" },
      },
    },
  },
},
```

The nodes table's `key: true` column identifies each node. A links table holds one row per link. A table that declares a fact, such as `directed`, lists its columns under `fields`.

For a network, `getData()` and `onChange` report an object of row arrays keyed by table name. `data` and `setData()` take the same object. A bare array seeds the primary table, the nodes table. A table left out of the object starts empty.

A table named `nodes` or `links` needs no `role`. To give the nodes table another name, set `role: "nodes"`: `claims: { role: "nodes", fields: { … } }`. When every links table names its target tables explicitly with `to`, as in a [bipartite network](#bipartite), no table needs `role: "nodes"`. Elicit.js also reads a table as a links table when the table has an end column or declares a fact.

## Link ends

A links table names its two ends by column type, so you choose the column names and their order:

- `source` and `target` name the ends on any links table.
- `parent` and `child` name the ends on a tree table only.
- `set` and `member` name the ends on a sets table only.

Each end column refers to a table’s key column, so an end’s values are row identities. Without `to`, an end refers to the nodes table’s key column. Set `to: "table"` to refer to another table’s key column, or `to: "table.column"` to name an explicit column.

Elicit.js keeps seeded rows as given and warns once when a seeded row names a missing target, a duplicate key or a null key. Later edits, `ds.set()` and `ds.apply()` reject any write that breaks a key or reference. Renaming a row’s key updates every referencing column in the same commit.

`onDelete` on a `ref` or link end column sets what happens when you delete a referenced row:

- `"cascade"` (the default) deletes every referencing row in the same commit.
- `"restrict"` refuses the deletion while any referencing row still points to that row.
- `"setNull"` clears the referencing column to `null` and keeps the referencing row.

## Link facts

A links table declares facts about its links as keys beside `fields`:

| Fact | Effect | | --- | --- | | `directed` | `true` reads each link as running from source to target, draws an arrowhead at the target by default and bows reciprocal pairs apart. `false` (the default) reads a pair as unordered, draws no arrowhead and causes `edit.network.connect` to refuse B→A once A→B exists. | | `multi` | `true` lets `connect` and `rewire` add a second link between two nodes that already share one. Left out, the gestures refuse the second link. Parallel links in the seed always draw, and `multi: false` warns about them. | | `selfLoops` | `true` lets `connect` and `rewire` join a node to itself. Left out, the gestures refuse the loop. Loops in the seed always draw, and `selfLoops: false` warns about them. | | `acyclic` | `true` declares a directed acyclic graph (DAG). `acyclic` implies `directed: true` and `selfLoops: false`. Seeded cycles keep their rows with a warning, and every write refuses a link that closes a cycle. | | `tree` | Each node has at most one parent, and no node sits under itself. `nesting` declares the same fact under another name. Seeded violations keep their rows with a warning, and every write refuses a link that gives a node a second parent or closes a cycle. | | `sets` | A member can belong to many sets. Seeded violations keep their rows with a warning, and every write refuses a link that puts a set inside itself, repeats a membership or closes a cycle. See [Sets](https://elicitjs.github.io/marks/sets.md). |

`acyclic` implies `directed: true` and `selfLoops: false`. `tree`, `nesting` and `sets` each imply `directed: true`, `multi: false`, `selfLoops: false` and `acyclic: true`. Declaring the opposite beside a fact (`directed: false`, `multi: true`, `selfLoops: true`, `acyclic: false`) throws an error. Declaring `tree` and `sets` on one table also throws an error.

The network and hierarchy edits follow the facts: `edit.network.connect`, `edit.network.rewire` and `edit.hierarchy.nest` add only the links a table’s facts allow. [Network types](https://elicitjs.github.io/marks/network/types.md) shows an example of each kind of network.

## A network

The smallest network declares a nodes table and a links table. `link()` draws one connector per row of the links table, and `node()` draws one node per row of the nodes table.

### Example: A directed network of causes

The schema declares a nodes table and a links table. The links table sets directed: true and names its end columns from and to.

Try: **Shift-drag** from Missed alarm to Late to work to add a cause. **Drag** a factor to move the factor.

```javascript
const chart = Elicit({
  width: 460,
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
      // The nodes table holds a row for each factor.
      nodes: {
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
      // The links table holds a row for each cause.
      // `directed: true` gives each link a direction.
      // The column types `source` and `target` name the
      // two ends.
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
      {
        id: "late",
        label: "Late to work",
        x: 85,
        y: 45,
      },
      {
        id: "alarm",
        label: "Missed alarm",
        x: 40,
        y: 18,
      },
    ],
    links: [
      { from: "rain", to: "traffic" },
      { from: "traffic", to: "late" },
    ],
  },
  marks: [
    link({
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [
        edit.network.connect({ when: when.shift }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            when: when.noShift,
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

[Network](https://elicitjs.github.io/marks/network.md) covers the network marks, ports, edits and layouts.

## Bipartite networks

A bipartite network joins two separate entity tables through a links table whose `source` and `target` columns each declare `to`. Because every link end names its table explicitly, neither entity table needs `role: "nodes"`. `link()`, `ports`, `edit.network.connect()`, `edit.network.rewire()` and `layout.network.*` read each end from its own table.

### Example: Evidence cards linked to claim cards

The supports table links evidence rows to claims rows through source.to: "evidence" and target.to: "claims". Dragging from a right port on an evidence card lands only on a claim card.

Try: **Hover** Bike counts and **drag** from its right port onto Peak shifted to add a link. **Alt-click** a link to remove the link.

```javascript
const chart = Elicit({
  width: 500,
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
      evidence: {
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
      claims: {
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
      // Each end names the entity table it joins with
      // `to`, so neither table needs `role: "nodes"`.
      supports: {
        directed: true,
        fields: {
          source: {
            type: "source",
            to: "evidence",
          },
          target: {
            type: "target",
            to: "claims",
          },
        },
      },
    },
  },
  data: {
    evidence: [
      {
        id: "e1",
        label: "Transit survey",
        x: 20,
        y: 80,
      },
      { id: "e2", label: "Fare log", x: 20, y: 50 },
      { id: "e3", label: "Bike counts", x: 20, y: 20 },
    ],
    claims: [
      {
        id: "c1",
        label: "Ridership rose",
        x: 80,
        y: 70,
      },
      { id: "c2", label: "Peak shifted", x: 80, y: 30 },
    ],
    supports: [
      { source: "e1", target: "c1" },
      { source: "e2", target: "c2" },
    ],
  },
  marks: [
    link({
      table: "supports",
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      edits: [remove({ when: when.alt })],
    }),
    // `ports` on `evidence` starts links in `supports`
    // that can land only on `claims`.
    sticker({
      table: "evidence",
      minWidth: 124,
      minHeight: 34,
      fill: "#EBF4F6",
      stroke: "#20555A",
      channels: {
        x: {
          field: "x",
          edit: move({ channels: ["x", "y"] }),
        },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: { out: ["right"] },
          edit: edit.network.connect({
            table: "supports",
          }),
        },
      },
    }),
    sticker({
      table: "claims",
      minWidth: 124,
      minHeight: 34,
      fill: "#FDF2E9",
      stroke: "#B45309",
      channels: {
        x: {
          field: "x",
          edit: move({ channels: ["x", "y"] }),
        },
        y: { field: "y" },
        text: { field: "label" },
        ports: { value: { in: ["left"] } },
      },
    }),
  ],
});
mount(chart.dom());
```

## Referential integrity and onDelete

`onDelete` controls what happens when a referenced row is deleted. With `onDelete: "cascade"` (the default), deleting a node also deletes every link pointing to that node. With `onDelete: "restrict"`, Elicit.js refuses to delete a node while any link still points to that node. With `onDelete: "setNull"`, Elicit.js sets the referencing column to `null` and keeps the referencing row.

### Example: Nodes protected from deletion while links point to them

Both ends of links declare onDelete: "restrict". Alt-clicking a linked node leaves the node in place until you remove its links first.

Try: **Alt-click** Archive to delete an unlinked node. **Alt-click** Draft: the links keep Draft in place. **Alt-click** both links around Draft, then **Alt-click** Draft to delete Draft.

```javascript
const chart = Elicit({
  width: 460,
  height: 240,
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
      nodes: {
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
      // `onDelete: "restrict"` refuses to delete a node
      // while any link still points to that node.
      links: {
        directed: true,
        fields: {
          from: {
            type: "source",
            onDelete: "restrict",
          },
          to: {
            type: "target",
            onDelete: "restrict",
          },
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "a", label: "Research", x: 18, y: 65 },
      { id: "b", label: "Draft", x: 50, y: 65 },
      { id: "c", label: "Review", x: 82, y: 65 },
      { id: "d", label: "Archive", x: 50, y: 20 },
    ],
    links: [
      { from: "a", to: "b" },
      { from: "b", to: "c" },
    ],
  },
  marks: [
    link({
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      edits: [remove({ when: when.alt })],
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [
        edit.network.connect({ when: when.shift }),
        remove({ when: when.alt }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            when: when.noShift,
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

## A hierarchy

A hierarchy declares a nodes table and a links table with `nesting: true`, which holds a row for each parent and child pair. The chart below draws the tree as boxes inside boxes. `layout.hierarchy.contain` keeps each node’s children inside the node’s box. `edit.hierarchy.nest` moves a dropped node into the box under the pointer, or out to the top level over empty space.

### Example: Cities nested inside regions

nesting: true on the links table declares a tree. layout.hierarchy.contain places each city inside its region's box.

Try: **Drag** Montréal into East. **Drag** Vancouver out of West, and the `nesting` row for Vancouver disappears.

```javascript
const chart = Elicit({
  width: 460,
  height: 260,
  margins: {
    top: 24,
    right: 16,
    bottom: 16,
    left: 16,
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
        label: {
          type: "categorical",
          open: true,
        },
        kind: {
          type: "categorical",
          domain: ["region", "city"],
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
          domain: [0, 600],
          default: 130,
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
          default: 70,
        },
      },
      // `nesting: true` declares the links a tree, so
      // the dataset is a hierarchy.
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
      {
        id: "west",
        label: "West",
        kind: "region",
        x: 27,
        y: 55,
        w: 130,
        h: 70,
      },
      {
        id: "east",
        label: "East",
        kind: "region",
        x: 73,
        y: 55,
        w: 130,
        h: 70,
      },
      {
        id: "van",
        label: "Vancouver",
        kind: "city",
        x: 27,
        y: 55,
        w: 90,
        h: 26,
      },
      {
        id: "tor",
        label: "Toronto",
        kind: "city",
        x: 73,
        y: 55,
        w: 90,
        h: 26,
      },
      {
        id: "mtl",
        label: "Montréal",
        kind: "city",
        x: 50,
        y: 12,
        w: 90,
        h: 26,
      },
    ],
    nesting: [
      { parent: "west", child: "van" },
      { parent: "east", child: "tor" },
    ],
  },
  constraints: [
    constraints.contain({
      parent: (d) => d.kind === "region",
    }),
  ],
  // Draw the tree as boxes inside boxes.
  layout: [
    layout.hierarchy.contain({
      padding: 12,
      fit: true,
    }),
    layout.dodge(),
  ],
  marks: [
    rect({
      cornerRadius: 6,
      stroke: "#46596B",
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        edit.hierarchy.nest(),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: {
          field: "w",
          scale: null,
        },
        height: {
          field: "h",
          scale: null,
        },
        fill: {
          fn: (d) =>
            d.kind === "region" ? "#EDF7F8" : "#EBD6AD",
        },
      },
    }),
    text({
      fontSize: 11,
      channels: {
        fill: {
          fn: (d) =>
            d.kind === "region" ? null : "#14283A",
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: {
          fn: (d) =>
            d.kind === "region" ? -d.h / 2 - 8 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

[Hierarchy](https://elicitjs.github.io/marks/hierarchy.md) covers containers, arrangements, folding and the hierarchy UI.

## How each chart draws the links

The schema declares what the links mean, and each chart declares how to draw the links:

- `layout.hierarchy.contain()`, or a mark’s `contains`, draws a tree as containers. A node’s children stay inside the node and move with the node.
- `link()` draws any links table as connectors, a tree table included.
- A chart with neither places each node at the values of the node’s position fields.

Several charts can share one [dataset](https://elicitjs.github.io/dataset.md) and draw the same rows both ways at once. Give each chart its own position columns when the charts place nodes differently.

## Nested nodes with links between them

A dataset can declare a tree table and a plain links table together, so nodes nest inside each other and link across containers. With two links tables, name the one each feature uses with `table`. `link({ table: "links" })` draws the plain links and meets each container at the container’s edge. On the node mark, a `ports` channel with `edit.network.connect({ table: "links" })` adds a row to the plain links table.

### Example: Parts that nest in systems and link across them

A nesting table places parts inside systems, and a links table links parts across system borders.

Try: **Hover** a box and **drag** from a dot to another box to link the two boxes. **Drag** Cache into Backend. **Alt-click** a link to delete the link.

```javascript
const chart = Elicit({
  width: 560,
  height: 360,
  margins: {
    top: 20,
    right: 16,
    bottom: 16,
    left: 16,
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
        label: {
          type: "categorical",
          open: true,
        },
        kind: {
          type: "categorical",
          domain: ["system", "part"],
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
          domain: [0, 600],
          default: 120,
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
          default: 80,
        },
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
      {
        id: "front",
        label: "Frontend",
        kind: "system",
        x: 22,
        y: 55,
        w: 120,
        h: 80,
      },
      {
        id: "back",
        label: "Backend",
        kind: "system",
        x: 72,
        y: 55,
        w: 120,
        h: 80,
      },
      {
        id: "ui",
        label: "UI",
        kind: "part",
        x: 22,
        y: 68,
        w: 70,
        h: 26,
      },
      {
        id: "state",
        label: "State",
        kind: "part",
        x: 22,
        y: 42,
        w: 70,
        h: 26,
      },
      {
        id: "api",
        label: "API",
        kind: "part",
        x: 64,
        y: 68,
        w: 70,
        h: 26,
      },
      {
        id: "db",
        label: "Database",
        kind: "part",
        x: 82,
        y: 42,
        w: 70,
        h: 26,
      },
      {
        id: "cache",
        label: "Cache",
        kind: "part",
        x: 48,
        y: 12,
        w: 70,
        h: 26,
      },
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
    constraints.contain({
      parent: (d) => d.kind === "system",
    }),
  ],
  layout: [
    layout.hierarchy.contain({
      padding: 16,
      fit: true,
    }),
    layout.dodge(),
  ],
  marks: [
    rect({
      cornerRadius: 6,
      stroke: "#46596B",
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        edit.hierarchy.nest(),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: {
          field: "w",
          scale: null,
        },
        height: {
          field: "h",
          scale: null,
        },
        fill: {
          fn: (d) =>
            d.kind === "system" ? "#EDF7F8" : "#B2CEE6",
        },
        // `ports` draws dots on the node's edges while
        // you hover. Drag from a dot to another node to
        // link the two nodes.
        ports: {
          value: true,
          edit: edit.network.connect({
            table: "links",
          }),
        },
      },
    }),
    link({
      table: "links",
      stroke: "#20555A",
      strokeWidth: 1.5,
      edits: [remove({ when: when.alt })],
    }),
    text({
      fontSize: 11,
      channels: {
        fill: {
          fn: (d) =>
            d.kind === "system" ? null : "#14283A",
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: {
          fn: (d) =>
            d.kind === "system" ? -d.h / 2 - 8 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## A tree drawn as boxes and as connectors

The first chart below declares `layout.hierarchy.contain()` and draws boxes inside boxes. The second chart declares no containment, so each node stays at its `nx` and `ny` values, and `link()` draws the same nesting table as connectors from each system to its parts. Each chart reads its own position columns.

Both charts encode the `folded` column on a [`fold`](https://elicitjs.github.io/marks/hierarchy/fold.md) channel. Folding a node in one chart writes `folded`, so the other chart folds the node too, and the network chart hides the links below the folded node.

### Example: Folding a node in two charts at once

The first chart draws the nesting table as boxes with layout.hierarchy.contain(). The second chart draws the same table as connectors with link(). Both charts set fold: { field: "folded", edit: edit.hierarchy.fold() }.

Try: **Click** the **−** on Backend in either chart, and both charts fold Backend. **Drag** a part in the network chart, and the boxes in the first chart stay in place.

```javascript
// Two charts draw one dataset that holds a nesting
// table. The first chart draws boxes inside boxes at
// `x` and `y`. The second chart draws a network at `nx`
// and `ny`.
const ds = Elicit.dataset({
  schema: {
    structure: "network",
    tables: {
      nodes: {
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
          domain: ["system", "part"],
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
          domain: [0, 600],
          default: 110,
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
          default: 34,
        },
        nx: {
          type: "quantitative",
          domain: [0, 100],
        },
        ny: {
          type: "quantitative",
          domain: [0, 100],
        },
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
      {
        id: "front",
        label: "Frontend",
        kind: "system",
        x: 22,
        y: 55,
        w: 120,
        h: 80,
        nx: 20,
        ny: 80,
        folded: false,
      },
      {
        id: "back",
        label: "Backend",
        kind: "system",
        x: 72,
        y: 55,
        w: 120,
        h: 80,
        nx: 70,
        ny: 80,
        folded: false,
      },
      {
        id: "ui",
        label: "UI",
        kind: "part",
        x: 22,
        y: 68,
        w: 70,
        h: 26,
        nx: 8,
        ny: 30,
        folded: false,
      },
      {
        id: "state",
        label: "State",
        kind: "part",
        x: 22,
        y: 42,
        w: 70,
        h: 26,
        nx: 32,
        ny: 30,
        folded: false,
      },
      {
        id: "api",
        label: "API",
        kind: "part",
        x: 64,
        y: 68,
        w: 70,
        h: 26,
        nx: 58,
        ny: 30,
        folded: false,
      },
      {
        id: "db",
        label: "Database",
        kind: "part",
        x: 82,
        y: 42,
        w: 70,
        h: 26,
        nx: 82,
        ny: 30,
        folded: false,
      },
      {
        id: "cache",
        label: "Cache",
        kind: "part",
        x: 50,
        y: 10,
        w: 70,
        h: 26,
        nx: 95,
        ny: 72,
        folded: false,
      },
    ],
    nesting: [
      { child: "ui", parent: "front" },
      { child: "state", parent: "front" },
      { child: "api", parent: "back" },
      { child: "db", parent: "back" },
    ],
  },
  constraints: [
    constraints.contain({
      parent: (d) => d.kind === "system",
    }),
  ],
});

// The first chart draws the hierarchy as boxes inside
// boxes.
const boxes = ds.chart({
  width: 560,
  height: 300,
  margins: {
    top: 24,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  layout: [
    layout.hierarchy.contain({
      padding: 16,
      fit: true,
    }),
    layout.dodge(),
  ],
  marks: [
    rect({
      cornerRadius: 6,
      stroke: "#46596B",
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        edit.hierarchy.nest(),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: {
          field: "w",
          scale: null,
        },
        height: {
          field: "h",
          scale: null,
        },
        fill: {
          fn: (d) =>
            d.kind === "system" ? "#EDF7F8" : "#B2CEE6",
        },
        fold: {
          field: "folded",
          edit: edit.hierarchy.fold(),
        },
      },
    }),
    text({
      fontSize: 11,
      channels: {
        fill: {
          fn: (d) =>
            d.kind === "system" && !d.folded
              ? null
              : "#14283A",
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: {
          fn: (d) =>
            d.kind === "system" && !d.folded
              ? -d.h / 2 - 8
              : 0,
        },
      },
    }),
  ],
});

// The second chart draws the same nesting table as a
// network. The chart has no containment layout, so each
// node sits at `nx` and `ny`. `link()` draws a
// connector from each system to each of its parts.
const network = ds.chart({
  width: 560,
  height: 260,
  margins: {
    top: 24,
    right: 40,
    bottom: 24,
    left: 40,
  },
  axes: false,
  marks: [
    link({
      stroke: "#20555A",
      strokeWidth: 1.5,
      arrow: "none",
    }),
    node({
      // Place the label 26 px below the dot, clear of
      // the fold button.
      dy: 26,
      fill: (d) =>
        d.kind === "system" ? "#EDF7F8" : "#B2CEE6",
      stroke: "#46596B",
      channels: {
        x: {
          field: "nx",
          edit: move({ channels: ["x", "y"] }),
        },
        y: { field: "ny" },
        size: {
          fn: (d) => (d.kind === "system" ? 16 : 10),
        },
        text: { field: "label" },
        fold: {
          field: "folded",
          edit: edit.hierarchy.fold(),
        },
      },
    }),
  ],
});

mount(boxes.dom());
mount(network.dom());
```

## Several links tables

A dataset can declare several links tables and tables with no role. A mark, edit or layout that reads a links table takes the only one. With several links tables, name one with `table`:

```js
link({ table: "links" });
edit.network.connect({ table: "links" });
layout.network.layered({ table: "links" });
```

`layout.network.tree()` and the hierarchy features take the tree table when `table` is left out, so they need no `table` beside other links tables. A dataset declares at most one tree table, and a second one throws an error.
