# Editing

> Source: https://elicitjs.github.io/editing/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

An **edit** converts a gesture into a new value through the channel's scale and writes the value to the row. Each edit sets a `gesture` (`drag`, `click`, `dblclick`, `commit` or `wheel`), a `pick` such as `direct`, `nearest`, `plane`, `probe` or `sweep`, and an `apply` function that computes the new row. `when`, `constrain` and `guide` are optional. Declare an edit on a channel (`channels.y.edit`), at mark level (`edits: [...]`), or on a [legend](https://elicitjs.github.io/editing/legend.md) or [axis](https://elicitjs.github.io/editing/axis.md).

## API reference

### `The Edit descriptor`

Every edit factory (`edit.*`) returns this shape, which `authoring.makeEdit` builds. Each named factory fixes a `gesture` and an `apply`, the function that converts the gesture back into data. `apply(ctx)` reads the context without changing it, and returns a datum for a direct edit, a full array for a whole-dataset edit, or `undefined` to change nothing.

JSON keyword: `edit`

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `gesture` | `'drag'\|'click'\|'dblclick'\|'commit'\|'wheel'` | `'drag'` | The gesture that fires the edit. A `commit` gesture carries a value from an inline editor or an external control. A `wheel` gesture fires on each wheel tick over the plot. |
| `channels` | `string[] \| null` | `null` | The names of the channels that the edit writes. With `null`, the edit writes the channel that it is placed on. |
| `when` | `(ctx) => boolean` | `null` | A predicate that decides whether this edit takes the gesture, for example only while Shift is held. Elicit.js calls `when` for a drag once, at the press, and keeps the answer until the release. See `edit.when`. |
| `pick` | `'direct'\|'nearest'\|'plane'\|'probe'\|'sweep'\|'draw'\|'brush'\|'brushRect'\|'moveSeries'\|'slide'\|'pan'\|string` | `'direct'` | How the gesture finds its target. Every pick except `direct` runs through a driver. Register your own driver with `authoring.registerDriver` and give the driver’s name here. Each edit accepts the picks that fit what the edit writes. For any other pick, Elicit.js logs a warning, and the edit keeps its default pick. |
| `threshold` | `number` | `40` | The radius in pixels within which a `nearest`-style pick finds a mark. `edit.line.moveSeries` defaults to `6`, and an axis handle to `14`. |
| `scope` | `null \| 'line' \| 'stack' \| 'waffle' \| 'trend' \| 'network' \| 'geo' \| 'axis' \| 'view' \| 'legend' \| 'scale'` | `null` | The mark capability that this edit requires. When the mark lacks the capability, Elicit.js logs a warning. |
| `constrain` | `Constraint[]` | `[]` | Constraints that run only when this edit commits. Put a constraint that must hold for every edit in the spec’s `constraints`. |
| `guide` | `boolean \| object` | `null` | With `true`, the edit draws its own guide: the constraint bounds and the snap ring. With `guide` unset, a `nearest` pick draws the snap ring alone, and `false` draws nothing. An object turns each part on or off and styles the part; see [Edit guides](https://elicitjs.github.io/guides/edit.md). |
| `name` | `string` | `null` | The name that an external control passes to `chart.control(name)` to run this edit. See [External controls](https://elicitjs.github.io/editing/external-controls.md). An edit without a name runs only from the pointer and the keyboard. |
| `channel` | `string` |   | One channel name, in place of `channels`. Every factory takes either option. When both are given, `channel` wins, and `channel` also overrides a factory’s default `channels`. |
| `cursor` | `string` | `from the edit` | The CSS cursor over the edit’s marks, or over empty space for a plane edit. The default depends on the edit; see [Cursors](https://elicitjs.github.io/editing.md#cursors). Set `cursor` to choose another, as in `move({ cursor: "grab" })`. |
| `stage` | `number` | `null` | The edit fires only while the chart’s current stage equals `stage`. With `null`, the edit fires on every stage. See [Stages](https://elicitjs.github.io/editing/probe.md#basics). |
| `advance` | `boolean` | `true` | With `true`, a click that settles a `probe` edit moves the chart to the next stage. Set `false` to commit several times within one stage. |
| `table` | `string` | `the mark's table` | The table that this edit writes, by role (`nodes`, `links`, `nesting`) or by name, as in a constraint’s `table`. A name that matches no table logs a warning, and the edit writes its mark’s table. Set `table` only on a schema with several tables. |
| `target` | `'domain' \| 'selection'` |   | With `'domain'`, the edit writes the schema in place of the dataset. `edit.axis.*` and `edit.scale.*` set `target`; see [Editing the scale](https://elicitjs.github.io/editing/axis.md). With `'selection'`, the edit changes which row is selected and leaves the dataset unchanged. `edit.select` sets `'selection'`. |
| `type` | `string` |   | The edit’s kind, written as its dotted path (`move`, `line.draw`, `geo.brush`). Each factory sets `type`. |
| `apply` | `(ctx) => datum \| data[] \| undefined` |   | The function that converts the gesture into data through the channel’s scale. Return a new datum or a new array, and leave `ctx.data` unchanged. |

Returns / emits: An **Edit**. When a gesture matches the edit’s `gesture` and `pick`, Elicit.js builds an `EditContext` and calls `apply(ctx)`. Three more keys, `cardinality`, `inverts` and `inline`, declare what a new edit does to the dataset; see [Authoring](https://elicitjs.github.io/authoring.md).

### `EditContext (ctx)`

The object that Elicit.js passes to `apply(ctx)`, to `when(ctx)` and to the function given to `custom(fn)`. The context holds the gesture in plot pixels, and the mark and scale state that an edit needs to convert the gesture back into data. Elicit.js builds one context each time an edit runs. Read the context, and leave the context unchanged.

Options:

| Option | Type | Description |
| --- | --- | --- |
| `pointer` | `{ x, y }` | The pointer position in **plot pixels**, measured from the plot’s top-left corner inside the margins. Convert the position into a data value with `ctx.scales.y.invertValue(ctx.pointer.y)`. |
| `datum` | `object \| undefined` | The row that the edit writes. A `direct` or `nearest` pick sets `datum`. A `plane` edit that appends a row receives no `datum`. |
| `index` | `number \| null` | The position of `datum` in `data`. When `apply` returns a single object, Elicit.js writes the object at `index`. |
| `data` | `Datum[]` | Every row of the current dataset. Leave `data` unchanged. For a whole-dataset edit, such as `create` or `remove`, return a new array from `apply`. |
| `scales` | `ScaleMap` | The chart’s current scales, keyed by channel name (`ctx.scales.x`, `ctx.scales.y`, …). Each scale provides `invertValue(pixel)` and `encode(value)`. |
| `channels` | `ResolvedChannel[]` | The channels that this edit writes, each as `{ name, field, scale }`. The list is empty when the edit names no channel, as a bare `custom` edit usually does. |
| `markChannels` | `object` | Every channel spec of the mark, keyed by channel name. Read `markChannels` to find the field of a channel that the edit does not write. |
| `event` | `Event` | The DOM event, which carries modifier keys such as `shiftKey`. To choose between edits by modifier key, use `edit.when`. |
| `node` | `FeatureNode \| null` | The scene node that the edit acts on: the node under the pointer, or the node that a `nearest`, `sweep` or `probe` pick chose. `node` is `null` when the gesture names no row, as with a `plane` pick. |
| `value` | `any` | The value that a gesture carries in place of a pixel, such as the string that `editText` sends on `commit`. A pointer gesture leaves `value` undefined. |
| `schema, width, height` |   | `schema` holds the dataset’s schema, which an edit reads to mint a row. `width` and `height` give the plot’s inner size in pixels, which `rotate` reads to find the plot’s centre. |

Returns / emits: A line edit, or an edit that a driver serves, also reads `seriesKey`, `connect` and the driver’s own `session`. The TypeScript definitions list every field.

### `Edit catalogue`

A universal edit sits on `edit` itself, as `edit.move` does. A scoped edit sits under the subject that it edits, and the dotted path also sets the edit’s `type`: `edit.line.draw()` returns `{ type: "line.draw" }`.

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `move · moveSpan · brushSpan · brushRect` | `drag` | `gestures · handles` | `move` converts the pointer back into a value on each positional channel. `moveSpan`, `brushSpan` and `brushRect` move or resize a span between two endpoints, or a 2-D box. |
| `slide · resize · rotate` | `drag` | `gestures` | `slide` converts the pointer’s travel along an axis into a value. `resize` converts the pointer’s distance from the mark’s centre, and `rotate` converts the pointer’s angle about a pivot. |
| `cycle · toggle` | `click` | `gestures` | `cycle` advances a channel to the next value in the channel’s domain. `toggle` adds a row to an empty slot, or removes the row from an occupied slot. |
| `set` | `commit` | `gestures · external controls` | `set` writes a value into the channel’s field. `set` takes the value itself as input, so an external control can drive `set`. |
| `rank` | `drag` | `gestures` | `rank` moves a dragged row to a new place in the order. |
| `create · remove` | `click` | `existence` | `create` mints a datum at the pointer, and `remove` deletes the target row. |
| `editText` | `dblclick` | `sticker` | `editText` opens an inline editor over the mark on a double-click, and writes the typed string to the row. |
| `select` | `click` | `selection` | `select` sets which rows the chart selects. The chart keeps the selection in its own state, so `select` writes no row and adds no undo step. |
| `custom` | `drag` | `gestures` | `custom` runs your own `(ctx) => …` function on the full EditContext, for a change that no named edit makes. |
| `edit.line.*` | `line` | `sweep · existence` | `anchor`, `newSeries`, `draw`, `sweep`, `removeSeries` and `moveSeries` add, reshape, move and delete lines. Each one requires a mark that groups points into series. |
| `edit.axis.scale` | `axis` | `axis` | `edit.axis.scale` writes a positional domain in place of the dataset. Drag an end of the axis to rescale the axis. |
| `edit.view.zoom · pan` | `view` | `view` | `zoom` and `pan` change the view and leave the dataset unchanged. Zoom with the wheel, or drag the plot to pan. Declare both edits in the spec’s `view`. See [Zoom & pan](https://elicitjs.github.io/editing/axis.md#wheel). |
| `edit.scale.categories` | `scale` | `axis · legend` | `edit.scale.categories` adds, renames and removes categories on an axis or a legend. `categories()` returns three edits, so spread the result into `edits`. |
| `edit.legend.category · edit.legend.value` | `legend` | `legend` | `category` and `value` turn a legend into an input. Click a swatch to set a category, or drag the ramp handle to set a value. |
| `edit.stack.cut · edge · merge` | `stack` | `sweep · handles` | `cut` splits a segment in two, `edge` moves value across a boundary, and `merge` fuses two segments back into one. Each one keeps the stack’s total. |
| `edit.trend.*` | `trend` | `trend` | `intercept`, `slope`, `interceptSpread` and `slopeSpread` edit a parametric line through the line’s parameters. |
| `edit.waffle.fill` | `waffle` | `waffle` | `fill` fills the waffle up to the cell under the pointer. |
| `edit.network.connect · rewire · reverse` | `network` | `network` | `connect`, `rewire` and `reverse` add and change the links of a network. Add and delete nodes with `create` and `remove`. |
| `edit.hierarchy.nest` | `drag` | `hierarchy` | `nest` moves a dragged node into a container or out of one, and writes the change to the nesting table. |
| `edit.geo.*` | `geo` | `geo` | `move`, `create`, `draw`, `moveSeries`, `brush` and `createRect` act like the universal edits on a map’s `lon` and `lat` channels, and place each value through the chart’s projection. |
| `edit.when` | `predicate` | `gestures` | `edit.when` holds the predicates that an edit’s `when` option takes (`when.shift`, `when.alt`, …). A predicate picks which edit takes a gesture. |

Returns / emits: [Gestures](https://elicitjs.github.io/editing/gestures.md), [Sweep](https://elicitjs.github.io/editing/sweep.md), [Existence](https://elicitjs.github.io/editing/existence.md) and each mark’s page list a factory’s own options. A face is a composite of ordinary marks, so a face’s parameters take the universal edits, and Elicit.js has no `edit.face.*` family.

## Moving a value

At mark level, `edits: [move("y")]` moves a mark along y, and `edits: [move(["x", "y"])]` moves a mark along both axes. The strings name channels. To name the edit or set other options, pass an object: `move({ channel: "y", name: "drag" })`.

`move()` converts the pointer position back into a data value on each positional channel that the edit writes. On a bar's `y`, a drag writes a new value of the bar's `y` field.

### Example: Dragging bars to set their values

The y channel carries edit: move(). A drag converts the pointer's height back into a value of y through the linear scale that sets each bar's height.

Try: **Drag** a bar up or down. The bar's y value follows the pointer.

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
    { x: "A", y: 20 },
    { x: "B", y: 45 },
    { x: "C", y: 30 },
    { x: "D", y: 60 },
  ],
  schema: {
    x: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    bar({
      fill: "#50AEB7",
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Picking an edit's target

`pick` sets how an edit finds the mark that the edit writes. `pick: "direct"` takes the mark under the pointer. `pick: "nearest"` takes the closest mark within `threshold` pixels, so you can grab a small mark from the empty space around the mark. A `nearest` pick draws a snap ring of radius `threshold` around the pointer. `guide: true` also draws the constraint bounds, and `guide: false` hides the ring.

An edit acts on the same part of a mark under every pick. For example, `edit.stack.edge()` drags the boundary handle between two segments under both `direct` and `nearest`. The picks that an edit accepts depend on what the edit writes:

- An edit that writes an existing row (`move`, `cycle`, `remove`, `edit.stack.*` and others) takes `direct`, `nearest` or `probe`. A drag that paints values (`move`, `slide`, `resize`) also takes `sweep`.
- An edit that places a new row (`create`, `toggle`, `edit.line.anchor()`) takes `plane` or `probe`.
- An edit that one driver serves (`edit.line.draw()`, the brushes, `edit.network.connect()`, `edit.axis.*` and the legend edits) takes only that driver's pick.

For any other pick, Elicit.js logs a warning, and the edit keeps its default pick. A drag `gesture` on a click edit, such as `remove` or `cycle`, also logs a warning, and the edit keeps its default gesture.

### Example: Grabbing the nearest dot from empty space

The move edit on x and y sets pick: nearest with a threshold of 45 pixels, so a drag that starts in empty space takes the closest dot within 45 pixels. The snap ring follows the pointer with a radius of 45 pixels, and the dot nearest the pointer takes the hover style.

Try: **Drag** from empty space near a dot. The nearest dot follows the pointer.

```javascript
const chart = Elicit({
  width: 340,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 25, y: 35 },
    { x: 55, y: 68 },
    { x: 78, y: 30 },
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
      size: 10,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [
        move({
          channels: ["x", "y"],
          pick: "nearest",
          threshold: 45,
          guide: true,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Cursors

Elicit.js sets the cursor from the edits, so the cursor shows what a press does. Over a mark, the mark's edits set the cursor. Over empty space, the plane edits, such as `create`, set the cursor.

| What the press does | Cursor | | --- | --- | | Drag along x / along y | `ew-resize` / `ns-resize` | | Drag on both axes | `move` | | Click (`select`, `cycle`, `remove`) | `pointer` | | Type (`editText`) | `text` | | Add a row at a position on a continuous scale (`create`, `toggle`, `edit.line.anchor()`) | `crosshair` | | Add a row by clicking a band or point slot (a Likert option, a grid cell) | `pointer` | | Copy the mark (`duplicate`) | `copy` | | Draw a link from the mark (`edit.network.connect()`) | `alias` | | Drag on the plot to turn (`rotate` with `pick: "plane"`) or to pan (`edit.view.pan()`) | `grab` | | Press and drag a mark that shows `grab`, or pan the plot | `grabbing` |

An edit with `when` shows its cursor only while `when` returns `true`. Hold `Alt` over a mark with `move()` and `duplicate()`, and the cursor changes from `move` to `copy`. Pressing or releasing a modifier key changes the cursor without a pointer move.

Set `cursor` on an edit to choose the cursor yourself.
