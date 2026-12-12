# Containers

> Source: https://elicitjs.github.io/marks/hierarchy/containers/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`constraints.contain` decides which nodes may hold others. `layout.hierarchy.contain` keeps a container’s contents inside it, and can size it to fit them. A mark’s `contains` option is a shorthand for both, and `layout.dodge` keeps the contents apart.

## API reference

### `constraints.contain(options)`

Pure-data membership rule over the `nesting` table. It guards every edit and `ds.set`. Rows in the seed or `setData` that break it are kept, and one warning names them. An edit is refused only for a break it adds.

JSON keyword: `constraints.contain`

```ts
constraints.contain({ parent?, child?, maxDepth?, maxChildren?, table? }) → Constraint
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `string` | `'tree'` | The nesting table: its name, or `"tree"` for the only one. |
| `parent` | `(d, i, rows) => boolean` | `any node` | Which rows of the nodes table may hold other nodes. |
| `child` | `(d, i, rows) => boolean` | `any node` | Which rows of the nodes table may sit inside a container. |
| `maxDepth` | `number` | `∞` | Maximum nesting depth (top-level nodes are depth 0). |
| `maxChildren` | `number` | `∞` | Maximum direct children per container. |

### `mark.contains`

Shorthand option on any shape mark over the nodes of a nesting table. It draws the tree as containers, scopes container eligibility to rows boxed by that mark and configures their `padding` and `fit`. Equivalent to `constraints.contain` plus `layout.hierarchy.contain` for that mark.

JSON keyword: `contains`

```ts
contains: true | ((d, i, rows) => boolean) | { where?, padding?, fit? }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `where` | `(d, i, rows) => boolean` | `every row the mark boxes` | Predicate picking which of the mark’s rows can hold other nodes. |
| `padding` | `number \| { top, right, bottom, left }` | `10` | Room in px between a container’s edge and its contents. |
| `fit` | `boolean \| 'x' \| 'y'` | `false` | Size the container to enclose its contents on both axes (`true`), width only (`"x"`), height only (`"y"`), or keep its given size (`false`). |

## Containers

Containment splits cleanly into two pieces: **eligibility** (a pure-data invariant) and **geometry** (a pixel-space layout rule).

- `constraints.contain({ parent, child, maxDepth, maxChildren })` decides which rows may hold others, which may sit inside a container, and how deep or full a container may get. It guards every edit and `ds.set`. Rows in the seed or `setData` that break it are kept, and one warning names them; an edit is refused only for a break it adds.
- `layout.hierarchy.contain({ where, padding, fit })` draws the tree as containers: a node's contents stay inside it and move with it. It sets the room between a container's edge and its contents, and whether the container sizes itself to fit them (`fit: true`, `"x"`, `"y"`, or `false`). `where` picks the containers that take this padding and fit; the others keep the default padding. Which rows may take a drop is still `constraints.contain` or a mark's `contains`.

```js
constraints: [
  constraints.contain({ parent: (d) => d.kind === "group" }),
],
layout: [
  layout.hierarchy.contain({ padding: 12, fit: true }),
],
```

When a chart draws different kinds of node with separate marks, or when one mark owns its own containers, the mark option `contains` is a shorthand for both:

```js
rect({
  contains: { where: (d) => d.kind === "group", padding: 12, fit: true },
  channels: {
    x: { field: "x" },
    y: { field: "y" },
    width: { field: "w", scale: null },
    height: { field: "h", scale: null },
  },
})
```

`contains: true` lets every row drawn by that mark hold others, and `contains: (d) => …` picks rows with default padding. `scale: null` reads `w` and `h` as pixels.

A container paints beneath its contents, in whatever order their marks come. A `link` mark keeps its place in `marks`, so declare it after the container marks, or the containers cover its lines.

A fitted container writes its size back to the mark's size fields (`width`/`height`, `size`, `rx`/`ry`, or `x1`/`x2`/`y1`/`y2`), so a resize edit leaves those fitted columns alone while an empty container stays editable. When a container loses its last child, it returns to each fitted column's schema `default` and keeps its top-left corner. Declare a `default` for every fitted column; without one, the container shrinks to its padding and logs a warning.

```js
w: { type: "quantitative", domain: [0, 600], default: 130 },
```

The fitted size is in the data, so other channels can read it. The examples here place a group's name from its `h` column.

### Example: Groups inside groups

A container is fitted after its contents, at any depth.

Try: **Drag** a person between teams. **Drag** the Web team out of Engineering and into Design. Every group it leaves or joins re-fits.

```javascript
const chart = Elicit({
  width: 560, height: 380,
  margins: { top: 20, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["group", "person"] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 100 },
        h: { type: "quantitative", domain: [0, 400], default: 60 },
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
      { id: "org", label: "Company", kind: "group", x: 40, y: 55, w: 100, h: 60 },
      { id: "eng", label: "Engineering", kind: "group", x: 25, y: 55, w: 100, h: 60 },
      { id: "des", label: "Design", kind: "group", x: 60, y: 55, w: 100, h: 60 },
      { id: "web", label: "Web", kind: "group", x: 25, y: 40, w: 100, h: 60 },
      { id: "p1", label: "Ana", kind: "person", x: 18, y: 72, w: 56, h: 26 },
      { id: "p2", label: "Ben", kind: "person", x: 32, y: 72, w: 56, h: 26 },
      { id: "p3", label: "Cy", kind: "person", x: 18, y: 38, w: 56, h: 26 },
      { id: "p4", label: "Dee", kind: "person", x: 32, y: 38, w: 56, h: 26 },
      { id: "p5", label: "Eli", kind: "person", x: 60, y: 60, w: 56, h: 26 },
      { id: "p6", label: "New hire", kind: "person", x: 88, y: 20, w: 70, h: 26 },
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
      // Shorthand on the mark: groups hold others and fit round their contents.
      contains: { where: (d) => d.kind === "group", padding: 18, fit: true },
      edits: [
        move({ channels: ["x", "y"], mode: "relative" }),
        edit.hierarchy.nest(),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
        fill: { fn: (d) => (d.kind === "group" ? "#2B5D87" : "#ffffff") },
        fillOpacity: { fn: (d) => (d.kind === "group" ? 0.12 : 1) },
      },
    }),
    text({
      fontSize: 11,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        // Inside the top padding, so nested groups' names do not collide.
        dy: { fn: (d) => (d.kind === "group" ? -d.h / 2 + 10 : 0) },
        dx: { fn: (d) => (d.kind === "group" ? -d.w / 2 + 10 : 0) },
        textAnchor: { fn: (d) => (d.kind === "group" ? "start" : "middle") },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Any node can hold others

contains: { padding: 14, fit: true } — drop one node on another to make a group.

Try: **Drag** Apple onto Fruit. **Click** empty space to add a node and **Alt-click** one to delete it. Deleting a group deletes its contents.

```javascript
const chart = Elicit({
  width: 480, height: 320,
  margins: { top: 20, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 80 },
        h: { type: "quantitative", domain: [0, 400], default: 28 },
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
      { id: "a", label: "Fruit", x: 25, y: 70, w: 80, h: 28 },
      { id: "b", label: "Apple", x: 60, y: 75, w: 80, h: 28 },
      { id: "c", label: "Pear", x: 75, y: 45, w: 80, h: 28 },
      { id: "d", label: "Tool", x: 25, y: 25, w: 80, h: 28 },
      { id: "e", label: "Hammer", x: 60, y: 18, w: 80, h: 28 },
    ],
    nesting: [],
  },
  layout: [layout.dodge()],
  marks: [
    rect({
      cornerRadius: 6,
      fill: "#E3F1DF",
      stroke: "#5C9A4B",
      // Every node may hold others: drop one on another to make a group.
      contains: { padding: 14, fit: true },
      edits: [
        move({ channels: ["x", "y"], mode: "relative" }),
        edit.hierarchy.nest(),
        create({ defaults: { label: "New", w: 80, h: 28 } }),
        remove({ when: when.alt }),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
      },
    }),
    text({
      fontSize: 11,
      fill: "#5C8A4E",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        // A node that has grown past a single line is a group: name it above.
        dy: { fn: (d) => (d.h > 30 ? -d.h / 2 - 8 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

## Padding and spacing

Every container keeps `padding` between its edge and its contents. The default is 10px. Give one number, or a side each; a side you leave out takes the default.

```js
layout: [
  layout.hierarchy.contain({ padding: { top: 30, right: 12, bottom: 12, left: 12 }, fit: true }),
  layout.dodge({ gap: 10 }),
]
```

A fitted container is sized to leave that room. A container with a size of its own moves its contents inside it.

Add `layout.dodge({ gap, where, in })` to push overlapping siblings apart. `gap` defaults to 8px, `where` picks the rows that take part, and `in` scopes it to `"all"` (default), `"roots"`, `"containers"`, or a container predicate. Round nodes keep the gap edge to edge. A `composite` dodges as a whole, with every part, its label included.

Nodes dodge their siblings: the contents of one container dodge each other, and top-level nodes dodge each other. When two overlap, the node you just dropped stays put and the other moves the shortest distance that clears it. When that leaves no room, the contents pack in reading order from the top-left. A container that grows pushes its neighbours the same way, and they take their contents along. A pushed node stays inside its container's padding, or inside the plot at the top level.

Nodes are pushed apart on release, and when data arrives through `setData`. While you drag, they are drawn where the release will put them. Seeded data is spaced once, at the start.

### Example: Room for a name, and no overlaps

padding by side; layout.dodge({ gap: 10 }) pushes overlapping siblings apart on release.

Try: **Drop** the loose note on top of Interviews: Interviews and Survey make room. **Drag** Research onto Build and let go.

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
      { id: "g2", label: "Build", kind: "group", x: 62, y: 60, w: 130, h: 80 },
      { id: "n1", label: "Interviews", kind: "note", x: 25, y: 66, w: 88, h: 28 },
      { id: "n2", label: "Survey", kind: "note", x: 25, y: 52, w: 88, h: 28 },
      { id: "n3", label: "Prototype", kind: "note", x: 62, y: 60, w: 88, h: 28 },
      { id: "n4", label: "Drop me on a note", kind: "note", x: 44, y: 12, w: 120, h: 28 },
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
    // The top side leaves room for the name.
    layout.hierarchy.contain({
      padding: { top: 30, right: 12, bottom: 12, left: 12 },
      fit: true,
    }),
    // Overlapping siblings are pushed 10px apart when a drag ends.
    layout.dodge({ gap: 10 }),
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
        // A group's name sits in its top padding.
        dy: { fn: (d) => (d.kind === "group" ? -d.h / 2 + 15 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

## Fixed containers

Leave `fit` off `layout.hierarchy.contain` and a container keeps the size it was given. Use this for regions that are part of the question: buckets, lanes, zones. Lock them with `lock` so only the cards move. Cards stay inside the bucket's padding, and a locked row stays where it is when nodes dodge. Add `layout.dodge()` to keep cards from overlapping, or `layout.column()` / `layout.grid()` to put them in slots.

The answer is the nesting table: one row per card, naming its bucket.

### Example: Sorting cards into buckets

No fit: each bucket keeps its size and its cards inside it; nesting records the sort.

Try: **Drag** each card into a bucket. A card released outside every bucket has no nesting row.

```javascript
const chart = Elicit({
  width: 560, height: 340,
  margins: { top: 20, right: 16, bottom: 16, left: 16 },
  axes: false,
  // The buckets are the question, so they stay where they are.
  lock: (d, i, table) => table === "nodes" && d.kind === "bucket",
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["bucket", "card"] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600] },
        h: { type: "quantitative", domain: [0, 400] },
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
      { id: "must", label: "Must have", kind: "bucket", x: 18, y: 58, w: 150, h: 210 },
      { id: "should", label: "Should have", kind: "bucket", x: 50, y: 58, w: 150, h: 210 },
      { id: "wont", label: "Won't have", kind: "bucket", x: 82, y: 58, w: 150, h: 210 },
      { id: "c1", label: "Offline mode", kind: "card", x: 18, y: 6, w: 96, h: 26 },
      { id: "c2", label: "Dark theme", kind: "card", x: 39, y: 6, w: 96, h: 26 },
      { id: "c3", label: "Export PDF", kind: "card", x: 60, y: 6, w: 96, h: 26 },
      { id: "c4", label: "Comments", kind: "card", x: 81, y: 6, w: 96, h: 26 },
      { id: "c5", label: "Search", kind: "card", x: 18, y: 70, w: 96, h: 26 },
    ],
    nesting: [{ child: "c5", parent: "must" }],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "bucket", child: (d) => d.kind === "card" }),
  ],
  layout: [
    // No `fit`: a bucket keeps the size it was given, and cards stay below its name.
    layout.hierarchy.contain({ padding: { top: 26 } }),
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
        fill: { fn: (d) => (d.kind === "bucket" ? "#EDF7F8" : "#B7DEE1") },
      },
    }),
    text({
      fontSize: 11,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: { fn: (d) => (d.kind === "bucket" ? -d.h / 2 + 12 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

## Other shapes

`point`, `ellipse`, `shape` and a `composite` hold other nodes the same way. A round mark fits the circle that encloses its contents. A `point` writes its fitted radius to `size`, and an `ellipse` writes to `rx` and `ry`.

### Example: Circles

contains: { where, padding: 8, fit: true } — a set's radius encloses its items.

Try: **Drag** Penguin into Birds. **Drag** an item towards a set’s edge and the set grows on release.

```javascript
const chart = Elicit({
  width: 480, height: 340,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["set", "item"] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        r: { type: "quantitative", domain: [0, 300], default: 40 },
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
      { id: "s1", label: "Mammals", kind: "set", x: 30, y: 55, r: 40 },
      { id: "s2", label: "Birds", kind: "set", x: 72, y: 55, r: 40 },
      { id: "i1", label: "Otter", kind: "item", x: 24, y: 62, r: 16 },
      { id: "i2", label: "Bat", kind: "item", x: 36, y: 48, r: 16 },
      { id: "i3", label: "Owl", kind: "item", x: 72, y: 55, r: 16 },
      { id: "i4", label: "Penguin", kind: "item", x: 50, y: 12, r: 16 },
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
      contains: { where: (d) => d.kind === "set", padding: 8, fit: true },
      edits: [
        move({ channels: ["x", "y"], mode: "relative" }),
        edit.hierarchy.nest(),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        size: { field: "r", scale: null },
        fill: { fn: (d) => (d.kind === "set" ? "#EDF7F8" : "#C3B9DF") },
      },
    }),
    text({
      fontSize: 10,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: { fn: (d) => (d.kind === "set" ? -d.r - 8 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```
