# Text

> Source: https://elicitjs.github.io/marks/text/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`text` draws one **label** per row at (`x`, `y`). `format` sets how a value displays, with a d3-format string or a function, and leaves the data unchanged. A label takes the universal edits, such as `move()`, `cycle()` and `rotate()`, and `editText()` lets you retype a label.

## API reference

### `text(options) · textX(options) · textY(options)`

Import `plot` from `elicitjs`. `text` places each label by both `x` and `y`. `textX` and `textY` place each label along one axis and at the plot’s centre on the other axis.

JSON keyword: `plot.text`, `plot.textX`, `plot.textY`

```ts
text({ channels, orientation, format, wrap, lineHeight, edits, id }) → Mark
textX(options) → Mark   // value on x
textY(options) → Mark   // value on y
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | The channel map. See **Channels**. |
| `orientation` | `'vertical' \| 'horizontal'` |   | Places the label along one axis and at the plot’s centre on the other axis. `'vertical'` places the label along y. `textY` and `textX` set `orientation`. Without `orientation`, `text` places the label on each axis through that axis’s channel, and at the centre of an axis with no channel. |
| `text, fontSize, textAnchor, lineAnchor, dx, dy` | `shorthand` |   | Shorthands for constant channels, such as `text({ dy: -8, lineAnchor: "bottom" })`. |
| `format` | `string \| fn` | `String` | Formats the displayed value with a d3-format string, such as `".1f"`, or with `(v) => string`. The field keeps its raw value. The `format` export holds helpers such as `format.number` and `format.percent`. |
| `wrap` | `number \| true \| fn` |   | Wraps the label at this width, in px. `true` wraps at the plot width. A function `(d, i, data) => number` returns a width for each row, so a label can fit the box it sits in. |
| `lineHeight` | `number` | `1.35 × fontSize` | The distance between wrapped lines, in px. |
| `avoidOverlap` | `boolean \| number` | `false` | Moves colliding labels apart, so titles and annotations stay readable. `true` keeps a 4 px gap, and a number sets the gap in px. |
| `edits` | `Edit[]` |   | Edits on the whole mark. An edit on one channel goes in `channels[ch].edit`. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x / y` | `linear \| band` | The label's position. On an axis with no channel, the label sits at the centre of the plot. |
| `x1 / x2 · y1 / y2` | `linear \| band` | A span. The label sits at the span's middle. An unset end sits at the baseline, as on a rule. |
| `text` | `field \| const` | The value to draw, read without a scale and passed through `format`. |
| `fontSize` | `field \| const` | The font size in px, read without a scale. Defaults to 12. |
| `textAnchor` | `field \| const` | The horizontal anchor: `start`, `middle` or `end`. Defaults to `middle`. |
| `lineAnchor` | `field \| const` | The vertical anchor: `top`, `middle` or `bottom`. Defaults to `middle`. Elicit.js converts the anchor into the SVG `dominant-baseline`. |
| `dx / dy` | `field \| const` | Offsets in px from the encoded (x, y). The offsets move only the drawing. move() converts the pointer's position through the scale, so after a drag the row's (x, y) sits at the pointer and the label sits dx and dy away from the pointer. |
| `angle` | `field \| const` | The rotation in degrees. When the channel has a scale, the angle goes through the scale, so `rotate()` converts the pointer back into the field’s exact value. |
| `fill, opacity` | `const \| field` | The label's colour and opacity. |

Returns / emits: A **mark** that draws one `text` node per row.

## Labels from data

`x` and `y` place the label, and the `text` channel sets the string. An `x1`/`x2` or `y1`/`y2` pair places the label at the middle of the span, such as over a bar's range or between two categories. A row with a missing `x` or `y` value draws no label.

`text`, `fontSize`, `textAnchor`, `lineAnchor`, `dx` and `dy` take a field or a constant, and Elicit.js encodes their values directly, without a scale. `fontSize` defaults to 12, and `textAnchor` and `lineAnchor` default to `middle`. `angle` rotates the label, in degrees. Use `dx`, `dy` and the anchors to keep a label clear of the mark it labels.

### Example: A labelled scatter

A point mark draws the dots, and a text mark draws each name above its dot. dy: -10 and lineAnchor: "bottom" put the bottom of each label 10 px above its dot.

```javascript
const chart = Elicit({
  width: 360,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { gdp: 3, life: 6, name: "Ada" },
    { gdp: 6, life: 8, name: "Grace" },
    { gdp: 8, life: 4, name: "Alan" },
  ],
  schema: {
    gdp: {
      type: "quantitative",
      domain: [0, 10],
    },
    life: {
      type: "quantitative",
      domain: [0, 10],
    },
    name: {
      type: "categorical",
      domain: ["Ada", "Grace", "Alan"],
    },
  },
  marks: [
    point({
      fill: "#50AEB7",
      channels: {
        x: { field: "gdp" },
        y: { field: "life" },
      },
    }),
    text({
      fontSize: 12,
      dy: -10,
      lineAnchor: "bottom",
      channels: {
        x: { field: "gdp" },
        y: { field: "life" },
        text: { field: "name" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Formatted numeric labels

format: format.percent(".0%") draws each value of n as a whole percentage. format changes only the label, so n keeps its raw number in the data.

```javascript
const chart = Elicit({
  width: 360,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { cat: "A", n: 0.42 },
    { cat: "B", n: 0.75 },
    { cat: "C", n: 0.18 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    n: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    barY({
      channels: {
        x: { field: "cat" },
        y: { field: "n" },
      },
    }),
    text({
      fontSize: 12,
      dy: -6,
      lineAnchor: "bottom",
      format: format.percent(".0%"),
      channels: {
        x: { field: "cat" },
        y: { field: "n" },
        text: { field: "n" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Line chart with value labels

lineY draws the line, and a text mark on the same x and y fields draws each value. dy: -10 lifts each label above its point.

```javascript
const chart = Elicit({
  width: 400,
  height: 260,
  margins: {
    top: 20,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { t: 0, n: 40 },
    { t: 1, n: 62 },
    { t: 2, n: 48 },
    { t: 3, n: 78 },
    { t: 4, n: 60 },
    { t: 5, n: 84 },
  ],
  schema: {
    t: {
      type: "quantitative",
      domain: [0, 5],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    lineY({
      stroke: "#50AEB7",
      strokeWidth: 2.5,
      curve: "catmullRom",
      channels: {
        x: { field: "t" },
        y: { field: "n" },
      },
    }),
    text({
      fontSize: 11,
      dy: -10,
      lineAnchor: "bottom",
      format: ".0f",
      channels: {
        x: { field: "t" },
        y: { field: "n" },
        text: { field: "n" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Editing labels

A label takes any edit with a direct pick. Use `move()`, `rotate()` or `cycle()` to drag, turn or cycle a label, and `editText()` to retype the label's string.

### Example: Labels that you drag to new positions

move({ channels: ["x", "y"] }) in the mark's edits drags a label and writes both x and y through the scales. An edit goes on a channel or in the mark's edits.

Try: **Drag** a label to a new position.

```javascript
const chart = Elicit({
  width: 360,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { x: 3, y: 4, label: "drag me" },
    { x: 6, y: 7, label: "and me" },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 10],
    },
    y: {
      type: "quantitative",
      domain: [0, 10],
    },
    label: {
      type: "categorical",
      domain: ["drag me", "and me"],
    },
  },
  marks: [
    text({
      fontSize: 13,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "label" },
      },
      edits: [move({ channels: ["x", "y"] })],
    }),
  ],
});
mount(chart.dom());
```

### Example: Draggable numeric readout

The text and y channels both encode n, so move() on y changes the number as you drag. format: ".1f" draws n with one decimal.

Try: **Drag** a number up or down. The number changes as the label moves.

```javascript
const chart = Elicit({
  width: 360,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 40,
  },
  data: [
    { cat: "A", n: 40 },
    { cat: "B", n: 70 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    text({
      fontSize: 16,
      format: ".1f",
      channels: {
        x: { field: "cat" },
        y: {
          field: "n",
          edit: move(),
        },
        text: { field: "n" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Labels that you retype

editText() on the text channel opens an editor over a label on double-click. Enter or a click away commits the new string, and Escape cancels.

Try: **Double-click** a label, type, and press Enter. The label shows the new string.

```javascript
const chart = Elicit({
  width: 360,
  height: 220,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { x: 3, y: 5, label: "double-click" },
    { x: 7, y: 3, label: "me too" },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 10],
    },
    y: {
      type: "quantitative",
      domain: [0, 10],
    },
    label: { type: "categorical" },
  },
  marks: [
    text({
      fontSize: 14,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: {
          field: "label",
          edit: editText(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Labels that you drag and retype

move() in the mark's edits drags a label, and editText() on the text channel retypes the label on double-click.

Try: **Drag** a label to move it, or **double-click** a label to rename it.

```javascript
const chart = Elicit({
  width: 360,
  height: 220,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { x: 3, y: 5, label: "move me" },
    { x: 7, y: 3, label: "rename me" },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 10],
    },
    y: {
      type: "quantitative",
      domain: [0, 10],
    },
    label: { type: "categorical" },
  },
  marks: [
    text({
      fontSize: 14,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: {
          field: "label",
          edit: editText(),
        },
      },
      edits: [move({ channels: ["x", "y"] })],
    }),
  ],
});
mount(chart.dom());
```

### Typing

The editor opens over the label, in the label's font, size and colour. For a label with `wrap`, the editor wraps at the same width and grows down one line at a time. For a label without `wrap`, the editor grows along the line from the label's `textAnchor`.

Enter commits. With `editText({ multiline: true })`, Enter inserts a newline and Cmd/Ctrl+Enter commits. Escape cancels. A click away from the editor commits, and the chart ignores that click otherwise. While you type, Elicit.js draws the label as it will look after the commit, so a mark docked to the label follows. The dataset changes only on commit.
