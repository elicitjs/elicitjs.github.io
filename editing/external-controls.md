# External controls

> Source: https://elicitjs.github.io/editing/external-controls/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

Drive a chart from a control outside the chart: an input, a `<select>`, a slider, a rotate icon or a function of your own. `set(field, value, { index })` writes a value into one cell of the dataset. `chart.control(name).set(value)` converts a value through the chart's scales into a gesture and runs the named edit. Both calls run the constraints, record one undo step and fire `on("change")`.

## API reference

### `set(field, value, options?)`

Writes one cell of the dataset from outside any chart. A dataset and every chart on the dataset carry `set`. `set` runs the dataset’s constraints, then the lock, as an edit does. An edit’s own `constrain` does not run. Elicit.js records the write as one undo step, fires `change` and redraws every chart on the dataset. See [Datasets & linked charts](https://elicitjs.github.io/dataset.md#set).

No JSON form: this is called in JavaScript.

```ts
chart.set("n", 62)                   // row 0 of the primary table
chart.set("n", "62", { index: 2 })   // stored as the number 62
ds.set("weight", 3, { index: 0, table: "links" })
```

Returns / emits: `true` when the write commits. `false`, with no warning, when a constraint rejects the write or the value is unchanged. `false`, with a warning, for an undeclared field, an index out of range, a value the field’s type can’t hold, a value outside a closed categorical domain or a locked row. `set` clamps a value outside a numeric or temporal domain to the domain. `set` writes rows that exist. To add a row, replay a `create` gesture with `chart.emit`, or call `setData`.

### `edit({ name }) · chart.control(name, target?)`

Give any edit a `name`, then replay the edit’s gesture from outside the chart with `chart.control(name)`. The control sends the chart the same events that a pointer sends, so the constraints, the edit’s own `constrain`, undo, guides and `on("change")` all run as they do for a pointer.

No JSON form: this is called in JavaScript.

```ts
move({ name: "move", channels: ["x", "y"] })   // name an edit
const h = chart.control("move", 0);   // handle bound to the edit + datum 0
h.set(value)          // one-shot write (value edit) …
h.set({ x, y })       // … or a data value per channel (positional edit)
h.begin(); h.set(v); h.end();   // live drag → ONE undo entry
h.fire()              // TRIGGER edit (cycle/remove/toggle) — fires its click gesture
h.emit(event)         // raw event to this edit alone, on this row's node
h.cancel()            // abandon an open stroke
chart.control("link", { index: 0, channel: "port", side: "right" })   // one handle of a row
h.accepts()           // what the channel's scale allows
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `edit.name` | `string` | `null` | The name that `chart.control` uses to find the edit. For an unnamed edit, pass the descriptor from `chart.edits()` to `chart.control`. |
| `control(name, target?)` | `→ EditControl` | `target: 0` | Returns a handle for an edit and a row. Pass a name or a descriptor from `chart.edits()`. `target` is a row index, or `{ index, channel, side }` to name one of the row’s handles: a port’s side, or a link’s `"source"` or `"target"` end. The control skips the edit’s `when`. The handle finds the edit again on each call. The index counts the rows in `getData()`, leaving out context rows. |
| `h.set(value)` | `void` |   | Writes a **data** value: a scalar for a single-channel edit, or a map keyed by channel or field for a multi-channel edit. An axis that the value leaves out keeps its current position. `set` drives a direct edit, or a `nearest` or `sweep` pick on the control’s row. Other plane edits log a warning. Drive those edits with `chart.emit`. |
| `h.begin() / h.end()` | `void` |   | Bracket a live drag, so every `set` between the two calls makes one [undo](https://elicitjs.github.io/editing/history.md) step, as a pointer drag does. `end()` releases at the last position of the stroke’s pointer, so a connect or a rewire drops there. `begin({ x, y })` presses at that plot pixel in place of the row’s own position. |
| `h.cancel()` | `void` |   | Abandons the stroke that `begin()` opened, with no release. An edit that commits on release writes nothing. The values that earlier ticks wrote stay, as one undo step. |
| `h.fire()` | `void` |   | Runs an edit that takes no value, such as `cycle`, `remove` or `toggle`, by sending the edit’s own gesture on the row. `fire(gesture)` sends that gesture instead. |
| `h.accepts()` | `→ object \| null` |   | Returns what the channel’s scale accepts: `{ field, type, kind, temporal, invertible, domain, values, range }`. On a discrete channel, `values` lists the accepted values. On a continuous channel, `values` is `null` and `domain` holds the accepted range. A picker or a slider reads `accepts()` to offer only accepted values. For an edit that takes a set, such as `edit.sets.toggle()`, `domain` lists every set key and `values` lists the keys that the constraints accept at the time of the call. |
| `h.emit(event)` | `void` |   | Sends a raw event to this edit alone, on the edit’s node for the row. A plane edit takes the event at the event’s `x` and `y`. Use `emit` when you already hold pixel positions. |

Returns / emits: Every method sends events through the chart’s usual handling, so a constraint checks an external write as it checks a drag.

### `chart.transaction(run) · chart.transaction()`

Groups writes into one undo step. With a synchronous callback, the group closes when the callback returns or throws. Writes completed before a throw stay in the dataset. `change` still fires for each write.

No JSON form: this is called in JavaScript.

```ts
chart.transaction(() => { /* writes */ });
const end = chart.transaction();
chart.set("w", 140, { index: 0 }); chart.set("x", 30, { index: 0 });
end();
```

Returns / emits: With a callback, `transaction` returns nothing. With no arguments, `transaction` returns a function that closes the group. Undo, redo and `setData` close an open transaction. A second call to the closing function has no effect.

### `chart.scene · hit · scale · edits · metrics`

Reads the drawn chart, for UI that you place over the chart. Each method returns a copy of the current frame, so read again in `on("render")`. Positions are in plot pixels.

No JSON form: this is called in JavaScript.

```ts
chart.scene({ mark: "note", index: 2 })   // the row's drawn pieces
chart.hit({ x, y }, { reach: 12 })       // the piece at, or nearest, a point
chart.scale("x", { mark: "note" }).invert(px)
chart.edits({ mark: "note", index: 2 })   // the edits that row answers to
chart.metrics()                          // { width, height, margins, innerWidth, innerHeight, scale }
chart.toInner({ x: e.clientX, y: e.clientY })   // page -> plot pixels; toClient is the inverse
chart.on("render", () => { … })           // after every frame
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `scene(query?)` | `→ SceneView[]` | `every piece` | One view for each drawn piece, in paint order: `{ mark, table, index, type, channel, side, box, center, angle, route, labelPoint, datum, hovered, selected, grabbed, visible, editable, locked }`. A link’s `route` holds the link’s drawn line as `[x, y]` points, and `labelPoint` holds the centre of the link’s label. Both are `null` on other pieces. `query` takes `{ mark, table, index, channel, side }`. `index` counts the rows that `getData()` reports. `visible` is `false` for a port or a link end that the chart hides. |
| `hit(point, { reach }?)` | `→ SceneView \| null` | `reach: 0` | The topmost visible piece at a point, or the nearest piece within `reach` pixels. |
| `scale(channel, { mark, index }?)` | `→ object \| null` | `the chart's shared scale` | `{ channel, field, table, encode, invert, paired, domain, range, kind, temporal, invertible }`. `invert` is `null` on a scale that cannot convert a pixel back into a value. `paired` names the partner axis of a map’s `lon` or `lat`, and is `null` on any other scale. `scale()` returns `null` when no field is bound on the channel. |
| `edits(query?)` | `→ EditInfo[]` | `every edit` | `{ name, type, gesture, pick, channels, fields, mark, table, cardinality, action?, available }`. `available` is `true` when the edit can run now: the edit’s stage is current, the row is unlocked, a link from a port has somewhere to land, and, for a click or a commit that takes no value, firing the edit on the row would change a value. A reverse on a link whose opposite link already exists is unavailable. `action` appears only on edits that share a type, such as the `'add'`, `'rename'` and `'remove'` of `scale.categories`. |
| `metrics()` | `→ object` |   | Returns the chart’s size and margins in chart pixels. `scale` holds the CSS pixels per chart pixel, and stays `1` unless `responsive: "scale"` stretches the drawing. |
| `toInner(point) · toClient(point)` | `→ { x, y }` |   | Convert between the page's viewport pixels and plot pixels. |
| `on("render", cb) · on("destroy", cb)` | `→ unsubscribe` |   | `render` fires after each frame the chart draws. `destroy` fires once, when the chart is destroyed. |
| `chart.theme` | `Theme` |   | A copy of the resolved theme. |
| `chart.destroyed` | `boolean` | `false` | `true` once `destroy()` has run. Elicit.js defines `destroyed` as a getter with no setter. Check `destroyed` before you attach UI to a chart. `ui.attach` checks `destroyed` and attaches nothing to a destroyed chart. |

### `set(options?)`

A value edit that writes a value into a channel’s field: a quantitative, colour, categorical or temporal value. `set` takes the `commit` gesture, the counterpart of the positional edits, so a picker or a slider outside the chart drives `set` through `control(name).set(value)`. `editText` is the text form of `set`.

No JSON form: this is called in JavaScript.

```ts
fill: { field: "group", edit: set({ name: "category" }) }
chart.control("category", i).set("B")
```

### `select() · chart.select · chart.selectWhere`

Elicit.js keeps the selection beside the data, in no column of the rows. Put `edit.select()` on a mark to select a row by a click. Set the same selection from outside with `chart.select(index)`, for one row, or `chart.selectWhere(field, value)`, for the first matching row. Pass a predicate to `selectWhere` to select by a condition. Both forms of `selectWhere` take `{ all: true }` to select every match. The chart outlines the selected row, and a legend picker’s `row` defaults to the selected row. A `select` event fires. `on("change")` does not fire, and `getData()` returns the same rows.

No JSON form: this is called in JavaScript.

```ts
edits: [ select() ]            // click a mark to select it
chart.select(2)                   // select a SPECIFIC item by index
chart.selectWhere(row => row.value > 10, { all: true })
chart.selectWhere("group", "North")  // select by CATEGORY (first match)
chart.getSelection()             // → the lowest index | null
chart.clearSelection()           // deselect all
chart.on("select", (i, all) => …)  // selection changed (no data moved)
```

### `chart.setDomain(field, domain, options)`

Writes a field’s **domain** from outside the chart, such as from a zoom button or a reset control. The write commits as a wheel zoom, a pan or an axis drag does: as one undo step that fires `change`, and every chart on the dataset redraws. Pass `null` to restore the declared domain. A temporal end may be an ISO string. A `null` at one end of a numeric or temporal domain removes the limit on that side. See [Setting a domain from outside the chart](https://elicitjs.github.io/editing/axis.md#set-domain).

No JSON form: this is called in JavaScript.

```ts
chart.setDomain("x", [20, 40])            // → true
chart.setDomain("x", null)                // restore the declared domain
chart.setDomain("weight", [0, 5], { table: "links" })
```

### `chart.emit(event)`

Sends a gesture event to the chart, in the shape that a renderer sends. `x` and `y` are plot pixels, measured inside the margins. Prefer `control`, which converts a data value into pixels for you. An event with no `node` names no row, so the chart takes the event as a plane gesture: a click that a `create()` answers, or a drag that a sweep answers. To aim at one row, use `control(name, index)`.

No JSON form: this is called in JavaScript.

```ts
chart.emit({ type: "click", x: 120, y: 80 })                    // a plane gesture
chart.control(name, index).set(value)                           // a value, on one row
chart.control(name, index).emit({ type: "drag", x, y })         // a pointer event, on one row
```

## Writing a value with set

`set(field, value, { index, table })` writes one cell of the dataset. A dataset and every chart on the dataset carry `set`. `set` runs the dataset's constraints and then the lock, and Elicit.js records the write as one undo step. `index` counts the rows that `getData()` reports, and defaults to `0`. `set` stores the value as the field's data type, so an input's `"62"` becomes the number `62`. `set` refuses a value outside a closed categorical domain with a warning, and clamps a value outside a numeric or temporal domain to the domain. `set` runs no edit, so `set` writes any declared field, with or without a chart. See [Datasets & linked charts](https://elicitjs.github.io/dataset.md#set).

### Example: A number input under each bar

Each input calls chart.set("n", value, { index: i }). The clamp on the dataset caps a typed 95 at 80.

Try: **Type** a value under a quarter, or **drag** a bar. The bar and the input both show the new value, capped at 80.

```javascript
// `chart.set(field, value, { index })` writes one cell
// of the dataset and runs no edit. The `move()` edit on
// `y` lets you drag the bars as well.
const quarters = ["Q1", "Q2", "Q3", "Q4"];
const chart = Elicit({
  width: 380,
  height: 220,
  margins: {
    top: 14,
    right: 16,
    bottom: 28,
    left: 36,
  },
  schema: {
    q: {
      type: "categorical",
      domain: quarters,
    },
    n: [0, 100],
  },
  data: quarters.map((q) => ({
    q,
    n: 40,
  })),
  // The clamp checks a typed value as it checks a drag.
  constraints: [
    clamp({
      min: 0,
      max: 80,
      field: "n",
    }),
  ],
  marks: [
    barY({
      fill: "#50AEB7",
      channels: {
        x: "q",
        y: {
          field: "n",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());

const row = document.createElement("div");
row.style.cssText =
  "display:flex;gap:10px;flex-wrap:wrap;margin-top:10px;font:13px system-ui";
const inputs = quarters.map((q, i) => {
  const label = document.createElement("label");
  label.style.cssText =
    "display:flex;flex-direction:column;gap:2px";
  label.textContent = q;
  const input = document.createElement("input");
  input.type = "number";
  input.min = 0;
  input.max = 100;
  input.style.width = "64px";
  // `input.value` holds a string. `set` converts the
  // string to the data type of `n`.
  input.onchange = () =>
    chart.set("n", input.value, { index: i });
  label.append(input);
  row.append(label);
  return input;
});
const sync = () =>
  chart.getData().forEach((d, i) => {
    inputs[i].value = Math.round(d.n);
  });
chart.on("change", sync);
sync();
mount(row);
```

## Driving a named edit with control

Use `chart.control` when the write should run an edit, as a gesture does: to apply the edit's own `constrain`, to fire a click edit such as `cycle`, or to rotate a mark about its centre. Call `chart.control(name)` for a named edit. For any edit, pass the descriptor from `chart.edits()` or `chart.semantics()`.

`chart.semantics()` describes the chart after each render. The result includes the question, description, current stage, chart actions and a group for each table with drawn rows. Each group lists the rows in reading order. A bar and its label share one item.

```js
const view = chart.semantics();
const [housing] = view.groups[0].items;
const [change] = housing.actions;
const result = chart.control(change).perform(50);
```

For an allocation chart with Housing first, `perform(50)` sets the Housing share through the bar's drag edit. The other shares follow the allocation constraints. Read the groups again after a change to see the redistributed values.

- `item.values` lists the fields, labels, values, units and formatted values. A reference includes the target table and field. The group summary gives the minimum, maximum and total for each quantitative field.
- `item.actions` lists the row's edits. Each edit reports a chart-local `id`, the current `available` flag and the channel, field, type and domain of each parameter. Constraints can narrow the domain.
- `operation` names the method to call. Use `set` for a value, `fire` for a trigger and `emit` for a pointer event. A slider, Likert scale or multiple choice question exposes `perform` on `view.actions`, even before the first choice.
- `perform(value)` also runs a value edit. Call `perform()` for a trigger. The result reports `accepted`, `adjusted`, `unchanged` or `rejected` in `status`. Value edits report the committed value in `applied`. A refusal includes a `reason`.
- `chart.control(edit, index)` follows a row with a unique schema key across reordering. A descriptor from a row already carries its index. Read a fresh descriptor after replacing unkeyed rows. A descriptor belongs to the chart that returned it.

In JavaScript and JSON, `accessibility.label` sets the question and `accessibility.description` supplies instructions. A widget supplies its question. A chart uses its title if you omit the label. Set `label` and `unit` on a schema field to describe its values.

For a table named `data`, `accessibility.tables.data` accepts a group `label`, a `labelField` for each item, a list of `fields` in column order and an `orderBy` field for ascending row order. A custom mark can use `fields` to describe a value that a function draws. List only fields that the reader should see. Check `view.diagnostics` for missing labels and unknown fields.

An edit converts a pointer position into a data value through a channel's scale. `control(name).set(value)` converts the value forward through the same scale into a pointer position, then runs the edit at that position. A value edit, `set` or `editText`, takes the value directly, with no pixel step. The control refuses a value outside a closed categorical domain with a warning. The control clamps a value outside a numeric or temporal domain to that domain. `control(name).accepts()` returns the values that the channel's scale accepts, so a picker or a slider can offer only those values. `accepts()` returns copies, so you can sort or change the returned arrays and the scale keeps its domain.

A control names its edit, so the control skips the edit's `when`, which chooses between pointer gestures. Constraints, the lock and the edit's stage still apply. For an edit that only a control fires, give the edit `gesture: "commit"`, a gesture that no pointer makes, and run the edit with `.fire()`.

## A picker and a drag pad

In this example, a `<select>` writes the first point's category through a `set()` edit named `"category"`. The `<select>` lists the values from `control("category", 0).accepts().values`. A pad beside the chart drives the two-axis `move` edit as you drag the pad, and Elicit.js records `begin()`, each `set({ x, y })` and `end()` as one undo step. The `clamp` on `y` limits the pad as it limits a drag on the chart.

### Example: A scatter driven by a category picker and a drag pad

A <select> sets the category of the first point. A draggable pad moves the same point through the move edit, under the clamp on y.

Try: **Pick** a category, or **drag** the pad. The first point stops at y = 80 either way.

```javascript
// Controls outside the chart drive the same edits as
// the pointer. A `<select>` sets the category through a
// value edit, and a draggable pad moves the point
// through a positional edit. The clamp on `y` limits
// the pad as it limits a mouse drag.
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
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
    group: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
  },
  data: [
    { x: 30, y: 40, group: "A" },
    { x: 62, y: 70, group: "B" },
    { x: 78, y: 25, group: "C" },
  ],
  // The dataset's clamp keeps `y` at or below 80 for
  // every edit, including the pad drag below.
  constraints: [
    clamp({
      field: "y",
      max: 80,
    }),
  ],
  marks: [
    point({
      size: 7,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        fill: {
          field: "group",
          scale: {
            range: ["#50AEB7", "#315228", "#F2B94B"],
          },
          // The `set` edit lets a picker outside the
          // chart write the chosen category.
          edit: set({ name: "category" }),
        },
      },
      // One drag writes both axes. The name lets a
      // control find the edit.
      edits: [
        move({
          name: "move",
          channels: ["x", "y"],
        }),
      ],
    }),
  ],
});
mount(chart.dom());

// The controls drive row 0, the first point.
// `.accepts()` returns the values that the channel
// accepts.
const i = 0;
// `cats` holds ["A", "B", "C"].
const cats = chart
  .control("category", i)
  .accepts().values;
const [dx, dy] = [
  chart.getSchema().x.domain,
  chart.getSchema().y.domain,
];

const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;gap:16px;align-items:center;margin-top:10px;font:12px system-ui";

// The category picker lists the values that the scale
// accepts.
const pick = document.createElement("select");
for (const c of cats) {
  const o = document.createElement("option");
  o.value = c;
  o.textContent = c;
  pick.append(o);
}
pick.value = chart.getData()[i].group;
pick.onchange = () =>
  chart.control("category", i).set(pick.value);
const pickWrap = document.createElement("label");
pickWrap.style.cssText =
  "display:flex;gap:6px;align-items:center";
pickWrap.append("category", pick);

// Dragging the pad converts the pad's local position
// into data values and drives the `move` edit as you
// drag. `begin()`, each `set()` and `end()` make one
// undo step, as a drag on the chart does.
const pad = document.createElement("div");
pad.style.cssText =
  "position:relative;width:120px;height:120px;border:1px solid #BCC9D4;border-radius:8px;background:#F6F9FB;touch-action:none;cursor:grab";
const knob = document.createElement("div");
knob.style.cssText =
  "position:absolute;width:14px;height:14px;margin:-7px 0 0 -7px;border-radius:50%;background:#14283A";
pad.append(knob);
const placeKnob = () => {
  const d = chart.getData()[i];
  knob.style.left =
    ((d.x - dx[0]) / (dx[1] - dx[0])) * 100 + "%";
  knob.style.top =
    100 - ((d.y - dy[0]) / (dy[1] - dy[0])) * 100 + "%";
};
let handle = null;
const toData = (ev) => {
  const r = pad.getBoundingClientRect();
  const fx = Math.max(
    0,
    Math.min(1, (ev.clientX - r.left) / r.width),
  );
  const fy = Math.max(
    0,
    Math.min(1, (ev.clientY - r.top) / r.height),
  );
  return {
    x: dx[0] + fx * (dx[1] - dx[0]),
    y: dy[0] + (1 - fy) * (dy[1] - dy[0]),
  };
};
pad.addEventListener("pointerdown", (ev) => {
  pad.setPointerCapture(ev.pointerId);
  handle = chart.control("move", i);
  handle.begin();
  handle.set(toData(ev));
});
pad.addEventListener("pointermove", (ev) => {
  if (handle) handle.set(toData(ev));
});
const stop = () => {
  if (handle) {
    handle.end();
    handle = null;
  }
};
pad.addEventListener("pointerup", stop);
pad.addEventListener("pointercancel", stop);

const padWrap = document.createElement("div");
padWrap.style.cssText =
  "display:flex;flex-direction:column;gap:4px;align-items:center";
padWrap.append(
  pad,
  document.createTextNode("drag to move point 0"),
);

controls.append(pickWrap, padWrap);
mount(controls);

// `change` fires on every edit, undo and redo, so the
// picker and the knob follow the committed data.
chart.on("change", () => {
  pick.value = chart.getData()[i].group;
  placeKnob();
});
placeKnob();
```

## Picking a value and cycling through values

`.set(value)` drives the value edits, `set` and `editText`, and the positional edits, `move`, `rotate` and `resize`. The click edits, `cycle`, `remove` and `toggle`, take no value. `.fire()` runs a click edit's own gesture on the row. One circle can offer a **picker** that jumps to a value through `set`, and a **cycle** button that steps to the next value through `.fire()`. Both controls write the same field as a click on the circle.

### Example: A circle whose category you pick or cycle

A dropdown sets the category through the set edit named pick. The ⟳ button and a click on the circle step the category through the cycle edit named step.

Try: **Choose** a category from the dropdown, **press** ⟳, or **click** the circle. All three change the kind field.

```javascript
// Two edits change the circle's category. `cycle` is a
// click edit that steps to the next value, and a picker
// sets a chosen value through `set`. Both edits write
// the `kind` field behind `fill`: click the circle or
// the ⟳ button to step, or choose from the dropdown to
// jump to a value.
const chart = Elicit({
  width: 300,
  height: 190,
  margins: {
    top: 10,
    right: 10,
    bottom: 10,
    left: 10,
  },
  schema: {
    kind: {
      type: "categorical",
      domain: ["low", "med", "high"],
    },
  },
  data: [{ kind: "low" }],
  marks: [
    point({
      size: 26,
      channels: {
        x: { value: 150 },
        y: { value: 90 },
        fill: {
          field: "kind",
          scale: {
            range: ["#B7DEE1", "#50AEB7", "#50AEB7"],
          },
          // The picker writes the chosen value through
          // this `set` edit.
          edit: set({ name: "pick" }),
        },
      },
      // A click on the circle or on the button steps to
      // the next category.
      edits: [
        cycle({
          name: "step",
          channel: "fill",
        }),
      ],
    }),
  ],
});
mount(chart.dom());

const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;gap:12px;align-items:center;margin-top:10px;font:13px system-ui";

// The picker drives `set`, and its options are the
// values that the `fill` scale accepts.
const pick = document.createElement("select");
for (const v of chart.control("pick", 0).accepts()
  .values) {
  const o = document.createElement("option");
  o.value = v;
  o.textContent = v;
  pick.append(o);
}
pick.value = chart.getData()[0].kind;
pick.onchange = () =>
  chart.control("pick", 0).set(pick.value);
const pickWrap = document.createElement("label");
pickWrap.style.cssText =
  "display:flex;gap:6px;align-items:center";
pickWrap.append("pick", pick);

// The button calls `fire`, which sends the cycle edit's
// own click gesture with no value.
const step = document.createElement("button");
step.textContent = "⟳ cycle";
step.onclick = () => chart.control("step", 0).fire();

controls.append(pickWrap, step);
mount(controls);

// Update the picker after every change to the category.
chart.on("change", () => {
  pick.value = chart.getData()[0].kind;
});
```

## Sliders for facial features

Each facial parameter of a `face` is a channel. Bind the channel to a field with a named `set()` edit, and a slider can write the field. Each slider's range comes from `control(field).accepts().domain`. A `set()` edit answers no pointer gesture, so in this example only the sliders change the face. A channel carries one edit. To let the pointer write the field as well, put a `slide` or `rotate` edit on the channel in place of `set()`, and have the slider call `chart.set(field, value)`.

### Example: Sliders that set a face's features

Three sliders write the fields smile, eyes and brow through set() edits on the face's mouthCurve, eyeScale and browTilt channels.

Try: **Move** a slider. The face's mouth, eyes or brows change to match.

```javascript
// Each facial parameter is a channel on one of the
// face's parts. A named `set()` edit on each channel
// lets a slider outside the chart write the channel's
// field. `.accepts()` reads the range from the scale
// that the part encodes through, including the face's
// frame scale, so each slider offers only the values
// that the channel accepts. To let the pointer write a
// field too, replace `set()` with a `slide` or `rotate`
// edit, and call `chart.set(field, value)` from the
// slider.
const PARAMS = [
  {
    param: "mouthCurve",
    field: "smile",
    label: "smile",
  },
  { param: "eyeScale", field: "eyes", label: "eyes" },
  { param: "browTilt", field: "brow", label: "brow" },
];

const channels = {};
for (const { param, field } of PARAMS) {
  channels[param] = {
    field,
    edit: set({ name: field }),
  };
}

const chart = Elicit({
  width: 300,
  height: 300,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
  },
  schema: {
    smile: {
      type: "quantitative",
      domain: [0, 1],
    },
    eyes: {
      type: "quantitative",
      domain: [0, 1],
    },
    brow: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  data: [{ smile: 0.7, eyes: 0.5, brow: 0.4 }],
  marks: [face({ channels })],
});
mount(chart.dom());

const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;flex-direction:column;gap:8px;margin-top:10px;font:12px system-ui;max-width:300px";

const sliders = {};
for (const { field, label } of PARAMS) {
  // `.accepts()` returns the field's range from the
  // scale, so the slider offers only the values that
  // the channel accepts.
  const [lo, hi] = chart
    .control(field)
    .accepts().domain;
  const row = document.createElement("label");
  row.style.cssText =
    "display:grid;grid-template-columns:48px 1fr;gap:8px;align-items:center";
  const s = document.createElement("input");
  s.type = "range";
  s.min = lo;
  s.max = hi;
  s.step = (hi - lo) / 100;
  s.value = chart.getData()[0][field];
  s.oninput = () => chart.control(field).set(+s.value);
  sliders[field] = s;
  row.append(label, s);
  controls.append(row);
}
mount(controls);

// `change` fires on every commit, including undo and
// redo, so the sliders follow the data.
chart.on("change", () => {
  const d = chart.getData()[0];
  for (const { field } of PARAMS)
    sliders[field].value = d[field];
});
```

## A rotate icon for a box

`rotate` converts the pointer's angle about the mark into a value. `control("spin", 0).set(deg)` converts the angle into the pointer position that would produce the angle, then runs the rotate edit. A drag on the box also rotates the box.

### Example: A box rotated by buttons or by a drag

The buttons add or subtract 15° from theta. control('spin', 0).set() converts each angle into a pointer position for the rotate edit.

Try: **Press** ⟲ or ⟳, or **drag** the box. The readout shows the new angle.

```javascript
// Two buttons turn a box. `rotate` reads the pointer's
// angle about the mark. `.set(deg)` converts an angle
// in degrees into the pointer position that would
// produce the angle, then runs the rotate edit. A drag
// on the box also rotates the box.
const chart = Elicit({
  width: 300,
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
        width: { value: 90 },
        height: { value: 60 },
        fill: { value: "#50AEB7" },
        stroke: { value: "#37919B" },
        angle: {
          field: "theta",
          scale: { range: [0, 360] },
          edit: rotate({
            name: "spin",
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

const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;gap:8px;align-items:center;margin-top:10px;font:13px system-ui";

const spinBy = (delta) => {
  const now = chart.getData()[0].theta;
  const next = (((now + delta) % 360) + 360) % 360;
  // `set` converts `next` into a pointer position for
  // the rotate edit.
  chart.control("spin", 0).set(next);
};

const ccw = document.createElement("button");
ccw.textContent = "⟲ −15°";
ccw.onclick = () => spinBy(-15);
const cw = document.createElement("button");
cw.textContent = "⟳ +15°";
cw.onclick = () => spinBy(15);

const readout = document.createElement("span");
const sync = () => {
  readout.textContent =
    Math.round(chart.getData()[0].theta) + "°";
};
chart.on("change", sync);
sync();

controls.append(ccw, cw, readout);
mount(controls);
```

## Sweep and nearest edits

`control(name, index)` names its row, so the control also drives an edit whose pick only chooses a row: `nearest` or `sweep`. `.set(v)` writes row `index`, whatever row the pointer would have found. An edit that needs a pointer path or position, such as `edit.line.draw()`, a brush or `create()`, logs a warning on `.set()` and writes nothing. Drive such an edit with `control(name).emit({ type, x, y })` in plot pixels, which runs that edit alone at the point. The control supplies the edit's name and target. Use `chart.emit()` to supply your own `node` or `editName`.

```js
// With create({ name: "add", gesture: "commit" }) on a
// mark, this call adds a row at a plot pixel.
chart.control("add").emit({
  type: "commit",
  x: 120,
  y: 80,
});
```

### Example: A forecast set by a sweep or by typed values

One move({ pick: "sweep", name: "forecast" }) edit takes both the sweep across the chart and the value typed under each year.

Try: **Sweep** across the chart, or **type** a value under a year. The line and the inputs show the same values.

```javascript
// The line takes its answer from a sweep across the
// chart or from a value typed under each year. `move({
// pick: "sweep" })` finds the row under the pointer.
// `control("forecast", i)` names the row, so `.set(v)`
// writes year `i`.
const years = [2024, 2025, 2026, 2027, 2028];
const chart = Elicit({
  width: 420,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  axes: { x: { tickFormat: "d" } },
  schema: {
    year: {
      type: "quantitative",
      domain: [2024, 2028],
    },
    v: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: years.map((year) => ({
    year,
    v: 50,
  })),
  marks: [
    lineY({
      stroke: "#50AEB7",
      strokeWidth: 2.5,
      channels: {
        x: { field: "year" },
        y: {
          field: "v",
          edit: move({
            pick: "sweep",
            name: "forecast",
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());

const row = document.createElement("div");
row.style.cssText =
  "display:flex;gap:10px;flex-wrap:wrap;margin-top:10px;font:13px system-ui";
const inputs = years.map((year, i) => {
  const label = document.createElement("label");
  label.style.cssText =
    "display:flex;flex-direction:column;gap:2px";
  label.textContent = year;
  const input = document.createElement("input");
  input.type = "number";
  input.min = 0;
  input.max = 100;
  input.style.width = "64px";
  input.onchange = () =>
    chart
      .control("forecast", i)
      .set(Number(input.value));
  label.append(input);
  row.append(label);
  return input;
});
const sync = () =>
  chart.getData().forEach((d, i) => {
    inputs[i].value = Math.round(d.v);
  });
chart.on("change", sync);
sync();
mount(row);
```

## One handle of a row

A row can draw several handles: a node's four ports, a link's two ends, an area's two edges. `control(name, { index, channel, side })` names one handle. `channel` names the channel that the handle moves, such as `"port"`, or a link's `"source"` or `"target"`. `side` names the side that the handle sits on.

An edit that commits on release, such as `edit.network.connect()`, takes a whole stroke. `begin()` presses on the handle, `emit({ type: "drag", x, y })` moves the pointer, and `end()` releases at the pointer's last position. `cancel()` abandons the stroke, so a connect or a rewire writes nothing. `begin({ x, y })` presses at a plot pixel that you choose. Use `begin({ x, y })` when the stroke follows a pointer pressed somewhere else, such as on an icon beside the mark, so a relative `move` travels as far as the pointer does.

```js
// Draw a new link from the right port of node 0, and
// drop the link at a plot pixel.
const link = chart.control("link", {
  index: 0,
  channel: "port",
  side: "right",
});
link.begin();
link.emit({
  type: "drag",
  x: 300,
  y: 140,
});
link.end(); // or link.cancel()

// Re-point the target end of link 2.
chart.control("rewire", {
  index: 2,
  channel: "target",
});
```

A view from [`chart.scene()`](#reading) carries `index`, `channel` and `side`, so you can pass the view as the target.

## Grouping several writes into one undo step

`chart.transaction(run)` groups the writes inside `run` into one undo step. Every chart on the dataset shares that step. Each commit still fires `change`. The charts draw once at the end, unless you read the scene or use a control inside `run`.

```js
// Widen a box by 20 and keep its left edge still. The
// two writes undo as one step.
chart.transaction(() => {
  chart.set("w", row.w + 20, { index: i });
  chart.set("x", row.x + 10, { index: i });
});
```

Nested calls share the outer step. If the callback throws, the group closes and the error propagates. Writes completed before the throw stay in the dataset. Use `undo()` to reverse the completed writes.

Finish asynchronous work before you open the group. Passing an async function or returning a promise raises a `TypeError`. The transaction cannot cancel work that a callback already started.

For a gesture that spans several events, save `const end = chart.transaction()` at the start and call `end()` when the gesture finishes. Undo, redo and `setData` close an open transaction.

## Reading the chart

These methods report where the chart drew each piece, for UI that you place over the chart. Each method returns a copy. Positions are in plot pixels, measured inside the margins, the same space that an edit's pointer uses.

- `chart.scene(query?)` lists the drawn pieces, with each piece's `mark`, `table`, row `index`, `box`, `center`, `datum` and state: `hovered`, `selected`, `grabbed` and `visible`. A row usually draws several pieces. `query` filters the pieces by `mark`, `table`, `index`, `channel` or `side`. Each piece of a link also carries `route`, the drawn line from end to end as `[x, y]` points, and `labelPoint`, the centre of the link's label. Both are `null` on other pieces.
- `chart.hit(point, { reach })` returns the piece at a point, or, with `reach`, the nearest piece within that many pixels.
- `chart.scale(channel, { mark })` returns `encode`, `invert`, `domain`, `range` and the field that the channel encodes.
- `chart.edits(query?)` lists the declared edits, each with its `name`, its `type` and `available`, which is `true` when the edit can run now.
- `chart.metrics()` returns the chart's size and margins. `chart.toInner(point)` and `chart.toClient(point)` convert between the page (a pointer event's `clientX`, `clientY`) and plot pixels.
- `chart.on("render", cb)` runs `cb` after every frame, including each step of an eased motion. Read `scene()` again in `cb`.

A mark's `id` names the mark in a query. A glyph's `id` matches every part of the glyph: `"note"` matches a sticker's box `"note/body"`, the sticker's label and the sticker's ports.

### Example: A label that follows a point

Each dot has an HTML label. On every render, the label moves to the position that chart.scene() and chart.toClient() report.

Try: **Drag** a dot. The dot's label follows the dot and shows the row's x and y.

```javascript
// An HTML label of your own follows each point. The
// code reads positions from `chart.scene()` and changes
// nothing inside the chart.
const chart = Elicit({
  width: 420,
  height: 280,
  margins: {
    top: 20,
    right: 20,
    bottom: 40,
    left: 44,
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
  },
  data: [
    { x: 30, y: 60 },
    { x: 68, y: 35 },
  ],
  marks: [
    point({
      id: "dot",
      size: 9,
      channels: {
        x: {
          field: "x",
          edit: move({ channels: ["x", "y"] }),
        },
        y: { field: "y" },
      },
    }),
  ],
});
mount(chart.dom());

const labels = chart.getData().map(() => {
  const el = document.createElement("div");
  el.style.cssText =
    "position:absolute;left:0;top:0;pointer-events:none;font:12px system-ui;" +
    "padding:2px 6px;border-radius:4px;background:#14283A;color:#fff;white-space:nowrap";
  return el;
});

// After every frame, read each dot's position and row
// from `chart.scene()`.
chart.on("render", () => {
  const host = chart.dom().getBoundingClientRect();
  for (const view of chart.scene({ mark: "dot" })) {
    const el = labels[view.index];
    if (!el.isConnected) chart.dom().appendChild(el);
    // `toClient` converts plot pixels to page pixels.
    // Subtracting the host's corner gives pixels in the
    // chart's own container.
    const at = chart.toClient({
      x: view.center.x,
      y: view.box.y,
    });
    el.style.transform = `translate(${at.x - host.left}px, ${at.y - host.top}px) translate(-50%, -130%)`;
    el.textContent = `${Math.round(view.datum.x)}, ${Math.round(view.datum.y)}`;
  }
});
```

The [UI layer](https://elicitjs.github.io/ui.md) uses these methods and `control` to place and drive its parts.

## Driving the selection

Elicit.js keeps the selection beside the data, with its own methods and its own `select` event. `chart.select(index)` selects one **row** by its index. `chart.selectWhere(field, value)` selects by **category**: the first row whose `field` holds `value`, or every such row with `{ all: true }`. Both methods set the selection as a click with `edit.select()` does. The chart outlines the selected row, and a legend picker edits the selected row. `on("select")` reports the change. `on("change")` does not fire and `getData()` returns the same rows, because no value changed.

Pass an array to `chart.select` to select several rows at once. Use `chart.selectWhere(row => row.value > 10, { all: true })` to select by a condition. See [Selection](https://elicitjs.github.io/editing/selection.md) for multi-select, the `selected` effect and the edits that read the selection.

### Example: Selecting a bar by name or by group

The item dropdown selects a bar by name. The select group button selects the first bar in the chosen group. The legend then sets the group of the selected bar.

Try: **Pick** an item, **choose** a group and press select group, or **click** a bar. Then **click** a swatch in the legend to change the selected bar's group.

```javascript
// Elicit.js keeps the selection beside the data, with
// its own methods. `chart.select(index)` selects one
// row by index, and `chart.selectWhere(field, value)`
// selects the first row with that value. A click on a
// bar also selects the bar through `select()`.
// `on("select")` reports every change, and the legend
// sets the group of the selected bar.
const chart = Elicit({
  width: 360,
  height: 210,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 36,
  },
  data: [
    { name: "A", value: 12, group: "North" },
    { name: "B", value: 8, group: "South" },
    { name: "C", value: 15, group: "North" },
    { name: "D", value: 6, group: "South" },
  ],
  schema: {
    name: ["A", "B", "C", "D"],
    group: ["North", "South"],
    value: [0, 16],
  },
  marks: [
    barY({
      channels: {
        x: "name",
        y: "value",
        fill: "group",
      },
      // A click on a bar selects the bar.
      edits: [select()],
    }),
    legendColor({
      anchor: "right",
      title: "group",
      edit: edit.legend.category(),
    }),
  ],
});
mount(chart.dom());

const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;gap:12px;align-items:center;flex-wrap:wrap;margin-top:10px;font:13px system-ui";

// The item dropdown selects a bar by its `name`, with
// `chart.selectWhere`.
const item = document.createElement("select");
for (const d of chart.getData()) {
  const o = document.createElement("option");
  o.value = d.name;
  o.textContent = d.name;
  item.append(o);
}
item.onchange = () =>
  chart.selectWhere("name", item.value);
const itemWrap = document.createElement("label");
itemWrap.style.cssText =
  "display:flex;gap:6px;align-items:center";
itemWrap.append("item", item);

// The group button selects the first bar in a group,
// with `chart.selectWhere` on `group`.
const cat = document.createElement("select");
for (const g of ["North", "South"]) {
  const o = document.createElement("option");
  o.value = g;
  o.textContent = g;
  cat.append(o);
}
const catBtn = document.createElement("button");
catBtn.textContent = "select group";
catBtn.onclick = () =>
  chart.selectWhere("group", cat.value);
const catWrap = document.createElement("label");
catWrap.style.cssText =
  "display:flex;gap:6px;align-items:center";
catWrap.append("group", cat, catBtn);

// The clear button empties the selection.
const clear = document.createElement("button");
clear.textContent = "clear";
clear.onclick = () => chart.clearSelection();

const readout = document.createElement("span");
readout.style.cssText = "margin-left:auto";

controls.append(itemWrap, catWrap, clear, readout);
mount(controls);

// `on("select")` fires when the selection changes.
// `change` does not fire, because no row changed.
chart.on("select", (i) => {
  const d = i == null ? null : chart.getData()[i];
  readout.textContent = d
    ? `selected: ${d.name} (${d.group})`
    : "nothing selected";
  if (d) item.value = d.name;
});
readout.textContent = "nothing selected";
```

## Driving a domain

`chart.view` zooms, pans, resets and reads the plot's view from buttons or keyboard shortcuts, committing every moved axis as one undo step and reusing any `channels`, `limit`, `min`, `max` or `minSpan` declared on `edit.view.zoom()` and `edit.view.pan()`.

```js
chart.view.zoomBy(2);
chart.view.panBy(-40, 0);
chart.view.reset();
```

`chart.setDomain(field, domain)` writes one field's domain directly when you know the exact domain you want or when the field is categorical. The write commits as [`edit.view.zoom()`](https://elicitjs.github.io/editing/axis.md#wheel) and `edit.view.pan()` do: as one undo step that fires `change`, and every chart on the dataset redraws. Pass `null` to restore the domain declared in the schema.

```js
chart.setDomain("x", [20, 40]);
chart.setDomain("x", null);
```

See [zooming and panning from your own controls](https://elicitjs.github.io/editing/axis.md#programmatic-view) for buttons that zoom in, zoom out and reset.
