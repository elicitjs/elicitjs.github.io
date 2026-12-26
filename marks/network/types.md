# Network types

> Source: https://elicitjs.github.io/marks/network/types/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A links table states five facts about its links: `directed`, `multi`, `selfLoops`, `acyclic` and `tree`. The facts combine into the usual kinds of network, from an undirected graph to a multidigraph, a DAG or a tree. `edit.network.connect` and `rewire` add only the links that the facts allow.

## Kinds of network

A links table states each fact as a key beside `fields`. `directed`, `multi` and `selfLoops` set which links one pair of nodes may hold. `acyclic` and `tree` set the shape that all the links form together:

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

`directed` and `multi` combine into the four usual kinds of network:

| kind | `directed` | `multi` | one pair may have |
| --- | --- | --- | --- |
| graph | `false` | — | one link |
| digraph | `true` | — | one link each way |
| multigraph | `false` | `true` | any number of links |
| multidigraph | `true` | `true` | any number, either way |

`selfLoops: true` allows a link from a node to itself in any of the four kinds, as [Parallel links and loops](#multi) shows. `acyclic: true` makes the links a directed acyclic graph, as [A directed acyclic graph](#dag) shows. `tree: true` makes the links a tree, as [A tree](#tree) shows.

Every edit keeps to the facts. `connect` and `rewire` add only the links that the table’s facts allow. A row in `data` or `setData` that breaks a fact keeps its row and logs a warning.

## A graph

`directed` defaults to `false`. An undirected links table treats a pair as unordered: `b → a` names the same link as `a → b`, so `connect` refuses `b → a` once `a → b` exists. The links draw without arrowheads. On an undirected table, `edit.network.reverse` leaves the row unchanged and logs a warning.

### Example: Who knows whom

The ties table declares directed: false, so a tie has no direction, and a pair of people holds one tie.

Try: **Shift-drag** from Ana to Eli to add a tie. **Shift-drag** from Ben back to Ana: Ana and Ben already share a tie, so no tie is added. **Alt-click** a tie to remove it.

```javascript
const chart = Elicit({
  width: 460,
  height: 280,
  margins: {
    top: 24,
    right: 24,
    bottom: 24,
    left: 24,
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
        name: {
          type: "categorical",
          open: true,
        },
        x: {
          type: "quantitative",
          domain: [0, 100],
        },
        y: {
          type: "quantitative",
          domain: [0, 100],
        },
      },
      // `directed: false` makes a graph: a tie has no
      // direction, and a pair of people holds one tie.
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
    link({
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      edits: [remove({ when: when.alt })],
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [
        edit.network.connect({ when: when.shift }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            when: when.noShift,
          }),
        },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```

## A digraph

`directed: true` draws an arrowhead at the target of each link and bows reciprocal links apart, so `a → b` and `b → a` stay readable. `edit.network.reverse` swaps the two ends of a link on any table declared `directed: true`.

### Example: Directed links

The links table declares directed: true, so each link draws an arrowhead at its target, and the two links between Ana and Ben bow apart.

Try: **Alt-click** the link from Ben to Cleo to reverse the link. **Shift-drag** from one node to another to add a link. Add a second link the other way round, and the two links bow apart. **Drag** a node to move it.

```javascript
const chart = Elicit({
  width: 460,
  height: 280,
  margins: {
    top: 24,
    right: 24,
    bottom: 24,
    left: 24,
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
        name: {
          type: "categorical",
          open: true,
        },
        x: {
          type: "quantitative",
          domain: [0, 100],
        },
        y: {
          type: "quantitative",
          domain: [0, 100],
        },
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
      edits: [
        edit.network.connect({ when: when.shift }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            when: when.noShift,
          }),
        },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```

## A multigraph

`multi: true` lets a pair of nodes hold more than one link. With `directed: false`, `a → b` and `b → a` count as two links between the same pair, and all the links between two nodes fan apart. Give the links table columns of its own to tell the links apart.

### Example: Papers written together

The papers table declares directed: false and multi: true. Each link stands for one paper, and the title column of the papers table labels the link.

Try: **Shift-drag** from Ana to Ben to add a fourth paper: the links fan out to make room. **Double-click** a label to retitle a paper, and **Alt-click** a link to remove the paper.

```javascript
const chart = Elicit({
  width: 460,
  height: 280,
  margins: {
    top: 24,
    right: 24,
    bottom: 24,
    left: 24,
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
        name: {
          type: "categorical",
          open: true,
        },
        x: {
          type: "quantitative",
          domain: [0, 100],
        },
        y: {
          type: "quantitative",
          domain: [0, 100],
        },
      },
      // `multi: true` makes a multigraph: the table
      // holds one link for each paper that two people
      // wrote together.
      papers: {
        directed: false,
        multi: true,
        fields: {
          a: { type: "source" },
          b: { type: "target" },
          title: {
            type: "categorical",
            open: true,
            default: "New paper",
          },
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
      channels: {
        text: {
          field: "title",
          edit: editText(),
        },
      },
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [
        edit.network.connect({ when: when.shift }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            when: when.noShift,
          }),
        },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Parallel links and loops

`multi: true` lets `connect` and `rewire` add a link between two nodes that already share a link. Under `curvature: "auto"`, the links between the same two nodes fan apart.

`selfLoops: true` lets `connect` and `rewire` link a node to itself. Drag from a port to another port of the same node, or drag off the port and release on the node's body.

A link from a node to itself draws as a loop. The loop leaves and returns by one edge, or goes round the node from an `out` port to an `in` port. Further loops on the same node take the free edges first, then nest outward. `loopRadius` sets how far a loop reaches from its node, in px, and defaults to `22`.

Rows that hold a parallel pair or a loop always draw. With `multi: false` or `selfLoops: false` declared, such a row also logs a warning.

### Example: A state machine

The transitions table declares directed, multi and selfLoops. Two events, close and slam, lead from Open to Closed, and the events knock and wrong key lead from a state back to the same state.

Try: **Hover** a state and drag from a port to another state to add a transition, even where a transition already runs. Drag to another port of the same state to add a loop. **Double-click** a label to rename the event. **Hover** a transition and drag an end to another state to move the end, or into empty space to delete the transition.

```javascript
const chart = Elicit({
  width: 560,
  height: 240,
  margins: {
    top: 24,
    right: 24,
    bottom: 24,
    left: 24,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      states: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
            type: "categorical",
            open: true,
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
        },
      },
      transitions: {
        role: "links",
        // The three facts make a multidigraph with
        // loops. Two events may join the same pair of
        // states, and an event may lead from a state
        // back to the same state.
        directed: true,
        multi: true,
        selfLoops: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          event: {
            type: "categorical",
            open: true,
          },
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
      {
        source: "closed",
        target: "open",
        event: "open",
      },
      {
        source: "open",
        target: "closed",
        event: "close",
      },
      {
        source: "open",
        target: "closed",
        event: "slam",
      },
      {
        source: "closed",
        target: "locked",
        event: "lock",
      },
      {
        source: "locked",
        target: "closed",
        event: "unlock",
      },
      {
        source: "locked",
        target: "locked",
        event: "wrong key",
      },
      {
        source: "closed",
        target: "closed",
        event: "knock",
      },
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
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect({
            defaults: { event: "event" },
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## A directed acyclic graph

`acyclic: true` declares a directed acyclic graph (DAG): links have direction, a node cannot link to itself, and no path returns to its starting node. `acyclic: true` implies `directed: true` and `selfLoops: false`, so declaring `directed: false` or `selfLoops: true` beside `acyclic: true` throws an error. Unlike `tree: true`, a node in a DAG can have several incoming links.

`connect`, `rewire`, `ds.set` and `ds.apply` refuse any write that closes a cycle. Seeded cycles keep their rows and log a warning.

### Example: Task dependencies in a directed acyclic graph

The deps table declares acyclic: true, so links draw arrowheads and any link that would close a cycle is refused.

Try: **Shift-drag** from API to UI to add a valid dependency. **Shift-drag** from Ship back to Spec: the link would close a cycle, so Elicit.js refuses the link. **Alt-click** a link to remove the link.

```javascript
const chart = Elicit({
  width: 460,
  height: 260,
  margins: {
    top: 24,
    right: 24,
    bottom: 24,
    left: 24,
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
        name: {
          type: "categorical",
          open: true,
        },
        x: {
          type: "quantitative",
          domain: [0, 100],
        },
        y: {
          type: "quantitative",
          domain: [0, 100],
        },
      },
      // `acyclic: true` implies `directed: true` and
      // `selfLoops: false`, and refuses any link that
      // closes a cycle.
      deps: {
        acyclic: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "spec", name: "Spec", x: 16, y: 50 },
      { id: "api", name: "API", x: 48, y: 78 },
      { id: "ui", name: "UI", x: 48, y: 22 },
      { id: "ship", name: "Ship", x: 84, y: 50 },
    ],
    deps: [
      { source: "spec", target: "api" },
      { source: "spec", target: "ui" },
      { source: "api", target: "ship" },
      { source: "ui", target: "ship" },
    ],
  },
  marks: [
    link({
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      edits: [remove({ when: when.alt })],
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [
        edit.network.connect({ when: when.shift }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            when: when.noShift,
          }),
        },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```

## A tree

`tree: true` declares that the links form a tree: every node has at most one parent, and no node sits under itself. Name the two ends with the column types `parent` and `child`. `tree: true` implies `directed: true`, `multi: false` and `selfLoops: false`, so declaring `directed: false`, `multi: true` or `selfLoops: true` beside `tree: true` throws an error.

```js
reports: {
  tree: true,
  fields: {
    manager: { type: "parent" },
    person: { type: "child" },
  },
},
```

`connect` and `rewire` refuse a link that gives a node a second parent or closes a loop. A dataset holds one tree table. A chart draws the tree with `link()`, as in this example, or as boxes inside boxes, as [Hierarchy](https://elicitjs.github.io/marks/hierarchy.md) shows. `layout.network.tree` places the nodes of a tree, as [Network layouts](https://elicitjs.github.io/marks/network/layouts.md) shows.

### Example: Who reports to whom

The reports table declares tree: true and names its ends with a parent column and a child column. connect refuses a link that gives a person a second manager or closes a loop.

Try: **Shift-drag** from Cy to Gus: Gus now reports to Cy. **Shift-drag** from Ada to Fay: Fay already has a manager, so no link is added. **Hover** a link and drag the link's manager end to another person to move the report.

```javascript
const chart = Elicit({
  width: 520,
  height: 300,
  margins: {
    top: 24,
    right: 24,
    bottom: 24,
    left: 24,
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
        name: {
          type: "categorical",
          open: true,
        },
        x: {
          type: "quantitative",
          domain: [0, 100],
        },
        y: {
          type: "quantitative",
          domain: [0, 100],
        },
      },
      // `tree: true` gives each person at most one
      // manager, and nobody reports to themselves.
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
      edits: [
        edit.network.rewire({ channels: ["source"] }),
      ],
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [
        edit.network.connect({ when: when.shift }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            when: when.noShift,
          }),
        },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```
