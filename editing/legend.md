# Legend pickers & editing

> Source: https://elicitjs.github.io/editing/legend/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A legend can take input as well as draw a key for an encoding. Click a swatch to set a categorical field, or drag a ramp handle to set a continuous value. `edit.scale.categories()` lets you add, rename and remove the scale’s categories from the legend. In a table with more than one row, a picker writes the selected rows.

## API reference

### `edit.legend.category()`

Makes each legend swatch a click target that sets a categorical field on the legend’s target rows.

JSON keyword: `edit.legend.category`

```ts
edit.legend.category(options?)
```

Returns / emits: An **Edit** for a legend. `edit.legend.category()` takes the universal edit options and no options of its own. The legend’s [`row`](https://elicitjs.github.io/marks/legend.md#api) option names the rows that a click writes. With no `row`, a click writes the selection, or the only row of a one-row table. With neither, a click writes nothing.

### `edit.legend.value()`

Adds a draggable handle to a continuous colour ramp.

JSON keyword: `edit.legend.value`

```ts
edit.legend.value(options?)
```

Returns / emits: An **Edit** for a legend. `edit.legend.value()` takes the universal edit options and no options of its own. The handle writes the same target rows as `edit.legend.category()`: the legend’s `row`, else the selection, else the only row of a one-row table.

### `edit.scale.categories()`

Adds controls to a legend that add, rename and remove the categories of the scale’s domain.

JSON keyword: `edit.scale.categories`

```ts
edit.scale.categories(options?)
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `"rescale" \| "grow"` | `"rescale"` | "rescale" keeps the chart size and narrows each category. "grow" keeps each category’s size and resizes the chart by one step for each added category. "grow" resizes the chart only for a positional scale. |

## Categorical swatch pickers

Pass `edit: edit.legend.category()` to a legend to make each swatch a click target. A click sets the channel’s field on the target row to the swatch’s category, and the mark redraws in the new colour.

### Example: A legend that sets the category of one point

The data holds one row, so a click on a swatch sets status on that row.

Try: **Click** a swatch to change the point’s status and colour.

```javascript
const chart = Elicit({
  width: 340,
  height: 200,
  margins: {
    top: 20,
    right: 16,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [{ status: "Active" }],
  schema: {
    status: {
      type: "categorical",
      domain: ["Active", "Paused", "Archived"],
    },
  },
  marks: [
    point({
      size: 40,
      channels: {
        x: { value: 100 },
        y: { value: 100 },
        fill: { field: "status" },
      },
    }),
    legendColor({
      anchor: "right",
      edit: edit.legend.category(),
    }),
  ],
});
mount(chart.dom());
```

## Targeting selected rows

With several rows, a picker needs a row to write. The picker’s `row` target **defaults to the selection**: click a mark, then a swatch, and the picker writes the swatch’s category to the clicked mark’s row.

With `edit.select({ multi: true })`, one swatch click writes every selected row.

### Example: Bars that take a group from the legend once selected

edit.select({ multi: true }) on the bars selects one bar on a click and adds a bar on Shift+click. A click on a swatch sets group on every selected bar.

Try: **Click** a bar, **Shift+click** another bar, then **click** a legend swatch.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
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
    name: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    group: {
      type: "categorical",
      domain: ["North", "South", "East", "West"],
    },
    value: {
      type: "quantitative",
      domain: [0, 16],
    },
  },
  marks: [
    barY({
      channels: {
        x: { field: "name" },
        y: { field: "value" },
        fill: { field: "group" },
      },
      edits: [edit.select({ multi: true })],
    }),
    legendColor({
      anchor: "right",
      edit: edit.legend.category(),
    }),
  ],
});
mount(chart.dom());
```

## Continuous ramp sliders

For a continuous field, `edit: edit.legend.value()` adds a draggable handle to the colour ramp. Dragging the handle writes the ramp’s value at the handle’s position to the target row.

### Example: A colour ramp with a handle that sets temperature

The data holds one row, so the ramp's handle sets temp on that row, and the point's colour follows temp.

Try: **Drag** the handle up and down the colour ramp. The point’s colour changes with temp.

```javascript
const chart = Elicit({
  width: 320,
  height: 210,
  margins: {
    top: 20,
    right: 16,
    bottom: 20,
    left: 20,
  },
  data: [{ temp: 18 }],
  schema: {
    temp: {
      type: "quantitative",
      domain: [0, 30],
    },
  },
  axes: false,
  marks: [
    point({
      size: 35,
      channels: {
        x: { value: 80 },
        y: { value: 95 },
        fill: { field: "temp" },
      },
    }),
    legendColor({
      anchor: "right",
      edit: edit.legend.value(),
    }),
  ],
});
mount(chart.dom());
```

## Authoring categories on the scale

A swatch picker writes to a row. `edit.scale.categories()` writes to the **scale’s domain** instead.

`edit.scale.categories()` adds three controls to the legend. **Double-click a swatch** to rename the swatch’s category, **click the ×** to delete a category, and **double-click the ＋** to add a category. A rename changes the rows that hold the old name, and a delete removes the rows that hold the deleted category.

### Example: A legend that adds, renames and removes categories

edit.scale.categories() on the legend edits the domain of cat. Double-click ＋ to add a category, double-click a swatch to rename the swatch's category, or click × to remove a category and its bar.

Try: **Double-click** the ＋ to add a category, or **double-click** a swatch to rename the swatch’s category. You type the new name over the label.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
  margins: {
    top: 20,
    right: 16,
    bottom: 28,
    left: 40,
  },
  data: [
    { cat: "Alpha", val: 30 },
    { cat: "Beta", val: 55 },
    { cat: "Gamma", val: 40 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["Alpha", "Beta", "Gamma"],
    },
    val: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  marks: [
    barY({
      channels: {
        x: { field: "cat" },
        y: { field: "val" },
        fill: { field: "cat" },
      },
    }),
    legendColor({
      anchor: "right",
      edit: edit.scale.categories(),
    }),
  ],
});
mount(chart.dom());
```
