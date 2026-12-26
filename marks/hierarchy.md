# Hierarchy

> Source: https://elicitjs.github.io/marks/hierarchy/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **hierarchy** dataset records which node sits inside which other node. The schema declares a network with a table of nodes and a table declared `nesting: true`, which holds one row for each node inside a container. Each chart picks how to draw the tree: as boxes inside boxes, with `layout.hierarchy.contain` or a mark’s `contains`, or as links.

For architecture diagrams, statecharts and swimlanes that mix nesting with links, see [Diagrams](https://elicitjs.github.io/diagrams.md).

## API reference

### `nesting: true`

Declares a network whose nesting rows form a tree: a `nodes` table and a table declared `nesting: true` (or `tree: true`). Each nesting row places one node inside another. A plain `links` table is optional.

```ts
schema: { structure: "network", tables: { nodes, nesting: { nesting: true, fields }, links? } }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `table` | `required` | Holds one row for each node, and requires a `key: true` column. Under another name, the table takes `role: "nodes"`. |
| `nesting` | `table` | `required` | Declared as `{ nesting: true, fields }`, under any name. A column of type `child` names the contained node, and a column of type `parent` names the container. Each node has at most one container. A dataset holds one nesting table. Further columns take a `type`, `domain` and `default`, as in any table. |
| `links` | `table` | `none` | Holds links between nodes, as in a [network](https://elicitjs.github.io/marks/network.md). Beside a nesting table, a `link()` mark draws nothing until the mark names the links table: `link({ table: "links" })`. `edit.network.connect()` writes the table named `links`. Under any other name, pass the name: `edit.network.connect({ table: "edges" })`. |

## Declaring the structure

Declare a `nodes` table and a table with `nesting: true` under `structure: "network"`. `tree: true` declares the same fact as `nesting: true`. You may add a plain `links` table beside the nesting table.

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
      kind: {
        type: "categorical",
        domain: ["group", "note"],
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
  },
},
```

`getData()`, `onChange` and `setData` use one array per table. A table you leave out of `data` starts empty.

The schema declares only that the nesting rows form a tree. Each chart sets how the tree is drawn. `layout.hierarchy.contain()`, or a mark's `contains`, keeps each container's contents inside the container's box. A chart with neither option draws each node where the node's own columns place it. A chart without containers can draw the tree with a `link` mark, as [A tree drawn as boxes and as connectors](https://elicitjs.github.io/structure.md#two-drawings) does. See [Structure](https://elicitjs.github.io/structure.md) for how the tables relate to each other.

### Example: Notes dropped into groups that fit their contents

constraints.contain lets only the rows of kind group hold other nodes. layout.hierarchy.contain({ fit: true }) sizes each group to enclose its notes.

Try: **Drag** a note into a group or out of one. **Drag** a group, and the group’s notes move with it. The data shows the new `nesting` rows and the group’s new `w` and `h`.

```javascript
const chart = Elicit({
  width: 520,
  height: 340,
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
          domain: ["group", "note"],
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
    },
  },
  data: {
    nodes: [
      {
        id: "g1",
        label: "Research",
        kind: "group",
        x: 25,
        y: 60,
        w: 130,
        h: 80,
      },
      {
        id: "g2",
        label: "Build",
        kind: "group",
        x: 75,
        y: 60,
        w: 130,
        h: 80,
      },
      {
        id: "n1",
        label: "Interviews",
        kind: "note",
        x: 20,
        y: 68,
        w: 88,
        h: 28,
      },
      {
        id: "n2",
        label: "Survey",
        kind: "note",
        x: 28,
        y: 50,
        w: 88,
        h: 28,
      },
      {
        id: "n3",
        label: "Prototype",
        kind: "note",
        x: 75,
        y: 60,
        w: 88,
        h: 28,
      },
      {
        id: "n4",
        label: "Drag me in",
        kind: "note",
        x: 50,
        y: 14,
        w: 88,
        h: 28,
      },
    ],
    nesting: [
      { child: "n1", parent: "g1" },
      { child: "n2", parent: "g1" },
      { child: "n3", parent: "g2" },
    ],
  },
  constraints: [
    // Only groups hold other nodes.
    constraints.contain({
      parent: (d) => d.kind === "group",
    }),
  ],
  layout: [
    // `fit: true` sizes each group to enclose its
    // contents. A note keeps the size in its row.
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
            d.kind === "group" ? "#EDF7F8" : "#EBD6AD",
        },
      },
    }),
    text({
      fontSize: 11,
      channels: {
        fill: {
          fn: (d) =>
            d.kind === "group" ? null : "#14283A",
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        // `dy` lifts a group's name above the group's
        // box, which is `h` pixels tall.
        dy: {
          fn: (d) =>
            d.kind === "group" ? -d.h / 2 - 8 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## The nesting table

Declare the nesting table like any other table, with a field map that gives every column a type.

The nesting table requires one column of type `child`, which names the contained node, and one column of type `parent`, which names the container. Both columns reference the nodes table's `key: true` column, so each value names a node. The column types mark the two ends, so you choose the column names and their order.

```js
nesting: {
  nesting: true,
  fields: {
    // `child` names the contained node, and `parent`
    // names the container.
    child: { type: "child" },
    parent: { type: "parent" },
  },
},
```

Each row places one node inside one container. A node that no row names as `child` sits at the top level. `nesting: true` allows each node at most one container, and forbids a node from containing itself or any node inside it. When a row from `data` or `setData` breaks either rule or names a missing node, Elicit.js keeps the row in the data and logs a warning. The containers ignore the row. Elicit.js refuses an edit that would add such a row.

Add columns to the nesting table to record facts about each membership. Each extra column takes a `type`, a `domain` and a `default`, as in any other table. A row that a drop creates takes each column's `default`, or the value you pass in `edit.hierarchy.nest({ defaults })`.

```js
nesting: {
  nesting: true,
  fields: {
    child: { type: "child" },
    parent: { type: "parent" },
    coder: {
      type: "categorical",
      domain: ["seed", "participant"],
      default: "participant",
    },
  },
},
```

Removing a node removes every node inside it, at every depth, with the nesting rows and links that name those nodes. `remove({ children: "keep" })` instead moves the removed node's contents up to the removed node's parent. See [Adding and removing nodes](https://elicitjs.github.io/marks/hierarchy/editing.md#add-remove).

## Naming the tables

You can name the tables for your data. Give the nodes table `role: "nodes"`. A table named `nodes` needs no `role`, as in the examples above. The nesting table needs only `nesting: true`, under any name.

```js
tables: {
  topics:      { role: "nodes", fields: { … } },
  memberships: { nesting: true, fields: { … } },
}
```

`data`, `getData()` and `setData` then key the rows by `topics` and `memberships`. Marks, constraints, layouts and edits find the nodes table by its `role` and the nesting table by `nesting: true`.

### Example: Named tables with a coder column on each membership

The schema names the nodes table topics and the nesting table memberships. Dropping a quote into a theme adds a memberships row, and coder takes the column's default, participant.

Try: **Drag** the loose quote into a theme. The quote’s new `memberships` row sets `coder` to `participant`, and the seeded rows keep `seed`.

```javascript
const chart = Elicit({
  width: 520,
  height: 320,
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
      // The tables take names from the data, and `role`
      // marks `topics` as the nodes table.
      topics: {
        role: "nodes",
        fields: {
          name: {
            type: "categorical",
            key: true,
            open: true,
          },
          kind: {
            type: "categorical",
            domain: ["theme", "quote"],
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
            default: 80,
          },
        },
      },
      memberships: {
        nesting: true,
        fields: {
          // The `child` and `parent` types mark the two
          // ends of each membership.
          quote: { type: "child" },
          theme: { type: "parent" },
          // `coder` records who made each membership. A
          // row that a drop creates takes the
          // `default`.
          coder: {
            type: "categorical",
            domain: ["seed", "participant"],
            default: "participant",
          },
        },
      },
    },
  },
  data: {
    topics: [
      {
        name: "Trust",
        kind: "theme",
        x: 25,
        y: 58,
        w: 130,
        h: 80,
      },
      {
        name: "Cost",
        kind: "theme",
        x: 75,
        y: 58,
        w: 130,
        h: 80,
      },
      {
        name: "\u201cIt just works\u201d",
        kind: "quote",
        x: 25,
        y: 58,
        w: 104,
        h: 26,
      },
      {
        name: "\u201cToo pricey\u201d",
        kind: "quote",
        x: 75,
        y: 58,
        w: 104,
        h: 26,
      },
      {
        name: "\u201cWho sees my data?\u201d",
        kind: "quote",
        x: 50,
        y: 12,
        w: 140,
        h: 26,
      },
    ],
    memberships: [
      {
        quote: "\u201cIt just works\u201d",
        theme: "Trust",
        coder: "seed",
      },
      {
        quote: "\u201cToo pricey\u201d",
        theme: "Cost",
        coder: "seed",
      },
    ],
  },
  constraints: [
    constraints.contain({
      parent: (d) => d.kind === "theme",
    }),
  ],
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
            d.kind === "theme" ? "#EDF7F8" : "#EBD6AD",
        },
      },
    }),
    text({
      fontSize: 11,
      channels: {
        fill: {
          fn: (d) =>
            d.kind === "theme" ? null : "#14283A",
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "name" },
        dy: {
          fn: (d) =>
            d.kind === "theme" ? -d.h / 2 - 8 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```
