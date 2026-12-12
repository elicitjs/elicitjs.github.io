# Network

> Source: https://elicitjs.github.io/marks/network/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **network** is two tables, nodes and the links between them, declared with `structure: "network"`. `node()` draws a labelled dot, and `link()` draws one connector per link row, with arrowheads when directed. `edit.network.connect`, `rewire` and `reverse` build the topology, and `create`, `move`, `editText` and `remove` work as on any other mark.

For flowcharts, data models and other diagrams to start from, see [Diagrams](https://elicitjs.github.io/diagrams.md).

## Declaring the structure

`structure: "network"` gives the dataset a `nodes` table and a `links` table. The default, `"table"`, is a single table declared as a bare field map.

```js
schema: {
  structure: "network",
  tables: {
    nodes: {
      id: { type: "categorical", key: true, open: true },
      label: { type: "categorical", open: true },
      x: { type: "quantitative", domain: [0, 100] },
      y: { type: "quantitative", domain: [0, 100] },
    },
    links: {
      source: { type: "source" },
      target: { type: "target" },
      weight: { type: "quantitative", domain: [0, 1] },
    },
  },
}
```

`key: true` marks the column that identifies a node. The column types `source` and `target` name the two ends of a link. Each is a reference to a node, so its domain is the key column's values. The types name the ends, so the column names and their order are yours. Pair `key` with `open: true` so a gesture that mints a node can give it a new identity.

`data` is keyed by table name. A table you leave out starts empty.

```js
data: {
  nodes: [{ id: "a", label: "Ana", x: 20, y: 70 }],
  links: [],
}
```

`getData()`, `onChange` and `setData` use the same shape.

### Example: Nodes, no links

links: [] — the topology is drawn by gesture.

Try: **Shift-drag** from one node to another to connect them. **Drag** a node to move it, **double-click** its label to rename it, **click** empty space to add one, and **Alt-click** to delete.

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
        label: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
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
    link({ inset: 3, stroke: "#94A5B3", strokeWidth: 1.5 }),
    node({
      size: 10,
      fill: "#50AEB7",
      edits: [
        edit.network.connect({ when: when.shift }),
        create({ defaults: { label: "New node" } }),
        remove({ when: when.alt }),
      ],
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], when: when.noShift }) },
        y: { field: "y" },
        text: { field: "label", edit: editText() },
      },
    }),
  ],
});
mount(chart.dom());
```

## Naming the tables

Name the tables for your data, and give each a `role`:

```js
tables: {
  claims:   { role: "nodes", fields: { … } },
  supports: { role: "links", fields: { … } },
}
```

`data` and `getData()` are then keyed `claims` and `supports`. Marks and edits find their table by role, so `link()` draws `supports` by default. The [argument map](#draw) below uses these names. A table with a `source` and a `target` column, or a fact such as `directed`, is a links table without the `role`.

A dataset can declare several links tables. `link()`, the `edit.network.*` edits and the network layouts take the only one. With several, name it with `table`: `link({ table: "supports" })`. A links table declared `nesting: true` makes the network a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md).

## Drawing a network

`node()` draws a dot with a label above it. It takes `x` and `y` once for both, and draws the label from a `text` channel. It is a preset over `composite` and works on any table. Any other mark can draw the nodes too; see [What can be a node](https://elicitjs.github.io/marks/network/drawing.md#node-marks).

`link()` draws the links table. Each end sits at the node its `source` or `target` column names. Its curves, arrowheads and labels are on [Drawing links](https://elicitjs.github.io/marks/network/links.md).

### Example: Argument map

Nodes carry a claim; links point from a reason to what it supports.

Try: **Drag** a node to move it. **Shift-drag** from one node to another to connect them. **Click** empty space to add a claim, **double-click** its label to write it, and **Alt-click** a node to delete it.

```javascript
const chart = Elicit({
  width: 460, height: 300,
  margins: { top: 24, right: 24, bottom: 24, left: 24 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      claims: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          text: { type: "categorical", open: true },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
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
      { id: "c1", text: "Ban cars downtown", x: 50, y: 78 },
      { id: "c2", text: "Cuts emissions", x: 20, y: 28 },
      { id: "c3", text: "Hurts shops", x: 80, y: 28 },
    ],
    supports: [
      { source: "c2", target: "c1" },
      { source: "c3", target: "c1" },
    ],
  },
  marks: [
    link({ arrow: true, inset: 3, stroke: "#94A5B3" }),
    node({
      size: 11,
      fill: "#50AEB7",
      edits: [
        edit.network.connect({ when: when.shift }),
        create({ defaults: { text: "New claim" } }),
        remove({ when: when.alt }),
      ],
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"], when: when.noShift }) },
        y: { field: "y" },
        text: { field: "text", edit: editText() },
      },
    }),
  ],
});
mount(chart.dom());
```
