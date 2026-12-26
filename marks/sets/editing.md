# Editing sets

> Source: https://elicitjs.github.io/marks/sets/editing/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

Three drag edits change an item’s memberships: `edit.sets.assign()`, `join()` and `leave()`. Give each one a `when` predicate to pick the edit by modifier key. A drag of a set moves the set’s members and keeps every membership. The commit edits `toggle`, `union`, `intersect`, `difference` and `group` run from `chart.control()` or `ui.sets()`, each as one undo step.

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

### `edit.sets.toggle() · union() · intersect() · difference() · group()`

Commit edits that run from `chart.control()` or `ui.sets()`. `union`, `intersect`, `difference` and `group` write the `nodes` table and the memberships table in one undo step.

JSON keyword: `edit.sets.toggle`, `edit.sets.union`, `edit.sets.intersect`, `edit.sets.difference`, `edit.sets.group`

```ts
edit.sets.toggle({ name?, gesture?, defaults?, table? })
edit.sets.union({ name?, gesture?, table? })
edit.sets.intersect({ name?, gesture?, defaults?, table? })
edit.sets.difference({ name?, gesture?, defaults?, table? })
edit.sets.group({ name?, gesture?, defaults?, table? })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `string` |   | The name that `chart.control(name, index)` and `ui.sets()` call the edit by. |
| `gesture` | `string` | `"commit"` | Defaults to `"commit"`, so the edit runs only from `chart.control()` or `ui.sets()`. |
| `defaults` | `object` | `{}` | Values for the membership rows that `toggle` mints, or for the set node that `intersect`, `difference` or `group` mints. |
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

- `edit.sets.assign()` replaces the item’s memberships with the sets of the containers around the drop point. A drop on empty space removes the item from every set.
- `edit.sets.join()` keeps the item’s memberships and adds the sets of the containers around the drop point.
- `edit.sets.leave()` removes the item from the sets of the containers around the drop point, and keeps the item’s other memberships. A drop on empty space removes the item from every set.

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

## Editing sets inside other sets

A set can be a member of another set. The `memberships` table then holds a row that names the inner set as the member. In the example below, one row puts Platform in Engineering, and every member of Platform belongs to Engineering through Platform.

- A drop into the inner set writes one membership row, for the inner set.
- When the inner set leaves the outer set, the inner set’s members leave the outer set too.
- `edit.sets.leave()` on the outer set also removes the item from every set inside the outer set.

### Example: Moving people in and out of a team inside a department

Platform is a member of Engineering. A drop into Platform writes one memberships row, whose set column names Platform. The button runs edit.sets.toggle() on the Platform set.

Try: **Drag** Kit into Platform. Kit’s one new `memberships` row names Platform. **Click** **Take Platform out of Engineering**. Ada, Lin and Kit leave Engineering with Platform, and Sam stays.

```javascript
const el = Elicit({
  width: 470,
  height: 280,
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
        id: "eng",
        label: "Engineering",
        kind: "set",
        x: 34,
        y: 50,
        w: 260,
        h: 180,
      },
      {
        id: "platform",
        label: "Platform",
        kind: "set",
        x: 27,
        y: 45,
        w: 180,
        h: 70,
      },
      {
        id: "ada",
        label: "Ada",
        kind: "item",
        x: 19,
        y: 45,
        w: 64,
        h: 26,
      },
      {
        id: "lin",
        label: "Lin",
        kind: "item",
        x: 35,
        y: 45,
        w: 64,
        h: 26,
      },
      {
        id: "sam",
        label: "Sam",
        kind: "item",
        x: 27,
        y: 72,
        w: 64,
        h: 26,
      },
      {
        id: "kit",
        label: "Kit",
        kind: "item",
        x: 84,
        y: 50,
        w: 64,
        h: 26,
      },
    ],
    // Platform is a member of Engineering, so Ada and
    // Lin belong to Engineering through Platform.
    memberships: [
      { set: "eng", member: "platform" },
      { set: "eng", member: "sam" },
      { set: "platform", member: "ada" },
      { set: "platform", member: "lin" },
    ],
  },
  constraints: [
    constraints.sets({
      set: (d) => d.kind === "set",
      maxDepth: 2,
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
        edit.sets.toggle({
          name: "nest",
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
mount(el.dom());

const nest = document.createElement("button");
nest.style.cssText =
  "margin-top:8px;padding:4px 10px;font:12px system-ui;cursor:pointer";
// `toggle` on the set mark adds or removes the row that
// puts Platform in Engineering.
nest.onclick = () => {
  const i = el
    .getData()
    .nodes.findIndex((n) => n.id === "platform");
  el.control("nest", i).set({ set: "eng" });
};
const label = () => {
  const inside = el
    .getData()
    .memberships.some((m) => m.member === "platform");
  nest.textContent = inside
    ? "Take Platform out of Engineering"
    : "Put Platform in Engineering";
};
el.on("change", label);
label();
mount(nest);
```

## Adding and dissolving sets

`edit.create()` on a node mark mints a node at the clicked point. In a chart with `layout.sets.contain()`, a node created inside containers joins the sets of the containers around the point, in the same undo step. Of two nested sets, the node joins the inner set. `constraints.sets()` checks the new memberships.

`edit.remove()` on a set node dissolves the set. Elicit.js drops the set’s membership rows. Every member stays in `nodes` and keeps the member’s other memberships. With `constraints.sets({ minSets })`, Elicit.js refuses to dissolve a set when a member would fall below the minimum.

## Running set operations from code

`edit.sets.toggle()`, `edit.sets.union()`, `edit.sets.intersect()`, `edit.sets.difference()` and `edit.sets.group()` default to `gesture: "commit"`, so the five edits run only when `chart.control()` or [Sets UI](https://elicitjs.github.io/marks/sets/ui.md) fires them. Call `chart.control()` from your own buttons. In the example below, the edits take the names `toggleSet`, `merge` and `extract`:

- `chart.control("toggleSet", itemIndex).set({ set: setKey })` adds the item to the set, or removes the item when the item already belongs. Pass `{ set, action: "add" | "remove", members: [i1, i2] }` to add or remove several items in one commit.
- `chart.control("merge", keepSetIndex).set({ with: otherSetKey })` moves every member of the other set into the set at `keepSetIndex`, once each, and removes the other set’s node. Each link that named the other set names the kept set instead. Elicit.js drops a moved link that repeats a link or joins the kept set to itself, when the links table forbids such a link. The union is one undo step.
- `chart.control("extract", setIndex).set({ with: otherSetKey })` mints a set node that holds the members the two sets share (`A ∩ B`), in one undo step. The new node takes the values in `intersect({ defaults })`, and an unset `x` or `y` takes the mean position of the shared members. When the two sets share no members, the edit leaves the dataset unchanged.
- `edit.sets.difference({ name, defaults })` takes the same payload as `intersect()`. The edit mints a set node that holds the members of the set that the other set does not hold (`A ∖ B`). When the two sets share no members, or the other set holds every member, the edit leaves the dataset unchanged.
- `edit.sets.group({ name, defaults })` goes on the item mark. `chart.control(name, itemIndex).perform({ members: [i1, i2] })` mints a set node that holds the listed node rows, in one undo step. Each member keeps the sets that the member belongs to. The new node takes the values in `defaults`, and an unset `x` or `y` takes the mean position of the members.

`intersect()` and `difference()` compare the items that each set holds, including the items inside nested sets.

`chart.control(name, index).accepts()` lists every set key in `domain`. `values` lists the keys that the constraints accept at the time of the call, so your own buttons can disable the rest.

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
