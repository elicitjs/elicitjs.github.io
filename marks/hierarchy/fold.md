# Folding

> Source: https://elicitjs.github.io/marks/hierarchy/fold/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A `fold` channel on the node mark folds a container to a small box and opens it again. `edit.hierarchy.fold()` puts a button on each container, and `room` and `drop` set what happens around it as it opens.

## API reference

### `fold`

A channel on the mark drawing a hierarchy’s nodes. A node that holds others and reads `true` is folded: its contents are hidden, it is drawn at its empty size, and links to its contents are drawn to it. Folding writes only this column.

```ts
fold: { field, edit?, room?, drop? }
fold: { fn }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `edit` | `Edit` |   | `edit.hierarchy.fold()` draws a button on every node that holds others, which folds and opens it. |
| `room` | `"push" \| "overlap"` | `"push"` | Opening a node moves its neighbours aside (`"push"`) or draws it over them (`"overlap"`). |
| `drop` | `"open" \| "stay"` | `"open"` | A node dragged onto a folded one opens it (`"open"`), or goes inside and leaves it folded (`"stay"`). |

### `edit.hierarchy.fold(options)`

Fold a node that holds others, or open it: it writes the column behind the node mark’s `fold` channel. On that channel it draws a button; on the mark’s `edits` it takes a `click`, `dblclick` or `commit` gesture.

JSON keyword: `edit.hierarchy.fold`

```ts
edit.hierarchy.fold({ name, gesture, when }) → Edit
```

## Folding

A `fold` channel on the node mark folds a container: its contents are hidden and it is drawn at the size it has when empty, its size columns' schema `default`. Links to the hidden nodes are drawn to the folded container. Several links between the same two nodes are drawn once, with their count beside them.

The channel names a column that holds `true` for a folded node: declare it `type: "boolean"`, whose values are `true` and `false` and whose new rows start `false`. Give it `edit.hierarchy.fold()` and every node that holds others gets a button: `−` folds it, `+` opens it, and the number beside `+` is how many nodes it holds.

```js
fold: { field: "folded", edit: edit.hierarchy.fold() },
```

Folding writes that column and nothing else. Every other column keeps the value it has when the node is open, so `getData()` reports the same sizes and positions either way. Drag a folded container and its contents move with it, so they open where you left them.

`fn` folds by a rule instead, with no button: `fold: { fn: (d) => d.kind === "archive" }`.

### Example: Fold a system

fold: { field: "folded", edit: edit.hierarchy.fold(), room: "push", drop: "open" }

Try: **Click** the **+** on Backend to open it: it pushes Cache aside. **Click** the **−** on Frontend: its links to Backend merge. **Drag** Logs onto a folded system: it opens to take it.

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
        // A folded system takes these: the size it has when empty.
        w: { type: "quantitative", domain: [0, 600], default: 110 },
        h: { type: "quantitative", domain: [0, 400], default: 34 },
        folded: { type: "boolean" },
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
      { id: "front", label: "Frontend", kind: "system", x: 22, y: 55, w: 120, h: 80, folded: false },
      { id: "back", label: "Backend", kind: "system", x: 72, y: 55, w: 120, h: 80, folded: true },
      { id: "ui", label: "UI", kind: "part", x: 22, y: 68, w: 70, h: 26, folded: false },
      { id: "state", label: "State", kind: "part", x: 22, y: 42, w: 70, h: 26, folded: false },
      { id: "api", label: "API", kind: "part", x: 64, y: 68, w: 70, h: 26, folded: false },
      { id: "db", label: "Database", kind: "part", x: 82, y: 42, w: 70, h: 26, folded: false },
      { id: "cache", label: "Cache", kind: "part", x: 72, y: 37, w: 70, h: 26, folded: false },
      { id: "logs", label: "Logs", kind: "part", x: 30, y: 10, w: 70, h: 26, folded: false },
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
      { source: "ui", target: "api" },
      { source: "api", target: "db" },
      { source: "db", target: "cache" },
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
        // A button on each system folds it and opens it again. Opening pushes
        // its neighbours aside; a node dropped in opens it.
        fold: { field: "folded", edit: edit.hierarchy.fold(), room: "push", drop: "open" },
      },
    }),
    link({ table: "links", stroke: "#20555A", strokeWidth: 1.5 }),
    text({
      fontSize: 11,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        // An open system's name sits above it; a folded one's inside.
        dy: { fn: (d) => (d.kind === "system" && !d.folded ? -d.h / 2 - 8 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

`room` sets what happens around a container as it opens. A folded container takes only its folded box, so `layout.dodge` lets other nodes come close.

- `"push"` (the default): opening it moves those nodes aside, as `layout.dodge` spaces them.
- `"overlap"`: opening it moves nothing. It is drawn over its neighbours until the next change that spaces the nodes.

`drop` sets what happens when you drag a node onto a folded container.

- `"open"` (the default): the container shows open while you hold the node over it, and stays open once you drop it.
- `"stay"`: the node goes inside and the container stays folded, holding one more.

### Example: Overlap and stay

fold: { field: "folded", edit: edit.hierarchy.fold(), room: "overlap", drop: "stay" }

Try: **Click** the **+** on Backend: it opens over Cache. **Drag** Logs onto a folded system: its count goes up and it stays folded.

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
        // A folded system takes these: the size it has when empty.
        w: { type: "quantitative", domain: [0, 600], default: 110 },
        h: { type: "quantitative", domain: [0, 400], default: 34 },
        folded: { type: "boolean" },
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
      { id: "front", label: "Frontend", kind: "system", x: 22, y: 55, w: 120, h: 80, folded: false },
      { id: "back", label: "Backend", kind: "system", x: 72, y: 55, w: 120, h: 80, folded: true },
      { id: "ui", label: "UI", kind: "part", x: 22, y: 68, w: 70, h: 26, folded: false },
      { id: "state", label: "State", kind: "part", x: 22, y: 42, w: 70, h: 26, folded: false },
      { id: "api", label: "API", kind: "part", x: 64, y: 68, w: 70, h: 26, folded: false },
      { id: "db", label: "Database", kind: "part", x: 82, y: 42, w: 70, h: 26, folded: false },
      { id: "cache", label: "Cache", kind: "part", x: 72, y: 37, w: 70, h: 26, folded: false },
      { id: "logs", label: "Logs", kind: "part", x: 30, y: 10, w: 70, h: 26, folded: false },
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
      { source: "ui", target: "api" },
      { source: "api", target: "db" },
      { source: "db", target: "cache" },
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
        // Opening moves nothing; a node dropped in leaves it folded.
        fold: { field: "folded", edit: edit.hierarchy.fold(), room: "overlap", drop: "stay" },
      },
    }),
    link({ table: "links", stroke: "#20555A", strokeWidth: 1.5 }),
    text({
      fontSize: 11,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        // An open system's name sits above it; a folded one's inside.
        dy: { fn: (d) => (d.kind === "system" && !d.folded ? -d.h / 2 - 8 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

On a `composite`, `fold` goes on the glyph's main shape, as `ports` does. To fold from icons or from your own code, see [Hierarchy UI](https://elicitjs.github.io/marks/hierarchy/ui.md).

The fold is a column, so every chart over the [dataset](https://elicitjs.github.io/dataset.md) sees it. [One tree, two drawings](https://elicitjs.github.io/structure.md#two-drawings) folds a node in a chart of boxes and in a chart of links at once.
