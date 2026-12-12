# Diagrams

> Source: https://elicitjs.github.io/widgets/diagrams/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

The board and diagram widgets build a kanban, a flowchart, a data model, a concept map, a causal map, a decision tree, a card sort or a whiteboard from a list of cards, steps, tables or notes. Each places what you give it, so positions are optional. Each returns an `ElicitSpec`, like every [widget](https://elicitjs.github.io/widgets.md), and each has a **UI preset**, `widgets.<name>.ui(chart)`, with the controls it needs: a **+** that adds a card, a bin that removes one, a right-click menu.

## API reference

### `widgets.kanban · flowchart · dataModel · conceptMap · causalMap · decisionTree · cardSort · whiteboard`

Boards and diagrams. Each returns an `ElicitSpec`, and each has a UI preset, `ui(chart)`, that returns its [UI layer](https://elicitjs.github.io/ui.md) parts for `ui.attach`.

JSON keyword: `widgets.kanban`, `widgets.flowchart`, `widgets.dataModel`, `widgets.conceptMap`, `widgets.causalMap`, `widgets.decisionTree`, `widgets.cardSort`, `widgets.whiteboard`

```ts
kanban({ question, columns, onChange }) → ElicitSpec
flowchart({ question, steps, links, onChange }) → ElicitSpec
dataModel({ question, tables, relationships, onChange }) → ElicitSpec
conceptMap({ question, concepts, links, onChange }) → ElicitSpec
causalMap({ question, factors, links, onChange }) → ElicitSpec
decisionTree({ question, tree, onChange }) → ElicitSpec
cardSort({ question, cards, categories, open, onChange }) → ElicitSpec
whiteboard({ question, notes, links, onChange }) → ElicitSpec
widgets.kanban.ui(chart) → UiPart[]
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `columns` | `(string \| { name, cards })[]` | `To do, Doing, Done` | `kanban`: the columns, left to right, each with its cards from the top. A string is an empty column. |
| `steps / links` | `{ id, label, kind, x, y }[] / { source, target, label }[]` | `[]` | `flowchart`: `kind` is `"terminal"`, `"step"` (default) or `"decision"`. `id` defaults to the label in lower case with dashes. A link names its steps by id. A step with no `x` and `y` (0 to 100) is placed by its links. |
| `tables / relationships` | `{ name, fields }[] / { source, target, label, sourceEnd, targetEnd }[]` | `[]` | `dataModel`: a field is `{ name, type, key }` with `key` `"PK"`, `"FK"` or `""`, or a bare name. A relationship joins two fields named `"table.field"`. Its ends are crow’s foot names, `"onlyOne"` and `"zeroOrMany"` by default. |
| `concepts / links` | `{ id, label, x, y }[] / { source, target, label }[]` | `[]` | `conceptMap`: a string is a concept with that label. A link’s `label` is its linking phrase. |
| `factors / links` | `{ id, label, x, y }[] / { source, target, sign, label }[]` | `[]` | `causalMap`: a link runs from cause to effect. `sign` is `"+"` (default) or `"-"`. |
| `tree` | `{ label, kind, branch, children }` | `one decision` | `decisionTree`: the root, with its `children` nested. `kind` is `"decision"`, `"chance"` or `"outcome"`; `branch` labels the link from the parent. |
| `cards / categories / open` | `string[] / string[] / boolean` | `[] / [] / true` | `cardSort`: every card starts unsorted. `open: false` fixes the categories. |
| `notes / links` | `{ id, label, kind, color, x, y }[] / { source, target, label }[]` | `[]` | `whiteboard`: `kind` is `"sticky"` (default), `"box"` or `"text"`; `color` is one of seven names, `"yellow"` by default. A string is a yellow sticky. |

## Attach the controls

Make the chart, then pass the preset to [`ui.attach`](https://elicitjs.github.io/ui.md). The preset returns the UI layer parts for the widget's own edits, so constraints and undo apply to every change.

```js
const chart = Elicit(widgets.kanban({ columns }));
mount(chart.dom());
ui.attach(chart, widgets.kanban.ui(chart), { motion: true });
```

A JSON spec writes the widget as `{ "widget": { "type": "kanban", … } }`. Attach its preset in code the same way. The card that the [MCP server](https://elicitjs.github.io/start.md) draws attaches it from the widget's `type`.

## Kanban

`columns` lists the columns left to right, each as `{ name, cards }` with its cards from the top. A string is an empty column. Each column grows to fit its cards.

### Example: Kanban

Columns of cards, with a + under each column.

Try: **Drag** a card to reorder it, or into another column. Hover a column and click **+** under it to add a card. **Double-click** a card or a column’s name to type. **Right-click** the board to add a column.

```javascript
const chart = Elicit(widgets.kanban({
  question: "Where is each task this week?",
  columns: [
    { name: "To do", cards: ["Write the survey", "Recruit ten people", "Book a room"] },
    { name: "Doing", cards: ["Ethics form"] },
    { name: "Done", cards: ["Literature review"] },
  ],
}));
mount(chart.dom());

// The kanban's own controls: + under a column, a bin beside a card, a menu.
ui.attach(chart, widgets.kanban.ui(chart), { motion: true });
```

## Flowchart

`steps` lists the steps as `{ id, label, kind }`. `kind` is `"terminal"` for a start or an end, `"step"` (the default) or `"decision"`. `id` defaults to the label in lower case with dashes. `links` joins two steps by id, with an optional `label`. A step with no `x` and `y` is placed by its links, top to bottom.

### Example: Flowchart

Steps, decisions and ends, placed by their links.

Try: Bring the pointer to a step’s edge and click **+** to add a linked step. **Drag** from a port to link two steps. **Double-click** a step or a link to type. **Right-click** the board to add a step, a decision or an end.

```javascript
const chart = Elicit(widgets.flowchart({
  question: "What happens after an order is placed?",
  steps: [
    { id: "start", label: "Order placed", kind: "terminal" },
    { id: "stock", label: "In stock?", kind: "decision" },
    { id: "supplier", label: "Order from supplier" },
    { id: "pack", label: "Pack the order" },
    { id: "ship", label: "Ship it" },
    { id: "end", label: "Delivered", kind: "terminal" },
  ],
  links: [
    { source: "start", target: "stock" },
    { source: "stock", target: "pack", label: "yes" },
    { source: "stock", target: "supplier", label: "no" },
    { source: "supplier", target: "pack" },
    { source: "pack", target: "ship" },
    { source: "ship", target: "end" },
  ],
}));
mount(chart.dom());

ui.attach(chart, widgets.flowchart.ui(chart), { motion: true });
```

## Data model

`tables` lists the tables as `{ name, fields }`. A field is `{ name, type, key }`, with `key` `"PK"`, `"FK"` or `""`, or a bare name. `relationships` joins two fields named `"table.field"`. Each end draws a crow’s foot: `sourceEnd` defaults to `"onlyOne"` and `targetEnd` to `"zeroOrMany"`. The tables are placed by the relationships between their fields.

### Example: Data model

Tables of fields, with a + under each table.

Try: Hover a table and click **+** under it to add a field. **Drag** from a field’s side to another field to relate them. **Right-click** a relationship to change its ends, or the board to add a table.

```javascript
const chart = Elicit(widgets.dataModel({
  question: "How are users, orders and products related?",
  tables: [
    { name: "users", fields: [{ name: "id", type: "int", key: "PK" }, { name: "email", type: "text" }, { name: "name", type: "text" }] },
    { name: "orders", fields: [{ name: "id", type: "int", key: "PK" }, { name: "user_id", type: "int", key: "FK" }, { name: "product_id", type: "int", key: "FK" }, { name: "total", type: "numeric" }] },
    { name: "products", fields: [{ name: "id", type: "int", key: "PK" }, { name: "sku", type: "text" }, { name: "price", type: "numeric" }] },
  ],
  // Each end names a field as "table.field".
  relationships: [
    { source: "users.id", target: "orders.user_id", label: "places" },
    { source: "products.id", target: "orders.product_id", label: "appears in" },
  ],
}));
mount(chart.dom());

ui.attach(chart, widgets.dataModel.ui(chart), { motion: true });
```

## Concept map

`concepts` lists the concepts. A string is a concept with that label, and `id` defaults to the label in lower case with dashes. `links` joins two concepts by id, and its `label` is the linking phrase. A concept with no `x` and `y` is placed by its links, with room for the phrases.

### Example: Concept map

Concepts joined by linking phrases.

Try: Bring the pointer to a concept’s edge and click **+** to add a linked concept. **Drag** from a port to link two concepts. **Double-click** a concept or a link to type. **Right-click** the board to add a concept.

```javascript
const chart = Elicit(widgets.conceptMap({
  question: "How do plants make their food?",
  concepts: ["Plants", "Leaves", "Photosynthesis", "Sunlight", "Water", "Carbon dioxide", "Sugar", "Oxygen"],
  links: [
    { source: "plants", target: "leaves", label: "have" },
    { source: "leaves", target: "photosynthesis", label: "carry out" },
    { source: "photosynthesis", target: "sunlight", label: "is powered by" },
    { source: "photosynthesis", target: "water", label: "uses" },
    { source: "photosynthesis", target: "carbon-dioxide", label: "uses" },
    { source: "photosynthesis", target: "sugar", label: "makes" },
    { source: "photosynthesis", target: "oxygen", label: "gives off" },
  ],
}));
mount(chart.dom());

// The concept map's own controls: + at a concept's side, icons on a link, a menu.
ui.attach(chart, widgets.conceptMap.ui(chart), { motion: true });
```

## Causal map

`factors` lists the factors, like `concepts`. A link runs from cause to effect. Its `sign` is `"+"` (the default) when more of the cause means more of the effect, and `"-"` when it means less. Each sign has its own colour and a disc near the arrowhead. Links curve, so a pair of opposite links both show.

### Example: Causal map

Factors joined by + and − links, with a feedback loop.

Try: Hover a link and click its sign icon to flip it, or **+** to put a factor in between. **Drag** from a factor’s port to another factor to link them. **Right-click** a link to pick its sign, reverse it or remove it.

```javascript
const chart = Elicit(widgets.causalMap({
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
    { source: "travel-time", target: "road-building" },
    { source: "road-building", target: "travel-time", sign: "-" },
    { source: "travel-time", target: "driving", sign: "-" },
    { source: "driving", target: "traffic" },
    { source: "travel-time", target: "public-transport" },
    { source: "public-transport", target: "driving", sign: "-" },
    { source: "traffic", target: "air-quality", sign: "-" },
  ],
}));
mount(chart.dom());

// The causal map's own controls: + at a factor's side, icons on a link, a menu.
ui.attach(chart, widgets.causalMap.ui(chart), { motion: true });
```

## Decision tree

`tree` is the root node, with its `children` nested. A node is `{ label, kind, branch, children }`. `kind` is `"decision"` (a square), `"chance"` (a circle) or `"outcome"` (a triangle). It defaults to `"decision"` for a node with children and `"outcome"` for a leaf. `branch` labels the link from the node’s parent. The tree grows left to right.

### Example: Decision tree

Decisions, chances and outcomes, with a label on each branch.

Try: Hover a node and click **+** to add a branch. **Double-click** a node or a branch to type. **Right-click** a node to change its kind or remove it with everything under it.

```javascript
const chart = Elicit(widgets.decisionTree({
  question: "Should we launch the new app this spring?",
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
}));
mount(chart.dom());

// The decision tree's own controls: + beside a node, a menu to set its kind.
ui.attach(chart, widgets.decisionTree.ui(chart), { motion: true });
```

## Card sort

`cards` start in the **Unsorted** pile. Drag each into one of the `categories`. In an open sort (`open: true`, the default) you can add, rename and remove categories; removing one returns its cards to the pile. In a closed sort (`open: false`) the categories are fixed. An open sort with no `categories` starts with one empty category.

### Example: Card sort

Ten pages to sort into three categories.

Try: **Drag** a card into a category, or back to the pile. **Double-click** a category’s name to rename it. **Right-click** the board to add a category.

```javascript
const chart = Elicit(widgets.cardSort({
  question: "Where would you expect to find each page?",
  cards: [
    "Pricing", "Plans and billing", "Contact us", "Help centre", "Blog",
    "About us", "Careers", "Sign in", "Shipping and returns", "Press kit",
  ],
  categories: ["Company", "Support", "Account"],
}));
mount(chart.dom());

// The card sort's own controls: a bin on a category, a menu that adds one.
ui.attach(chart, widgets.cardSort.ui(chart), { motion: true });
```

## Whiteboard

`notes` lists the notes. A string is a yellow sticky. A note is `{ id, label, kind, color, x, y }`: `kind` is `"sticky"` (the default), `"box"` or `"text"`, and `color` is `"yellow"`, `"orange"`, `"pink"`, `"violet"`, `"blue"`, `"green"` or `"grey"`. `links` joins two notes by id. A note with no `x` and `y` is placed in a cluster under the note it links to, and notes with no links follow in rows.

The preset adds a toolbar under the board:

- buttons that add a sticky, a box or text;
- swatches that set the colour of new notes and recolour the selected ones;
- a bin for the selected notes;
- **Tidy up**, which places every note again in one undo step.

### Example: Whiteboard

Coloured stickies and boxes, joined by arrows, with a toolbar.

Try: Click a note to select it, then a swatch to recolour it. **Drag** a note anywhere. **Drag** from a port to link two notes. **Double-click** a note to type. Click **Tidy up** to let the board place every note.

```javascript
const chart = Elicit(widgets.whiteboard({
  question: "How could we get more people to answer the survey?",
  notes: [
    { id: "reach", label: "Reach more people", kind: "box", color: "blue" },
    { id: "effort", label: "Make it less work", kind: "box", color: "violet" },
    { label: "Post it in the newsletter", color: "yellow" },
    { label: "Ask team leads to share it", color: "yellow" },
    { label: "Cut it to ten questions", color: "green" },
    { label: "Let people skip a question", color: "green" },
    { label: "Offer a small prize", color: "pink" },
    { label: "Ideas, not answers", kind: "text" },
  ],
  links: [
    { source: "post-it-in-the-newsletter", target: "reach" },
    { source: "ask-team-leads-to-share-it", target: "reach" },
    { source: "cut-it-to-ten-questions", target: "effort" },
    { source: "let-people-skip-a-question", target: "effort" },
  ],
}));
mount(chart.dom());

// The whiteboard's own controls: a toolbar of notes and colours, + at a port, a menu.
ui.attach(chart, widgets.whiteboard.ui(chart), { motion: true });
```

## The answer

`getData()` returns the board as rows: a nodes table, a nesting table that puts each card in its column or category and each field in its table, and a links table for the links and relationships. The rows use the option names: `label`, `kind`, `color`, `sign`, `source`, `target`, `sourceEnd`. A card’s or a field’s `parent` is its column’s, category’s or table’s id; an unsorted card’s `parent` is `"unsorted"`. A field’s id is `"table.field"`. A decision tree’s branch is its link’s `label`.

To change a diagram beyond what the options cover, start from the plain-mark versions on [Diagrams: flowcharts, data models and more](https://elicitjs.github.io/diagrams.md).
