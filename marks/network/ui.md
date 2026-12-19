# Network UI

> Source: https://elicitjs.github.io/marks/network/ui/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`ui.network()` adds the [UI layer](https://elicitjs.github.io/ui.md) controls for a node-link chart. Beside a port, a **+** icon adds a linked node, and two more icons connect and detach links. Beside a link, icons reverse the link, put a node on the link and remove the link. A right-click menu acts on empty space, nodes and links, and a node mark that sizes nodes from data gets resize grips. Each control appears only where the spec declares the edit behind the control.

## API reference

### `ui.network(options?)`

Builds the icons, menu and grips for a node-link chart from the edits that the chart’s spec names. `ui.network()` requires a dataset with `structure: "network"`, and logs a warning on any other dataset.

No JSON form: this is called in JavaScript.

```ts
ui.attach(chart, [ui.network()])
ui.network({ links: false, menu: { channel: "stroke" } })
ui.network({ links: { items: [{ icon: "minus", label: "Weaken", onClick: (view) => … }] } })
ui.network({ edits: { unlink: "cut" } })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `ports` | `boolean` | `true` | Shows icons beside a port. + adds a node on the port's side, linked from the port's node. The link icon connects to a node already on the board. The detach icon shows where a link is docked at the port. |
| `links` | `boolean \| { items }` | `true` | Shows icons beside a link, at the point the pointer reaches: reverse, + to put a new node on the link at that point, and remove. `items` adds your own icons after the built-in icons, each shaped like a [`ui.actions`](https://elicitjs.github.io/ui.md#actions) item: `{ icon, label, tone?, show?, edit?, onClick? }`. `onClick` receives the link's view. |
| `menu` | `boolean \| { channel }` | `true` | Turns on the right-click menu. `channel` names the node channel that the menu takes its categories from, and defaults to a categorical `fill`. |
| `resize` | `boolean` | `true` | Draws resize grips on a node mark that encodes a field on `width` or `height`. |
| `edits` | `{ connect?, rewire?, reverse?, unlink?, remove?, create? }` | `found by what each edit does` | Names the edit behind each action, by the edit's `name`. `unlink` removes a link, `remove` removes a node and `create` adds a node. |

## A flowchart with its UI

The spec below draws an ordinary [network](https://elicitjs.github.io/marks/network.md) of [stickers](https://elicitjs.github.io/marks/sticker.md) with [ports](https://elicitjs.github.io/marks/network/ports.md#ports). Every edit that the UI drives has a `name`. `ui.attach(chart, [ui.network()], { motion: true })` finds each edit by what the edit does, and `motion: true` fades the icons in and out.

### Example: Notes and links edited from icons and a menu

A port's + adds a linked note, and the icons beside the port link and detach. A link's icons reverse the link, put a note on the link or remove the link. The right-click menu adds and recolours notes, and the grips resize a note's width.

Try: **Hover** the edge of a note to show a port’s icons. **Right-click** the board, a note or a link to open the menu.

```javascript
const chart = Elicit({
  width: 540,
  height: 380,
  margins: {
    top: 28,
    right: 28,
    bottom: 28,
    left: 28,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      steps: {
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
          kind: {
            type: "categorical",
            domain: ["idea", "task", "risk"],
          },
          w: {
            type: "quantitative",
            domain: [80, 240],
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
      flows: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          fromSide: {
            type: "categorical",
            domain: ["top", "right", "bottom", "left"],
          },
          toSide: {
            type: "categorical",
            domain: ["top", "right", "bottom", "left"],
          },
        },
      },
    },
  },
  data: {
    steps: [
      {
        id: "s1",
        label: "Draft the question",
        kind: "idea",
        w: 130,
        x: 22,
        y: 80,
      },
      {
        id: "s2",
        label: "Pilot it with five readers",
        kind: "task",
        w: 130,
        x: 74,
        y: 58,
      },
      {
        id: "s3",
        label: "Nobody answers",
        kind: "risk",
        w: 110,
        x: 30,
        y: 20,
      },
    ],
    flows: [
      {
        source: "s1",
        target: "s2",
        fromSide: "right",
        toSide: "left",
      },
    ],
  },
  marks: [
    link({
      motion: true,
      id: "flow",
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      channels: {
        sourceSide: { field: "fromSide" },
        targetSide: { field: "toSide" },
      },
      edits: [
        edit.network.rewire({ name: "rewire" }),
        // No pointer makes the `commit` gesture, so
        // only the UI fires these two edits.
        edit.network.reverse({
          name: "reverse",
          gesture: "commit",
        }),
        remove({
          name: "unlink",
          gesture: "commit",
        }),
      ],
    }),
    sticker({
      id: "note",
      stroke: "rgba(70, 89, 107, 0.25)",
      cornerRadius: 8,
      edits: [
        editText({ multiline: true }),
        create({
          name: "add",
          gesture: "commit",
          defaults: {
            label: "New note",
            w: 110,
          },
        }),
        remove({
          name: "delete",
          gesture: "commit",
        }),
      ],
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
        fill: {
          field: "kind",
          scale: {
            range: ["#FBE6B0", "#C9E4F6", "#F8CCC6"],
          },
        },
        width: {
          field: "w",
          scale: { range: [80, 240] },
        },
        ports: {
          value: true,
          edit: edit.network.connect({ name: "link" }),
        },
      },
    }),
  ],
});
mount(chart.dom());

ui.attach(chart, [ui.network()], { motion: true });
```

## Adding, linking and detaching at a port

Bring the pointer to a port, and up to three icons appear outside the node, on the line from the node's centre through the port. On a round or turned node, the icons follow the outline. The port that the icons belong to is lit, along with the node's other ports.

**+** adds a node on the port's side and links the port to the new node. The new node takes the category and size of the node that the port belongs to, and sits 56px out from the side. When another node or the edge of the plot is in the way, the new node steps along the side to the nearest free spot. Adding the node and its link takes one undo step. Drag the **+** to draw the link yourself: drop the **+** on a node to link to that node, or on empty space to create the new node there.

The **link** icon connects the port to a node already on the board. Drag the icon to the node, or click the icon and then click the node. The link follows the pointer until the second click, and Escape cancels the link. The icon shows only where a new link from the port could land.

At a port that holds a link, the **detach** icon disconnects the link. Drag the icon to point that end of the link at another node. Click the icon to remove the link. When several links meet at the port, the click lists the links, and you choose one.

## Reversing, splitting and removing a link

Bring the pointer to a link, and the link's icons appear beside the link, at the point the pointer reached. The link's ends are lit. The reverse icon swaps the link's direction, and each node keeps the port where the link meets the node. When the links table allows one link between two nodes and the opposite link already exists, the reverse icon does not show, and the menu greys out Reverse. The **+** icon puts a new node on the link at that point: the link now ends at the new node, and a new link runs from the new node to the old link's far end. The new link lands where the old link met the far node, so the new link takes the same port when the old link ended at a port. The new node takes the category and size of the node that the link comes from, and the change takes one undo step. The bin icon removes the link. The right-click menu on a link offers Reverse and Remove link.

`links: { items }` adds your own icons after the built-in icons, each shaped like a [`ui.actions`](https://elicitjs.github.io/ui.md#actions) item. An item with `edit` fires that edit on the link. An item with `onClick` receives the link's view, so the handler can write the link's row:

```js
ui.network({
  links: {
    items: [
      {
        icon: "minus",
        label: "Make it −",
        show: (v) => v.datum?.sign !== "-",
        onClick: (v) =>
          chart.control("sign", v.index).set("-"),
      },
    ],
  },
});
```

## Reaching the icons

The icons stay while the pointer travels to them, and for a moment after the pointer leaves the port or link. One set of icons shows at a time: near a port, the port's icons replace a link's icons.

## Adding, recategorising and removing from the menu

Right-click empty space to add a node there. When the node mark's `fill` encodes a categorical field, the menu lists the categories, and the new node takes the category you choose, in a single undo step. Right-click a node to change the node's category or remove the node. Removing a node also removes the node's links.

`menu: { channel }` takes the categories from another channel. `menu: false` turns the menu off.

## Resizing a node

A node mark that encodes a field on `width` or `height` gets [resize grips](https://elicitjs.github.io/ui.md#handles). A port sits in the middle of each side, so the grips sit on the corners, clear of the ports. When both `width` and `height` encode fields, a grip sits on each corner and moves the two sides that meet there. When only `width` encodes a field, the two bottom corners move the left and right sides. When only `height` encodes a field, the two right corners move the top and bottom sides.

## What the spec declares

Each action requires one named edit. When the edit is missing, the UI leaves the action out. When the edit has no `name`, the UI leaves the action out and logs a warning.

| Action | Edit | Mark or channel that carries the edit | | --- | --- | --- | | **+** beside a port | `edit.network.connect({ name })` and `create({ name })` | the `ports` channel; the node mark | | Link icon beside a port | `edit.network.connect({ name })` | the node mark's `ports` channel | | Detach by dragging | `edit.network.rewire({ name })` | the `link` mark | | Detach by clicking, remove a link | `remove({ name })` | the `link` mark | | Reverse a link | `edit.network.reverse({ name })` | the `link` mark | | **+** on a link | `create({ name })`, `edit.network.connect({ name })` and `edit.network.rewire({ name })` | the node mark, its `ports` channel, the `link` mark | | Add a node | `create({ name })` | the node mark | | Remove a node | `remove({ name })` | the node mark | | A node's category | none | a categorical `fill` on the node mark | | Resize a node | none | a field on `width` or `height` |

`gesture: "commit"` on `create`, `remove` and `reverse` leaves those edits to the UI, so a plain click on the board adds and removes nothing. Where the chart has several edits of one kind, name the edit behind each action with `ui.network({ edits: { connect, rewire, reverse, unlink, remove, create } })`.
