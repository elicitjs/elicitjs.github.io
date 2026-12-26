# Editing a network

> Source: https://elicitjs.github.io/marks/network/editing/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`edit.network.connect` adds a link, `edit.network.rewire` moves a link’s ends, and `edit.network.reverse` swaps a link’s two ends. `create`, `move`, `editText` and `remove` edit nodes and links the same way as the rows of any other mark.

## API reference

### `edit.network.connect(options)`

Drag from a port’s dot to another node to create a link. Put `connect` on the node mark’s `ports` channel, or in the node mark’s `edits`. A dashed link follows the pointer. The new row gets the columns that the `link` mark’s channels name. A second link between the same two nodes requires `multi: true` on the links table, and a link from a node to itself requires `selfLoops: true`.

JSON keyword: `edit.network.connect`

```ts
connect({ defaults, threshold, when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `defaults` | `object` | `{}` | Sets extra fields on the new link row. The `defaults` values override the schema’s defaults. |
| `threshold` | `number` | `28` | Sets how near a node’s centre a drop must land to connect, in px, when no mark draws a shape for the nodes. When a mark draws a shape, a drop inside the outline connects. A drop on a port’s dot also connects, and so does a drop within 8px of the outline when the link has side and offset columns. Those two drops record where the end sits (see [Placing ends on an edge](https://elicitjs.github.io/marks/network/ports.md#placing)). |
| `when` | `(ctx) => boolean` | `null` | Separates `connect` from `move` on a node mark that carries both: pair `when.shift` on one edit with `when.noShift` on the other. Leave `when` unset on a `ports` channel. |

### `edit.network.rewire(options)`

Drag a link’s end to reconnect the end. Put `rewire` in a `link` mark’s `edits`. Hover a link to show a handle at each end. Drop the end on a port’s dot or a node’s edge to point the end at that node and record where the end sits. Drop the end on a node’s body to point the end at that node and let `dock` place the end. Drop the end on empty space to remove the link. Dropped on its own node, the end moves to the new place. `rewire` follows the links table’s `multi` and `selfLoops` the same way as `connect`.

JSON keyword: `edit.network.rewire`

```ts
rewire({ channels, threshold, when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `string[]` | `["source", "target"]` | Lists the ends that get a handle. |
| `threshold` | `number` | `28` | Sets how near a node’s centre a release must land, in px, when no mark draws a shape for the nodes. |

### `edit.network.reverse(options)`

Swap a link’s two ends. Put `reverse` in the `link` mark’s `edits`. A click anywhere along the link fires the edit. When the link’s channels name side and offset columns, those columns swap with the ends, so each node keeps its port. On a links table declared `directed: false`, `reverse` logs a warning and leaves the row unchanged.

JSON keyword: `edit.network.reverse`

```ts
reverse({ when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `when` | `(ctx) => boolean` | `null` | Required when the `link` mark carries another click edit, such as `remove`. |

## Building the topology

Three edits apply only to networks: `connect`, `rewire` and `reverse`. Nodes and links take every other edit the same way as the rows of any other mark.

`edit.network.connect()` creates a link. Put `connect` on a [`ports`](https://elicitjs.github.io/marks/network/ports.md#ports) channel, or in the node mark's `edits` to drag a link from a node's body. On the body, separate `connect` from `move` with `when`: `connect({ when: when.shift })` beside `move({ when: when.noShift })`. When the links table declares `selfLoops: true`, release on the starting node to draw a loop. When no mark draws a shape for the nodes, a drop within `threshold` px of a node's centre connects.

`edit.network.rewire()` moves a link's ends to other nodes. When the link has side and offset columns, drag an end along its own node's edge to place the end there. Drop the end on the node's body to let `dock` place the end. See [Placing ends on an edge](https://elicitjs.github.io/marks/network/ports.md#placing).

`edit.network.reverse()` on the `link` mark swaps a link's two ends when you click the link. The side and offset columns that the link's channels name swap with the ends, so each node keeps the port where the link meets the node. Every other column keeps its value. Give `reverse` a `when` if the `link` mark carries another click edit. On an undirected links table (the default, `directed: false`) or a bipartite links table, `reverse` leaves the row unchanged and logs a warning. When the opposite link already exists and the links table does not declare `multi: true`, `reverse` also leaves the row unchanged and logs a warning.

`create()` mints a node where you click. The new node gets a value in the nodes table's `key` column, so you can link the node at once.

`remove()` deletes a node and every link to the node. In a [hierarchy](https://elicitjs.github.io/marks/hierarchy/editing.md#add-remove), `remove()` also deletes the nodes inside the removed node and the links to those nodes. `remove({ children: "keep" })` keeps the nodes inside and moves them up to the removed node’s parent.

[`ui.network()`](https://elicitjs.github.io/marks/network/ui.md) drives these edits from icons and a menu. A **+** beside a port adds a linked node, the link and detach icons beside the port connect and disconnect links, and a right-click menu adds a node of a chosen category.

### Example: Links whose width and colour encode strength

The link mark encodes strength with both strokeWidth and stroke, and rewire moves each link's source end.

Try: **Drag** a person’s dot to move the person. **Hover** a link, then drag the handle at the link’s source end onto a different person to start the link from that person.

```javascript
const chart = Elicit({
  width: 440,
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
        source: { type: "source" },
        target: { type: "target" },
        strength: {
          type: "quantitative",
          domain: [0, 1],
          default: 0.5,
        },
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
        strokeWidth: {
          field: "strength",
          scale: { range: [1, 7] },
        },
        stroke: {
          field: "strength",
          scale: { scheme: "ddramp" },
        },
      },
      // `rewire` shows a handle at each link's source
      // end when you hover the link.
      edits: [
        edit.network.rewire({ channels: ["source"] }),
      ],
    }),
    node({
      size: 10,
      fill: "#20555A",
      channels: {
        x: {
          field: "x",
          edit: move({ channels: ["x", "y"] }),
        },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```
