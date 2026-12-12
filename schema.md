# Data schema

> Source: https://elicitjs.github.io/schema/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A `schema` declares the output dataset: each field's **type**, **domain**, and creation default. It is the source of truth for a field's scale, so an elicitation interface resolves scales, draws axes, and mints data with **zero starter data**. `structure` says which tables that dataset has: one by default, or a network of nodes and the links between them (see [Structure](https://elicitjs.github.io/structure.md)).

## API reference

### `schema — Record<field, FieldInput>`

Required on `Elicit` — marks never own domains. Each field maps to a spec that fixes its measurement type, range and creation default — the source of truth a scale and a minted datum both read.

```ts
schema: { party: "categorical", share: [0, 100], group: ["A", "B"] }
schema: { [field]: { type, domain?, default?, open?, key? } }
schema: { structure, tables: { [name]: { role?, directed?, multi?, selfLoops?, nesting?, fields } } }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `'quantitative'\|'categorical'\|'ordinal'\|'boolean'\|'temporal'\|'ref'\|'source'\|'target'\|'parent'\|'child'` |   | The field’s measurement type — picks the scale family (quantitative→linear, categorical→band/ordinal, temporal→time). `boolean` holds `true` and `false`: its domain is always `[false, true]`, it scales as a category, and a created row gets `false`. `ref` means the value names a row of another table by its key; it scales as a category, and its domain comes from the column it points at. `source` and `target` are references that name the two ends of a link, and `parent` and `child` the two ends of a link in a tree. A links table has one column of each of its pair. |
| `domain` | `any[]` |   | The field’s data range or category list; feeds the resolved scale and the axis. A quantitative or temporal domain is `[min, max]`. Write `null` at an end for no limit on that side: `[0, null]`. The axis then reaches the furthest row on that side. A temporal end is a Date or an ISO string, such as `"2020-01-01"`. |
| `open` | `boolean` | `false` | Is the domain a ceiling or a starting set? Closed (the default) means the declared categories are the whole vocabulary: `edit.stack.cut()` hands out the unused ones and refuses once they run out, and a seed value outside the domain is reported. `open: true` lets a cut append a new category and skips that check. The scale then shows every value in the rows: the declared categories first, then the others in the order they first appear. A value that is only in the rows leaves the scale with its last row. A field with no `domain` is open either way — its domain is inferred from the data. |
| `key` | `boolean` | `false` | This field is the table’s identity — the column a `ref` points at, and the one `create` writes a fresh value into when it mints a row. One per table. Pair it with `open: true` so a gesture can mint an identity without asking you to type; a closed `domain` caps how many rows may exist. |
| `to` | `string` | `the nodes table’s key` | On a `ref` field or a link’s end, which column it points at: `"id"` for a column of the nodes table, `"links.id"` for another table’s. You rarely need it. |
| `structure` | `'table' \| 'network'` | `'table'` | Which tables the dataset has. `"table"` is one, and its schema is the bare field map above. `"network"` is a nodes table and its links tables, under `tables` — see [Network](https://elicitjs.github.io/marks/network.md). A links table declared `nesting: true` makes it a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md). |
| `tables` | `Record<name, table>` |   | Under a multi-table `structure`, the tables by **name** — and the name is the key you seed `data` with and read `getData()` back by. A table whose value is a bare field map takes its role from its own name. |
| `role` | `string` | `the table's name` | Which role in the structure this table fills (`nodes`, `links`). Separate from the name, so an argument map can call its tables `claims` and `supports` and marks still find them. A table that states a fact below, or has a `source` and a `target` column, is a links table without it. A table with neither a role nor a role’s name is a plain table. |
| `directed, multi, selfLoops` | `boolean` |   | Facts about a links table, beside its `fields`: whether a link has a direction, whether two nodes can hold several links, and whether a link can join a node to itself. See [Kinds of network](https://elicitjs.github.io/marks/network/types.md#kinds). |
| `nesting, tree` | `boolean` | `false` | Two names for one fact about a links table: its links form a tree, where every node has at most one parent and none sits inside itself. Its ends are the column types `parent` and `child`. It is directed, with one link between two nodes and no loops, and stating the opposite throws. A dataset holds one such table. See [Hierarchy](https://elicitjs.github.io/marks/hierarchy.md). |
| `default` | `any` | `null` | The value a newly-created datum gets for this field (`null` = present but unset, editable later). |

Returns / emits: With a schema, a mark resolves scales and draws axes from **no starter data**; `create` seeds every declared field before the pointer places the positional ones.

## An empty chart that knows its axes

With no data, the axes come from the schema. Every created point carries all declared fields, from the pointer or the field's default, so it is editable at once.

### Example: Elicit from nothing

schema declares age / belief / class; create mints fully-formed data.

Try: **Double-click** to create · **drag** to move · **click** to cycle the class colour.

```javascript
const chart = Elicit({
  width: 380, height: 260,
  margins: { top: 16, right: 16, bottom: 30, left: 36 },
  schema: {
    age:    { type: "quantitative", domain: [0, 100] },
    belief: { type: "quantitative", domain: [0, 1], default: 0.5 },
    class:  { type: "categorical",  domain: ["A", "B", "C"] },
  },
  axes: { x: { title: "age" }, y: { title: "belief" } },
  data: [],   // start from nothing
  onChange: (d) => console.log("elicited", d),
  marks: [
    point({
      size: 7,
      channels: {
        x: { field: "age" }, y: { field: "belief" },
        fill: { field: "class" },
      },
      edits: [
        create({ gesture: "dblclick" }),
        move({ channels: ["x", "y"] }),
        cycle({ channel: "fill", gesture: "click" }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Short forms for fields

You can mix short forms and full field definitions in the same schema, even in a named table.

```js
const schema = {
  party: "categorical",
  share: [0, 100],
  region: ["North", "South"],
  year: { type: "temporal", domain: ["2020-01-01", "2025-01-01"] }
}
```

- A measurement name such as `"categorical"` means `{ type: "categorical" }`.
- Two numbers give a quantitative domain. Use `[0, null]` to leave the upper end open or `[100, 0]` to reverse the axis.
- A non-empty list of strings gives a categorical domain, even if the strings look like dates.

Use the full object for numeric categories, ordered categories, date ranges and options such as `key`, `open` or `default`. An empty list or a mix of numbers and strings has no short form. `getSchema()` returns expanded field objects.

The name `fields` identifies a table’s columns. To use it as a column name, put it inside the table’s field map, as in `tables: { data: { fields: { fields: [0, 100] } } }`.

## How many tables

`structure` says which tables the dataset has. Leave it out and you get one, whose columns are the schema itself:

```js
schema: {
  age: { type: "quantitative", domain: [18, 80] },
  belief: { type: "quantitative", domain: [0, 1] },
}
```

Leave one end of a numeric or temporal domain open with `null`: `domain: [0, null]` keeps a value at or above 0, with no ceiling. JSON has no `Infinity`, so `null` is the spelling in both JavaScript and JSON. The axis reaches the furthest row on the open side.

Write a numeric or temporal domain high to low, `domain: [10, 0]`, to reverse its axis. Fields on one axis share it, and the axis spans all their domains. It runs the way they are written. When they disagree, the first field's direction wins and a warning names the fields.

A declared numeric or temporal domain is the limit on the field's values. A [zoom](https://elicitjs.github.io/editing/axis.md#wheel) changes what is drawn and leaves that limit.

`structure: "network"` gives a `nodes` table and a `links` table under `tables`. Each has its own columns, so a node and a link both carry their own attributes. The column types `source` and `target` name the two ends of a link. Each is a reference to a node.

```js
schema: {
  structure: "network",
  tables: {
    nodes: {
      id: { type: "categorical", key: true, open: true },
      x: { type: "quantitative", domain: [0, 100] },
      y: { type: "quantitative", domain: [0, 100] },
    },
    links: {
      source: { type: "source" },
      target: { type: "target" },
    },
  },
}
```

For a network, `getData()` and `onChange` report arrays keyed by table name. You can also pass this shape to `data` and `setData()`. A bare array supplies the primary table. Omitted tables start empty.

Give a table a `role` to name it for your data: `claims: { role: "nodes", fields: { … } }`. A links table can also state facts about its links, such as `directed` or `tree`, and several links tables can share a dataset. See [Structure](https://elicitjs.github.io/structure.md) for networks and hierarchies.

## Keys and references

Two field declarations join one table to another. `key: true` marks the column that identifies a row. `type: "ref"` marks a column that names one. `source`, `target`, `parent` and `child` are references that also say which end of a link the column is.

A reference reads its `domain` from the key column, so you list identities once. It names the nodes' key unless `to: "table.column"` names another. A value that names no row is reported when you seed it, and dropped when it becomes dangling: delete a node and its links go with it.

Pair `key` with `open: true` so a creating edit can mint a fresh identity automatically. Naming is a separate act: put `editText()` on a `text` mark and write the label in place.

A closed `domain` on a key is a fixed roster. `create` hands out the declared values one at a time and stops when they run out, which caps the number of rows.

None of this needs a network. A single table can declare a `key` too, and every row you create gets an identity:

### Example: A keyed table

One table, a `key` column, and `create`. New rows arrive already identified.

Try: **Click** empty space to add a row and watch its `id`. **Drag** a dot to move it, **Alt-click** to remove it.

```javascript
const chart = Elicit({
  width: 380, height: 240,
  margins: { top: 20, right: 16, bottom: 34, left: 44 },
  data: [
    { id: "r1", effort: 30, value: 70 },
    { id: "r2", effort: 65, value: 40 },
  ],
  schema: {
    id: { type: "categorical", key: true, open: true },
    effort: { type: "quantitative", domain: [0, 100] },
    value: { type: "quantitative", domain: [0, 100] },
  },
  marks: [
    node({
      size: 9,
      fill: "#50AEB7",
      edits: [create(), remove({ when: when.alt })],
      channels: {
        x: { field: "effort", edit: move({ channels: ["effort", "value"] }) },
        y: { field: "value" },
        text: { field: "id" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Which table a mark draws

Every mark draws exactly one table, named by its `table` option. A single-table interface needs no `table`.

With no `table`, a mark draws the **primary** table: the only one on a `structure: "table"` interface, and the nodes on a network. `link()` draws the links table instead.

Use `table` when you want an ordinary mark over another table:

```js
barY({ table: "links", channels: { x: "source", y: "strength" } })
```

An edit on that mark writes rows of that table, and `getData()` shows the change there. A name the schema does not declare is reported, and the mark falls back to the primary table.

Positional scales are shared across the interface. Two tables that encode different kinds of field on the same axis disagree about its type, and this is reported. Give the second mark its own chart instead.

### Example: A bar of link weights

An ordinary barY over the links table. Same channels, same edits — only `table` differs.

Try: **Drag** a bar. The change lands in the `links` table.

```javascript
const chart = Elicit({
  width: 380, height: 220,
  margins: { top: 20, right: 16, bottom: 34, left: 44 },
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: { type: "categorical", key: true, open: true },
        x: { type: "quantitative", domain: [0, 100] },
        y: { type: "quantitative", domain: [0, 100] },
      },
      links: {
        source: "source",
        target: "target",
        strength: [0, 1],
      },
    },
  },
  data: {
    nodes: [
      { id: "a", x: 20, y: 70 },
      { id: "b", x: 70, y: 82 },
      { id: "c", x: 78, y: 26 },
    ],
    links: [
      { source: "a", target: "b", strength: 0.9 },
      { source: "b", target: "c", strength: 0.3 },
      { source: "c", target: "a", strength: 0.6 },
    ],
  },
  marks: [
    barY({
      table: "links",
      fill: "#50AEB7",
      channels: {
        x: "source",
        y: { field: "strength", edit: move() },
      },
    }),
  ],
});
mount(chart.dom());
```

## A temporal axis

`type: "temporal"` on a field. Dates place, drag, and invert like any continuous axis. A temporal column holds `Date`s: an ISO string or epoch number in `data` or `setData()` is stored as a `Date`, so `getData()` returns `Date`s. The field's `domain` takes `Date`s or ISO strings. JSON has no dates, so a JSON spec writes `["2020-01-01", "2021-01-01"]`. A string that is not a date is reported, and the domain is ignored.

### Example: Beliefs over time

A temporal domain drives a time scale; created points carry real Dates.

Try: **Double-click** to record a belief at a point in time · **drag** to adjust.

```javascript
const chart = Elicit({
  width: 380, height: 260,
  margins: { top: 16, right: 16, bottom: 30, left: 36 },
  schema: {
    when:   { type: "temporal", domain: ["2020-01-01", "2026-01-01"] },
    belief: { type: "quantitative", domain: [0, 1], default: 0.5 },
  },
  axes: { x: { title: "when" }, y: { title: "belief" } },
  data: [],
  marks: [
    point({
      size: 7, fill: "#1B3F60",
      channels: {
        x: { field: "when" }, y: { field: "belief" },
      },
      edits: [
        create({ gesture: "dblclick" }),
        move({ channels: ["x", "y"] }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## A yes-or-no field

`type: "boolean"` on a field whose values are `true` and `false`. Its domain is always `[false, true]`, so you declare none. Declare `[true, false]` to put `true` first in a legend and its colours. A created row gets `false` unless you set a `default`. It draws like a category, and `cycle()` flips it.

### Example: A yes-or-no field

sure: { type: "boolean" }, coloured by fill and flipped by cycle().

Try: **Click** a point to flip `sure` · **double-click** to add a point, which starts unsure.

```javascript
const chart = Elicit({
  width: 380, height: 220,
  margins: { top: 16, right: 16, bottom: 30, left: 36 },
  schema: {
    guess: { type: "quantitative", domain: [0, 100] },
    sure:  { type: "boolean" },
  },
  axes: { x: { title: "guess" } },
  legends: true,
  data: [
    { guess: 30, sure: true },
    { guess: 55, sure: false },
    { guess: 70, sure: false },
  ],
  marks: [
    point({
      size: 9,
      channels: {
        x: { field: "guess" },
        fill: { field: "sure", edit: cycle() },
      },
      edits: [
        create({ gesture: "dblclick" }),
        move({ channels: ["x"] }),
      ],
    }),
  ],
});
mount(chart.dom());
```
