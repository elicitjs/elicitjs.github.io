# Legend

> Source: https://elicitjs.github.io/marks/legend/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **legend** draws a key for one **encoding**, the pairing of a non-positional channel such as `fill`, `size` or `symbol` with a field. Declare the legend on the channel with `fill: { field, legend: true }`, or compose `legendColor()`, `legendSize()` or `legendSymbol()`. The legend reserves space on its side and shrinks the plot, so the legend never overlaps the marks. With an edit, the legend becomes a picker: click a swatch to set a category, or drag the ramp handle to set a value.

## API reference

### `ChannelSpec.legend · legendColor · legendSize · legendSymbol`

A legend draws a key for one **encoding**, the pairing of a channel with a field. Request the legend on the channel with `fill: { field, legend: true }`, for the whole chart with `legends: true`, or by composing an element. The key takes the channel’s form: swatches for a discrete scale, a colour ramp, graduated circles for `size`, a fan for `theta`, or a stack of segments for `strokeWidth`. The legend reserves space on its side and shrinks the plot, so the legend never overlaps the marks. Import `elements` from `elicitjs`.

JSON keyword: `elements.legendColor`, `elements.legendSize`, `elements.legendSymbol`, `legend`

```ts
fill: { field, legend: true | { anchor, title, edit, … } | false }
legends: true   ·   legends: { fill: { anchor: 'top' }, size: false }
legendColor({ field, anchor, … }) → ChartElement   ·   legendSize · legendSymbol
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `'fill'\|'stroke'\|'size'\|'symbol'\|'opacity'\|'theta'\|'strokeWidth'\|'strokeDash'` | `'fill'` | The channel whose scale the legend draws. legendSize sets 'size' and legendSymbol sets 'symbol'. legendColor takes 'fill' or 'stroke', and on any other channel warns and draws 'fill'. A legend declared on a channel takes that channel. A legend requested on a channel outside this list warns and draws nothing. The axis draws the key for x and y. |
| `anchor` | `'right'\|'left'\|'top'\|'bottom'` | `'right'` | The side the legend is drawn on. On the left or right, the items stack in a column. On the top or bottom, the items run in a row. |
| `orientation` | `'vertical' \| 'horizontal'` | `from anchor` | The direction of the swatches or the ramp, which defaults to vertical on the left and right and to horizontal on the top and bottom. |
| `edit / edits` | `Edit \| Edit[]` |   | The edit that makes the legend a picker. edit.legend.category() sets a category when you click a swatch. edit.legend.value() sets a value when you drag the ramp handle. |
| `field` | `string` | `the channel's field` | The field of the encoding that the legend keys. A legend declared on a channel takes the channel's field. Set field on a composed legend when the channel carries more than one encoding. When the channel carries two encodings and field is unset, the legend draws the first encoding and warns, naming both fields. |
| `table` | `string` | `the primary table` | The name of the table that holds the field, in a multi-table schema. |
| `row` | `number \| (data, { selection }) => number` | `selection ?? (single row ? 0 : none)` | The row that the picker writes. Unset, the picker writes each selected row (from edit.select or chart.select), else the only row of a one-row table. A number or an array of numbers sets fixed rows. A function returns the row from the data and the selection. |
| `title` | `string \| false` | `the encoded field's name` | The caption above the legend. title defaults to the name of the encoded field. false removes the caption. |
| `swatchSize / gap / labelWidth` | `number` | `14 / 6 / auto` | The swatch size, the gap between items and the label column's width, in px. Unset, swatchSize and gap take the theme's legend tokens. labelWidth defaults to the measured width of the longest label. |
| `rampLength / rampThickness` | `number` | `140 / 12` | The ramp's length and thickness in px. |
| `ticks` | `number \| interval` | `4` | The approximate tick count of a continuous legend. A temporal scale also takes a d3 time interval. |
| `tickValues` | `any[]` |   | The exact tick values of a continuous legend. `tickValues` overrides `ticks`. On a temporal scale, give Dates or timestamps. |
| `tickFormat` | `string \| fn` | `auto` | The format of the tick labels: a d3-format string or a function. |
| `stroke / fill / fontSize` | `string / number` | `theme` | stroke outlines the swatches, fill colours the labels and fontSize sets the label size. Each option defaults to the theme's legend token. |
| `handleColor / handleSize` | `string / number` | `theme / 5` | The colour and radius of the ramp handle that edit.legend.value() drags. The legend draws the handle only when the legend has an edit. |
| `id` | `string` |   | An identifier that stays the same across renders, as on every mark. |

### `edit.legend.category · edit.legend.value`

The legend pickers. Each picker commits through the dataset like any other edit. `edit.legend.category()` writes the category of the swatch you click. `edit.legend.value()` writes the value at the ramp handle you drag. Pass a picker to a legend’s `edit` option, and the legend supplies its own channel to the picker.

JSON keyword: `edit.legend.category`, `edit.legend.value`

```ts
edit.legend.category() → Edit   (click a swatch; writes node.category)
edit.legend.value() → Edit      (drag the handle; maps to [lo,hi])
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `—` | `EditOptions` | A legend keys one encoding, so each picker writes the field of that encoding and takes no field option. Both pickers take the edit options that every edit takes, such as name, stage, when and constrain. |

## Requesting a legend

Elicit.js builds one scale per encoding, and a legend draws the key for one scale.

Three requests make a legend, from most to least specific:

1. `legendColor({ field: "group" })` composes the legend as an element.
2. `fill: { field: "group", legend: { anchor: "bottom" } }` requests the legend on the channel.
3. `legends: true` requests a legend for every encoding on a legendable channel.

A request higher in the list overrides the requests below it. In the object form, `legends: { fill: { anchor: "top" }, size: false }`, Elicit.js draws legends only for the channels set to an object, here `fill`, and skips each channel set to `false`. `legend: false` on a channel suppresses the legend for that one encoding, also under `legends: true`.

Unlike `axes`, `legends` defaults to off, because each legend reserves layout space and shrinks the plot.

When two marks encode the same field on the same channel, the two marks share one scale and one legend. When two marks encode different fields on one channel, Elicit.js builds two scales and draws two legends. On a colour channel, the two legends take different colour families.

### Example: A legend for each encoding, requested with legends: true

legends: true requests a legend for each encoding on a legendable channel. The bars encode team on fill, so the chart draws one colour legend.

```javascript
const chart = Elicit({
  width: 420,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 34,
  },
  data: [
    { cat: "A", n: 40, team: "north" },
    { cat: "B", n: 65, team: "south" },
    { cat: "C", n: 28, team: "north" },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
    team: {
      type: "categorical",
      domain: ["north", "south"],
    },
  },
  // `legends: true` draws one legend per encoding. To
  // set options per channel, write `legends: { fill: {
  // anchor: "top" }, size: false }`.
  legends: true,
  marks: [
    bar({
      channels: {
        x: { field: "cat" },
        y: {
          field: "n",
          edit: move(),
        },
        fill: { field: "team" },
      },
    }),
  ],
});
mount(chart.dom());
```

## A discrete colour legend

On a discrete scale, `legendColor()` draws a swatch for each category. In this example the legend names no `field`, and `fill` carries one encoding, so the legend draws that encoding's scale. `anchor` sets the side the legend is drawn on. The plot shrinks to make room for the legend.

`title` defaults to the encoded field's name.

### Example: Colour swatches in a band beside the plot

fill encodes the categorical field group, so the legend draws a swatch per category. The legend reserves a band on the right, and the bars shrink to fit the narrower plot.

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
    { group: "North", value: 12 },
    { group: "South", value: 8 },
    { group: "East", value: 15 },
    { group: "West", value: 6 },
  ],
  schema: {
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
        x: { field: "group" },
        y: { field: "value" },
        fill: { field: "group" },
      },
    }),
    // The legend reserves a band on the right, and the
    // bars shrink to make room for the band.
    legendColor({ anchor: "right" }),
  ],
});
mount(chart.dom());
```

## A continuous colour ramp

A quantitative `fill` takes a `sequential` colour scale, so `legendColor()` draws a gradient ramp with ticks.

### Example: Gradient ramp

fill encodes the quantitative field temp, so the legend draws a gradient ramp.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 20,
    right: 16,
    bottom: 32,
    left: 44,
  },
  data: [
    { hour: 0, temp: 4 },
    { hour: 3, temp: 6 },
    { hour: 6, temp: 9 },
    { hour: 9, temp: 16 },
    { hour: 12, temp: 24 },
    { hour: 15, temp: 27 },
    { hour: 18, temp: 19 },
    { hour: 21, temp: 11 },
  ],
  schema: {
    hour: {
      type: "quantitative",
      domain: [0, 24],
    },
    temp: {
      type: "quantitative",
      domain: [0, 30],
    },
  },
  marks: [
    point({
      size: 8,
      channels: {
        x: { field: "hour" },
        y: { field: "temp" },
        // `temp` is quantitative, so `fill` takes a
        // sequential scale and the legend draws a
        // gradient ramp with ticks.
        fill: { field: "temp" },
      },
    }),
    legendColor({ anchor: "right" }),
  ],
});
mount(chart.dom());
```

## A size legend

On a quantitative `size` field, `legendSize()` draws a circle at each tick value, from smallest to largest.

The legend takes each radius from the channel's scale. `size` defaults to a linear scale on the **radius**, so a drag of one length changes the value by the same amount anywhere on the scale. Set `scale: "sqrt"` on the channel to make a circle's area grow linearly with the value, the convention for a chart that people only read. The legend draws through whichever scale the channel takes.

```js
size: {
  field: "people",
  scale: "sqrt",
},
```

### Example: Graduated circles

The legend draws a circle at each tick value of people, sized by the scale that sizes the dots.

```javascript
const rows = [
  { city: "A", x: 20, y: 70, people: 120 },
  { city: "B", x: 55, y: 40, people: 640 },
  { city: "C", x: 85, y: 76, people: 980 },
  { city: "D", x: 38, y: 22, people: 320 },
];
const chart = Elicit({
  width: 400,
  height: 230,
  margins: {
    top: 20,
    right: 20,
    bottom: 24,
    left: 24,
  },
  axes: false,
  data: rows,
  schema: {
    city: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
    people: {
      type: "quantitative",
      domain: [0, 1000],
    },
  },
  marks: [
    point({
      fill: "#50AEB7",
      fillOpacity: 0.5,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        size: { field: "people" },
      },
    }),
    legendSize({ anchor: "right" }),
  ],
});
mount(chart.dom());
```

On a categorical `size` field, the legend draws one dot per category, at the category's radius.

## Theta and stroke width

Each legendable channel draws a key in the channel's own form. A `theta` legend draws a fan of spokes, one at the bearing of each tick value. A `strokeWidth` legend draws a stack of segments, one at the thickness of each tick value. Both legends convert the tick values through the channel's scale, so the key matches the marks.

### Example: A fan of bearings and a stack of widths for one needle mark

The needle encodes bearing on theta and flow on strokeWidth. Each channel declares its own legend.

```javascript
const rows = [
  { site: "A", x: 60, bearing: 20, flow: 2 },
  { site: "B", x: 140, bearing: 75, flow: 6 },
  { site: "C", x: 220, bearing: 130, flow: 9 },
];
const chart = Elicit({
  width: 460,
  height: 210,
  margins: {
    top: 18,
    right: 18,
    bottom: 22,
    left: 22,
  },
  axes: false,
  data: rows,
  schema: {
    site: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    x: {
      type: "quantitative",
      domain: [0, 280],
    },
    bearing: {
      type: "quantitative",
      domain: [0, 180],
    },
    flow: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  marks: [
    // Each site's needle points at its bearing, and the
    // needle's stroke width encodes flow.
    needle({
      channels: {
        x: { field: "x" },
        y: { value: 90 },
        theta: {
          field: "bearing",
          legend: { anchor: "right" },
        },
        strokeWidth: {
          field: "flow",
          legend: { anchor: "right" },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

The legendable channels are `fill`, `stroke`, `size`, `symbol`, `opacity`, `theta`, `strokeWidth` and `strokeDash`. When a channel's `legend` requests a legend on any other channel, Elicit.js draws no legend and warns. `legends: true` skips those channels without a warning. The axis draws the key for `x` and `y`. `angle` rotates a mark in place and takes no legend.

## Placing the legend on any side

With `anchor: 'bottom'` or `anchor: 'top'`, the legend lays the swatches out in a row and reserves space on that side. The legend starts past the chart's margin on that side, so the row clears the x-axis labels. A row wider than the plot wraps onto the next line.

### Example: Legend on the bottom

anchor: 'bottom' lays the swatches out in a row below the x axis, and the plot's height shrinks to make room.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 20,
    right: 20,
    bottom: 30,
    left: 40,
  },
  data: [
    { x: 1, y: 3, group: "A" },
    { x: 2, y: 5, group: "B" },
    { x: 3, y: 2, group: "C" },
    { x: 4, y: 6, group: "A" },
    { x: 5, y: 4, group: "B" },
    { x: 6, y: 7, group: "C" },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 7],
    },
    y: {
      type: "quantitative",
      domain: [0, 8],
    },
    group: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
  },
  marks: [
    point({
      size: 7,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        fill: { field: "group" },
      },
    }),
    // `anchor: "bottom"` lays the swatches out in a
    // row. The legend starts past the bottom margin, so
    // the row clears the x axis.
    legendColor({ anchor: "bottom" }),
  ],
});
mount(chart.dom());
```

## A category picker

With `edit: edit.legend.category()`, a click on a swatch writes the swatch's category to the channel's field in the target row. The target row is the legend's `row` when set, else each selected row, else the only row of a one-row table.

### Example: A legend that sets the category of a one-row dataset

The dataset holds one row, so a click on a swatch writes group in that row.

Try: **Click** a swatch. The legend writes the swatch's category to group, and the dot takes the swatch's colour.

```javascript
const chart = Elicit({
  width: 320,
  height: 170,
  margins: {
    top: 20,
    right: 16,
    bottom: 20,
    left: 20,
  },
  data: [{ group: "A" }],
  schema: {
    group: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
  },
  axes: false,
  marks: [
    // The dataset holds one row, and the dot's fill
    // shows the row's current group.
    point({
      size: 26,
      channels: {
        x: { value: 90 },
        y: { value: 65 },
        fill: { field: "group" },
      },
    }),
    // `edit.legend.category()` makes each swatch set
    // `group` when you click the swatch.
    legendColor({
      anchor: "right",
      edit: edit.legend.category(),
    }),
  ],
});
mount(chart.dom());
```

## Two encodings on one channel

Elicit.js builds one scale per encoding, so two marks that colour by different fields get two scales. Each scale has its own domain, colour family and legend. Each legend's picker writes the field of the legend's own encoding.

### Example: Pickers for two fields encoded on fill

now and goal both encode fill, so the chart builds two scales in two colour families and draws two legends. Each legend's picker writes its own field.

Try: **Click** a swatch in either legend. The now legend writes only now, and the goal legend writes only goal.

```javascript
const chart = Elicit({
  width: 340,
  height: 190,
  margins: {
    top: 20,
    right: 16,
    bottom: 20,
    left: 20,
  },
  data: [{ now: "low", goal: "mid" }],
  schema: {
    now: {
      type: "categorical",
      domain: ["low", "mid", "high"],
    },
    goal: {
      type: "categorical",
      domain: ["low", "mid", "high"],
    },
  },
  axes: false,
  marks: [
    // The two marks encode different fields on `fill`,
    // so Elicit.js builds two scales in two colour
    // families.
    point({
      size: 22,
      channels: {
        x: { value: 60 },
        y: { value: 70 },
        fill: { field: "now" },
      },
    }),
    point({
      size: 22,
      channels: {
        x: { value: 60 },
        y: { value: 115 },
        fill: { field: "goal" },
      },
    }),
    text({
      text: "now",
      channels: {
        x: { value: 95 },
        y: { value: 74 },
      },
      textAnchor: "start",
      fontSize: 12,
    }),
    text({
      text: "goal",
      channels: {
        x: { value: 95 },
        y: { value: 119 },
      },
      textAnchor: "start",
      fontSize: 12,
    }),
    // `fill` carries two encodings, so each legend
    // names its encoding with `field`. The title
    // defaults to the field's name.
    legendColor({
      anchor: "right",
      field: "now",
      edit: edit.legend.category(),
    }),
    legendColor({
      anchor: "right",
      field: "goal",
      edit: edit.legend.category(),
    }),
  ],
});
mount(chart.dom());
```

When you compose a legend for a channel that carries two encodings, name the encoding's field with `field`:

```js
legendColor({ field: "goal" });
```

With one encoding on the channel, leave `field` out. When the channel carries two encodings and the legend sets no `field`, the legend draws the first encoding and warns, naming both fields.

In a multi-table schema, `table` names the table that holds the field. A composed legend without `field` takes the field and the table from the channel's encoding. A composed legend with `field` reads the primary table, so set `table` when the field lives in another table.

## Declaring the legend on the channel

`legend` on a channel requests a legend with the least code. The channel names the field and the mark names the table, so the legend repeats neither.

```js
fill: { field: "group", legend: true }
fill: { field: "group", legend: { anchor: "bottom", title: "region" } }
fill: { field: "group", legend: false }   // no legend, even under legends: true
```

Put a picker on the channel too, as `legend: { edit }` or as the channel's own `edit`. Elicit.js moves a legend edit from the channel onto the legend, so only a click on a swatch fires the picker.

```js
fill: {
  field: "group",
  legend: { edit: edit.legend.category() },
},
```

### Example: A picker declared on the fill channel

The spec composes no legendColor(). Elicit.js builds the legend from the fill encoding, and edit.legend.category() on the channel makes the legend a picker.

Try: **Click** a bar to select it, then **click** a swatch to change the bar's group.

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
        // The legend edit goes on the channel whose
        // field the edit writes. Elicit.js builds the
        // `fill` legend from this channel, so the spec
        // composes no `legendColor()`.
        fill: {
          field: "group",
          edit: edit.legend.category(),
        },
      },
      edits: [edit.select()],
    }),
  ],
});
mount(chart.dom());
```

When you also compose a `legendColor()` for the same encoding, the composed element draws that legend and takes the channel's edit. The channel sets the field that the edit writes, and the element sets how the legend looks:

```js
barY({ channels: { fill: { field: "group", legend: { edit: edit.legend.category() } } } }),
legendColor({ anchor: "bottom" }),
```

## Editing a selected item

Elicit.js keeps the selection outside the data, so selecting a row writes no field. With `edit.select()` on the bars, a click selects a bar and draws a highlight outline around the bar. The legend's `row` defaults to the selection, so a swatch click edits the selected bar. See [Selection](https://elicitjs.github.io/editing/selection.md).

The legend draws a ring around the swatch of the target row's current value, the value that a click would replace. With no row selected, the picker has no target row, so the swatches take no click and the legend draws no ring. In a one-row table, the one row is the target when nothing is selected.

To choose the target row yourself, set `row` to a row index, an array of indices, or a function `(data, { selection }) => index`.

### Example: A legend that edits the selected bar

edit.select() on the bars selects a bar on a click, and the legend's picker writes group in the selected bar. Selecting a bar changes no field in the data.

Try: **Click** a bar to select it, then **click** a legend swatch to change the bar's group.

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
    // `edit.select()` selects a bar on a click and
    // outlines the selected bar. The selection is kept
    // outside the data, so no field records it.
    barY({
      channels: {
        x: { field: "name" },
        y: { field: "value" },
        fill: { field: "group" },
      },
      edits: [edit.select()],
    }),

    // The legend's `row` defaults to the chart's
    // selection, so the picker writes the selected bar.
    legendColor({
      anchor: "right",
      edit: edit.legend.category(),
    }),
  ],
});
mount(chart.dom());
```

## Editing several rows at once

With `edit.select({ multi: true })`, a shift-click or a meta-click adds a row to the selection. A shift-click on a selected row removes the row from the selection. A plain click replaces the selection.

A picker writes every selected row, so one swatch click sets the category of every selected row. When the selected rows hold different values, the legend rings the swatch of each of those values.

### Example: A picker that writes several selected bars

edit.select({ multi: true }) lets a shift-click add a bar to the selection. One swatch click then sets group on every selected bar.

Try: **Click** a bar, **shift-click** another, then **click** a swatch.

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
        // With `multi: true`, a shift-click adds a bar
        // to the selection and a plain click replaces
        // the selection.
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
```

From your page code, `chart.select([0, 2])` replaces the selection with those rows, `chart.toggleSelection(i)` adds or removes one row, `chart.selectAll()` selects every row, and `chart.selectWhere('group', 'North', { all: true })` selects every row of a category. `chart.getSelectionAll()` returns the selected rows.

## Editing the category list

`edit.legend.category()` and `edit.legend.value()` write a row. `edit.scale.categories()` writes the **domain**, the list of categories on the scale that the legend draws, so the edit needs no target row.

Double-click a swatch to rename the swatch's category. Click a × to remove a category, and double-click the + to add a category. A rename relabels every row that holds the old category. A removal deletes every row that holds the category, so the schema's domain and the rows always agree.

### Example: Renaming, removing and adding categories in the legend

edit.scale.categories() on the legend writes the group domain. A rename relabels the bars of the category, and a removal deletes the bars of the category.

Try: **Double-click** a swatch to rename the category, **click** a × to remove the category, or **double-click** the ＋ to add a category.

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
    { name: "C", value: 15, group: "North" },
    { name: "D", value: 6, group: "South" },
  ],
  schema: {
    name: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    group: {
      type: "categorical",
      domain: ["North", "South"],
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
    }),
    // `edit.scale.categories()` writes the scale's
    // domain, so the edit goes on the legend that draws
    // the scale.
    legendColor({
      anchor: "right",
      edit: edit.scale.categories(),
    }),
  ],
});
mount(chart.dom());
```

An axis takes the same edit, `axisX({ edit: edit.scale.categories() })`, because an axis also draws a scale.

When one scale spans several fields, the edit writes every one of those fields, in every table. A rename relabels the category in each of the fields.

### Example: A category list shared by two tables

The schema declares team on both the people table and the ties table, and one stroke scale spans both fields. A rename writes both domains and the rows of both tables.

Try: **Double-click** a swatch and type a new name. The nodes and the links both take the new category.

```javascript
const chart = Elicit({
  width: 420,
  height: 260,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      people: {
        role: "nodes",
        fields: {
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
          // Both tables declare `team` with the same
          // domain.
          team: {
            type: "categorical",
            domain: ["#EE7B5E", "#50AEB7"],
          },
        },
      },
      ties: {
        role: "links",
        fields: {
          source: { type: "source" },
          target: { type: "target" },
          team: {
            type: "categorical",
            domain: ["#EE7B5E", "#50AEB7"],
          },
        },
      },
    },
  },
  data: {
    people: [
      { id: "a", x: 20, y: 75, team: "#EE7B5E" },
      { id: "b", x: 75, y: 78, team: "#50AEB7" },
      { id: "c", x: 48, y: 22, team: "#EE7B5E" },
    ],
    ties: [
      { source: "a", target: "c", team: "#EE7B5E" },
      { source: "b", target: "c", team: "#50AEB7" },
    ],
  },
  marks: [
    // One `stroke` scale spans the `team` field of both
    // tables.
    link({
      strokeWidth: 3,
      channels: { stroke: { field: "team" } },
    }),
    point({
      size: 12,
      fill: "#fff",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        stroke: { field: "team" },
      },
    }),
    legendColor({
      channel: "stroke",
      anchor: "right",
      edit: edit.scale.categories(),
    }),
  ],
});
mount(chart.dom());
```

## A continuous value picker

With `edit: edit.legend.value()`, the ramp draws a handle at the target row's value. Dragging the handle converts the handle's position along the ramp into a value in the field's domain, and the edit writes that value to the target row.

### Example: A colour ramp with a handle that sets temp

Dragging the handle sets temp in the one row, and the dot's fill follows the new value.

Try: **Drag** the handle up and down the ramp to set the value.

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
  data: [{ temp: 15 }],
  schema: {
    temp: {
      type: "quantitative",
      domain: [0, 30],
    },
  },
  axes: false,
  marks: [
    // The dot's fill shows `temp`, so the colour
    // changes as you drag the ramp handle.
    point({
      size: 30,
      channels: {
        x: { value: 80 },
        y: { value: 95 },
        fill: { field: "temp" },
      },
    }),
    // `edit.legend.value()` adds a handle to the ramp.
    // The edit converts the handle's position along the
    // ramp into a value of `temp` from 0 to 30.
    legendColor({
      anchor: "right",
      edit: edit.legend.value(),
    }),
  ],
});
mount(chart.dom());
```
