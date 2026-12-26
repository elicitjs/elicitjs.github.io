# Containers

> Source: https://elicitjs.github.io/marks/hierarchy/containers/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`constraints.contain` sets which nodes may hold other nodes. `layout.hierarchy.contain` keeps a container’s contents inside the container’s box, and with `fit` sizes the box to enclose them. A mark’s `contains` option sets both for the rows that the mark draws, and `layout.dodge` pushes overlapping contents apart.

## API reference

### `constraints.contain(options)`

A constraint on the `nesting` table that sets which nodes may hold which, checked on the rows alone. The constraint checks every edit and every `ds.set`. Rows from the seed or `setData` that break the rule are kept, and one warning names them. Elicit.js refuses an edit only when the edit adds a new break.

JSON keyword: `constraints.contain`

```ts
constraints.contain({ parent?, child?, maxDepth?, maxChildren?, table? }) → Constraint
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `string` | `'tree'` | Names the nesting table: the table’s name, or `"tree"` for the dataset’s only nesting table. |
| `parent` | `(d, i, rows) => boolean` | `any node` | Returns `true` for the rows of the nodes table that may hold other nodes. |
| `child` | `(d, i, rows) => boolean` | `any node` | Returns `true` for the rows of the nodes table that may sit inside a container. |
| `maxDepth` | `number` | `∞` | The deepest level a node may sit at. Top-level nodes sit at depth 0. |
| `maxChildren` | `number` | `∞` | The most direct children that one container may hold. |

### `mark.contains`

An option on a mark that draws the nodes of a hierarchy: `point`, `rect`, `ellipse`, `shape` or a `composite`. `contains` draws the tree as containers, lets only the mark’s rows hold others, and sets their `padding` and `fit`. The option acts as `constraints.contain` plus `layout.hierarchy.contain`, limited to the mark’s rows.

JSON keyword: `contains`

```ts
contains: true | ((d, i, rows) => boolean) | { where?, padding?, fit? }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `where` | `(d, i, rows) => boolean` | `every row the mark boxes` | Returns `true` for the mark’s rows that may hold other nodes. |
| `padding` | `number \| { top, right, bottom, left }` | `10` | Sets the room, in px, between a container’s edge and its contents. |
| `fit` | `boolean \| 'x' \| 'y'` | `false` | `true` sizes the container to enclose its contents on both axes. `"x"` sizes only the width, and `"y"` only the height. `false` keeps the container’s given size. |

## Containers

Two options set up containment. A constraint sets **eligibility**: which rows may hold which, checked on the rows alone. A layout sets **geometry**: where the contents sit and how large each container is, in pixels.

- `constraints.contain({ parent, child, maxDepth, maxChildren })` sets which rows may hold others, which rows may sit inside a container, how deep the nesting may go and how many children a container may hold. The constraint checks every edit and every `ds.set`. Rows from the seed or `setData` that break the rule are kept, and one warning names them. Elicit.js refuses an edit only when the edit adds a new break.
- `layout.hierarchy.contain({ where, padding, fit })` draws the tree as containers: a node's contents stay inside the node's box and move with the node. `padding` sets the room between a container's edge and its contents. `fit` sets whether the container sizes itself to enclose its contents: `true`, `"x"`, `"y"` or `false`. `where` picks the containers that take this `padding` and `fit`, and the other containers keep the default padding. `constraints.contain` or a mark's `contains` still sets which rows may take a drop.

```js
constraints: [
  constraints.contain({
    parent: (d) => d.kind === "group",
  }),
],
layout: [
  layout.hierarchy.contain({
    padding: 12,
    fit: true,
  }),
],
```

The mark option `contains` sets eligibility and geometry together, for the rows that one mark draws. Use `contains` when a chart draws different kinds of node with separate marks, or when one mark draws all the containers:

```js
rect({
  contains: {
    where: (d) => d.kind === "group",
    padding: 12,
    fit: true,
  },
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
});
```

`contains: true` lets every row that the mark draws hold others. `contains: (d) => …` picks the rows that may hold others, with the default padding. With `scale: null`, Elicit.js encodes `w` and `h` directly as pixels.

Elicit.js paints each container beneath its contents, whatever the order of their marks in `marks`. A `link` mark paints at its own place in `marks`, so declare the `link` mark after the container marks to draw its lines above the containers.

A fitted container writes its size to the columns behind the mark's size channels: `width` and `height`, `size`, `rx` and `ry`, or `x1`, `x2`, `y1` and `y2`. A resize edit leaves those fitted columns unchanged while the container holds nodes, and resizes an empty container. When a container loses its last child, the container takes each fitted column's schema `default` and keeps its top-left corner. Declare a `default` for every fitted column. Without a `default`, the container shrinks to its padding and Elicit.js logs a warning.

```js
w: {
  type: "quantitative",
  domain: [0, 600],
  default: 130,
},
```

Elicit.js stores the fitted size in the row, so other channels can read the size. The examples on this page place each group’s name from the group’s `h` column.

### Example: Groups inside groups

Elicit.js fits each container after the containers inside it, at every depth.

Try: **Drag** a person between teams. **Drag** the Web team out of Engineering and into Design. Every group that the Web team leaves or joins re-fits round its contents.

```javascript
const chart = Elicit({
  width: 560,
  height: 380,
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
          domain: ["group", "person"],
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
          default: 100,
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
          default: 60,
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
        id: "org",
        label: "Company",
        kind: "group",
        x: 40,
        y: 55,
        w: 100,
        h: 60,
      },
      {
        id: "eng",
        label: "Engineering",
        kind: "group",
        x: 25,
        y: 55,
        w: 100,
        h: 60,
      },
      {
        id: "des",
        label: "Design",
        kind: "group",
        x: 60,
        y: 55,
        w: 100,
        h: 60,
      },
      {
        id: "web",
        label: "Web",
        kind: "group",
        x: 25,
        y: 40,
        w: 100,
        h: 60,
      },
      {
        id: "p1",
        label: "Ana",
        kind: "person",
        x: 18,
        y: 72,
        w: 56,
        h: 26,
      },
      {
        id: "p2",
        label: "Ben",
        kind: "person",
        x: 32,
        y: 72,
        w: 56,
        h: 26,
      },
      {
        id: "p3",
        label: "Cy",
        kind: "person",
        x: 18,
        y: 38,
        w: 56,
        h: 26,
      },
      {
        id: "p4",
        label: "Dee",
        kind: "person",
        x: 32,
        y: 38,
        w: 56,
        h: 26,
      },
      {
        id: "p5",
        label: "Eli",
        kind: "person",
        x: 60,
        y: 60,
        w: 56,
        h: 26,
      },
      {
        id: "p6",
        label: "New hire",
        kind: "person",
        x: 88,
        y: 20,
        w: 70,
        h: 26,
      },
    ],
    nesting: [
      { child: "eng", parent: "org" },
      { child: "des", parent: "org" },
      { child: "web", parent: "eng" },
      { child: "p1", parent: "eng" },
      { child: "p2", parent: "eng" },
      { child: "p3", parent: "web" },
      { child: "p4", parent: "web" },
      { child: "p5", parent: "des" },
    ],
  },
  layout: [layout.dodge()],
  marks: [
    rect({
      cornerRadius: 6,
      stroke: "#46596B",
      // `contains` on the mark lets groups hold other
      // nodes, and fits each group round its contents.
      contains: {
        where: (d) => d.kind === "group",
        padding: 18,
        fit: true,
      },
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
            d.kind === "group" ? "#2B5D87" : "#ffffff",
        },
        fillOpacity: {
          fn: (d) => (d.kind === "group" ? 0.12 : 1),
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
        // The name sits inside the top padding, so the
        // names of nested groups stay apart.
        dy: {
          fn: (d) =>
            d.kind === "group" ? -d.h / 2 + 10 : 0,
        },
        dx: {
          fn: (d) =>
            d.kind === "group" ? -d.w / 2 + 10 : 0,
        },
        textAnchor: {
          fn: (d) =>
            d.kind === "group" ? "start" : "middle",
        },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Any node can hold others

contains: { padding: 14, fit: true } lets every node hold other nodes. Drop one node on another to make a group.

Try: **Drag** Apple onto Fruit. **Click** empty space to add a node, and **Alt-click** a node to remove it. Removing a group removes the group’s contents.

```javascript
const chart = Elicit({
  width: 480,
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
        w: {
          type: "quantitative",
          domain: [0, 600],
          default: 80,
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
          default: 28,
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
        id: "a",
        label: "Fruit",
        x: 25,
        y: 70,
        w: 80,
        h: 28,
      },
      {
        id: "b",
        label: "Apple",
        x: 60,
        y: 75,
        w: 80,
        h: 28,
      },
      {
        id: "c",
        label: "Pear",
        x: 75,
        y: 45,
        w: 80,
        h: 28,
      },
      {
        id: "d",
        label: "Tool",
        x: 25,
        y: 25,
        w: 80,
        h: 28,
      },
      {
        id: "e",
        label: "Hammer",
        x: 60,
        y: 18,
        w: 80,
        h: 28,
      },
    ],
    nesting: [],
  },
  layout: [layout.dodge()],
  marks: [
    rect({
      cornerRadius: 6,
      fill: "#E3F1DF",
      stroke: "#5C9A4B",
      // `contains` with no `where` lets every node hold
      // others. Drop one node on another to make a
      // group.
      contains: {
        padding: 14,
        fit: true,
      },
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        edit.hierarchy.nest(),
        create({
          defaults: {
            label: "New",
            w: 80,
            h: 28,
          },
        }),
        remove({ when: when.alt }),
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
      channels: {
        fill: {
          fn: (d) => (d.h > 30 ? null : "#14283A"),
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        // A node taller than 30px has grown round its
        // contents, so the node's name goes above its
        // box.
        dy: {
          fn: (d) => (d.h > 30 ? -d.h / 2 - 8 : 0),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Padding and spacing

Every container keeps `padding` between the container’s edge and its contents. `padding` defaults to 10px. Pass one number, or an object with a number for each side. A side you leave out takes the default.

```js
layout: [
  layout.hierarchy.contain({
    padding: {
      top: 30,
      right: 12,
      bottom: 12,
      left: 12,
    },
    fit: true,
  }),
  layout.dodge({ gap: 10 }),
],
```

A fitted container sizes itself to leave the padding round its contents. A container that keeps its own size moves its contents inside the padding.

Add `layout.dodge({ gap, where, in })` to push overlapping siblings apart. `gap` defaults to 8px. `where` picks the rows that take part. `in` sets where the dodge applies: `"all"`, `"roots"`, `"containers"` or a container predicate. `in` defaults to `"all"`. Round nodes keep the gap between their edges. A `composite` dodges as one node, with every part, the label included.

A node dodges only its siblings: the contents of one container dodge each other, and top-level nodes dodge each other. When two nodes overlap, the node you dropped keeps its place, and the other node moves the shortest distance that clears the dropped node and keeps the other node inside its container. When the dropped node overlaps a sibling container, the container keeps its place and the dropped node moves. When neither of two overlapping nodes was moved, each node moves half the distance. If nodes still overlap after the pushes, Elicit.js places each node at the nearest free spot, and failing that, packs the contents in reading order from the top-left. When neither fits, the nodes stay overlapping and Elicit.js logs a warning. A container that grows pushes its neighbours the same way, and each pushed neighbour takes its contents along. A pushed node stays inside its container’s padding, or inside the plot at the top level.

Elicit.js pushes nodes apart on release, and when rows arrive through `setData`. During a drag, Elicit.js draws the nodes where the release will put them. Elicit.js spaces the seed rows once, when the chart is created.

### Example: Groups padded for a name, with notes pushed apart

padding sets each side separately and leaves room at the top for the group's name. layout.dodge({ gap: 10 }) pushes overlapping siblings apart on release.

Try: **Drop** the loose note on top of Interviews. Interviews and Survey move aside to make room. **Drag** Research onto Build and release.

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
        x: 62,
        y: 60,
        w: 130,
        h: 80,
      },
      {
        id: "n1",
        label: "Interviews",
        kind: "note",
        x: 25,
        y: 66,
        w: 88,
        h: 28,
      },
      {
        id: "n2",
        label: "Survey",
        kind: "note",
        x: 25,
        y: 52,
        w: 88,
        h: 28,
      },
      {
        id: "n3",
        label: "Prototype",
        kind: "note",
        x: 62,
        y: 60,
        w: 88,
        h: 28,
      },
      {
        id: "n4",
        label: "Drop me on a note",
        kind: "note",
        x: 44,
        y: 12,
        w: 120,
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
    // The top side leaves room for the name.
    layout.hierarchy.contain({
      padding: {
        top: 30,
        right: 12,
        bottom: 12,
        left: 12,
      },
      fit: true,
    }),
    // Overlapping siblings are pushed 10px apart when a
    // drag ends.
    layout.dodge({ gap: 10 }),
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
      fill: "#14283A",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        // A group's name sits in its top padding.
        dy: {
          fn: (d) =>
            d.kind === "group" ? -d.h / 2 + 15 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Fixed containers

Without `fit`, `layout.hierarchy.contain` leaves each container at the size in its row. Use fixed containers for regions that belong to the question, such as buckets, lanes and zones. Lock the containers with `lock`, so only the cards move. Cards stay inside the bucket’s padding, and a locked row keeps its place when nodes dodge. Add `layout.dodge()` to keep cards from overlapping, or `layout.column()` or `layout.grid()` to put the cards in slots.

The nesting table holds the answer: a row for each card in a bucket, naming the card and the bucket.

### Example: Sorting cards into buckets

Without fit, each bucket keeps its size and keeps its cards inside its padding. The nesting table records which bucket holds each card.

Try: **Drag** each card into a bucket. A card released outside every bucket has no nesting row.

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
  // The buckets belong to the question, so `lock` keeps
  // them from moving.
  lock: (d, i, table) =>
    table === "nodes" && d.kind === "bucket",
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
          domain: ["bucket", "card"],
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
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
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
        id: "must",
        label: "Must have",
        kind: "bucket",
        x: 18,
        y: 58,
        w: 150,
        h: 210,
      },
      {
        id: "should",
        label: "Should have",
        kind: "bucket",
        x: 50,
        y: 58,
        w: 150,
        h: 210,
      },
      {
        id: "wont",
        label: "Won't have",
        kind: "bucket",
        x: 82,
        y: 58,
        w: 150,
        h: 210,
      },
      {
        id: "c1",
        label: "Offline mode",
        kind: "card",
        x: 18,
        y: 6,
        w: 96,
        h: 26,
      },
      {
        id: "c2",
        label: "Dark theme",
        kind: "card",
        x: 39,
        y: 6,
        w: 96,
        h: 26,
      },
      {
        id: "c3",
        label: "Export PDF",
        kind: "card",
        x: 60,
        y: 6,
        w: 96,
        h: 26,
      },
      {
        id: "c4",
        label: "Comments",
        kind: "card",
        x: 81,
        y: 6,
        w: 96,
        h: 26,
      },
      {
        id: "c5",
        label: "Search",
        kind: "card",
        x: 18,
        y: 70,
        w: 96,
        h: 26,
      },
    ],
    nesting: [{ child: "c5", parent: "must" }],
  },
  constraints: [
    constraints.contain({
      parent: (d) => d.kind === "bucket",
      child: (d) => d.kind === "card",
    }),
  ],
  layout: [
    // Without `fit`, each bucket keeps its own size.
    // The top padding keeps the cards below the
    // bucket's name.
    layout.hierarchy.contain({ padding: { top: 26 } }),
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
            d.kind === "bucket" ? "#EDF7F8" : "#B7DEE1",
        },
      },
    }),
    text({
      fontSize: 11,
      fill: "#14283A",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: {
          fn: (d) =>
            d.kind === "bucket" ? -d.h / 2 + 12 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Other shapes

`point`, `ellipse`, `shape` and `composite` marks hold other nodes in the same way as `rect`. A fitted round mark takes the size of the circle that encloses its contents. A `point` writes its fitted radius to `size`, and an `ellipse` writes to `rx` and `ry`.

### Example: Sets drawn as circles that enclose their items

contains: { where, padding: 8, fit: true } lets each set hold items, and sizes the set's radius to enclose its items.

Try: **Drag** Penguin into Birds. **Drag** an item towards a set’s edge, and the set grows on release.

```javascript
const chart = Elicit({
  width: 480,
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
        r: {
          type: "quantitative",
          domain: [0, 300],
          default: 40,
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
        id: "s1",
        label: "Mammals",
        kind: "set",
        x: 30,
        y: 55,
        r: 40,
      },
      {
        id: "s2",
        label: "Birds",
        kind: "set",
        x: 72,
        y: 55,
        r: 40,
      },
      {
        id: "i1",
        label: "Otter",
        kind: "item",
        x: 24,
        y: 62,
        r: 16,
      },
      {
        id: "i2",
        label: "Bat",
        kind: "item",
        x: 36,
        y: 48,
        r: 16,
      },
      {
        id: "i3",
        label: "Owl",
        kind: "item",
        x: 72,
        y: 55,
        r: 16,
      },
      {
        id: "i4",
        label: "Penguin",
        kind: "item",
        x: 50,
        y: 12,
        r: 16,
      },
    ],
    nesting: [
      { child: "i1", parent: "s1" },
      { child: "i2", parent: "s1" },
      { child: "i3", parent: "s2" },
    ],
  },
  layout: [layout.dodge()],
  marks: [
    point({
      stroke: "#46596B",
      // A set's radius encloses its items.
      contains: {
        where: (d) => d.kind === "set",
        padding: 8,
        fit: true,
      },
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
        size: {
          field: "r",
          scale: null,
        },
        fill: {
          fn: (d) =>
            d.kind === "set" ? "#EDF7F8" : "#C3B9DF",
        },
      },
    }),
    text({
      fontSize: 10,
      channels: {
        fill: {
          fn: (d) =>
            d.kind === "set" ? null : "#14283A",
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: {
          fn: (d) => (d.kind === "set" ? -d.r - 8 : 0),
        },
      },
    }),
  ],
});
mount(chart.dom());
```
