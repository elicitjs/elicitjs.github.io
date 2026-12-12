# Editing a hierarchy

> Source: https://elicitjs.github.io/marks/hierarchy/editing/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`edit.hierarchy.nest()` drops a node into a container or out of one, and `move` carries a container with its contents. `create` adds a node to the container it is made in, and `remove` takes a container with its contents. Containment is stored as rows, so `getData()` and `setData` read and write it like any other data.

## API reference

### `edit.hierarchy.nest(options)`

Drop a node into the container under the pointer, or out of one. Put it on the mark you drag, beside a `move`.

JSON keyword: `edit.hierarchy.nest`

```ts
edit.hierarchy.nest({ defaults, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `defaults` | `object` | `{}` | Values for any further columns of the nesting row it writes. |

## Dragging in and out

Put `edit.hierarchy.nest()` on the mark you drag, beside `move({ mode: "relative" })`. The move carries the node. On release, the node joins the innermost container under the pointer. Released over no container, it leaves the one it was in.

While you drag, the chart shows what a release would do. The container the node would join is outlined and grows to hold it. The container it came from keeps its size while the pointer is inside it, and shrinks once the pointer leaves. Other nodes move out of the way when `layout.dodge()` or a slot layout is active. The data changes on release. Style the outline with the `target` state of `effects`.

A container stays where it is when you drag a node past it or out of it. Released against a container's edge, the node you dropped moves clear of it when `layout.dodge()` is active.

The layout eases to its new place. Nodes make room first and a container resizes after them. The node you drag stays on the pointer. Set the time with `motion: { duration }` on the spec, in milliseconds, or `motion: false` to draw each change at once. Motion is off when the reader's system asks for reduced motion.

The same `move` moves a container, and its contents travel with it.

Rules about which nodes may go where, maximum depth, or how many children a container may hold belong in `constraints.contain(...)` (or `constraints.custom` on `table: "nesting"`). A drop a rule refuses shows no outline and leaves the data unchanged.

### Example: A limit on each container

constraints.contain({ parent, child, maxChildren: 3 }) — three tasks per phase.

Try: **Drag** Review into Phase 1: it is full, so nothing lights up. **Drag** it into Phase 2 instead.

```javascript
const chart = Elicit({
  width: 520, height: 340,
  margins: { top: 20, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        kind: { type: "categorical", domain: ["phase", "task"] },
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
      { id: "p1", label: "Phase 1 (max 3)", kind: "phase", x: 25, y: 58, w: 130, h: 80 },
      { id: "p2", label: "Phase 2 (max 3)", kind: "phase", x: 75, y: 58, w: 130, h: 80 },
      { id: "t1", label: "Scope", kind: "task", x: 18, y: 68, w: 70, h: 26 },
      { id: "t2", label: "Budget", kind: "task", x: 32, y: 56, w: 70, h: 26 },
      { id: "t3", label: "Hire", kind: "task", x: 20, y: 44, w: 70, h: 26 },
      { id: "t4", label: "Launch", kind: "task", x: 75, y: 58, w: 70, h: 26 },
      { id: "t5", label: "Review", kind: "task", x: 50, y: 12, w: 70, h: 26 },
    ],
    nesting: [
      { child: "t1", parent: "p1" },
      { child: "t2", parent: "p1" },
      { child: "t3", parent: "p1" },
      { child: "t4", parent: "p2" },
    ],
  },
  constraints: [
    // Only phases hold tasks, and each phase holds at most three.
    constraints.contain({
      parent: (d) => d.kind === "phase",
      child: (d) => d.kind === "task",
      maxChildren: 3,
    }),
  ],
  layout: [
    layout.hierarchy.contain({ padding: 12, fit: true }),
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
        fill: { fn: (d) => (d.kind === "phase" ? "#F9EEEC" : "#F6D5CB") },
      },
    }),
    text({
      fontSize: 11,
      fill: "#C0563A",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: { fn: (d) => (d.kind === "phase" ? -d.h / 2 - 8 : 0) },
      },
    }),
  ],
});
mount(chart.dom());
```

## Adding and removing nodes

`create` on a node mark mints a node at a point. In a chart that draws containers, a point inside a container puts the new node in it, in the same undo step. The node lands as a drop there would: in the innermost container under the point that `constraints.contain` lets hold it. In an arranged container it takes the slot at that point, so a point at the foot of a column adds it last. A node no container there may hold is made at the top level.

This holds however the `create` fires: a click, [`chart.control(name).emit({ type: "commit", x, y })`](https://elicitjs.github.io/editing/external-controls.md#how), or an icon or menu row of the [UI layer](https://elicitjs.github.io/marks/hierarchy/ui.md).

`remove` on a node removes everything inside it, at every depth, with the nesting rows and the links that name them. It is one undo step, and constraints judge the whole removal. A [locked](https://elicitjs.github.io/editing/existence.md#seed) node inside refuses it: nothing is removed, and the console logs a warning.

`remove({ children: "keep" })` keeps what the node holds instead. Its children move up to its parent and take its place there, or become top-level nodes when it has none. The links of the removed node go with it. It is one undo step, and the nesting table's constraints and lock judge the move: if they refuse it, nothing is removed.

## Reading and setting from outside

Containment is stored as rows, so your code reads and writes it like any other data. `getData()` returns the nesting rows and each container's fitted size.

`setData` takes the same shape. Change the nesting rows and every container re-fits. A node sent with no `x` and `y` is placed inside the container it joins, clear of the nodes already there. In an arranged container it takes the last slot.

```js
const data = chart.getData();
chart.setData({ ...data, nesting: [...data.nesting, { child: "n4", parent: "g2" }] });
```

### Example: Set from outside

Each button calls setData with new nesting rows; no sizes are sent.

Try: **Click** the buttons, then **drag** a note. Both write the same tables.

```javascript
const el = Elicit({
  width: 520, height: 320,
  margins: { top: 20, right: 16, bottom: 16, left: 16 },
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
      { id: "g1", label: "Group A", kind: "group", x: 25, y: 55, w: 130, h: 80 },
      { id: "g2", label: "Group B", kind: "group", x: 75, y: 55, w: 130, h: 80 },
      { id: "n1", label: "One", kind: "note", x: 20, y: 62, w: 70, h: 26 },
      { id: "n2", label: "Two", kind: "note", x: 30, y: 46, w: 70, h: 26 },
    ],
    nesting: [
      { child: "n1", parent: "g1" },
      { child: "n2", parent: "g1" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "group" }),
  ],
  layout: [
    layout.hierarchy.contain({ padding: 12, fit: true }),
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
        fill: { fn: (d) => (d.kind === "group" ? "#EDF7F8" : "#C2DEBA") },
      },
    }),
    text({
      fontSize: 11,
      fill: "#3F7F87",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: { fn: (d) => (d.kind === "group" ? -d.h / 2 - 8 : 0) },
      },
    }),
  ],
});
mount(el.dom());

// What a program (or a model) does: read the tables, write them back.
const button = (label, run) => {
  const b = document.createElement("button");
  b.textContent = label;
  b.style.cssText = "margin: 0 6px 8px 0; padding: 4px 10px; font: 12px system-ui; cursor: pointer;";
  b.onclick = run;
  return b;
};
const toolbar = document.createElement("div");
let minted = 0;
toolbar.append(
  // Re-parent by rewriting the nesting rows. No sizes or positions are sent.
  button("Move everything to Group B", () => {
    const data = el.getData();
    el.setData({
      ...data,
      nesting: data.nodes.filter((d) => d.kind === "note").map((d) => ({ child: d.id, parent: "g2" })),
    });
  }),
  // A new node with no x/y: it is placed inside the group it joins.
  button("Add a note to Group A", () => {
    const data = el.getData();
    const id = "new" + ++minted;
    el.setData({
      nodes: [...data.nodes, { id, label: "Added " + minted, kind: "note", x: null, y: null, w: 70, h: 26 }],
      nesting: [...data.nesting, { child: id, parent: "g1" }],
    });
  }),
  button("Ungroup all", () => el.setData({ ...el.getData(), nesting: [] })),
);
if (el.dom().parentNode) el.dom().parentNode.insertBefore(toolbar, el.dom());
```
