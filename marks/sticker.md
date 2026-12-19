# Sticker

> Source: https://elicitjs.github.io/marks/sticker/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`sticker()` draws a rounded box with text inside and sizes the box to the text. A long note wraps at `maxWidth` and grows taller. Add `editText({ multiline: true })` to `edits`, and a double-click opens the note for typing. `sticker()` returns a `composite` of a `rect` and a `text`, so channels, scales, edits and constraints apply to a sticker as to any other mark.

## API reference

### `sticker(options)`

Draws a rounded box with text inside and sizes the box to the text. Import `plot` from `elicitjs`. `sticker()` returns a `composite` of an ordinary `rect` and `text`.

JSON keyword: `plot.sticker`

```ts
sticker({ channels, padding, cornerRadius, maxWidth, minWidth, minHeight, lineHeight, fontFamily, format, table, edits, id }) → Mark[]
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | `x`, `y` and `angle` go to both parts, so the label stays centred on the box and turns with the box. `text` sets the string that the note shows. The label channels (`text`, `fontSize`, `fontWeight`, `fontStyle`, `fontFamily`, `textAnchor`, `lineAnchor`, `dx`, `dy`) go to the label. Every other channel, such as `fill`, `stroke` or `opacity`, goes to the box. `width` and `height` pin a dimension and turn auto-sizing off on that axis. A pinned `width` also sets the wrap width, so a note resized narrower re-wraps and grows taller. A pinned `height` sets the box’s minimum height, so the text fits. With `editText({ overflow: "scroll" })`, the box keeps the pinned height and clips the text. |
| `padding` | `number` | `10` | Space between the text and the box’s edge, in px. |
| `cornerRadius` | `number` | `6` | Corner radius in px. Set `0` for square corners. |
| `maxWidth` | `number` | `160` | The widest the box grows, in px, and the width at which the text wraps, so a long note grows taller in place of wider. A `width` channel replaces `maxWidth` for both. |
| `minWidth` | `number` | `60` | The narrowest the box gets, in px, so an empty or one-word note keeps a usable width. |
| `minHeight` | `number` | `0` | A floor for the box’s height, in px. |
| `lineHeight` | `number` | `1.35 × fontSize` | Baseline step between wrapped lines, in px. |
| `fontSize` | `number` | `13` | Elicit.js draws the label and measures the box at this size, so the box matches the painted text. A `fontSize` channel with a `field` still sizes each label, but Elicit.js measures every box at `13`. |
| `fontFamily` | `string` | `the theme’s font` | Elicit.js draws the label and measures the box in this font. Set `fontFamily` when your page font differs from the theme’s font. |
| `format` | `string \| fn` | `String` | Formats the `text` channel’s value for display: a d3-format string, or `(v) => string`. Elicit.js measures the box from the formatted string. The column keeps the raw value, so `editText` still writes the real value. |

Returns / emits: An array of two marks: the box, a `rect`, then the label, a `text`. A sticker carries no edits until you add them. Put `move({ channels: ["x", "y"], mode: "relative" })` on `x` and `editText({ multiline: true })` in `edits`. Both edits go on the box, so a drag or a double-click anywhere on the note reaches the edits. Prefer `mode: "relative"`: an absolute move puts the box’s centre at the pointer, so a note grabbed by its corner jumps.

### `editText(options)`

Writes a typed string into the field of the `text` channel. A double-click opens an editor over the mark. Enter or a click away commits, and Escape cancels. The chart ignores the click that commits.

JSON keyword: `edit.editText`

```ts
editText({ multiline, overflow, channels, when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `multiline` | `boolean` | `false` | With `multiline: true`, Enter inserts a newline and Cmd/Ctrl+Enter commits. Without `multiline`, Enter commits. Text in a box wraps in both cases. |
| `overflow` | `"grow" \| "scroll"` | `"grow"` | What typing does when the text outgrows its box. `"grow"` makes the box taller, and a pinned `height` sets the minimum height. `"scroll"` keeps the box’s size: the text scrolls while you type, and at rest the box clips the text and ends the last line with an ellipsis. |
| `channels` | `string[]` | `["text"]` | The channel whose field receives the typed string. |

## Sizing

Elicit.js measures the box from the `text` channel's string, at the `fontSize` and `fontFamily` that the label draws in, and adds `padding` on every side.

`maxWidth` sets both the widest the box grows and the width at which the text wraps. A longer note breaks onto more lines, and the box grows taller. `minWidth` sets the narrowest box, so a one-word note keeps a usable width.

Set a `width` or `height` channel to pin that dimension:

```js
sticker({
  channels: {
    width: { value: 120 },
    text: { field: "note" },
  },
});
```

A pinned dimension turns off auto-sizing on that axis only, so with a pinned width, the height still follows the wrapped text. To size each box from its row, use `{ fn }`, or read a column of pixel widths with `{ field: "w", scale: null }`.

A pinned `width` also sets the wrap width, in place of `maxWidth`. When a note narrows, the text re-wraps, and an auto-sized height grows to fit the extra lines.

## Resizing

To resize a note by dragging, give `width` a field and an edit. The text wraps at the field's raw value in pixels, so give the scale a `range` equal to the field's domain. The column then holds the box's width in pixels:

```js
width: {
  field: "w",
  scale: { range: [70, 260] },
  edit: slide({
    axis: "x",
    increase: "right",
    extent: 95,
    when: when.shift,
  }),
},
```

`slide` changes the value by the distance you drag, so the box keeps its size when you press it. `extent` sets the drag distance, in pixels, that sweeps the whole domain. The box grows about its centre, so an `extent` of half the domain's span (`95` for a domain 190 wide) keeps the dragged edge under the pointer.

To put grips on the note's sides, attach [`ui.handles()`](https://elicitjs.github.io/ui.md#handles) to the chart. A grip writes the note's `width`, and writes the note's `x` too, so the grip's own side moves and the opposite side stays still. The `width` channel then needs no edit.

A `move` on `x` and a `slide` on `width` both read horizontal drags. Gate the two edits with `when.noShift` and `when.shift`, so a plain drag moves the note and a Shift-drag resizes the note.

Pin `height` the same way for a card of fixed size. Without a `height` channel, the height follows the text.

### Example: Notes resized with a Shift-drag

width encodes w and carries a slide() gated by when.shift. The text re-wraps at the new width.

Try: **Shift-drag** a note sideways to resize the note. The text re-wraps, and the box grows taller as the note narrows. **Drag** without Shift to move the note, and **double-click** to retype the text.

```javascript
const chart = Elicit({
  width: 460,
  height: 300,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  schema: {
    note: {
      type: "categorical",
      open: true,
    },
    w: {
      type: "quantitative",
      domain: [70, 260],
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
  data: [
    {
      note: "Shift-drag my edge sideways. The text re-wraps to whatever width I end up.",
      w: 170,
      x: 32,
      y: 62,
    },
    {
      note: "Narrow notes get taller.",
      w: 100,
      x: 72,
      y: 28,
    },
  ],
  marks: [
    sticker({
      fill: "#EBD6AD",
      stroke: "rgba(70, 89, 107, 0.13)",
      maxWidth: 260,
      edits: [editText({ multiline: true })],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
            when: when.noShift,
          }),
        },
        y: { field: "y" },
        width: {
          field: "w",
          scale: { range: [70, 260] },
          edit: slide({
            axis: "x",
            increase: "right",
            extent: 95,
            when: when.shift,
          }),
        },
        text: { field: "note" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Typing

`editText()` writes the typed string into the field of the `text` channel. Put `editText()` in `edits`:

```js
sticker({
  edits: [editText({ multiline: true })],
  channels: {
    x: { field: "x" },
    y: { field: "y" },
    text: { field: "note" },
  },
});
```

Double-click a note to type into the note. The editor shows the text in place, in the same font, wrap and colour, and a ring outlines the box. The box takes a drag or a double-click anywhere inside, including the gaps between words.

- **Keys.** With `multiline: true`, Enter inserts a newline and Cmd/Ctrl+Enter commits. Without `multiline`, Enter commits, and the text still wraps in the box. Escape cancels the edit and restores the note's text.
- **Clicking away** commits the text. The chart ignores that click, so a click or a double-click on empty space that ends the typing adds no new note.
- **While you type**, Elicit.js draws the note as the commit will draw it. The box resizes by its sizing rule on every keystroke, and connectors docked to the box follow the box. Elicit.js writes the row only on commit.

`overflow` on `editText()` sets what happens when the text outgrows the box:

- `"grow"`, the default, makes the box taller. A pinned `height` sets the box's minimum height, so the text always fits.
- `"scroll"` keeps a pinned `height`. The text scrolls inside the box while you type. At rest, the note shows the lines that fit, and the last line ends in an ellipsis.

### Example: Cards of fixed size that scroll their text

The width and height channels pin each card at 170 by 96 px, and editText() sets overflow: "scroll".

Try: **Double-click** a card and keep typing. The card keeps its size and the text scrolls. **Click** away to commit, or press **Esc** to cancel.

```javascript
const chart = Elicit({
  width: 460,
  height: 220,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  schema: {
    note: {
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
  },
  data: [
    {
      note: "A card keeps its size. Type past the bottom and the text scrolls inside it; at rest the overflow ends in an ellipsis.",
      x: 27,
      y: 50,
    },
    {
      note: "Short notes sit in the middle.",
      x: 73,
      y: 50,
    },
  ],
  marks: [
    sticker({
      fill: "#EBD6AD",
      stroke: "rgba(70, 89, 107, 0.13)",
      edits: [
        editText({
          multiline: true,
          overflow: "scroll",
        }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        width: { value: 170 },
        height: { value: 96 },
        text: { field: "note" },
      },
    }),
  ],
});
mount(chart.dom());
```

`editText()` requires the SVG renderer. Under `CanvasRenderer`, a sticker takes drag edits only.

## Editing a board

The universal edits move, add, delete and recolour notes:

- `move({ channels: ["x", "y"], mode: "relative" })` on `x` drags a note. Use `mode: "relative"` on any mark with area: the mark moves by the distance you drag, and the grab point stays under the pointer. The default, `"absolute"`, puts the note's centre at the pointer, so a large box jumps when you press the box.
- `create()` in `edits` mints a note where you click. Give `create()` a `defaults` object, so a new note starts with a colour and a placeholder text.
- `remove({ when: when.alt })` deletes the note you Alt-click.
- `cycle()` on `fill` sets the next colour in the field's domain on each click.

### Example: Sticky notes sized by their text

Each note sizes its box to its text. The fill channel reads tone as a colour with scale: null, and cycle() steps through the domain of tone.

Try: **Drag** a note. **Double-click** a note and type: Enter starts a new line, and the box resizes as you type. Cmd/Ctrl+Enter or a click away commits. **Click** a note to recolour the note, **click** empty space to add a note, and **Alt-click** a note to delete the note.

```javascript
const chart = Elicit({
  width: 460,
  height: 300,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  schema: {
    note: {
      type: "categorical",
      open: true,
    },
    tone: {
      type: "categorical",
      domain: ["#EBD6AD", "#C2DEBA", "#EDF7F8"],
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
  data: [
    { note: "Drag me", tone: "#EBD6AD", x: 25, y: 75 },
    {
      note: "Double-click to rewrite. Long notes wrap and the box grows.",
      tone: "#C2DEBA",
      x: 70,
      y: 45,
    },
    {
      note: "Click empty space for a new one",
      tone: "#EDF7F8",
      x: 25,
      y: 22,
    },
  ],
  marks: [
    sticker({
      stroke: "rgba(70, 89, 107, 0.13)",
      maxWidth: 140,
      edits: [
        editText({ multiline: true }),
        create({
          defaults: {
            note: "New note",
            tone: "#EBD6AD",
          },
        }),
        remove({ when: when.alt }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "note" },
        fill: {
          field: "tone",
          scale: null,
          edit: cycle(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Diagram board

A diagram board draws a `network` schema: a `sticker` draws the nodes table, and a `link` draws the links table. List `link()` first, so the connectors draw behind the boxes.

With `curve: "orthogonal"`, each connector leaves a box at a right angle from one of the box's edges. The connector docks to the sticker's measured box and routes around any note in its path. See [how a link meets a node](https://elicitjs.github.io/marks/network/ports.md#routing).

Give the sticker a `ports` channel with `edit.network.connect()`. When you hover a box, a port appears on each edge. Drag from a port to another box to connect the two boxes. Drop on a port to store the port's side in the column that `targetSide` names. Drop on the box body to leave that side empty. An end with an empty side follows the link's `dock`, so an orthogonal connector meets the box on the side that faces the source box. The `link` mark's `sourceSide` and `targetSide` channels name the columns that store the sides: see [Ports](https://elicitjs.github.io/marks/network/ports.md#ports). A drag on a box's body still moves the box.

`edit.network.rewire()` on the link puts a handle on each end of a hovered connector. Drag a handle to another box to reconnect the connector, or into empty space to remove the connector. Deleting a box also deletes the box's connectors, because Elicit.js drops every link whose `source` or `target` names a node that no longer exists.

### Example: A flowchart with editable boxes and connectors

A sticker draws each step and a link draws each flow. You type into the boxes, and you drag, reverse and restyle the connectors.

Try: **Double-click** a box and type: Enter starts a new line, Cmd/Ctrl+Enter commits, and the box grows to fit. **Hover** a box and **drag** from one of the box's ports to another box to connect the two. Drop on a port to pin that end to the port, or on the box to let the end meet the side that faces the source. **Hover** a connector and drag an end to reconnect the connector, or drag the end into empty space to remove the connector. **Drag** a box past another box, and the dragged box's connectors follow. **Click** a connector to switch the connector between an elbow and a curve, and **Alt-click** a connector to reverse the connector. **Click** empty space for a new box, and **Alt-click** a box to delete the box and the box's connectors.

```javascript
const chart = Elicit({
  width: 520,
  height: 360,
  margins: {
    top: 24,
    right: 24,
    bottom: 24,
    left: 24,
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
          kind: {
            type: "categorical",
            domain: ["orthogonal", "bezier"],
          },
          // `fromSide` and `toSide` store the edge that
          // each end meets. A null side lets the end
          // slide along the box.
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
        id: "s1",
        label: "Draft the question",
        x: 22,
        y: 82,
      },
      {
        id: "s2",
        label: "Pilot it with five readers",
        x: 74,
        y: 60,
      },
      { id: "s3", label: "Ship", x: 30, y: 18 },
    ],
    flows: [
      {
        source: "s1",
        target: "s2",
        kind: "orthogonal",
      },
      {
        source: "s2",
        target: "s1",
        kind: "orthogonal",
      },
      { source: "s2", target: "s3", kind: "bezier" },
    ],
  },
  marks: [
    link({
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      channels: {
        curve: { field: "kind" },
        sourceSide: { field: "fromSide" },
        targetSide: { field: "toSide" },
      },
      edits: [
        edit.network.rewire(),
        edit.network.reverse({ when: when.alt }),
        cycle({
          channels: ["curve"],
          when: when.noAlt,
        }),
      ],
    }),
    sticker({
      fill: "#F9F4EC",
      stroke: "#C99128",
      maxWidth: 130,
      cornerRadius: 8,
      edits: [
        editText({ multiline: true }),
        create({ defaults: { label: "New step" } }),
        remove({ when: when.alt }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
        // `ports` draws a dot on each edge of a hovered
        // box. Drag from a dot to connect two boxes.
        ports: {
          value: true,
          edit: edit.network.connect({
            defaults: { kind: "orthogonal" },
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Notes placed in lanes by a band scale

A sticker draws through the chart's scales, as any mark does. Encode a categorical field on `x`, and the notes sit in columns. `move` converts the drop position back through the band scale, so dropping a note in another column writes the column's category into the row.

The lane that holds a note records the answer, and `getData()` returns the lane in the note's `lane` field. To order notes within a lane, encode a quantitative field on `y`, such as `rank` in this example.

### Example: Cards filed into lanes

x encodes lane on a band scale, so dragging a card into another lane writes that lane into the row.

Try: **Drag** a card into another lane. The card snaps to the column, and the row’s `lane` changes. **Double-click** a card to retype its text, **click** empty space to add a card, and **Alt-click** a card to delete the card.

```javascript
const chart = Elicit({
  width: 480,
  height: 320,
  margins: {
    top: 24,
    right: 16,
    bottom: 30,
    left: 16,
  },
  axes: {
    x: {},
    y: false,
  },
  schema: {
    note: {
      type: "categorical",
      open: true,
    },
    lane: {
      type: "categorical",
      domain: ["Now", "Next", "Later"],
    },
    rank: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { note: "Measure the text", lane: "Now", rank: 80 },
    { note: "Wrap long notes", lane: "Now", rank: 40 },
    {
      note: "Resize a note by its edge",
      lane: "Next",
      rank: 65,
    },
    {
      note: "Wire notes together",
      lane: "Later",
      rank: 55,
    },
  ],
  marks: [
    grid({ channel: "x" }),
    sticker({
      fill: "#ECF3F9",
      stroke: "#1D4467",
      maxWidth: 120,
      edits: [
        editText({ multiline: true }),
        create({ defaults: { note: "New card" } }),
        remove({ when: when.alt }),
      ],
      channels: {
        x: {
          field: "lane",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "rank" },
        text: { field: "note" },
      },
    }),
  ],
});
mount(chart.dom());
```
