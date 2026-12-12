# Editing a network

> Source: https://elicitjs.github.io/marks/network/editing/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`edit.network.connect`, `rewire` and `reverse` build a network’s topology: they add a link, move its ends and swap them. `create`, `move`, `editText` and `remove` work on nodes and links as on any other mark.

## API reference

### `edit.network.connect(options)`

Drag from a dot to another node to create a link. Put it on the node mark’s `ports` channel, or on the node mark itself. A dashed band follows the pointer. The row gets the columns the `link` mark’s channels name. A second link between one pair needs `multi: true` on the links table, and a link from a node to itself needs `selfLoops: true`.

JSON keyword: `edit.network.connect`

```ts
connect({ defaults, threshold, when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `defaults` | `object` | `{}` | Extra fields to seed the new link row with, over the schema’s defaults. |
| `threshold` | `number` | `28` | How near a node’s centre a drop connects, in px, when the nodes draw no shape. With a shape, a drop on the node or within 8px of its outline connects; a dot or the edge records where the end sits (see [Placing ends on an edge](https://elicitjs.github.io/marks/network/ports.md#placing)). |
| `when` | `(ctx) => boolean` | `null` | Splits drags on a node mark that also carries `move`: pair `when.shift` with `when.noShift`. Leave it out on a `ports` channel. |

### `edit.network.rewire(options)`

Drag a link’s end to reconnect it. Put it in a `link` mark’s `edits`. Hover a connector to see a handle at each end. Drop the end on a dot or a node’s edge to re-point it and record where it sits, on a node’s body to re-point it and let it dock itself, or on empty space to remove the link. Dropped on its own node, the end moves to the new place. It follows the links table’s `multi` and `selfLoops` like `connect`.

JSON keyword: `edit.network.rewire`

```ts
rewire({ channels, threshold, when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `string[]` | `["source", "target"]` | Which ends get a handle. |
| `threshold` | `number` | `28` | How near a node’s centre the release must land, in px, when the nodes draw no shape. |

### `edit.network.reverse(options)`

Swap a link’s two ends. Put it on the `link` mark; it fires on a click anywhere along the line. Where the link records its sides and places in columns, they swap with the ends, so each node keeps its port.

JSON keyword: `edit.network.reverse`

```ts
reverse({ when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `when` | `(ctx) => boolean` | `null` | Needed when the link mark carries another click edit, such as `remove`. On a links table declared `directed: false` it logs a warning and leaves the row as it is. |

## Building the topology

Three edits are specific to networks. The rest is ordinary editing.

`edit.network.connect()` creates a link. Put it on a [`ports`](https://elicitjs.github.io/marks/network/ports.md#ports) channel, or in the node mark's `edits` to drag from a node's body. On the body, separate it from `move` with `when`: `connect({ when: when.shift })` beside `move({ when: when.noShift })`. With `selfLoops: true`, release on the starting node to draw a loop. When the nodes draw no shape, a drop within `threshold` px of a node's centre connects.

`edit.network.rewire()` moves a link's ends. Drag an end along its own node's edge to move it there, or onto the body to let it dock itself; see [Placing ends on an edge](https://elicitjs.github.io/marks/network/ports.md#placing).

`edit.network.reverse()` on the `link` mark swaps the two ends on a click. Columns the link records its sides and places in swap with the ends, so each node keeps the port the link meets it at. Every other column stays. Give it a `when` if the mark carries another click edit. On `directed: false` it leaves the row unchanged and logs a warning.

`create()` mints a node where you click. The node table's `key` gives it an identity, so you can link it straight away.

`remove()` deletes a node and every link to it. In a [hierarchy](https://elicitjs.github.io/marks/hierarchy/editing.md#add-remove) it also deletes the nodes inside it.

[`ui.network()`](https://elicitjs.github.io/marks/network/ui.md) puts these edits behind icons and a menu: a **+** beside a port that adds a linked node, link and detach icons beside it, and a right-click menu to add a node of a chosen category.

### Example: Weighted links

A link's own columns drive its width and colour, and rewire moves its source end.

Try: **Drag** a name to move it. **Hover** a link, then drag the handle at its source end onto a different person to re-point it.

```javascript
const chart = Elicit({
  width: 440, height: 280,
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
        source: { type: "source" },
        target: { type: "target" },
        strength: { type: "quantitative", domain: [0, 1], default: 0.5 },
      },
    },
  },
  data: {
    nodes: [
      { id: "a", name: "Ana", x: 20, y: 70 },
      { id: "b", name: "Ben", x: 70, y: 82 },
      { id: "c", name: "Cleo", x: 78, y: 26 },
      { id: "d", name: "Dev", x: 26, y: 20 },
    ],
    links: [
      { source: "a", target: "b", strength: 0.9 },
      { source: "b", target: "c", strength: 0.3 },
      { source: "c", target: "d", strength: 0.6 },
      { source: "d", target: "a", strength: 0.2 },
    ],
  },
  marks: [
    link({
      inset: 3,
      channels: {
        strokeWidth: { field: "strength", scale: { range: [1, 7] } },
        stroke: { field: "strength", scale: { scheme: "ddramp" } },
      },
      // A handle at each link's source end, shown when you hover the link.
      edits: [edit.network.rewire({ channels: ["source"] })],
    }),
    node({
      size: 10,
      fill: "#20555A",
      channels: {
        x: { field: "x", edit: move({ channels: ["x", "y"] }) },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```
