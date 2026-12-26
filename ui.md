# UI layer

> Source: https://elicitjs.github.io/ui/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`ui.attach(chart, parts)` places menus, icon buttons and handles over a chart that you have already made. Each part writes through [external control](https://elicitjs.github.io/editing/external-controls.md): a part fires the named edits of your spec, or writes values with `set`, so constraints and undo apply. The layer draws HTML over the chart, the same way on the SVG and canvas renderers, and stays outside the spec.

## API reference

### `ui.attach(chart, parts, options?)`

Places parts over a chart. Once the chart has drawn, Elicit.js adds one HTML element, the layer, over the chart’s drawing. Parts write through [external control](https://elicitjs.github.io/editing/external-controls.md), so the spec still declares what can change.

No JSON form: this is called in JavaScript.

```ts
const layer = ui.attach(chart, [ui.contextMenu(), ui.handles()]);
layer.detach();
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `chart` | `Chart` |   | The chart that `Elicit(spec)` or `dataset.chart(spec)` returns. |
| `parts` | `UiPart \| UiPart[]` |   | The parts to mount. Nested arrays are flattened. |
| `options.motion` | `boolean \| { duration }` | `false` | Fades icons, handles and menus in as they appear, and icons and handles out as they go. `true` fades over 150 ms. The parts appear at once when the reader’s system asks for reduced motion. |

Returns / emits: `{ detach() }`. `chart.destroy()` also detaches the layer.

### `ui.contextMenu(options?)`

Opens a menu when you right-click a mark or empty space. With no `items`, the menu offers what the spec’s named edits allow: Add on empty space, and a declared value edit’s choices and Remove on a row.

No JSON form: this is called in JavaScript.

```ts
ui.contextMenu({ items: [{ edit: "add" }, { channel: "fill" }, { separator: true }, { edit: "delete" }] })
ui.contextMenu({ items: ({ view, point }) => [ … ] })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `MenuEntry[] \| (target) => MenuEntry[]` | `from the named edits` | The entries, or a function of what was right-clicked: `{ view, point }`, where `view` is `null` over empty space. |
| `entry.edit` | `string` |   | The name of a declared edit. The edit fires on the row under the pointer, or at the pointer for an edit that adds a row. |
| `entry.channel` | `string` |   | A channel of the mark. The menu lists one row per value and checks the current value. On a locked row, the menu lists the values and disables them. With `edit` naming an edit that adds a row, each value adds a row with that value. |
| `entry.mark` | `string` | `the mark under the pointer` | The `id` of the mark that the channel is on. |
| `entry.values` | `any[]` | `the scale's domain` | The choices, for a channel whose scale lists none. |
| `entry.label` | `string \| false` | `by kind` | The row’s text, or the heading over a channel’s values. `false` drops the heading. |
| `entry.icon · entry.tone` | `icon · "danger"` | `by kind` | `icon` draws an icon before the label. `tone: "danger"` draws the row in the colour for removing. |
| `entry.on` | `"plane" \| SceneQuery` | `where it applies` | Shows the entry only over empty space, or only on the pieces that a [scene query](https://elicitjs.github.io/editing/external-controls.md#reading) matches: `{ mark: "note" }`. |
| `entry.onSelect` | `(target) => void` |   | Makes a row of your own, with `label`. `onSelect` receives `{ view, point }`. |
| `entry.separator · entry.heading` | `true · string` |   | `separator` draws a rule between groups. `heading` draws a caption over the rows that follow. |

### `ui.actions(options?)`

Shows icon buttons beside the drawn piece that the pointer is near, or on the selected row. An item drives a named edit or runs your own function.

No JSON form: this is called in JavaScript.

```ts
ui.actions({ on: { mark: "note" }, items: [{ edit: "delete", icon: "trash", label: "Remove", tone: "danger" }] })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `on` | `{ mark?, table?, index?, channel?, side? }` | `every row's pieces` | The drawn pieces that get the icons. |
| `items` | `ActionItem[]` | `[]` | Each item has `icon` and `label`, then `edit`, the name of an edit, or `onClick(view)`. `show(view)` returns `false` to leave the icon out on a piece. `tone: "danger"` marks an icon that removes. |
| `reach` | `number` | `24` | How near the pointer must come, in pixels. |
| `placement` | `"top-right" \| "top" \| "right" \| …` | `"top-right"` | The side or corner of the piece that the icons sit on. |

Returns / emits: Elicit.js leaves out an item whose edit cannot run on the row, such as an edit for another stage or an edit on a locked row.

### `ui.handles(options?)`

Puts grips on a mark’s box that resize the box along the sides it sizes from a field, turn the box or move the box. Elicit.js records each drag as one undo step.

No JSON form: this is called in JavaScript.

```ts
width: { field: "w", scale: { range: [70, 260] } }   // on the mark
ui.handles({ on: { mark: "note" } })
ui.handles({ on: { mark: "note" }, rotate: true, move: true })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `on` | `{ mark?, table?, index?, channel?, side? }` | `every row of the first mark that binds a field a grip writes` | The mark and the rows that get grips, as a scene query. A row gets grips when any of its pieces matches, and the grips sit on the row’s body. With no `mark`, the grips go on the first mark that binds a field for one of the requested grips: `width` or `height` for `resize`, `angle` for `rotate`, and `x` or `y` for `move`. |
| `resize` | `boolean` | `true` | Adds grips on the left and right where the mark binds `width`, and on the top and bottom where the mark binds `height`. A grip moves its own side and holds the opposite side still. |
| `rotate` | `boolean` | `false` | Adds a grip above the box that turns the box about its centre and writes the field on the mark’s `angle` channel. Shift snaps the turn to steps of 15°. |
| `move` | `boolean` | `false` | Adds a grip below the box that moves the box and writes the fields on the mark’s `x` and `y` channels. |

Returns / emits: Where a row already has a handle in the middle of a side, such as a port, the grips sit at the corners and keep at least 20 px from every port.

### `ui.custom(mount)`

Builds a part from your own code. `mount(ctx)` builds the part in the layer and may return a function that removes the part.

No JSON form: this is called in JavaScript.

```ts
ui.custom((ctx) => { … return () => { … }; })
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `ctx.chart` | `Chart` | The chart that the layer covers. |
| `ctx.layer` | `HTMLElement` | The layer element. The layer passes the pointer through to the chart, and a control you add takes the pointer by setting its own `pointer-events`. |
| `ctx.place(el, anchor, placement?)` | `→ () => void` | Keeps `el` on an anchor: a point in plot pixels, a scene view, or a function read on each render. `placement` takes `{ at, offset, dx, dy }`, or a function that returns one. An anchor of `null` hides the element. Returns a function that stops placing the element and removes it. |
| `ctx.refresh()` | `void` | Places every element again now, after you change what an element is anchored to. |
| `ctx.button(options)` | `→ HTMLButtonElement` | Builds an icon button from `{ icon, label, tone, onClick }`. `label` sets the button’s accessible name. |
| `ctx.menu(items, at)` | `→ { element, close() }` | Opens a menu at a point in plot pixels. Each row takes the form `{ label, icon, swatch, checked, disabled, tone, onSelect }`, `{ separator: true }` or `{ heading }`. |
| `ctx.icon(icon)` | `→ Element` | Builds an icon element from a name, SVG markup or an element. |
| `ctx.onRender(cb)` | `→ () => void` | Runs `cb` after each frame the chart draws. |
| `ctx.onPointer(cb)` | `→ () => void` | Reports the pointer over the chart as `{ type, point, event }`. `type` takes `"move"`, once per frame, `"leave"`, or `"menu"` for a right-click. Call `event.preventDefault()` on a `"menu"` event to take the right-click from the browser. `point` is in plot pixels. |
| `ctx.drag(el, handlers)` | `→ () => void` | Makes a layer element a drag source, with the handlers `start`, `move`, `end`, `cancel` for Escape, and `click` for a press that never moved. Each handler receives `{ point, dx, dy, event }`. |
| `ctx.capture(handlers)` | `→ () => void` | Takes the chart’s next press for the layer, with the handlers `move`, `press` and `cancel`. The chart’s own gestures stay off until you call the returned function. |

### `theme.ui · authoring.registerIcon(name, path)`

`theme.ui` holds the layer’s tokens, and `authoring.registerIcon` adds an icon name. Elicit.js sets the tokens on the layer as CSS variables named `--elicit-ui-*`.

No JSON form: this is called in JavaScript.

```ts
theme: { ui: { accent: "#7c3aed", size: 26 } }
authoring.registerIcon("star", "M8 2l1.8 3.9 4.2.5-3.1 2.9.8 4.2L8 11.4l-3.7 2.1.8-4.2L2 6.4l4.2-.5z")
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `surface · ink · muted · border` | `colour` | `#ffffff · #1f2937 · #6b7280 · #d5dbe5` | `surface` colours the background of menus and buttons. `ink` colours labels and icons. `muted` colours a heading or an unavailable row. `border` colours edges. |
| `accent · danger` | `colour` | `#2563eb · #dc2626` | `accent` colours hover, focus and the active icon. `danger` colours an action that removes. |
| `shadow` | `colour` | `rgba(15, 23, 42, 0.18)` | The shadow under a menu and a button. |
| `radius · size · gap · fontSize` | `px` | `8 · 22 · 6 · 12` | `radius` rounds a menu’s corner. `size` sets an icon button’s side. `gap` sets the space between a mark and its icons. `fontSize` sets a menu’s text size. |

## Attaching and detaching parts

Make the chart, then attach the parts you want. `ui.contextMenu`, `ui.actions` and `ui.handles` attach to any chart. [`ui.network`](https://elicitjs.github.io/marks/network/ui.md) builds a preset of parts for node-link charts. `ui.custom` builds a part from your own code. A [diagram widget](https://elicitjs.github.io/widgets/diagrams.md) returns its own parts: `ui.attach(chart, widgets.kanban.ui(chart))`.

```js
const chart = Elicit(spec);
const layer = ui.attach(chart, [
  ui.contextMenu(),
  ui.handles(),
]);

// detach() removes the parts. chart.destroy() also
// removes them.
layer.detach();
```

`ui.attach` has no JSON form. A chart built with `compile(json)` takes the same `ui.attach` call.

## Fading parts in and out

Pass `{ motion: true }` as the third argument to fade icons, handles and menus in as they appear. Icons and handles also fade out as they go. `{ motion: { duration } }` sets the length of the fade in milliseconds, and `duration` defaults to `150`. When the reader's system asks for reduced motion, the parts appear and go at once.

```js
ui.attach(chart, [ui.actions(), ui.handles()], {
  motion: true,
});
```

The chart's own feedback fades with `effects.motion`. See [Fade in and out](https://elicitjs.github.io/effects.md#motion).

## What a part can change

A part writes in one of two ways, depending on what changes.

**A row or a link.** Adding or removing a row, connecting, re-pointing a link and dragging each run an edit that the spec declares. Give that edit a `name`, because a part drives only a named edit. A part logs a warning when an edit it needs has no name.

**A value in a row.** A part writes a category, a colour, a width or a position with `chart.set`, so the value needs no edit. When the spec declares a named `set()` edit on that channel, the part runs that edit instead, so the edit's own `constrain` applies.

Both ways run the dataset's constraints and the lock, and Elicit.js records each action as one undo step.

An edit on a mark also answers the pointer. For an edit that only the UI fires, give the edit `gesture: "commit"`, a gesture that no pointer makes:

```js
edits: [
  // Only a menu fires these edits.
  create({
    name: "add",
    gesture: "commit",
  }),
  remove({
    name: "delete",
    gesture: "commit",
  }),
],
```

A part names its edit, so the part skips the edit's `when`, which chooses between pointer gestures.

## Context menu

`ui.contextMenu({ items })` opens a menu when you right-click a mark or empty space. Each entry takes one of four forms:

- `{ edit }` fires a named edit: on the row under the pointer, or at the pointer for an edit that adds a row.
- `{ channel }` lists the values of a mark's channel and checks the row's current value. Choosing a value writes the value to the row.
- `{ edit, channel }` lists the same values over empty space. Choosing a value adds a row at the pointer with that value, as one undo step.
- `{ label, onSelect }` adds a menu row of your own. `onSelect` receives `{ view, point }`. `swatch` draws a colour chip in place of an icon, and `checked: true` ticks the current choice in a set of choices.

Each entry shows only where the entry applies, so one list covers empty space and every mark. `on` limits an entry further: to `"plane"` for empty space, or to the pieces that a [scene query](https://elicitjs.github.io/editing/external-controls.md#reading) matches, such as `{ mark: "note" }`. With no `items`, the menu offers what the spec's named edits allow: Add on empty space, and a value edit's choices and Remove on a row.

The arrow keys move through the menu, Enter or Space chooses an item, and Escape or a press outside the menu closes the menu. The menu opens in the page's top layer, so a box around the chart that scrolls or clips its content leaves the menu whole. Scrolling the page, or a box around the chart, closes the menu.

### Example: A menu on a scatter

On empty space, the menu adds an idea for the team you choose. On a point, the menu sets the point's team or removes the point.

Try: **Right-click** empty space and choose a team to add a point there. **Right-click** a point to change its team or remove it. **Drag** a point to move it.

```javascript
const chart = Elicit({
  width: 460,
  height: 300,
  margins: {
    top: 20,
    right: 20,
    bottom: 40,
    left: 44,
  },
  schema: {
    cost: {
      type: "quantitative",
      domain: [0, 100],
    },
    impact: {
      type: "quantitative",
      domain: [0, 100],
    },
    team: {
      type: "categorical",
      domain: ["Design", "Research", "Build"],
    },
  },
  data: [
    { cost: 22, impact: 70, team: "Design" },
    { cost: 58, impact: 44, team: "Build" },
    { cost: 76, impact: 82, team: "Research" },
  ],
  marks: [
    point({
      id: "idea",
      size: 9,
      edits: [
        // gesture: "commit" is a gesture no pointer
        // makes, so only the menu fires these.
        create({
          name: "add",
          gesture: "commit",
        }),
        remove({
          name: "delete",
          gesture: "commit",
        }),
      ],
      channels: {
        x: {
          field: "cost",
          edit: move({ channels: ["x", "y"] }),
        },
        y: { field: "impact" },
        fill: { field: "team" },
      },
    }),
  ],
  legends: true,
});
mount(chart.dom());

ui.attach(chart, [
  ui.contextMenu({
    items: [
      // On empty space, this entry adds a point of the
      // chosen team at the pointer.
      {
        edit: "add",
        channel: "fill",
        mark: "idea",
        label: "Add an idea for",
      },
      // On a point, the menu lists the point's team and
      // then Remove.
      { channel: "fill", label: "Team" },
      { separator: true },
      { edit: "delete" },
    ],
  }),
]);
```

## Several fields in one menu

Each `{ channel }` entry lists one channel's values, so one menu can set several fields of a row. On this flowchart, `symbol` encodes a step's `kind` as a shape, and `fill` encodes the step's `status` as a colour. The menu lists the values of both channels and checks each current value. The same list holds the entries for empty space and for links, and each entry shows only where the entry applies.

### Example: Setting a step's shape and status on a flowchart

symbol encodes each step's kind, and fill encodes the step's status. One menu sets either field, and Add a step adds a step of the chosen kind at the pointer.

Try: **Right-click** a step to change its kind or status, a link to reverse it, or empty space to add a step. **Drag** from a port to link two steps.

```javascript
const chart = Elicit({
  width: 560,
  height: 400,
  margins: {
    top: 40,
    right: 40,
    bottom: 40,
    left: 40,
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
          // `kind` sets a step's shape, and `status`
          // sets the step's colour.
          kind: {
            type: "categorical",
            domain: [
              "start",
              "process",
              "decision",
              "data",
            ],
          },
          status: {
            type: "categorical",
            domain: [
              "done",
              "in progress",
              "blocked",
              "not started",
            ],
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
        },
      },
    },
  },
  data: {
    steps: [
      {
        id: "a",
        label: "Start",
        kind: "start",
        status: "done",
        x: 4,
        y: 75,
      },
      {
        id: "b",
        label: "Survey",
        kind: "data",
        status: "done",
        x: 30,
        y: 75,
      },
      {
        id: "c",
        label: "Clean",
        kind: "process",
        status: "in progress",
        x: 56,
        y: 75,
      },
      {
        id: "d",
        label: "Enough?",
        kind: "decision",
        status: "not started",
        x: 56,
        y: 22,
      },
      {
        id: "e",
        label: "Recruit",
        kind: "process",
        status: "blocked",
        x: 26,
        y: 22,
      },
      {
        id: "f",
        label: "Report",
        kind: "process",
        status: "not started",
        x: 90,
        y: 22,
      },
    ],
    flows: [
      { source: "a", target: "b" },
      { source: "b", target: "c" },
      { source: "c", target: "d" },
      { source: "d", target: "e" },
      { source: "e", target: "b" },
      { source: "d", target: "f" },
    ],
  },
  marks: [
    link({
      id: "flow",
      stroke: "#94A5B3",
      strokeWidth: 1.5,
      curve: "orthogonal",
      edits: [
        edit.network.rewire({ name: "rewire" }),
        edit.network.reverse({
          name: "reverse",
          gesture: "commit",
        }),
        remove({
          name: "unlink",
          gesture: "commit",
        }),
      ],
    }),
    composite({
      id: "step",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      parts: [
        shape({
          size: 30,
          stroke: "rgba(70, 89, 107, 0.45)",
          // The edits sit on the shape, so the label on
          // top lets the pointer through.
          edits: [
            create({
              name: "add",
              gesture: "commit",
              defaults: {
                label: "New step",
                status: "not started",
              },
            }),
            remove({
              name: "delete",
              gesture: "commit",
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
            symbol: {
              field: "kind",
              // `data` takes a parallelogram path, and
              // the other kinds take named shapes.
              scale: {
                range: [
                  "circle",
                  "square",
                  "diamond",
                  "M -1 1 L -0.6 -1 L 1 -1 L 0.6 1 Z",
                ],
              },
            },
            fill: {
              field: "status",
              scale: {
                range: [
                  "#B9E0AC",
                  "#FBDDA0",
                  "#F5B3AA",
                  "#E3E8EC",
                ],
              },
            },
            ports: {
              value: true,
              edit: edit.network.connect({
                name: "link",
              }),
            },
          },
        }),
        text({
          fill: "#14283A",
          fontSize: 11,
          channels: { text: { field: "label" } },
        }),
      ],
    }),
  ],
  // The legends sit below the plot, so the chart keeps
  // its width.
  legends: {
    symbol: { anchor: "bottom" },
    fill: { anchor: "bottom" },
  },
});
mount(chart.dom());

ui.attach(chart, [
  // `ui.network` draws icons at ports and on links. The
  // menu below replaces the preset's own menu.
  ui.network({ menu: false }),
  ui.contextMenu({
    items: [
      // On empty space, this entry adds a step of the
      // chosen kind at the pointer.
      {
        edit: "add",
        channel: "symbol",
        mark: "step",
        label: "Add a step",
      },
      // On a step, these entries set the step's kind
      // and status.
      { channel: "symbol", label: "Kind" },
      { channel: "fill", label: "Status" },
      { separator: true },
      // On a link, these entries reverse the link or
      // remove the link.
      {
        edit: "reverse",
        label: "Reverse",
        icon: "swap",
      },
      { edit: "unlink", label: "Remove link" },
      { edit: "delete" },
    ],
  }),
]);
```

`ui.network({ menu: false })` leaves out the preset's own menu, so the chart shows only the menu of this example. The preset's port and link icons stay.

## Preset values and rows of your own

A channel with a continuous scale lists no values, so give the entry `values`. A row of your own takes `onSelect`, which receives `{ view, point }`. `view` holds the piece under the pointer, or `null` over empty space. `on` limits a row to empty space or to the pieces that a query matches. Writes inside one `chart.transaction()` undo together.

### Example: Preset values and rows of your own

values lists the hours to choose from on a bar. The other two rows run the page's own code, which writes with set.

Try: **Right-click** a bar to choose its hours or match the average. **Right-click** empty space to set every bar to the average. **Drag** a bar to change its hours.

```javascript
const chart = Elicit({
  width: 460,
  height: 280,
  margins: {
    top: 20,
    right: 20,
    bottom: 40,
    left: 44,
  },
  schema: {
    task: {
      type: "categorical",
      domain: [
        "Reading",
        "Coding",
        "Meetings",
        "Email",
      ],
    },
    hours: {
      type: "quantitative",
      domain: [0, 20],
    },
  },
  data: [
    { task: "Reading", hours: 6 },
    { task: "Coding", hours: 14 },
    { task: "Meetings", hours: 9 },
    { task: "Email", hours: 4 },
  ],
  marks: [
    barY({
      id: "bar",
      channels: {
        x: { field: "task" },
        y: {
          field: "hours",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());

const rows = () => chart.getData();
const mean = () =>
  rows().reduce((sum, d) => sum + d.hours, 0) /
  rows().length;

ui.attach(chart, [
  ui.contextMenu({
    items: [
      // A continuous channel lists no values, so the
      // entry gives `values`.
      {
        channel: "y",
        values: [0, 5, 10, 15, 20],
        label: "Hours",
      },
      { separator: true },
      // This row runs your own code, and `on` shows the
      // row on bars only.
      {
        on: { mark: "bar" },
        label: "Match the average",
        onSelect: ({ view }) =>
          chart.set("hours", Math.round(mean()), {
            index: view.index,
          }),
      },
      // On empty space, this row sets every bar to the
      // average in one undo step.
      {
        on: "plane",
        label: "Even them all out",
        onSelect: () => {
          const m = Math.round(mean());
          const end = chart.transaction();
          rows().forEach((_, index) =>
            chart.set("hours", m, { index }),
          );
          end();
        },
      },
    ],
  }),
]);
```

## Icons beside a mark

`ui.actions({ on, items })` shows icon buttons beside the drawn piece that the pointer comes near. `on` selects the pieces with a [scene query](https://elicitjs.github.io/editing/external-controls.md#reading), such as `{ mark: "note" }`. `reach` sets how near the pointer must come, in pixels, and defaults to `24`. `placement` sets the corner or side of the piece that the icons sit on, and defaults to `"top-right"`.

The icons stay while the pointer travels to them, and for 350 ms after the pointer leaves the piece. The chart highlights the piece as it highlights a hovered mark. A line's icons sit beside the point where the pointer met the line.

The icons also show on the selected row, so a finger or the keyboard can reach them. To select a row, give the mark a `select()` edit and tap the mark, press Enter on the mark when it has focus, or call `chart.select`. With several rows selected, the icons sit on the row with the lowest index. While the pointer is on a piece, the icons move to that piece, and the icons return to the selected row when the pointer leaves. While a button has keyboard focus, the icons keep their place.

An item with `edit` drives that edit on the row. A click edit fires at once. Drag a drag edit from its button, or click the button and then click the chart where the drop goes. Escape cancels the drag. An item with `onClick` runs your own function.

### Example: Move and remove icons on a note

The grip icon drives the note's move edit. The bin icon fires a remove edit with gesture: 'commit', so a click on the note itself removes nothing.

Try: Bring the pointer **near a note** to show its icons. **Drag** the grip, or **click** the grip and then a spot, to move the note. **Click** the bin to remove the note.

```javascript
const chart = Elicit({
  width: 460,
  height: 280,
  margins: {
    top: 24,
    right: 24,
    bottom: 24,
    left: 24,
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
      note: "Come near me for my icons.",
      x: 28,
      y: 66,
    },
    { note: "Drag the grip to move me.", x: 70, y: 34 },
  ],
  marks: [
    sticker({
      id: "note",
      fill: "#EBD6AD",
      stroke: "rgba(70, 89, 107, 0.13)",
      maxWidth: 150,
      edits: [
        remove({
          name: "delete",
          gesture: "commit",
        }),
      ],
      channels: {
        x: {
          field: "x",
          edit: move({
            name: "drag",
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "note" },
      },
    }),
  ],
});
mount(chart.dom());

ui.attach(
  chart,
  [
    ui.actions({
      on: { mark: "note" },
      placement: "top-right",
      items: [
        // The move edit named `drag` follows a drag
        // from the button, or a click on the button and
        // then a click where the note goes.
        { edit: "drag", icon: "grip", label: "Move" },
        // The remove edit named `delete` takes the
        // `commit` gesture, so one click on the bin
        // fires the edit on the note.
        {
          edit: "delete",
          icon: "trash",
          label: "Remove",
          tone: "danger",
        },
      ],
    }),
  ],
  { motion: true },
); // `motion: true` fades the icons in and out.
```

## Handles

`ui.handles({ on })` puts a grip on each side that a mark sizes from a field: left and right where the mark binds `width` to a field, top and bottom where the mark binds `height`. Dragging a grip moves that side and holds the opposite side still. Elicit.js writes the width and the position together as one undo step. Escape during the drag restores the box, and the arrow keys step a focused grip. `on` takes a scene query, as in `ui.actions`: `{ mark: "note" }` names the mark, and `{ mark: "note", index: 0 }` limits the grips to one row.

The size channel requires a continuous scale with a pixel `range`, and the `range` also sets the smallest and largest size.

Where another handle holds the middle of a side, such as a network node's port, the grips move to the corners instead. Each corner grip moves the two sides that meet at the corner, or one side when the mark sizes only one way. A corner grip stays at least 20 px from every port.

The grips show on the row that the pointer is near and on the selected row, as the icons of `ui.actions` do. While a grip has keyboard focus, the grips stay on that grip's row. Press Tab to move to the next grip, and the arrow keys to step the focused grip.

### Example: A note resized from either side

The note binds width to the field w and declares no edit on width, so the grips write the width and the centre with set.

Try: Bring the pointer **near a note** and **drag** a grip on the note's side. The note's text rewraps to the new width.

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
      note: "Drag a grip on my side. The text re-wraps to the width I end up.",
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
      id: "note",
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
          }),
        },
        y: { field: "y" },
        // The `w` field sets the width, so the note has
        // sides to drag. The width channel declares no
        // edit.
        width: {
          field: "w",
          scale: { range: [70, 260] },
        },
        text: { field: "note" },
      },
    }),
  ],
});
mount(chart.dom());

ui.attach(chart, [
  ui.handles({ on: { mark: "note" } }),
]);
```

`rotate: true` adds a grip above the box that turns the box about its centre. The rotate grip writes the field on the mark's `angle` channel, through the `angle` scale when the channel has one. Hold Shift to turn in steps of 15°. `move: true` adds a grip below the box that moves the box and writes its `x` and `y` fields. Both grips turn with the box, and the arrow keys step a focused grip.

### Example: A note turned and moved by its grips

The note binds angle to the field tilt. The grips write the tilt and the position with set, and select() keeps the grips on the note you click.

Try: Bring the pointer **near a note**. **Drag** the grip above the note to turn the note, and the grip below the note to move the note. Hold **Shift** while turning to snap to steps of 15°. **Click** or tap a note to keep its grips, then press **Tab** to reach the grips.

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
    tilt: {
      type: "quantitative",
      domain: [-180, 180],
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
      note: "Turn me with the grip above.",
      tilt: 8,
      x: 30,
      y: 62,
    },
    {
      note: "Move me with the grip below.",
      tilt: -6,
      x: 70,
      y: 34,
    },
  ],
  marks: [
    sticker({
      id: "note",
      fill: "#EBD6AD",
      stroke: "rgba(70, 89, 107, 0.13)",
      maxWidth: 150,
      // A click selects a note, and the selected note
      // keeps its grips.
      edits: [select()],
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        // The `tilt` field sets the angle, in degrees
        // counter-clockwise, so the note has an angle
        // to turn.
        angle: {
          field: "tilt",
          scale: { range: [-180, 180] },
        },
        text: { field: "note" },
      },
    }),
  ],
});
mount(chart.dom());

ui.attach(chart, [
  ui.handles({
    on: { mark: "note" },
    rotate: true,
    move: true,
  }),
]);
```

## A part of your own

`ui.custom(mount)` builds a part from your own code. `mount(ctx)` builds the part's elements and may return a function that removes them. `ctx.chart` holds the chart, which you read through [`scene`, `hit`, `scale` and `edits`](https://elicitjs.github.io/editing/external-controls.md#reading). `ctx.layer` holds the element that every part goes in. The helpers on `ctx` release what they register when the layer detaches:

- `ctx.place(el, anchor, placement)` keeps an element on a point or a drawn piece, on every render.
- `ctx.button(options)`, `ctx.menu(items, at)` and `ctx.icon(icon)` build the layer's own controls.
- `ctx.onPointer(cb)` reports the pointer in plot pixels, and reports a right-click as `"menu"`.
- `ctx.drag(el, handlers)` makes an element a drag source.
- `ctx.capture(handlers)` takes the chart's next press, for a two-step action.

The built-in parts reach the chart only through `ctx` and the chart's public methods, the same ones that `ui.custom` gives you.

### Example: A stepper over the hovered bar

ui.custom builds two buttons that follow the bar under the pointer and write the bar's value with set.

Try: **Move** the pointer over a bar and press **−** or **+**. The bar's value changes by 5. **Drag** a bar to set its value directly.

```javascript
const chart = Elicit({
  width: 440,
  height: 280,
  margins: {
    top: 30,
    right: 20,
    bottom: 40,
    left: 44,
  },
  schema: {
    quarter: {
      type: "categorical",
      domain: ["Q1", "Q2", "Q3", "Q4"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { quarter: "Q1", n: 40 },
    { quarter: "Q2", n: 62 },
    { quarter: "Q3", n: 55 },
    { quarter: "Q4", n: 71 },
  ],
  constraints: [
    clamp({
      field: "n",
      min: 0,
      max: 100,
    }),
  ],
  marks: [
    barY({
      id: "bar",
      channels: {
        x: { field: "quarter" },
        y: {
          field: "n",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());

// `ui.custom` builds a stepper over the bar that the
// pointer is on.
const stepper = ui.custom((ctx) => {
  const { chart } = ctx;
  const box = document.createElement("div");
  box.style.cssText =
    "display:flex;gap:4px;pointer-events:none";
  let row = null;

  const step = (by) => () => {
    if (row == null) return;
    // `set` writes the value without an edit, runs the
    // clamp and records one undo step.
    chart.set("n", chart.getData()[row].n + by, {
      index: row,
    });
  };
  const minus = ctx.button({
    icon: "<svg viewBox='0 0 16 16'><path d='M3 8h10'/></svg>",
    label: "Five fewer",
    onClick: step(-5),
  });
  const plus = ctx.button({
    icon: "plus",
    label: "Five more",
    onClick: step(5),
  });
  box.append(minus, plus);

  // `ctx.place` keeps the box above the bar's top and
  // reads `scene()` again on every render.
  ctx.place(
    box,
    () =>
      row == null
        ? null
        : chart.scene({
            mark: "bar",
            index: row,
          })[0],
    {
      at: "top",
      offset: 6,
    },
  );

  ctx.onPointer((e) => {
    if (e.type === "leave") row = null;
    if (e.type === "move") {
      const view = chart.hit(e.point, { reach: 30 });
      row =
        view && view.mark === "bar" ? view.index : null;
    }
    ctx.refresh();
  });
});

ui.attach(chart, [stepper]);
```

## Theme, icons and CSS

The layer takes its colours and sizes from `theme.ui`: `surface`, `ink`, `muted`, `border`, `accent`, `danger`, `shadow`, `radius`, `size`, `gap` and `fontSize`. Set these tokens in [`spec.theme`](https://elicitjs.github.io/theming.md), as you set any other token.

```js
Elicit({
  ...spec,
  theme: {
    ui: {
      accent: "#7c3aed",
      size: 26,
    },
  },
});
```

Elicit.js sets the tokens as CSS variables on the layer, such as `--elicit-ui-accent` and `--elicit-ui-size`. Every control carries a class: `elicit-ui-button`, `elicit-ui-menu`, `elicit-ui-item` or `elicit-ui-handle`. Override a variable or a class from your own stylesheet.

An `icon` takes a built-in name, SVG markup or an element. The built-in names are `plus`, `minus`, `link`, `unlink`, `trash`, `swap`, `palette`, `grip`, `check`, `rotate`, `move`, `union`, `intersect` and `difference`. `authoring.registerIcon(name, path)` adds a name, from SVG path data on a 16 × 16 grid.
