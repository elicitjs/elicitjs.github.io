# Containers & shapes

> Source: https://elicitjs.github.io/marks/sets/containers/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`layout.sets.contain()` draws each set as a rectangle, circle or ellipse that grows around the set’s members. Elicit.js draws nested sets, and sets with the same members, as concentric rings. `constraints.sets()` decides which nodes may act as sets or members, and checks limits on counts, disjoint sets and subsets.

## API reference

### `constraints.sets()`

Checks membership rules on a `sets: true` table, on every edit and every `ds.set` call. The rules read rows only. Elicit.js keeps a seed row that breaks a rule and names the row once. Elicit.js refuses an edit only when the edit adds a new violation.

JSON keyword: `constraints.sets`

```ts
constraints.sets(options?)
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `string` | `"sets"` | Names the sets table. `"sets"` stands for the schema’s only sets table. |
| `set` | `(d, i, rows) => boolean` | `any node` | Returns `true` for a node row that may hold members. |
| `member` | `(d, i, rows) => boolean` | `any node` | Returns `true` for a node row that may belong to a set. |
| `maxSets` | `number` | `∞` | The most sets one member may belong to directly. `1` keeps the sets disjoint. |
| `minSets` | `number` | `0` | The fewest sets an eligible member must belong to directly. `1` puts every eligible member in at least one set. |
| `maxMembers` | `number` | `∞` | The most direct members one set may hold. |
| `minMembers` | `number` | `0` | The fewest direct members one set must hold. |
| `maxDepth` | `number` | `∞` | The most levels of containment. `1` keeps sets one level deep. |
| `disjoint` | `(setA, setB) => boolean` | `none` | Returns `true` for any pair of set rows that may not share a member, including a member inside a nested set. |
| `subset` | `(sub, sup) => boolean` | `none` | Returns `true` when every member of `sub` must also belong to `sup`, directly or through a nested set. |

### `layout.sets.contain()`

Draws a `sets: true` table as overlapping containers. Fits each rect, circle or ellipse around the set’s members, draws subsets and sets with the same members as concentric rings, and moves the members of a set that moves.

JSON keyword: `layout.sets.contain`

```ts
layout.sets.contain(options?)
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `table` | `string` | `sole sets table` | The sets table to read. |
| `where` | `(d, i, rows) => boolean` | `all sets` | Returns `true` for the set rows that take this `padding` and `fit`. |
| `padding` | `number \| Sides` | `10` | The space in px between a container’s edge and the container’s members. |
| `fit` | `boolean \| "x" \| "y"` | `true` | `true` fits each container’s width and height to the members, `"x"` fits the width, and `"y"` fits the height. `false` keeps the container’s size and holds the members inside its walls. |

## Fitted containers and shapes

`layout.sets.contain({ padding, fit })` fits the size channels that the container mark encodes:

- On a rect, `width` and `height`, or `x1`, `x2`, `y1` and `y2`.
- On a circle drawn by `plot.point`, `size`.
- On an ellipse, `rx` and `ry`.

`fit` defaults to `true`, so each container grows and shrinks as members join or leave.

Declare a schema `default` on every fitted size column. When a set loses its last member, the set’s size columns return to their schema `default`. Without a `default`, the container shrinks to its padding and Elicit.js logs a warning.

A drop tests each container’s drawn outline. An item dropped in the corner of a circle’s bounding box, outside the arc, stays out of the circle’s set.

### Example: Circular set containers

A point() mark with a size channel draws each set as a circle. Fitting, arrangement and drop tests all use the circle's outline.

Try: **Drag** Cleanup into the overlap between Urgent and Important. Cleanup joins both sets. **Shift-drag** Bug into Important. Both circles grow around Bug.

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
        r: {
          type: "quantitative",
          domain: [0, 300],
          default: 64,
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
        label: "Urgent",
        kind: "set",
        x: 35,
        y: 55,
        r: 80,
      },
      {
        id: "b",
        label: "Important",
        kind: "set",
        x: 65,
        y: 55,
        r: 80,
      },
      {
        id: "t1",
        label: "Bug",
        kind: "item",
        x: 26,
        y: 55,
        r: 16,
      },
      {
        id: "t2",
        label: "Launch",
        kind: "item",
        x: 50,
        y: 55,
        r: 16,
      },
      {
        id: "t3",
        label: "Roadmap",
        kind: "item",
        x: 74,
        y: 55,
        r: 16,
      },
      {
        id: "t4",
        label: "Cleanup",
        kind: "item",
        x: 50,
        y: 15,
        r: 16,
      },
    ],
    memberships: [
      { set: "a", member: "t1" },
      { set: "a", member: "t2" },
      { set: "b", member: "t2" },
      { set: "b", member: "t3" },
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
      padding: 18,
      fit: true,
    }),
    layout.sets.arrange({
      gap: 12,
      margin: 14,
    }),
  ],
  marks: [
    point({
      id: "circles",
      where: (d) => d.kind === "set",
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
        size: {
          field: "r",
          scale: null,
        },
        fill: { field: "label" },
        stroke: { field: "label" },
      },
    }),
    point({
      id: "dots",
      where: (d) => d.kind === "item",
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
        size: {
          field: "r",
          scale: null,
        },
      },
    }),
    text({
      fontSize: 10.5,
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
          fn: (d) => (d.kind === "set" ? -d.r - 8 : 0),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Subsets and coincident sets

When one set’s members form a subset of another set’s members, or two sets hold the same members, both sets would fit the same box and one container would hide the other.

`layout.sets.contain()` fits the sets with fewer members first. A superset, or a set with the same members as a set already fitted, then fits as a ring outside that set. Elicit.js draws each outer set beneath the sets inside it, and draws items above every container. Every set keeps a visible border and title, and you can drag each container.

### Example: Three sets drawn as concentric rings

Core Team and On-Call hold the same two members. Product Launch holds those two members and Sam.

Try: **Drag** any of the three containers. The container’s members move with the container. **Shift-drag** Sam into On-Call. On-Call grows to hold the same members as Product Launch, and the two sets keep separate rings.

```javascript
const chart = Elicit({
  width: 520,
  height: 320,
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
        id: "core",
        label: "Core Team",
        kind: "set",
        x: 42,
        y: 52,
        w: 140,
        h: 80,
      },
      {
        id: "all",
        label: "Product Launch",
        kind: "set",
        x: 50,
        y: 52,
        w: 200,
        h: 120,
      },
      {
        id: "same",
        label: "On-Call",
        kind: "set",
        x: 42,
        y: 52,
        w: 140,
        h: 80,
      },
      {
        id: "p1",
        label: "Ada",
        kind: "item",
        x: 34,
        y: 52,
        w: 68,
        h: 24,
      },
      {
        id: "p2",
        label: "Lin",
        kind: "item",
        x: 52,
        y: 52,
        w: 68,
        h: 24,
      },
      {
        id: "p3",
        label: "Sam",
        kind: "item",
        x: 74,
        y: 52,
        w: 68,
        h: 24,
      },
    ],
    memberships: [
      // Core Team and On-Call hold the same members.
      // Product Launch holds those members and Sam.
      { set: "core", member: "p1" },
      { set: "core", member: "p2" },
      { set: "same", member: "p1" },
      { set: "same", member: "p2" },
      { set: "all", member: "p1" },
      { set: "all", member: "p2" },
      { set: "all", member: "p3" },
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
        top: 26,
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
      fillOpacity: 0.12,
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
            d.kind === "set" ? -d.h / 2 + 13 : 0,
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Membership rules

`constraints.sets()` checks membership rules on every edit and every `ds.set` call. The rules read the rows only, never pixels. Elicit.js keeps a seed row that breaks a rule and reports the row once. Elicit.js refuses an edit only when the edit adds a new violation.

- `set` and `member` decide which node rows may act as sets and which may act as members.
- `maxSets` and `minSets` set the most and the fewest sets a member may belong to directly. A set that holds the member through a nested set does not count. `maxSets: 1` keeps the sets disjoint, and `minSets: 1` puts every member in at least one set.
- `maxMembers` and `minMembers` set the most and the fewest direct members a set may hold.
- `maxDepth` sets the most levels of containment. `maxDepth: 1` keeps sets one level deep.
- `disjoint(setA, setB)` returns `true` for two sets that may share no member, including a member inside a nested set.
- `subset(sub, sup)` returns `true` when every member of `sub` must also belong to `sup`, directly or through a nested set.

When a rule refuses a drop, Elicit.js highlights no container and leaves the memberships unchanged. A `move` edit on the item’s mark still writes the item’s new position.

### Example: Rules that keep two sets disjoint and limit how many sets an item joins

minSets: 1 and maxSets: 2 keep each item in one or two sets. disjoint returns true for High Risk and Low Risk, so no item belongs to both.

Try: **Shift-drag** Auth into Low Risk. Elicit.js refuses the drop, because High Risk and Low Risk are disjoint. **Shift-drag** Auth into Needs Review, and Auth joins a second set. **Drag** Docs onto empty space. `minSets: 1` refuses the drop.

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
        id: "high",
        label: "High Risk",
        kind: "set",
        x: 22,
        y: 55,
        w: 130,
        h: 100,
      },
      {
        id: "review",
        label: "Needs Review",
        kind: "set",
        x: 50,
        y: 55,
        w: 130,
        h: 100,
      },
      {
        id: "low",
        label: "Low Risk",
        kind: "set",
        x: 78,
        y: 55,
        w: 130,
        h: 100,
      },
      {
        id: "a",
        label: "Auth",
        kind: "item",
        x: 22,
        y: 55,
        w: 72,
        h: 26,
      },
      {
        id: "b",
        label: "Billing",
        kind: "item",
        x: 50,
        y: 55,
        w: 72,
        h: 26,
      },
      {
        id: "c",
        label: "Docs",
        kind: "item",
        x: 78,
        y: 55,
        w: 72,
        h: 26,
      },
    ],
    memberships: [
      { set: "high", member: "a" },
      { set: "review", member: "b" },
      { set: "low", member: "c" },
    ],
  },
  constraints: [
    constraints.sets({
      set: (d) => d.kind === "set",
      member: (d) => d.kind === "item",
      maxDepth: 1,
      minSets: 1,
      maxSets: 2,
      // `disjoint` keeps any item from belonging to
      // both High Risk and Low Risk.
      disjoint: (a, b) =>
        a.id === "high" && b.id === "low",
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
