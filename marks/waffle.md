# Waffle

> Source: https://elicitjs.github.io/marks/waffle/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`waffle` draws a quantity per category as a block of countable **cells**. One cell stands for `unit` of the field, so a value fills `value / unit` cells, laid out `multiple` cells across the band. The `count` channel encodes the value. Edit the value with `edit.waffle.fill()`, which fills the block up to the cell under the pointer, so the value is always a whole number of cells.

## API reference

### `waffle(options) · waffleY(options) · waffleX(options)`

Import `plot` from `elicitjs`. `waffleY` grows the blocks upward, with the category on x. `waffleX` grows the blocks rightward, with the category on y. A bare `waffle` reads the direction from its channels: the bound category channel sets the band axis, and `count` runs along the other axis.

JSON keyword: `plot.waffle`, `plot.waffleY`, `plot.waffleX`

```ts
waffleY({ channels, orientation, unit, multiple, shape, showEmpty, emptyFill, gap, edits, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | One category channel, `x` or `y`, on a band axis, and `count`, which encodes the magnitude. Put `edit: edit.waffle.fill()` on `count`. The edit fills the block up to the cell under the pointer, on a drag by default or on a click with `gesture: "click"`. |
| `image` | `string \| (d) => string \| ChannelSpec` |   | The shape's background image: a URL painted inside each shape in place of the fill. Takes `fit`, `position` and `repeat` as channel params, as in CSS. See [Image](https://elicitjs.github.io/marks/image.md#settings). |
| `orientation` | `'vertical' \| 'horizontal'` | `from the channel map` | Sets the direction the blocks grow. `waffleY` and `waffleX` fix the direction. Otherwise the direction follows the category channel you bind, as on `bar`. |
| `unit` | `number` | `1` | Sets the quantity that **one cell** stands for. A value fills `value / unit` cells. Raise `unit` for large counts, and lower `unit`, above 0, for fine fractions. |
| `multiple` | `number` | `auto` | Sets the number of cells across the band. When `multiple` is unset, Elicit.js picks the largest number of columns whose square cells still fill the block, from the band’s width and the count axis’s length. Each row of cells then spans `multiple · unit`. |
| `shape` | `'square' \| 'circle'` | `'square'` | Sets the cell shape: `'square'` cells or `'circle'` dots, as on `point`. A `symbol` channel draws a glyph in each cell instead. |
| `showEmpty` | `boolean` | `true` | Draws the unfilled cells, which form the track that the fill runs along. `false` draws the unfilled cells transparent, and the pointer can still grab the unfilled cells to raise the count. |
| `emptyFill` | `string` | `theme.widget.track` | Sets the colour of the unfilled cells when `showEmpty` is `true`. Filled cells take the mark’s style options. |
| `gap` | `number` | `1` | Sets the gap between cells, in px. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x / y` | `band` | Encode the category on a band axis. Bind one of the two, and the count runs along the other axis. |
| `count` | `linear` | Encodes the magnitude, in data units, on its own count axis, separate from x and y. One cell stands for `unit` of the field. |
| `xOffset / yOffset` | `band` | Nests a second category inside each band and draws one block per value, side by side. |

Returns / emits: A **mark** that draws one node per cell, a `rect` or a `circle`. Every cell carries the row, so the whole block acts as one target for a drag or a click.

## Counting quantities

In this example, a waffle draws four categories of fruit, and each cell stands for 10 fruit. Count the cells and multiply by `unit` to read an amount.

### Example: Four fruit counts drawn as waffles

The waffle has no edit. The count domain runs from 0 to 320 and one cell stands for 10 fruit, so each block holds 32 cells. Elicit.js picks multiple.

```javascript
const cats = ["apples", "bananas", "oranges", "pears"];
const chart = Elicit({
  width: 460,
  height: 300,
  margins: {
    top: 16,
    right: 12,
    bottom: 28,
    left: 34,
  },
  data: [
    { cat: "apples", value: 210 },
    { cat: "bananas", value: 200 },
    { cat: "oranges", value: 310 },
    { cat: "pears", value: 40 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: cats,
    },
    value: {
      type: "quantitative",
      domain: [0, 320],
    },
  },
  scales: { x: { type: "band" } },
  marks: [
    waffleY({
      fill: "#50AEB7",
      channels: {
        x: { field: "cat" },
        count: { field: "value" },
      },
      unit: 10,
    }),
  ],
});
mount(chart.dom());
```

## Picking a proportion

In this example, one category takes a 0–1 domain and `unit: 1 / 50`, so 50 cells fill the block. `edit.waffle.fill()` fills the block up to the cell under the pointer on a drag. A second `edit.waffle.fill({ gesture: "click" })` does the same on a click.

### Example: A waffle of 50 cells for picking a proportion

unit = 1/50 makes 50 countable cells, and edit.waffle.fill sets the value to the cell under the pointer.

Try: **Click** a cell, or **drag** up or down. The block fills up to the cell under the pointer.

```javascript
const chart = Elicit({
  width: 220,
  height: 300,
  margins: {
    top: 16,
    right: 12,
    bottom: 24,
    left: 34,
  },
  data: [{ cat: "belief", value: 0.4 }],
  onChange: (d) =>
    console.log("proportion:", d[0].value.toFixed(2)),
  schema: {
    cat: {
      type: "categorical",
      domain: ["belief"],
    },
    value: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  scales: { x: { type: "band" } },
  marks: [
    waffleY({
      fill: "#2B5D87",
      unit: 1 / 50,
      channels: {
        x: { field: "cat" },
        count: {
          field: "value",
          edit: edit.waffle.fill(),
        },
      },
      // A click also sets the count to the clicked
      // cell.
      edits: [
        edit.waffle.fill({
          channels: ["count"],
          gesture: "click",
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Drawing cells as dots, setting the count by click, and hiding empty cells

`shape: "circle"` draws a dot in each square cell. `edit.waffle.fill({ gesture: "click" })` sets the count to the clicked cell in one click. `showEmpty: false` draws the empty cells transparent, and the pointer can still grab the empty cells.

### Example: Dot cells that set the count on a click or a drag

Each dot stands for 5, and gap: 0 packs the dots tightly. A click fills the block up to and including the clicked dot, and a drag fills up to the dot under the pointer.

Try: **Click** a dot, or **drag** up or down.

```javascript
const chart = Elicit({
  width: 240,
  height: 300,
  margins: {
    top: 16,
    right: 12,
    bottom: 24,
    left: 34,
  },
  data: [{ cat: "count", value: 45 }],
  onChange: (d) => console.log("count:", d[0].value),
  schema: {
    cat: {
      type: "categorical",
      domain: ["count"],
    },
    value: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  scales: { x: { type: "band" } },
  marks: [
    waffleY({
      fill: "#7DB86B",
      shape: "circle",
      unit: 5,
      gap: 0,
      channels: {
        x: { field: "cat" },
        // A drag fills the block up to the dot under
        // the pointer.
        count: {
          field: "value",
          edit: edit.waffle.fill(),
        },
      },
      // A click sets the count to the clicked dot.
      edits: [
        edit.waffle.fill({
          channels: ["count"],
          gesture: "click",
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Small counts (unit = 1)

With `unit: 1`, each cell stands for one item, so the reader counts small values directly. Elicit.js centres the grid in the band, so a narrow grid leaves equal space on each side.

### Example: Tallies from 1 to 6 drawn with one dot per item

Each dot stands for one item. The four categories hold 1, 3, 6 and 2 items.

```javascript
const cats = ["A", "B", "C", "D"];
const chart = Elicit({
  width: 460,
  height: 260,
  margins: {
    top: 16,
    right: 12,
    bottom: 28,
    left: 28,
  },
  data: [
    { cat: "A", value: 1 },
    { cat: "B", value: 3 },
    { cat: "C", value: 6 },
    { cat: "D", value: 2 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: cats,
    },
    value: {
      type: "quantitative",
      domain: [0, 6],
    },
  },
  scales: { x: { type: "band" } },
  marks: [
    waffleY({
      fill: "#F2B94B",
      shape: "circle",
      unit: 1,
      gap: 0,
      channels: {
        x: { field: "cat" },
        count: { field: "value" },
      },
    }),
  ],
});
mount(chart.dom());
```

## The count axis

A waffle encodes its magnitude on the `count` channel, which draws on its own **count axis**, separate from `y`. A waffle and a bar in one chart therefore keep separate domains.

Turn the axis on with `axes: { count: true }`. The count axis is off by default because the cells already make the count readable. The axis labels data units, the same units as the field that `count` encodes.

One cell stands for `unit` of the field. With the default `unit: 1`, the field's value equals the number of filled cells. The `count` field requires a declared domain, because the domain's span divided by `unit` sets the number of cells. Pick a `unit` that divides the declared domain. Otherwise Elicit.js rounds the grid to a whole number of cells, so one cell no longer stands for exactly `unit`, and logs a warning.

### Example: A waffle with its count axis turned on

axes: { count: true } draws the count axis. One cell stands for 10, so the domain of 320 spans 32 cells.

```javascript
const cats = ["apples", "bananas", "oranges", "pears"];
const chart = Elicit({
  width: 460,
  height: 300,
  margins: {
    top: 16,
    right: 12,
    bottom: 28,
    left: 44,
  },
  // The count axis is off by default because the cells
  // already make the count readable. `axes: { count:
  // true }` draws the axis and reserves space for it.
  axes: { count: true },
  data: [
    { cat: "apples", value: 210 },
    { cat: "bananas", value: 200 },
    { cat: "oranges", value: 310 },
    { cat: "pears", value: 40 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: cats,
    },
    value: {
      type: "quantitative",
      domain: [0, 320],
    },
  },
  scales: { x: { type: "band" } },
  marks: [
    waffleY({
      fill: "#50AEB7",
      channels: {
        x: { field: "cat" },
        // `count` encodes the magnitude on its own
        // count axis, separate from `y`.
        count: { field: "value" },
      },
      // One cell stands for 10, so the domain of 320
      // spans 32 cells.
      unit: 10,
    }),
  ],
});
mount(chart.dom());
```

## Grouped waffles (xOffset, yOffset)

`xOffset` splits each category into side-by-side blocks, one for each value of a second field. Each block holds its own cells, so `edit.waffle.fill()` fills the block under the pointer. `yOffset` splits the categories of a `waffleX` in the same way. The cells shrink to fit the narrower blocks.

### Example: A waffle for each sex within each sport

xOffset: { field: "sex" } splits each sport into a block for women and a block for men. One cell stands for 10 athletes.

Try: **Click** or **drag** in a block to set its count.

```javascript
const sports = ["rowing", "cycling", "judo"];
const chart = Elicit({
  width: 420,
  height: 260,
  margins: {
    top: 16,
    right: 12,
    bottom: 28,
    left: 28,
  },
  data: sports.flatMap((sport) => [
    { sport, sex: "women", athletes: 40 },
    { sport, sex: "men", athletes: 40 },
  ]),
  schema: {
    sport: {
      type: "categorical",
      domain: sports,
    },
    sex: {
      type: "categorical",
      domain: ["women", "men"],
    },
    athletes: {
      type: "quantitative",
      domain: [0, 200],
    },
  },
  marks: [
    waffleY({
      unit: 10,
      channels: {
        x: { field: "sport" },
        xOffset: {
          field: "sex",
          scale: { padding: 0.15 },
        },
        count: {
          field: "athletes",
          edit: edit.waffle.fill(),
        },
        fill: {
          field: "sex",
          legend: {
            anchor: "top",
            title: false,
          },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Orientation

Put the category on `y`, and the blocks grow rightward. `waffleY` and `waffleX` fix the direction. A bare `waffle` reads the direction from its channels: the bound category channel sets the band axis, and `count` runs along the other axis. `orientation: "horizontal" | "vertical"` sets the direction explicitly, as on `bar`.

### Example: Blocks that grow rightward

waffleX places the category on y, and the count axis draws at the bottom.

```javascript
const cats = ["apples", "bananas", "oranges", "pears"];
const chart = Elicit({
  width: 460,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 72,
  },
  axes: { count: true },
  data: [
    { cat: "apples", value: 210 },
    { cat: "bananas", value: 200 },
    { cat: "oranges", value: 310 },
    { cat: "pears", value: 40 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: cats,
    },
    value: {
      type: "quantitative",
      domain: [0, 320],
    },
  },
  scales: { y: { type: "band" } },
  marks: [
    waffleX({
      fill: "#50AEB7",
      channels: {
        // The category is on y, so the count runs along
        // x.
        y: { field: "cat" },
        count: { field: "value" },
      },
      unit: 10,
    }),
  ],
});
mount(chart.dom());
```
