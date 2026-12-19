# Diagrams

> Source: https://elicitjs.github.io/diagrams/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

This page builds seven diagrams from plain marks, edits and the [UI layer](https://elicitjs.github.io/ui.md). Each diagram draws a [network](https://elicitjs.github.io/structure.md): a nodes table, a links table and, where boxes hold other boxes, a nesting table. Every gesture, icon and menu row writes rows to those tables, so `getData()` returns the diagram as data. Copy a diagram, then change its rows, colours and edits.

The [diagram widgets](https://elicitjs.github.io/widgets/diagrams.md) build a flowchart, a data model, an architecture diagram, a state machine, swimlanes and a kanban from a list of steps, tables or cards, and each widget comes with its controls. The widgets also build a class diagram, a sequence diagram and a phased plan.

Each of the seven diagrams draws its links with 1.5 px strokes and sets every colour as a fixed hex value, so the diagram keeps its colours in the light and dark themes. Six of the diagrams draw dark text on light boxes, and the node editor draws light text on dark cards. In six of the diagrams, you seed each node's `x` and `y` columns, so the diagram opens as drawn and a node stays where a person drops it. The data model leaves its tables unplaced, and `layout.network.layered` places the tables by their links. To place every node by its links, see [Network layouts](https://elicitjs.github.io/marks/network/layouts.md).

You add and remove nodes in each diagram with icons beside its boxes and with a right-click menu, both drawn by the [UI layer](https://elicitjs.github.io/ui.md). An icon or a menu row fires an edit that the spec declares and names. An edit with `gesture: "commit"` responds to no pointer gesture, so only the UI fires the edit. A `create` fired at a point inside a container nests the new row in that container. A `remove` on a container also removes the rows inside the container. Each `create` and each `remove` makes one undo step. See [Adding and removing nodes](https://elicitjs.github.io/marks/hierarchy/editing.md#add-remove).

## A flowchart

The flowchart draws one `steps` table with three marks, and each mark's `where` picks its rows by the `kind` column. One `sticker` draws the start and the end. A second `sticker` draws each step and grows the step's box to fit its text. A `composite` draws each decision as a diamond `shape` with the question in a `text` part. A link ends on the outline that its node draws, so links meet a decision at the diamond's points.

The link mark encodes the `fromSide` and `toSide` columns of the `flows` table on its `sourceSide` and `targetSide` channels. Each of the two columns names the side where one end of a link leaves or meets its step, and `null` faces the other step. A decision's *no* link sets `fromSide: "right"`, so the link leaves by the diamond's right point. `curve: "orthogonal"` routes each link at right angles around the steps in its path. See [Ports and routing](https://elicitjs.github.io/marks/network/ports.md).

### Example: A flowchart

Three marks draw the steps table, and each mark picks its rows by kind. The + at a step's port adds a linked step, and editText() on the link mark lets you type each branch's label.

Try: **Hover** a step’s edge and click **+** to add a linked step. **Right-click** the board to add a step or a decision. **Drag** from a port to another node to link the two, or drag a link’s end to another node. **Double-click** a node or a link to type its label. **Right-click** a node or a link to remove it.

```javascript
const terminal = (d) => d.kind === "terminal";
const step = (d) => d.kind === "step";
const decision = (d) => d.kind === "decision";
const move2d = move({
  channels: ["x", "y"],
  mode: "relative",
});

const chart = Elicit({
  width: 600,
  height: 560,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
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
            domain: ["terminal", "step", "decision"],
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
          label: {
            type: "categorical",
            open: true,
          },
          // `fromSide` and `toSide` name the side where
          // each end of a link leaves or meets its
          // step. `null` faces the other step.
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
        id: "start",
        label: "Order placed",
        kind: "terminal",
        x: 30,
        y: 95,
      },
      {
        id: "stock",
        label: "In stock?",
        kind: "decision",
        x: 30,
        y: 78,
      },
      {
        id: "supplier",
        label: "Order from supplier",
        kind: "step",
        x: 73,
        y: 78,
      },
      {
        id: "pack",
        label: "Pack the order",
        kind: "step",
        x: 30,
        y: 58,
      },
      {
        id: "address",
        label: "Address valid?",
        kind: "decision",
        x: 30,
        y: 40.5,
      },
      {
        id: "contact",
        label: "Ask the customer",
        kind: "step",
        x: 73,
        y: 40.5,
      },
      {
        id: "ship",
        label: "Ship it",
        kind: "step",
        x: 30,
        y: 21,
      },
      {
        id: "end",
        label: "Delivered",
        kind: "terminal",
        x: 30,
        y: 7,
      },
    ],
    flows: [
      {
        source: "start",
        target: "stock",
        label: "",
        fromSide: null,
        toSide: null,
      },
      {
        source: "stock",
        target: "pack",
        label: "yes",
        fromSide: "bottom",
        toSide: null,
      },
      {
        source: "stock",
        target: "supplier",
        label: "no",
        fromSide: "right",
        toSide: null,
      },
      {
        source: "supplier",
        target: "pack",
        label: "",
        fromSide: "bottom",
        toSide: "right",
      },
      {
        source: "pack",
        target: "address",
        label: "",
        fromSide: null,
        toSide: null,
      },
      {
        source: "address",
        target: "ship",
        label: "yes",
        fromSide: "bottom",
        toSide: null,
      },
      {
        source: "address",
        target: "contact",
        label: "no",
        fromSide: "right",
        toSide: null,
      },
      {
        source: "contact",
        target: "pack",
        label: "",
        fromSide: "top",
        toSide: "right",
      },
      {
        source: "ship",
        target: "end",
        label: "",
        fromSide: null,
        toSide: null,
      },
    ],
  },
  marks: [
    // The link mark routes each link at right angles
    // around the steps and draws a label on each
    // branch.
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
        // `gesture: "commit"` responds to no pointer
        // gesture, so only the UI fires these edits.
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
    // This sticker draws the start and the end as
    // pills.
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
        x: {
          field: "x",
          edit: move2d,
        },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect({
            name: "linkTerminal",
            defaults: { label: "" },
          }),
        },
      },
    }),
    // This sticker draws each step as a box that you
    // type in.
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
        create({
          name: "addStep",
          gesture: "commit",
          defaults: {
            label: "New step",
            kind: "step",
          },
        }),
        remove({
          name: "removeStep",
          gesture: "commit",
        }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move2d,
        },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect({
            name: "link",
            defaults: { label: "" },
          }),
        },
      },
    }),
    // The composite draws each decision as a diamond
    // with the question inside. Links meet the
    // diamond's points.
    composite({
      id: "decision",
      where: decision,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      parts: [
        shape({
          symbol: "M -1 0 L 0 -0.55 L 1 0 L 0 0.55 Z",
          size: 64,
          fill: "#FEF3C7",
          stroke: "#B45309",
          strokeWidth: 1.5,
          // The diamond carries `editText()` and the
          // other edits, so a drag that starts on the
          // question still moves the decision.
          edits: [
            editText(),
            create({
              name: "addDecision",
              gesture: "commit",
              defaults: {
                label: "Yes or no?",
                kind: "decision",
              },
            }),
            remove({
              name: "removeDecision",
              gesture: "commit",
            }),
          ],
          channels: {
            x: {
              field: "x",
              edit: move2d,
            },
            text: { field: "label" },
            ports: {
              value: true,
              edit: edit.network.connect({
                name: "linkDecision",
                defaults: { label: "yes" },
              }),
            },
          },
        }),
        text({
          fontSize: 12,
          fill: "#78350F",
          channels: { text: { field: "label" } },
        }),
      ],
    }),
  ],
});
mount(chart.dom());

ui.attach(
  chart,
  [
    // The + at a step's port adds a linked step. The
    // icons on a link reverse the link, put a step on
    // the link or remove the link.
    ui.network({
      edits: {
        connect: "link",
        create: "addStep",
        remove: "removeStep",
      },
      menu: false,
    }),
    ui.contextMenu({
      items: [
        { edit: "addStep", label: "Add a step" },
        {
          edit: "addDecision",
          label: "Add a decision",
        },
        {
          edit: "reverse",
          label: "Reverse",
          icon: "swap",
        },
        { edit: "unlink", label: "Remove link" },
        { edit: "removeStep", label: "Remove step" },
        {
          edit: "removeDecision",
          label: "Remove decision",
        },
      ],
    }),
  ],
  { motion: true },
);
```

The example builds its controls from these parts:

- [`ui.network`](https://elicitjs.github.io/marks/network/ui.md#ports) draws the **+** at a port, the link and detach icons at a port, and the icons on a link. The icons fire the named `edit.network.connect` on the step mark, `create` (`"addStep"`), `edit.network.rewire`, `edit.network.reverse` and `remove` (`"unlink"`).
- [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu) draws the right-click menu. Each menu row names an edit: `"addStep"`, `"addDecision"`, `"reverse"` or one of the `remove` edits.
- The link's `text` channel draws each branch's label, and `editText()` on the link mark lets you type the label. See [Link labels](https://elicitjs.github.io/marks/network/links.md#labels).

## A data model

The nodes table holds a row for each table and a row for each field, and the nesting table puts each field row inside its table's row. `layout.column({ stretch: true })` stacks the fields of a table and stretches each field to the table's width. `layout.network.layered` places the tables by the links between their fields. When a table grows, `layout.dodge({ where: entity, in: "roots" })` pushes the table below it away. [Lists inside nodes](https://elicitjs.github.io/marks/hierarchy/arrange.md#lists) builds this data model step by step.

Each field draws ports on its left and right sides, and `edit.network.connect` on the ports starts a relationship at the field. The connect edit's `defaults` set `sourceEnd` and `targetEnd` on a new relationship. The link mark encodes the two columns on `sourceArrow` and `targetArrow`, so each end draws the crow's foot that its column names. See [Markers](https://elicitjs.github.io/marks/network/links.md#markers).

### Example: A data model

Each field row nests in its table, and layout.column({ stretch: true }) stacks the fields. The + under a table adds a field, and the table grows by one row.

Try: **Hover** a table and click **+** under it to add a field. **Double-click** a field’s name or type, or a table’s name, to type. **Drag** from a field’s port to another field to relate the two fields. **Right-click** a relationship to change its ends. **Right-click** the board to add a table. **Drag** a field to reorder it, or drag a table by its name. **Click** the bin beside a table to remove the table and its fields.

```javascript
const entity = (d) => d.kind === "table";
const field = (d) => d.kind === "field";
const keyColor = (d) =>
  d.key === "PK"
    ? "#B45309"
    : d.key === "FK"
      ? "#2563EB"
      : "#94A3B8";
const drag = move({
  channels: ["x", "y"],
  mode: "relative",
});

const chart = Elicit({
  width: 600,
  height: 560,
  margins: {
    top: 16,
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
        kind: {
          type: "categorical",
          domain: ["table", "field"],
        },
        name: {
          type: "categorical",
          open: true,
        },
        type: {
          type: "categorical",
          open: true,
        },
        key: {
          type: "categorical",
          domain: ["PK", "FK", ""],
        },
        x: {
          type: "quantitative",
          domain: [0, 100],
        },
        y: {
          type: "quantitative",
          domain: [0, 100],
        },
        // A table with no fields defaults to 28 px
        // tall, which leaves room for the table's name.
        w: {
          type: "quantitative",
          domain: [0, 600],
          default: 150,
        },
        h: {
          type: "quantitative",
          domain: [0, 600],
          default: 28,
        },
      },
      // The nesting table puts each field row inside
      // its table.
      nesting: {
        nesting: true,
        fields: {
          child: { type: "child" },
          parent: { type: "parent" },
        },
      },
      // A relationship joins two field rows. The
      // `sourceEnd` and `targetEnd` columns each hold a
      // marker name that says how many rows the end
      // stands for.
      links: {
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          label: {
            type: "categorical",
            open: true,
          },
          sourceEnd: {
            type: "categorical",
            domain: ["one", "onlyOne", "zeroOrOne"],
          },
          targetEnd: {
            type: "categorical",
            domain: ["many", "oneOrMany", "zeroOrMany"],
          },
        },
      },
    },
  },
  // The rows have no `x` or `y`, so
  // `layout.network.layered` places the tables, and
  // `layout.column` places each field row in its table.
  data: {
    nodes: [
      {
        id: "users",
        kind: "table",
        name: "users",
        w: 150,
        h: 40,
      },
      {
        id: "users.id",
        kind: "field",
        name: "id",
        type: "int",
        key: "PK",
        w: 150,
        h: 22,
      },
      {
        id: "users.email",
        kind: "field",
        name: "email",
        type: "text",
        key: "",
        w: 150,
        h: 22,
      },
      {
        id: "users.name",
        kind: "field",
        name: "name",
        type: "text",
        key: "",
        w: 150,
        h: 22,
      },
      {
        id: "orders",
        kind: "table",
        name: "orders",
        w: 150,
        h: 40,
      },
      {
        id: "orders.id",
        kind: "field",
        name: "id",
        type: "int",
        key: "PK",
        w: 150,
        h: 22,
      },
      {
        id: "orders.user_id",
        kind: "field",
        name: "user_id",
        type: "int",
        key: "FK",
        w: 150,
        h: 22,
      },
      {
        id: "orders.product_id",
        kind: "field",
        name: "product_id",
        type: "int",
        key: "FK",
        w: 164,
        h: 22,
      },
      {
        id: "orders.placed",
        kind: "field",
        name: "placed",
        type: "timestamp",
        key: "",
        w: 164,
        h: 22,
      },
      {
        id: "orders.total",
        kind: "field",
        name: "total",
        type: "numeric",
        key: "",
        w: 150,
        h: 22,
      },
      {
        id: "products",
        kind: "table",
        name: "products",
        w: 150,
        h: 40,
      },
      {
        id: "products.id",
        kind: "field",
        name: "id",
        type: "int",
        key: "PK",
        w: 150,
        h: 22,
      },
      {
        id: "products.seller_id",
        kind: "field",
        name: "seller_id",
        type: "int",
        key: "FK",
        w: 150,
        h: 22,
      },
      {
        id: "products.sku",
        kind: "field",
        name: "sku",
        type: "text",
        key: "",
        w: 150,
        h: 22,
      },
      {
        id: "products.price",
        kind: "field",
        name: "price",
        type: "numeric",
        key: "",
        w: 150,
        h: 22,
      },
    ],
    nesting: [
      "users.id",
      "users.email",
      "users.name",
      "orders.id",
      "orders.user_id",
      "orders.product_id",
      "orders.placed",
      "orders.total",
      "products.id",
      "products.seller_id",
      "products.sku",
      "products.price",
    ].map((child) => ({
      child,
      parent: child.split(".")[0],
    })),
    links: [
      {
        source: "users.id",
        target: "orders.user_id",
        label: "places",
        sourceEnd: "onlyOne",
        targetEnd: "zeroOrMany",
      },
      {
        source: "products.id",
        target: "orders.product_id",
        label: "appears in",
        sourceEnd: "onlyOne",
        targetEnd: "zeroOrMany",
      },
      {
        source: "users.id",
        target: "products.seller_id",
        label: "sells",
        sourceEnd: "onlyOne",
        targetEnd: "zeroOrMany",
      },
    ],
  },
  // `constraints.contain` lets only a table hold rows,
  // and only a field go in a table.
  constraints: [
    constraints.contain({
      parent: entity,
      child: field,
    }),
  ],
  layout: [
    // `fit: true` sizes each table to its rows, and
    // `padding.top` leaves 28 px for the table's name.
    layout.hierarchy.contain({
      where: entity,
      padding: {
        top: 28,
        right: 0,
        bottom: 0,
        left: 0,
      },
      fit: true,
    }),
    // `stretch: true` makes each row as wide as the
    // table, and `gap: 0` stacks the rows with no space
    // between them.
    layout.column({
      gap: 0,
      stretch: true,
    }),
    // `layout.network.layered` places the tables by the
    // links between their fields.
    layout.network.layered({
      table: "links",
      where: entity,
      direction: "down",
      gap: 32,
      rankGap: 40,
    }),
    // When a table grows, `layout.dodge` pushes the
    // table below it away.
    layout.dodge({
      gap: 24,
      where: entity,
      in: "roots",
    }),
  ],
  marks: [
    // The rect mark draws each table as a box that you
    // drag by its name. The table's rows move with the
    // table.
    rect({
      id: "table",
      where: entity,
      cornerRadius: 6,
      fill: "#FFFFFF",
      stroke: "#46596B",
      edits: [
        drag,
        // `gesture: "commit"` responds to no pointer
        // gesture, so only the UI fires these edits.
        create({
          name: "addTable",
          gesture: "commit",
          defaults: {
            kind: "table",
            name: "table",
          },
        }),
        // Removing a table also removes the table's
        // fields and their relationships.
        remove({
          name: "removeTable",
          gesture: "commit",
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
      },
    }),
    // This text mark draws the table's name. Drag the
    // name to move the table, or double-click the name
    // to rename the table.
    text({
      where: entity,
      fontSize: 12,
      fontWeight: 600,
      fill: "#20414F",
      dy: (d) => -d.h / 2 + 15,
      edits: [drag, editText()],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "name" },
      },
    }),
    // Each field row draws a key badge, the field's
    // name and the field's type. Links meet a field row
    // on its left or right side, which lies on the
    // table's wall. Drag from a side to another field
    // to add a relationship.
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
            defaults: {
              label: "",
              sourceEnd: "onlyOne",
              targetEnd: "zeroOrMany",
            },
          }),
        },
      },
      parts: [
        rect({
          id: "field/row",
          fill: "#F7F9FB",
          stroke: "#E2E8F0",
          // Drag a field to reorder the field, or drag
          // the field into another table.
          edits: [
            drag,
            edit.hierarchy.nest(),
            // A field made at a point inside a table
            // joins that table.
            create({
              name: "addField",
              gesture: "commit",
              defaults: {
                kind: "field",
                name: "field",
                type: "text",
                key: "",
                h: 22,
              },
            }),
            remove({
              name: "removeField",
              gesture: "commit",
            }),
          ],
          channels: {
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
          fontSize: 9,
          fontWeight: 700,
          fill: keyColor,
          textAnchor: "middle",
          dx: (d) => -d.w / 2 + 15,
          channels: { text: { field: "key" } },
        }),
        text({
          fontSize: 11,
          fill: "#1E293B",
          textAnchor: "start",
          dx: (d) => -d.w / 2 + 30,
          edits: [editText()],
          channels: { text: { field: "name" } },
        }),
        text({
          fontSize: 10,
          fill: "#64748B",
          textAnchor: "end",
          dx: (d) => d.w / 2 - 8,
          edits: [editText()],
          channels: { text: { field: "type" } },
        }),
      ],
    }),
    // The link mark draws each relationship at right
    // angles between two fields. Each end draws the
    // crow's foot that its column names.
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
        remove({
          name: "unlink",
          gesture: "commit",
        }),
      ],
    }),
  ],
});
mount(chart.dom());

// `addField` fires the `create` at a point 4 px inside
// the foot of the table, so the new field joins the
// table as its last row.
const addField = (table) =>
  chart.control("addField").emit({
    type: "commit",
    x: table.center.x,
    y: table.box.y + table.box.height - 4,
  });

ui.attach(
  chart,
  [
    // Beside each table, the + at the table's foot adds
    // a field, and the bin removes the table.
    ui.actions({
      on: { mark: "table" },
      placement: "bottom",
      items: [
        {
          icon: "plus",
          label: "Add a field",
          onClick: addField,
        },
      ],
    }),
    ui.actions({
      on: { mark: "table" },
      items: [
        {
          edit: "removeTable",
          icon: "trash",
          label: "Remove table",
          tone: "danger",
        },
      ],
    }),
    // A bin beside each relationship removes the
    // relationship.
    ui.actions({
      on: { mark: "relationship" },
      items: [
        {
          edit: "unlink",
          icon: "trash",
          label: "Remove relationship",
        },
      ],
    }),
    ui.contextMenu({
      items: [
        { edit: "addTable", label: "Add a table" },
        // A marker channel has no scale, so this menu
        // row lists the marker names in `values`.
        {
          channel: "sourceArrow",
          mark: "relationship",
          label: "One end",
          values: ["one", "onlyOne", "zeroOrOne"],
        },
        {
          channel: "targetArrow",
          mark: "relationship",
          label: "Many end",
          values: ["many", "oneOrMany", "zeroOrMany"],
        },
        { edit: "removeField", label: "Remove field" },
        {
          edit: "unlink",
          label: "Remove relationship",
        },
      ],
    }),
  ],
  { motion: true },
);
```

The example builds its controls from these parts:

- [`ui.actions`](https://elicitjs.github.io/ui.md#actions) with `placement: "bottom"` draws the **+** under a table. The **+** fires `create` (`"addField"`) through [`chart.control`](https://elicitjs.github.io/editing/external-controls.md#how) at a point 4 px inside the table's foot, so the new field joins the table as its last row. `constraints.contain({ parent: entity, child: field })` lets only a table hold a field.
- A second `ui.actions` draws the bin beside a table, and the bin fires the table's `remove` (`"removeTable"`). The `remove` also removes the table's fields, and each removed field takes its relationships with it.
- [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu-rows) draws the right-click menu. The `"addTable"` row adds a table. A row that names the `sourceArrow` or `targetArrow` channel offers the marker names listed in its `values`.
- A `text` part with `editText()` draws each name and each type, so a double-click lets you type a new one. See [Editing labels](https://elicitjs.github.io/marks/text.md#editing).

## An architecture diagram

The nesting table puts each service in a group. `layout.hierarchy.contain({ where, fit: true })` sizes each group to fit its services. `layout.column({ stretch: true })` stacks a group's services and gives them one width. `constraints.contain({ parent: group })` lets only a group hold other nodes. `edit.hierarchy.nest` on a service moves the service into the group where you drop it.

A link joins two services or two whole groups. In this example, the link from the Clients group to the Backend group shows that both client apps call the backend. Each link's `label` names a protocol, such as `HTTPS`. The `link` mark comes last in `marks`, so Elicit.js draws the links over the groups.

### Example: An architecture diagram

Each service nests in a group, and each group grows to fit its services. Links join two services or two whole groups.

Try: **Hover** a group and click **+** under it to add a service. **Right-click** the board to add a group. **Drag** a service into another group. **Drag** from a port to link two services or two groups. **Double-click** a name or a label to type. **Right-click** a service or a link to remove it. **Click** the bin beside a group to remove the group.

```javascript
const group = (d) => d.kind === "group";
const box = (d) => d.kind !== "group";
const move2d = move({
  channels: ["x", "y"],
  mode: "relative",
});

const chart = Elicit({
  width: 600,
  height: 360,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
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
        kind: {
          type: "categorical",
          domain: ["group", "service"],
        },
        title: {
          type: "categorical",
          open: true,
        },
        sub: {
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
        w: {
          type: "quantitative",
          domain: [0, 600],
          default: 150,
        },
        h: {
          type: "quantitative",
          domain: [0, 600],
          default: 80,
        },
      },
      // The nesting table puts each service in its
      // group.
      nesting: {
        nesting: true,
        fields: {
          child: { type: "child" },
          parent: { type: "parent" },
        },
      },
      // Each link row records a call from one service
      // or group to another.
      links: {
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          label: {
            type: "categorical",
            open: true,
          },
        },
      },
    },
  },
  // A group keeps its top-left corner and grows right
  // and down to fit its services.
  data: {
    nodes: [
      {
        id: "clients",
        kind: "group",
        title: "Clients",
        x: 12.85,
        y: 75.32,
        w: 148,
        h: 80,
      },
      {
        id: "web",
        kind: "service",
        title: "Web app",
        sub: "React",
        w: 124,
        h: 44,
      },
      {
        id: "mobile",
        kind: "service",
        title: "Mobile app",
        sub: "iOS and Android",
        w: 124,
        h: 44,
      },
      {
        id: "backend",
        kind: "group",
        title: "Backend",
        x: 50,
        y: 83.32,
        w: 148,
        h: 80,
      },
      {
        id: "auth",
        kind: "service",
        title: "Auth",
        sub: "Sessions, tokens",
        w: 124,
        h: 44,
      },
      {
        id: "orders",
        kind: "service",
        title: "Orders",
        sub: "REST service",
        w: 124,
        h: 44,
      },
      {
        id: "payments",
        kind: "service",
        title: "Payments",
        sub: "gRPC service",
        w: 124,
        h: 44,
      },
      {
        id: "data",
        kind: "group",
        title: "Data",
        x: 87.15,
        y: 83.32,
        w: 148,
        h: 80,
      },
      {
        id: "redis",
        kind: "service",
        title: "Redis",
        sub: "Cache",
        w: 124,
        h: 44,
      },
      {
        id: "postgres",
        kind: "service",
        title: "Postgres",
        sub: "Orders, users",
        w: 124,
        h: 44,
      },
      {
        id: "kafka",
        kind: "service",
        title: "Kafka",
        sub: "Event log",
        w: 124,
        h: 44,
      },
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
      {
        source: "clients",
        target: "backend",
        label: "HTTPS",
      },
      {
        source: "auth",
        target: "redis",
        label: "sessions",
      },
      {
        source: "orders",
        target: "postgres",
        label: "SQL",
      },
      {
        source: "payments",
        target: "kafka",
        label: "events",
      },
    ],
  },
  constraints: [
    // `constraints.contain` lets only a group hold
    // services.
    constraints.contain({ parent: group }),
  ],
  layout: [
    // `fit: true` sizes each group to its services, and
    // `padding.top` leaves room for the group's name.
    layout.hierarchy.contain({
      where: group,
      padding: {
        top: 30,
        right: 12,
        bottom: 12,
        left: 12,
      },
      fit: true,
    }),
    // A group's services stack, and `stretch: true`
    // makes each service as wide as the widest.
    layout.column({
      gap: 10,
      stretch: true,
    }),
  ],
  marks: [
    // The composite draws each group as a tinted box
    // that you drag by its name, and the group's
    // services move with the group. The box and the
    // name are parts of one glyph, so the icons and the
    // menu on either part act on the group.
    composite({
      id: "group",
      where: group,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      parts: [
        rect({
          id: "group/box",
          cornerRadius: 10,
          fill: "#EEF2F7",
          stroke: "#CBD5E1",
          edits: [
            move2d,
            // `gesture: "commit"` responds to no
            // pointer gesture, so only the UI fires
            // these edits.
            create({
              name: "addGroup",
              gesture: "commit",
              defaults: {
                kind: "group",
                title: "Group",
                sub: "",
              },
            }),
            // Removing a group also removes the group's
            // services and their calls.
            remove({
              name: "removeGroup",
              gesture: "commit",
            }),
          ],
          channels: {
            x: { field: "x" },
            width: {
              field: "w",
              scale: null,
            },
            height: {
              field: "h",
              scale: null,
            },
            // Ports on the left and right sides let a
            // link start or end at a whole group, and
            // leave the group's foot to the +.
            ports: {
              value: ["left", "right"],
              edit: edit.network.connect({
                table: "links",
                defaults: { label: "" },
              }),
            },
          },
        }),
        // This text part draws the group's name. Drag
        // the name to move the group, or double-click
        // the name to rename the group.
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
    // The composite draws each service as a card with a
    // name and a line of text under the name. Drag a
    // service to another group.
    composite({
      id: "service",
      where: box,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      parts: [
        rect({
          cornerRadius: 6,
          fill: "#FFFFFF",
          stroke: "#94A3B8",
          edits: [
            move2d,
            edit.hierarchy.nest(),
            editText(),
            // A service made at a point inside a group
            // joins that group.
            create({
              name: "addService",
              gesture: "commit",
              defaults: {
                kind: "service",
                title: "Service",
                sub: "What it does",
                w: 124,
                h: 44,
              },
            }),
            remove({
              name: "removeService",
              gesture: "commit",
            }),
          ],
          channels: {
            x: { field: "x" },
            width: {
              field: "w",
              scale: null,
            },
            height: {
              field: "h",
              scale: null,
            },
            text: { field: "title" },
            ports: {
              value: true,
              edit: edit.network.connect({
                table: "links",
                defaults: { label: "" },
              }),
            },
          },
        }),
        text({
          fontSize: 12,
          fontWeight: 600,
          fill: "#0F172A",
          dy: -7,
          channels: { text: { field: "title" } },
        }),
        text({
          fontSize: 10,
          fill: "#64748B",
          dy: 9,
          channels: { text: { field: "sub" } },
        }),
      ],
    }),
    // The link mark draws each call at right angles
    // between two boxes, with the call's protocol as
    // its label.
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
      edits: [
        edit.network.rewire(),
        editText(),
        remove({
          name: "unlink",
          gesture: "commit",
        }),
      ],
    }),
  ],
});
mount(chart.dom());

// `addService` fires the `create` at a point 6 px
// inside the foot of the group, so the new service
// joins the group in the last place.
const addService = (group) =>
  chart.control("addService").emit({
    type: "commit",
    x: group.center.x,
    y: group.box.y + group.box.height - 6,
  });

ui.attach(
  chart,
  [
    // Beside each group, the + at the group's foot adds
    // a service, and the bin removes the group.
    ui.actions({
      on: { mark: "group/box" },
      placement: "bottom",
      items: [
        {
          icon: "plus",
          label: "Add a service",
          onClick: addService,
        },
      ],
    }),
    ui.actions({
      on: { mark: "group/box" },
      items: [
        {
          edit: "removeGroup",
          icon: "trash",
          label: "Remove group",
          tone: "danger",
        },
      ],
    }),
    // A bin beside each call removes the call.
    ui.actions({
      on: { mark: "call" },
      items: [
        {
          edit: "unlink",
          icon: "trash",
          label: "Remove call",
        },
      ],
    }),
    ui.contextMenu({
      items: [
        { edit: "addGroup", label: "Add a group" },
        // On a group, this menu row adds a service at
        // the point you clicked, inside the group.
        {
          label: "Add a service",
          icon: "plus",
          on: { mark: "group" },
          onSelect: ({ point }) =>
            chart.control("addService").emit({
              type: "commit",
              ...point,
            }),
        },
        {
          edit: "removeService",
          label: "Remove service",
        },
        { edit: "unlink", label: "Remove call" },
      ],
    }),
  ],
  { motion: true },
);
```

The example builds its controls from these parts:

- A `composite` draws each group from two parts, its box and its title, so an icon or a menu row on either part acts on the group. [`ui.actions`](https://elicitjs.github.io/ui.md#actions) on the box part, `"group/box"`, draws the **+** under the box and the bin beside the box.
- The **+** fires `create` (`"addService"`) at a point 6 px inside the group's foot, so the new service joins the group. The bin fires the group's `remove` (`"removeGroup"`), which also removes the group's services and their calls.
- [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu-rows) draws the right-click menu. The menu holds an `"addGroup"` row, an `onSelect` row that fires `"addService"` at the point you clicked in a group, and a row for each `remove` edit.

## A node editor

The nesting table puts each input, output and setting row inside a node. A wire joins an output row to an input row. The `wires` table declares `directed: true`. `ports: { value: { out: ["right"] } }` on an output and `ports: { value: { in: ["left"] } }` on an input make each wire run from an output's right side to an input's left side. A setting row draws its value in a field, and a double-click on the field lets you type a new value.

`constraints.unique({ table: "wires", field: "target" })` lets each input take one wire. `edit.network.rewire({ channels: ["target"] })` unplugs a wire at its input only, so a drag from an output always starts a new wire.

### Example: A node editor

Each node holds its inputs, outputs and settings as nested rows. The right-click menu adds a node from a palette, and a node's + or menu adds a row.

Try: **Right-click** the board and pick **Filter** or **Mean** to add a node with its rows. **Hover** a node and click **+** under it to add an input. **Right-click** a node to add an output or a setting, or right-click a row to remove the row. **Drag** from an output’s socket to an input to add a wire. **Drag** a wire’s input end away to unplug the wire. **Double-click** a name or a setting’s value to type. **Click** the bin beside a node to remove the node.

```javascript
const box = (d) => d.kind === "node";
const input = (d) => d.kind === "in";
const output = (d) => d.kind === "out";
const param = (d) => d.kind === "param";
const drag = move({
  channels: ["x", "y"],
  mode: "relative",
});

// `socket` draws a dot on the row's edge, where the
// row's wires meet the row.
const socket = (dx) =>
  text({
    text: "●",
    fontSize: 11,
    fill: "#F59E0B",
    dx,
  });

const chart = Elicit({
  width: 600,
  height: 360,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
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
        kind: {
          type: "categorical",
          domain: ["node", "in", "out", "param"],
        },
        name: {
          type: "categorical",
          open: true,
        },
        value: {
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
        w: {
          type: "quantitative",
          domain: [0, 600],
          default: 150,
        },
        h: {
          type: "quantitative",
          domain: [0, 600],
          default: 60,
        },
      },
      // The nesting table puts each input, output and
      // setting row inside its node.
      nesting: {
        nesting: true,
        fields: {
          child: { type: "child" },
          parent: { type: "parent" },
        },
      },
      // A wire runs from an output row to an input row.
      wires: {
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // A node keeps its top-left corner and grows down to
  // fit its rows.
  data: {
    nodes: [
      {
        id: "csv",
        kind: "node",
        name: "Read CSV",
        x: 13,
        y: 70.23,
        w: 150,
        h: 60,
      },
      {
        id: "csv.file",
        kind: "param",
        name: "file",
        value: "sales.csv",
        w: 150,
        h: 26,
      },
      {
        id: "csv.table",
        kind: "out",
        name: "table",
        w: 150,
        h: 26,
      },
      {
        id: "filter",
        kind: "node",
        name: "Filter",
        x: 50,
        y: 88.13,
        w: 150,
        h: 60,
      },
      {
        id: "filter.in",
        kind: "in",
        name: "table",
        w: 150,
        h: 26,
      },
      {
        id: "filter.where",
        kind: "param",
        name: "where",
        value: "region = EU",
        w: 150,
        h: 26,
      },
      {
        id: "filter.out",
        kind: "out",
        name: "rows",
        w: 150,
        h: 26,
      },
      {
        id: "mean",
        kind: "node",
        name: "Mean",
        x: 50,
        y: 43.47,
        w: 150,
        h: 60,
      },
      {
        id: "mean.in",
        kind: "in",
        name: "values",
        w: 150,
        h: 26,
      },
      {
        id: "mean.out",
        kind: "out",
        name: "mean",
        w: 150,
        h: 26,
      },
      {
        id: "plot",
        kind: "node",
        name: "Plot",
        x: 87,
        y: 64.29,
        w: 150,
        h: 60,
      },
      {
        id: "plot.data",
        kind: "in",
        name: "data",
        w: 150,
        h: 26,
      },
      {
        id: "plot.rule",
        kind: "in",
        name: "rule at",
        w: 150,
        h: 26,
      },
      {
        id: "plot.mark",
        kind: "param",
        name: "mark",
        value: "bar",
        w: 150,
        h: 26,
      },
    ],
    nesting: [
      "csv.file",
      "csv.table",
      "filter.in",
      "filter.where",
      "filter.out",
      "mean.in",
      "mean.out",
      "plot.data",
      "plot.rule",
      "plot.mark",
    ].map((child) => ({
      child,
      parent: child.split(".")[0],
    })),
    wires: [
      { source: "csv.table", target: "filter.in" },
      { source: "csv.table", target: "mean.in" },
      { source: "filter.out", target: "plot.data" },
      { source: "mean.out", target: "plot.rule" },
    ],
  },
  constraints: [
    // `unique` on `target` lets each input take one
    // wire.
    constraints.unique({
      table: "wires",
      field: "target",
    }),
    // `constraints.contain` lets only a node hold rows.
    constraints.contain({ parent: box }),
  ],
  layout: [
    // `fit: true` sizes each node to its rows, and
    // `padding.top` leaves room for the node's name.
    layout.hierarchy.contain({
      where: box,
      padding: {
        top: 32,
        right: 0,
        bottom: 6,
        left: 0,
      },
      fit: true,
    }),
    layout.column({
      gap: 0,
      stretch: true,
    }),
  ],
  marks: [
    // The composite draws each node as a dark card that
    // you drag by its name, and the node's rows move
    // with the node. The card and the name are parts of
    // one glyph, so the icons and the menu on either
    // part act on the node.
    composite({
      id: "node",
      where: box,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      parts: [
        rect({
          id: "node/card",
          cornerRadius: 8,
          fill: "#1E293B",
          stroke: "#334155",
          edits: [
            drag,
            // `gesture: "commit"` responds to no
            // pointer gesture, so only the UI fires
            // these edits.
            create({
              name: "addFilter",
              gesture: "commit",
              defaults: {
                kind: "node",
                name: "Filter",
              },
            }),
            create({
              name: "addMean",
              gesture: "commit",
              defaults: {
                kind: "node",
                name: "Mean",
              },
            }),
            // Removing a node also removes the node's
            // rows and their wires.
            remove({
              name: "removeNode",
              gesture: "commit",
            }),
          ],
          channels: {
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
    // A wire leaves an output's right side and meets an
    // input's left side. `gap: 0` keeps every wire of a
    // socket on the socket's dot.
    link({
      table: "wires",
      curve: "bezier",
      arrow: "none",
      gap: 0,
      stroke: "#F59E0B",
      strokeWidth: 1.5,
      // `channels: ["target"]` lets you drag only a
      // wire's input end, to unplug the wire. The
      // output end stays put, so a drag from an
      // output's socket starts another wire.
      edits: [
        edit.network.rewire({ channels: ["target"] }),
      ],
    }),
    // The composite draws each input with a socket on
    // its left edge, where you drop a wire. Drag the
    // row to move the row up or down or to another
    // node. Double-click the row to rename the input.
    composite({
      id: "input",
      where: input,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      parts: [
        rect({
          fill: "transparent",
          // A row made at a point inside a node joins
          // that node.
          edits: [
            drag,
            edit.hierarchy.nest(),
            editText(),
            create({
              name: "addInput",
              gesture: "commit",
              defaults: {
                kind: "in",
                name: "input",
                h: 26,
              },
            }),
            remove({
              name: "removeInput",
              gesture: "commit",
            }),
          ],
          channels: {
            width: {
              field: "w",
              scale: null,
            },
            height: {
              field: "h",
              scale: null,
            },
            text: { field: "name" },
            ports: {
              value: { in: ["left"] },
              edit: edit.network.connect({
                table: "wires",
              }),
            },
          },
        }),
        socket((d) => -d.w / 2),
        text({
          fontSize: 11,
          fill: "#CBD5E1",
          textAnchor: "start",
          dx: (d) => -d.w / 2 + 14,
          channels: { text: { field: "name" } },
        }),
      ],
    }),
    // The composite draws each output with a socket on
    // its right edge. Drag from the socket to an input
    // to add a wire.
    composite({
      id: "output",
      where: output,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      parts: [
        rect({
          fill: "transparent",
          edits: [
            drag,
            edit.hierarchy.nest(),
            editText(),
            create({
              name: "addOutput",
              gesture: "commit",
              defaults: {
                kind: "out",
                name: "output",
                h: 26,
              },
            }),
            remove({
              name: "removeOutput",
              gesture: "commit",
            }),
          ],
          channels: {
            width: {
              field: "w",
              scale: null,
            },
            height: {
              field: "h",
              scale: null,
            },
            text: { field: "name" },
            ports: {
              value: { out: ["right"] },
              edit: edit.network.connect({
                table: "wires",
              }),
            },
          },
        }),
        socket((d) => d.w / 2),
        text({
          fontSize: 11,
          fill: "#CBD5E1",
          textAnchor: "end",
          dx: (d) => d.w / 2 - 14,
          channels: { text: { field: "name" } },
        }),
      ],
    }),
    // The composite draws each setting with its name
    // and a value that you double-click to type.
    composite({
      id: "setting",
      where: param,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      parts: [
        rect({
          fill: "transparent",
          edits: [
            drag,
            edit.hierarchy.nest(),
            create({
              name: "addSetting",
              gesture: "commit",
              defaults: {
                kind: "param",
                name: "where",
                value: "x > 0",
                h: 26,
              },
            }),
            remove({
              name: "removeSetting",
              gesture: "commit",
            }),
          ],
          channels: {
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
        rect({
          fill: "#0F172A",
          stroke: "#334155",
          cornerRadius: 4,
          channels: {
            width: { value: 130 },
            height: { value: 20 },
          },
        }),
        text({
          fontSize: 11,
          fill: "#94A3B8",
          textAnchor: "start",
          dx: -57,
          channels: { text: { field: "name" } },
        }),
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

// `addRow` fires a row's `create` at a point inside the
// node, so the new row joins the node. An input goes
// under the title, above the other rows. An output or a
// setting goes under all the rows.
const ADD = {
  in: "addInput",
  out: "addOutput",
  param: "addSetting",
};
const addRow = (node, kind) => {
  const card = chart.scene({
    mark: "node/card",
    index: node,
  })[0].box;
  const y =
    kind === "in"
      ? card.y + 33
      : card.y + card.height - 4;
  chart.control(ADD[kind]).emit({
    type: "commit",
    x: card.x + card.width / 2,
    y,
  });
};

// `PALETTE` lists each kind of node and the rows that
// the node starts with. `addNode` adds the node and its
// rows in one transaction, so the additions make one
// undo step.
const PALETTE = {
  addFilter: [
    ["in", "table"],
    ["param", "where"],
    ["out", "rows"],
  ],
  addMean: [
    ["in", "values"],
    ["out", "mean"],
  ],
};
const addNode = (kind, at) => {
  const end = chart.transaction();
  chart.control(kind).emit({
    type: "commit",
    ...at,
  });
  const node = chart.getData().nodes.length - 1;
  for (const [row, name] of PALETTE[kind]) {
    addRow(node, row);
    chart.set("name", name, {
      index: chart.getData().nodes.length - 1,
      table: "nodes",
    });
  }
  end();
};

ui.attach(
  chart,
  [
    // Beside each node, the + at the node's foot adds
    // an input, and the bin removes the node.
    ui.actions({
      on: { mark: "node/card" },
      placement: "bottom",
      items: [
        {
          icon: "plus",
          label: "Add an input",
          onClick: (node) => addRow(node.index, "in"),
        },
      ],
    }),
    ui.actions({
      on: { mark: "node/card" },
      items: [
        {
          edit: "removeNode",
          icon: "trash",
          label: "Remove node",
          tone: "danger",
        },
      ],
    }),
    ui.contextMenu({
      items: [
        // On empty space, the menu shows the palette.
        { heading: "Add a node", on: "plane" },
        {
          label: "Filter",
          icon: "plus",
          on: "plane",
          onSelect: ({ point }) =>
            addNode("addFilter", point),
        },
        {
          label: "Mean",
          icon: "plus",
          on: "plane",
          onSelect: ({ point }) =>
            addNode("addMean", point),
        },
        // On a node, the menu adds a row of each kind.
        {
          label: "Add an input",
          icon: "plus",
          on: { mark: "node" },
          onSelect: ({ view }) =>
            addRow(view.index, "in"),
        },
        {
          label: "Add an output",
          icon: "plus",
          on: { mark: "node" },
          onSelect: ({ view }) =>
            addRow(view.index, "out"),
        },
        {
          label: "Add a setting",
          icon: "plus",
          on: { mark: "node" },
          onSelect: ({ view }) =>
            addRow(view.index, "param"),
        },
        // On a row, the menu removes the row.
        { edit: "removeInput", label: "Remove input" },
        {
          edit: "removeOutput",
          label: "Remove output",
        },
        {
          edit: "removeSetting",
          label: "Remove setting",
        },
      ],
    }),
  ],
  { motion: true },
);
```

The example builds its controls from these parts:

- Each kind of row has its own `create`, on the mark that draws that kind. The **+** and the menu fire the `create` at a point inside the node: under the title for an input, and at the foot for an output or a setting.
- [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu-rows) draws the palette as two `onSelect` rows with `on: "plane"`. Each palette row fires the node's `create` and then adds the node's starting rows inside one `chart.transaction()`, so the new node and its rows make one undo step.
- [`ui.actions`](https://elicitjs.github.io/ui.md#actions) draws the bin, and the bin fires the node's `remove` (`"removeNode"`). The `remove` also removes the node's rows and their wires.

## A statechart

The nesting table puts states inside a composite state, and the chart draws the composite state as a container. The link mark draws each transition's `event` column as the transition's label. The `stop` transition starts at the container, so `stop` leaves whichever state inside the container is current.

The `transitions` table declares `selfLoops: true`, so a transition can lead from a state back to the same state. `curve: "bezier"` with `dock: "side"` draws the two transitions between a pair of states as two separate curves. A self-loop takes the side of its state that has the most room. In this example, the `seek` loop sits below its state, clear of the container's title. See [Curves](https://elicitjs.github.io/marks/network/links.md#curves).

### Example: A statechart

States nest in a composite state. Curved links draw the transitions, each labelled with its event, and the seek transition leads from playing back to playing.

Try: **Hover** a state’s edge and click **+** to add a state with a transition to it. **Hover** the container and click **+** under it to add a state inside. **Right-click** the board to add a state or a composite state. **Drag** a state into or out of the container. **Drag** from a port to add a transition. **Double-click** a state or an event to rename it. **Right-click** a state or a transition to remove it.

```javascript
const group = (d) => d.kind === "group";
const state = (d) => d.kind === "state";
const initial = (d) => d.kind === "initial";
const final = (d) => d.kind === "final";
const move2d = move({
  channels: ["x", "y"],
  mode: "relative",
});

const chart = Elicit({
  width: 600,
  height: 340,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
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
        kind: {
          type: "categorical",
          domain: [
            "initial",
            "state",
            "group",
            "final",
          ],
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
        w: {
          type: "quantitative",
          domain: [0, 600],
          default: 120,
        },
        h: {
          type: "quantitative",
          domain: [0, 600],
          default: 80,
        },
      },
      // The nesting table puts a state inside a
      // composite state.
      nesting: {
        nesting: true,
        fields: {
          child: { type: "child" },
          parent: { type: "parent" },
        },
      },
      // Each transition row records an event that moves
      // the machine from one state to another state or
      // back to the same state.
      transitions: {
        directed: true,
        selfLoops: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          event: {
            type: "categorical",
            open: true,
          },
          // `fromSide` and `toSide` name the side where
          // each end of a transition leaves or meets
          // its state. `null` faces the other state.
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
    nodes: [
      {
        id: "init",
        kind: "initial",
        label: "",
        x: 4.2,
        y: 61.69,
      },
      {
        id: "idle",
        kind: "state",
        label: "Idle",
        x: 26,
        y: 61.69,
      },
      {
        id: "off",
        kind: "final",
        label: "",
        x: 26,
        y: 32.04,
      },
      {
        id: "active",
        kind: "group",
        label: "Active",
        x: 70,
        y: 64.15,
        w: 120,
        h: 80,
      },
      {
        id: "playing",
        kind: "state",
        label: "Playing",
        x: 57.3,
        y: 49.96,
      },
      {
        id: "paused",
        kind: "state",
        label: "Paused",
        x: 57.3,
        y: 81.63,
      },
      {
        id: "buffering",
        kind: "state",
        label: "Buffering",
        x: 85.1,
        y: 49.96,
      },
    ],
    nesting: [
      { child: "playing", parent: "active" },
      { child: "paused", parent: "active" },
      { child: "buffering", parent: "active" },
    ],
    transitions: [
      { source: "init", target: "idle", event: "" },
      {
        source: "idle",
        target: "playing",
        event: "play",
      },
      {
        source: "playing",
        target: "paused",
        event: "pause",
      },
      {
        source: "paused",
        target: "playing",
        event: "resume",
      },
      {
        source: "playing",
        target: "buffering",
        event: "stall",
      },
      {
        source: "buffering",
        target: "playing",
        event: "ready",
      },
      {
        source: "playing",
        target: "playing",
        event: "seek",
      },
      // The `stop` transition starts at the composite's
      // edge, so `stop` leaves whichever state inside
      // the composite is current.
      {
        source: "active",
        target: "idle",
        event: "stop",
      },
      { source: "idle", target: "off", event: "quit" },
    ],
  },
  constraints: [constraints.contain({ parent: group })],
  layout: [
    // `fit: true` sizes the composite to its states,
    // and `padding.top` leaves room for the composite's
    // name.
    layout.hierarchy.contain({
      where: group,
      padding: {
        top: 30,
        right: 20,
        bottom: 56,
        left: 20,
      },
      fit: true,
    }),
  ],
  marks: [
    // The composite mark draws each composite state
    // from two parts, its box and its name, so the
    // icons and the menu on either part act on the
    // composite state.
    composite({
      id: "group",
      where: group,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      parts: [
        rect({
          id: "group/box",
          cornerRadius: 16,
          fill: "#FFF1F2",
          stroke: "#FDA4AF",
          edits: [
            move2d,
            // `gesture: "commit"` responds to no
            // pointer gesture, so only the UI fires
            // these edits.
            create({
              name: "addGroup",
              gesture: "commit",
              defaults: {
                kind: "group",
                label: "Composite",
              },
            }),
            // Removing a composite also removes the
            // states inside the composite and their
            // transitions.
            remove({
              name: "removeGroup",
              gesture: "commit",
            }),
          ],
          channels: {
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
        // This text part draws the composite's name.
        // Drag the name to move the composite, or
        // double-click the name to rename the
        // composite.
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
    // The sticker draws each state as a rounded box
    // that you type in. Drag a state into or out of
    // Active.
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
        // A state made at a point inside a composite
        // joins that composite.
        create({
          name: "addState",
          gesture: "commit",
          defaults: {
            kind: "state",
            label: "New state",
          },
        }),
        remove({
          name: "removeState",
          gesture: "commit",
        }),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect({
            name: "link",
            table: "transitions",
            defaults: { event: "event" },
          }),
        },
      },
    }),
    // The point mark draws the initial state as a dot.
    point({
      where: initial,
      size: 7,
      fill: "#9F1239",
      channels: {
        x: {
          field: "x",
          edit: move2d,
        },
        y: { field: "y" },
      },
    }),
    // This composite draws the final state as a dot in
    // a ring.
    composite({
      where: final,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      parts: [
        point({
          size: 10,
          fill: "#FFFFFF",
          stroke: "#9F1239",
          strokeWidth: 1.5,
          channels: {
            x: {
              field: "x",
              edit: move2d,
            },
          },
        }),
        point({
          size: 5.5,
          fill: "#9F1239",
        }),
      ],
    }),
    // The link mark draws each transition as a straight
    // or bowed line, with the transition's event as its
    // label.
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
  ],
});
mount(chart.dom());

// `addInside` fires `addState` at a point 20 px inside
// the foot of a composite, so the new state joins the
// composite.
const addInside = (group) =>
  chart.control("addState").emit({
    type: "commit",
    x: group.center.x,
    y: group.box.y + group.box.height - 20,
  });

ui.attach(
  chart,
  [
    // The + at a state's port adds a state and a
    // transition to the new state. The icons on a
    // transition reverse the transition, put a state on
    // the transition or remove the transition.
    ui.network({
      edits: {
        create: "addState",
        remove: "removeState",
      },
      menu: false,
    }),
    // Beside each composite, the + at the composite's
    // foot adds a state inside, and the bin removes the
    // composite.
    ui.actions({
      on: { mark: "group/box" },
      placement: "bottom",
      items: [
        {
          icon: "plus",
          label: "Add a state inside",
          onClick: addInside,
        },
      ],
    }),
    ui.actions({
      on: { mark: "group/box" },
      items: [
        {
          edit: "removeGroup",
          icon: "trash",
          label: "Remove composite",
          tone: "danger",
        },
      ],
    }),
    ui.contextMenu({
      items: [
        { edit: "addState", label: "Add a state" },
        {
          edit: "addGroup",
          label: "Add a composite state",
        },
        {
          label: "Add a state here",
          icon: "plus",
          on: { mark: "group" },
          onSelect: ({ point }) =>
            chart.control("addState").emit({
              type: "commit",
              ...point,
            }),
        },
        {
          edit: "reverse",
          label: "Reverse",
          icon: "swap",
        },
        { edit: "unlink", label: "Remove transition" },
        { edit: "removeState", label: "Remove state" },
      ],
    }),
  ],
  { motion: true },
);
```

The example builds its controls from these parts:

- [`ui.network`](https://elicitjs.github.io/marks/network/ui.md) draws the icons at a state's ports and on a transition. The icons fire the named `connect`, `create`, `rewire`, `reverse` and `remove` edits.
- [`ui.actions`](https://elicitjs.github.io/ui.md#actions) on `"group/box"` draws the **+** under the container and the bin beside the container. The **+** fires `"addState"` at a point inside the container, so the new state joins the container. The bin fires the container's `remove` (`"removeGroup"`), which also removes the states inside the container.
- [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu) draws the right-click menu.

## Swimlanes

The nodes table holds a row for each lane, and the nesting table puts each step in the lane of the team that does the step. `constraints.contain({ parent: lane, child: step })` lets only a lane hold a step. The dataset's `lock` locks every lane row and header row, so only the steps move. `layout.dodge({ in: "containers" })` moves a step off any other step that it lands on in the same lane.

A link crosses the walls of the containers that hold its two ends, so a flow can join two steps in neighbouring lanes. A flow between two lanes further apart crosses the lanes in between and routes around the steps in those lanes. Order the lanes by who hands work to whom, so that most flows join neighbouring lanes.

In this example, a step moves freely in x and y inside its lane, so a lane can hold steps one above another. To keep every step on its lane's centre line, see [Swimlanes on a band scale](#swimlanes-band).

### Example: Swimlanes

Each step nests in a locked lane. Dragging a step into another lane hands the step to that lane's team.

Try: **Hover** a lane and click **+** beside its header to add a step. **Right-click** a lane to add a step where you clicked. **Drag** a step into another lane. **Drag** from a port to link two steps. **Double-click** a step to type. **Right-click** a step or a flow to remove it.

```javascript
const lane = (d) => d.kind === "lane";
const header = (d) => d.kind === "header";
const step = (d) => d.kind === "step";

const chart = Elicit({
  width: 600,
  height: 300,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
  },
  axes: false,
  // `lock` locks every lane row and header row, so only
  // the steps move.
  lock: (d, i, table) =>
    table === "nodes" && d.kind !== "step",
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: {
          type: "categorical",
          key: true,
          open: true,
        },
        kind: {
          type: "categorical",
          domain: ["header", "lane", "step"],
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
        w: {
          type: "quantitative",
          domain: [0, 600],
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
        },
      },
      // The nesting table puts each step in the lane of
      // the team that does the step.
      nesting: {
        nesting: true,
        fields: {
          child: { type: "child" },
          parent: { type: "parent" },
        },
      },
      flows: {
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
      {
        id: "h1",
        kind: "header",
        label: "Customer",
        x: 8.33,
        y: 83.33,
        w: 96,
        h: 92,
      },
      {
        id: "h2",
        kind: "header",
        label: "Support",
        x: 8.33,
        y: 50,
        w: 96,
        h: 92,
      },
      {
        id: "h3",
        kind: "header",
        label: "Engineering",
        x: 8.33,
        y: 16.67,
        w: 96,
        h: 92,
      },
      {
        id: "customer",
        kind: "lane",
        label: "",
        x: 58.33,
        y: 83.33,
        w: 480,
        h: 92,
      },
      {
        id: "support",
        kind: "lane",
        label: "",
        x: 58.33,
        y: 50,
        w: 480,
        h: 92,
      },
      {
        id: "eng",
        kind: "lane",
        label: "",
        x: 58.33,
        y: 16.67,
        w: 480,
        h: 92,
      },
      {
        id: "report",
        kind: "step",
        label: "Report a bug",
        x: 25,
        y: 83.33,
      },
      {
        id: "triage",
        kind: "step",
        label: "Triage",
        x: 41.67,
        y: 50,
      },
      {
        id: "fix",
        kind: "step",
        label: "Fix and test",
        x: 58.33,
        y: 16.67,
      },
      {
        id: "tell",
        kind: "step",
        label: "Tell the customer",
        x: 75,
        y: 50,
      },
      {
        id: "confirm",
        kind: "step",
        label: "Confirm the fix",
        x: 91.67,
        y: 83.33,
      },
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
    // `constraints.contain` lets only a lane hold a
    // step.
    constraints.contain({
      parent: lane,
      child: step,
    }),
  ],
  layout: [
    // Without `fit`, each lane keeps its size, and
    // `padding` keeps each step at least 8 px inside
    // its lane's edges.
    layout.hierarchy.contain({ padding: 8 }),
    // `in: "containers"` makes `layout.dodge` move
    // apart the steps inside each lane. The lanes tile
    // the plot, so the lanes stay where they are.
    layout.dodge({
      gap: 12,
      in: "containers",
    }),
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
    // This rect draws each lane's header, which names
    // the team that does the lane's steps.
    rect({
      where: header,
      fill: "#F1F5F9",
      stroke: "#E2E8F0",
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
      where: header,
      fontSize: 11,
      fontWeight: 600,
      fill: "#334155",
      // `dy` lifts the label above the header's middle,
      // clear of the + beside the header.
      dy: -18,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
      },
    }),
    // The sticker draws each step. Drag a step to
    // another lane to hand the step to that lane's
    // team.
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
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        edit.hierarchy.nest(),
        editText({ multiline: true }),
        // `gesture: "commit"` responds to no pointer
        // gesture, so only the UI fires these edits. A
        // step made at a point inside a lane joins that
        // lane.
        create({
          name: "addStep",
          gesture: "commit",
          defaults: {
            kind: "step",
            label: "New step",
          },
        }),
        remove({
          name: "removeStep",
          gesture: "commit",
        }),
      ],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect({
            table: "flows",
          }),
        },
      },
    }),
    link({
      id: "flow",
      table: "flows",
      curve: "orthogonal",
      cornerRadius: 6,
      stroke: "#64748B",
      strokeWidth: 1.5,
      edits: [
        edit.network.rewire(),
        remove({
          name: "unlink",
          gesture: "commit",
        }),
      ],
    }),
  ],
});
mount(chart.dom());

// `addStep` fires the `create` at a point in a lane, so
// the new step joins the lane.
const addStep = (at) =>
  chart.control("addStep").emit({
    type: "commit",
    ...at,
  });

ui.attach(
  chart,
  [
    // Beside each lane's header, the + adds a step at
    // the start of the lane.
    ui.actions({
      on: { mark: "lane" },
      placement: "left",
      items: [
        {
          icon: "plus",
          label: "Add a step",
          onClick: (lane) =>
            addStep({
              x: lane.box.x + 60,
              y: lane.center.y,
            }),
        },
      ],
    }),
    // A bin beside each flow removes the flow.
    ui.actions({
      on: { mark: "flow" },
      items: [
        {
          edit: "unlink",
          icon: "trash",
          label: "Remove flow",
        },
      ],
    }),
    ui.contextMenu({
      items: [
        {
          label: "Add a step here",
          icon: "plus",
          on: { mark: "lane" },
          onSelect: ({ point }) => addStep(point),
        },
        { edit: "removeStep", label: "Remove step" },
        { edit: "unlink", label: "Remove flow" },
      ],
    }),
  ],
  { motion: true },
);
```

The example builds its controls from these parts:

- [`ui.actions`](https://elicitjs.github.io/ui.md#actions) on the lane mark with `placement: "left"` draws the **+**. The **+** fires `create` (`"addStep"`) at a point inside the lane, so the new step joins the lane.
- [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu-rows) draws the right-click menu. Its *Add a step here* row runs an `onSelect` that adds a step at the point you clicked.

## Swimlanes on a band scale

In this version, each step row names its lane in a `lane` column. `y: { field: "lane" }` encodes the lane on a band scale, so each step sits on its lane's centre line. `move` converts a drag back into a lane through the band scale, so dropping a step in another lane changes the step's `lane`. `create` converts the clicked point the same way, so a new step takes the lane under the pointer. See [Notes placed in lanes by a band scale](https://elicitjs.github.io/marks/sticker.md#lanes).

The schema declares the lanes as the `lane` column's domain, top lane first. On the `y` channel, `scale: { padding: 0, reverse: true }` makes the bands fill the plot and puts the first lane at the top. The y axis labels each lane, and `grid({ channel: "y", bandPosition: 0 })` draws a line at the edge of each band. `constraints.spacing({ field: "x", min: 20, series: "lane" })` keeps the steps of one lane at least 20 apart, with `min` in the units of `x`.

Choose between the two versions by the rows that `getData()` should return. With lanes as containers, the nodes table holds the lanes and their headers beside the steps, and a nesting row names each step's lane. On a band scale, the nodes table holds only steps, and each step row names its lane.

### Example: Swimlanes on a band scale

The y channel encodes each step's lane column on a band scale. Dragging a step across a lane line hands the step to that lane's team.

Try: **Drag** a step into another lane. **Right-click** a lane to add a step there. **Drag** from a port to link two steps. **Double-click** a step to type. **Right-click** a step or a flow to remove it.

```javascript
const chart = Elicit({
  width: 600,
  height: 300,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 100,
  },
  // The y axis names the lanes.
  axes: {
    x: false,
    y: {
      line: false,
      tickSize: 0,
      fontSize: 11,
    },
  },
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
        // `lane` names the team that does the step. The
        // column's domain lists the lanes, top lane
        // first.
        lane: {
          type: "categorical",
          domain: [
            "Customer",
            "Support",
            "Engineering",
          ],
        },
        x: {
          type: "quantitative",
          domain: [0, 100],
        },
      },
      flows: {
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
      {
        id: "report",
        label: "Report a bug",
        lane: "Customer",
        x: 10,
      },
      {
        id: "triage",
        label: "Triage",
        lane: "Support",
        x: 30,
      },
      {
        id: "fix",
        label: "Fix and test",
        lane: "Engineering",
        x: 50,
      },
      {
        id: "tell",
        label: "Tell the customer",
        lane: "Support",
        x: 70,
      },
      {
        id: "confirm",
        label: "Confirm the fix",
        lane: "Customer",
        x: 90,
      },
    ],
    flows: [
      { source: "report", target: "triage" },
      { source: "triage", target: "fix" },
      { source: "fix", target: "tell" },
      { source: "tell", target: "confirm" },
    ],
  },
  constraints: [
    // `spacing` keeps the steps of one lane at least 20
    // apart on `x`, which covers a step's width and a
    // gap.
    constraints.spacing({
      field: "x",
      min: 20,
      series: "lane",
    }),
  ],
  marks: [
    // The y grid draws a line between lanes, at the
    // edge of each band.
    grid({
      channel: "y",
      bandPosition: 0,
    }),
    // Each step sits on its lane's band. Drag a step
    // across a line to hand the step to the other
    // lane's team.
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
        move({
          channels: ["x", "y"],
          mode: "relative",
        }),
        editText({ multiline: true }),
        // `gesture: "commit"` responds to no pointer
        // gesture, so only the UI fires these edits. A
        // step made at a point takes the lane under the
        // point.
        create({
          name: "addStep",
          gesture: "commit",
          defaults: { label: "New step" },
        }),
        remove({
          name: "removeStep",
          gesture: "commit",
        }),
      ],
      channels: {
        x: { field: "x" },
        // `padding: 0` makes the lanes fill the plot,
        // and `reverse: true` puts the first lane at
        // the top.
        y: {
          field: "lane",
          scale: {
            padding: 0,
            reverse: true,
          },
        },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect({
            table: "flows",
          }),
        },
      },
    }),
    link({
      id: "flow",
      table: "flows",
      curve: "orthogonal",
      cornerRadius: 6,
      stroke: "#64748B",
      strokeWidth: 1.5,
      edits: [
        edit.network.rewire(),
        remove({
          name: "unlink",
          gesture: "commit",
        }),
      ],
    }),
  ],
});
mount(chart.dom());

ui.attach(
  chart,
  [
    // A bin beside each flow removes the flow.
    ui.actions({
      on: { mark: "flow" },
      items: [
        {
          edit: "unlink",
          icon: "trash",
          label: "Remove flow",
        },
      ],
    }),
    ui.contextMenu({
      items: [
        // On the board, this menu row adds a step at
        // the point you clicked, in the lane under the
        // pointer.
        {
          label: "Add a step here",
          icon: "plus",
          on: "plane",
          onSelect: ({ point }) =>
            chart.control("addStep").emit({
              type: "commit",
              ...point,
            }),
        },
        { edit: "removeStep", label: "Remove step" },
        { edit: "unlink", label: "Remove flow" },
      ],
    }),
  ],
  { motion: true },
);
```

The example builds its controls from these parts:

- [`ui.contextMenu`](https://elicitjs.github.io/ui.md#menu-rows) draws the right-click menu. Its *Add a step here* row sets `on: "plane"` and runs an `onSelect` that fires `create` (`"addStep"`) at the point you clicked.
- [`ui.actions`](https://elicitjs.github.io/ui.md#actions) on the flow mark draws a bin beside each flow. The bin fires the flow's `remove` (`"unlink"`).
