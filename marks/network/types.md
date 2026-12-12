# Network types

> Source: https://elicitjs.github.io/marks/network/types/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A links table states facts about its links: `directed`, `multi`, `selfLoops` and `tree`. Together they give the usual kinds of network, from a graph to a multidigraph to a tree. The edits that build the topology add only the links the facts allow.

## Kinds of network

A links table states facts about its links as keys beside `fields`. Three of them say what its pairs mean, and a fourth, `tree`, says what the links form together:

```js
tables: {
  nodes: { fields: { … } },
  links: {
    directed: true,
    multi: true,
    selfLoops: true,
    fields: { source: { type: "source" }, target: { type: "target" } },
  },
}
```

`directed` and `multi` together give the four usual kinds of network:

| kind | `directed` | `multi` | one pair may have |
| --- | --- | --- | --- |
| graph | `false` | — | one link |
| digraph | `true` | — | one link each way |
| multigraph | `false` | `true` | any number of links |
| multidigraph | `true` | `true` | any number, either way |

`selfLoops: true` adds links from a node to itself to any of the four. See [Parallel links and loops](#multi). `tree: true` makes the links a tree; see [A tree](#tree).

The facts hold for every edit. `connect` and `rewire` add only the links a table’s facts allow, and a row from `data` or `setData` that breaks one logs a warning.

## A graph

`directed: false` treats a pair as unordered: `b → a` is the same link as `a → b`, so `connect` refuses it once `a → b` exists. Links draw without arrowheads, and `edit.network.reverse` leaves a row unchanged and logs a warning.

### Example: Who knows whom

directed: false — a tie has no direction, and a pair holds one tie.

Try: **Shift-drag** from Ana to Eli to add a tie. **Shift-drag** from Ben back to Ana: they already share a tie, so nothing is added. **Alt-click** a tie to remove it.

```javascript
const chart = Elicit({
  width: 460, height: 280,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        name: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
      },
      // A graph: a tie has no direction, and a pair holds one tie.
      ties: {
        directed: false,
        fields: {
          a: { type: "source" },
          b: { type: "target" },
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "ana", name: "Ana", x: 18, y: 70 },
      { id: "ben", name: "Ben", x: 50, y: 82 },
      { id: "cleo", name: "Cleo", x: 82, y: 66 },
      { id: "dev", name: "Dev", x: 34, y: 22 },
      { id: "eli", name: "Eli", x: 70, y: 20 },
    ],
    ties: [
      { a: "ana", b: "ben" },
      { a: "ben", b: "cleo" },
      { a: "dev", b: "ana" },
    ],
  },
  marks: [
    link({ inset: 3, stroke: "#94A5B3", strokeWidth: 1.5, edits: [remove({ when: when.alt })] }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [edit.network.connect({ when: when.shift })],
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], when: when.noShift }) },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```

## A digraph

`directed: true` draws an arrowhead at the target and bows reciprocal links apart, so `a → b` and `b → a` stay readable. It also enables `edit.network.reverse`.

With `directed` left out, links draw without arrowheads, and `a → b` and `b → a` are two different links, drawn side by side.

### Example: Directed links

directed: true — arrowheads, and a reciprocal pair that bows apart.

Try: **Alt-click** a connector to reverse it. **Shift-drag** between two nodes to add another — connect them the other way round too, and the pair bows apart. **Drag** a node to move it.

```javascript
const chart = Elicit({
  width: 460, height: 280,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        name: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
      },
      links: {
        role: "links",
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
      { id: "a", name: "Ana", x: 20, y: 68 },
      { id: "b", name: "Ben", x: 76, y: 68 },
      { id: "c", name: "Cleo", x: 48, y: 20 },
    ],
    links: [
      { source: "a", target: "b" },
      { source: "b", target: "a" },
      { source: "b", target: "c" },
    ],
  },
  marks: [
    link({
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      edits: [edit.network.reverse({ when: when.alt })],
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [edit.network.connect({ when: when.shift })],
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], when: when.noShift }) },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```

## A multigraph

`multi: true` lets a pair hold more than one link. With `directed: false`, `a → b` and `b → a` are two links between the same pair, and every link between two nodes fans apart. Give the links table its own columns to tell the links apart.

### Example: Papers written together

directed: false, multi: true — one link per paper, labelled by a column of the links table.

Try: **Shift-drag** from Ana to Ben to add a third paper: the links fan out to make room. **Double-click** a label to retitle a paper, and **Alt-click** a link to remove it.

```javascript
const chart = Elicit({
  width: 460, height: 280,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        name: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
      },
      // A multigraph: one link per paper two people wrote together.
      papers: {
        directed: false,
        multi: true,
        fields: {
          a: { type: "source" },
          b: { type: "target" },
          title: { type: "categorical", open: true, default: "New paper" },
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "ana", name: "Ana", x: 18, y: 64 },
      { id: "ben", name: "Ben", x: 80, y: 70 },
      { id: "cleo", name: "Cleo", x: 50, y: 18 },
    ],
    papers: [
      { a: "ana", b: "ben", title: "Survey design" },
      { a: "ana", b: "ben", title: "Belief drift" },
      { a: "ben", b: "ana", title: "Priors" },
      { a: "ben", b: "cleo", title: "Maps" },
    ],
  },
  marks: [
    link({
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      edits: [remove({ when: when.alt })],
      channels: { text: { field: "title", edit: editText() } },
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [edit.network.connect({ when: when.shift })],
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], when: when.noShift }) },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Parallel links and loops

`multi: true` lets `connect` and `rewire` add a link between two nodes that already share one. Links between the same two nodes fan apart (`curvature: "auto"`).

`selfLoops: true` lets them link a node to itself. Drag from a port to another port of the same node, or move off the port and release on the node's body.

A link from a node to itself draws as a loop. It leaves and returns by one edge, or goes round the node from an `out` port to an `in` port. More loops on the same node take the free edges first, then nest outward. `loopRadius` sets how far a loop reaches (default `22`).

Rows holding a parallel pair or a loop always draw. With `multi: false` or `selfLoops: false`, they also log a warning.

### Example: A state machine

directed, multi and selfLoops: two events from Open to Closed, and events that leave a state where it was.

Try: **Hover** a state and drag from a port to another state to add a transition, even where one already runs. Drag to another port of the same state to add a loop. **Double-click** a label to rename the event. **Hover** a transition and drag an end to move it, or into empty space to delete it.

```javascript
const chart = Elicit({
  width: 560, height: 240,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      states: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          label: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
        },
      },
      transitions: {
        role: "links",
        // A multidigraph with loops: two events may join the same pair of
        // states, and an event may leave a state where it was.
        directed: true,
        multi: true,
        selfLoops: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          event: { type: "categorical", open: true },
        },
      },
    },
  },
  data: {
    states: [
      { id: "locked", label: "Locked", x: 12, y: 62 },
      { id: "closed", label: "Closed", x: 50, y: 62 },
      { id: "open", label: "Open", x: 88, y: 62 },
    ],
    transitions: [
      { source: "closed", target: "open", event: "open" },
      { source: "open", target: "closed", event: "close" },
      { source: "open", target: "closed", event: "slam" },
      { source: "closed", target: "locked", event: "lock" },
      { source: "locked", target: "closed", event: "unlock" },
      { source: "locked", target: "locked", event: "wrong key" },
      { source: "closed", target: "closed", event: "knock" },
    ],
  },
  marks: [
    link({
      stroke: "#46596B",
      strokeWidth: 1.5,
      channels: { text: { field: "event" } },
      edits: [edit.network.rewire(), editText()],
    }),
    sticker({
      fill: "#ECF3F9",
      stroke: "#1D4467",
      cornerRadius: 14,
      maxWidth: 90,
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], mode: "relative" }) },
        y: { field: "y" },
        text: { field: "label" },
        ports: { value: true, edit: edit.network.connect({ defaults: { event: "event" } }) },
      },
    }),
  ],
});
mount(chart.dom());
```

## A tree

`tree: true` says the links form a tree: every node has at most one parent, and no node sits under itself. Name the two ends with the column types `parent` and `child`. A tree is directed, with one link between two nodes and no loops, so stating the opposite beside it (`directed: false`, `multi: true`, `selfLoops: true`) throws.

```js
reports: {
  tree: true,
  fields: {
    manager: { type: "parent" },
    person: { type: "child" },
  },
}
```

`connect` and `rewire` refuse a link that gives a node a second parent or closes a loop. A dataset holds one tree table. A chart draws it with `link()`, as here, or as boxes inside boxes; see [Hierarchy](https://elicitjs.github.io/marks/hierarchy.md). `layout.network.tree` places a tree’s nodes; see [Network layouts](https://elicitjs.github.io/marks/network/layouts.md).

### Example: Who reports to whom

tree: true, with parent and child columns. A second manager or a loop is refused.

Try: **Shift-drag** from Cy to Gus: Gus reports to Cy. **Shift-drag** from Ada to Fay: Fay already has a manager, so nothing is added. **Hover** a link and drag its manager end to another person to move the report.

```javascript
const chart = Elicit({
  width: 520, height: 300,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        name: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
      },
      // A tree: each person reports to one manager, and nobody to themselves.
      reports: {
        tree: true,
        fields: {
          manager: { type: "parent" },
          person: { type: "child" },
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "ada", name: "Ada", x: 50, y: 88 },
      { id: "bo", name: "Bo", x: 25, y: 55 },
      { id: "cy", name: "Cy", x: 75, y: 55 },
      { id: "di", name: "Di", x: 12, y: 18 },
      { id: "ed", name: "Ed", x: 38, y: 18 },
      { id: "fay", name: "Fay", x: 75, y: 18 },
      { id: "gus", name: "Gus", x: 92, y: 80 },
    ],
    reports: [
      { manager: "ada", person: "bo" },
      { manager: "ada", person: "cy" },
      { manager: "bo", person: "di" },
      { manager: "bo", person: "ed" },
      { manager: "cy", person: "fay" },
    ],
  },
  marks: [
    link({
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      edits: [edit.network.rewire({ channels: ["source"] })],
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [edit.network.connect({ when: when.shift })],
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], when: when.noShift }) },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```
