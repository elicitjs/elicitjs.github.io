# Diagrams

> Source: https://elicitjs.github.io/diagrams/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

Seven diagrams to start from. Each is a [network](https://elicitjs.github.io/structure.md): a nodes table and a links table, plus a nesting table where boxes hold other boxes. Every gesture, icon and menu row writes those rows, so `getData()` returns the diagram as data. Copy one, then change its rows, colours and edits.

A flowchart, a data model and a kanban are also [widgets](https://elicitjs.github.io/widgets/diagrams.md), built from a list of steps, tables or cards with their controls ready.

All seven share one look: 1.5 px strokes, one accent colour, and dark text on light boxes in both themes. Node positions are columns you seed, so each diagram opens as drawn and keeps what a person moves. To place nodes by their links instead, see [Network layouts](https://elicitjs.github.io/marks/network/layouts.md).

Each diagram grows from icons beside its boxes and a right-click menu, both from the [UI layer](https://elicitjs.github.io/ui.md). An icon or a menu row fires an edit the spec declares and names. An edit with `gesture: "commit"` answers no pointer, so only the UI fires it. A row made inside a box joins it: a `create` fired at a point inside a container nests the new row there, and `remove` on a box removes the rows inside it. Each is one undo step. See [Adding and removing nodes](https://elicitjs.github.io/marks/hierarchy/editing.md#add-remove).

## A flowchart

A flowchart is one `steps` table drawn by three marks, each with `where` on the `kind` column. A `sticker` draws the start and end, and another draws each step, which grows to fit its text. A `composite` draws each decision: a diamond `shape` with its question in a `text` part. Links meet the diamond’s points, since a link ends on the outline its node draws.

The `flows` table has `fromSide` and `toSide` columns, named on the link’s `sourceSide` and `targetSide` channels, so a decision’s *no* leaves by its right point. `curve: "orthogonal"` routes each link at right angles round the steps in its way. See [Ports and routing](https://elicitjs.github.io/marks/network/ports.md).

### Example: A flowchart

Three marks over one steps table, picked by kind. Grow it from a step's ports, and label each branch by typing on it.

Try: Bring the pointer to a step’s edge and click **+** to add a linked step. **Right-click** the board to add a step or a decision. **Drag** from a port to link two nodes, or a link’s end to another node. **Double-click** a node or a link to type. **Right-click** a node or a link to remove it.

```javascript
const terminal = (d) => d.kind === "terminal";
const step = (d) => d.kind === "step";
const decision = (d) => d.kind === "decision";
const move2d = move({ channels: ["x", "y"], mode: "relative" });

const chart = Elicit({
  width: 600, height: 560,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      steps: {
        role: "nodes",
        fields: {
          id: { type: "categorical", key: true, open: true },
          label: { type: "categorical", open: true },
          kind: { type: "categorical", domain: ["terminal", "step", "decision"] },
          x: { type: "quantitative", domain: [0, 100] },
          y: { type: "quantitative", domain: [0, 100] },
        },
      },
      flows: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          label: { type: "categorical", open: true },
          // The side each end leaves or meets, or null to face the other step.
          fromSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
          toSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
        },
      },
    },
  },
  data: {
    steps: [
      { id: "start", label: "Order placed", kind: "terminal", x: 30, y: 95 },
      { id: "stock", label: "In stock?", kind: "decision", x: 30, y: 78 },
      { id: "supplier", label: "Order from supplier", kind: "step", x: 73, y: 78 },
      { id: "pack", label: "Pack the order", kind: "step", x: 30, y: 58 },
      { id: "address", label: "Address valid?", kind: "decision", x: 30, y: 40.5 },
      { id: "contact", label: "Ask the customer", kind: "step", x: 73, y: 40.5 },
      { id: "ship", label: "Ship it", kind: "step", x: 30, y: 21 },
      { id: "end", label: "Delivered", kind: "terminal", x: 30, y: 7 },
    ],
    flows: [
      { source: "start", target: "stock", label: "", fromSide: null, toSide: null },
      { source: "stock", target: "pack", label: "yes", fromSide: "bottom", toSide: null },
      { source: "stock", target: "supplier", label: "no", fromSide: "right", toSide: null },
      { source: "supplier", target: "pack", label: "", fromSide: "bottom", toSide: "right" },
      { source: "pack", target: "address", label: "", fromSide: null, toSide: null },
      { source: "address", target: "ship", label: "yes", fromSide: "bottom", toSide: null },
      { source: "address", target: "contact", label: "no", fromSide: "right", toSide: null },
      { source: "contact", target: "pack", label: "", fromSide: "top", toSide: "right" },
      { source: "ship", target: "end", label: "", fromSide: null, toSide: null },
    ],
  },
  marks: [
    // Right angles round the steps, a label on each branch.
    link({
      id: "flow",
      curve: "orthogonal",
      cornerRadius: 6,
      stroke: "#64748B",
      strokeWidth: 1.5,
      fill: "#334155",
      fontSize: 11,
      labelBackground: "#F1F5F9",
      labelRadius: 6,
      labelPadding: 4,
      labelOpacity: 1,
      channels: {
        text: { field: "label" },
        sourceSide: { field: "fromSide" },
        targetSide: { field: "toSide" },
      },
      edits: [
        edit.network.rewire({ name: "rewire" }),
        editText(),
        // gesture: "commit" is a gesture no pointer makes: only the UI fires these.
        edit.network.reverse({ name: "reverse", gesture: "commit" }),
        remove({ name: "unlink", gesture: "commit" }),
      ],
    }),
    // Start and end: a pill.
    sticker({
      where: terminal,
      fill: "#CCFBF1",
      stroke: "#0F766E",
      fontSize: 12,
      padding: 10,
      cornerRadius: 18,
      minWidth: 120,
      edits: [editText()],
      channels: {
        x: { field: "x", edit: move2d },
        y: { field: "y" },
        text: { field: "label" },
        ports: { value: true, edit: edit.network.connect({ name: "linkTerminal", defaults: { label: "" } }) },
      },
    }),
    // A step: a box you type in.
    sticker({
      id: "step",
      where: step,
      fill: "#FFFFFF",
      stroke: "#94A3B8",
      fontSize: 12,
      padding: 10,
      cornerRadius: 6,
      minWidth: 140,
      maxWidth: 150,
      edits: [
        editText({ multiline: true }),
        create({ name: "addStep", gesture: "commit", defaults: { label: "New step", kind: "step" } }),
        remove({ name: "removeStep", gesture: "commit" }),
      ],
      channels: {
        x: { field: "x", edit: move2d },
        y: { field: "y" },
        text: { field: "label" },
        ports: { value: true, edit: edit.network.connect({ name: "link", defaults: { label: "" } }) },
      },
    }),
    // A decision: a diamond with its question inside. Links meet its points.
    composite({
      id: "decision",
      where: decision,
      channels: { x: { field: "x" }, y: { field: "y" } },
      parts: [
        shape({
          symbol: "M -1 0 L 0 -0.55 L 1 0 L 0 0.55 Z",
          size: 64,
          fill: "#FEF3C7",
          stroke: "#B45309",
          strokeWidth: 1.5,
          // Its question is typed on the diamond, so a drag on the text still moves it.
          edits: [
            editText(),
            create({ name: "addDecision", gesture: "commit", defaults: { label: "Yes or no?", kind: "decision" } }),
            remove({ name: "removeDecision", gesture: "commit" }),
          ],
          channels: {
            x: { field: "x", edit: move2d },
            text: { field: "label" },
            ports: { value: true, edit: edit.network.connect({ name: "linkDecision", defaults: { label: "yes" } }) },
          },
        }),
        text({ fontSize: 12, fill: "#78350F", channels: { text: { field: "label" } } }),
      ],
    }),
  ],
});
mount(chart.dom());

ui.attach(chart, [
  // + at a step's port adds a linked step; the icons on a link reverse it, put
  // a step on it or remove it.
  ui.network({ edits: { connect: "link", create: "addStep", remove: "removeStep" }, menu: false }),
  ui.contextMenu({
    items: [
      { edit: "addStep", label: "Add a step" },
      { edit: "addDecision", label: "Add a decision" },
      { edit: "reverse", label: "Reverse", icon: "swap" },
      { edit: "unlink", label: "Remove link" },
      { edit: "removeStep", label: "Remove step" },
      { edit: "removeDecision", label: "Remove decision" },
    ],
  }),
], { motion: true });
```

How it is made:

- The **+** at a port, the link and detach icons, and the icons on a link come from [`ui.network`](https://elicitjs.github.io/marks/network/ui.md#ports). They fire the named `edit.network.connect` on the step mark, `create` (`"addStep"`), `edit.network.rewire`, `edit.network.reverse` and `remove` (`"unlink"`).
- The menu is [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu): each row names an edit, `"addStep"`, `"addDecision"`, `"reverse"` or a `remove`.
- A branch’s label is the link’s `text` channel with `editText()`. See [Link labels](https://elicitjs.github.io/marks/network/links.md#labels).

## A data model

Each table is a container row, and each field is a row nested in it. `layout.column({ stretch: true })` stacks the fields at the width of their table, and `layout.network.layered` places the tables by the links between their fields. `layout.dodge({ where: entity, in: "roots" })` pushes a table aside when the one above it grows. [Lists inside nodes](https://elicitjs.github.io/marks/hierarchy/arrange.md#lists) builds it step by step.

Each field has ports on its left and right with `edit.network.connect`, so a relationship starts at a field. Its `defaults` give a new link a crow’s foot at each end, and each end’s crow’s foot comes from a column. See [Markers](https://elicitjs.github.io/marks/network/links.md#markers).

### Example: A data model

Fields nested in tables, stacked by layout.column({ stretch: true }). Add a field from a table's +, and the table grows by one row.

Try: Hover a table and click **+** under it to add a field. **Double-click** a field’s name or type, or a table’s name, to type. **Drag** from a field’s port to another field to relate them. **Right-click** a relationship to change its ends. **Right-click** the board to add a table. **Drag** a field to reorder it, or a table by its name. Click the bin beside a table to remove it with its fields.

```javascript
const entity = (d) => d.kind === "table";
const field = (d) => d.kind === "field";
const keyColor = (d) => (d.key === "PK" ? "#B45309" : d.key === "FK" ? "#2563EB" : "#94A3B8");
const drag = move({ channels: ["x", "y"], mode: "relative" });

const chart = Elicit({
  width: 600, height: 560,
  margins: { top: 16, right: 16, bottom: 16, left: 16 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        kind: { type: "categorical", domain: ["table", "field"] },
        name: { type: "categorical", open: true },
        type: { type: "categorical", open: true },
        key: { type: "categorical", domain: ["PK", "FK", ""] },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        // A table with no fields is 28px tall: its name.
        w: { type: "quantitative", domain: [0, 600], default: 150 },
        h: { type: "quantitative", domain: [0, 600], default: 28 },
      },
      // Each field row sits inside its table.
      nesting: {
        nesting: true,
        fields: { child: { type: "child" }, parent: { type: "parent" } },
      },
      // A relationship joins two field rows. Each end says how many rows
      // it stands for, as a marker name.
      links: {
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          label: { type: "categorical", open: true },
          sourceEnd: { type: "categorical", domain: ["one", "onlyOne", "zeroOrOne"] },
          targetEnd: { type: "categorical", domain: ["many", "oneOrMany", "zeroOrMany"] },
        },
      },
    },
  },
  // No table has a position: the layered layout places them. Each field row
  // finds its place in its table.
  data: {
    nodes: [
      { id: "users", kind: "table", name: "users", w: 150, h: 40 },
      { id: "users.id", kind: "field", name: "id", type: "int", key: "PK", w: 150, h: 22 },
      { id: "users.email", kind: "field", name: "email", type: "text", key: "", w: 150, h: 22 },
      { id: "users.name", kind: "field", name: "name", type: "text", key: "", w: 150, h: 22 },
      { id: "orders", kind: "table", name: "orders", w: 150, h: 40 },
      { id: "orders.id", kind: "field", name: "id", type: "int", key: "PK", w: 150, h: 22 },
      { id: "orders.user_id", kind: "field", name: "user_id", type: "int", key: "FK", w: 150, h: 22 },
      { id: "orders.product_id", kind: "field", name: "product_id", type: "int", key: "FK", w: 164, h: 22 },
      { id: "orders.placed", kind: "field", name: "placed", type: "timestamp", key: "", w: 164, h: 22 },
      { id: "orders.total", kind: "field", name: "total", type: "numeric", key: "", w: 150, h: 22 },
      { id: "products", kind: "table", name: "products", w: 150, h: 40 },
      { id: "products.id", kind: "field", name: "id", type: "int", key: "PK", w: 150, h: 22 },
      { id: "products.seller_id", kind: "field", name: "seller_id", type: "int", key: "FK", w: 150, h: 22 },
      { id: "products.sku", kind: "field", name: "sku", type: "text", key: "", w: 150, h: 22 },
      { id: "products.price", kind: "field", name: "price", type: "numeric", key: "", w: 150, h: 22 },
    ],
    nesting: [
      "users.id", "users.email", "users.name",
      "orders.id", "orders.user_id", "orders.product_id", "orders.placed", "orders.total",
      "products.id", "products.seller_id", "products.sku", "products.price",
    ].map((child) => ({ child, parent: child.split(".")[0] })),
    links: [
      { source: "users.id", target: "orders.user_id", label: "places", sourceEnd: "onlyOne", targetEnd: "zeroOrMany" },
      { source: "products.id", target: "orders.product_id", label: "appears in", sourceEnd: "onlyOne", targetEnd: "zeroOrMany" },
      { source: "users.id", target: "products.seller_id", label: "sells", sourceEnd: "onlyOne", targetEnd: "zeroOrMany" },
    ],
  },
  // Only a table holds rows, and only a field goes in one.
  constraints: [constraints.contain({ parent: entity, child: field })],
  layout: [
    // A table fits its rows, with room at the top for its name.
    layout.hierarchy.contain({ where: entity, padding: { top: 28, right: 0, bottom: 0, left: 0 }, fit: true }),
    // Its rows stack with no gap, each as wide as the table.
    layout.column({ gap: 0, stretch: true }),
    // The tables are placed by the links between their fields.
    layout.network.layered({ table: "links", where: entity, direction: "down", gap: 32, rankGap: 40 }),
    // A table that grows pushes the one below it away.
    layout.dodge({ gap: 24, where: entity, in: "roots" }),
  ],
  marks: [
    // The table: a box you drag by its name. Its rows come with it.
    rect({
      id: "table",
      where: entity,
      cornerRadius: 6,
      fill: "#FFFFFF",
      stroke: "#46596B",
      edits: [
        drag,
        // gesture: "commit" is a gesture no pointer makes: only the UI fires these.
        create({ name: "addTable", gesture: "commit", defaults: { kind: "table", name: "table" } }),
        // Removing a table removes its fields, and their relationships.
        remove({ name: "removeTable", gesture: "commit" }),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
      },
    }),
    // Its name: drag the table by it, or double-click it to rename the table.
    text({
      where: entity,
      fontSize: 12,
      fontWeight: 600,
      fill: "#20414F",
      dy: (d) => -d.h / 2 + 15,
      edits: [drag, editText()],
      channels: { x: { field: "x" }, y: { field: "y" }, text: { field: "name" } },
    }),
    // A field row: a key badge, its name and its type. Links meet it on its
    // left or right side, which is its table's wall. Drag from a side to
    // another field to add a relationship.
    composite({
      id: "field",
      where: field,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        ports: {
          value: ["left", "right"],
          edit: edit.network.connect({
            table: "links",
            defaults: { label: "", sourceEnd: "onlyOne", targetEnd: "zeroOrMany" },
          }),
        },
      },
      parts: [
        rect({
          id: "field/row",
          fill: "#F7F9FB",
          stroke: "#E2E8F0",
          // Drag a field to reorder it, or into another table.
          edits: [
            drag,
            edit.hierarchy.nest(),
            // A field made inside a table joins it.
            create({ name: "addField", gesture: "commit", defaults: { kind: "field", name: "field", type: "text", key: "", h: 22 } }),
            remove({ name: "removeField", gesture: "commit" }),
          ],
          channels: { width: { field: "w", scale: null }, height: { field: "h", scale: null } },
        }),
        text({
          fontSize: 9, fontWeight: 700, fill: keyColor, textAnchor: "middle",
          dx: (d) => -d.w / 2 + 15,
          channels: { text: { field: "key" } },
        }),
        text({
          fontSize: 11, fill: "#1E293B", textAnchor: "start",
          dx: (d) => -d.w / 2 + 30,
          edits: [editText()],
          channels: { text: { field: "name" } },
        }),
        text({
          fontSize: 10, fill: "#64748B", textAnchor: "end",
          dx: (d) => d.w / 2 - 8,
          edits: [editText()],
          channels: { text: { field: "type" } },
        }),
      ],
    }),
    // A relationship: right angles between the two fields. Each end draws the
    // crow's foot its column names.
    link({
      id: "relationship",
      table: "links",
      curve: "orthogonal",
      arrow: "both",
      stroke: "#7C3AED",
      strokeWidth: 1.5,
      fontSize: 10,
      labelBackground: "#EDE9FE",
      labelRadius: 8,
      labelPadding: 4,
      fill: "#5B21B6",
      channels: {
        text: { field: "label" },
        sourceArrow: { field: "sourceEnd" },
        targetArrow: { field: "targetEnd" },
      },
      edits: [
        edit.network.rewire(),
        editText(),
        remove({ name: "unlink", gesture: "commit" }),
      ],
    }),
  ],
});
mount(chart.dom());

// A new field, made just inside the foot of the table: it joins the table as
// its last row.
const addField = (table) => chart.control("addField").emit({ type: "commit", x: table.center.x, y: table.box.y + table.box.height - 4 });

ui.attach(chart, [
  // Beside a table: + at its foot adds a field; the bin removes the table.
  ui.actions({ on: { mark: "table" }, placement: "bottom", items: [{ icon: "plus", label: "Add a field", onClick: addField }] }),
  ui.actions({ on: { mark: "table" }, items: [{ edit: "removeTable", icon: "trash", label: "Remove table", tone: "danger" }] }),
  // Beside a relationship: remove it.
  ui.actions({ on: { mark: "relationship" }, items: [{ edit: "unlink", icon: "trash", label: "Remove relationship" }] }),
  ui.contextMenu({
    items: [
      { edit: "addTable", label: "Add a table" },
      // A marker channel has no scale, so the entry lists its values.
      { channel: "sourceArrow", mark: "relationship", label: "One end", values: ["one", "onlyOne", "zeroOrOne"] },
      { channel: "targetArrow", mark: "relationship", label: "Many end", values: ["many", "oneOrMany", "zeroOrMany"] },
      { edit: "removeField", label: "Remove field" },
      { edit: "unlink", label: "Remove relationship" },
    ],
  }),
], { motion: true });
```

How it is made:

- The **+** under a table is [`ui.actions`](https://elicitjs.github.io/ui.md#actions) with `placement: "bottom"`. It fires `create` (`"addField"`) through [`chart.control`](https://elicitjs.github.io/editing/external-controls.md#how) at a point just inside the table’s foot, so the field joins the table as its last row. `constraints.contain({ parent: entity, child: field })` lets only a table take it.
- The bin beside a table names the table’s `remove`, which removes its fields too. A relationship goes with its field.
- The menu is [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu-rows). `"addTable"` adds a table. A row naming the `sourceArrow` or `targetArrow` channel lists the marker names to pick from.
- Each name and type is a `text` part with `editText()`. See [Editing labels](https://elicitjs.github.io/marks/text.md#editing).

## An architecture diagram

Services sit in groups. `layout.hierarchy.contain({ where, fit: true })` sizes each group to its services, and `layout.column({ stretch: true })` stacks them at one width. `constraints.contain` lets only a group hold others. `edit.hierarchy.nest` on a service moves it into the group you drop it in.

A link joins two services or two groups: here the clients call the backend as a whole. Each link’s label is its protocol. The `link` mark comes last in `marks`, so it paints over the groups.

### Example: An architecture diagram

Services nested in groups. Each group fits its services, and links join services or whole groups.

Try: Hover a group and click **+** under it to add a service. **Right-click** the board to add a group. **Drag** a service into another group. **Drag** from a port to link two services or two groups. **Double-click** a name or a label to type. **Right-click** a service or a link to remove it, or click the bin beside a group.

```javascript
const group = (d) => d.kind === "group";
const box = (d) => d.kind !== "group";
const move2d = move({ channels: ["x", "y"], mode: "relative" });

const chart = Elicit({
  width: 600, height: 360,
  margins: { top: 12, right: 12, bottom: 12, left: 12 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        kind: { type: "categorical", domain: ["group", "service"] },
        title: { type: "categorical", open: true },
        sub: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 150 },
        h: { type: "quantitative", domain: [0, 600], default: 80 },
      },
      // Each service sits in its group.
      nesting: {
        nesting: true,
        fields: { child: { type: "child" }, parent: { type: "parent" } },
      },
      // A call from one box, or a whole group, to another.
      links: {
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          label: { type: "categorical", open: true },
        },
      },
    },
  },
  // Each group is placed by its top-left corner; it grows right and down to fit.
  data: {
    nodes: [
      { id: "clients", kind: "group", title: "Clients", x: 12.85, y: 75.32, w: 148, h: 80 },
      { id: "web", kind: "service", title: "Web app", sub: "React", w: 124, h: 44 },
      { id: "mobile", kind: "service", title: "Mobile app", sub: "iOS and Android", w: 124, h: 44 },
      { id: "backend", kind: "group", title: "Backend", x: 50, y: 83.32, w: 148, h: 80 },
      { id: "auth", kind: "service", title: "Auth", sub: "Sessions, tokens", w: 124, h: 44 },
      { id: "orders", kind: "service", title: "Orders", sub: "REST service", w: 124, h: 44 },
      { id: "payments", kind: "service", title: "Payments", sub: "gRPC service", w: 124, h: 44 },
      { id: "data", kind: "group", title: "Data", x: 87.15, y: 83.32, w: 148, h: 80 },
      { id: "redis", kind: "service", title: "Redis", sub: "Cache", w: 124, h: 44 },
      { id: "postgres", kind: "service", title: "Postgres", sub: "Orders, users", w: 124, h: 44 },
      { id: "kafka", kind: "service", title: "Kafka", sub: "Event log", w: 124, h: 44 },
    ],
    nesting: [
      { child: "web", parent: "clients" },
      { child: "mobile", parent: "clients" },
      { child: "auth", parent: "backend" },
      { child: "orders", parent: "backend" },
      { child: "payments", parent: "backend" },
      { child: "redis", parent: "data" },
      { child: "postgres", parent: "data" },
      { child: "kafka", parent: "data" },
    ],
    links: [
      { source: "clients", target: "backend", label: "HTTPS" },
      { source: "auth", target: "redis", label: "sessions" },
      { source: "orders", target: "postgres", label: "SQL" },
      { source: "payments", target: "kafka", label: "events" },
    ],
  },
  constraints: [
    // Only a group holds services.
    constraints.contain({ parent: group }),
  ],
  layout: [
    // A group fits its services, with room at the top for its name.
    layout.hierarchy.contain({ where: group, padding: { top: 30, right: 12, bottom: 12, left: 12 }, fit: true }),
    // Its services stack, each as wide as the widest.
    layout.column({ gap: 10, stretch: true }),
  ],
  marks: [
    // A group: a tinted box you drag by its name. Its services come with it.
    // The box and its name are parts of one glyph, so the icons and the menu
    // on either are the group's.
    composite({
      id: "group",
      where: group,
      channels: { x: { field: "x" }, y: { field: "y" } },
      parts: [
        rect({
          id: "group/box",
          cornerRadius: 10,
          fill: "#EEF2F7",
          stroke: "#CBD5E1",
          edits: [
            move2d,
            // gesture: "commit" is a gesture no pointer makes: only the UI fires these.
            create({ name: "addGroup", gesture: "commit", defaults: { kind: "group", title: "Group", sub: "" } }),
            // Removing a group removes its services, and their calls.
            remove({ name: "removeGroup", gesture: "commit" }),
          ],
          channels: {
            x: { field: "x" },
            width: { field: "w", scale: null },
            height: { field: "h", scale: null },
            // A link may start or end at a whole group, on its sides: its foot is the +'s.
            ports: { value: ["left", "right"], edit: edit.network.connect({ table: "links", defaults: { label: "" } }) },
          },
        }),
        // Its name: drag the group by it, or double-click it to rename the group.
        text({
          fontSize: 11,
          fontWeight: 600,
          fill: "#475569",
          textAnchor: "start",
          dx: (d) => -d.w / 2 + 12,
          dy: (d) => -d.h / 2 + 17,
          edits: [move2d, editText()],
          channels: { text: { field: "title" } },
        }),
      ],
    }),
    // A service: a card with a name and a line under it. Drag it to another group.
    composite({
      id: "service",
      where: box,
      channels: { x: { field: "x" }, y: { field: "y" } },
      parts: [
        rect({
          cornerRadius: 6,
          fill: "#FFFFFF",
          stroke: "#94A3B8",
          edits: [
            move2d,
            edit.hierarchy.nest(),
            editText(),
            // A service made inside a group joins it.
            create({ name: "addService", gesture: "commit", defaults: { kind: "service", title: "Service", sub: "What it does", w: 124, h: 44 } }),
            remove({ name: "removeService", gesture: "commit" }),
          ],
          channels: {
            x: { field: "x" },
            width: { field: "w", scale: null },
            height: { field: "h", scale: null },
            text: { field: "title" },
            ports: { value: true, edit: edit.network.connect({ table: "links", defaults: { label: "" } }) },
          },
        }),
        text({ fontSize: 12, fontWeight: 600, fill: "#0F172A", dy: -7, channels: { text: { field: "title" } } }),
        text({ fontSize: 10, fill: "#64748B", dy: 9, channels: { text: { field: "sub" } } }),
      ],
    }),
    // A call: right angles between the boxes, its protocol on it.
    link({
      id: "call",
      table: "links",
      curve: "orthogonal",
      cornerRadius: 6,
      stroke: "#2563EB",
      strokeWidth: 1.5,
      fill: "#1D4ED8",
      fontSize: 10,
      labelBackground: "#DBEAFE",
      labelRadius: 6,
      labelPadding: 4,
      labelOpacity: 1,
      channels: { text: { field: "label" } },
      edits: [edit.network.rewire(), editText(), remove({ name: "unlink", gesture: "commit" })],
    }),
  ],
});
mount(chart.dom());

// A new service, made just inside the foot of the group: it joins the group
// in the last place.
const addService = (group) => chart.control("addService").emit({ type: "commit", x: group.center.x, y: group.box.y + group.box.height - 6 });

ui.attach(chart, [
  // Beside a group: + at its foot adds a service; the bin removes the group.
  ui.actions({ on: { mark: "group/box" }, placement: "bottom", items: [{ icon: "plus", label: "Add a service", onClick: addService }] }),
  ui.actions({ on: { mark: "group/box" }, items: [{ edit: "removeGroup", icon: "trash", label: "Remove group", tone: "danger" }] }),
  // Beside a call: remove it.
  ui.actions({ on: { mark: "call" }, items: [{ edit: "unlink", icon: "trash", label: "Remove call" }] }),
  ui.contextMenu({
    items: [
      { edit: "addGroup", label: "Add a group" },
      // On a group: a service where you clicked, inside the group.
      { label: "Add a service", icon: "plus", on: { mark: "group" }, onSelect: ({ point }) => chart.control("addService").emit({ type: "commit", ...point }) },
      { edit: "removeService", label: "Remove service" },
      { edit: "unlink", label: "Remove call" },
    ],
  }),
], { motion: true });
```

How it is made:

- The group is a `composite` of its box and its title, so the icons and the menu on either belong to the group. [`ui.actions`](https://elicitjs.github.io/ui.md#actions) on the box part, `"group/box"`, draws **+** under it and a bin beside it.
- **+** fires `create` (`"addService"`) just inside the group’s foot, so the service joins the group. The bin names the group’s `remove`, which removes its services and their calls.
- The menu is [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu-rows), with `"addGroup"`, an `onSelect` row that fires `"addService"` at the point you clicked in a group, and the `remove` edits.

## A node editor

Each node lists its inputs, outputs and settings as rows nested in it, and a wire joins an output row to an input row. The `wires` table is directed, and `ports: { value: { out: ["right"] } }` on an output and `{ in: ["left"] }` on an input make each wire run from an output to an input. A setting row draws its value in a field you type in.

`constraints.unique({ table: "wires", field: "target" })` lets an input take one wire. `edit.network.rewire({ channels: ["target"] })` unplugs a wire at its input only, so a drag from an output always starts a new wire.

### Example: A node editor

Inputs, outputs and settings are rows in each node. Add a node from the menu's palette, and a row from a node's + or menu.

Try: **Right-click** the board and pick **Filter** or **Mean** to add a node with its rows. Hover a node and click **+** under it to add an input. **Right-click** a node to add an output or a setting, or a row to remove it. **Drag** from an output’s socket to an input, or a wire’s input end away to unplug it. **Double-click** a name or a setting’s value to type. Click the bin beside a node to remove it.

```javascript
const box = (d) => d.kind === "node";
const input = (d) => d.kind === "in";
const output = (d) => d.kind === "out";
const param = (d) => d.kind === "param";
const drag = move({ channels: ["x", "y"], mode: "relative" });

// A socket: a dot on the row's edge, where its wires meet it.
const socket = (dx) => text({ text: "●", fontSize: 11, fill: "#F59E0B", dx });

const chart = Elicit({
  width: 600, height: 360,
  margins: { top: 12, right: 12, bottom: 12, left: 12 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        kind: { type: "categorical", domain: ["node", "in", "out", "param"] },
        name: { type: "categorical", open: true },
        value: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 150 },
        h: { type: "quantitative", domain: [0, 600], default: 60 },
      },
      // Each input, output and setting is a row inside its node.
      nesting: {
        nesting: true,
        fields: { child: { type: "child" }, parent: { type: "parent" } },
      },
      // A wire runs from an output row to an input row.
      wires: {
        directed: true,
        fields: { source: { type: "source" }, target: { type: "target" } },
      },
    },
  },
  // Each node is placed by its top-left corner; it grows down to fit its rows.
  data: {
    nodes: [
      { id: "csv", kind: "node", name: "Read CSV", x: 13, y: 70.23, w: 150, h: 60 },
      { id: "csv.file", kind: "param", name: "file", value: "sales.csv", w: 150, h: 26 },
      { id: "csv.table", kind: "out", name: "table", w: 150, h: 26 },
      { id: "filter", kind: "node", name: "Filter", x: 50, y: 88.13, w: 150, h: 60 },
      { id: "filter.in", kind: "in", name: "table", w: 150, h: 26 },
      { id: "filter.where", kind: "param", name: "where", value: "region = EU", w: 150, h: 26 },
      { id: "filter.out", kind: "out", name: "rows", w: 150, h: 26 },
      { id: "mean", kind: "node", name: "Mean", x: 50, y: 43.47, w: 150, h: 60 },
      { id: "mean.in", kind: "in", name: "values", w: 150, h: 26 },
      { id: "mean.out", kind: "out", name: "mean", w: 150, h: 26 },
      { id: "plot", kind: "node", name: "Plot", x: 87, y: 64.29, w: 150, h: 60 },
      { id: "plot.data", kind: "in", name: "data", w: 150, h: 26 },
      { id: "plot.rule", kind: "in", name: "rule at", w: 150, h: 26 },
      { id: "plot.mark", kind: "param", name: "mark", value: "bar", w: 150, h: 26 },
    ],
    nesting: [
      "csv.file", "csv.table",
      "filter.in", "filter.where", "filter.out",
      "mean.in", "mean.out",
      "plot.data", "plot.rule", "plot.mark",
    ].map((child) => ({ child, parent: child.split(".")[0] })),
    wires: [
      { source: "csv.table", target: "filter.in" },
      { source: "csv.table", target: "mean.in" },
      { source: "filter.out", target: "plot.data" },
      { source: "mean.out", target: "plot.rule" },
    ],
  },
  constraints: [
    // An input takes one wire.
    constraints.unique({ table: "wires", field: "target" }),
    // Only a node holds rows.
    constraints.contain({ parent: box }),
  ],
  layout: [
    // A node fits its rows, with room at the top for its name.
    layout.hierarchy.contain({ where: box, padding: { top: 32, right: 0, bottom: 6, left: 0 }, fit: true }),
    layout.column({ gap: 0, stretch: true }),
  ],
  marks: [
    // A node: a dark card you drag by its name. Its rows come with it. The
    // card and its name are parts of one glyph, so the icons and the menu on
    // either are the node's.
    composite({
      id: "node",
      where: box,
      channels: { x: { field: "x" }, y: { field: "y" } },
      parts: [
        rect({
          id: "node/card",
          cornerRadius: 8,
          fill: "#1E293B",
          stroke: "#334155",
          edits: [
            drag,
            // gesture: "commit" is a gesture no pointer makes: only the UI fires these.
            create({ name: "addFilter", gesture: "commit", defaults: { kind: "node", name: "Filter" } }),
            create({ name: "addMean", gesture: "commit", defaults: { kind: "node", name: "Mean" } }),
            // Removing a node removes its rows, and their wires.
            remove({ name: "removeNode", gesture: "commit" }),
          ],
          channels: { width: { field: "w", scale: null }, height: { field: "h", scale: null } },
        }),
        text({
          fontSize: 12,
          fontWeight: 600,
          fill: "#F8FAFC",
          textAnchor: "start",
          dx: (d) => -d.w / 2 + 12,
          dy: (d) => -d.h / 2 + 17,
          edits: [drag, editText()],
          channels: { text: { field: "name" } },
        }),
      ],
    }),
    // A wire leaves an output's right side and meets an input's left side.
    // gap: 0 keeps every wire of a socket on its dot.
    link({
      table: "wires",
      curve: "bezier",
      arrow: "none",
      gap: 0,
      stroke: "#F59E0B",
      strokeWidth: 1.5,
      // Unplug a wire at its input. An output keeps its socket free, so you can
      // drag another wire out of it.
      edits: [edit.network.rewire({ channels: ["target"] })],
    }),
    // An input: a socket on its left edge. Drop a wire on it. Drag the row to
    // move it up or down, or to another node; double-click it to rename it.
    composite({
      id: "input",
      where: input,
      channels: { x: { field: "x" }, y: { field: "y" } },
      parts: [
        rect({
          fill: "transparent",
          // A row made inside a node joins it.
          edits: [
            drag,
            edit.hierarchy.nest(),
            editText(),
            create({ name: "addInput", gesture: "commit", defaults: { kind: "in", name: "input", h: 26 } }),
            remove({ name: "removeInput", gesture: "commit" }),
          ],
          channels: {
            width: { field: "w", scale: null },
            height: { field: "h", scale: null },
            text: { field: "name" },
            ports: { value: { in: ["left"] }, edit: edit.network.connect({ table: "wires" }) },
          },
        }),
        socket((d) => -d.w / 2),
        text({ fontSize: 11, fill: "#CBD5E1", textAnchor: "start", dx: (d) => -d.w / 2 + 14, channels: { text: { field: "name" } } }),
      ],
    }),
    // An output: a socket on its right edge. Drag from it to an input.
    composite({
      id: "output",
      where: output,
      channels: { x: { field: "x" }, y: { field: "y" } },
      parts: [
        rect({
          fill: "transparent",
          edits: [
            drag,
            edit.hierarchy.nest(),
            editText(),
            create({ name: "addOutput", gesture: "commit", defaults: { kind: "out", name: "output", h: 26 } }),
            remove({ name: "removeOutput", gesture: "commit" }),
          ],
          channels: {
            width: { field: "w", scale: null },
            height: { field: "h", scale: null },
            text: { field: "name" },
            ports: { value: { out: ["right"] }, edit: edit.network.connect({ table: "wires" }) },
          },
        }),
        socket((d) => d.w / 2),
        text({ fontSize: 11, fill: "#CBD5E1", textAnchor: "end", dx: (d) => d.w / 2 - 14, channels: { text: { field: "name" } } }),
      ],
    }),
    // A setting: a field with its name, and a value you double-click to type.
    composite({
      id: "setting",
      where: param,
      channels: { x: { field: "x" }, y: { field: "y" } },
      parts: [
        rect({
          fill: "transparent",
          edits: [
            drag,
            edit.hierarchy.nest(),
            create({ name: "addSetting", gesture: "commit", defaults: { kind: "param", name: "where", value: "x > 0", h: 26 } }),
            remove({ name: "removeSetting", gesture: "commit" }),
          ],
          channels: { width: { field: "w", scale: null }, height: { field: "h", scale: null } },
        }),
        rect({
          fill: "#0F172A",
          stroke: "#334155",
          cornerRadius: 4,
          channels: { width: { value: 130 }, height: { value: 20 } },
        }),
        text({ fontSize: 11, fill: "#94A3B8", textAnchor: "start", dx: -57, channels: { text: { field: "name" } } }),
        text({
          fontSize: 11,
          fill: "#F8FAFC",
          textAnchor: "end",
          dx: 57,
          edits: [editText()],
          channels: { text: { field: "value" } },
        }),
      ],
    }),
  ],
});
mount(chart.dom());

// A new row, made inside the node: it joins it. An input goes under the title,
// above the other rows; any other row under them all.
const ADD = { in: "addInput", out: "addOutput", param: "addSetting" };
const addRow = (node, kind) => {
  const card = chart.scene({ mark: "node/card", index: node })[0].box;
  const y = kind === "in" ? card.y + 33 : card.y + card.height - 4;
  chart.control(ADD[kind]).emit({ type: "commit", x: card.x + card.width / 2, y });
};

// The palette: each kind of node and the rows it starts with, as one undo step.
const PALETTE = {
  addFilter: [["in", "table"], ["param", "where"], ["out", "rows"]],
  addMean: [["in", "values"], ["out", "mean"]],
};
const addNode = (kind, at) => {
  const end = chart.transaction();
  chart.control(kind).emit({ type: "commit", ...at });
  const node = chart.getData().nodes.length - 1;
  for (const [row, name] of PALETTE[kind]) {
    addRow(node, row);
    chart.set("name", name, { index: chart.getData().nodes.length - 1, table: "nodes" });
  }
  end();
};

ui.attach(chart, [
  // Beside a node: + at its foot adds an input; the bin removes the node.
  ui.actions({
    on: { mark: "node/card" },
    placement: "bottom",
    items: [{ icon: "plus", label: "Add an input", onClick: (node) => addRow(node.index, "in") }],
  }),
  ui.actions({ on: { mark: "node/card" }, items: [{ edit: "removeNode", icon: "trash", label: "Remove node", tone: "danger" }] }),
  ui.contextMenu({
    items: [
      // On empty space: the palette.
      { heading: "Add a node", on: "plane" },
      { label: "Filter", icon: "plus", on: "plane", onSelect: ({ point }) => addNode("addFilter", point) },
      { label: "Mean", icon: "plus", on: "plane", onSelect: ({ point }) => addNode("addMean", point) },
      // On a node: add a row of each kind.
      { label: "Add an input", icon: "plus", on: { mark: "node" }, onSelect: ({ view }) => addRow(view.index, "in") },
      { label: "Add an output", icon: "plus", on: { mark: "node" }, onSelect: ({ view }) => addRow(view.index, "out") },
      { label: "Add a setting", icon: "plus", on: { mark: "node" }, onSelect: ({ view }) => addRow(view.index, "param") },
      // On a row: remove it.
      { edit: "removeInput", label: "Remove input" },
      { edit: "removeOutput", label: "Remove output" },
      { edit: "removeSetting", label: "Remove setting" },
    ],
  }),
], { motion: true });
```

How it is made:

- Each kind of row has its own `create`, on the mark that draws it. **+** and the menu fire it at a point inside the node: under the title for an input, at the foot for an output or a setting.
- The palette is two `onSelect` rows of [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu-rows) with `on: "plane"`. Each fires the node’s `create`, then adds its starting rows, in one transaction.
- The bin is [`ui.actions`](https://elicitjs.github.io/ui.md#actions) naming the node’s `remove`, which removes its rows and their wires.

## A statechart

States nest in a composite state, drawn as a container. A transition’s `event` column is its label. A link from the container, `stop`, leaves every state inside it.

The links table has `selfLoops: true`, so a state may lead back to itself. `curve: "bezier"` with `dock: "side"` keeps the two transitions between a pair apart. A loop takes the side of its state with the most room, here below it and clear of the container’s title. See [Curves](https://elicitjs.github.io/marks/network/links.md#curves).

### Example: A statechart

States nested in a composite state. Transitions are curved links labelled with their event, and seek is a self-loop.

Try: Bring the pointer to a state’s edge and click **+** to add a state with a transition to it. Hover the container and click **+** under it to add a state inside. **Right-click** the board to add a state or a composite state. **Drag** a state into or out of the container. **Drag** from a port to add a transition. **Double-click** a state or an event to rename it. **Right-click** a state or a transition to remove it.

```javascript
const group = (d) => d.kind === "group";
const state = (d) => d.kind === "state";
const initial = (d) => d.kind === "initial";
const final = (d) => d.kind === "final";
const move2d = move({ channels: ["x", "y"], mode: "relative" });

const chart = Elicit({
  width: 600, height: 340,
  margins: { top: 12, right: 12, bottom: 12, left: 12 },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        kind: { type: "categorical", domain: ["initial", "state", "group", "final"] },
        label: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600], default: 120 },
        h: { type: "quantitative", domain: [0, 600], default: 80 },
      },
      // A state inside a state.
      nesting: {
        nesting: true,
        fields: { child: { type: "child" }, parent: { type: "parent" } },
      },
      // An event moves the machine from one state to another, or back to itself.
      transitions: {
        directed: true,
        selfLoops: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          event: { type: "categorical", open: true },
          // The side an end leaves or meets, or null to face the other state.
          fromSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
          toSide: { type: "categorical", domain: ["top", "right", "bottom", "left"] },
        },
      },
    },
  },
  data: {
    nodes: [
      { id: "init", kind: "initial", label: "", x: 4.2, y: 61.69 },
      { id: "idle", kind: "state", label: "Idle", x: 26, y: 61.69 },
      { id: "off", kind: "final", label: "", x: 26, y: 32.04 },
      { id: "active", kind: "group", label: "Active", x: 70, y: 64.15, w: 120, h: 80 },
      { id: "playing", kind: "state", label: "Playing", x: 57.3, y: 49.96 },
      { id: "paused", kind: "state", label: "Paused", x: 57.3, y: 81.63 },
      { id: "buffering", kind: "state", label: "Buffering", x: 85.1, y: 49.96 },
    ],
    nesting: [
      { child: "playing", parent: "active" },
      { child: "paused", parent: "active" },
      { child: "buffering", parent: "active" },
    ],
    transitions: [
      { source: "init", target: "idle", event: "" },
      { source: "idle", target: "playing", event: "play" },
      { source: "playing", target: "paused", event: "pause" },
      { source: "paused", target: "playing", event: "resume" },
      { source: "playing", target: "buffering", event: "stall" },
      { source: "buffering", target: "playing", event: "ready" },
      { source: "playing", target: "playing", event: "seek" },
      // From the group's edge: stop leaves whichever state inside is current.
      { source: "active", target: "idle", event: "stop" },
      { source: "idle", target: "off", event: "quit" },
    ],
  },
  constraints: [
    constraints.contain({ parent: group }),
  ],
  layout: [
    // The group fits its states, with room at the top for its name.
    layout.hierarchy.contain({ where: group, padding: { top: 30, right: 20, bottom: 56, left: 20 }, fit: true }),
  ],
  marks: [
    // A composite state: its box and its name are parts of one glyph, so the
    // icons and the menu on either are the group's.
    composite({
      id: "group",
      where: group,
      channels: { x: { field: "x" }, y: { field: "y" } },
      parts: [
        rect({
          id: "group/box",
          cornerRadius: 16,
          fill: "#FFF1F2",
          stroke: "#FDA4AF",
          edits: [
            move2d,
            // gesture: "commit" is a gesture no pointer makes: only the UI fires these.
            create({ name: "addGroup", gesture: "commit", defaults: { kind: "group", label: "Composite" } }),
            // Removing a composite removes the states inside it, and their transitions.
            remove({ name: "removeGroup", gesture: "commit" }),
          ],
          channels: { width: { field: "w", scale: null }, height: { field: "h", scale: null } },
        }),
        // Its name: drag the group by it, or double-click it to rename the group.
        text({
          fontSize: 11,
          fontWeight: 600,
          fill: "#9F1239",
          textAnchor: "start",
          dx: (d) => -d.w / 2 + 16,
          dy: (d) => -d.h / 2 + 17,
          edits: [move2d, editText()],
          channels: { text: { field: "label" } },
        }),
      ],
    }),
    // A state: a rounded box you type in. Drag it into or out of Active.
    sticker({
      id: "state",
      where: state,
      fill: "#FFFFFF",
      stroke: "#E11D48",
      strokeWidth: 1.5,
      fontSize: 12,
      padding: 9,
      cornerRadius: 14,
      minWidth: 84,
      edits: [
        move2d,
        edit.hierarchy.nest(),
        editText(),
        // A state made inside a composite joins it.
        create({ name: "addState", gesture: "commit", defaults: { kind: "state", label: "New state" } }),
        remove({ name: "removeState", gesture: "commit" }),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        ports: { value: true, edit: edit.network.connect({ name: "link", table: "transitions", defaults: { event: "event" } }) },
      },
    }),
    // Where the machine starts: a dot.
    point({
      where: initial,
      size: 7,
      fill: "#9F1239",
      channels: { x: { field: "x", edit: move2d }, y: { field: "y" } },
    }),
    // Where it ends: a dot in a ring.
    composite({
      where: final,
      channels: { x: { field: "x" }, y: { field: "y" } },
      parts: [
        point({ size: 10, fill: "#FFFFFF", stroke: "#9F1239", strokeWidth: 1.5, channels: { x: { field: "x", edit: move2d } } }),
        point({ size: 5.5, fill: "#9F1239" }),
      ],
    }),
    // A transition: a straight or bowed line, its event on it.
    link({
      table: "transitions",
      curve: "bezier",
      dock: "side",
      gap: 26,
      stroke: "#64748B",
      strokeWidth: 1.5,
      fill: "#334155",
      fontSize: 11,
      labelBackground: "#FFFFFF",
      labelRadius: 6,
      labelPadding: 3,
      labelOpacity: 1,
      channels: {
        text: { field: "event" },
        sourceSide: { field: "fromSide" },
        targetSide: { field: "toSide" },
      },
      edits: [
        edit.network.rewire({ name: "rewire" }),
        editText(),
        edit.network.reverse({ name: "reverse", gesture: "commit" }),
        remove({ name: "unlink", gesture: "commit" }),
      ],
    }),
  ],
});
mount(chart.dom());

// A new state, made just inside the foot of a composite: it joins it.
const addInside = (group) => chart.control("addState").emit({ type: "commit", x: group.center.x, y: group.box.y + group.box.height - 20 });

ui.attach(chart, [
  // + at a state's port adds a state and a transition to it. A transition's
  // icons reverse it, put a state on it or remove it.
  ui.network({ edits: { create: "addState", remove: "removeState" }, menu: false }),
  // Beside a composite: + at its foot adds a state inside; the bin removes it.
  ui.actions({ on: { mark: "group/box" }, placement: "bottom", items: [{ icon: "plus", label: "Add a state inside", onClick: addInside }] }),
  ui.actions({ on: { mark: "group/box" }, items: [{ edit: "removeGroup", icon: "trash", label: "Remove composite", tone: "danger" }] }),
  ui.contextMenu({
    items: [
      { edit: "addState", label: "Add a state" },
      { edit: "addGroup", label: "Add a composite state" },
      { label: "Add a state here", icon: "plus", on: { mark: "group" }, onSelect: ({ point }) => chart.control("addState").emit({ type: "commit", ...point }) },
      { edit: "reverse", label: "Reverse", icon: "swap" },
      { edit: "unlink", label: "Remove transition" },
      { edit: "removeState", label: "Remove state" },
    ],
  }),
], { motion: true });
```

How it is made:

- [`ui.network`](https://elicitjs.github.io/marks/network/ui.md) draws the icons at a state’s ports and on a transition, from the named `connect`, `create`, `rewire`, `reverse` and `remove` edits.
- **+** under the container and the bin beside it are [`ui.actions`](https://elicitjs.github.io/ui.md#actions) on `"group/box"`. **+** fires `"addState"` at a point inside the container, so the state joins it. The bin names the container’s `remove`, which removes the states inside it.
- The menu is [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu).

## Swimlanes

Each lane is a container row, and each step nests in the lane of the team that does it. `constraints.contain({ parent: lane, child: step })` lets only a lane hold a step. The dataset’s `lock` keeps the lanes and their headers in place. `layout.dodge({ in: "containers" })` moves a step off any step it lands on in its lane.

A link crosses the walls of the containers that hold its two ends, so a flow joins two steps in neighbouring lanes. A flow between two lanes further apart crosses the lanes between them, and keeps off the steps they hold. Order the lanes by who hands work to whom.

A step here is free in x and y inside its lane, and a lane can hold steps one above another. To keep every step on its lane’s line, see [Swimlanes on a band scale](#swimlanes-band).

### Example: Swimlanes

Steps nested in locked lanes. Drag a step into another lane to hand it to that team.

Try: Hover a lane and click **+** beside its header to add a step. **Right-click** a lane to add a step where you clicked. **Drag** a step into another lane. **Drag** from a port to link two steps. **Double-click** a step to type. **Right-click** a step or a flow to remove it.

```javascript
const lane = (d) => d.kind === "lane";
const header = (d) => d.kind === "header";
const step = (d) => d.kind === "step";

const chart = Elicit({
  width: 600, height: 300,
  margins: { top: 12, right: 12, bottom: 12, left: 12 },
  axes: false,
  // The lanes and their headers are the frame: only the steps move.
  lock: (d, i, table) => table === "nodes" && d.kind !== "step",
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        kind: { type: "categorical", domain: ["header", "lane", "step"] },
        label: { type: "categorical", open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
        w: { type: "quantitative", domain: [0, 600] },
        h: { type: "quantitative", domain: [0, 400] },
      },
      // Which lane each step is in: who does it.
      nesting: {
        nesting: true,
        fields: { child: { type: "child" }, parent: { type: "parent" } },
      },
      flows: {
        directed: true,
        fields: { source: { type: "source" }, target: { type: "target" } },
      },
    },
  },
  data: {
    nodes: [
      { id: "h1", kind: "header", label: "Customer", x: 8.33, y: 83.33, w: 96, h: 92 },
      { id: "h2", kind: "header", label: "Support", x: 8.33, y: 50, w: 96, h: 92 },
      { id: "h3", kind: "header", label: "Engineering", x: 8.33, y: 16.67, w: 96, h: 92 },
      { id: "customer", kind: "lane", label: "", x: 58.33, y: 83.33, w: 480, h: 92 },
      { id: "support", kind: "lane", label: "", x: 58.33, y: 50, w: 480, h: 92 },
      { id: "eng", kind: "lane", label: "", x: 58.33, y: 16.67, w: 480, h: 92 },
      { id: "report", kind: "step", label: "Report a bug", x: 25, y: 83.33 },
      { id: "triage", kind: "step", label: "Triage", x: 41.67, y: 50 },
      { id: "fix", kind: "step", label: "Fix and test", x: 58.33, y: 16.67 },
      { id: "tell", kind: "step", label: "Tell the customer", x: 75, y: 50 },
      { id: "confirm", kind: "step", label: "Confirm the fix", x: 91.67, y: 83.33 },
    ],
    nesting: [
      { child: "report", parent: "customer" },
      { child: "triage", parent: "support" },
      { child: "fix", parent: "eng" },
      { child: "tell", parent: "support" },
      { child: "confirm", parent: "customer" },
    ],
    flows: [
      { source: "report", target: "triage" },
      { source: "triage", target: "fix" },
      { source: "fix", target: "tell" },
      { source: "tell", target: "confirm" },
    ],
  },
  constraints: [
    // A step goes in a lane.
    constraints.contain({ parent: lane, child: step }),
  ],
  layout: [
    // No `fit`: each lane keeps its size, and its steps stay inside it.
    layout.hierarchy.contain({ padding: 8 }),
    // Steps in a lane keep apart. The lanes tile the plot, so they take no part.
    layout.dodge({ gap: 12, in: "containers" }),
  ],
  marks: [
    rect({
      id: "lane",
      where: lane,
      fill: "#FFFFFF",
      stroke: "#E2E8F0",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
      },
    }),
    // A lane's header: who does the steps in it.
    rect({
      where: header,
      fill: "#F1F5F9",
      stroke: "#E2E8F0",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { field: "w", scale: null },
        height: { field: "h", scale: null },
      },
    }),
    text({
      where: header,
      fontSize: 11,
      fontWeight: 600,
      fill: "#334155",
      // Above the middle, clear of the + beside it.
      dy: -18,
      channels: { x: { field: "x" }, y: { field: "y" }, text: { field: "label" } },
    }),
    // A step: drag it to another lane to hand it to someone else.
    sticker({
      where: step,
      fill: "#ECFDF5",
      stroke: "#059669",
      fontSize: 11,
      padding: 8,
      cornerRadius: 6,
      minWidth: 84,
      maxWidth: 84,
      minHeight: 44,
      edits: [
        move({ channels: ["x", "y"], mode: "relative" }),
        edit.hierarchy.nest(),
        editText({ multiline: true }),
        // gesture: "commit" is a gesture no pointer makes: only the UI fires these.
        // A step made inside a lane joins it.
        create({ name: "addStep", gesture: "commit", defaults: { kind: "step", label: "New step" } }),
        remove({ name: "removeStep", gesture: "commit" }),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        ports: { value: true, edit: edit.network.connect({ table: "flows" }) },
      },
    }),
    link({
      id: "flow",
      table: "flows",
      curve: "orthogonal",
      cornerRadius: 6,
      stroke: "#64748B",
      strokeWidth: 1.5,
      edits: [edit.network.rewire(), remove({ name: "unlink", gesture: "commit" })],
    }),
  ],
});
mount(chart.dom());

// A new step at a point in a lane: it joins the lane.
const addStep = (at) => chart.control("addStep").emit({ type: "commit", ...at });

ui.attach(chart, [
  // Beside a lane's header: + adds a step at the start of the lane.
  ui.actions({
    on: { mark: "lane" },
    placement: "left",
    items: [{ icon: "plus", label: "Add a step", onClick: (lane) => addStep({ x: lane.box.x + 60, y: lane.center.y }) }],
  }),
  // Beside a flow: remove it.
  ui.actions({ on: { mark: "flow" }, items: [{ edit: "unlink", icon: "trash", label: "Remove flow" }] }),
  ui.contextMenu({
    items: [
      { label: "Add a step here", icon: "plus", on: { mark: "lane" }, onSelect: ({ point }) => addStep(point) },
      { edit: "removeStep", label: "Remove step" },
      { edit: "unlink", label: "Remove flow" },
    ],
  }),
], { motion: true });
```

How it is made:

- **+** is [`ui.actions`](https://elicitjs.github.io/ui.md#actions) on the lane with `placement: "left"`. It fires `create` (`"addStep"`) at a point inside the lane, so the step joins it.
- The menu is [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu-rows). Its *Add a step here* row is an `onSelect` that adds the step at the point you clicked.

## Swimlanes on a band scale

Here the lane is a column. Each step row has a `lane`, and `y: { field: "lane" }` puts it on a band scale, so a step sits on its lane’s centre line. `move` inverts a drag through that scale: drop a step in another lane and its `lane` changes. `create` inverts a point the same way, so a new step takes the lane under the pointer. See [Notes on a scale](https://elicitjs.github.io/marks/sticker.md#lanes).

The lanes are the column’s domain. On the `y` channel, `scale: { padding: 0, reverse: true }` makes the bands fill the plot and puts the first lane at the top. The y axis names the lanes, and `grid({ channel: "y", bandPosition: 0 })` draws a line at the edge of each band. `constraints.spacing({ field: "x", min: 20, series: "lane" })` keeps the steps of one lane apart, with `min` in the units of `x`.

Choose between the two by what `getData()` should return. With lanes as containers, the nodes table holds the lanes and headers beside the steps, and a nesting row names each step’s lane. On a band scale the nodes table holds only steps, and each row names its lane.

### Example: Swimlanes on a band scale

The lane is a column on a band scale. Drag a step across a line to hand it to that team.

Try: **Drag** a step into another lane. **Right-click** a lane to add a step there. **Drag** from a port to link two steps. **Double-click** a step to type. **Right-click** a step or a flow to remove it.

```javascript
const chart = Elicit({
  width: 600, height: 300,
  margins: { top: 12, right: 12, bottom: 12, left: 100 },
  // The y axis names the lanes.
  axes: { x: false, y: { line: false, tickSize: 0, fontSize: 11 } },
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        label: { type: "categorical", open: true },
        // Who does the step. The lanes are this column's domain, top lane first.
        lane: { type: "categorical", domain: ["Customer", "Support", "Engineering"] },
        x: { type: "quantitative", domain: [0, 100] },
      },
      flows: {
        directed: true,
        fields: { source: { type: "source" }, target: { type: "target" } },
      },
    },
  },
  data: {
    nodes: [
      { id: "report", label: "Report a bug", lane: "Customer", x: 10 },
      { id: "triage", label: "Triage", lane: "Support", x: 30 },
      { id: "fix", label: "Fix and test", lane: "Engineering", x: 50 },
      { id: "tell", label: "Tell the customer", lane: "Support", x: 70 },
      { id: "confirm", label: "Confirm the fix", lane: "Customer", x: 90 },
    ],
    flows: [
      { source: "report", target: "triage" },
      { source: "triage", target: "fix" },
      { source: "fix", target: "tell" },
      { source: "tell", target: "confirm" },
    ],
  },
  constraints: [
    // Steps in one lane keep 20 apart on x: a step's width and a gap.
    constraints.spacing({ field: "x", min: 20, series: "lane" }),
  ],
  marks: [
    // A line between lanes: the y grid, at the edge of each band.
    grid({ channel: "y", bandPosition: 0 }),
    // A step sits on its lane's band. Drag it across a line to hand it over.
    sticker({
      id: "step",
      fill: "#ECFDF5",
      stroke: "#059669",
      fontSize: 11,
      padding: 8,
      cornerRadius: 6,
      minWidth: 84,
      maxWidth: 84,
      minHeight: 44,
      edits: [
        move({ channels: ["x", "y"], mode: "relative" }),
        editText({ multiline: true }),
        // gesture: "commit" is a gesture no pointer makes: only the UI fires these.
        // A step made at a point takes the lane under it.
        create({ name: "addStep", gesture: "commit", defaults: { label: "New step" } }),
        remove({ name: "removeStep", gesture: "commit" }),
      ],
      channels: {
        x: { field: "x" },
        // Lanes fill the plot, and the first lane is at the top.
        y: { field: "lane", scale: { padding: 0, reverse: true } },
        text: { field: "label" },
        ports: { value: true, edit: edit.network.connect({ table: "flows" }) },
      },
    }),
    link({
      id: "flow",
      table: "flows",
      curve: "orthogonal",
      cornerRadius: 6,
      stroke: "#64748B",
      strokeWidth: 1.5,
      edits: [edit.network.rewire(), remove({ name: "unlink", gesture: "commit" })],
    }),
  ],
});
mount(chart.dom());

ui.attach(chart, [
  // Beside a flow: remove it.
  ui.actions({ on: { mark: "flow" }, items: [{ edit: "unlink", icon: "trash", label: "Remove flow" }] }),
  ui.contextMenu({
    items: [
      // On the board: a new step where you clicked, in the lane under the pointer.
      {
        label: "Add a step here", icon: "plus", on: "plane",
        onSelect: ({ point }) => chart.control("addStep").emit({ type: "commit", ...point }),
      },
      { edit: "removeStep", label: "Remove step" },
      { edit: "unlink", label: "Remove flow" },
    ],
  }),
], { motion: true });
```

How it is made:

- The menu is [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu-rows). Its *Add a step here* row has `on: "plane"` and an `onSelect` that fires `create` (`"addStep"`) at the point you clicked.
- The bin beside a flow is [`ui.actions`](https://elicitjs.github.io/ui.md#actions) on the flow. It names the flow’s `remove` (`"unlink"`).
