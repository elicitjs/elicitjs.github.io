# Sets UI

> Source: https://elicitjs.github.io/marks/sets/ui/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`ui.sets()` adds controls from the [UI layer](https://elicitjs.github.io/ui.md) that add and remove memberships, merge and intersect sets, and dissolve a set, with no modifier keys. Attach `ui.sets()` after you create the chart. Each control fires a named edit declared on the spec, so constraints and undo apply to every change a control makes.

## API reference

### `ui.sets()`

A UI preset that you attach with `ui.attach(chart, [ui.sets()])`. Shows membership chips on a hovered or selected item, union, intersect and dissolve buttons on a set, and add and remove menus when two or more items are selected.

No JSON form: this is called in JavaScript.

```ts
ui.sets(options?)
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `string` | `sole sets table` | The sets table to read. |
| `items` | `boolean` | `true` | Shows membership chips on a hovered or selected item. |
| `sets` | `boolean` | `true` | Shows union, intersect and dissolve buttons on a hovered or selected set. |
| `selection` | `boolean` | `true` | Shows the batch bar, which adds or removes the selected items, when two or more items are selected. |
| `reach` | `number` | `20` | The distance in px from the pointer within which a hover control appears for an item or set. |
| `edits` | `{ toggle?, union?, intersect?, remove? }` | `auto` | Names the edit for each control. Without `edits`, `ui.sets()` finds each edit by type. |

## Controls that appear on hover and selection

Attach `ui.sets()` through `ui.attach()`:

```js
ui.attach(chart, [ui.sets()], { motion: true });
```

- **Item chips** appear when you hover or select an item, one chip for each set. `✓` marks a set that the item belongs to, and `+` marks every other set. A click on a chip fires `edit.sets.toggle`.
- **Set buttons** appear at a set’s top-right corner when you hover or select the set: Union (`∪`), Intersect (`∩`) and Dissolve (a trash icon). The Intersect menu disables each set that shares no member with the hovered set.
- **The batch bar** opens at the bottom of the chart when you select two or more items with `edit.select()` or `edit.brushSelect()`. The bar adds every selected item to a set, or removes every selected item from a set, in one commit.

### Example: A sets chart with ui.sets() controls attached

ui.sets() shows membership chips on a hovered item, and union, intersect and dissolve buttons on a hovered set. Selecting two or more items with brushSelect() opens the batch bar.

Try: **Hover** Interviews and click **+ Design**. Interviews joins Design and stays in Research. **Hover** Research, then click `∪` to merge a set into Research, `∩` to extract an intersection, or the trash icon to dissolve Research. **Drag** across empty space to select several items, and the batch bar opens.

```javascript
const chart = Elicit({
  width: 560,
  height: 340,
  margins: {
    top: 28,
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
        label: "Research",
        kind: "set",
        x: 30,
        y: 55,
        w: 160,
        h: 110,
      },
      {
        id: "b",
        label: "Design",
        kind: "set",
        x: 70,
        y: 55,
        w: 160,
        h: 110,
      },
      {
        id: "i1",
        label: "Interviews",
        kind: "item",
        x: 20,
        y: 55,
        w: 86,
        h: 26,
      },
      {
        id: "i2",
        label: "Prototype",
        kind: "item",
        x: 50,
        y: 55,
        w: 86,
        h: 26,
      },
      {
        id: "i3",
        label: "Tokens",
        kind: "item",
        x: 80,
        y: 55,
        w: 86,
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
            label: "Intersection",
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
      cornerRadius: 13,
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
        select(),
        brushSelect(),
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
ui.attach(chart, [ui.sets()], { motion: true });
```

## What the spec declares

Each control in `ui.sets()` finds a named edit on the chart by the edit’s type. When the spec declares no named edit for an action, `ui.sets()` leaves out the action’s control.

| Control | Edit | Mark that takes the edit | | --- | --- | --- | | Item toggle chips & batch bar | `edit.sets.toggle({ name, gesture: "commit" })` | item mark | | Union menu (`∪`) | `edit.sets.union({ name, gesture: "commit" })` | set mark | | Intersect menu (`∩`) | `edit.sets.intersect({ name, gesture: "commit", defaults })` | set mark | | Dissolve button | `edit.remove({ name, gesture: "commit" })` | set mark | | Multi-select batch bar | `edit.select()` / `edit.brushSelect()` | item mark |

To pick each edit by name, pass `edits: { toggle, union, intersect, remove }` to `ui.sets()`. Without `edits`, `ui.sets()` takes the first named edit of each type.
