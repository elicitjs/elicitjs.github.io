# Arranging & labels

> Source: https://elicitjs.github.io/marks/sets/arrange/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`layout.sets.arrange()` groups members that share sets, and moves each non-member out of a set’s container. `avoidOverlap: true` on `plot.text()` moves set titles apart from each other, from item labels and from overlapping borders.

## API reference

### `layout.sets.arrange()`

Places the items of a sets table. Groups members that belong to the same sets, moves each non-member out of a set’s rect or circle, and moves apart overlapping items and sets that share no member.

JSON keyword: `layout.sets.arrange`

```ts
layout.sets.arrange(options?)
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `string` | `sole sets table` | The sets table to read. |
| `where` | `(d, i, rows) => boolean` | `all non-sets` | Returns `true` for the item rows that the layout moves. |
| `gap` | `number` | `8` | Minimum space in px between neighbouring items. |
| `margin` | `number` | `12` | The space in px between a set’s edge and each non-member, and between two sets that share no member. |
| `place` | `"all" \| "new"` | `"all"` | `"all"` may move every item. `"new"` moves only rows that arrive without a position. |

## Clearing false overlaps

A fitted container covers the bounding box of the set’s members. When an item joins a second set across the chart, the second set’s container stretches and can cover items outside the set.

`layout.sets.arrange({ gap, margin })` runs on the seed data and after every commit that changes memberships or moves an item:

- Items that share sets move toward each other.
- Overlapping items move apart until `gap` px separates them.
- Each item that does not belong to a set moves out of the set’s rectangle or circle, to `margin` px past the edge.
- Two sets that share no member move apart until `margin` px separates the containers.
- A drag of a set container moves the set’s members by the same distance, and the layout leaves the moved members where the drag put them.

The layout moves an item only when the move clears an overlap or makes the sets clearly smaller. A drawing with no overlap to clear keeps its positions, so an edit moves the items near the change and leaves the rest. In a crowded plot, some overlaps can remain.

With `place: "new"`, the layout moves only rows that arrive without an `x` or `y` value. Every row that has a position stays where it is.

### Example: Items arranged by membership, with set titles placed in open corners

The seed data places Docs between Frontend and Backend, and Docs belongs to neither set. layout.sets.arrange() moves Docs out of both containers, and avoidOverlap places each set title in an open corner.

Try: **Shift-drag** UI Kit into Security. Security grows to hold UI Kit, and the items outside Security move out of the container. **Drag** Frontend. Frontend’s members move with the container.

```javascript
const chart = Elicit({
  width: 560,
  height: 340,
  margins: {
    top: 24,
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
        id: "s1",
        label: "Frontend",
        kind: "set",
        x: 26,
        y: 60,
        w: 150,
        h: 100,
      },
      {
        id: "s2",
        label: "Backend",
        kind: "set",
        x: 74,
        y: 60,
        w: 150,
        h: 100,
      },
      {
        id: "s3",
        label: "Security",
        kind: "set",
        x: 50,
        y: 24,
        w: 150,
        h: 90,
      },
      {
        id: "n1",
        label: "UI Kit",
        kind: "item",
        x: 20,
        y: 64,
        w: 74,
        h: 26,
      },
      {
        id: "n2",
        label: "Routing",
        kind: "item",
        x: 32,
        y: 50,
        w: 74,
        h: 26,
      },
      {
        id: "n3",
        label: "API",
        kind: "item",
        x: 68,
        y: 64,
        w: 74,
        h: 26,
      },
      {
        id: "n4",
        label: "Auth",
        kind: "item",
        x: 50,
        y: 38,
        w: 74,
        h: 26,
      },
      {
        id: "n5",
        label: "Audit",
        kind: "item",
        x: 50,
        y: 18,
        w: 74,
        h: 26,
      },
      // Docs starts between Frontend and Backend and
      // belongs to neither set, so
      // `layout.sets.arrange()` moves Docs out of both.
      {
        id: "n6",
        label: "Docs",
        kind: "item",
        x: 50,
        y: 60,
        w: 74,
        h: 26,
      },
    ],
    memberships: [
      { set: "s1", member: "n1" },
      { set: "s1", member: "n2" },
      { set: "s2", member: "n3" },
      { set: "s1", member: "n4" },
      { set: "s2", member: "n4" },
      { set: "s3", member: "n4" },
      { set: "s3", member: "n5" },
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
      fillOpacity: 0.13,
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

## Non-overlapping titles

Overlapping containers place their titles along the same top edge or arc, so the titles can collide. Set `avoidOverlap: true` on `plot.text()` to move colliding labels 4 px apart, or set a number for the gap in px. The labels move on screen only, and the rows keep their values:

```js
plot.text({
  avoidOverlap: true,
  fontSize: 11,
  channels: {
    x: { field: "x" },
    y: { field: "y" },
    text: { field: "label" },
    dy: {
      fn: (d) => (d.kind === "set" ? -d.h / 2 + 14 : 0),
    },
  },
});
```

A label centred on its own node stays on the node. A title that `dx` or `dy` offsets to a container’s edge moves to the clearest corner of a rect, or the clearest point on a circle’s arc. The title then moves away from any label that the title still overlaps. [Text](https://elicitjs.github.io/marks/text.md) lists every label option.
