# Hierarchy UI

> Source: https://elicitjs.github.io/marks/hierarchy/ui/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

The [UI layer](https://elicitjs.github.io/ui.md) drives a hierarchy’s edits from icons and a menu. `ui.actions` folds, opens and removes a node from icons beside it, and `ui.contextMenu` adds a node, changes its kind and removes it. Each action fires an edit the spec names, so containment rules and undo apply.

## Fold from icons

To fold from your own controls, put `fold: { field }` on the node mark with no edit, so no button is drawn. Name `edit.hierarchy.fold()` and give it `gesture: "commit"`, which no pointer makes. `ui.actions` then shows it as icons beside a container, and `chart.control("fold", index).fire()` runs it from your code. It runs only on a node that holds others.

```js
edits: [edit.hierarchy.fold({ name: "fold", gesture: "commit" })],
```

On a `composite`, `fold` goes on the glyph’s main shape, as `ports` does.

### Example: Fold from the UI layer

A composite glyph with fold: { field: "folded" } and a named fold edit, driven by ui.actions.

Try: **Hover** a theme and **click** its **−** icon to fold it, then **+** to open it. **Drag** a quote onto a folded theme.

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
        kind: { type: "categorical", domain: ["theme", "quote"] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 120 },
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
    },
  },
  data: {
    nodes: [
      { id: "cost", label: "Cost", kind: "theme", x: 25, y: 55, w: 130, h: 80, folded: false },
      { id: "trust", label: "Trust", kind: "theme", x: 72, y: 55, w: 130, h: 80, folded: false },
      { id: "q1", label: "Too pricey", kind: "quote", x: 25, y: 66, w: 100, h: 26, folded: false },
      { id: "q2", label: "Hidden fees", kind: "quote", x: 25, y: 48, w: 100, h: 26, folded: false },
      { id: "q3", label: "Worth it", kind: "quote", x: 25, y: 30, w: 100, h: 26, folded: false },
      { id: "q4", label: "Who sees it?", kind: "quote", x: 72, y: 62, w: 100, h: 26, folded: false },
      { id: "q5", label: "Felt safe", kind: "quote", x: 72, y: 44, w: 100, h: 26, folded: false },
    ],
    nesting: [
      { child: "q1", parent: "cost" },
      { child: "q2", parent: "cost" },
      { child: "q3", parent: "cost" },
      { child: "q4", parent: "trust" },
      { child: "q5", parent: "trust" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "theme" }),
  ],
  layout: [
    layout.hierarchy.contain({ padding: 14, fit: true }),
    layout.dodge(),
  ],
  marks: [
    composite({
      id: "topic",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        // No edit here, so no button: the icons below fold a theme.
        fold: { field: "folded" },
      },
      parts: [
        rect({
          id: "topic/box",
          cornerRadius: 6,
          stroke: "#46596B",
          edits: [
            move({ channels: ["x", "y"], mode: "relative" }),
            edit.hierarchy.nest(),
            // Run only from outside, by name.
            edit.hierarchy.fold({ name: "fold", gesture: "commit" }),
          ],
          channels: {
            width: { field: "w", scale: null },
            height: { field: "h", scale: null },
            fill: { fn: (d) => (d.kind === "theme" ? "#EDF7F8" : "#EBD6AD") },
          },
        }),
        text({
          id: "topic/label",
          fontSize: 11,
          fill: "#3F7F87",
          channels: {
            text: { field: "label" },
            dy: { fn: (d) => (d.kind === "theme" && !d.folded ? -d.h / 2 - 8 : 0) },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());

ui.attach(chart, [
  ui.actions({
    on: { mark: "topic/box" },
    placement: "top-right",
    items: [
      { edit: "fold", icon: "minus", label: "Fold", show: (v) => !v.datum.folded },
      { edit: "fold", icon: "plus", label: "Open", show: (v) => v.datum.folded },
    ],
  }),
], { motion: true });
```

## A board with its UI

`ui.contextMenu` lists the values of the node mark’s `fill` channel. Right-click empty space to add a node of the chosen kind there, and right-click a node to change its kind or remove it. `ui.actions` puts the fold and remove icons beside a node.

The box and the label are parts of one `composite`, so a right-click on either is on the node. Here `constraints.contain` lets only a theme take a drop: make a quote a theme and you can drop other quotes into it. Removing a theme removes the quotes in it, and one undo brings them back.

### Example: Themes and quotes from a menu

create, remove and fold are named and kept for the UI with gesture: commit. The menu sets kind through fill.

Try: **Right-click** empty space to add a theme, then **drag** a quote into it. **Right-click** a quote to make it a theme. **Hover** a theme and fold it from its icon.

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
        label: { type: "categorical", open: true, default: "New" },
        kind: { type: "categorical", domain: ["theme", "quote"], default: "quote" },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 110 },
        h: { type: "quantitative", domain: [0, 400], default: 28 },
        folded: { type: "boolean" },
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
      { id: "cost", label: "Cost", kind: "theme", x: 26, y: 55, w: 130, h: 80, folded: false },
      { id: "q1", label: "Too pricey", kind: "quote", x: 26, y: 60, w: 110, h: 28, folded: false },
      { id: "q2", label: "Hidden fees", kind: "quote", x: 26, y: 40, w: 110, h: 28, folded: false },
      { id: "q3", label: "Felt safe", kind: "quote", x: 70, y: 70, w: 110, h: 28, folded: false },
      { id: "q4", label: "Who sees it?", kind: "quote", x: 74, y: 40, w: 110, h: 28, folded: false },
    ],
    nesting: [
      { child: "q1", parent: "cost" },
      { child: "q2", parent: "cost" },
    ],
  },
  constraints: [
    constraints.contain({ parent: (d) => d.kind === "theme" }),
  ],
  layout: [
    layout.hierarchy.contain({ padding: { top: 28, right: 12, bottom: 12, left: 12 }, fit: true }),
    layout.dodge(),
  ],
  marks: [
    // Box and label are parts of one glyph, so a right-click on either is on the node.
    composite({
      id: "card",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        fold: { field: "folded" },
      },
      parts: [
        rect({
          id: "card/box",
          cornerRadius: 6,
          stroke: "#46596B",
          edits: [
            move({ channels: ["x", "y"], mode: "relative" }),
            edit.hierarchy.nest(),
            // gesture: "commit" is a gesture no pointer makes, so only the UI fires these.
            create({ name: "add", gesture: "commit" }),
            remove({ name: "delete", gesture: "commit" }),
            edit.hierarchy.fold({ name: "fold", gesture: "commit" }),
          ],
          channels: {
            width: { field: "w", scale: null },
            height: { field: "h", scale: null },
            fill: { field: "kind", scale: { range: ["#EDF7F8", "#EBD6AD"] } },
          },
        }),
        text({
          id: "card/label",
          fontSize: 11,
          fill: "#3F7F87",
          channels: {
            text: { field: "label" },
            dy: { fn: (d) => (d.kind === "theme" && !d.folded ? -d.h / 2 + 14 : 0) },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());

ui.attach(chart, [
  ui.contextMenu({
    items: [
      // On empty space: add a theme or a quote, there.
      { edit: "add", channel: "fill", mark: "card/box", label: "Add a" },
      // On a node: its kind, then Remove.
      { channel: "fill", mark: "card/box", label: "Kind" },
      { separator: true },
      { edit: "delete" },
    ],
  }),
  ui.actions({
    on: { mark: "card/box" },
    placement: "top-right",
    items: [
      { edit: "fold", icon: "minus", label: "Fold", show: (v) => v.datum.kind === "theme" && !v.datum.folded },
      { edit: "fold", icon: "plus", label: "Open", show: (v) => v.datum.folded },
      { edit: "delete", icon: "trash", label: "Remove" },
    ],
  }),
], { motion: true });
```

## What the spec declares

Each action needs one named edit. An action whose edit is missing is left out; an edit that is there with no `name` logs a warning.

| Action | Edit | Where it goes | | --- | --- | --- | | Fold and open icons | `edit.hierarchy.fold({ name, gesture: "commit" })` | the node mark, with `fold: { field }` | | Add a node | `create({ name })` | the node mark | | Remove a node | `remove({ name })` | the node mark | | A node’s kind | none | a categorical `fill` on the node mark; name it with `mark` in the menu entry | | Drag into a container | `edit.hierarchy.nest()` | the node mark, beside `move` |

`gesture: "commit"` on `create` and `remove` keeps them for the UI, so a plain click on the board adds and removes nothing.
