# Hierarchy

> Source: https://elicitjs.github.io/marks/hierarchy/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **hierarchy** is nodes that sit inside each other. The data is a network whose links form a tree: one table of nodes, and a table declared `nesting: true` with one row per containment. Each chart says how it draws the tree: as boxes inside boxes, with `layout.hierarchy.contain` or a mark’s `contains`, or as links.

For architecture diagrams, statecharts and swimlanes that mix nesting with links, see [Diagrams](https://elicitjs.github.io/diagrams.md).

## API reference

### `nesting: true`

A network whose links form a tree: a `nodes` table and a table declared `nesting: true` (or `tree: true`). One nesting row says one node is inside another. A plain `links` table is optional.

```ts
schema: { structure: "network", tables: { nodes, nesting: { nesting: true, fields }, links? } }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `table` | `required` | One row per node. Needs a `key: true` column. Named anything with `role: "nodes"`. |
| `nesting` | `table` | `required` | `{ nesting: true, fields }`, under any name. One column of type `child` is the contained node and one of type `parent` its container. A node has at most one container. A dataset holds one such table. Further columns take a `type`, `domain` and `default` as usual. |
| `links` | `table` | `none` | As in a [network](https://elicitjs.github.io/marks/network.md). Beside a nesting table, name it: `link({ table: "links" })` draws it and `edit.network.connect({ table: "links" })` edits it. |

## Declaring the structure

Declare a `nodes` table and a table with `nesting: true` under `structure: "network"`. `tree: true` is the same fact under its other name. A plain `links` table beside it is optional.

```js
schema: {
  structure: "network",
  tables: {
    nodes: {
      id: { type: "categorical", key: true, open: true },
      kind: { type: "categorical", domain: ["group", "note"] },
      x: { type: "quantitative", domain: [0, 100] },
      y: { type: "quantitative", domain: [0, 100] },
      w: { type: "quantitative", domain: [0, 600], default: 130 },
      h: { type: "quantitative", domain: [0, 400], default: 80 },
    },
    nesting: {
      nesting: true,
      fields: {
        child: { type: "child" },
        parent: { type: "parent" },
      },
    },
  },
}
```

`getData()`, `onChange` and `setData` use one array per table. A table you leave out of `data` starts empty.

The schema says only that the links form a tree. Each chart says how it draws that tree. `layout.hierarchy.contain()`, or a mark's `contains`, keeps a node's contents inside it. A chart with neither leaves every node where its columns put it, and can draw the tree with a `link` mark, as [One tree, two drawings](https://elicitjs.github.io/structure.md#two-drawings) does. See [Structure](https://elicitjs.github.io/structure.md) for how the tables fit together.

### Example: Groups and notes

constraints.contain picks the rows that hold others; layout.hierarchy.contain({ fit: true }) sizes them to their contents.

Try: **Drag** a note into a group or out of one. **Drag** a group to move it with its contents. Watch `nesting` and the group’s `w`/`h` in the data.

```javascript
const chart = Elicit({
  width: 520, height: 340,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["group", "note"] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 130 },
        h: { type: "quantitative", domain: [0, 400], default: 80 },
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
      { id: "g1", label: "Research", kind: "group", x: 25, y: 60, w: 130, h: 80 },
      { id: "g2", label: "Build", kind: "group", x: 75, y: 60, w: 130, h: 80 },
      { id: "n1", label: "Interviews", kind: "note", x: 20, y: 68, w: 88, h: 28 },
      { id: "n2", label: "Survey", kind: "note", x: 28, y: 50, w: 88, h: 28 },
      { id: "n3", label: "Prototype", kind: "note", x: 75, y: 60, w: 88, h: 28 },
      { id: "n4", label: "Drag me in", kind: "note", x: 50, y: 14, w: 88, h: 28 },
    ],
    nesting: [
      { child: "n1", parent: "g1" },
      { child: "n2", parent: "g1" },
      { child: "n3", parent: "g2" },
    ],
  },
  constraints: [
    // Only groups hold other nodes.
    constraints.contain({ parent: (d) => d.kind === "group" }),
  ],
  layout: [
    // A group's size follows its contents; a note keeps its own.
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
        fill: { fn: (d) => (d.kind === "group" ? "#EDF7F8" : "#EBD6AD") },
      },
    }),
    text({
      fontSize: 11,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        // A group's name sits above its box, which is as tall as its `h` column.
        dy: { fn: (d) => (d.kind === "group" ? -d.h / 2 - 8 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

## The nesting table

The nesting table is declared like any other table: a field map, with a type for every column.

It needs one column of type `child`, the contained node, and one of type `parent`, its container. Both are references to the nodes table's `key: true` column, so their values are node identities. The types name the two ends, so the column names and their order are yours.

```js
nesting: {
  nesting: true,
  fields: {
    child: { type: "child" },    // the contained node
    parent: { type: "parent" },   // its container
  },
}
```

One row is one membership. A node with no row is at the top level. `nesting: true` states that a node has at most one container, and cannot contain itself or any node inside it. A row from `data` or `setData` that breaks either rule is dropped with a warning, and so is a row that names a missing node.

Add any other columns you want to record about a membership. They take a `type`, a `domain` and a `default` like columns anywhere else. A row made by a drop takes each column's `default`, or the value you pass in `edit.hierarchy.nest({ defaults })`.

```js
nesting: {
  nesting: true,
  fields: {
    child: { type: "child" },
    parent: { type: "parent" },
    coder: { type: "categorical", domain: ["seed", "participant"], default: "participant" },
  },
}
```

Deleting a node deletes everything inside it, at every depth, with the nesting rows and links that name them. `remove({ children: "keep" })` moves what it holds up to its parent instead. See [Adding and removing nodes](https://elicitjs.github.io/marks/hierarchy/editing.md#add-remove).

## Naming the tables

Name the tables for your data. The nodes table takes `role: "nodes"`; a table called `nodes` needs no `role`, which is the short form used above. The nesting table needs only `nesting: true`.

```js
tables: {
  topics:      { role: "nodes", fields: { … } },
  memberships: { nesting: true, fields: { … } },
}
```

`data`, `getData()` and `setData` are then keyed `topics` and `memberships`. Marks, constraints, layouts and edits find the nodes by their role and the tree by its declaration.

### Example: Named tables, and a column on the membership

topics and memberships. A dropped quote's row takes coder's default.

Try: **Drag** the loose quote into a theme and read its `memberships` row: `coder` is `participant`, where the seeded rows say `seed`.

```javascript
const chart = Elicit({
  width: 520, height: 320,
  margins: { top: 20, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      // Named for the data; `role` says which table each one is.
      topics: {
        role: "nodes",
        fields: {
          name: { type: "categorical", key: true, open: true },
          kind: { type: "categorical", domain: ["theme", "quote"] },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
          w: { type: "quantitative", domain: [0, 600], default: 130 },
          h: { type: "quantitative", domain: [0, 400], default: 80 },
        },
      },
      memberships: {
        nesting: true,
        fields: {
          // The column types say which end is which.
          quote: { type: "child" },
          theme: { type: "parent" },
          // A column of its own: every membership row carries one.
          coder: { type: "categorical", domain: ["seed", "participant"], default: "participant" },
        },
      },
    },
  },
  data: {
    topics: [
      { name: "Trust", kind: "theme", x: 25, y: 58, w: 130, h: 80 },
      { name: "Cost", kind: "theme", x: 75, y: 58, w: 130, h: 80 },
      { name: "\u201cIt just works\u201d", kind: "quote", x: 25, y: 58, w: 104, h: 26 },
      { name: "\u201cToo pricey\u201d", kind: "quote", x: 75, y: 58, w: 104, h: 26 },
      { name: "\u201cWho sees my data?\u201d", kind: "quote", x: 50, y: 12, w: 140, h: 26 },
    ],
    memberships: [
      { quote: "\u201cIt just works\u201d", theme: "Trust", coder: "seed" },
      { quote: "\u201cToo pricey\u201d", theme: "Cost", coder: "seed" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "theme" }),
  ],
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
        fill: { fn: (d) => (d.kind === "theme" ? "#EDF7F8" : "#EBD6AD") },
      },
    }),
    text({
      fontSize: 11,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "name" },
        dy: { fn: (d) => (d.kind === "theme" ? -d.h / 2 - 8 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```
