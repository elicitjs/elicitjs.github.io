# Sets

> Source: https://elicitjs.github.io/marks/sets/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **sets** table records which nodes belong to which sets. Unlike a tree, a sets table lets one node belong to several sets at once. Declare a network with a `nodes` table and a links table with `sets: true`. `layout.sets.contain()` draws each set as a container fitted around the set's members, and the `edit.sets.*` edits add and remove memberships.

## API reference

### `sets: true`

Declares a network that records set membership. The schema holds a `nodes` table and a membership table with `sets: true`, which holds one row per `(set, member)` pair. A member can belong to many sets. A plain `links` table may sit beside the membership table.

```ts
schema: { structure: "network", tables: { nodes, memberships: { sets: true, fields }, links? } }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `nodes` | `table` | `required` | Holds one row per node, for sets and members alike. Requires a `key: true` column. Under another name, the table takes `role: "nodes"`. |
| `memberships` | `table` | `required` | Declared as `{ sets: true, fields }` under any name. The column of type `set` names the set, and the column of type `member` names the member. Other columns take a `type`, `domain` and `default` like any column. |
| `links` | `table` | `none` | Holds links between nodes, as in a [network](https://elicitjs.github.io/marks/network.md). Beside a sets table, name the links table on each mark and edit: `link({ table: "links" })` draws the links, and `edit.network.connect({ table: "links" })` writes new links to the table. |

## Declaring the structure

Under `structure: "network"`, declare a `nodes` table and a links table with `sets: true`. You may also declare a plain `links` table beside the two.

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
      kind: {
        type: "categorical",
        domain: ["set", "item"],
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
        default: 76,
      },
    },
    memberships: {
      sets: true,
      fields: {
        set: { type: "set" },
        member: { type: "member" },
      },
    },
  },
},
```

`getData()`, `onChange` and `setData` pass the data as an object that holds one array of rows per table, keyed by the table’s name. A table that `data` leaves out starts empty.

The schema declares only that the links record set membership. The layouts decide how the chart draws the sets: `layout.sets.contain()` draws each set as a container, and the containers overlap where sets share members. `layout.sets.arrange()` groups members that share sets and moves each non-member out of a set's container. [Structure](https://elicitjs.github.io/structure.md) explains how tables and facts combine across networks, hierarchies and sets.

### Example: Overlapping sets

constraints.sets() decides which node rows act as sets and which act as members. layout.sets.contain({ fit: true }) grows and shrinks each container around the container's members.

Try: **Shift-drag** Nuclear into Fast to Deploy. Nuclear joins Fast to Deploy and stays in High Impact. **Alt-drag** Wind onto High Impact. Wind leaves High Impact and stays in Fast to Deploy. **Drag** High Impact. High Impact’s members move with the container, and Fast to Deploy resizes around the members that the two sets share.

```javascript
const chart = Elicit({
  width: 560,
  height: 340,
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
          domain: ["set", "item"],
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
          default: 76,
        },
      },
      memberships: {
        sets: true,
        fields: {
          set: { type: "set" },
          member: { type: "member" },
        },
      },
    },
  },
  data: {
    nodes: [
      {
        id: "impact",
        label: "High Impact",
        kind: "set",
        x: 30,
        y: 55,
        w: 160,
        h: 120,
      },
      {
        id: "fast",
        label: "Fast to Deploy",
        kind: "set",
        x: 68,
        y: 55,
        w: 160,
        h: 120,
      },
      {
        id: "nuc",
        label: "Nuclear",
        kind: "item",
        x: 20,
        y: 60,
        w: 86,
        h: 26,
      },
      {
        id: "wind",
        label: "Wind",
        kind: "item",
        x: 50,
        y: 62,
        w: 86,
        h: 26,
      },
      {
        id: "solar",
        label: "Solar",
        kind: "item",
        x: 50,
        y: 40,
        w: 86,
        h: 26,
      },
      {
        id: "pumps",
        label: "Heat Pumps",
        kind: "item",
        x: 80,
        y: 55,
        w: 94,
        h: 26,
      },
      {
        id: "h2",
        label: "Hydrogen",
        kind: "item",
        x: 18,
        y: 15,
        w: 86,
        h: 26,
      },
    ],
    memberships: [
      { set: "impact", member: "nuc" },
      { set: "impact", member: "wind" },
      { set: "fast", member: "wind" },
      { set: "impact", member: "solar" },
      { set: "fast", member: "solar" },
      { set: "fast", member: "pumps" },
    ],
  },
  constraints: [
    constraints.sets({
      set: (d) => d.kind === "set",
      member: (d) => d.kind === "item",
      maxDepth: 1,
    }),
  ],
  layout: [
    layout.sets.contain({
      padding: {
        top: 28,
        right: 14,
        bottom: 14,
        left: 14,
      },
      fit: true,
    }),
    layout.sets.arrange({
      gap: 10,
      margin: 14,
    }),
  ],
  marks: [
    rect({
      id: "sets",
      where: (d) => d.kind === "set",
      cornerRadius: 10,
      fillOpacity: 0.14,
      strokeWidth: 1.8,
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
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
        fill: { field: "label" },
        stroke: { field: "label" },
      },
    }),
    rect({
      id: "items",
      where: (d) => d.kind === "item",
      cornerRadius: 13,
      fill: "#FFFFFF",
      stroke: "#46596B",
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        edit.sets.assign({ when: edit.when.plain }),
        edit.sets.join({ when: edit.when.shift }),
        edit.sets.leave({ when: edit.when.alt }),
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
      },
    }),
    text({
      fontSize: 11,
      avoidOverlap: true,
      channels: {
        fill: {
          fn: (d) =>
            d.kind === "set" ? null : "#14283A",
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: {
          fn: (d) =>
            d.kind === "set" ? -d.h / 2 + 14 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## The memberships table

Declare the memberships table like any other links table, with one column of type `set` and one column of type `member`. Both columns hold values of the nodes table’s `key: true` column, so each value names a node. The two columns may come in either order.

```js
memberships: {
  sets: true,
  fields: {
    set: { type: "set" },
    member: { type: "member" },
  },
},
```

Each row records one membership: the `set` column names the set, and the `member` column names the member. A node that appears in no row as a member belongs to no set. `sets: true` sets `directed: true`, `multi: false` and `selfLoops: false`. Declaring the opposite of one of these facts throws an error. A table with `nesting: true` gives each node one parent, but a sets table lets a node belong to any number of sets.

When a seed row puts a node inside itself, repeats a `(set, member)` pair or closes a cycle, Elicit.js keeps the row in the data and logs a warning. The containers ignore the row. Elicit.js refuses an edit that would add such a row.

Add columns to record facts about each membership, such as confidence or provenance. When a drop mints a membership row, each extra column takes its value from the edit’s `defaults` option, else from the column’s schema `default`. `edit.sets.assign`, `join` and `toggle` take `defaults`.

```js
memberships: {
  sets: true,
  fields: {
    set: { type: "set" },
    member: { type: "member" },
    source: {
      type: "categorical",
      domain: ["seed", "participant"],
      default: "participant",
    },
  },
},
```

`edit.remove()` on a set node dissolves the set. Elicit.js drops the set’s membership rows. The set’s members stay in `nodes` and keep their other memberships.

## Naming the tables

Name the tables after your domain. When the node table has a name other than `nodes`, give the node table `role: "nodes"`. The membership table takes any name with `sets: true`.

```js
tables: {
  topics:     { role: "nodes", fields: { … } },
  belongings: { sets: true, fields: { … } },
}
```

Marks, constraints, layouts and edits find the node table by its role and the memberships table by `sets: true`.

### Example: Quotes sorted into themes in tables named topics and belongings

The nodes table is named topics, and the memberships table is named belongings. A drop mints a belongings row whose source column takes the schema default, participant.

Try: **Drag** No lock-in into the overlap between Trust and Cost, or **Shift-drag** Open roadmap into Cost. Each new `belongings` row records `source: "participant"`.

```javascript
const chart = Elicit({
  width: 520,
  height: 320,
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
            default: 140,
          },
          h: {
            type: "quantitative",
            domain: [0, 400],
            default: 80,
          },
        },
      },
      belongings: {
        sets: true,
        fields: {
          theme: { type: "set" },
          quote: { type: "member" },
          source: {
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
        x: 30,
        y: 58,
        w: 150,
        h: 90,
      },
      {
        name: "Cost",
        kind: "theme",
        x: 70,
        y: 58,
        w: 150,
        h: 90,
      },
      {
        name: "Clear pricing",
        kind: "quote",
        x: 50,
        y: 58,
        w: 98,
        h: 26,
      },
      {
        name: "Open roadmap",
        kind: "quote",
        x: 22,
        y: 58,
        w: 102,
        h: 26,
      },
      {
        name: "Free tier",
        kind: "quote",
        x: 78,
        y: 58,
        w: 84,
        h: 26,
      },
      {
        name: "No lock-in",
        kind: "quote",
        x: 50,
        y: 14,
        w: 88,
        h: 26,
      },
    ],
    belongings: [
      {
        theme: "Trust",
        quote: "Open roadmap",
        source: "seed",
      },
      {
        theme: "Trust",
        quote: "Clear pricing",
        source: "seed",
      },
      {
        theme: "Cost",
        quote: "Clear pricing",
        source: "seed",
      },
      {
        theme: "Cost",
        quote: "Free tier",
        source: "seed",
      },
    ],
  },
  constraints: [
    constraints.sets({
      set: (d) => d.kind === "theme",
      member: (d) => d.kind === "quote",
      maxDepth: 1,
    }),
  ],
  layout: [
    layout.sets.contain({
      padding: {
        top: 28,
        right: 14,
        bottom: 14,
        left: 14,
      },
      fit: true,
    }),
    layout.sets.arrange({
      gap: 10,
      margin: 14,
    }),
  ],
  marks: [
    rect({
      id: "themes",
      where: (d) => d.kind === "theme",
      cornerRadius: 8,
      fillOpacity: 0.14,
      strokeWidth: 1.6,
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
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
        fill: { field: "name" },
        stroke: { field: "name" },
      },
    }),
    rect({
      id: "quotes",
      where: (d) => d.kind === "quote",
      cornerRadius: 12,
      fill: "#FFFFFF",
      stroke: "#46596B",
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        edit.sets.assign({ when: edit.when.plain }),
        edit.sets.join({ when: edit.when.shift }),
        edit.sets.leave({ when: edit.when.alt }),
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
      },
    }),
    text({
      fontSize: 11,
      avoidOverlap: true,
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
            d.kind === "theme" ? -d.h / 2 + 14 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Where to go next

- [Containers & shapes](https://elicitjs.github.io/marks/sets/containers.md) fits rectangles and circles around their members, draws subsets and equal sets as concentric rings, and sets membership rules with `constraints.sets()`.
- [Arranging & labels](https://elicitjs.github.io/marks/sets/arrange.md) groups members that share sets with `layout.sets.arrange()`, and keeps set titles apart with `avoidOverlap: true`.
- [Editing sets](https://elicitjs.github.io/marks/sets/editing.md) picks the `assign`, `join` or `leave` drag with `when`, moves members with their container, edits sets inside other sets, and runs the `toggle`, `union`, `intersect`, `difference` and `group` commit edits.
- [Sets UI](https://elicitjs.github.io/marks/sets/ui.md) attaches `ui.sets()`, which shows membership chips on items, union, intersect and subtract menus on sets, and a bar that adds several selected items to a set or puts the items in a new set.
