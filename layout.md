# Layout

> Source: https://elicitjs.github.io/layout/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **layout** settles marks in pixel space after an edit commits, then writes the settled positions and sizes back into the dataset. Declare layouts in `layout: [...]` on the `Elicit` spec. The root layouts work on any table: `layout.dodge` keeps marks from overlapping, `layout.row`, `layout.column`, `layout.grid` and `layout.pack` arrange them into slots or clusters, `layout.tidy` lines a hand layout up, and `layout.custom` runs your own pass. A layout that needs a structure is scoped to it: `layout.network.layered`, `tree` and `force` place a network's nodes by its links (see [Network layouts](https://elicitjs.github.io/marks/network/layouts.md)), and `layout.hierarchy.contain` sizes containers in a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md).

## API reference

### `Built-in layouts`

Import `layout` from `elicitjs` and pass in the `Elicit` spec’s `layout: [...]`. Each rule settles mark boxes in pixel space and writes the resulting positions and sizes back to the dataset.

JSON keyword: `layout.hierarchy.contain`, `layout.dodge`, `layout.row`, `layout.column`, `layout.grid`, `layout.pack`, `layout.tidy`

```ts
layout.hierarchy.contain({ padding?, fit?, where?, table? }) → Layout
layout.dodge({ gap?, in?, where?, table? }) → Layout
layout.row({ gap?, stretch?, in?, where?, table? }) → Layout
layout.column({ gap?, stretch?, in?, where?, table? }) → Layout
layout.grid({ columns?, gap?, in?, where?, table? }) → Layout
layout.pack({ gap?, keep?, in?, where?, table? }) → Layout
layout.tidy({ snap?, gap?, in?, where?, table? }) → Layout
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `contain.table` | `string` | `the tree table` | The table declared `nesting: true` (or `tree: true`) whose rows say which node is inside which. |
| `contain.where` | `(d, i, rows) => boolean` | `all containers` | Picks the containers this padding and fit apply to; the others keep the default padding. Which rows may take a drop is `constraints.contain` or a mark’s `contains`. |
| `contain.padding` | `number \| { top, right, bottom, left }` | `10` | Room in px between a container’s edge and its contents. |
| `contain.fit` | `boolean \| 'x' \| 'y'` | `false` | Resize containers to enclose their contents on both axes (`true`), width only (`"x"`), height only (`"y"`), or keep their given size (`false`). |
| `dodge.gap` | `number` | `8` | Minimum space in px kept between overlapping siblings. |
| `where` | `(d, i, rows) => boolean` | `all rows` | Picks the rows the layout acts on: the rows that dodge, take a slot, line up, or (on `hierarchy.contain`) the containers its padding and fit apply to. The others stay where they are. |
| `in` | `'all' \| 'roots' \| 'containers' \| ((parent, i, rows) => boolean)` | `'all' (dodge, tidy) / 'containers' (row, column, grid, pack)` | Scopes a rule to a level of a hierarchy: top-level roots, every container, both, or containers matching a predicate. On a flat table, `"containers"` and a predicate match nothing and log a warning. |
| `gap` | `number` | `8` | Space in px between slots in `row`, `column`, `grid` or `pack`. A negative or non-number `gap` on any layout logs a warning and takes the default. |
| `row.stretch / column.stretch` | `boolean` | `false` | Sizes every row in the line to the widest one across it: the width in a `column`, the height in a `row`. In a container with `fit` the container first fits its widest row, then the others stretch to it. The line no longer wraps. It writes the `width` or `height` channel, or the far end of an `x1`/`x2` pair, and warns on a mark that has neither. |
| `grid.columns` | `number` | `as many as fit` | Cells per row in `layout.grid`. |
| `pack.keep` | `'distance' \| 'angle'` | `'distance'` | How a dropped mark moves in to touch the cluster: `"distance"` picks the nearest free spot; `"angle"` preserves its direction from the cluster’s centre. |
| `tidy.snap` | `number` | `16` | Centres this close, in px, share a row or a column. |
| `tidy.gap` | `number` | `8` | Space in px a mark needs clear of its neighbours to keep its cell. |
| `table` | `string` | `nodes (hierarchy) or primary table` | Table name or role the layout settles in a multi-table schema. Scoped layouts (`layout.network.*`, `layout.hierarchy.*`) always settle their structure’s nodes table. |

### `layout.custom(fn, options?)`

Author your own pixel-space layout pass. It runs after the built-in layouts, and the rows it moves are written back to the dataset.

JSON keyword: `layout.custom`

```ts
layout.custom(({ rows, tables, tree, nodeBox, extentOf, scales, width, height, locked, anchors, yields, preview, shift, shiftTree, write }) => rows | void, { table?, where? }) → Layout
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `fn` | `(ctx) => void` | `required` | Reads a row’s drawn box with `ctx.nodeBox(i)` and moves it with `ctx.shift(i, dx, dy)`, in plot pixels, or sets its fields with `ctx.write(i, patch)`. What it returns is not read. |
| `ctx.nodeBox(i) / ctx.extentOf(i)` | `→ { cx, cy, hw, hh } \| null` |   | The row’s drawn box, and the space its whole glyph takes, in plot pixels. |
| `ctx.shift(i, dx, dy) / ctx.shiftTree(i, dx, dy)` | `→ void` |   | Move a row by a pixel delta, alone or with every row nested inside it. A locked row stays where it is. |
| `ctx.write(i, patch)` | `→ void` |   | Merge fields into a row. |
| `ctx.rows / ctx.tables / ctx.tree` | `Datum[] / Record<name, Datum[]> / tree` |   | The rows as the earlier layouts left them, every table, and the hierarchy’s containment. |
| `ctx.locked / ctx.anchors / ctx.yields / ctx.preview` | `fn \| null / Set / Set \| null / boolean` |   | Which rows are locked, which hold their place, which the gesture moved, and whether a drag is still going. |
| `table` | `string` | `primary table` | Table name or role to settle. |
| `where` | `(d, i, rows) => boolean` | `all rows` | The rows `fn` may change. Changes to any other row are dropped. |

## Layout vs constraints

[Constraints](https://elicitjs.github.io/constraints.md) and layouts enforce two different kinds of rule:

- A **constraint** is a pure-data invariant (`maintainSum`, `clamp`, `ordering`, `constraints.contain`). It runs on committed data rows and applies across every chart sharing a dataset.
- A **layout** works in **pixel space**. It measures each mark's drawn box (its width, height, radius or label extent), resolves overlaps, slots or container fits, and inverts the settled pixels back into the data columns within the same undo step.

While you drag, overlapping or slotted neighbours preview live and ease with `motion`; the settled positions commit once on release.

The rows a layout settles then run through the dataset's constraints for that table, so a `clamp` still holds. If a constraint rejects them, the layout's rows are kept and a warning says so.

## dodge — keep marks apart

`layout.dodge({ gap, where, in })` pushes overlapping marks apart by `gap` pixels (default `8`). It works on any table of positioned marks — cards, scatter points, or network nodes — with no hierarchy required.

```js
layout: [
  layout.dodge({ gap: 10 }),
]
```

When you drop a mark on top of another, the dropped mark holds its place and the others move the shortest distance that clears it. Locked rows stay put.

### Example: Non-overlapping cards on a flat table

layout.dodge({ gap: 10 }) keeps draggable cards apart without a hierarchy.

Try: **Drag** any card onto another and release: the others make room.

```javascript
const chart = Elicit({
  width: 520, height: 300,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    id: { type: "categorical", key: true },
    label: { type: "categorical", open: true },
    x: { type: "quantitative", domain: [0, 100] },
    y: { type: "quantitative", domain: [0, 100] },
    w: { type: "quantitative", domain: [0, 400] },
    h: { type: "quantitative", domain: [0, 200] },
  },
  data: [
    { id: "a", label: "Clarity", x: 25, y: 65, w: 96, h: 32 },
    { id: "b", label: "Speed", x: 50, y: 65, w: 96, h: 32 },
    { id: "c", label: "Cost", x: 75, y: 65, w: 96, h: 32 },
    { id: "d", label: "Safety", x: 35, y: 32, w: 96, h: 32 },
    { id: "e", label: "Trust", x: 65, y: 32, w: 96, h: 32 },
  ],
  layout: [
    layout.dodge({ gap: 10 }),
  ],
  marks: [
    rect({
      cornerRadius: 6,
      fill: "#EDF7F8",
      stroke: "#46596B",
      edits: [move({ channels: ["x", "y"], mode: "relative" })],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
      },
    }),
    text({
      fontSize: 11,
      fill: "#20555A",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```

## row, column, grid and pack

Arrangement rules place marks into slots or tight clusters:

- `layout.row({ gap, stretch, in, where })` arranges left to right, wrapping at the available width.
- `layout.column({ gap, stretch, in, where })` arranges top to bottom, wrapping at the available height.
- `layout.grid({ columns, gap, in, where })` places equal cells in reading order.
- `layout.pack({ gap, keep, in, where })` draws marks together until they touch, edge to edge for boxes and circumference to circumference for circles.

On a flat table or a network, every row in the table takes part.

`stretch: true` on a row or column sizes every item to the largest one across the line: the width in a column, the height in a row. It writes the `width` or `height` channel, or moves the far end of an `x1`/`x2` (`y1`/`y2`) pair. A stretched line never wraps. In a container with `fit`, the container fits its widest item first and the others stretch to it, in the same pass. See [Lists inside nodes](https://elicitjs.github.io/marks/hierarchy/arrange.md#lists).

### Example: Packed circles on a flat table

layout.pack({ gap: 4 }) gathers dragged circles into a tight cluster.

Try: **Drag** any circle to the edge of the cluster and let go: it slides in to touch.

```javascript
const chart = Elicit({
  width: 520, height: 300,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    id: { type: "categorical", key: true },
    label: { type: "categorical", open: true },
    x: { type: "quantitative", domain: [0, 100] },
    y: { type: "quantitative", domain: [0, 100] },
    r: { type: "quantitative", domain: [0, 100] },
  },
  data: [
    { id: "a", label: "Solar", x: 50, y: 50, r: 28 },
    { id: "b", label: "Wind", x: 50, y: 50, r: 24 },
    { id: "c", label: "Hydro", x: 50, y: 50, r: 22 },
    { id: "d", label: "Grid", x: 50, y: 50, r: 20 },
    { id: "e", label: "Heat", x: 50, y: 50, r: 18 },
  ],
  layout: [
    layout.pack({ gap: 4 }),
  ],
  marks: [
    point({
      fill: "#C3B9DF",
      stroke: "#46596B",
      edits: [move({ channels: ["x", "y"], mode: "relative" })],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        size: { field: "r", scale: null },
      },
    }),
    text({
      fontSize: 10,
      fill: "#20555A",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Composing levels in a hierarchy

In a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md), `in` scopes each rule to a level of the tree. `dodge`, `tidy`, `row`, `column`, `grid` and `pack` all take the same values:

- `"containers"` — inside every container (the default for `row`, `column`, `grid` and `pack`).
- `"roots"` — top-level nodes only.
- `"all"` — both roots and containers (the default for `dodge` and `tidy`).
- `(parent, i, rows) => boolean` — only inside containers matching the predicate.

A flat table's rows are all roots, and so are the rows of a chart that declares no containment. There, `"containers"` and a predicate match nothing, so the layout does nothing and logs a warning.

Combine rules in `layout: [...]` to arrange roots one way and container contents another. `layout.hierarchy.contain({ padding, fit })` accepts `fit: true`, `"x"`, `"y"`, or `false` so containers can grow on a single axis while holding a fixed width.

### Example: Lanes in a row, cards in a column

layout.row({ in: "roots" }) aligns lanes side by side; layout.column stacks cards and fit: "y" grows each lane vertically.

Try: **Drag** a lane left or right to reorder the columns. **Drag** a card within a lane or into another lane: the lane grows or shrinks vertically while keeping its width.

```javascript
const chart = Elicit({
  width: 560, height: 340,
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
        w: { type: "quantitative", domain: [0, 600], default: 150 },
        h: { type: "quantitative", domain: [0, 600], default: 72 },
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
      { id: "todo", label: "To do", kind: "lane", x: 18, y: 80, w: 150, h: 72 },
      { id: "doing", label: "Doing", kind: "lane", x: 50, y: 80, w: 150, h: 72 },
      { id: "done", label: "Done", kind: "lane", x: 82, y: 80, w: 150, h: 72 },
      { id: "c1", label: "Write brief", kind: "card", x: 18, y: 78, w: 130, h: 28 },
      { id: "c2", label: "Recruit", kind: "card", x: 18, y: 66, w: 130, h: 28 },
      { id: "c3", label: "Pilot", kind: "card", x: 50, y: 78, w: 130, h: 28 },
      { id: "c4", label: "Ethics", kind: "card", x: 82, y: 78, w: 130, h: 28 },
    ],
    nesting: [
      { child: "c1", parent: "todo" },
      { child: "c2", parent: "todo" },
      { child: "c3", parent: "doing" },
      { child: "c4", parent: "done" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "lane", child: (d) => d.kind === "card" }),
  ],
  layout: [
    layout.hierarchy.contain({ padding: { top: 30, right: 10, bottom: 10, left: 10 }, fit: "y" }),
    layout.row({ in: "roots", gap: 16 }),
    layout.column({ in: (d) => d.kind === "lane", gap: 6 }),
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
      fill: "#20555A",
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

## where — lay out some of the rows

Every layout takes `where: (d, i, rows) => boolean`. It picks the rows the layout acts on, and the others stay where they are. On `layout.dodge` the picked rows dodge, on `row`, `column`, `grid` and `pack` they take the slots, on `tidy` they line up, and a network layout places them, leaving links to other nodes out of the layout. On `layout.hierarchy.contain` it picks the containers its `padding` and `fit` apply to, and `layout.custom` can change only the rows it picks. Give two layouts different `where` rules to lay out two parts of one diagram differently.

In a hierarchy, a container with `fit: true` grows round the nodes the layout places inside it. A node the layout moves carries its own contents.

A network layout in a hierarchy places whole containers. A link from a row inside a container counts as a link from the nearest row the layout places, and a link between two rows of one placed container is left out. With no `where`, the layout places the top-level rows, so the links between fields of two tables place the tables.

### Example: Two groups, each with its own layout

layout.network.layered({ table: "links", where: (d) => d.kind === "step" }) places the sign-up steps, and layout.network.tree({ table: "links", where: (d) => d.kind === "topic" }) the help topics. The groups and the note are left where they are.

Try: **Drag** a group: its nodes go with it. **Drag** a step away and let go: it goes back to its rank.

```javascript
const chart = Elicit({
  width: 640, height: 420,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["group", "step", "topic", "note"] },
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
      links: {
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // The groups and the note are placed. The steps and topics have no position:
  // each group's layout places them.
  data: {
    nodes: [
      { id: "signup", label: "Sign-up flow", kind: "group", x: 22, y: 55, w: 120, h: 120 },
      { id: "help", label: "Help topics", kind: "group", x: 68, y: 55, w: 120, h: 120 },
      { id: "visit", label: "Visit", kind: "step", w: 76, h: 26 },
      { id: "join", label: "Sign up", kind: "step", w: 76, h: 26 },
      { id: "verify", label: "Verify", kind: "step", w: 76, h: 26 },
      { id: "profile", label: "Profile", kind: "step", w: 76, h: 26 },
      { id: "skip", label: "Skip", kind: "step", w: 76, h: 26 },
      { id: "done", label: "Done", kind: "step", w: 76, h: 26 },
      { id: "faq", label: "Help", kind: "topic", w: 76, h: 26 },
      { id: "account", label: "Account", kind: "topic", w: 76, h: 26 },
      { id: "billing", label: "Billing", kind: "topic", w: 76, h: 26 },
      { id: "password", label: "Password", kind: "topic", w: 76, h: 26 },
      { id: "email", label: "Email", kind: "topic", w: 76, h: 26 },
      { id: "refunds", label: "Refunds", kind: "topic", w: 76, h: 26 },
      { id: "note", label: "Where do people drop off?", kind: "note", x: 70, y: 8, w: 190, h: 30 },
    ],
    nesting: [
      { child: "visit", parent: "signup" },
      { child: "join", parent: "signup" },
      { child: "verify", parent: "signup" },
      { child: "profile", parent: "signup" },
      { child: "skip", parent: "signup" },
      { child: "done", parent: "signup" },
      { child: "faq", parent: "help" },
      { child: "account", parent: "help" },
      { child: "billing", parent: "help" },
      { child: "password", parent: "help" },
      { child: "email", parent: "help" },
      { child: "refunds", parent: "help" },
    ],
    links: [
      { source: "visit", target: "join" },
      { source: "join", target: "verify" },
      { source: "verify", target: "profile" },
      { source: "verify", target: "skip" },
      { source: "profile", target: "done" },
      { source: "skip", target: "done" },
      { source: "faq", target: "account" },
      { source: "faq", target: "billing" },
      { source: "account", target: "password" },
      { source: "account", target: "email" },
      { source: "billing", target: "refunds" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "group" }),
  ],
  layout: [
    layout.hierarchy.contain({ padding: { top: 30, right: 14, bottom: 14, left: 14 }, fit: true }),
    // Each layout places only the nodes `where` picks.
    layout.network.layered({ table: "links", where: (d) => d.kind === "step", gap: 14, rankGap: 20, place: "all" }),
    layout.network.tree({ table: "links", where: (d) => d.kind === "topic", direction: "right", gap: 8, rankGap: 26, place: "all" }),
    // Keep the groups and the note apart as the groups grow.
    layout.dodge({ in: "roots", gap: 16 }),
  ],
  marks: [
    rect({
      cornerRadius: 6,
      stroke: "#46596B",
      edits: [move({ channels: ["x", "y"], mode: "relative" })],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
        fill: { fn: (d) => (d.kind === "group" ? "#F3F6F9" : d.kind === "note" ? "#FFF6DD" : "#DCEAF6") },
      },
    }),
    link({ table: "links", stroke: "#46596B", arrow: true }),
    text({
      fontSize: 11,
      fill: "#20414F",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: { fn: (d) => (d.kind === "group" ? -d.h / 2 + 15 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

## tidy — line a hand layout up

`layout.tidy({ snap, gap, where, in })` keeps the arrangement you drew and straightens it. Centres within `snap` px of each other (default `16`) share a row or a column. Rows and columns that are nearly evenly spaced become exactly even. A mark that overlaps another and stands alone in its column moves to the nearest free cell in its row, keeping `gap` px clear (default `8`). It works on any table, and `in` scopes it in a hierarchy as it does `dodge`.

### Example: A rough sketch lined up

layout.tidy({ snap: 20 }) snaps the cards into rows and columns and moves Docs off Ship.

Try: **Drag** a card near a row and let go: it lines up with it.

```javascript
const chart = Elicit({
  width: 520, height: 300,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    id: { type: "categorical", key: true },
    label: { type: "categorical", open: true },
    x: { type: "quantitative", domain: [0, 100] },
    y: { type: "quantitative", domain: [0, 100] },
  },
  // A rough sketch: nearly in rows and columns, one card on top of another.
  data: [
    { id: "a", label: "Idea", x: 14, y: 78 },
    { id: "b", label: "Research", x: 47, y: 82 },
    { id: "c", label: "Sketch", x: 78, y: 75 },
    { id: "d", label: "Prototype", x: 12, y: 48 },
    { id: "e", label: "Test", x: 44, y: 44 },
    { id: "f", label: "Feedback", x: 80, y: 51 },
    { id: "g", label: "Ship", x: 15, y: 15 },
    { id: "h", label: "Docs", x: 24, y: 17 },
  ],
  layout: [
    layout.tidy({ snap: 20, gap: 10 }),
  ],
  marks: [
    sticker({
      fill: "#FBF3E6",
      stroke: "#6B4A1D",
      cornerRadius: 6,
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

## Custom pixel-space layouts

`layout.custom(fn, { table?, where? })` runs your own pass after the built-in layouts. `fn` reads each row's drawn box and moves the row in plot pixels. The move is written back to the row's columns through the channels' scales.

```js
layout: [
  // Keep every box inside the plot's left and right edges.
  layout.custom(({ rows, nodeBox, shift, width }) => {
    rows.forEach((row, i) => {
      const box = nodeBox(i);
      if (!box) return;
      const cx = Math.max(box.hw, Math.min(width - box.hw, box.cx));
      shift(i, cx - box.cx, 0);
    });
  }),
]
```

`fn` receives one context:

- `rows` and `tables` are the rows as the earlier layouts left them.
- `nodeBox(i)` is row `i`'s drawn box, `{ cx, cy, hw, hh }` in plot pixels, or `null` when no mark draws the row. `extentOf(i)` is the space the whole glyph takes, label included.
- `shift(i, dx, dy)` moves a row by a pixel delta. `shiftTree(i, dx, dy)` also moves every row nested inside it.
- `write(i, patch)` merges fields into a row.
- `width`, `height` and `scales` describe the plot.
- `tree` is the hierarchy's containment: `parentOf(i)`, `childrenOf(i)`.
- `locked(row, i)` tells a locked row. `anchors` is the set of rows that hold their place, and `yields` the set the gesture moved. `preview` is `true` while a drag is still going.

`shift` and `write` leave a locked row as it is, and a row outside `where`. They are the only way `fn` changes a row. A layout places rows, so it cannot add or remove one, and what `fn` returns is not read. If it returns an array, the array is ignored with a `write-refused` warning.
