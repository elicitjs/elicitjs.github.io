# Network

> Source: https://elicitjs.github.io/marks/network/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`structure: "network"` declares a **network**: a table of nodes and a table of links, in which each link row joins two nodes. `node()` draws each node as a labelled dot. `link()` draws one connector per link row, with an arrowhead at the target when the links table declares `directed: true`. `edit.network.connect`, `rewire` and `reverse` add, re-point and reverse links, and `create`, `move`, `editText` and `remove` edit nodes and links as on any other mark.

For flowcharts, data models and other diagrams to start from, see [Diagrams](https://elicitjs.github.io/diagrams.md).

## Declaring the structure

`structure: "network"` gives the dataset a `nodes` table and a `links` table. `structure` defaults to `"table"`, which declares a single table as a bare field map.

```js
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
      source: { type: "source" },
      target: { type: "target" },
      weight: {
        type: "quantitative",
        domain: [0, 1],
      },
    },
  },
},
```

`key: true` marks the column that identifies a node. The column types `source` and `target` name the two ends of a link. A `source` or `target` column references a node, so the column's domain holds the values of the key column. The column types, not the column names, mark the ends, so you choose the names and their order. Pair `key` with `open: true`, so that a gesture that mints a node can give the new node a new identity.

`data` takes one array of rows per table, keyed by table name. A table that you leave out of `data` starts empty.

```js
data: {
  nodes: [{ id: "a", label: "Ana", x: 20, y: 70 }],
  links: [],
},
```

`getData()`, `onChange` and `setData` use the same shape.

### Example: Nodes that start without links

The links table starts empty, so every link comes from a gesture.

Try: **Shift-drag** from one node to another to connect them. **Drag** a node to move it, **double-click** a label to rename the node, **click** empty space to add a node, and **Alt-click** a node to delete it.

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
      links: {
        source: { type: "source" },
        target: { type: "target" },
      },
    },
  },
  data: {
    nodes: [
      { id: "n1", label: "Start here", x: 24, y: 72 },
      { id: "n2", label: "Then here", x: 74, y: 66 },
      { id: "n3", label: "And here", x: 48, y: 22 },
    ],
    links: [],
  },
  marks: [
    link({
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
    }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [
        edit.network.connect({ when: when.shift }),
        create({ defaults: { label: "New node" } }),
        remove({ when: when.alt }),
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
        text: {
          field: "label",
          edit: editText(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Naming the tables

Name the tables for your data, and give each table a `role`:

```js
tables: {
  claims:   { role: "nodes", fields: { … } },
  supports: { role: "links", fields: { … } },
}
```

`data` and `getData()` then key the rows by `claims` and `supports`. Marks and edits find their table by role, so `link()` draws `supports` by default. The [argument map](#draw) below uses these names. Elicit.js treats a table without a `role` as a links table when the table has a `source` or `target` column, or declares a fact such as `directed`.

A dataset can declare several links tables. When the dataset declares one links table, `link()`, the `edit.network.*` edits and the network layouts use that table. When the dataset declares several, name the table with `table`: `link({ table: "supports" })`. A links table declared `nesting: true` makes the network a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md).

## Drawing a network

`node()` draws a dot with a label above the dot. `node()` takes `x` and `y` once for both parts, and draws the label from a `text` channel. `node()` is a preset over `composite` and draws the rows of any table. Other marks can draw the nodes as well, as [What can be a node](https://elicitjs.github.io/marks/network/drawing.md#node-marks) lists.

`link()` draws the links table. Each end of a link sits at the node that the row's `source` or `target` column names. [Drawing links](https://elicitjs.github.io/marks/network/links.md) covers the curves, arrowheads and labels of `link()`.

### Example: Argument map

Each node in the claims table holds a claim. Each link in the supports table points from a reason to the claim that the reason supports.

Try: **Drag** a node to move it. **Shift-drag** from one node to another to connect them. **Click** empty space to add a claim, **double-click** its label to write it, and **Alt-click** a node to delete it.

```javascript
const chart = Elicit({
  width: 460,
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
      claims: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          text: {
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
      supports: {
        role: "links",
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  data: {
    claims: [
      {
        id: "c1",
        text: "Ban cars downtown",
        x: 50,
        y: 78,
      },
      {
        id: "c2",
        text: "Cuts emissions",
        x: 20,
        y: 28,
      },
      { id: "c3", text: "Hurts shops", x: 80, y: 28 },
    ],
    supports: [
      { source: "c2", target: "c1" },
      { source: "c3", target: "c1" },
    ],
  },
  marks: [
    link({
      arrow: true,
      inset: 3,
      stroke: "#94A5B3",
    }),
    node({
      size: 11,
      fill: "#50AEB7",
      edits: [
        edit.network.connect({ when: when.shift }),
        create({ defaults: { text: "New claim" } }),
        remove({ when: when.alt }),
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
        text: {
          field: "text",
          edit: editText(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```
