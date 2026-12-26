# Layout

> Source: https://elicitjs.github.io/layout/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **layout** in the `Elicit` spec's `layout: [...]` moves and resizes marks in pixel space after each commit, then writes the new positions and sizes back to the rows. `layout.dodge`, `layout.row`, `layout.column`, `layout.grid`, `layout.pack`, `layout.tidy` and `layout.custom` work on any table. `layout.network.layered`, `tree`, `force`, `flow`, `untangled`, `compact`, `hub` and `readable` place a network's nodes by its links (see [Network layouts](https://elicitjs.github.io/marks/network/layouts.md)), `layout.hierarchy.contain` sizes the containers of a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md), and `layout.sets.contain` and `layout.sets.arrange` place [sets](https://elicitjs.github.io/marks/sets.md).

## API reference

### `Built-in layouts`

Import `layout` from `elicitjs` and pass layouts in the `Elicit` spec’s `layout: [...]`. Each layout moves and resizes marks in pixel space and writes the new positions and sizes back to the rows.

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
| `contain.table` | `string` | `the tree table` | The links table declared `nesting: true` (or `tree: true`) that records which node sits inside which. Set `table` only when the schema declares several. |
| `contain.where` | `(d, i, rows) => boolean` | `all containers` | Selects the containers that take this `padding` and `fit`. Other containers keep the default padding. `constraints.contain` or a mark’s `contains` sets which rows accept a drop. |
| `contain.padding` | `number \| { top, right, bottom, left }` | `10` | The space in px between a container’s edge and its contents. |
| `contain.fit` | `boolean \| 'x' \| 'y'` | `false` | The axes on which each container resizes to enclose its contents: `true` both, `"x"` the width only, `"y"` the height only, and `false` neither. Any other value logs a warning and falls back to `false`. |
| `dodge.gap` | `number` | `8` | The minimum space in px `layout.dodge` keeps between neighbouring boxes. |
| `where` | `(d, i, rows) => boolean` | `all rows` | Selects the rows the layout acts on: the rows that dodge, take a slot or line up. On `hierarchy.contain`, `where` selects the containers that take its `padding` and `fit`. The other rows stay where they are. A value other than a function logs a warning, and every row takes part. |
| `in` | `'all' \| 'roots' \| 'containers' \| ((parent, i, rows) => boolean)` | `'all' (dodge, tidy) / 'containers' (row, column, grid, pack)` | Sets the sibling groups of a hierarchy the layout works in: the top-level rows, every container’s contents, both, or the contents of each container the predicate selects. On a flat table, `"containers"` and a predicate select nothing and log a warning. |
| `gap` | `number` | `8` | The space in px between slots in `row`, `column`, `grid` or `pack`. A negative or non-number `gap` on any layout logs a warning, and the layout uses the default. |
| `row.stretch / column.stretch` | `boolean` | `false` | Sizes each mark to fill the line crosswise: the container’s inner width in a `column`, its inner height in a `row`, or the plot’s at the top level. In a container that fits on that axis, the container first fits its widest mark, then the other marks stretch to it. A stretched line keeps every mark on one line. Writes the field of the `width` or `height` channel, or the far end of an `x1`/`x2` or `y1`/`y2` pair. On a mark with neither, Elicit.js logs a warning. |
| `grid.columns` | `number` | `as many as fit` | The number of cells per row in `layout.grid`. Unset, the grid fits as many cells as the width takes. In a container that fits its width, the grid forms the smallest square. A value other than a whole number of 1 or more logs a warning. |
| `pack.keep` | `'distance' \| 'angle'` | `'distance'` | How a dropped mark moves in to touch the cluster. `"distance"` moves the mark to the nearest free spot. `"angle"` moves the mark along its direction from the cluster’s centre. |
| `tidy.snap` | `number` | `16` | Mark centres within this distance in px share a row or a column. |
| `tidy.gap` | `number` | `8` | The space in px a mark keeps clear of its neighbours when `tidy` moves the mark to a free cell. |
| `table` | `string` | `nodes (hierarchy) or primary table` | The table the layout settles in a multi-table schema, by name or role. An unknown name logs a warning, and the layout uses the default table. Scoped layouts (`layout.network.*`, `layout.hierarchy.*`) settle their structure’s nodes table, and their `table` names the links table they follow. |

### `layout.custom(fn, options?)`

Your own pixel-space layout. `layout.custom` runs after the built-in layouts, and Elicit.js writes the rows `fn` moves back to the dataset.

JSON keyword: `layout.custom`

```ts
layout.custom(({ rows, tables, tree, nodeBox, extentOf, scales, width, height, locked, anchors, yields, preview, shift, shiftTree, write }) => rows | void, { table?, where? }) → Layout
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `fn` | `(ctx) => void` | `required` | Reads a row’s drawn box with `ctx.nodeBox(i)`, moves the row in plot pixels with `ctx.shift(i, dx, dy)`, or sets its fields with `ctx.write(i, patch)`. Elicit.js ignores the value `fn` returns. |
| `ctx.nodeBox(i) / ctx.extentOf(i)` | `→ { cx, cy, hw, hh } \| null` |   | Return the row’s drawn box and the box of its whole glyph, label included, in plot pixels, or `null` when no mark draws the row. |
| `ctx.shift(i, dx, dy) / ctx.shiftTree(i, dx, dy)` | `→ void` |   | Move a row by a pixel offset, alone or with every row nested inside it. A locked row stays where it is. |
| `ctx.write(i, patch)` | `→ void` |   | Merges the fields of `patch` into row `i`. |
| `ctx.rows / ctx.tables / ctx.tree` | `Datum[] / Record<name, Datum[]> / tree` |   | The rows as the earlier layouts left them, every table by name, and the hierarchy’s containment. |
| `ctx.locked / ctx.anchors / ctx.yields / ctx.preview` | `fn \| null / Set / Set \| null / boolean` |   | `locked(row, i)` returns `true` for a locked row, and `locked` is `null` when the table locks no rows. `anchors` holds the rows that hold their place, and `yields` the rows the gesture moved. `preview` is `true` while a drag is in progress. |
| `table` | `string` | `primary table` | The table to settle, by name or role. In a hierarchy, the table defaults to the hierarchy’s nodes table. |
| `where` | `(d, i, rows) => boolean` | `all rows` | Selects the rows `fn` may change. Elicit.js drops changes to every other row. |

## Layouts and constraints

[Constraints](https://elicitjs.github.io/constraints.md) and layouts both run when a change commits. Layouts also run when the chart receives rows from outside, such as from `setData`.

- A **constraint** checks each proposed change to the dataset's rows, and rejects the change or returns corrected rows. `maintainSum`, `clamp`, `ordering` and `constraints.contain` are constraints. A constraint applies in every chart that shares the dataset.
- A **layout** reads each mark's drawn box in pixels: its width, height, radius or label extent. The layout moves or resizes marks to clear overlaps, fill slots or fit containers. Elicit.js converts the new pixel positions back into the rows' values, in the same undo step as the edit.

During a drag, `dodge`, `row`, `column`, `grid` and `layout.custom` move the neighbouring marks as you drag, eased by `motion`. `pack`, `tidy` and the network layouts run when you release. The settled rows commit once, on release.

Elicit.js then runs the settled rows through the table's constraints, so a `clamp` still holds. If a constraint rejects the settled rows, Elicit.js keeps the layout's rows and logs a `write-refused` warning.

A layout moves a row through the scales of the mark's `x` and `y` channels. Bind `x` and `y` to quantitative fields. On a categorical scale, a moved row stays put or jumps a whole category, and Elicit.js logs a warning.

## Dodge

`layout.dodge({ gap, where, in })` pushes overlapping marks apart until `gap` pixels separate their boxes. `gap` defaults to `8`. `layout.dodge` works on any table of positioned marks: cards, scatter points or network nodes.

```js
layout: [layout.dodge({ gap: 10 })],
```

When you drop a mark onto another, the dropped mark holds its place. Each other mark moves the shortest distance that clears the dropped mark. A locked row stays put.

### Example: Cards spaced by dodge

layout.dodge({ gap: 10 }) keeps 10 px between the draggable cards of a flat table.

Try: **Drag** a card onto another and release. The other cards move aside to clear the dropped card.

```javascript
const chart = Elicit({
  width: 520,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    id: {
      type: "categorical",
      key: true,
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
      domain: [0, 400],
    },
    h: {
      type: "quantitative",
      domain: [0, 200],
    },
  },
  data: [
    {
      id: "a",
      label: "Clarity",
      x: 25,
      y: 65,
      w: 96,
      h: 32,
    },
    {
      id: "b",
      label: "Speed",
      x: 50,
      y: 65,
      w: 96,
      h: 32,
    },
    {
      id: "c",
      label: "Cost",
      x: 75,
      y: 65,
      w: 96,
      h: 32,
    },
    {
      id: "d",
      label: "Safety",
      x: 35,
      y: 32,
      w: 96,
      h: 32,
    },
    {
      id: "e",
      label: "Trust",
      x: 65,
      y: 32,
      w: 96,
      h: 32,
    },
  ],
  layout: [layout.dodge({ gap: 10 })],
  marks: [
    rect({
      cornerRadius: 6,
      fill: "#EDF7F8",
      stroke: "#46596B",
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

## Slots and packing

`layout.row`, `layout.column` and `layout.grid` place marks into slots, and `layout.pack` gathers marks into a cluster:

- `layout.row({ gap, stretch, in, where })` places marks left to right and starts a new line at the container's inner width.
- `layout.column({ gap, stretch, in, where })` places marks top to bottom and starts a new column at the container's inner height.
- `layout.grid({ columns, gap, in, where })` places marks in equal cells, each the size of the largest mark, in reading order.
- `layout.pack({ gap, keep, in, where })` moves marks toward each other until `gap` pixels separate them. When every mark is round, the marks pack as circles. Otherwise they pack as boxes.

At the top level, the plot's width and height set where a line wraps. In a container that fits its contents on an axis (`fit: true`, `"x"` or `"y"`), a row or column along that axis stays on one line. On a flat table or a network, the arrangement places every row of the table.

`stretch: true` on a row or column sizes each mark to fill the line crosswise. In a `column`, each mark takes the container's inner width. In a `row`, each mark takes the container's inner height. At the top level, the plot's width or height sets the size. In a container that fits on that axis, the container fits its widest mark first, and the other marks stretch to that size in the same pass. A stretched line keeps every mark on one line.

`stretch` writes the field of the mark's `width` or `height` channel, or moves the far end of an `x1`/`x2` or `y1`/`y2` pair. On a mark with neither, Elicit.js logs a warning and keeps the mark's size. See [Lists inside nodes](https://elicitjs.github.io/marks/hierarchy/arrange.md#lists).

### Example: Packed circles on a flat table

layout.pack({ gap: 4 }) gathers the circles into a cluster with 4 px between neighbours.

Try: **Drag** a circle to the edge of the cluster and release. The circle slides in until it touches the cluster.

```javascript
const chart = Elicit({
  width: 520,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    id: {
      type: "categorical",
      key: true,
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
    r: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { id: "a", label: "Solar", x: 50, y: 50, r: 28 },
    { id: "b", label: "Wind", x: 50, y: 50, r: 24 },
    { id: "c", label: "Hydro", x: 50, y: 50, r: 22 },
    { id: "d", label: "Grid", x: 50, y: 50, r: 20 },
    { id: "e", label: "Heat", x: 50, y: 50, r: 18 },
  ],
  layout: [layout.pack({ gap: 4 })],
  marks: [
    point({
      fill: "#C3B9DF",
      stroke: "#46596B",
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        size: {
          field: "r",
          scale: null,
        },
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

## Layouts inside a hierarchy

In a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md), `in` selects which sibling groups the layout arranges. `dodge`, `tidy`, `row`, `column`, `grid` and `pack` take the same values:

- `"containers"` works inside every container. `row`, `column`, `grid` and `pack` default to `"containers"`.
- `"roots"` works on the top-level nodes only.
- `"all"` works on the top-level nodes and inside every container. `dodge` and `tidy` default to `"all"`.
- `(parent, i, rows) => boolean` works inside each container the predicate returns `true` for.

A flat table's rows are all top-level rows, and so are the rows of a chart that declares no containment. On those rows, `"containers"` and a predicate select nothing, so the layout does nothing and logs a warning.

Combine layouts in `layout: [...]` to arrange the top-level nodes one way and each container's contents another. When several `row`, `column`, `grid` or `pack` layouts select the same sibling group, the last one in `layout: [...]` arranges the group.

`layout.hierarchy.contain({ padding, fit })` sets each container's padding and the axes on which the container resizes to enclose its contents. `fit: true` resizes both axes, `"x"` the width only, `"y"` the height only, and `false` neither. `fit` defaults to `false`.

### Example: Lanes placed side by side, with cards stacked in each lane

layout.row({ in: "roots" }) places the lanes side by side. layout.column stacks the cards in each lane, and fit: "y" sets the height of each lane to fit its cards.

Try: **Drag** a lane left or right to reorder the lanes. **Drag** a card within a lane or into another lane. The lane's height changes to fit its cards, and its width stays fixed.

```javascript
const chart = Elicit({
  width: 560,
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
          domain: ["lane", "card"],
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
          default: 150,
        },
        h: {
          type: "quantitative",
          domain: [0, 600],
          default: 72,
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
        id: "todo",
        label: "To do",
        kind: "lane",
        x: 18,
        y: 80,
        w: 150,
        h: 72,
      },
      {
        id: "doing",
        label: "Doing",
        kind: "lane",
        x: 50,
        y: 80,
        w: 150,
        h: 72,
      },
      {
        id: "done",
        label: "Done",
        kind: "lane",
        x: 82,
        y: 80,
        w: 150,
        h: 72,
      },
      {
        id: "c1",
        label: "Write brief",
        kind: "card",
        x: 18,
        y: 78,
        w: 130,
        h: 28,
      },
      {
        id: "c2",
        label: "Recruit",
        kind: "card",
        x: 18,
        y: 66,
        w: 130,
        h: 28,
      },
      {
        id: "c3",
        label: "Pilot",
        kind: "card",
        x: 50,
        y: 78,
        w: 130,
        h: 28,
      },
      {
        id: "c4",
        label: "Ethics",
        kind: "card",
        x: 82,
        y: 78,
        w: 130,
        h: 28,
      },
    ],
    nesting: [
      { child: "c1", parent: "todo" },
      { child: "c2", parent: "todo" },
      { child: "c3", parent: "doing" },
      { child: "c4", parent: "done" },
    ],
  },
  constraints: [
    constraints.contain({
      parent: (d) => d.kind === "lane",
      child: (d) => d.kind === "card",
    }),
  ],
  layout: [
    layout.hierarchy.contain({
      padding: {
        top: 30,
        right: 10,
        bottom: 10,
        left: 10,
      },
      fit: "y",
    }),
    layout.row({
      in: "roots",
      gap: 16,
    }),
    layout.column({
      in: (d) => d.kind === "lane",
      gap: 6,
    }),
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
            d.kind === "lane" ? "#EDF7F8" : "#FFFFFF",
        },
      },
    }),
    text({
      fontSize: 11,
      fill: "#20555A",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: {
          fn: (d) =>
            d.kind === "lane" ? -d.h / 2 + 15 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Selecting rows with where

Every layout takes `where: (d, i, rows) => boolean`, which selects the rows the layout acts on. The other rows stay where they are.

- On `layout.dodge`, the selected rows dodge.
- On `row`, `column`, `grid` and `pack`, the selected rows take the slots.
- On `tidy`, the selected rows line up.
- On a network layout, the layout places the selected rows by the links between them.
- On `layout.hierarchy.contain`, `where` selects the containers that take its `padding` and `fit`.
- On `layout.custom`, `fn` changes only the selected rows.

Give two layouts different `where` predicates to lay out two parts of one diagram differently.

In a hierarchy, a layout that moves a row also moves every row nested inside the row. A container with `fit: true` grows around the rows that a layout places inside the container.

A network layout in a hierarchy counts a link from a nested row as a link from the row's nearest ancestor that the layout places. The layout leaves out a link between two rows nested in the same placed row. With no `where`, a network layout places the top-level rows, so links between the contents of two containers place the two containers.

### Example: Steps and topics placed by separate layouts

layout.network.layered({ table: "links", where: (d) => d.kind === "step" }) places the sign-up steps, and layout.network.tree({ table: "links", where: (d) => d.kind === "topic" }) places the help topics. layout.dodge({ in: "roots" }) keeps the two groups and the note apart.

Try: **Drag** a group. The group's nodes move with the group. **Drag** a step out and release. The step returns to its rank.

```javascript
const chart = Elicit({
  width: 640,
  height: 420,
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
          domain: ["group", "step", "topic", "note"],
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
      links: {
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // The groups and the note have positions. The steps
  // and topics have no positions, so each group's
  // layout places the steps and topics.
  data: {
    nodes: [
      {
        id: "signup",
        label: "Sign-up flow",
        kind: "group",
        x: 22,
        y: 55,
        w: 120,
        h: 120,
      },
      {
        id: "help",
        label: "Help topics",
        kind: "group",
        x: 68,
        y: 55,
        w: 120,
        h: 120,
      },
      {
        id: "visit",
        label: "Visit",
        kind: "step",
        w: 76,
        h: 26,
      },
      {
        id: "join",
        label: "Sign up",
        kind: "step",
        w: 76,
        h: 26,
      },
      {
        id: "verify",
        label: "Verify",
        kind: "step",
        w: 76,
        h: 26,
      },
      {
        id: "profile",
        label: "Profile",
        kind: "step",
        w: 76,
        h: 26,
      },
      {
        id: "skip",
        label: "Skip",
        kind: "step",
        w: 76,
        h: 26,
      },
      {
        id: "done",
        label: "Done",
        kind: "step",
        w: 76,
        h: 26,
      },
      {
        id: "faq",
        label: "Help",
        kind: "topic",
        w: 76,
        h: 26,
      },
      {
        id: "account",
        label: "Account",
        kind: "topic",
        w: 76,
        h: 26,
      },
      {
        id: "billing",
        label: "Billing",
        kind: "topic",
        w: 76,
        h: 26,
      },
      {
        id: "password",
        label: "Password",
        kind: "topic",
        w: 76,
        h: 26,
      },
      {
        id: "email",
        label: "Email",
        kind: "topic",
        w: 76,
        h: 26,
      },
      {
        id: "refunds",
        label: "Refunds",
        kind: "topic",
        w: 76,
        h: 26,
      },
      {
        id: "note",
        label: "Where do people drop off?",
        kind: "note",
        x: 70,
        y: 8,
        w: 190,
        h: 30,
      },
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
    constraints.contain({
      parent: (d) => d.kind === "group",
    }),
  ],
  layout: [
    layout.hierarchy.contain({
      padding: {
        top: 30,
        right: 14,
        bottom: 14,
        left: 14,
      },
      fit: true,
    }),
    // Each layout places only the rows for which
    // `where` returns `true`.
    layout.network.layered({
      table: "links",
      where: (d) => d.kind === "step",
      gap: 14,
      rankGap: 20,
      place: "all",
    }),
    layout.network.tree({
      table: "links",
      where: (d) => d.kind === "topic",
      direction: "right",
      gap: 8,
      rankGap: 26,
      place: "all",
    }),
    // `dodge` keeps the groups and the note apart as
    // the groups grow.
    layout.dodge({
      in: "roots",
      gap: 16,
    }),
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
            d.kind === "group"
              ? "#F3F6F9"
              : d.kind === "note"
                ? "#FFF6DD"
                : "#DCEAF6",
        },
      },
    }),
    link({
      table: "links",
      stroke: "#46596B",
      arrow: true,
    }),
    text({
      fontSize: 11,
      fill: "#20414F",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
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

## Tidy

`layout.tidy({ snap, gap, where, in })` keeps the arrangement you drew and aligns it:

- Mark centres within `snap` pixels of each other share a row or a column. `snap` defaults to `16`.
- Three or more rows, or columns, whose gaps nearly agree become evenly spaced.
- A mark that overlaps another and stands alone in its column moves to the nearest free cell in its row. The move happens only if the mark keeps `gap` pixels clear of its neighbours there. `gap` defaults to `8`.
- A locked mark stays put, and its row and column line up on the locked mark.

`layout.tidy` works on any table. In a hierarchy, `in` selects which sibling groups `tidy` arranges, as for `dodge`.

### Example: Cards aligned into rows and columns by tidy

layout.tidy({ snap: 20, gap: 10 }) aligns the cards into rows and columns and moves Docs off Ship.

Try: **Drag** a card near a row and release. The card lines up with the row.

```javascript
const chart = Elicit({
  width: 520,
  height: 300,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    id: {
      type: "categorical",
      key: true,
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
  // The cards sit nearly in rows and columns, and one
  // card overlaps another.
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
    layout.tidy({
      snap: 20,
      gap: 10,
    }),
  ],
  marks: [
    sticker({
      fill: "#FBF3E6",
      stroke: "#6B4A1D",
      cornerRadius: 6,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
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

## Custom layouts

`layout.custom(fn, { table?, where? })` runs `fn` after the built-in layouts, in declared order. `fn` reads each row's drawn box and moves the row in plot pixels. Elicit.js converts each move back into the row's values through the channels' scales.

```js
layout: [
  // Keep every box inside the plot's left and right
  // edges.
  layout.custom(({ rows, nodeBox, shift, width }) => {
    rows.forEach((row, i) => {
      const box = nodeBox(i);
      if (!box) return;
      const cx = Math.max(
        box.hw,
        Math.min(width - box.hw, box.cx),
      );
      shift(i, cx - box.cx, 0);
    });
  }),
],
```

`fn` receives one context object:

- `rows` holds the rows as the earlier layouts left them, and `tables` holds every table by name.
- `nodeBox(i)` returns row `i`'s drawn box, `{ cx, cy, hw, hh }` in plot pixels, or `null` when no mark draws the row. `extentOf(i)` returns the box of the whole glyph, label included.
- `shift(i, dx, dy)` moves row `i` by a pixel offset. `shiftTree(i, dx, dy)` also moves every row nested inside row `i`.
- `write(i, patch)` merges the fields of `patch` into row `i`.
- `width` and `height` give the plot's size in pixels, and `scales` holds the chart's scales.
- `tree` holds the hierarchy's containment: `parentOf(i)` and `childrenOf(i)`.
- `locked(row, i)` returns `true` for a locked row. `locked` is `null` when the table locks no rows.
- `anchors` holds the rows that hold their place, and `yields` the rows the gesture moved. `preview` is `true` while a drag is in progress.

`shift`, `shiftTree` and `write` leave a locked row unchanged. With `where`, the three functions also leave unchanged every row for which `where` returns `false`. Elicit.js reads changes only from those three functions and ignores the value `fn` returns. A layout places rows and keeps the row count, so if `fn` returns an array, Elicit.js logs a `write-refused` warning. If `fn` throws, Elicit.js skips the pass, keeps the rows as they were and logs a warning.
