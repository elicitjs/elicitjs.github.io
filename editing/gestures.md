# Transforms & Modalities

> Source: https://elicitjs.github.io/editing/gestures/ · Elicit.js 0.9.1-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

Each edit on this page converts a gesture into a value of one channel, through the channel's scale. `move` sets a position, `resize` and `slide` set a magnitude, `rotate` sets an angle, and `cycle` steps through categories. `toggle` adds or removes a row in a slot, `set` writes a value from an external control, `rank` reorders rows, and `custom` runs your own function. A mark that takes a drag with a `direct`, `nearest` or `sweep` pick also takes the arrow keys, through the same edit and constraints.

## API reference

### `move(options)`

Converts the pointer back into a value on each positional channel that the edit writes. On `x` and `y` together, `move` drags a mark in 2D. On `y` alone, `move` drags a bar’s value.

JSON keyword: `edit.move`

```ts
move({ channel, channels, mode, pick, threshold, when, guide, constrain }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `string` | `injected` | One channel for the edit to write. An edit placed on a channel writes that channel. |
| `channels` | `string[]` |   | Several channels that one drag moves together, such as `["x", "y"]`. |
| `mode` | `'absolute'\|'relative'` | `'absolute' ('relative' on a track's length)` | `absolute` puts the mark’s centre at the pointer. `relative` moves the mark by the drag distance, so the point you grabbed stays under the pointer. Use `relative` on a mark with area, such as a `rect` or a [sticker](https://elicitjs.github.io/marks/sticker.md), where an `absolute` move jumps the mark’s centre to the pointer at the press. A `relative` move takes only the `direct` pick. On a [track](https://elicitjs.github.io/marks/track.md)’s `length`, `relative` is the default: the point you grab moves along the route, and the end of the bar moves by the same distance. |
| `pick` | `'direct'\|'nearest'\|'sweep'\|'probe'` | `'direct'` | How the drag finds its mark. `nearest` takes the closest mark within `threshold` pixels of the press. An `absolute` move also takes `probe`. |
| `guide` | `boolean` |   | With `true`, the edit draws the constraint bounds and the snap ring during the drag. |
| `when, threshold, constrain` |   |   | The options that every edit takes; see the [Editing](https://elicitjs.github.io/editing.md) overview. |

Returns / emits: An **Edit** whose `apply` returns the datum with a new value, read from the pointer, in each field that the edit writes.

### `resize(options)`

Converts the pointer's distance from the mark's centre into a value of the channel.

JSON keyword: `edit.resize`

```ts
resize({ channel }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `string` | `injected` | The magnitude channel, usually `size`. `resize` requires a scale that converts a pixel back into a value. |

Returns / emits: An **Edit** whose `apply` returns the datum with the channel’s field set from the pointer’s distance to the mark’s centre.

### `slide(options)`

Converts the pointer’s travel along one axis into a value across the channel’s domain. `slide` reads a straight drag where `resize` reads a radius.

JSON keyword: `edit.slide`

```ts
slide({ axis, increase, extent, mode, channel }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `axis` | `'x' \| 'y'` | `'x'` | The pointer coordinate that sets the value. |
| `increase` | `'left'\|'right'\|'up'\|'down'` | `'right' / 'up'` | The direction that raises the value: `'left'` or `'right'` on axis x, `'up'` or `'down'` on axis y. |
| `extent` | `number` | `glyph radius, else 120` | The drag distance in pixels that covers the full domain. Inside a composite’s box, `extent` defaults to the glyph’s radius, so the drag distance grows with the glyph. |
| `mode` | `'absolute' \| 'relative'` | `'relative'` | `relative` changes the value by the drag distance since the press, so the value starts at the row’s current value. `absolute` keeps no state from the press and reads the value off the pointer’s position on a fixed track centred on the mark. An `absolute` slide jumps the value at the press unless the mark already sits at the value’s place on that track. A `relative` slide takes the `direct` or `slide` pick. An `absolute` slide takes `direct`, `nearest`, `sweep` or `probe`. Both modes default to `direct` and run beside the mark’s other `direct` edits. |

Returns / emits: An **Edit** whose `apply` returns the datum with the channel’s field set from the pointer’s position along the axis.

### `rotate(options)`

Converts the pointer's angle about a pivot into a value of the channel. The channel's scale range is in degrees.

JSON keyword: `edit.rotate`

```ts
rotate({ pivot, fold, pick, relativeTo, channel }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `pivot` | `'plot' \| 'mark'` | `'plot'` | The centre that the angle is measured about: `'plot'` for the plot’s centre, or `'mark'` for the centre of the mark under the pointer. |
| `fold` | `boolean` | `true` | `true` folds the angle into the range from -90° to 90°, so opposite directions give the same value. `false` reads full-circle degrees, for a gauge or a dial. |
| `pick` | `'plane'\|'direct'\|'nearest'\|'sweep'\|'probe'` | `'plane'` | How the drag finds its row. With `direct`, a drag on a row, such as a needle’s handle, turns that row alone. With `plane`, a drag that starts on no row turns every row. `rotate` also takes `nearest`, `sweep` and `probe`. |
| `relativeTo` | `string` |   | Another angular channel. With `relativeTo`, the value is the absolute angle between the pointer and the other channel’s angle, so a drag opens a cone. |

Returns / emits: An **Edit** whose `apply` sets the channel’s field from the pointer’s angle, through the channel’s scale.

### `cycle(options)`

On a click, advances the channel to the next value in the channel’s domain, and wraps from the last value to the first. `cycle` requires a list of values: a discrete scale, or a categorical or ordinal field with a declared domain. On a continuous field with no list, `cycle` logs a warning and writes nothing.

JSON keyword: `edit.cycle`

```ts
cycle({ channel }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `string` | `injected` | The channel to advance, usually `fill`. |

Returns / emits: An **Edit** with gesture `click`, whose `apply` returns the datum with the field set to the next value in the domain.

### `toggle(options)`

Combines `create` and `remove` in one click, as a checkbox does. A click on an empty slot mints a datum in the slot. A click on an occupied slot removes the slot’s row.

JSON keyword: `edit.toggle`

```ts
toggle({ channels, pick, when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `string[]` | `the mark's category channels` | The channels whose values, read from the pointer, name a slot. A `toggle` on a channel reads that channel. A `toggle` in a mark’s `edits` reads every position channel among `x`, `y`, `xOffset` and `yOffset` that the mark encodes on a band or point scale, so a click on a grouped `barY` or `barX` writes the category and the group. When the mark encodes no position channel on a band or point scale, the slot takes every position channel that the mark encodes. With one channel (`["x"]`), a click toggles an option on a scale. With two channels (`["x", "y"]`), a click toggles a cell of a grid. |
| `pick` | `'plane' \| 'probe'` | `'plane'` | `probe` previews the toggle on hover, and the click commits the toggle. |

Returns / emits: An **Edit** whose `apply` returns the full dataset. Add the `unique` constraint to allow one pick per row, and the `count` constraint to cap the number of picks.

### `set(options)`

Writes a value into the channel’s field, whatever the field’s type. `set` takes the value itself in place of a pixel, so an [external control](https://elicitjs.github.io/editing/external-controls.md) drives `set`.

JSON keyword: `edit.set`

```ts
set({ channel, channels, name, when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channel / channels` | `string / string[]` | `injected` | The channel whose field the edit writes. |
| `name` | `string` |   | The name that `chart.control(name).set(value)` uses to run the edit. `chart.control(name).accepts()` returns the values that the channel’s scale accepts. |

Returns / emits: An **Edit** with gesture `commit`, whose `apply` returns the datum with the field set to the value.

### `rank(options)`

Reorders rows by a drag along a rank axis. Elicit.js converts the pointer into a rank slot and shifts each row between the old slot and the new slot by one place, so every rank stays unique. On a mark with `motion: true`, the grabbed row follows the pointer and the other rows ease into place. See [Ranking](https://elicitjs.github.io/widgets.md#ranking).

JSON keyword: `edit.rank`

```ts
rank({ channel, channels, when, stage }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channel / channels` | `string / string[]` | `injected` | The rank axis, on a `band`, `point` or quantitative scale. Place the edit on the rank channel: `y: { field: "rank", edit: rank() }`. |

Returns / emits: An **Edit** whose `apply` returns the full dataset with the shifted rows rewritten.

### `custom(fn, options)`

Builds an edit from your own function. `fn` becomes the edit’s `apply`, and the options set the gesture that fires the edit.

JSON keyword: `edit.custom`

```ts
custom((ctx) => datum | data[] | undefined, options?) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `fn` | `(ctx) => …` |   | `fn` receives the full **EditContext** as `ctx`, with the row in `ctx.datum` and the DOM event in `ctx.event`; the Editing overview lists the other fields. Return a new datum, a full dataset, or `undefined` to change nothing. Elicit.js writes every field on the returned datum to the row. |
| `options.gesture` | `'drag'\|'click'\|…` | `'drag'` | The gesture that runs this edit. Elicit.js calls `fn` only for events of this gesture. |
| `options.pick, when, …` |   |   | Any of the options that every edit takes; see the [Editing](https://elicitjs.github.io/editing.md) overview. |

Returns / emits: An **Edit**. `gesture` defaults to `"drag"`, and `pick` defaults to `"direct"`. The [Editing](https://elicitjs.github.io/editing.md) overview lists every field of `ctx` under **EditContext**.

## Setting a position with move()

`move()` converts the pointer position back into a value on each positional channel that the edit writes. On `x` and `y` together, `move()` drags a mark in 2D. On `y` alone, `move()` drags a bar's value up or down.

`move()` places the mark's centre at the pointer by default. On a mark with area, such as a `rect` or a `sticker`, pass `mode: "relative"`: the mark moves by the drag distance and keeps the offset between the pointer and the point you grabbed. On a [track](https://elicitjs.github.io/marks/track.md)'s `length`, `mode: "relative"` is the default, and the point you grab moves along the route.

### Example: Dragging a dot on both axes

The mark-level edit move({ channels: ["x", "y"] }) converts the pointer position into new values of x and y.

Try: **Drag** a dot. The dot's x and y follow the pointer.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 20, y: 30 },
    { x: 50, y: 62 },
    { x: 78, y: 40 },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    point({
      fill: "#50AEB7",
      opacity: 0.85,
      size: 9,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      // `move()` converts the pointer back into values
      // on both positional channels, so the dot moves
      // in 2D.
      edits: [move({ channels: ["x", "y"] })],
    }),
  ],
});
mount(chart.dom());
```

## Nudging with the arrow keys

Press `Tab` to focus a mark, then press the arrow keys to nudge the mark's value. Each press moves the value by 1% of the scale's range, or to the next category on a `band` or `point` scale. `Shift`+arrow moves the value by 10% of the range.

`Enter` or `Space` on a focused mark sends a click at the mark's centre, which runs the mark's click edits, such as `select()`, `cycle()` and a click `remove()`.

A nudge runs through the same edit, clamping and constraints as a drag. The arrow keys nudge `move()`, `slide()`, `resize()` and `rotate()` with a `direct`, `nearest` or `sweep` pick, and `edit.stack.edge()` on a stack's boundaries. An edit with a `plane` or `probe` pick and the brush edits take no arrow keys. A waffle with a fill drag takes one Tab stop per count. An arrow key changes the count by one cell.

Elicit.js outlines the focused mark in the colour of the hover outline. The default theme uses a slightly darker shade of the mark's fill. The focus outline is 3 px wide and opaque, which makes the focus outline stronger than the default hover outline. When the spec sets `effects.hovered.outline`, the focus outline takes the spec's style. For a deeper shade on hover and keyboard focus, increase `effects.hovered.outline.darken` from `0.6` to `1.5`.

Focusing a dot highlights that dot alone, even when charts share a dataset. The browser draws the focus ring in forced colours or when the mark has no visible outline. Set `focusOutline: false` if you supply a focus indicator.

### Example: Moving a dot with the arrow keys

move() on x and y also answers the arrow keys. The highlight follows the focused dot. The clamp constraints keep effort and value between 0 and 100 for a drag and for a key press.

Try: **Tab** to focus a dot, then press the **arrow keys** to nudge the dot by 1% of the axis. **Shift**+arrow nudges the dot by 10%.

```javascript
const chart = Elicit({
  width: 420,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 40,
  },
  focusOutline: true,
  schema: {
    effort: {
      type: "quantitative",
      domain: [0, 100],
    },
    value: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { effort: 25, value: 70 },
    { effort: 60, value: 45 },
  ],
  constraints: [
    clamp({
      min: 0,
      max: 100,
      field: "effort",
    }),
    clamp({
      min: 0,
      max: 100,
      field: "value",
    }),
  ],
  marks: [
    point({
      size: 8,
      fill: "#50AEB7",
      channels: {
        x: {
          field: "effort",
          edit: move(),
        },
        y: {
          field: "value",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Setting a magnitude by radius with resize()

`resize()` converts the pointer's distance from the mark's centre into a value of the channel, as in `size: { edit: resize() }`. The mark's stroke width stays the same as the mark grows.

### Example: Growing a dot by dragging outward

resize() on the size channel converts the pointer's distance from a dot's centre into a value of mag. The clamp constraint keeps mag between 1 and 14.

Try: **Drag** a dot outward or inward to change its size.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 25, y: 50, mag: 3 },
    { x: 55, y: 50, mag: 7 },
    { x: 82, y: 50, mag: 11 },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
    mag: {
      type: "quantitative",
      domain: [0, 14],
    },
  },
  constraints: [
    clamp({
      field: "mag",
      min: 1,
      max: 14,
    }),
  ],
  marks: [
    point({
      fill: "#8A78C0",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        size: {
          field: "mag",
          edit: resize(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Setting a magnitude along an axis with slide()

`slide()` converts the pointer's travel along one axis into a value across the channel's domain, where `resize()` reads a radius. Set `axis` to `'x'` or `'y'`. `increase` sets the direction that raises the value: `'left'` or `'right'` on x, and `'up'` or `'down'` on y.

The default `mode: "relative"` changes the value by the distance dragged since the press. `extent` sets the drag distance that covers the full domain.

### Example: Sizing a dot by dragging along x

The size channel carries slide({ axis: "x", increase: "left" }), so a drag to the left raises mag and a drag to the right lowers mag.

Try: **Drag** the dot left to grow it, right to shrink it.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [{ x: 50, y: 50, mag: 7 }],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
    mag: {
      type: "quantitative",
      domain: [0, 14],
    },
  },
  constraints: [
    clamp({
      field: "mag",
      min: 1,
      max: 14,
    }),
  ],
  marks: [
    point({
      fill: "#50AEB7",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        size: {
          field: "mag",
          edit: slide({
            axis: "x",
            increase: "left",
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Setting an angle with rotate()

`rotate()` converts the pointer's angle about a pivot into a value of the channel, through a scale whose range is in degrees. Set `pivot: "mark"` to measure the angle about the mark's centre, or `pivot: "plot"`, the default, to measure the angle about the plot's centre. Set `fold: false` for a full 360° dial. `fold: true`, the default, folds the angle into the range from -90° to 90°, so opposite directions give the same value.

### Example: Turning a box about its centre

rotate({ pick: "direct", pivot: "mark", fold: false }) on the angle channel converts the pointer angle about the centre of the box into a value of theta.

Try: **Drag** the box to spin it around its centre.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
    theta: {
      type: "quantitative",
      domain: [0, 360],
    },
  },
  data: [{ x: 50, y: 50, theta: 20 }],
  marks: [
    rect({
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        width: { value: 110 },
        height: { value: 70 },
        fill: { value: "#50AEB7" },
        stroke: { value: "#37919B" },
        // `rotate()` converts the pointer's angle about
        // the mark's centre into a value of `theta`.
        angle: {
          field: "theta",
          scale: { range: [0, 360] },
          edit: rotate({
            pick: "direct",
            pivot: "mark",
            fold: false,
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Stepping through categories with cycle() and combining edits

On a `click`, `cycle()` steps a categorical or ordinal channel to the next value in the channel's domain. When several edits share a mark, each edit's `when` decides by modifier key which edit fires. Elicit.js picks a drag's edit at the press, so pressing or releasing `Shift` during the drag keeps the same edit.

### Example: Dots that move on a drag, resize on a Shift-drag and recolour on a click

when.noShift gives a plain drag to move(), and when.shift gives a Shift-drag to resize(). cycle() on the fill channel advances team to the next category on a click.

Try: **Drag** a dot to move it. **`Shift`+drag** a dot to resize it, and **click** a dot to change its colour.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 24, y: 70, mag: 5, team: "A" },
    { x: 55, y: 34, mag: 9, team: "B" },
    { x: 80, y: 60, mag: 12, team: "C" },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
    mag: {
      type: "quantitative",
      domain: [0, 14],
    },
    team: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
  },
  constraints: [
    clamp({
      field: "mag",
      min: 1,
      max: 14,
    }),
  ],
  marks: [
    point({
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        size: { field: "mag" },
        fill: {
          field: "team",
          edit: cycle(),
        },
      },
      edits: [
        // A drag without Shift moves the dot.
        move({
          channels: ["x", "y"],
          when: when.noShift,
        }),
        // A drag with Shift held resizes the dot.
        resize({
          channel: "size",
          when: when.shift,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Custom transforms

`custom(fn)` sets `fn` as the edit's `apply`. The edit fires on a `drag` by default; set `gesture` in the options to choose another gesture. `fn` receives an `EditContext` (`ctx.datum`, `ctx.event`, `ctx.pointer`, `ctx.scales`). Return a new datum or a new array of rows. Elicit.js writes every field that you set on the returned datum.

### Example: Converting the pointer into y in a custom edit

ctx.pointer holds the pointer position in plot pixels. ctx.scales.y.invertValue converts the pointer's y back into a data value.

Try: **Drag** a dot. The dot's y follows the pointer, and the data panel shows the new y and a touched field set to true.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 30, y: 30 },
    { x: 70, y: 70 },
  ],
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 100],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    point({
      fill: "#50AEB7",
      size: 8,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [
        // `custom` fires on a drag by default. Pass `{
        // gesture: "click" }` as the second argument to
        // fire on a click.
        custom((ctx) => ({
          ...ctx.datum,
          y: ctx.scales.y.invertValue(ctx.pointer.y),
          // Elicit.js writes `touched` to the row as a
          // new field. Leave `touched` out to write
          // only `y`.
          touched: true,
        })),
      ],
    }),
  ],
});
mount(chart.dom());
```
