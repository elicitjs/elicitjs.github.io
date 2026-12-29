# Selection

> Source: https://elicitjs.github.io/editing/selection/ · Elicit.js 0.9.1-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

The **selection** holds the rows you have picked. Elicit.js keeps the selection beside the data as **interface state**, so selecting a row leaves the answer unchanged. `edit.select()` makes a mark selectable, and Elicit.js draws the `selected` effect on each selected row. An edit that needs a row to write, such as a legend picker or an external control, writes the selected rows.

## API reference

### `edit.select`

Makes a mark selectable. The chart keeps the selection as **interface state**, beside the data, so selecting a row writes no `selected` column. A selection fires no `change`, adds no undo step and leaves the elicited rows unchanged.

JSON keyword: `edit.select`

```ts
edit.select({ multi, exclusive, toggle }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `multi` | `boolean` | `true` | Shift+click or Meta+click adds a row to the selection or removes a selected row, and a plain click replaces the selection. Set `multi: false` to ignore modifier keys and keep single selection. |
| `exclusive` | `boolean` | `true` | Selecting a row clears the other rows. false makes every click add or remove a row, with no modifier, for a chart that always selects several rows. |
| `toggle` | `boolean` | `true` | A click on the only selected row deselects the row. With exclusive: false, a click on any selected row deselects that row. false keeps a clicked row selected. |

### `edit.brushSelect`

Drag a rectangle, a band or a freehand lasso over the plot to select every mark inside the region. `brushSelect` tests marks in pixels, so the brush selects on any positional scale: continuous, temporal, log, band, point or geographic. With `edit.move()` on the mark, a drag on any selected mark moves every selected row together.

JSON keyword: `edit.brushSelect`

```ts
edit.brushSelect({ shape, multi, exclusive, clear, live }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `shape` | `'rect' \| 'lasso' \| 'x' \| 'y'` | `'rect'` | The brush region: a rectangle ('rect'), a freehand polygon ('lasso'), a full-height band across x ('x') or a full-width band across y ('y'). |
| `multi` | `boolean` | `true` | Shift+drag or Meta+drag adds the brushed marks to the selection, and a plain brush replaces the selection. |
| `exclusive` | `boolean` | `true` | A plain brush replaces the selection. false makes every brush add to the selection, with no modifier. |
| `clear` | `boolean` | `true` | A click on empty space clears the selection. false keeps the selection. |
| `live` | `boolean` | `true` | The selection updates during the drag. false updates the selection only on release. |

### `Selection API`

The selection has its own methods beside `getData` and `setData`, and its own `select` event. A click on a mark with `edit.select()`, `Enter` or `Space` on a focused mark, and the methods below all change the same set of selected rows, and each change fires `select`. A row of the primary table is named by its index, and a row of another table by `{ table, index }`. Indices count the rows that `getData()` reports.

No JSON form: this is called in JavaScript.

```ts
chart.getSelection() → row | null         ·   chart.getSelectionAll() → row[]
chart.select(row | row[] | null) → boolean      // row: index | { table, index }
chart.toggleSelection(row) → boolean      ·   chart.selectAll(options?) → boolean
chart.selectWhere(field, value, options?) → boolean
chart.selectWhere(predicate, options?) → boolean
chart.clearSelection() → boolean          ·   chart.on('select', (first, all) => …)
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `getSelection / getSelectionAll` | `() => row \| null / row[]` |   | getSelectionAll returns every selected row: the primary table's indices in ascending order, then each other table's rows as { table, index }. getSelection returns the first of these, the lowest selected index, as a single value even when several rows are selected. A removed row drops out of the selection. |
| `select` | `(row \| row[] \| null)` |   | Replaces the selection. An array selects exactly those rows in one commit. null, an empty array or an out-of-range index clears the selection. A table that the dataset lacks raises a warning. |
| `toggleSelection / selectAll` | `(row) / (options?)` |   | toggleSelection adds or removes one row and leaves the other rows selected, as a Shift+click does. selectAll selects every reported row of the primary table, or of options.table when given. |
| `selectWhere` | `(field, value, options?) or (predicate, options?)` | `all: false` | Searches the primary table, or options.table when given. The predicate receives a copy of each row and the row's reported index. { all: true } selects every match, and the default selects the first match. No match clears the selection. |
| `clearSelection` | `()` |   | Clears the selection. The select event fires only when a row was selected. |
| `on('select')` | `(first, all) => void` |   | Fires each time the selection changes, with getSelection() and getSelectionAll(). Selecting changes no data, so the change event stays silent. |

## Selection as interface state

Selecting a row adds nothing to `getData()`, fires no `change` and adds no undo step. The selection survives edits, and `setData()` or a change of stage clears the selection. The selection reports each change through its own `select` event.

`edit.select()` selects the row of the mark you click, with a direct pick. A plain click selects one row and clears the rest. A click on the only selected row deselects that row.

### Example: Bars that a click selects

edit.select() outlines the bar you click. getData() returns the same rows, with no new column.

Try: **Click** a bar to select it, and **click** the bar again to deselect it. **Drag** the top of a bar to change its value.

```javascript
const chart = Elicit({
  width: 380,
  height: 210,
  margins: {
    top: 20,
    right: 16,
    bottom: 30,
    left: 40,
  },
  data: [
    { name: "A", value: 12 },
    { name: "B", value: 8 },
    { name: "C", value: 15 },
    { name: "D", value: 6 },
  ],
  schema: {
    name: ["A", "B", "C", "D"],
    value: [0, 16],
  },
  marks: [
    barY({
      fill: "#50AEB7",
      channels: {
        x: "name",
        y: {
          field: "value",
          edit: move(),
        },
      },
      edits: [edit.select()],
    }),
  ],
});
mount(chart.dom());
```

## Seeing the selection

Elicit.js draws the `selected` [effect](https://elicitjs.github.io/effects.md) on selected rows. The default `selected` effect traces each mark’s edge in a deep shade of the mark’s own colour. The effect applies to every mark that draws the row, so selecting a bar also outlines a dot that draws the same row. Restyle the effect on the spec, or in the [theme](https://elicitjs.github.io/theming.md#highlights) for every chart:

```js
effects: {
  selected: {
    outline: {
      color: "#2563eb",
      width: 3,
    },
  },
},
```

When a row is in several states, `selected` overrides `hovered`, and `grabbed` overrides `selected`, so a row you are dragging shows as grabbed.

## Selecting several rows

`edit.select()` enables multi-selection by default (`multi: true`), matching `edit.brushSelect()`. `Shift`+click or `Meta`+click adds a row to the selection or removes a selected row. A plain click replaces the whole selection. Set `multi: false` to keep single selection, or set `exclusive: false` to make every click add or remove a row without a modifier.

An edit that writes the selected row writes **every** selected row, so one swatch click changes the category of the whole selection.

### Example: Bars selected with Shift+click and recoloured from the legend

edit.select() builds a selection of bars with Shift+click. One click on a legend swatch sets group on every selected bar.

Try: Press **Select values above 10** to select A and C. **Shift+click** a bar to add the bar or remove it, then **click** a legend swatch.

```javascript
const chart = Elicit({
  width: 380,
  height: 210,
  margins: {
    top: 20,
    right: 16,
    bottom: 30,
    left: 40,
  },
  data: [
    { name: "A", value: 12, group: "North" },
    { name: "B", value: 8, group: "South" },
    { name: "C", value: 15, group: "East" },
    { name: "D", value: 6, group: "West" },
  ],
  schema: {
    name: ["A", "B", "C", "D"],
    group: ["North", "South", "East", "West"],
    value: [0, 16],
  },
  marks: [
    barY({
      channels: {
        x: "name",
        y: "value",
        fill: {
          field: "group",
          edit: edit.legend.category(),
        },
      },
      edits: [edit.select({ multi: true })],
    }),
  ],
});
mount(chart.dom());

const high = document.createElement("button");
high.textContent = "Select values above 10";
high.onclick = () =>
  chart.selectWhere((row) => row.value > 10, {
    all: true,
  });
mount(high);
```

## Brush and lasso selection

`edit.brushSelect()` selects every mark inside a region that you drag over empty space. `shape` sets the region: `"rect"` (the default) draws a rectangle, `"lasso"` a freehand polygon, `"x"` a full-height vertical band and `"y"` a full-width horizontal band. Hold `Shift` or `Meta` (`Cmd` on a Mac) while brushing to add to the current selection. A click on empty space clears the selection.

When several rows are selected, an edit on a selected mark acts on the whole selection:

- `edit.move()` moves every selected row together.
- `edit.duplicate()` copies every selected row.
- `edit.cycle()` and `edit.legend.category()` change the category of every selected row.
- `edit.slide()`, `edit.resize()` and `edit.rotate()` adjust every selected row together.
- `edit.remove()` deletes every selected row in one step.
- `edit.hierarchy.nest()` moves every selected node to the new parent.

An edit on an unselected mark changes only that mark’s row.

### Example: Points selected with a brush and moved or recoloured together

edit.brushSelect() selects the points inside a box that you drag on empty space. A drag on a selected point moves every selected point, and a legend swatch sets group on every selected point.

Try: **Drag** across empty space to select points with a box. **Drag** a selected point to move every selected point, or **click** a legend swatch to change the group of every selected point. **Click** empty space to clear the selection.

```javascript
const chart = Elicit({
  width: 400,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 40,
  },
  data: [
    { x: 20, y: 70, group: "A" },
    { x: 30, y: 60, group: "A" },
    { x: 25, y: 48, group: "A" },
    { x: 70, y: 35, group: "B" },
    { x: 80, y: 25, group: "B" },
  ],
  schema: {
    x: [0, 100],
    y: [0, 100],
    group: ["A", "B"],
  },
  marks: [
    point({
      size: 8,
      channels: {
        x: "x",
        y: "y",
        fill: "group",
      },
      edits: [
        edit.brushSelect(),
        edit.select({ multi: true }),
        edit.move(["x", "y"]),
      ],
    }),
  ],
  elements: [
    elements.legendColor({
      channel: "fill",
      anchor: "top",
      edit: edit.legend.category(),
    }),
  ],
});
mount(chart.dom());
```

### Example: Bars selected with a vertical band and dragged together

brushSelect({ shape: "x" }) selects every bar that the band crosses. A drag on one selected bar moves the top of every selected bar by the same amount.

Try: **Drag** across empty space above two bars to select both bars. **Drag** either selected bar up or down to change both heights together.

```javascript
const chart = Elicit({
  width: 400,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 40,
  },
  data: [
    { name: "Q1", value: 30 },
    { name: "Q2", value: 55 },
    { name: "Q3", value: 45 },
    { name: "Q4", value: 70 },
  ],
  schema: {
    name: ["Q1", "Q2", "Q3", "Q4"],
    value: [0, 100],
  },
  marks: [
    barY({
      fill: "#50AEB7",
      channels: {
        x: "name",
        y: {
          field: "value",
          edit: move(),
        },
      },
      edits: [
        edit.brushSelect({ shape: "x" }),
        edit.select({ multi: true }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Setting the selection from code

A call from your code and a click set the selection the same way. The dataset holds the selection, so [charts that share a dataset](https://elicitjs.github.io/dataset.md#history) show one selection. [External controls](https://elicitjs.github.io/editing/external-controls.md#selection) covers the related API.

```js
chart.select(2);                                 // selects row 2 alone
chart.select([0, 2]);                            // selects rows 0 and 2 alone
chart.toggleSelection(3);                        // adds or removes row 3
chart.selectAll();
chart.selectAll({ table: "links" });             // selects every link row
chart.selectWhere("group", "North", { all: true });   // selects every North row
chart.selectWhere("weight", 1, { table: "links", all: true });
chart.clearSelection();

chart.getSelection();                            // 0  (the lowest, or null)
chart.getSelectionAll();                         // [0, 2]
chart.on("select", (first, all) => …);
```

A row of the primary table is named by its index. On a network or hierarchy, a row of another table is named by `{ table, index }`, as in `chart.select({ table: "links", index: 1 })`. `getSelectionAll()` lists such rows after the primary table’s rows, as in `[0, 2, { table: "links", index: 1 }]`. Pass `{ table }` to `selectAll` or `selectWhere` to search another table.

`selectWhere` selects the first match by default. Pass `{ all: true }` to select every row of a category, which a control that names a value usually needs. `chart.selectWhere(d => d.score > 80, { all: true })` selects every row with a score above 80. The predicate receives a copy of each row and the row’s index in `getData()`. `selectWhere` skips context rows, and clears the selection when no row matches.

Selecting the rows that are already selected, in any order, returns `false` and fires no `select` event. When rows are selected, `setData()` clears the selection and calls each `select` listener once with `(null, [])`.

## Edits that read the selection

A gesture that names no row of its own writes the selected rows. A [legend](https://elicitjs.github.io/editing/legend.md) picker is the main case: a swatch names a *value*, so the picker’s `row` defaults to the selection.

Elicit.js draws a ring around the swatch that matches the selection. With nothing selected and more than one row, a picker has no target, and no swatch has a ring. In a table with one row, the picker writes that row. If the table has more than one row and no mark on the table carries `edit.select()` or `edit.brushSelect()`, Elicit.js warns that the picker has no target.
