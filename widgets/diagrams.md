# Diagrams

> Source: https://elicitjs.github.io/widgets/diagrams/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

The board and diagram widgets build a kanban, a flowchart, a data model, a concept map, a causal map, a decision tree, a state machine, an architecture diagram, swimlanes, a class diagram, a sequence diagram, a phases plan, a card sort or a whiteboard from a list of cards, steps, tables or notes. Each widget places the items that you give it, so positions are optional. Like every [widget](https://elicitjs.github.io/widgets.md), each one returns an `ElicitSpec`. Each widget also has a **UI preset**, `widgets.<name>.ui(chart)`, that returns the controls the widget needs, such as a **+** that adds a card, a bin that removes a card and a right-click menu. The flowchart, concept map and causal map presets also draw buttons under the board that add a node by click or by tap.

## API reference

### `widgets.kanban · flowchart · dataModel · conceptMap · causalMap · decisionTree · stateMachine · architecture · swimlanes · classDiagram · sequence · phases · cardSort · whiteboard`

The board and diagram widgets. Each widget function returns an `ElicitSpec`, and each widget has a UI preset, `ui(chart)`, that returns the widget’s [UI layer](https://elicitjs.github.io/ui.md) parts for `ui.attach`.

JSON keyword: `widgets.kanban`, `widgets.flowchart`, `widgets.dataModel`, `widgets.conceptMap`, `widgets.causalMap`, `widgets.decisionTree`, `widgets.stateMachine`, `widgets.architecture`, `widgets.swimlanes`, `widgets.classDiagram`, `widgets.sequence`, `widgets.phases`, `widgets.cardSort`, `widgets.whiteboard`

```ts
kanban({ question, columns, onChange }) → ElicitSpec
flowchart({ question, steps, links, onChange }) → ElicitSpec
dataModel({ question, tables, relationships, onChange }) → ElicitSpec
conceptMap({ question, concepts, links, onChange }) → ElicitSpec
causalMap({ question, factors, links, onChange }) → ElicitSpec
decisionTree({ question, tree, onChange }) → ElicitSpec
stateMachine({ question, states, transitions, initial, direction, onChange }) → ElicitSpec
architecture({ question, nodes, relationships, direction, onChange }) → ElicitSpec
swimlanes({ question, lanes, steps, links, direction, onChange }) → ElicitSpec
classDiagram({ question, classes, relations, direction, onChange }) → ElicitSpec
sequence({ question, participants, messages, autonumber, showActivations, onChange }) → ElicitSpec
phases({ question, phases, tasks, links, onChange }) → ElicitSpec
cardSort({ question, cards, categories, open, onChange }) → ElicitSpec
whiteboard({ question, notes, links, onChange }) → ElicitSpec
widgets.kanban.ui(chart) → UiPart[]
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `columns` | `(string \| { name, cards })[]` | `To do, Doing, Done` | `kanban`: the columns, left to right, each with its cards from the top. A string makes an empty column. |
| `steps / links` | `{ id, label, kind, x, y }[] / { source, target, label }[]` | `[]` | `flowchart`: `kind` takes `"terminal"`, `"step"` or `"decision"`, and defaults to `"step"`. `id` defaults to the label in lower case with dashes. A link names its two steps by id. `x` and `y` run from 0 to 100, and the widget places a step that has no `x` and `y` by its links. |
| `tables / relationships` | `{ name, fields }[] / { source, target, label, sourceEnd, targetEnd }[]` | `[]` | `dataModel`: a field takes `{ name, type, key }` with `key` set to `"PK"`, `"FK"` or `""`, or a bare name. A relationship joins two fields named `"table.field"`. `sourceEnd` and `targetEnd` take crow’s foot names, and default to `"onlyOne"` and `"zeroOrMany"`. |
| `concepts / links` | `{ id, label, x, y }[] / { source, target, label }[]` | `[]` | `conceptMap`: a string makes a concept with that label. A link’s `label` holds the linking phrase. |
| `factors / links` | `{ id, label, x, y }[] / { source, target, sign, label }[]` | `[]` | `causalMap`: a link runs from cause to effect. `sign` takes `"+"` or `"-"`, and defaults to `"+"`. |
| `tree` | `{ label, kind, branch, children }` | `one decision` | `decisionTree`: the root node, with its `children` nested. `kind` takes `"decision"`, `"chance"` or `"outcome"`. `branch` labels the link from the node’s parent. |
| `states / transitions / initial` | `(string \| { id, label, kind, color, states })[] / { source, target, event }[] / string \| false` | `[] / [] / the first state` | `stateMachine`: a state with its own `states` becomes a composite that holds those states. `kind` takes `"state"`, `"initial"`, `"final"` or `"choice"`, and defaults to `"state"`. A start dot runs to the first state, or to the state that `initial` names. `initial: false` draws no start dot. |
| `nodes / relationships` | `(string \| { id, label, kind, technology, description, external, color, nodes })[] / { source, target, label }[]` | `[]` | `architecture`: `kind` takes `"person"`, `"system"`, `"container"`, `"component"`, `"database"` or `"queue"`, and defaults to `"container"`. A node with its own `nodes` groups those nodes under one heading. `external` draws a dashed border. |
| `lanes / steps / links` | `(string \| { name, color })[] / { id, label, lane, kind, color }[] / { source, target, label }[]` | `[]` | `swimlanes`: a step sits in its `lane`. When a step names a lane that `lanes` leaves out, the widget adds the lane. `kind` takes `"step"`, `"decision"` or `"terminal"`, and defaults to `"step"`. `direction` takes `"right"` or `"down"`, and defaults to `"right"`. |
| `classes / relations` | `(string \| { id, label, stereotype, attributes, methods, color })[] / { source, target, kind, label, sourceMultiplicity, targetMultiplicity }[]` | `[]` | `classDiagram`: `stereotype` takes `"interface"`, `"abstract"`, `"enum"` or none. `attributes` and `methods` each take a list of lines. A relation’s `kind` takes `"association"`, `"inheritance"`, `"realization"`, `"composition"`, `"aggregation"` or `"dependency"`, and defaults to `"association"`. |
| `participants / messages / autonumber / showActivations` | `(string \| { name, kind, color })[] / { source, target, label, kind }[] / boolean / boolean` | `[] / [] / false / false` | `sequence`: participants run left to right. A participant’s `kind` takes `"participant"`, `"actor"`, `"database"` or `"queue"`, and defaults to `"participant"`. Messages run top to bottom and name their participants. A message’s `kind` takes `"sync"`, `"async"` or `"reply"`, and defaults to `"sync"`. `showActivations` draws a bar from each call to its reply. |
| `phases / tasks / links` | `(string \| { name, color })[] / (string \| { id, label, phase, section, after, status, color })[] / { source, target }[]` | `[] / [] / []` | `phases`: the stages run left to right, and the tasks run top to bottom. `after` and `links` draw optional dependency arrows. `status` takes `"todo"`, `"doing"` or `"done"`, and defaults to `"todo"`. |
| `cards / categories / open` | `string[] / string[] / boolean` | `[] / [] / true` | `cardSort`: every card starts in the Unsorted pile. `open: false` fixes the categories. |
| `notes / links` | `{ id, label, kind, color, x, y }[] / { source, target, label }[]` | `[]` | `whiteboard`: `kind` takes `"sticky"`, `"box"` or `"text"`, and defaults to `"sticky"`. `color` takes one of seven names, and defaults to `"yellow"`. A string makes a yellow sticky. |

## Attaching the controls

Make the chart, then pass the preset's parts to [`ui.attach`](https://elicitjs.github.io/ui.md). The preset returns UI layer parts that fire the widget's own edits, so constraints and undo apply to every change.

```js
const chart = Elicit(widgets.kanban({ columns }));
mount(chart.dom());
ui.attach(chart, widgets.kanban.ui(chart), {
  motion: true,
});
```

A JSON spec writes the widget as `{ "widget": { "type": "kanban", … } }`. Attach the widget's preset in code the same way. The card that the [MCP server](https://elicitjs.github.io/start.md) draws attaches the preset that the widget's `type` names.

## Kanban

`columns` lists the columns left to right, each as `{ name, cards }` with the column's cards from the top. A string in `columns` makes an empty column with that name. Each column grows to fit its cards.

### Example: Kanban

The board draws columns of cards, with a + under each column.

Try: **Drag** a card to reorder it, or drag the card into another column. **Hover** a column and click **+** under it to add a card. **Double-click** a card or a column’s name to type. **Right-click** the board to add a column.

```javascript
const chart = Elicit(
  widgets.kanban({
    question: "Where is each task this week?",
    columns: [
      {
        name: "To do",
        cards: [
          "Write the survey",
          "Recruit ten people",
          "Book a room",
        ],
      },
      { name: "Doing", cards: ["Ethics form"] },
      { name: "Done", cards: ["Literature review"] },
    ],
  }),
);
mount(chart.dom());

// `widgets.kanban.ui` returns the kanban's own
// controls: a + under each column, a bin beside each
// card and a right-click menu.
ui.attach(chart, widgets.kanban.ui(chart), {
  motion: true,
});
```

## Flowchart

`steps` lists the steps as `{ id, label, kind }`. `kind` takes `"terminal"` for a start or an end, `"step"` or `"decision"`, and defaults to `"step"`. `id` defaults to the label in lower case with dashes. A link in `links` joins two steps by id, with an optional `label`. The widget places a step that has no `x` and `y` by its links, top to bottom.

### Example: Flowchart

The widget places the steps, decisions and ends by their links.

Try: **Hover** a step’s edge and click **+** to add a linked step. **Drag** from a port to link two steps. **Double-click** a step or a link to type. **Click** **Add a step**, **Add a decision** or **Add an end** under the chart to add one in a free spot, then type its name. **Right-click** the board to add a step, a decision or an end where you clicked.

```javascript
const chart = Elicit(
  widgets.flowchart({
    question: "What happens after an order is placed?",
    steps: [
      {
        id: "start",
        label: "Order placed",
        kind: "terminal",
      },
      {
        id: "stock",
        label: "In stock?",
        kind: "decision",
      },
      { id: "supplier", label: "Order from supplier" },
      { id: "pack", label: "Pack the order" },
      { id: "ship", label: "Ship it" },
      {
        id: "end",
        label: "Delivered",
        kind: "terminal",
      },
    ],
    links: [
      { source: "start", target: "stock" },
      { source: "stock", target: "pack", label: "yes" },
      {
        source: "stock",
        target: "supplier",
        label: "no",
      },
      { source: "supplier", target: "pack" },
      { source: "pack", target: "ship" },
      { source: "ship", target: "end" },
    ],
  }),
);
mount(chart.dom());

ui.attach(chart, widgets.flowchart.ui(chart), {
  motion: true,
});
```

## Data model

`tables` lists the tables as `{ name, fields }`. Each field takes `{ name, type, key }`, with `key` set to `"PK"`, `"FK"` or `""`, or takes a bare name. A relationship in `relationships` joins two fields named `"table.field"`. Each end of a relationship draws a crow’s foot. `sourceEnd` defaults to `"onlyOne"`, and `targetEnd` defaults to `"zeroOrMany"`. The widget places the tables by the relationships between their fields.

### Example: Data model

The widget draws tables of fields, with a + under each table.

Try: **Hover** a table and click **+** under it to add a field. **Drag** from a field’s side to another field to relate the two fields. **Right-click** a relationship to change its ends, or right-click the board to add a table.

```javascript
const chart = Elicit(
  widgets.dataModel({
    question:
      "How are users, orders and products related?",
    tables: [
      {
        name: "users",
        fields: [
          { name: "id", type: "int", key: "PK" },
          { name: "email", type: "text" },
          { name: "name", type: "text" },
        ],
      },
      {
        name: "orders",
        fields: [
          { name: "id", type: "int", key: "PK" },
          { name: "user_id", type: "int", key: "FK" },
          {
            name: "product_id",
            type: "int",
            key: "FK",
          },
          { name: "total", type: "numeric" },
        ],
      },
      {
        name: "products",
        fields: [
          { name: "id", type: "int", key: "PK" },
          { name: "sku", type: "text" },
          { name: "price", type: "numeric" },
        ],
      },
    ],
    // `source` and `target` each name a field as
    // `"table.field"`.
    relationships: [
      {
        source: "users.id",
        target: "orders.user_id",
        label: "places",
      },
      {
        source: "products.id",
        target: "orders.product_id",
        label: "appears in",
      },
    ],
  }),
);
mount(chart.dom());

ui.attach(chart, widgets.dataModel.ui(chart), {
  motion: true,
});
```

## Concept map

`concepts` lists the concepts. A string in `concepts` makes a concept with that label. `id` defaults to the label in lower case with dashes. A link in `links` joins two concepts by id, and the link’s `label` holds the linking phrase. The widget places a concept that has no `x` and `y` by its links, with room for the phrases.

### Example: Concept map

Links labelled with linking phrases join the concepts.

Try: **Hover** a concept’s edge and click **+** to add a linked concept. **Drag** from a port to link two concepts. **Double-click** a concept or a link to type. **Click** **Add a concept** under the map to add a concept in a free spot, then type its name. **Right-click** the board to add a concept where you clicked.

```javascript
const chart = Elicit(
  widgets.conceptMap({
    question: "How do plants make their food?",
    concepts: [
      "Plants",
      "Leaves",
      "Photosynthesis",
      "Sunlight",
      "Water",
      "Carbon dioxide",
      "Sugar",
      "Oxygen",
    ],
    links: [
      {
        source: "plants",
        target: "leaves",
        label: "have",
      },
      {
        source: "leaves",
        target: "photosynthesis",
        label: "carry out",
      },
      {
        source: "photosynthesis",
        target: "sunlight",
        label: "is powered by",
      },
      {
        source: "photosynthesis",
        target: "water",
        label: "uses",
      },
      {
        source: "photosynthesis",
        target: "carbon-dioxide",
        label: "uses",
      },
      {
        source: "photosynthesis",
        target: "sugar",
        label: "makes",
      },
      {
        source: "photosynthesis",
        target: "oxygen",
        label: "gives off",
      },
    ],
  }),
);
mount(chart.dom());

// `widgets.conceptMap.ui` returns the concept map's own
// controls: an Add a concept button under the map, a +
// at each concept's side, icons on each link and a
// right-click menu.
ui.attach(chart, widgets.conceptMap.ui(chart), {
  motion: true,
});
```

## Causal map

`factors` lists the factors in the same form as `concepts`. A link runs from cause to effect. Set the link’s `sign` to `"+"` when more of the cause means more of the effect, and to `"-"` when more of the cause means less of the effect. `sign` defaults to `"+"`. The widget draws each sign in its own colour, with a disc near the arrowhead. The links curve, so two opposite links between the same factors both stay visible.

### Example: Causal map

Links marked + or − join the factors, and the links between traffic, travel time and driving form a feedback loop.

Try: **Hover** a link and click its sign icon to flip the sign, or click **+** to put a factor in between. **Drag** from a factor’s port to another factor to link the two. **Double-click** a factor or a link to type. **Click** **Add a factor** under the map to add a factor in a free spot, then type its name. **Right-click** a link to pick its sign, reverse the link or remove the link. **Right-click** a factor to remove the factor.

```javascript
const chart = Elicit(
  widgets.causalMap({
    question: "How do these drive a town's traffic?",
    factors: [
      "Traffic",
      "Road building",
      "Travel time",
      "Driving",
      "Public transport",
      "Air quality",
    ],
    links: [
      { source: "traffic", target: "travel-time" },
      {
        source: "travel-time",
        target: "road-building",
      },
      {
        source: "road-building",
        target: "travel-time",
        sign: "-",
      },
      {
        source: "travel-time",
        target: "driving",
        sign: "-",
      },
      { source: "driving", target: "traffic" },
      {
        source: "travel-time",
        target: "public-transport",
      },
      {
        source: "public-transport",
        target: "driving",
        sign: "-",
      },
      {
        source: "traffic",
        target: "air-quality",
        sign: "-",
      },
    ],
  }),
);
mount(chart.dom());

// `widgets.causalMap.ui` returns the causal map's own
// controls: an Add a factor button under the map, a +
// at each factor's side, icons on each link and a
// right-click menu.
ui.attach(chart, widgets.causalMap.ui(chart), {
  motion: true,
});
```

## Decision tree

`tree` holds the root node, with the root’s `children` nested inside it. Each node takes `{ label, kind, branch, children }`. `kind` sets the node’s shape: `"decision"` draws a square, `"chance"` a circle and `"outcome"` a triangle. `kind` defaults to `"decision"` for a node with children and to `"outcome"` for a leaf. `branch` labels the link from the node’s parent. The widget lays the tree out from left to right.

### Example: Decision tree

The tree holds decisions, chances and outcomes, with a label on each branch.

Try: **Hover** a node and click **+** to add a branch. **Double-click** a node or a branch to type. **Right-click** a node to change its kind, or to remove the node with everything under it.

```javascript
const chart = Elicit(
  widgets.decisionTree({
    question:
      "Should we launch the new app this spring?",
    tree: {
      label: "Launch?",
      children: [
        {
          branch: "Launch",
          label: "Demand",
          kind: "chance",
          children: [
            { branch: "High", label: "Grow the team" },
            { branch: "Low", label: "Cut the price" },
          ],
        },
        { branch: "Wait", label: "Keep testing" },
      ],
    },
  }),
);
mount(chart.dom());

// `widgets.decisionTree.ui` returns the decision tree's
// own controls: a + beside each node and a menu that
// sets a node's kind.
ui.attach(chart, widgets.decisionTree.ui(chart), {
  motion: true,
});
```

## State machine

`states` lists the states. A string in `states` makes a state with that label, and `id` defaults to the label in lower case with dashes. A state with its own `states` list becomes a composite state that holds those states. `kind` takes `"state"`, `"final"`, `"choice"` or `"initial"`, and defaults to `"state"`. A transition in `transitions` joins two states by id, and a transition that names the same id twice draws a self-loop. The transition’s `event` sets its label, written in UML’s form `event [guard] / action`. A start dot leads to the first state. Set `initial` to another state’s id to start the dot there, or set `initial: false` to draw no start dot.

### Example: State machine

The machine holds states inside a composite state, an end state and a self-loop.

Try: **Hover** a state’s edge and click **+** to add a state with a transition to it. **Hover** the composite and click **+** under it to add a state inside. **Drag** a state into or out of the composite. **Double-click** a state or an event to type. **Right-click** a state to colour it, or right-click the board to add a composite, a choice, a start or an end.

```javascript
const chart = Elicit(
  widgets.stateMachine({
    question:
      "How does a video player move between states?",
    states: [
      "Idle",
      {
        label: "Active",
        states: ["Playing", "Paused", "Buffering"],
      },
      { id: "done", kind: "final" },
    ],
    transitions: [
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
      {
        source: "active",
        target: "idle",
        event: "stop",
      },
      { source: "idle", target: "done", event: "quit" },
    ],
  }),
);
mount(chart.dom());

ui.attach(chart, widgets.stateMachine.ui(chart), {
  motion: true,
});
```

## Architecture

Each card shows the node’s `label`, `description`, `kind` and `technology`. Set `kind` to `"person"`, `"system"`, `"container"`, `"component"`, `"database"` or `"queue"`. `kind` defaults to `"container"`. `external: true` draws a dashed border, and `color` sets a tint.

Give a node its own `nodes` list to group cards under one heading. The group’s optional `technology` draws a subtitle. Each entry in `relationships` connects two ids, even when the two nodes sit in different groups. In this example, the web and mobile apps both call the Shop API.

### Example: Architecture

Two frontend apps call one backend API, which writes to a database and publishes to a queue.

Try: **Hover** an element’s edge and click **+** to add a linked container. **Hover** the group and click **+** under it to add a container inside the group. **Double-click** a name, a technology, a description or a label to type. **Right-click** an element to change its kind, mark it external or colour it, or right-click the board to add a group. **Drag** a card into a group to move the card there.

```javascript
const chart = Elicit(
  widgets.architecture({
    question: "How does the shop handle an order?",
    nodes: [
      {
        id: "frontend",
        label: "Frontend",
        nodes: [
          {
            id: "web",
            label: "Web app",
            technology: "React",
            description: "Browse and checkout",
          },
          {
            id: "mobile",
            label: "Mobile app",
            technology: "Swift",
            description: "Track orders",
          },
        ],
      },
      {
        id: "backend",
        label: "Backend",
        nodes: [
          {
            id: "api",
            label: "Shop API",
            technology: "Node.js",
            description: "Manage carts and orders",
          },
          {
            id: "db",
            label: "Orders",
            kind: "database",
            technology: "PostgreSQL",
            description: "Store purchase history",
          },
          {
            id: "events",
            label: "Events",
            kind: "queue",
            technology: "Kafka",
            description: "Queue order updates",
          },
        ],
      },
    ],
    relationships: [
      {
        source: "web",
        target: "api",
        label: "Place order",
      },
      {
        source: "mobile",
        target: "api",
        label: "Check status",
      },
      { source: "api", target: "db", label: "SQL" },
      {
        source: "api",
        target: "events",
        label: "Publish",
      },
    ],
  }),
);
mount(chart.dom());

ui.attach(chart, widgets.architecture.ui(chart), {
  motion: true,
});
```

## Swimlanes

`lanes` lists the lanes from the top, each as a name or as `{ name, color }`. `steps` lists the steps as `{ id, label, lane, kind }`. `kind` takes `"step"`, `"decision"` or `"terminal"`, and defaults to `"step"`. A step with no `lane` goes in the first lane. A link in `links` joins two steps by id. The widget places the steps by their links, left to right. `direction: "down"` turns the pool, so the lanes stand side by side and the flow runs down.

The widget draws each lane as a band, and each step sits on its lane’s line, so dragging a step across a line hands the step to that lane. The axis draws the lane names. Double-click a lane name to rename the lane, click the lane’s × to remove the lane and its steps, and double-click ＋ to add a lane. The schema declares the lanes as the `lane` field’s domain, which `chart.getSchema()` returns.

### Example: Swimlanes

Three teams hand a bug report between their lanes, with one decision on the way.

Try: **Drag** a step into another lane. **Hover** a step’s edge and click **+** to add a linked step. **Right-click** a lane to add a step, a decision or an end there. **Double-click** a lane’s name to rename the lane, or double-click ＋ to add a lane.

```javascript
const chart = Elicit(
  widgets.swimlanes({
    question:
      "Who does each step when a customer reports a bug?",
    lanes: [
      "Customer",
      "Support",
      { name: "Engineering", color: "blue" },
    ],
    steps: [
      {
        id: "report",
        label: "Report a bug",
        lane: "Customer",
        kind: "terminal",
      },
      {
        id: "triage",
        label: "Triage the report",
        lane: "Support",
      },
      {
        id: "known",
        label: "Known issue?",
        lane: "Support",
        kind: "decision",
      },
      {
        id: "fix",
        label: "Fix and test",
        lane: "Engineering",
      },
      {
        id: "tell",
        label: "Tell the customer",
        lane: "Support",
      },
      {
        id: "done",
        label: "Confirm the fix",
        lane: "Customer",
        kind: "terminal",
      },
    ],
    links: [
      { source: "report", target: "triage" },
      { source: "triage", target: "known" },
      { source: "known", target: "tell", label: "yes" },
      { source: "known", target: "fix", label: "no" },
      { source: "fix", target: "tell" },
      { source: "tell", target: "done" },
    ],
  }),
);
mount(chart.dom());

ui.attach(chart, widgets.swimlanes.ui(chart), {
  motion: true,
});
```

## Class diagram

`classes` lists the classes as `{ id, label, stereotype, attributes, methods }`. `stereotype` takes `"interface"`, `"abstract"` or `"enum"`, and the widget draws the stereotype over the class name, as in `«interface»`. An `"abstract"` class also draws its name in italics. `attributes` and `methods` each take a list of lines, written as in UML: `"- id: string"`, `"+ total(): number"`. A relation in `relations` joins two classes by id, and the relation’s `kind` sets its line and ends:

- `"association"`, the default, draws a line with an open arrow at the target.
- `"inheritance"` draws a hollow triangle at the parent, which is the target.
- `"realization"` draws a dashed line and a hollow triangle at the interface.
- `"composition"` and `"aggregation"` draw a filled or a hollow diamond at the whole, which is the source.
- `"dependency"` draws a dashed line with an open arrow.

The widget draws `sourceMultiplicity` and `targetMultiplicity` beside the matching ends. The widget places the classes by their relations, with a parent above its children.

### Example: Class diagram

Order realizes the Payable interface, holds line items by composition with multiplicities, and depends on the Status enum.

Try: **Double-click** a class’s name, its attributes or its methods to type. Press **Enter** to add another line, and press **Cmd/Ctrl+Enter** or click outside to commit. **Hover** a class’s edge and click **+** to add an associated class, or **drag** from a port to link two classes. **Hover** a relation and click its rotate icon to switch to the next kind, or **right-click** the relation to pick its kind or multiplicities.

```javascript
const chart = Elicit(
  widgets.classDiagram({
    question:
      "How are the classes of the shop related?",
    classes: [
      {
        id: "payable",
        label: "Payable",
        stereotype: "interface",
        methods: ["+ pay(amount: number): Receipt"],
      },
      {
        id: "order",
        label: "Order",
        attributes: ["- id: string", "- placed: Date"],
        methods: [
          "+ total(): number",
          "+ ship(): void",
        ],
      },
      {
        id: "line",
        label: "LineItem",
        attributes: [
          "- quantity: number",
          "- price: number",
        ],
      },
      {
        id: "customer",
        label: "Customer",
        attributes: [
          "- name: string",
          "- email: string",
        ],
      },
      {
        id: "status",
        label: "Status",
        stereotype: "enum",
        attributes: ["OPEN", "PAID", "SHIPPED"],
      },
    ],
    relations: [
      {
        source: "order",
        target: "payable",
        kind: "realization",
      },
      {
        source: "order",
        target: "line",
        kind: "composition",
        sourceMultiplicity: "1",
        targetMultiplicity: "1..*",
      },
      {
        source: "customer",
        target: "order",
        kind: "association",
        label: "places",
        sourceMultiplicity: "1",
        targetMultiplicity: "*",
      },
      {
        source: "order",
        target: "status",
        kind: "dependency",
      },
    ],
  }),
);
mount(chart.dom());

ui.attach(chart, widgets.classDiagram.ui(chart), {
  motion: true,
});
```

## Sequence diagram

`participants` lists the participants left to right, each as a name or as `{ name, kind, color }`. `kind` takes `"participant"`, `"actor"`, `"database"` or `"queue"`, and defaults to `"participant"`. `messages` lists the messages top to bottom as `{ source, target, label, kind }`. A message joins two participants by name, or leads from one participant back to the same participant. When a message names a participant that `participants` leaves out, the widget adds the participant at the right. The widget draws each lifeline as a solid line, and the message’s `kind` sets the arrow:

- `"sync"`, the default, draws a call as a solid line with a filled arrowhead.
- `"async"` draws a solid line with an open arrowhead.
- `"reply"` draws a dashed line with an open arrowhead.

Set `showActivations: true` to draw a bar from each call to its reply. `autonumber: true` numbers the messages. `getData()` returns two tables: `participants`, with rows of `{ name, kind, color }`, and `messages`, with an `order` column that counts from 1 at the top.

### Example: Sequence diagram

The messages trace a sign-in from the user to the database and back.

Try: **Drag** a message up or down to move it in the order, or drag its arrowhead or its tail to another lifeline. **Double-click** a message to type its label, or double-click a participant’s name to rename the participant everywhere. **Right-click** to add a message where you clicked or a participant, to change a message’s kind, or to change or remove a participant.

```javascript
const chart = Elicit(
  widgets.sequence({
    question: "What happens when someone signs in?",
    participants: [
      { name: "User", kind: "actor" },
      "Web app",
      "Auth service",
      { name: "Users DB", kind: "database" },
    ],
    messages: [
      {
        source: "User",
        target: "Web app",
        label: "Submit credentials",
      },
      {
        source: "Web app",
        target: "Auth service",
        label: "POST /login",
      },
      {
        source: "Auth service",
        target: "Users DB",
        label: "Find user",
      },
      {
        source: "Users DB",
        target: "Auth service",
        label: "User record",
        kind: "reply",
      },
      {
        source: "Auth service",
        target: "Auth service",
        label: "Check hash",
      },
      {
        source: "Auth service",
        target: "Web app",
        label: "Session token",
        kind: "reply",
      },
      {
        source: "Web app",
        target: "User",
        label: "Dashboard",
        kind: "reply",
      },
    ],
  }),
);
mount(chart.dom());

ui.attach(chart, widgets.sequence.ui(chart), {
  motion: true,
});
```

## Phases

`phases` lists the stages left to right, each as a name or as `{ name, color }`. `tasks` lists the tasks top to bottom as `{ id, label, phase, section, after, status, color }`, with no dates. A task with no `phase` stays in the phase of the task above it. When a task names a phase that `phases` leaves out, the widget adds the phase at the right. `after` and `links` are optional. Leave them out for a plain phased plan, or pass task ids to draw dependency arrows. `status` takes `"todo"`, `"doing"` or `"done"`, and defaults to `"todo"`.

The widget sizes the columns to fit the task names and wraps a long name inside its card. Adding a phase widens the diagram, so the existing cards keep their width.

The top axis draws the phase names. Double-click a phase name to rename the phase across every task, click the phase’s × to remove the phase, and double-click ＋ to add a phase. `getData()` returns two tables: `tasks`, with each task’s `phase`, `order` from 1 at the top, `section` and `status`, and `links`.

### Example: Phases

The plan spreads tasks over several phases, with a status badge on each task and dependency arrows from after.

Try: **Drag** a task across columns to move it to another phase, or up and down to reorder it. **Double-click** a task to rename it, or double-click a phase header to rename that phase across every task. **Hover** a task’s right edge to link the task, or click **+** to add a follow-up task. **Right-click** to add a task in a phase, or to set a task’s status and colour.

```javascript
const chart = Elicit(
  widgets.phases({
    question:
      "How should we roll out the redesign across phases?",
    phases: ["Audit", "Build", "Verify", "Release"],
    tasks: [
      {
        id: "tokens",
        label: "Audit dark tokens",
        phase: "Audit",
        status: "done",
      },
      {
        id: "cards",
        label: "Unify card styles",
        phase: "Audit",
        status: "done",
      },
      {
        id: "arch",
        label: "Redesign architecture",
        phase: "Build",
        after: "cards",
        status: "doing",
      },
      {
        id: "seq",
        label: "Simplify sequence",
        phase: "Build",
        after: "tokens",
        status: "doing",
      },
      {
        id: "phases-w",
        label: "Add phases widget",
        phase: "Build",
      },
      {
        id: "tests",
        label: "Run browser suite",
        phase: "Verify",
        after: ["arch", "seq", "phases-w"],
      },
      {
        id: "docs",
        label: "Update docs & MCP",
        phase: "Verify",
      },
      {
        id: "ship",
        label: "Publish package",
        phase: "Release",
        after: ["tests", "docs"],
      },
    ],
  }),
);
mount(chart.dom());

ui.attach(chart, widgets.phases.ui(chart), {
  motion: true,
});
```

## Card sort

Every card in `cards` starts in the **Unsorted** pile. Drag each card into one of the `categories`. In an open sort (`open: true`, the default), you can add, rename and remove categories. Removing a category returns the category’s cards to the pile. In a closed sort (`open: false`), the categories stay fixed. An open sort with no `categories` starts with one empty category.

### Example: Card sort

The sort starts with ten pages in the pile and three categories.

Try: **Drag** a card into a category, or back to the pile. **Double-click** a category’s name to rename the category. **Right-click** the board to add a category.

```javascript
const chart = Elicit(
  widgets.cardSort({
    question:
      "Where would you expect to find each page?",
    cards: [
      "Pricing",
      "Plans and billing",
      "Contact us",
      "Help centre",
      "Blog",
      "About us",
      "Careers",
      "Sign in",
      "Shipping and returns",
      "Press kit",
    ],
    categories: ["Company", "Support", "Account"],
  }),
);
mount(chart.dom());

// `widgets.cardSort.ui` returns the card sort's own
// controls: a bin on each category and a menu that adds
// a category.
ui.attach(chart, widgets.cardSort.ui(chart), {
  motion: true,
});
```

## Whiteboard

`notes` lists the notes. A string in `notes` makes a yellow sticky. A note takes `{ id, label, kind, color, x, y }`. `kind` takes `"sticky"`, `"box"` or `"text"`, and defaults to `"sticky"`. `color` takes `"yellow"`, `"orange"`, `"pink"`, `"violet"`, `"blue"`, `"green"` or `"grey"`. A link in `links` joins two notes by id. The widget places the notes with no `x` and `y` in clusters, one cluster for each group of linked notes. A cluster puts the notes that the other notes link to in a row on top, and the other notes under that row, two or three to a line. A note with no links makes a cluster of its own. Each cluster takes the first free spot on the board, reading left to right.

The preset adds a toolbar under the board:

- Three buttons add a sticky, a box or text.
- Swatches set the colour of new notes and recolour the selected notes.
- A bin removes the selected notes.
- **Tidy up** places every note again, in one undo step.

### Example: Whiteboard

Arrows join coloured stickies and boxes, and a toolbar sits under the board.

Try: **Click** a note to select the note, then click a swatch to recolour the note. **Drag** a note anywhere. **Drag** from a port to link two notes. **Double-click** a note to type. **Click** **Tidy up** to place every note again.

```javascript
const chart = Elicit(
  widgets.whiteboard({
    question:
      "How could we get more people to answer the survey?",
    notes: [
      {
        id: "reach",
        label: "Reach more people",
        kind: "box",
        color: "blue",
      },
      {
        id: "effort",
        label: "Make it less work",
        kind: "box",
        color: "violet",
      },
      {
        label: "Post it in the newsletter",
        color: "yellow",
      },
      {
        label: "Ask team leads to share it",
        color: "yellow",
      },
      {
        label: "Cut it to ten questions",
        color: "green",
      },
      {
        label: "Let people skip a question",
        color: "green",
      },
      { label: "Offer a small prize", color: "pink" },
      { label: "Ideas, not answers", kind: "text" },
    ],
    links: [
      {
        source: "post-it-in-the-newsletter",
        target: "reach",
      },
      {
        source: "ask-team-leads-to-share-it",
        target: "reach",
      },
      {
        source: "cut-it-to-ten-questions",
        target: "effort",
      },
      {
        source: "let-people-skip-a-question",
        target: "effort",
      },
    ],
  }),
);
mount(chart.dom());

// `widgets.whiteboard.ui` returns the whiteboard's own
// controls: a toolbar that adds notes and sets colours,
// a + at each port and a right-click menu.
ui.attach(chart, widgets.whiteboard.ui(chart), {
  motion: true,
});
```

## The answer

`getData()` returns the board as rows: a nodes table, a nesting table that puts each card in its column or category and each field in its table, and a links table for the links and relationships. The rows use the option names as column names: `label`, `kind`, `color`, `sign`, `source`, `target` and `sourceEnd`. A card’s or a field’s `parent` holds the id of its column, category or table. An unsorted card’s `parent` holds `"unsorted"`. A field’s id takes the form `"table.field"`. A decision tree stores each branch in the `label` of the branch’s link. The sequence and phases widgets number their rows from top to bottom in the `order` column.

To change a diagram beyond what the options cover, start from the plain-mark versions on [Diagrams: flowcharts, data models and more](https://elicitjs.github.io/diagrams.md).
