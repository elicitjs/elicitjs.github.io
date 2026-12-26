# Data schema

> Source: https://elicitjs.github.io/schema/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A `schema` declares the dataset a chart elicits: each field's data **type**, its **domain** and the value a new row starts with. Elicit.js builds scales, draws axes and mints rows from the schema, so a chart works with no starter data. `structure` declares which tables the dataset holds. A dataset holds one table by default, and a network holds a nodes table and tables of links between the nodes (see [Structure](https://elicitjs.github.io/structure.md)).

## API reference

### `schema — Record<field, FieldInput>`

Declares each field of the elicited dataset: its data type, its domain and its creation default. Scales and minted rows read every field from the schema, and a mark declares no domain. `Elicit` requires `schema`. Without one, Elicit.js warns and infers each field’s type and domain from the seeded rows.

```ts
schema: { party: "categorical", share: [0, 100], group: ["A", "B"] }
schema: { [field]: { type, domain?, default?, open?, key?, to?, onDelete? } }
schema: { structure, tables: { [name]: { role?, directed?, multi?, selfLoops?, acyclic?, nesting?, sets?, fields } } }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `'quantitative'\|'categorical'\|'ordinal'\|'boolean'\|'temporal'\|'ref'\|'source'\|'target'\|'parent'\|'child'` |   | The field’s data type. Elicit.js infers the scale type from the data type: `linear` for `quantitative`, `time` for `temporal`, and `band`, `point` or `ordinal` for a discrete type (see [Scales](https://elicitjs.github.io/scales.md)). A `boolean` field holds `true` and `false`, scales as a category, and starts a created row at `false`. A `ref` field names a row of another table by its key, scales as a category, and takes its domain from the key column. `source` and `target` declare a reference that names one end of a link. `parent` and `child` name the ends of a link in a tree, and `set` and `member` the ends in a sets table (see [Sets](https://elicitjs.github.io/marks/sets.md)). A links table declares exactly one column of each type in its pair. |
| `domain` | `any[]` |   | The input values the field accepts, which set the scale’s domain and the axis. A quantitative or temporal domain takes `[min, max]`, or `[max, min]` to reverse the axis. A discrete domain lists the categories in order. `null` at one end removes the limit on that side, as in `[0, null]`, and the axis extends to the furthest row on that side. A temporal end takes a `Date` or an ISO string, such as `"2020-01-01"`. |
| `open` | `boolean` | `false` | Sets whether a discrete `domain` lists every allowed category or a starting set. With a closed domain, `edit.stack.cut()` assigns the next unused category and refuses the cut once none is left, and Elicit.js warns about a seeded value outside the domain. `open: true` lets a cut append a new category and skips the warning. The scale’s domain then lists the declared categories, then the other values in the rows in order of first appearance. A value leaves the scale’s domain when its last row is deleted. When a field has no `domain`, Elicit.js infers the domain from the rows, whatever `open` says. |
| `key` | `boolean` | `false` | Marks the column whose value identifies each row. A `ref` names rows by this column, and `create` writes a new identity into it: the first unused value of the `domain`, then a placeholder such as `Item 3`. A table declares at most one key, and a second throws. Pair `key` with `open: true` so the scale and the seed check accept identities beyond the `domain`. `open: false` with a `domain` limits `create` to the declared values, which caps the number of rows. |
| `to` | `string` | `the nodes table’s key` | On a `ref` field or a link end, names the target table or column: `"claims"` targets the `claims` table’s key column, `"claims.id"` names an explicit column, and `"id"` names a column of the nodes table. Without `to`, a reference targets the nodes table’s key. |
| `onDelete` | `'cascade' \| 'restrict' \| 'setNull'` | `'cascade'` | On a `ref` field or a link end, sets what happens when a referenced row is deleted. `"cascade"` deletes referencing rows in the same commit. `"restrict"` refuses deletion while any row still points to the deleted row. `"setNull"` clears the referencing column to `null` and keeps the referencing row. |
| `structure` | `'table' \| 'network'` | `'table'` | Declares which tables the dataset holds. `"table"` holds one table, declared by the bare field map. `"network"` holds a nodes table and one or more links tables, declared under `tables` (see [Network](https://elicitjs.github.io/marks/network.md)). A links table declared `nesting: true` turns the network into a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md). |
| `tables` | `Record<name, table>` |   | Declares the tables of a multi-table `structure`, keyed by name. The same name keys the table’s rows in `data` and `getData()`. A table declared as a bare field map takes the role its name matches. |
| `role` | `string` | `the table's name` | Sets the role the table fills in the structure: `nodes` or `links`. With `role`, an argument map can name its tables `claims` and `supports`, and marks still find them. A table that states a fact below, or declares an end column such as `source`, takes the `links` role without `role`. A table with no role and no role’s name holds plain rows, which a mark reaches by name. |
| `directed, multi, selfLoops, acyclic` | `boolean` | `false` | Facts about a links table, declared beside its `fields`. `directed` defaults to `false` (undirected) and sets whether a link runs from source to target. `multi` lets a gesture join two nodes with a second link. `selfLoops` lets a gesture join a node to itself. `acyclic` declares a directed acyclic graph (implies `directed: true` and `selfLoops: false`). See [Kinds of network](https://elicitjs.github.io/marks/network/types.md#kinds). |
| `nesting, tree` | `boolean` | `false` | `tree` and `nesting` declare the same fact about a links table: the links form a tree, where each node has at most one parent and no cycles. The table names its ends with the column types `parent` and `child`. A tree table implies `directed: true`, `multi: false` and `selfLoops: false`, and stating the opposite of one throws. A dataset holds at most one tree table. See [Hierarchy](https://elicitjs.github.io/marks/hierarchy.md). |
| `default` | `any` | `null` | The value the field takes in a created row. `null` leaves the field present and unset, for a later edit to fill. A `boolean` field defaults to `false`. |

Returns / emits: Elicit.js builds scales and draws axes from the schema, with no starter data. `create` sets every declared field to its `default`, then sets the positional fields from the pointer.

## Charts that start with no rows

With no rows, Elicit.js draws the axes from the schema's domains. A created row holds every declared field: positional fields take the pointer's value, and the other fields take their `default`, or `null` when the field declares none. Every edit on the mark applies to the new row at once.

### Example: Points created on an empty chart

The schema declares age, belief and class, and data is empty. create mints each row with all three fields.

Try: **Double-click** to create a point. **Drag** a point to move it. **Click** a point to cycle its class colour.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 36,
  },
  schema: {
    age: {
      type: "quantitative",
      domain: [0, 100],
    },
    belief: {
      type: "quantitative",
      domain: [0, 1],
      default: 0.5,
    },
    class: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
  },
  axes: {
    x: { title: "age" },
    y: { title: "belief" },
  },
  data: [], // The chart starts with no rows.
  onChange: (d) => console.log("elicited", d),
  marks: [
    point({
      size: 7,
      channels: {
        x: { field: "age" },
        y: { field: "belief" },
        fill: { field: "class" },
      },
      edits: [
        create({ gesture: "dblclick" }),
        move({ channels: ["x", "y"] }),
        cycle({
          channel: "fill",
          gesture: "click",
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Field short forms and domains

A schema can mix short forms and full field objects, in the bare field map and in a named table.

```js
const schema = {
  party: "categorical",
  share: [0, 100],
  region: ["North", "South"],
  year: {
    type: "temporal",
    domain: ["2020-01-01", "2025-01-01"],
  },
};
```

- A data type name such as `"categorical"` expands to `{ type: "categorical" }`.
- A pair of numbers expands to a quantitative field with that domain. `[0, null]` leaves the upper end open, and `[100, 0]` reverses the axis.
- A non-empty list of strings expands to a categorical field with that domain, including strings that look like dates.

Use the full object for numeric categories, ordinal categories, date ranges and the options `key`, `open` and `default`. An empty list, or a list that mixes numbers and strings, throws an error. `getSchema()` returns every field as a full object.

In a table's short form, the name `fields` holds the table's columns. To name a column `fields`, use the long form: `tables: { data: { fields: { fields: [0, 100] } } }`.

`null` at one end of a quantitative or temporal domain removes the limit on that side: `domain: [0, null]` accepts any value at or above 0. JSON has no `Infinity`, so `null` marks the open end in both JavaScript and JSON. On the open side, the axis extends to the furthest row.

A quantitative or temporal domain written high to low, `domain: [10, 0]`, reverses the axis. The fields on one axis share one scale, and the axis spans all their domains in the direction they are written. If the fields' directions disagree, the first field's direction applies and Elicit.js warns with the field names.

A declared quantitative or temporal domain limits the field's values: an edit clamps a value to the domain. A [zoom](https://elicitjs.github.io/editing/axis.md#wheel) changes the drawn domain and keeps the limit.

## Tables

`structure` declares which tables the dataset holds. When the schema has no `structure`, the dataset holds one table, and the schema's field map declares its columns:

```js
schema: {
  age: {
    type: "quantitative",
    domain: [18, 80],
  },
  belief: {
    type: "quantitative",
    domain: [0, 1],
  },
},
```

`structure: "network"` declares a `nodes` table and a `links` table under `tables`, each with its own columns. A column of type `source` or `target` names one end of a link by the key of a node.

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
```

For a network, `getData()` and `onChange` report one array of rows per table, keyed by table name. `data` and `setData()` take the same shape. A bare array seeds the primary table, and an omitted table starts empty.

`role` sets the part a table plays when its name differs from the role: `claims: { role: "nodes", fields: { … } }`. A links table can also state facts about its links, such as `directed` or `tree`, and a dataset can hold several links tables. See [Structure](https://elicitjs.github.io/structure.md) for networks and hierarchies.

## Keys and references

Two field options join one table to another. `key: true` marks the column whose value identifies each row. `type: "ref"` marks a column whose value names a row of another table by that key. The types `source`, `target`, `parent`, `child`, `set` and `member` declare a reference that is also one end of a link.

Key values must stay unique and non-null on every write. Renaming a row’s key cascades the new value to every referencing column in the same commit.

A reference takes its `domain` from the target key column, so the identities are listed once. Without `to`, a reference targets the nodes table’s key column. Set `to: "table"` to target another table’s key column, or `to: "table.column"` to name a column explicitly.

Elicit.js keeps seeded rows as given and warns once about any duplicate key, null key or dangling reference. On later edits, `ds.set()` and `ds.apply()`, Elicit.js refuses writes that introduce a missing reference. `onDelete` on a reference sets what happens when a referenced row is deleted: `"cascade"` (the default) deletes referencing rows, `"restrict"` refuses the deletion while references remain, and `"setNull"` clears the referencing column to `null`.

`create` writes a new identity into the key of each row it mints: the first unused value of the key's `domain`, then a placeholder such as `Item 3`. Pair `key` with `open: true` so the key's scale and the seed check accept identities beyond the declared `domain`. To write a name in place, put `editText()` on a `text` mark.

`open: false` on a key with a `domain` limits `create` to the declared values. `create` hands out the declared values one at a time and mints no row once the values run out, which caps the number of rows.

A single table can declare a `key` too, and every row `create` mints gets an identity:

### Example: New rows that each get an id

The table declares id as its key column, and a create edit mints a row with a new id on each click. The text channel draws each row's id.

Try: **Click** empty space to add a row. The new dot shows its minted `id`. **Drag** a dot to move it. **Alt-click** a dot to remove it.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 20,
    right: 16,
    bottom: 34,
    left: 44,
  },
  data: [
    { id: "r1", effort: 30, value: 70 },
    { id: "r2", effort: 65, value: 40 },
  ],
  schema: {
    id: {
      type: "categorical",
      key: true,
      open: true,
    },
    effort: {
      type: "quantitative",
      domain: [0, 100],
    },
    value: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    node({
      size: 9,
      fill: "#50AEB7",
      edits: [create(), remove({ when: when.alt })],
      channels: {
        x: {
          field: "effort",
          edit: move({ channels: ["x", "y"] }),
        },
        y: { field: "value" },
        text: { field: "id" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Choosing which table a mark draws

Each mark draws the rows of one table, named by the mark's `table` option. A single-table chart needs no `table`.

When a mark has no `table`, the mark draws the **primary** table: the only table of a `structure: "table"` dataset, or the nodes table of a network. `link()` draws the links table instead. With several links tables, give `link()` a `table`.

Set `table` to draw another table with any mark:

```js
barY({
  table: "links",
  channels: {
    x: "source",
    y: "strength",
  },
});
```

An edit on the mark writes rows of the mark's table, and `getData()` reports the change under that table's name. If `table` names a table the schema does not declare, Elicit.js warns and the mark draws its default table.

Each positional channel has one scale across the chart. If fields of different data types share an axis, Elicit.js warns and uses the first field's type. Draw the second table in its own chart instead.

### Example: Bars drawn from the links table

barY with table: "links" draws a bar for each link, with source on x and strength on y. move() on y edits strength.

Try: **Drag** a bar up or down. The link's `strength` changes in the `links` table.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
  margins: {
    top: 20,
    right: 16,
    bottom: 34,
    left: 44,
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
        y: {
          field: "strength",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Temporal fields

`type: "temporal"` declares a field of dates. A temporal field takes a `time` scale, and edits convert a pixel back into a date as on any continuous axis. Elicit.js stores an ISO string or epoch number from `data` or `setData()` as a `Date`, so `getData()` returns `Date`s. The field's `domain` takes `Date`s or ISO strings. JSON has no dates, so a JSON spec writes `["2020-01-01", "2021-01-01"]`. If the domain holds a string that is not a date, Elicit.js warns and ignores the domain.

### Example: Beliefs placed on a time axis

The temporal field when takes a time scale over its domain. Each created point holds a Date.

Try: **Double-click** to record a belief at a date. **Drag** a point to adjust it.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 36,
  },
  schema: {
    when: {
      type: "temporal",
      domain: ["2020-01-01", "2026-01-01"],
    },
    belief: {
      type: "quantitative",
      domain: [0, 1],
      default: 0.5,
    },
  },
  axes: {
    x: { title: "when" },
    y: { title: "belief" },
  },
  data: [],
  marks: [
    point({
      size: 7,
      fill: "#1B3F60",
      channels: {
        x: { field: "when" },
        y: { field: "belief" },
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

## Boolean fields

`type: "boolean"` declares a field whose values are `true` and `false`. The domain defaults to `[false, true]`. Elicit.js warns about any domain with other values, and about `open`, and ignores both. Declare `[true, false]` to list `true` first in the legend and the colours. A created row gets `false` when the field has no `default`. Elicit.js scales a boolean field as a category, and `cycle()` flips the value.

### Example: A boolean field that a click flips

sure: { type: "boolean" } sets the fill. cycle() on fill flips the value.

Try: **Click** a point to flip `sure`. **Double-click** to add a point, which starts with `sure` set to `false`.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 36,
  },
  schema: {
    guess: {
      type: "quantitative",
      domain: [0, 100],
    },
    sure: { type: "boolean" },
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
        fill: {
          field: "sure",
          edit: cycle(),
        },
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
