# Arranging contents

> Source: https://elicitjs.github.io/marks/hierarchy/arrange/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

An arrangement rule in `layout` places a container’s contents. `layout.row`, `layout.column` and `layout.grid` put them in slots, and `layout.pack` draws them together. In a row, column or grid, the order is the answer.

## Arranging contents

Add an arrangement rule to `layout` to place contents in slots or packed clusters. See [Layout](https://elicitjs.github.io/layout.md) for the full vocabulary, including flat tables and networks.

| Rule | Contents | | --- | --- | | `layout.dodge({ gap, where, in })` | Where you drop them, pushed apart when they overlap. | | `layout.row({ gap, stretch, in })` | Left to right from the top-left. A row with a fixed width wraps at it. | | `layout.column({ gap, stretch, in })` | Top to bottom from the top-left. A column with a fixed height wraps at it. | | `layout.grid({ columns, gap, in })` | Equal cells, the size of the largest node, `columns` to a row. | | `layout.pack({ gap, keep, in })` | Drawn together where you drop them, touching. |

In a hierarchy, `row`, `column`, `grid` and `pack` default to `in: "containers"`. Pass `in: "roots"` to arrange top-level nodes, `in: "all"` for both, or `in: (d) => …` to arrange different container kinds differently — for example `layout.row({ in: "roots" })` beside `layout.column({ in: (d) => d.kind === "lane" })`.

In a row, column or grid, the order of the contents is the answer. Drag a node within its container to reorder it. Drop one into a container and it takes the nearest slot. While you drag, the other nodes open a space where it will land. On release, every node snaps to its slot.

A pack has no order. A node you drop there moves in to touch the others, and the others stay where they are. Nothing in a pack moves until you let go, so the node you aim at holds still. Round nodes pack as circles. Boxes pack as boxes, so they meet edge to edge.

`keep` sets how a dropped node moves in:

| `keep` | The node moves | | --- | --- | | `"distance"` | To the free spot nearest where you let go. The default. | | `"angle"` | Straight towards the node in the middle of the pack, or away from it, until it touches. Its direction from the middle stays the same. |

Use `"angle"` when where a node sits around the middle is the answer.

`gap` is the space between slots, 8px by default. `columns` sets a grid's cells to a row. Without it, a grid fills a fixed width, or makes a square.

```js
layout: [
  layout.hierarchy.contain({ padding: { top: 30, right: 10, bottom: 10, left: 10 }, fit: true }),
  layout.column({ gap: 6 }),
]
```

The order is read from the `x` and `y` columns, which hold each node's slot. A fitted container keeps its top-left corner and grows right and down, or shrinks up and left. A node that joins or leaves it, or moves inside it, changes only its size, never where it sits. A pack is fitted round its contents.

### Example: A board that grows

layout.column({ gap: 6 }) — each lane stacks its cards and fits round them.

Try: **Drag** Pilot study above Write survey. **Drag** Ethics form into Done, between the cards there. Doing returns to its default size.

```javascript
const chart = Elicit({
  width: 560, height: 360,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["lane", "card"] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        // An empty lane returns to this size.
        w: { type: "quantitative", domain: [0, 600], default: 140 },
        h: { type: "quantitative", domain: [0, 600], default: 70 },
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
      { id: "todo", label: "To do", kind: "lane", x: 18, y: 80, w: 140, h: 70 },
      { id: "doing", label: "Doing", kind: "lane", x: 50, y: 80, w: 140, h: 70 },
      { id: "done", label: "Done", kind: "lane", x: 82, y: 80, w: 140, h: 70 },
      { id: "a", label: "Write survey", kind: "card", x: 18, y: 80, w: 120, h: 28 },
      { id: "b", label: "Recruit", kind: "card", x: 18, y: 70, w: 120, h: 28 },
      { id: "c", label: "Pilot study", kind: "card", x: 18, y: 60, w: 120, h: 28 },
      { id: "d", label: "Ethics form", kind: "card", x: 50, y: 80, w: 120, h: 28 },
      { id: "e", label: "Literature", kind: "card", x: 82, y: 80, w: 120, h: 28 },
    ],
    nesting: [
      { child: "a", parent: "todo" },
      { child: "b", parent: "todo" },
      { child: "c", parent: "todo" },
      { child: "d", parent: "doing" },
      { child: "e", parent: "done" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "lane", child: (d) => d.kind === "card" }),
  ],
  layout: [
    // A lane grows down as cards join it, leaving room at the top for its name.
    layout.hierarchy.contain({
      padding: { top: 30, right: 10, bottom: 10, left: 10 },
      fit: true,
    }),
    // Cards stack top to bottom, in order, inside each lane.
    layout.column({ gap: 6 }),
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
        fill: { fn: (d) => (d.kind === "lane" ? "#EDF7F8" : "#FFFFFF") },
      },
    }),
    text({
      fontSize: 11,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: { fn: (d) => (d.kind === "lane" ? -d.h / 2 + 15 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Rows inside rows

layout.row({ gap: 6 }) — rows hold tiles and other rows, at any depth.

Try: **Drag** A2 into any row. **Drag** a whole row into another one.

```javascript
const chart = Elicit({
  width: 560, height: 300,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        kind: { type: "categorical", domain: ["row", "tile"] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        // An empty row returns to this size.
        w: { type: "quantitative", domain: [0, 600], default: 60 },
        h: { type: "quantitative", domain: [0, 400], default: 50 },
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
      { id: "outer", kind: "row", x: 10, y: 75, w: 60, h: 50 },
      { id: "A1", kind: "tile", x: 12, y: 75, w: 40, h: 34 },
      { id: "B1", kind: "tile", x: 20, y: 75, w: 40, h: 34 },
      { id: "inner", kind: "row", x: 30, y: 75, w: 60, h: 50 },
      { id: "A1-1", kind: "tile", x: 32, y: 75, w: 40, h: 34 },
      { id: "deep", kind: "row", x: 40, y: 75, w: 60, h: 50 },
      { id: "B1-1", kind: "tile", x: 42, y: 75, w: 40, h: 34 },
      { id: "B2", kind: "tile", x: 50, y: 75, w: 40, h: 34 },
      { id: "C2", kind: "tile", x: 58, y: 75, w: 40, h: 34 },
      { id: "spare", kind: "row", x: 20, y: 25, w: 60, h: 50 },
      { id: "A2", kind: "tile", x: 50, y: 25, w: 40, h: 34 },
    ],
    nesting: [
      { child: "A1", parent: "outer" },
      { child: "B1", parent: "outer" },
      { child: "inner", parent: "outer" },
      { child: "A1-1", parent: "inner" },
      { child: "deep", parent: "inner" },
      { child: "B1-1", parent: "deep" },
      { child: "B2", parent: "deep" },
      { child: "C2", parent: "deep" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "row" }),
  ],
  layout: [
    // Rows hold tiles and other rows, left to right, and fit round them.
    layout.hierarchy.contain({ padding: 8, fit: true }),
    layout.row({ gap: 6 }),
    layout.dodge({ in: "roots" }),
  ],
  marks: [
    rect({
      cornerRadius: 5,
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
        fill: { fn: (d) => (d.kind === "row" ? "#EDF7F8" : "#FFFFFF") },
      },
    }),
    text({
      fontSize: 11,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { fn: (d) => (d.kind === "tile" ? d.id : "") },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: A grid

layout.grid({ columns: 3, gap: 8 }) — fixed boards that fill in reading order.

Try: **Drag** items onto Drop. **Drag** an item between two others to reorder.

```javascript
const chart = Elicit({
  width: 560, height: 320,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  // The two boards are the question, so they stay where they are.
  lock: (d, i, table) => table === "nodes" && d.kind === "board",
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["board", "item"] },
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
      { id: "keep", label: "Keep", kind: "board", x: 27, y: 50, w: 220, h: 250 },
      { id: "drop", label: "Drop", kind: "board", x: 73, y: 50, w: 220, h: 250 },
      ...["🍎", "🍌", "🍇", "🥕", "🥦", "🧀", "🍞", "🍫"].map((label, k) => ({
        id: "i" + k, label, kind: "item", x: 27, y: 50, w: 52, h: 52,
      })),
    ],
    nesting: ["i0", "i1", "i2", "i3", "i4", "i5", "i6", "i7"].map((child) => ({ child, parent: "keep" })),
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "board", child: (d) => d.kind === "item" }),
  ],
  layout: [
    // No `fit`: a board keeps its size. Items fill three cells to a row under its name.
    layout.hierarchy.contain({ padding: { top: 30, right: 14, bottom: 14, left: 14 } }),
    layout.grid({ columns: 3, gap: 8 }),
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
        fill: { fn: (d) => (d.kind === "board" ? "#EDF7F8" : "#FFFFFF") },
      },
    }),
    text({
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        fontSize: { fn: (d) => (d.kind === "board" ? 11 : 24) },
        dy: { fn: (d) => (d.kind === "board" ? -d.h / 2 + 15 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Packed circles

layout.pack({ gap: 3 }) — an item lands where you drop it, touching the others.

Try: **Drag** Rain into Unlikely. **Drag** every item out of a set and it returns to its default radius.

```javascript
const chart = Elicit({
  width: 560, height: 340,
  margins: { top: 24, right: 16, bottom: 16, left: 16 },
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
        // An empty set returns to this radius.
        r: { type: "quantitative", domain: [0, 300], default: 30 },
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
      { id: "likely", label: "Likely", kind: "set", x: 28, y: 50, r: 30 },
      { id: "unlikely", label: "Unlikely", kind: "set", x: 72, y: 50, r: 30 },
      { id: "a", label: "Rain", kind: "item", x: 28, y: 50, r: 22 },
      { id: "b", label: "Wind", kind: "item", x: 28, y: 50, r: 16 },
      { id: "c", label: "Heat", kind: "item", x: 28, y: 50, r: 18 },
      { id: "d", label: "Fog", kind: "item", x: 28, y: 50, r: 14 },
      { id: "e", label: "Snow", kind: "item", x: 72, y: 50, r: 20 },
      { id: "f", label: "Hail", kind: "item", x: 72, y: 50, r: 15 },
    ],
    nesting: [
      { child: "a", parent: "likely" },
      { child: "b", parent: "likely" },
      { child: "c", parent: "likely" },
      { child: "d", parent: "likely" },
      { child: "e", parent: "unlikely" },
      { child: "f", parent: "unlikely" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "set", child: (d) => d.kind === "item" }),
  ],
  layout: [
    // Items gather where they are dropped; the set encloses them.
    layout.hierarchy.contain({ padding: 6, fit: true }),
    layout.pack({ gap: 3 }),
  ],
  marks: [
    point({
      stroke: "#46596B",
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

### Example: Packed boxes

layout.pack({ keep: "angle", gap: 6 }) — a card keeps its direction from Price.

Try: **Drag** Fuel to the far right of the board. It slides in beside Price on that side.

```javascript
const chart = Elicit({
  width: 560, height: 340,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  // The board is the question, so it stays where it is.
  lock: (d, i, table) => table === "nodes" && d.kind === "board",
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["board", "goal", "item"] },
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
      { id: "board", label: "What drives the price?", kind: "board", x: 50, y: 50, w: 520, h: 300 },
      { id: "price", label: "Price", kind: "goal", x: 50, y: 48, w: 96, h: 40 },
      { id: "a", label: "Demand", kind: "item", x: 18, y: 78, w: 84, h: 32 },
      { id: "b", label: "Supply", kind: "item", x: 84, y: 76, w: 84, h: 32 },
      { id: "c", label: "Fuel", kind: "item", x: 14, y: 22, w: 64, h: 32 },
      { id: "d", label: "Taxes", kind: "item", x: 86, y: 18, w: 72, h: 32 },
      { id: "e", label: "Season", kind: "item", x: 52, y: 10, w: 84, h: 32 },
    ],
    nesting: ["price", "a", "b", "c", "d", "e"].map((child) => ({ child, parent: "board" })),
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "board" }),
  ],
  layout: [
    // Each card slides in to touch, keeping its direction from Price.
    layout.hierarchy.contain(),
    layout.pack({ keep: "angle", gap: 6 }),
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
        fill: { fn: (d) => (d.kind === "board" ? "#EDF7F8" : d.kind === "goal" ? "#C3B9DF" : "#FFFFFF") },
      },
    }),
    text({
      fontSize: 11,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: { fn: (d) => (d.kind === "board" ? -d.h / 2 + 15 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

## Lists inside nodes

A row inside a node is a node. A data-model table is a container row, and each of its fields is a row nested in it. `layout.column({ stretch: true })` stacks the fields and makes each one as wide as the table. In a column, `stretch` writes each item’s `width` column (or `x1` and `x2`); in a row, its `height` (or `y1` and `y2`). A stretched column never wraps. In a fitted container, the container fits its widest item first, and the others stretch to it.

`where` on a mark picks the rows it draws, so one node table holds tables and fields, each drawn by its own mark. Here a `rect` draws the tables and a `composite` draws each field as a key badge, a name and a type. A link between two fields is a relationship.

`layout.network.layered({ where })` places the tables. A link to a field counts as a link to the table that holds it, and each table moves with its fields. The gap between ranks grows to fit the link labels in it.

```js
layout: [
  layout.hierarchy.contain({ where: entity, padding: { top: 28, right: 0, bottom: 0, left: 0 }, fit: true }),
  layout.column({ gap: 0, stretch: true }),
  layout.network.layered({ table: "links", where: entity, direction: "down" }),
]
```

Each field has ports on its left and right sides, so a relationship leaves a field at its table's wall, level with the row. `curve: "orthogonal"` routes it round the other tables. Two tables stacked one above the other are joined on the same side, so the link loops round beside them. The `sourceArrow` and `targetArrow` channels read each end's crow's foot from a column of [marker names](https://elicitjs.github.io/marks/network/links.md#markers).

### Example: A data model

layout.column({ stretch: true }) — each field row spans its table, and the tables are placed by the links between their fields. Each end's crow's foot comes from the sourceEnd and targetEnd columns.

Try: **Drag** a table by its name: its fields come with it. **Drag** from a field’s port to another field to relate them.

```javascript
const entity = (d) => d.kind === "table";
const field = (d) => d.kind === "field";
const keyColor = (d) => (d.key === "PK" ? "#B45309" : d.key === "FK" ? "#2563EB" : "#94A3B8");
const drag = move({ channels: ["x", "y"], mode: "relative" });

const chart = Elicit({
  width: 600, height: 560,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        kind: { type: "categorical", domain: ["table", "field"] },
        name: { type: "categorical", open: true },
        type: { type: "categorical", open: true },
        key: { type: "categorical", domain: ["PK", "FK", ""] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        // A table with no fields is 28px tall: its name.
        w: { type: "quantitative", domain: [0, 600], default: 150 },
        h: { type: "quantitative", domain: [0, 600], default: 28 },
      },
      // Each field row sits inside its table.
      nesting: {
        nesting: true,
        fields: { child: { type: "child" }, parent: { type: "parent" } },
      },
      // A relationship joins two field rows. Each end says how many rows
      // it stands for, as a marker name.
      links: {
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          label: { type: "categorical", open: true },
          sourceEnd: { type: "categorical", domain: ["one", "onlyOne", "zeroOrOne"] },
          targetEnd: { type: "categorical", domain: ["many", "oneOrMany", "zeroOrMany"] },
        },
      },
    },
  },
  // No table has a position: the layered layout places them. Each field row
  // finds its place in its table.
  data: {
    nodes: [
      { id: "users", kind: "table", name: "users", w: 150, h: 40 },
      { id: "users.id", kind: "field", name: "id", type: "int", key: "PK", w: 150, h: 22 },
      { id: "users.email", kind: "field", name: "email", type: "text", key: "", w: 150, h: 22 },
      { id: "users.name", kind: "field", name: "name", type: "text", key: "", w: 150, h: 22 },
      { id: "orders", kind: "table", name: "orders", w: 150, h: 40 },
      { id: "orders.id", kind: "field", name: "id", type: "int", key: "PK", w: 150, h: 22 },
      { id: "orders.user_id", kind: "field", name: "user_id", type: "int", key: "FK", w: 150, h: 22 },
      { id: "orders.product_id", kind: "field", name: "product_id", type: "int", key: "FK", w: 164, h: 22 },
      { id: "orders.placed", kind: "field", name: "placed", type: "timestamp", key: "", w: 164, h: 22 },
      { id: "orders.total", kind: "field", name: "total", type: "numeric", key: "", w: 150, h: 22 },
      { id: "products", kind: "table", name: "products", w: 150, h: 40 },
      { id: "products.id", kind: "field", name: "id", type: "int", key: "PK", w: 150, h: 22 },
      { id: "products.seller_id", kind: "field", name: "seller_id", type: "int", key: "FK", w: 150, h: 22 },
      { id: "products.sku", kind: "field", name: "sku", type: "text", key: "", w: 150, h: 22 },
      { id: "products.price", kind: "field", name: "price", type: "numeric", key: "", w: 150, h: 22 },
    ],
    nesting: [
      "users.id", "users.email", "users.name",
      "orders.id", "orders.user_id", "orders.product_id", "orders.placed", "orders.total",
      "products.id", "products.seller_id", "products.sku", "products.price",
    ].map((child) => ({ child, parent: child.split(".")[0] })),
    links: [
      { source: "users.id", target: "orders.user_id", label: "places", sourceEnd: "onlyOne", targetEnd: "zeroOrMany" },
      { source: "products.id", target: "orders.product_id", label: "appears in", sourceEnd: "onlyOne", targetEnd: "zeroOrMany" },
      { source: "users.id", target: "products.seller_id", label: "sells", sourceEnd: "onlyOne", targetEnd: "zeroOrMany" },
    ],
  },
  // Only a table holds rows, and only a field goes in one.
  constraints: [constraints.contain({ parent: entity, child: field })],
  layout: [
    // A table fits its rows, with room at the top for its name.
    layout.hierarchy.contain({ where: entity, padding: { top: 28, right: 0, bottom: 0, left: 0 }, fit: true }),
    // Its rows stack with no gap, each as wide as the table.
    layout.column({ gap: 0, stretch: true }),
    // The tables are placed by the links between their fields.
    layout.network.layered({ table: "links", where: entity, direction: "down", gap: 32, rankGap: 40 }),
    // A table that grows pushes the one below it away.
    layout.dodge({ gap: 24, where: entity, in: "roots" }),
  ],
  marks: [
    // The table: a box you drag by its name. Its rows come with it.
    rect({
      id: "table",
      where: entity,
      cornerRadius: 6,
      fill: "#FFFFFF",
      stroke: "#46596B",
      edits: [
        drag,
        // gesture: "commit" is a gesture no pointer makes: only the UI fires these.
        create({ name: "addTable", gesture: "commit", defaults: { kind: "table", name: "table" } }),
        // Removing a table removes its fields, and their relationships.
        remove({ name: "removeTable", gesture: "commit" }),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
      },
    }),
    // Its name: drag the table by it, or double-click it to rename the table.
    text({
      where: entity,
      fontSize: 12,
      fontWeight: 600,
      fill: "#20414F",
      dy: (d) => -d.h / 2 + 15,
      edits: [drag, editText()],
      channels: { x: { field: "x" }, y: { field: "y" }, text: { field: "name" } },
    }),
    // A field row: a key badge, its name and its type. Links meet it on its
    // left or right side, which is its table's wall. Drag from a side to
    // another field to add a relationship.
    composite({
      id: "field",
      where: field,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        ports: {
          value: ["left", "right"],
          edit: edit.network.connect({
            table: "links",
            defaults: { label: "", sourceEnd: "onlyOne", targetEnd: "zeroOrMany" },
          }),
        },
      },
      parts: [
        rect({
          id: "field/row",
          fill: "#F7F9FB",
          stroke: "#E2E8F0",
          // Drag a field to reorder it, or into another table.
          edits: [
            drag,
            edit.hierarchy.nest(),
            // A field made inside a table joins it.
            create({ name: "addField", gesture: "commit", defaults: { kind: "field", name: "field", type: "text", key: "", h: 22 } }),
            remove({ name: "removeField", gesture: "commit" }),
          ],
          channels: { width: { field: "w", scale: null }, height: { field: "h", scale: null } },
        }),
        text({
          fontSize: 9, fontWeight: 700, fill: keyColor, textAnchor: "middle",
          dx: (d) => -d.w / 2 + 15,
          channels: { text: { field: "key" } },
        }),
        text({
          fontSize: 11, fill: "#1E293B", textAnchor: "start",
          dx: (d) => -d.w / 2 + 30,
          edits: [editText()],
          channels: { text: { field: "name" } },
        }),
        text({
          fontSize: 10, fill: "#64748B", textAnchor: "end",
          dx: (d) => d.w / 2 - 8,
          edits: [editText()],
          channels: { text: { field: "type" } },
        }),
      ],
    }),
    // A relationship: right angles between the two fields. Each end draws the
    // crow's foot its column names.
    link({
      id: "relationship",
      table: "links",
      curve: "orthogonal",
      arrow: "both",
      stroke: "#7C3AED",
      strokeWidth: 1.5,
      fontSize: 10,
      labelBackground: "#EDE9FE",
      labelRadius: 8,
      labelPadding: 4,
      fill: "#5B21B6",
      channels: {
        text: { field: "label" },
        sourceArrow: { field: "sourceEnd" },
        targetArrow: { field: "targetEnd" },
      },
      edits: [
        edit.network.rewire(),
        editText(),
        remove({ name: "unlink", gesture: "commit" }),
      ],
    }),
  ],
});
mount(chart.dom());

// A new field, made just inside the foot of the table: it joins the table as
// its last row.
const addField = (table) => chart.control("addField").emit({ type: "commit", x: table.center.x, y: table.box.y + table.box.height - 4 });

ui.attach(chart, [
  // Beside a table: + at its foot adds a field; the bin removes the table.
  ui.actions({ on: { mark: "table" }, placement: "bottom", items: [{ icon: "plus", label: "Add a field", onClick: addField }] }),
  ui.actions({ on: { mark: "table" }, items: [{ edit: "removeTable", icon: "trash", label: "Remove table", tone: "danger" }] }),
  // Beside a relationship: remove it.
  ui.actions({ on: { mark: "relationship" }, items: [{ edit: "unlink", icon: "trash", label: "Remove relationship" }] }),
  ui.contextMenu({
    items: [
      { edit: "addTable", label: "Add a table" },
      // A marker channel has no scale, so the entry lists its values.
      { channel: "sourceArrow", mark: "relationship", label: "One end", values: ["one", "onlyOne", "zeroOrOne"] },
      { channel: "targetArrow", mark: "relationship", label: "Many end", values: ["many", "oneOrMany", "zeroOrMany"] },
      { edit: "removeField", label: "Remove field" },
      { edit: "unlink", label: "Remove relationship" },
    ],
  }),
], { motion: true });
```
