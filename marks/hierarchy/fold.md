# Folding

> Source: https://elicitjs.github.io/marks/hierarchy/fold/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A `fold` channel on the node mark draws a folded container as a small box and hides the container’s contents. `edit.hierarchy.fold()` puts a button on each container that folds and opens the container. `room` sets whether an opening container pushes its neighbours aside, and `drop` sets whether a node dropped onto a folded container opens the container.

## API reference

### `fold`

A channel on the mark that draws a hierarchy’s nodes. When the channel reads `true` for a node that holds others, Elicit.js hides the node’s contents, draws the node at its empty size, and draws each link to the contents to the node instead. Folding writes only the `fold` column.

```ts
fold: { field, edit?, room?, drop? }
fold: { fn }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `edit` | `Edit` |   | `edit.hierarchy.fold()` draws a button on every node that holds others. The button folds and opens the node. |
| `room` | `"push" \| "overlap"` | `"push"` | `"push"` moves a node’s neighbours aside when the node opens. `"overlap"` draws the open node over its neighbours. |
| `drop` | `"open" \| "stay"` | `"open"` | `"open"` opens a folded node when you drag another node onto the folded node. `"stay"` puts the dragged node inside and leaves the folded node folded. |

### `edit.hierarchy.fold(options)`

Folds or opens a node that holds others, by writing the column behind the node mark’s `fold` channel. On the `fold` channel, the edit draws a button. In the mark’s `edits`, the edit takes a `click`, `dblclick` or `commit` gesture.

JSON keyword: `edit.hierarchy.fold`

```ts
edit.hierarchy.fold({ name, gesture, when }) → Edit
```

## Folding

When the `fold` channel reads `true` for a container, Elicit.js hides the container’s contents and draws the container at its empty size, the schema `default` of each size column. Links to the hidden nodes are drawn to the folded container. Several links between the same two nodes are drawn as one link, with a count such as `×3` beside the link.

The `fold` channel names a column that holds `true` for a folded node. Declare the column `type: "boolean"`: a boolean column takes `true` or `false`, and a new row starts at `false`. With `edit: edit.hierarchy.fold()` on the channel, Elicit.js draws a button on every node that holds others. `−` folds the node, and `+` opens the node. The number beside `+` counts the nodes hidden inside the folded node, at every depth.

```js
fold: {
  field: "folded",
  edit: edit.hierarchy.fold(),
},
```

Folding writes the `fold` column and no other column. Every other column keeps the node’s open value, so `getData()` reports the same sizes and positions for a folded node and an open node. When you drag a folded container, the hidden contents move with the container, so the contents open where you left the container.

`fn` folds each node by a rule, with no button: `fold: { fn: (d) => d.kind === "archive" }`.

### Example: Systems that fold and open from a button

The fold channel sets field: "folded", edit: edit.hierarchy.fold(), room: "push" and drop: "open".

Try: **Click** the **+** on Backend to open Backend, which pushes Cache aside. **Click** the **−** on Frontend, and Frontend’s links to Backend merge into one. **Drag** Logs onto a folded system, and the system opens to take Logs.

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
        // A folded system takes the `default` of `w`
        // and `h`, the size the system has when empty.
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
      {
        id: "front",
        label: "Frontend",
        kind: "system",
        x: 22,
        y: 55,
        w: 120,
        h: 80,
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
        folded: true,
      },
      {
        id: "ui",
        label: "UI",
        kind: "part",
        x: 22,
        y: 68,
        w: 70,
        h: 26,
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
        folded: false,
      },
      {
        id: "cache",
        label: "Cache",
        kind: "part",
        x: 72,
        y: 37,
        w: 70,
        h: 26,
        folded: false,
      },
      {
        id: "logs",
        label: "Logs",
        kind: "part",
        x: 30,
        y: 10,
        w: 70,
        h: 26,
        folded: false,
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
      { source: "ui", target: "api" },
      { source: "api", target: "db" },
      { source: "db", target: "cache" },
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
        // `edit.hierarchy.fold()` draws a button that
        // folds and opens each system. `room: "push"`
        // moves the neighbours aside when a system
        // opens. `drop: "open"` opens a system when a
        // node is dropped into the system.
        fold: {
          field: "folded",
          edit: edit.hierarchy.fold(),
          room: "push",
          drop: "open",
        },
      },
    }),
    link({
      table: "links",
      stroke: "#20555A",
      strokeWidth: 1.5,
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
        // An open system's name sits above the box, and
        // a folded system's name sits inside the box.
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
mount(chart.dom());
```

`room` sets how a container’s neighbours move when the container opens. A folded container takes up only its folded box, so `layout.dodge` lets other nodes come close to the folded box. `room` defaults to `"push"`.

- `"push"` moves the neighbours aside as the container opens, the way `layout.dodge` spaces nodes.
- `"overlap"` moves no node as the container opens. Elicit.js draws the open container over its neighbours until the next change that spaces the nodes.

`drop` sets what happens when you drag a node onto a folded container. `drop` defaults to `"open"`.

- `"open"` draws the container open while you hold a node over the container, and the container stays open after the drop.
- `"stay"` puts the node inside and leaves the container folded. The count beside `+` goes up by one.

### Example: Systems that open over their neighbours and stay folded on a drop

The fold channel sets field: "folded", edit: edit.hierarchy.fold(), room: "overlap" and drop: "stay".

Try: **Click** the **+** on Backend, and Backend opens over Cache. **Drag** Logs onto a folded system. The system’s count goes up, and the system stays folded.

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
        // A folded system takes the `default` of `w`
        // and `h`, the size the system has when empty.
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
      {
        id: "front",
        label: "Frontend",
        kind: "system",
        x: 22,
        y: 55,
        w: 120,
        h: 80,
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
        folded: true,
      },
      {
        id: "ui",
        label: "UI",
        kind: "part",
        x: 22,
        y: 68,
        w: 70,
        h: 26,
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
        folded: false,
      },
      {
        id: "cache",
        label: "Cache",
        kind: "part",
        x: 72,
        y: 37,
        w: 70,
        h: 26,
        folded: false,
      },
      {
        id: "logs",
        label: "Logs",
        kind: "part",
        x: 30,
        y: 10,
        w: 70,
        h: 26,
        folded: false,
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
      { source: "ui", target: "api" },
      { source: "api", target: "db" },
      { source: "db", target: "cache" },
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
        // `room: "overlap"` moves no node when a system
        // opens. `drop: "stay"` keeps a system folded
        // when a node is dropped into the system.
        fold: {
          field: "folded",
          edit: edit.hierarchy.fold(),
          room: "overlap",
          drop: "stay",
        },
      },
    }),
    link({
      table: "links",
      stroke: "#20555A",
      strokeWidth: 1.5,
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
        // An open system's name sits above the box, and
        // a folded system's name sits inside the box.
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
mount(chart.dom());
```

On a `composite`, the glyph puts `fold` on its main shape, as the glyph does with `ports`. To fold from icons or from your own code, see [Hierarchy UI](https://elicitjs.github.io/marks/hierarchy/ui.md).

The `fold` column belongs to the [dataset](https://elicitjs.github.io/dataset.md), so every chart that draws the dataset draws the same nodes folded. [A tree drawn as boxes and as connectors](https://elicitjs.github.io/structure.md#two-drawings) folds a node in a chart of boxes and in a chart of links at once.
