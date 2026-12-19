# Editing sets

> Source: https://elicitjs.github.io/marks/sets/editing/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

Three drag edits change an item’s memberships: `edit.sets.assign()`, `join()` and `leave()`. Give each one a `when` predicate to pick the edit by modifier key. A drag of a set moves the set’s members and keeps every membership. The commit edits `toggle`, `union` and `intersect` run from `chart.control()` or `ui.sets()`, each as one undo step.

## API reference

### `edit.sets.assign() · join() · leave()`

Drag edits that change an item’s memberships on release. Put the three edits on the node mark beside `edit.move({ mode: "relative" })`, and give each one a `when` predicate: a plain drag replaces, `Shift` joins and `Alt` leaves.

JSON keyword: `edit.sets.assign`, `edit.sets.join`, `edit.sets.leave`

```ts
edit.sets.assign({ when?, defaults?, table? })
edit.sets.join({ when?, defaults?, table? })
edit.sets.leave({ when?, table? })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `when` | `predicate` | `always` | The predicate that picks this edit for a drag, such as `edit.when.plain`, `edit.when.shift` or `edit.when.alt`. |
| `defaults` | `object` | `{}` | Values for extra columns on each membership row that `assign` or `join` mints. |
| `table` | `string` | `"sets"` | The sets table to write. `"sets"` stands for the schema’s only sets table. |

### `edit.sets.toggle() · union() · intersect()`

Commit edits that run from `chart.control()` or `ui.sets()`. `union` and `intersect` write the `nodes` table and the memberships table in one undo step.

JSON keyword: `edit.sets.toggle`, `edit.sets.union`, `edit.sets.intersect`

```ts
edit.sets.toggle({ name?, gesture?, defaults?, table? })
edit.sets.union({ name?, gesture?, table? })
edit.sets.intersect({ name?, gesture?, defaults?, table? })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `string` |   | The name that `chart.control(name, index)` and `ui.sets()` call the edit by. |
| `gesture` | `string` | `"commit"` | Defaults to `"commit"`, so the edit runs only from `chart.control()` or `ui.sets()`. |
| `defaults` | `object` | `{}` | Values for the membership rows that `toggle` mints, or for the set node that `intersect` mints. |
| `table` | `string` | `"sets"` | The sets table to write. `"sets"` stands for the schema’s only sets table. If `table` names no table, Elicit.js logs an `unknown-table` warning and the edit changes nothing. |

## Arbitrating drags with when

Put `edit.move({ channels: ["x", "y"], mode: "relative" })` on the item mark beside three sets edits, each with a `when` predicate:

```js
edits: [
  edit.move({
    channels: ["x", "y"],
    mode: "relative",
  }),
  edit.sets.assign({ when: edit.when.plain }),
  edit.sets.join({ when: edit.when.shift }),
  edit.sets.leave({ when: edit.when.alt }),
],
```

- `edit.sets.assign()` replaces the item’s memberships with the sets of every container around the drop point. A drop on empty space removes the item from every set.
- `edit.sets.join()` keeps the item’s memberships and adds the sets of every container around the drop point.
- `edit.sets.leave()` removes the item from the sets of every container around the drop point, and keeps the item’s other memberships. A drop on empty space removes the item from every set.

During the drag, Elicit.js redraws the containers as the drop would leave them, and highlights each container that would receive the item. The edit commits to the dataset on release.

A drag of a set container with `edit.move()` moves the set’s members by the same distance and keeps every membership. Each other fitted set that shares a moved member refits around the member.

### Example: Dragging items to assign, join and leave sets

A plain drag replaces an item's sets. A Shift-drag adds the sets under the drop point, and an Alt-drag removes the item from those sets.

Try: **Drag** Export into the overlap between Quick Win and Strategic. Export joins both sets. **Shift-drag** Caching into Strategic. Caching stays in Quick Win and joins Strategic. **Alt-drag** Search onto Quick Win’s left side. Search leaves Quick Win and stays in Strategic.

```javascript
const chart = Elicit({
  width: 540,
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
        w: {
          type: "quantitative",
          domain: [0, 600],
          default: 130,
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
          default: 76,
        },
      },
      memberships: {
        sets: true,
        fields: {
          set: { type: "set" },
          member: { type: "member" },
        },
      },
    },
  },
  data: {
    nodes: [
      {
        id: "a",
        label: "Quick Win",
        kind: "set",
        x: 30,
        y: 55,
        w: 150,
        h: 100,
      },
      {
        id: "b",
        label: "Strategic",
        kind: "set",
        x: 70,
        y: 55,
        w: 150,
        h: 100,
      },
      {
        id: "i1",
        label: "Caching",
        kind: "item",
        x: 22,
        y: 55,
        w: 78,
        h: 26,
      },
      {
        id: "i2",
        label: "Search",
        kind: "item",
        x: 50,
        y: 55,
        w: 78,
        h: 26,
      },
      {
        id: "i3",
        label: "SSO",
        kind: "item",
        x: 78,
        y: 55,
        w: 78,
        h: 26,
      },
      {
        id: "i4",
        label: "Export",
        kind: "item",
        x: 50,
        y: 15,
        w: 78,
        h: 26,
      },
    ],
    memberships: [
      { set: "a", member: "i1" },
      { set: "a", member: "i2" },
      { set: "b", member: "i2" },
      { set: "b", member: "i3" },
    ],
  },
  constraints: [
    constraints.sets({
      set: (d) => d.kind === "set",
      member: (d) => d.kind === "item",
      maxDepth: 1,
    }),
  ],
  layout: [
    layout.sets.contain({
      padding: {
        top: 28,
        right: 14,
        bottom: 14,
        left: 14,
      },
      fit: true,
    }),
    layout.sets.arrange({
      gap: 10,
      margin: 14,
    }),
  ],
  marks: [
    rect({
      id: "sets",
      where: (d) => d.kind === "set",
      cornerRadius: 10,
      fillOpacity: 0.14,
      strokeWidth: 1.8,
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
        fill: { field: "label" },
        stroke: { field: "label" },
      },
    }),
    rect({
      id: "items",
      where: (d) => d.kind === "item",
      cornerRadius: 12,
      fill: "#FFFFFF",
      stroke: "#46596B",
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        edit.sets.assign({ when: edit.when.plain }),
        edit.sets.join({ when: edit.when.shift }),
        edit.sets.leave({ when: edit.when.alt }),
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
      avoidOverlap: true,
      channels: {
        fill: {
          fn: (d) =>
            d.kind === "set" ? null : "#14283A",
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: {
          fn: (d) =>
            d.kind === "set" ? -d.h / 2 + 14 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Adding and dissolving sets

`edit.create()` on a node mark mints a node at the clicked point. In a chart with `layout.sets.contain()`, a node created inside containers joins the set of every container around the point, in the same undo step. `constraints.sets()` checks the new memberships.

`edit.remove()` on a set node dissolves the set. Elicit.js drops the set’s membership rows. Every member stays in `nodes` and keeps the member’s other memberships.

## Running set operations from code

`edit.sets.toggle()`, `edit.sets.union()` and `edit.sets.intersect()` default to `gesture: "commit"`, so the three edits run only when `chart.control()` or [Sets UI](https://elicitjs.github.io/marks/sets/ui.md) fires them. Call `chart.control()` from your own buttons. In the example below, the edits take the names `toggleSet`, `merge` and `extract`:

- `chart.control("toggleSet", itemIndex).set({ set: setKey })` adds the item to the set, or removes the item when the item already belongs. Pass `{ set, action: "add" | "remove", members: [i1, i2] }` to add or remove several items in one commit.
- `chart.control("merge", keepSetIndex).set({ with: otherSetKey })` moves every member of the other set into the set at `keepSetIndex`, once each, and removes the other set’s node. The union is one undo step.
- `chart.control("extract", setIndex).set({ with: otherSetKey })` mints a set node that holds the members the two sets share (`A ∩ B`), in one undo step. The new node takes the values in `intersect({ defaults })`, and an unset `x` or `y` takes the mean position of the shared members. When the two sets share no members, the edit leaves the dataset unchanged.

### Example: Buttons that run set operations through chart.control()

Each button runs a named commit edit through chart.control(). Undo reverts the nodes table and the memberships table in one step.

Try: **Click** **Extract A ∩ B**. A new set ring appears around Beta, the member that both sets share. **Click** **Union A ∪ B** to merge Set B into Set A. **Click** **Undo** to revert the last operation.

```javascript
const el = Elicit({
  width: 540,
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
          default: "Shared",
        },
        kind: {
          type: "categorical",
          domain: ["set", "item"],
          default: "item",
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
          default: 120,
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
          default: 72,
        },
      },
      memberships: {
        sets: true,
        fields: {
          set: { type: "set" },
          member: { type: "member" },
        },
      },
    },
  },
  data: {
    nodes: [
      {
        id: "a",
        label: "Set A",
        kind: "set",
        x: 30,
        y: 55,
        w: 150,
        h: 100,
      },
      {
        id: "b",
        label: "Set B",
        kind: "set",
        x: 70,
        y: 55,
        w: 150,
        h: 100,
      },
      {
        id: "i1",
        label: "Alpha",
        kind: "item",
        x: 22,
        y: 55,
        w: 72,
        h: 26,
      },
      {
        id: "i2",
        label: "Beta",
        kind: "item",
        x: 50,
        y: 55,
        w: 72,
        h: 26,
      },
      {
        id: "i3",
        label: "Gamma",
        kind: "item",
        x: 78,
        y: 55,
        w: 72,
        h: 26,
      },
    ],
    memberships: [
      { set: "a", member: "i1" },
      { set: "a", member: "i2" },
      { set: "b", member: "i2" },
      { set: "b", member: "i3" },
    ],
  },
  constraints: [
    constraints.sets({
      set: (d) => d.kind === "set",
      member: (d) => d.kind === "item",
      maxDepth: 1,
    }),
  ],
  layout: [
    layout.sets.contain({
      padding: {
        top: 28,
        right: 14,
        bottom: 14,
        left: 14,
      },
      fit: true,
    }),
    layout.sets.arrange({
      gap: 10,
      margin: 14,
    }),
  ],
  marks: [
    rect({
      id: "sets",
      where: (d) => d.kind === "set",
      cornerRadius: 10,
      fillOpacity: 0.14,
      strokeWidth: 1.8,
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        edit.remove({
          name: "dissolve",
          gesture: "commit",
        }),
        edit.sets.union({
          name: "merge",
          gesture: "commit",
        }),
        edit.sets.intersect({
          name: "extract",
          gesture: "commit",
          defaults: {
            kind: "set",
            label: "A ∩ B",
            w: 110,
            h: 68,
          },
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
        fill: { field: "label" },
        stroke: { field: "label" },
      },
    }),
    rect({
      id: "items",
      where: (d) => d.kind === "item",
      cornerRadius: 12,
      fill: "#FFFFFF",
      stroke: "#46596B",
      edits: [
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        edit.sets.assign({ when: edit.when.plain }),
        edit.sets.join({ when: edit.when.shift }),
        edit.sets.leave({ when: edit.when.alt }),
        edit.sets.toggle({
          name: "toggleSet",
          gesture: "commit",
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
      avoidOverlap: true,
      channels: {
        fill: {
          fn: (d) =>
            d.kind === "set" ? null : "#14283A",
        },
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        dy: {
          fn: (d) =>
            d.kind === "set" ? -d.h / 2 + 14 : 0,
        },
      },
    }),
  ],
});
mount(el.dom());

const idx = (id) =>
  el.getData().nodes.findIndex((n) => n.id === id);
const button = (label, run) => {
  const b = document.createElement("button");
  b.textContent = label;
  b.style.cssText =
    "padding:4px 10px;font:12px system-ui;cursor:pointer";
  b.onclick = run;
  return b;
};
const row = document.createElement("div");
row.style.cssText =
  "display:flex;gap:6px;flex-wrap:wrap;margin-top:8px";
row.append(
  button("Toggle Alpha in Set B", () => {
    const i = idx("i1");
    if (i >= 0)
      el.control("toggleSet", i).set({ set: "b" });
  }),
  button("Extract A ∩ B", () => {
    const i = idx("a");
    if (i >= 0)
      el.control("extract", i).set({ with: "b" });
  }),
  button("Union A ∪ B", () => {
    const i = idx("a");
    if (i >= 0)
      el.control("merge", i).set({ with: "b" });
  }),
  button("Dissolve Set A", () => {
    const i = idx("a");
    if (i >= 0) el.control("dissolve", i).fire();
  }),
  button("Undo", () => el.undo()),
);
mount(row);
```
