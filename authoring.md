# Authoring SDK

> Source: https://elicitjs.github.io/authoring/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

The `authoring` namespace extends Elicit.js with new marks, edits and gestures. A mark resolves its channels with `authoring.encodeChannel` and `resolveStyle`. An edit is built with `authoring.makeEdit` and converts the pointer with `invertChannel`. `authoring.registerDriver` registers a lifecycle that spans several pointer events. An edit goes on a channel (`y: { field, edit: move() }`) or in a mark's `edits: [...]`. [Core concepts](https://elicitjs.github.io/concepts.md) describes the model that these functions extend, and [Editing](https://elicitjs.github.io/editing.md) lists the stock edits.

## API reference

### `Mark SDK`

The functions that every mark factory builds on. Import each function as `authoring.encodeChannel`, or by its bare name from `elicitjs/authoring`. The dataset holds the rows and the schema declares each domain, so a mark holds neither `data` nor a domain.

No JSON form: this is called in JavaScript.

```ts
authoring.normalizeMarkOptions(options, { mark, allow }?) → options
authoring.encodeChannel(scales, channels, name, datum, fallback?, index?, data?) → any
authoring.encodeAngle(scales, channels, name, datum, fallback?, index?, data?) → number
authoring.resolveStyle(scales, channels, datum, defaults?, index?, data?) → style
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `build(data, scales, width, height, ctx?)` | `required` |   | Returns `FeatureNode[]`: `circle`, `rect`, `line`, `path` and `text` nodes. Resolve every position and style through `encodeChannel` and `resolveStyle`, in place of calling `scale(d[key])` yourself. A mark that joins another table reads `tables`, `schema` and the mark’s own `table` from `ctx`. |
| `authoring.normalizeMarkOptions` | `fn` |   | Call `normalizeMarkOptions` at the top of the factory. The function rewrites top-level shorthands such as `fill` and `size` into `channels.*.value`, and warns on an unknown option. |
| `discreteScale` | `'band' \| 'point'` |   | The scale that the mark needs for a discrete field: 'band' for a mark that fills an interval, such as a bar, and 'point' for a mark at one position, such as a point or a line. Leave discreteScale unset on a mark that only draws spans, such as a rule. |
| `channels / edits / id` | `passthrough` |   | Accept these options on the factory and pass them through. A mark that drops edits takes no gestures. Constraints go on the dataset spec, and a mark given constraints warns. |
| `xKey / yKey` | `string` | `from channels` | The field names that edits and constraints read back, usually the fields of the x and y channels. |
| `pointerEvents` | `per-node` | `engine` | Leave `pointerEvents` unset on the mark’s nodes, so Elicit.js can turn pointer events off on a mark that no edit can grab. Set `pointerEvents` per node on a glyph’s decoration, such as a path drawn over the handles, so the decoration lets drags through to the handles. |

Returns / emits: A feature object that Elicit.js builds and draws. A mark in the line family also sets `seriesKey`, `order` and `supportsSeries: true`.

### `Edit SDK`

The functions that build edit descriptors, and the helpers that the stock edits use to convert the pointer and pick a target. Use the first of these that does what you need: a stock edit, then `custom`, then `makeEdit`, then `registerDriver`.

No JSON form: this is called in JavaScript.

```ts
makeEdit(spec) → Edit
custom(fn, options) → Edit
invertChannel(ch, pointer, center?) → value
recenterSpan(node, chA, chB, pointer) → { a, b }
markCenter(node) → { x, y }
schemaDefaults(schema) → Datum
nearestMark(marks, x, y, threshold) → index | null
registerDriver({ name, onEvent, sessionKeys?, options?, wants?, selects? })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `makeEdit(spec)` | `→ Edit` |   | Fills a partial spec into a full descriptor. `gesture` defaults to `"drag"`, `pick` to `"direct"`, and `channels` to `null`, which takes the channel that the edit is placed on. A key that the descriptor does not know passes through onto the edit. A custom driver reads its per-edit options from those keys, as the built-in `edgeInset` does. |
| `apply(ctx)` | `fn` |   | Reads `ctx` and returns one of three results. A **datum** replaces the row at `index`. A **full array** replaces the whole table. `undefined` changes nothing. Never mutate `ctx.data`. |
| `EditContext` | `ctx` |   | The context that `apply` receives. The context holds `data`, `datum`, `index`, `pointer`, `node`, `event`, the resolved `channels`, `markChannels`, `scales`, `schema`, `marks` and more. |
| `cardinality` | `'append' \| 'appendMany' \| 'toggle' \| 'delete'` |   | Tells constraints which row is active when the edit changes the dataset's shape, as a create or a remove does. |
| `inverts` | `boolean` | `false` | Declares that the edit converts the **pointer** back through a channel’s scale, so that the scale must convert pixels back into values. Set `inverts` on any edit that reads `ctx.pointer`. The dead-drag guard reads `inverts` in place of a list of edit types. |
| `inline` | `boolean` | `false` | Declares that the edit opens an inline text editor over the mark on a double-click. You type, then Enter or a blur commits and Escape cancels. `editText` sets `inline`. |
| `name` | `string` | `null` | The name that `chart.control(name)` calls the edit by. See [External controls](https://elicitjs.github.io/editing/external-controls.md). |
| `scope` | `'line' \| 'stack' \| 'waffle' \| 'trend' \| 'network' \| 'geo' \| 'axis' \| 'legend' \| 'scale'` | `null` | The mark family that the edit needs. Put the family in the edit’s name, as in `edit.line.*`. Elicit.js warns when the edit sits on a mark of another family. |
| `invertChannel` | `fn` |   | Converts the pointer into a data value through one resolved channel, as the stock move does. Use invertChannel in place of calling scale.invert yourself. |

Returns / emits: Descriptors that Elicit.js routes to the pointer events. Put a lifecycle that spans several events in a **driver**, in place of an `if (pick === …)` branch.

### `Drivers — authoring.registerDriver`

A driver runs a lifecycle across several pointer events, such as `hover`, `drag` and `click`. The built-in drivers include `nearest`, `sweep`, `draw`, `brush`, `probe` and `plane`. Register a new driver when the stock `pick` values leave out the lifecycle you need.

No JSON form: this is called in JavaScript.

```ts
registerDriver({ name, onEvent(ctx), sessionKeys?, options?, wants?(edit), selects? })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `wants(edit)` | `→ boolean` |   | Claims an edit by capability, such as a relative slide. An edit whose `pick` equals the driver’s `name` reaches the driver without `wants`, so `wants` never tests `pick`. |
| `onEvent(ctx)` | `→ boolean` |   | Returns `true` when the event changed something that needs a commit or a redraw. `ctx` holds `event`, `edits`, `marks`, `session`, `preview`, `runEdit` and `previewEdit`. |
| `runEdit / previewEdit` | `(edit, index) → boolean` |   | runEdit applies the edit through the constraints and commits the result as an undo step. previewEdit applies the edit the same way and parks the result as an uncommitted preview. |
| `selects` | `boolean` | `false` | Set `selects: true` when the driver writes a selection into `session`. The driver’s edits then draw a catchment ring. |

Returns / emits: `registerDriver` replaces the built-in driver of the same `name`, or adds a new `pick` value.

## A custom mark

A mark draws the rows of the chart’s dataset. The mark factory returns a feature object, and `build(data, scales, width, height, ctx?)` is the object’s only required method.

- Call `normalizeMarkOptions` first.
- Resolve every channel through `encodeChannel` and `resolveStyle`.
- Spread `authoring.markCommon(opts)` to pass `id`, `edits`, `table`, `tip`, `clip`, `motion`, `contains` and `where` through unchanged.
- Set `discreteScale` when discrete data needs a band or a point scale.
- Set `type` on the feature. Every feature carries a `type`, and the example sets `"square"`.
- Leave mark-wide `pointerEvents` unset. Elicit.js turns off pointer events on a mark that no edit can grab.

To let a datum’s [derived channels (`{ fn }`)](https://elicitjs.github.io/concepts.md#derived) see their row index and the dataset, pass the optional `index` and `data` arguments when you resolve per datum: `authoring.resolveStyle(scales, channels, d, defaults, i, data)`.

### Example: A custom square mark

square() calls authoring.normalizeMarkOptions, resolves each row through encodeChannel and resolveStyle, and returns one rect node per row. The stock move() drags the squares because each node carries data and index.

Try: **Drag** a square. move() writes x and y, as on a point.

```javascript
// A minimal mark factory. `square` follows the same
// contract as `point` and `bar`.
function square(options = {}) {
  const opts = authoring.normalizeMarkOptions(options, {
    mark: "square",
    allow: [],
  });
  const { channels = {} } = opts;
  return {
    // `markCommon` passes `id`, `edits`, `table`,
    // `tip`, `clip` and the other common options
    // through unchanged.
    ...authoring.markCommon(opts),
    type: "square",
    channels,
    discreteScale: "point",
    ...authoring.positionalKeys(channels),
    build(data, scales, width, height) {
      return data.map((d, i) => {
        const style = authoring.resolveStyle(
          scales,
          channels,
          d,
          { fill: "#50AEB7" },
          i,
          data,
        );
        const cx = authoring.encodeChannel(
          scales,
          channels,
          "x",
          d,
          width / 2,
          i,
          data,
        );
        const cy = authoring.encodeChannel(
          scales,
          channels,
          "y",
          d,
          height / 2,
          i,
          data,
        );
        const r = authoring.encodeChannel(
          scales,
          channels,
          "size",
          d,
          8,
          i,
          data,
        );
        const side = Math.max(0, r * 2);
        return {
          type: "rect",
          x: cx - side / 2,
          y: cy - side / 2,
          width: side,
          height: side,
          ...style,
          data: d,
          index: i,
        };
      });
    },
  };
}

const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 25, y: 40 },
    { x: 55, y: 70 },
    { x: 80, y: 35 },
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
    square({
      size: 9,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [move({ channels: ["x", "y"] })],
    }),
  ],
});
mount(chart.dom());
```

## Choosing how to build an edit

Use the first of these four that does what you need:

1. `move`, `resize`, `create` and the other stock edits cover the behaviours that Elicit.js already has.
2. `custom(fn)` wraps a one-off `apply`, with the default gesture and pick.
3. `makeEdit(spec)` builds the full descriptor, so you set `type`, `pick`, `cardinality`, `name` and the other keys.
4. `registerDriver` adds a lifecycle that spans several events, under a new `pick` value.

`apply` reads `ctx` and returns a result without changing `ctx`: a new datum, a new array, or `undefined`. Use `invertChannel` in place of calling `scale.invert` yourself.

### Example: A one-off apply written with custom(fn)

custom(fn) wraps fn as the edit's apply. A drag on a dot sets y from the pointer, and the stock move() on x sets x.

Try: **Drag** a dot. The custom edit sets y from the pointer, and move() on x sets x.

```javascript
// `custom(fn)` wraps a one-off `apply` and keeps the
// default gesture and pick.
const bumpY = custom((ctx) => {
  if (!ctx.datum) return undefined;
  const y = ctx.scales.y.invertValue(ctx.pointer.y);
  return {
    ...ctx.datum,
    y: Math.round(y),
  };
});

const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 30, y: 40 },
    { x: 70, y: 65 },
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
      fill: "#1B3F60",
      size: 9,
      channels: {
        x: {
          field: "x",
          edit: move(),
        },
        y: { field: "y" },
      },
      edits: [bumpY],
    }),
  ],
});
mount(chart.dom());
```

### Example: A snapping drag built with makeEdit and invertChannel

makeEdit sets the edit's type and channels list. apply converts the pointer through the y channel with invertChannel and rounds the value to the nearest 10.

Try: **Drag** the point. n takes only multiples of 10.

```javascript
const snapDrag = authoring.makeEdit({
  type: "snapDrag",
  gesture: "drag",
  channels: ["y"],
  apply: (ctx) => {
    const ch = ctx.channels[0];
    const v = authoring.invertChannel(ch, ctx.pointer);
    if (v === undefined || !ctx.datum) return undefined;
    return {
      ...ctx.datum,
      [ch.field]: Math.round(v / 10) * 10,
    };
  },
});
const chart = Elicit({
  width: 360,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [{ cat: "A", n: 40 }],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    point({
      fill: "#50AEB7",
      size: 10,
      channels: {
        x: { field: "cat" },
        y: { field: "n" },
      },
      edits: [snapDrag],
    }),
  ],
});
mount(chart.dom());
```

## When apply returns a full array

Most edits return one datum, which replaces the row at `index`. An edit that changes the whole dataset, such as a reorder, a create or a remove, returns a new array. The stock `rank()` returns an array: a drag moves the row to the rank under the pointer and shifts the rows in between by one place, so the ranks stay unique.

### Example: Reordering rows with rank(), which returns an array

rank is ordinal, so y takes a point scale with one slot per rank. A drag moves a row to another rank and shifts the rows in between. Your own makeEdit can return [...ctx.data] the same way.

Try: **Drag** a point to another rank.

```javascript
const chart = Elicit({
  width: 360,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 80,
  },
  data: [
    { item: "A", rank: 1 },
    { item: "B", rank: 2 },
    { item: "C", rank: 3 },
  ],
  schema: {
    item: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    rank: {
      type: "ordinal",
      domain: [1, 2, 3],
    },
  },
  marks: [
    point({
      fill: "#1B3F60",
      size: 9,
      channels: {
        x: { value: 40 },
        y: {
          field: "rank",
          edit: rank(),
        },
      },
    }),
    text({
      fontSize: 13,
      channels: {
        x: { value: 56 },
        y: { field: "rank" },
        text: { field: "item" },
        textAnchor: { value: "start" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Register a driver

The stock `pick` values (`direct`, `nearest`, `plane`, `probe`, `sweep`, …) cover most lifecycles. For a new lifecycle, register a driver. An edit reaches a driver by naming the driver in `pick`, as in `pick: "clickNearest"`. Each edit reaches exactly one driver: the driver whose `name` equals the edit's `pick`, else the first driver whose `wants(edit)` returns `true`. `wants` claims an edit by capability, such as a relative slide, and never tests `pick`.

`onEvent` receives hover, click and drag events. `runEdit` and `previewEdit` apply an edit through the dataset's constraints, as a stock edit does. `runEdit` commits the result as an undo step, and `previewEdit` parks the result as an uncommitted preview.

Declare `sessionKeys`. Every driver on the mark shares one per-feature session, and a driver's `session.clear()` nulls only that driver's keys. Declare `options` for each setting that the driver reads off the edit, or Elicit.js warns that the setting is an unknown option. Set `selects: true` when the driver writes a selection into the session, so the driver's edits draw a catchment ring. Set `targetsRow: true` when the driver only chooses a row, so that `chart.control(name, index)` can run the driver's edits on a named row.

### Example: A clickNearest driver that raises the nearest dot on a click

registerDriver adds the clickNearest driver, and makeEdit({ pick: "clickNearest" }) routes the bump edit to that driver. Hovering highlights the nearest dot, and a click adds 10 to the dot's y.

Try: **Hover** near a dot, then **click** to add 10 to the dot’s y.

```javascript
// The driver highlights the mark nearest the pointer on
// hover, and a click runs the edit on that mark.
authoring.registerDriver({
  name: "clickNearest",
  // The driver owns these keys in the shared
  // per-feature session, and `clear()` nulls only these
  // keys.
  sessionKeys: ["px", "py", "threshold", "hoverIndex"],
  selects: true,
  onEvent({ event, edits, marks, session, runEdit }) {
    const threshold = 48;
    if (event.type === "hover") {
      session.set({
        px: event.x,
        py: event.y,
        threshold,
        hoverIndex: authoring.nearestMark(
          marks,
          event.x,
          event.y,
          threshold,
        ),
      });
      return true;
    }
    if (event.type === "hoverout") {
      session.clear();
      return true;
    }
    if (event.type === "click") {
      const index = authoring.nearestMark(
        marks,
        event.x,
        event.y,
        threshold,
      );
      if (index == null) return false;
      let changed = false;
      for (const e of edits) {
        if (e.gesture === "click" && runEdit(e, index))
          changed = true;
      }
      return changed;
    }
    return false;
  },
});

const bump = authoring.makeEdit({
  type: "bump",
  pick: "clickNearest",
  gesture: "click",
  channels: ["y"],
  guide: true,
  apply: (ctx) => {
    if (!ctx.datum) return undefined;
    const field = ctx.channels[0].field;
    return {
      ...ctx.datum,
      [field]: Math.min(
        100,
        (ctx.datum[field] || 0) + 10,
      ),
    };
  },
});

const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: 25, y: 30 },
    { x: 55, y: 55 },
    { x: 80, y: 40 },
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
      size: 9,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      edits: [bump],
    }),
  ],
});
mount(chart.dom());
```

## Building a glyph from a group of marks

When each handle of a glyph writes its own field of a row, build the glyph as a [`composite`](https://elicitjs.github.io/marks/composite.md): ordinary marks that draw the same rows. A direct pick then sends each handle’s drag to the handle’s own field. Put several handles on one feature over one datum only when the handles’ positions are derived rather than stored as fields. In that case, tag each handle’s node with `channel` and wrap the handle’s edit in `claimEdge(edit, name)`, so the edit takes only the handle that `name` names.

Put a plane gesture that acts on the whole dataset, such as `create` or `rotate`, on exactly one mark. When two marks carry the same plane edit, the edit fires twice per click.

## Helpers to reuse

Import helpers by name from `elicitjs/authoring` or use the `authoring` namespace from `elicitjs`.

```js
import {
  categorySlot,
  positionalKeys,
} from "elicitjs/authoring";

// In build(data, scales), place a bar inside its
// category.
const { xKey } = positionalKeys(channels);
const { start, width } = categorySlot(
  scales,
  channels,
  "x",
  d,
  xKey,
  i,
  data,
);
```

### Position and scale

- Use `positionalKeys(channels)` for the mark's `xKey` and `yKey`. Read the field that groups rows into series with `seriesFieldOf(channels)`. For a directional mark, `resolveValueAxis(channels, scales, options)` returns `"x"` or `"y"`.
- Call `encodeValue(scales, channels, name, value)` to place a computed value such as a fitted mean. Use `baselineOf(scale)` for the pixel nearest zero in the scale's range.
- Check `isDiscrete(scale)` for a category scale and `isBand(scale)` for one that gives each category a width. Read a row's category with `categoryOf(channels, name, d, key, i, data)`.
- For a whole band, use `bandStartOf(scale, value)` and `bandwidthOf(scale)`. For grouped bars, `categorySlot` includes the offset within the band.
- For a radial mark, `angularBand(scale, value)` returns the category's angular interval. `arcSpine(cx, cy, radius, startDeg, endDeg)` returns the path of an arc between two angles.
- Call `projectPoint(projection, lon, lat)` for a map position. Skip the point if the result is `null`.

### Appearance and text

- Read the chart theme with `themeOf(scales)`. Use `markDefaults(scales, name, fallbacks)` for a mark's defaults and `resolveHandles(scales, options)` for the handles' size, colours, visibility and grab behaviour.
- Resolve a glyph with `resolveSymbol(scales, channels, d, i, data)`. Pass the glyph to `symbolNode(glyph, cx, cy, size)` to centre the glyph on the point.
- `resolveFormat(format)` turns a callback or a d3 format string into a formatter. Measure a label's width with `measureText(text, font)`. Use `wrapText(text, { maxWidth })` for lines or `noteBox(text, options)` for the padded dimensions of a sticker.

### Edits and picking

- Use `resolveMarkNode(ctx)` for the picked node and `markCenter(node)` for its centre. For a multi-handle mark, `claimEdge(edit, name)` restricts the edit to the matching tagged handle. `grabsNode(edit, node)` checks whether an edit acts on a node, and `nodeForRow(nodes, edit, row)` finds the row's node that the edit acts on.
- Use `pickThreshold(edit)` with `nearestMark`, `nearestSeries` or `nearestMarkOnAxis` to limit how far a pick can reach.
- Invert a pointer with `invertChannel` or move an interval with `recenterSpan`. Use `linearInvert(px, start, end, lo, hi)` for a straight track with its own pixel range. Read the choices for a cycle with `discreteDomain(channel, schema)`.
- Start a row with `schemaDefaults(schema)`. For a pointer gesture, `mintDatum(ctx)` mints a row from the schema defaults and also fills in the values that the gesture sets. Use `nextCategory(data, field, domain)` for a free category or `nextSeriesKey(data, seriesField, schema)` to start a line.
- Report an unsupported option with `warn(code, key, message, { at: option })`. Choose a [warning code](https://elicitjs.github.io/warnings.md), and reuse one key for every report of the same problem, so Elicit.js prints the warning once.

To restyle the built-in [widgets](https://elicitjs.github.io/widgets.md), register a design: [`authoring.registerDesign`](https://elicitjs.github.io/widgets.md#new-design).

For a custom edit that creates rows, set `cardinality: "append"` so a constraint can tell which row is new. For an edit that converts the pointer back through a scale, set `inverts: true` so the dead-drag guard can check that the channel's scale converts pixels back. To drive an edit from your own UI, give the edit a `name` and call [`chart.control(name)`](https://elicitjs.github.io/editing/external-controls.md).

## Custom geometry and picking

Keep the calculations that only your mark needs in the mark's `build` function. For example, sample a fitted curve in data units and place each sample with `encodeValue`. Draw the line through those points, so the drawn line and the picking follow the same curve.

For a grouped bar, `categorySlot` returns the bar's start and width. For a stack, the built-in [bar](https://elicitjs.github.io/marks/bar.md) and [arc](https://elicitjs.github.io/marks/arc.md) marks take the `stack` channel. When you build your own stack, compute each segment's bounds and keep the row indices in stacking order.

Use [`chart.hit(point, { reach })`](https://elicitjs.github.io/editing/external-controls.md) to find the node under a pointer. In a driver, `nearestMark(marks, x, y, threshold)` returns the row index of the nearest mark. Write your own distance function when your mark needs a different picking rule.

## Where next

- **[Marks](https://elicitjs.github.io/marks/bar.md)** documents `point`, `bar`, `rule` and the other stock marks, whose source you can copy.
- **[Editing](https://elicitjs.github.io/editing.md)** covers the stock gestures, pick modes, stages and history.
- **[Composite](https://elicitjs.github.io/marks/composite.md)** builds multi-handle glyphs from grouped marks.
- **[Constraints](https://elicitjs.github.io/constraints.md)** lists the dataset rules that check each result of your `apply`.
- **[Gestures · Custom](https://elicitjs.github.io/editing/gestures.md#custom)** shows more `custom(fn)` patterns with `when`.
