# Editing a hierarchy

> Source: https://elicitjs.github.io/marks/hierarchy/editing/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`edit.hierarchy.nest()` moves a dragged node into a container or out of one on release, and `move` drags a container together with its contents. `create` adds a node inside the container at the point where the node is made, and `remove` removes a container together with its contents. The nesting table stores containment as rows, so `getData()` and `setData` read and write containment like any other table.

## API reference

### `edit.hierarchy.nest(options)`

Moves a dragged node, on release, into the container under the pointer or out of its container. Put `edit.hierarchy.nest()` on the mark you drag, beside a `move`.

JSON keyword: `edit.hierarchy.nest`

```ts
edit.hierarchy.nest({ defaults, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `defaults` | `object` | `{}` | Sets values for the further columns of each nesting row that the edit writes. |

## Dragging nodes into and out of containers

Put `edit.hierarchy.nest()` on the mark you drag, beside `move({ mode: "relative" })`. The `move` edit carries the node. On release, the node joins the innermost container under the pointer that may hold the node. A node released over no container leaves its container and moves to the top level.

During a drag, the chart previews the release. Elicit.js outlines the container that the node would join, and grows that container to hold the node. The node’s old container keeps its size while the pointer is inside the old container, and shrinks once the pointer leaves. With `layout.dodge()` or a slot layout, other nodes move out of the way. The data changes on release. Style the outline with the `target` state of `effects`. With an absolute `move`, the release still nests the node, and the chart draws no preview.

A container keeps its place when you drag a node past the container or out of the container. With `layout.dodge()`, a node released against a container’s edge moves clear of the container.

Elicit.js eases each layout change. Nodes make room first, and a container resizes after the nodes. The node you drag stays on the pointer. Set the duration in milliseconds with `motion: { duration }` on the spec, or set `motion: false` to draw each change at once. `duration` defaults to 220. Elicit.js turns motion off when the reader’s system asks for reduced motion.

The same `move` edit drags a container, and the container’s contents move with the container.

Set which nodes may go where, the maximum depth and the most children a container may hold with `constraints.contain(...)`, or with `constraints.custom` on `table: "nesting"`. When a rule refuses a drop, Elicit.js draws no outline and leaves the data unchanged.

### Example: Phases that each hold at most three tasks

constraints.contain({ parent, child, maxChildren: 3 }) lets only phases hold tasks, and lets each phase hold at most three tasks.

Try: **Drag** Review into Phase 1. Phase 1 already holds three tasks, so no outline appears. **Drag** Review into Phase 2 instead.

```javascript
const chart = Elicit({
  width: 520,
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
          domain: ["phase", "task"],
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
        id: "p1",
        label: "Phase 1 (max 3)",
        kind: "phase",
        x: 25,
        y: 58,
        w: 130,
        h: 80,
      },
      {
        id: "p2",
        label: "Phase 2 (max 3)",
        kind: "phase",
        x: 75,
        y: 58,
        w: 130,
        h: 80,
      },
      {
        id: "t1",
        label: "Scope",
        kind: "task",
        x: 18,
        y: 68,
        w: 70,
        h: 26,
      },
      {
        id: "t2",
        label: "Budget",
        kind: "task",
        x: 32,
        y: 56,
        w: 70,
        h: 26,
      },
      {
        id: "t3",
        label: "Hire",
        kind: "task",
        x: 20,
        y: 44,
        w: 70,
        h: 26,
      },
      {
        id: "t4",
        label: "Launch",
        kind: "task",
        x: 75,
        y: 58,
        w: 70,
        h: 26,
      },
      {
        id: "t5",
        label: "Review",
        kind: "task",
        x: 50,
        y: 12,
        w: 70,
        h: 26,
      },
    ],
    nesting: [
      { child: "t1", parent: "p1" },
      { child: "t2", parent: "p1" },
      { child: "t3", parent: "p1" },
      { child: "t4", parent: "p2" },
    ],
  },
  constraints: [
    // Only phases hold tasks, and each phase holds at
    // most three.
    constraints.contain({
      parent: (d) => d.kind === "phase",
      child: (d) => d.kind === "task",
      maxChildren: 3,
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
            d.kind === "phase" ? "#F9EEEC" : "#F6D5CB",
        },
      },
    }),
    text({
      fontSize: 11,
      channels: {
        fill: {
          fn: (d) =>
            d.kind === "phase" ? null : "#14283A",
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: {
          fn: (d) =>
            d.kind === "phase" ? -d.h / 2 - 8 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Adding and removing nodes

`create` on a node mark mints a node at a point. In a chart that draws containers, a point inside a container puts the new node in that container, in the same undo step. The new node joins the container that a drop at the point would join: the innermost container under the point that `constraints.contain` lets hold the node. In an arranged container, the new node takes the slot at the point, so a point at the foot of a column adds the node last. When no container at the point may hold the new node, Elicit.js makes the node at the top level.

The same placement applies however the `create` fires: a click, [`chart.control(name).emit({ type: "commit", x, y })`](https://elicitjs.github.io/editing/external-controls.md#how), or an icon or menu row of the [UI layer](https://elicitjs.github.io/marks/hierarchy/ui.md).

`remove` on a node removes every node inside the removed node, at every depth, with the nesting rows and the links that name those nodes. Elicit.js records the removal as one undo step, and the constraints check the whole removal. When a node inside is [locked](https://elicitjs.github.io/editing/existence.md#seed), Elicit.js removes nothing and logs a warning.

`remove({ children: "keep" })` keeps the removed node’s contents. The removed node’s children move up to the removed node’s parent and take the removed node’s place there. When the removed node has no parent, the children become top-level nodes. Elicit.js removes the links of the removed node with the node. Elicit.js records the removal as one undo step, and the nesting table’s constraints and lock check the move. If the constraints or the lock refuse the move, nothing is removed.

## Reading and setting containment from code

The nesting table stores containment as rows, so your code reads and writes containment like any other table. `getData()` returns the nesting rows and each container’s fitted size.

`setData` takes the same shape that `getData()` returns. When you change the nesting rows, every container re-fits. Elicit.js places a node sent with no `x` and `y` inside the container that the node joins, clear of the nodes already there. In an arranged container, the node takes the last slot.

```js
const data = chart.getData();
chart.setData({
  ...data,
  nesting: [
    ...data.nesting,
    { child: "n4", parent: "g2" },
  ],
});
```

### Example: Buttons that rewrite the nesting rows with setData

Each button calls setData with new rows and sends no container sizes. The groups re-fit round their new contents.

Try: **Click** a button, then **drag** a note. The buttons and the drag write the same tables.

```javascript
const el = Elicit({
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
        label: "Group A",
        kind: "group",
        x: 25,
        y: 55,
        w: 130,
        h: 80,
      },
      {
        id: "g2",
        label: "Group B",
        kind: "group",
        x: 75,
        y: 55,
        w: 130,
        h: 80,
      },
      {
        id: "n1",
        label: "One",
        kind: "note",
        x: 20,
        y: 62,
        w: 70,
        h: 26,
      },
      {
        id: "n2",
        label: "Two",
        kind: "note",
        x: 30,
        y: 46,
        w: 70,
        h: 26,
      },
    ],
    nesting: [
      { child: "n1", parent: "g1" },
      { child: "n2", parent: "g1" },
    ],
  },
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
            d.kind === "group" ? "#EDF7F8" : "#C2DEBA",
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
        dy: {
          fn: (d) =>
            d.kind === "group" ? -d.h / 2 - 8 : 0,
        },
      },
    }),
  ],
});
mount(el.dom());

// A program or a model edits the chart this way: it
// reads the tables with `getData()` and writes them
// back with `setData`.
const button = (label, run) => {
  const b = document.createElement("button");
  b.textContent = label;
  b.style.cssText =
    "margin: 0 6px 8px 0; padding: 4px 10px; font: 12px system-ui; cursor: pointer;";
  b.onclick = run;
  return b;
};
const toolbar = document.createElement("div");
let minted = 0;
toolbar.append(
  // This button moves every note to Group B by
  // rewriting the nesting rows. The button sends no
  // sizes or positions.
  button("Move everything to Group B", () => {
    const data = el.getData();
    el.setData({
      ...data,
      nesting: data.nodes
        .filter((d) => d.kind === "note")
        .map((d) => ({
          child: d.id,
          parent: "g2",
        })),
    });
  }),
  // The new node has no `x` or `y`, so Elicit.js places
  // the node inside the group that it joins.
  button("Add a note to Group A", () => {
    const data = el.getData();
    const id = "new" + ++minted;
    el.setData({
      nodes: [
        ...data.nodes,
        {
          id,
          label: "Added " + minted,
          kind: "note",
          x: null,
          y: null,
          w: 70,
          h: 26,
        },
      ],
      nesting: [
        ...data.nesting,
        { child: id, parent: "g1" },
      ],
    });
  }),
  button("Ungroup all", () =>
    el.setData({
      ...el.getData(),
      nesting: [],
    }),
  ),
);
if (el.dom().parentNode)
  el.dom().parentNode.insertBefore(toolbar, el.dom());
```
