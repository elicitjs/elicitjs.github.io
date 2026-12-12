# Getting started

> Source: https://elicitjs.github.io/start/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

Install Elicit.js, build an elicitation interface with `Elicit(spec)`, make it editable by putting an `edit` on a channel, and read the answer back through `onChange`. Every example on these pages runs the code beside it.

## Install

Elicit.js is ESM-only. Use it with a bundler (Vite, webpack, Next) or an import map.

```bash
npm install elicitjs
```

`d3` v7 is a peer dependency. npm 7+ and pnpm 8+ install it for you; on Yarn, add it yourself with `yarn add elicitjs d3`.

```javascript
export const Elicit = globalThis.__llms.comp("Elicit");
export const plot = globalThis.__llms.comp("plot");
export const edit = globalThis.__llms.comp("edit");
export const constraints = globalThis.__llms.comp("constraints");
```

Types ship with the package, so TypeScript needs no separate `@types` install. `elicitjs/dist` is a prebuilt single-file bundle if you would rather not bundle the source.

For a plain HTML page, map both names in an import map:

```html
<script type="importmap">
  {
    "imports": {
      "d3": "https://cdn.jsdelivr.net/npm/d3@7/+esm",
      "elicitjs": "https://cdn.jsdelivr.net/npm/elicitjs@alpha/dist/elicit.js"
    }
  }
</script>
<script type="module">
  import { Elicit, plot, edit } from "elicitjs";
</script>
```

## Built through a spec

An elicitation interface is built through a declarative spec. `Elicit(spec)` takes one object and returns a chart. Append `chart.dom()` to the page. A spec has three main keys:

- `data` — the rows of the dataset. Every mark is a view over them.
- `schema` — each field's **type** and **domain**. Scales are derived from this, so no mark declares one.
- `marks` — how the rows are drawn.

Only `schema` is required. Leave out `data` to start from an empty chart. To draw one dataset in several charts, see [Datasets & linked charts](https://elicitjs.github.io/dataset.md).

### Example: A static bar chart

A complete spec: data, schema and one mark. Nothing here is editable yet.

```javascript
const chart = Elicit({
  width: 380, height: 240,
  margins: { top: 16, right: 16, bottom: 28, left: 40 },
  // The DATA — one dataset, and every mark is a view over it.
  data: [
    { cat: "A", n: 30 }, { cat: "B", n: 55 },
    { cat: "C", n: 22 }, { cat: "D", n: 44 },
  ],
  // The SCHEMA — what each field IS. Every scale is derived from this.
  schema: {
    cat: ["A", "B", "C", "D"],
    n:   [0, 60],
  },
  // The MARKS — how the rows are drawn.
  marks: [
    barY({
      fill: "#50AEB7",
      channels: { x: "cat", y: "n" },
    }),
  ],
});
mount(chart.dom());
```

A mark names its columns in `channels`. `x: "cat"` means `x: { field: "cat" }`. It places each bar along the x axis by category. The schema declares `cat` as `categorical` and a bar needs an interval, so that resolves to a band scale.

## Reading the examples

The examples on this site name each mark, element, constraint and universal edit bare: `barY(...)`, `axisX(...)`, `clamp(...)`, `move()`. In your code they are members of the namespaces you import. Destructure them to write the same short form:

```javascript
export const Elicit = globalThis.__llms.comp("Elicit");
export const plot = globalThis.__llms.comp("plot");
export const elements = globalThis.__llms.comp("elements");
export const edit = globalThis.__llms.comp("edit");
export const constraints = globalThis.__llms.comp("constraints");

const { barY } = plot;
const { axisX } = elements;
const { clamp } = constraints;
const { move, when } = edit;
```

Scoped edits, guides, layouts, looks and widgets keep their namespace in the examples, as in `edit.line.draw()`, `guides.rule()` and `widgets.likert()`.

`mount(node)` is the docs page's helper: it places the node beside the code. In your page, write `parent.append(chart.dom())`.

## Make it editable

An edit is the inverse of encoding. A channel encodes data to pixels through a scale. An `edit` on that channel maps a gesture back through the same scale, and writes the column the channel names.

### Example: The same chart, now editable

`edit: move()` on the y channel. Dragging a bar inverts the y scale and writes `n`.

Try: **Drag** any bar up or down.

```javascript
const chart = Elicit({
  width: 380, height: 240,
  margins: { top: 16, right: 16, bottom: 28, left: 40 },
  data: [
    { cat: "A", n: 30 }, { cat: "B", n: 55 },
    { cat: "C", n: 22 }, { cat: "D", n: 44 },
  ],
  schema: {
    cat: ["A", "B", "C", "D"],
    n:   [0, 60],
  },
  marks: [
    barY({
      fill: "#50AEB7",
      channels: {
        x: "cat",
        // `move()` inverts the y scale, so a drag writes `n`.
        y: { field: "n", edit: move() },
      },
    }),
  ],
});
mount(chart.dom());
```

To add the edit, expand `y: "n"` to `y: { field: "n", edit: move() }`. You can keep `x` in its short form.

`move()` is one of the universal edits, which work on any mark. Others create and delete rows, draw a path, turn a needle, pick a category from a legend, or rewrite a scale's domain. See [Editing](https://elicitjs.github.io/editing.md) for the vocabulary, or the [API index](https://elicitjs.github.io/api.md) for every name.

## Read the answer back

Three ways to get the elicited data:

- `onChange(data)` fires after every committed edit, with the whole dataset.
- `chart.getData()` returns it on demand.
- `chart.on("change", cb)` subscribes a listener to the same commits.

### Example: Reading the elicited data

`onChange` writes the current values under the chart.

Try: **Drag** a bar — the numbers below follow.

```javascript
const chart = Elicit({
  width: 380, height: 240,
  margins: { top: 16, right: 16, bottom: 28, left: 40 },
  data: [
    { cat: "A", n: 30 }, { cat: "B", n: 55 },
    { cat: "C", n: 22 }, { cat: "D", n: 44 },
  ],
  schema: {
    cat: ["A", "B", "C", "D"],
    n:   [0, 60],
  },
  // Fires after every committed edit, with the whole dataset.
  onChange: (data) => {
    readout.textContent = data.map((d) => `${d.cat}: ${Math.round(d.n)}`).join("   ");
  },
  marks: [
    barY({
      fill: "#50AEB7",
      channels: { x: "cat", y: { field: "n", edit: move() } },
    }),
  ],
});

const readout = document.createElement("pre");
readout.style.cssText = "font-size:12px;margin:8px 0 0;color:#6F8294";
readout.textContent = chart.getData().map((d) => `${d.cat}: ${d.n}`).join("   ");

mount(chart.dom());
mount(readout);
```

Use `getSchema()` to read the current domains and `setData()` to reset the rows. [Group writes](https://elicitjs.github.io/editing/history.md#transactions) with `transaction(run)` so one `undo()` or `redo()` covers them all. See [dataset and chart events](https://elicitjs.github.io/dataset.md#shared) for listener arguments. Call `destroy()` when you unmount it in a framework, to release its resize observer and pointer handlers.

## Constrain what can be said

A constraint is a rule over the dataset. It applies to every edit and every mark, so declare it once in `constraints: [...]` on the spec.

### Example: Four bars that always sum to 100

`clamp` keeps values non-negative. `maintainSum` with `strategy: "redistribute"` holds the bar you drag and adjusts the others so the total stays 100.

Try: **Drag** a bar — the others compensate.

```javascript
const chart = Elicit({
  width: 380, height: 240,
  margins: { top: 16, right: 16, bottom: 28, left: 40 },
  data: [
    { cat: "A", n: 25 }, { cat: "B", n: 25 },
    { cat: "C", n: 25 }, { cat: "D", n: 25 },
  ],
  schema: {
    cat: ["A", "B", "C", "D"],
    n:   [0, 100],
  },
  // A rule about the DATA, not about any one mark. It holds for every edit.
  constraints: [
    clamp({ min: 0 }),
    maintainSum({ total: 100, strategy: "redistribute" }),
  ],
  marks: [
    barY({
      fill: "#50AEB7",
      channels: { x: "cat", y: { field: "n", edit: move() } },
    }),
  ],
});
mount(chart.dom());
```

A constraint can reject a proposed change, or repair it by returning corrected rows. See [Constraints](https://elicitjs.github.io/constraints.md) for the full set.

## Widgets

Common survey instruments are one call each. Each returns a spec you pass to `Elicit`, so you can start from a widget and edit its spec.

```javascript
export const Elicit = globalThis.__llms.comp("Elicit");
export const widgets = globalThis.__llms.comp("widgets");

const chart = Elicit(widgets.likert({
  question: "How confident are you?",
  options: ["Not at all", "Slightly", "Moderately", "Very", "Extremely"],
}));
document.body.append(chart.dom());
```

`likert`, `multipleChoice`, `slider`, `matrix`, `lineCone`, `ranking`, `allocation`, `probabilityTokens`, `interval`, `histogram`, `region`, `thermometer` and `labeledValue` are documented on [Widgets](https://elicitjs.github.io/widgets.md), and `kanban`, `flowchart` and `dataModel` on [Diagrams](https://elicitjs.github.io/widgets/diagrams.md).

## API reference

### `Elicit(spec)`

The entry point: `import { Elicit } from "elicitjs"`. Builds a dataset and one chart over it from one spec, and returns the **chart**. Append `chart.dom()` to the page. The spec takes the dataset keys and the chart keys below. For several charts over one dataset, call `Elicit.dataset` and `ds.chart` instead — see [Datasets & linked charts](https://elicitjs.github.io/dataset.md).

JSON keyword: `spec`

```ts
Elicit({ schema, data?, marks, width?, height?, … }) → Chart
parent.append(chart.dom())
Elicit.dataset({ schema, data?, … }).chart({ marks, … })   // the same thing, in two calls
```

Returns / emits: A **Chart**, which also carries the dataset’s methods. The dataset deep-copies `data` and owns it; marks re-derive from the committed rows on every render.

### `Dataset keys`

What `Elicit.dataset(spec)` reads, and the part of an `Elicit(spec)` spec that describes the data. Every chart over the dataset shares these.

JSON keyword: `spec`

```ts
Elicit.dataset({ schema, data?, constraints?, lock?, context?, onChange? }) → Dataset
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `SchemaInput` | `required` | Field → measurement type / domain / default. Owns every field’s data type and **domain** — marks never declare one. See [Data schema](https://elicitjs.github.io/schema.md). |
| `data` | `Datum[] \| Record<string, Datum[]>` | `[]` | Pass an array for the primary table or key the seed rows by table name. Every mark in every chart is a *view* over them. May be empty when `create` will mint rows from the schema. |
| `constraints` | `Constraint[]` | `[]` | Dataset invariants that gate or repair every edit, from every chart. The only place they go. See [Constraints](https://elicitjs.github.io/constraints.md). |
| `lock` | `LockSpec` |   | Read-only rows. See [Locked rows](https://elicitjs.github.io/editing/existence.md#seed). |
| `context` | `ContextSpec` |   | Reference rows: drawn, read-only, and left out of `getData()`. See [Context rows](https://elicitjs.github.io/editing/existence.md#context). |
| `onChange` | `(data) => void` |   | Called with the committed data once per commit, whichever chart made it. Hover previews never fire it. |

### `Chart keys`

What `ds.chart(spec)` reads: how one chart draws and edits the dataset. Each chart over a dataset has its own.

JSON keyword: `spec`

```ts
ds.chart({ marks, width?, height?, … }) → Chart
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `marks` | `Mark[]` | `[]` | The marks — `bar(...)`, `point(...)`, `composite(...)`, … drawn in array order (later marks on top). Auto-axes and edit guides keep their own layers behind / in front of marks. |
| `elements` | `ChartElement[]` | `[]` | Scale chrome — [axis](https://elicitjs.github.io/marks/axes.md), grid, [legend](https://elicitjs.github.io/marks/legend.md), [axisRadial](https://elicitjs.github.io/marks/axis-radial.md). Drawn alongside `marks`; the split only separates chrome from data in your own source. |
| `scales` | `Record<channel, ScaleSpec>` | `derived` | Chart-level scale overrides keyed by channel (`x`, `y`, `fill`, …). Domains stay on the schema. See [Scales & channels](https://elicitjs.github.io/scales.md). |
| `width / height` | `number` | `600 / 400` | Outer pixel size of the chart. |
| `margins` | `{top,right,bottom,left}` | `{20,20,30,40}` | Inset around the inner plot (leaves room for axes). |
| `responsive` | `'fixed' \| 'scale' \| 'reflow' \| true` | `'fixed'` | Sizing mode — see [Responsive sizing](https://elicitjs.github.io/sizing.md). |
| `motion` | `false \| { duration }` | `{ duration: 220 }` | Eased drawing. A hierarchy's layout, and every mark with `motion: true`, glides to its new place over `duration` ms. Effects fade over the same time (see [Effects](https://elicitjs.github.io/effects.md#motion)). `false` draws every change at once. Off when the reader's system asks for reduced motion. See [Hierarchy](https://elicitjs.github.io/marks/hierarchy/editing.md#gestures) and [Ranking](https://elicitjs.github.io/widgets.md#ranking). |
| `looks` | `Look[]` | `none` | Experimental. How the finished chart is drawn: by hand, or through a shader. See [Looks](https://elicitjs.github.io/looks.md). |
| `layout` | `LayoutSpec[]` | `none` | Spatial layouts. Each settles the marks in pixels after an edit and writes the result back to the rows. See [Layout](https://elicitjs.github.io/layout.md). |
| `clip` | `boolean \| { padding }` | `on with edit.view.zoom or edit.view.pan` | Confine the marks to the plot rect, so a zoomed mark stops at the axes. `padding` grows the rect by that many pixels. See [Clip to the plot](https://elicitjs.github.io/editing/axis.md#clip). |
| `focusOutline` | `boolean` | `false` | Browser focus ring on editable marks. Off by default — Tab / arrow keys still work. See [Keyboard nudging](https://elicitjs.github.io/editing/gestures.md#keyboard). |
| `axes` | `object \| false` | `auto` | Global axis convenience — desugars into axis/grid marks; `false` drops them. |
| `view` | `{ edits }` |   | Edits on the view itself: `edit.view.zoom()` and `edit.view.pan()`. See [Zoom & pan](https://elicitjs.github.io/editing/axis.md#wheel). |
| `guides` | `Guide[]` | `[]` | Non-interactive annotations rebuilt every render. |
| `effects` | `object` | `defaults` | Feedback for interaction state: `hovered`, `selected`, `target` and `grabbed`. See [Hover & selection effects](https://elicitjs.github.io/effects.md). |
| `legends` | `boolean \| object` | `none` | `true` draws one legend per bound non-positional scale; an object configures or suppresses each. Off by default, unlike `axes`, because a legend reserves layout space. See [Legend](https://elicitjs.github.io/marks/legend.md). |
| `title / subtitle / caption` | `string` |   | Text above the plot (title, then subtitle) and below it (caption). Like a legend, they reserve layout space, so the chart keeps its declared size and the plot shrinks. Styled by the theme’s `title` / `subtitle` / `caption` tokens. See [Theming](https://elicitjs.github.io/theming.md#titles). |
| `theme` | `object \| string` | `the app default` | Per-chart theme, over whatever `setTheme()` set. See [Theming](https://elicitjs.github.io/theming.md). |
| `projection` | `string \| object` |   | Turns the plane into a map; auto-axes go off when it is set. See [Geo](https://elicitjs.github.io/marks/geo.md). |
| `stage / stageLabels` | `number / string[]` | `0 / []` | The stage a multi-step elicitation starts on, and the caption for each. See [Stages](https://elicitjs.github.io/editing/probe.md#basics). |
| `overflow` | `'hidden' \| 'visible'` | `'hidden'` | Whether marks are clipped to the plot viewport. 'visible' lets a radial or gauge label sit in the margin band. |
| `renderer` | `'svg' \| 'canvas' \| Renderer` | `'svg'` | Draws the scene and reports gestures. `'svg'` draws SVG; `'canvas'` draws to a canvas. A JSON spec takes the same names. A renderer instance of your own works too. See [Renderers](https://elicitjs.github.io/renderers.md). |

### `The dataset`

What `Elicit.dataset` returns. It reads and writes the data from outside any chart, and every chart over it redraws on a change. A chart carries the same methods, so `chart.getData()` is `chart.dataset.getData()`.

No JSON form: this is called in JavaScript.

```ts
ds.chart(spec) → Chart
ds.getData() → DatasetData
ds.getSchema() → SchemaOutput
ds.setData(data) → void
ds.setDomain(field, domain, { table? }) → boolean
ds.set(field, value, { index?, table? }) → boolean
ds.on("change" | "select" | "hover", cb) → () => void
ds.undo() · ds.redo() · ds.canUndo() · ds.canRedo()
ds.transaction(run) → void
ds.transaction() → () => void
ds.hover(row) · ds.getHover()
ds.select(i) · selectWhere · toggleSelection · selectAll · clearSelection
ds.getSelection() · ds.getSelectionAll()
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `chart(spec)` | `→ Chart` | A chart over this dataset. Make as many as you need. See [Datasets & linked charts](https://elicitjs.github.io/dataset.md). |
| `getData()` | `→ DatasetData` | A deep copy of the answer, excluding context rows. A bare schema or a single table named `data` returns an array. Networks and renamed tables return arrays keyed by table name. |
| `getSchema()` | `→ SchemaOutput` | A deep copy of the schema with short field definitions expanded into objects, including any domain an [editable axis](https://elicitjs.github.io/editing/axis.md) reshaped. Your original `spec.schema` is never mutated. |
| `setData(data)` | `void` | Replace the rows and redraw every chart. An existing selection clears and fires `select`. Bypasses constraints — it is a trusted seed or reset, not an edit — and clears the [undo history](https://elicitjs.github.io/editing/history.md) for the same reason. |
| `setDomain(field, domain)` | `→ boolean` | Set a field’s domain, for a zoom button or a reset. An unchanged domain returns `false` without an undo step. One undo step; `null` restores the declared domain. A temporal end may be an ISO string, and `null` at an end means no limit on that side. Every chart shares the domain. See [Zoom & pan](https://elicitjs.github.io/editing/axis.md#set-domain). |
| `set(field, value, options?)` | `→ boolean` | Write one cell from outside any chart. Runs the dataset’s constraints and the lock; one undo step. See [Write from outside a chart](https://elicitjs.github.io/dataset.md#set). |
| `on(type, cb)` | `→ unsubscribe` | `change` fires once per commit with the new data; `select` fires when the [selection](https://elicitjs.github.io/editing/selection.md) moves; `hover` fires when the [linked hover](https://elicitjs.github.io/dataset.md#hover) moves. Returns a function that removes the listener. |
| `undo() / redo()` | `→ boolean` | Step one **gesture**, whichever chart it happened in, and report whether they moved. See [History & undo](https://elicitjs.github.io/editing/history.md). |
| `transaction(run) / transaction()` | `→ void / () => void` | Group writes in one undo step. Pass a synchronous callback or call the returned closer yourself. See [Several writes, one undo step](https://elicitjs.github.io/editing/external-controls.md#transaction). |
| `hover(row) / getHover()` | `→ boolean / RowRef \| null` | Set and read the hovered row, which every chart with a linked hover shows. A row of the primary table is its index, another table's row is `{ table, index }`. `hover(null)` clears it. See [Linked hover](https://elicitjs.github.io/dataset.md#hover). |
| `select(i) / selectWhere / toggleSelection / selectAll / clearSelection` | `→ boolean` | Select by row reference, field value or predicate. Pass `{ all: true }` to `selectWhere` for every match. Every chart shows the selection. See [Selection](https://elicitjs.github.io/editing/selection.md). |
| `getSelection() / getSelectionAll()` | `→ RowRef \| null / RowRef[]` | The first selected row or null, and the full list of selected rows. A row of the primary table is its index; a row of another table is { table, index }. |

Returns / emits: `change` is the seam to the rest of your app: a survey posts `getData()` on submit, a live app writes it through on every commit.

### `The chart`

What `Elicit` and `ds.chart` return: a plain object, not a DOM node. `dom()` is the node to append. It carries every dataset method above, plus its own.

No JSON form: this is called in JavaScript.

```ts
chart.dom() → HTMLDivElement
chart.dataset → Dataset
chart.on("change" | "select" | "hover" | "stage" | "render" | "destroy", cb) → () => void
chart.getStage() · chart.setStage(i) · chart.nextStage() · chart.getStageLabel()
chart.control(name, target?) → EditControl
chart.scene(query?) · chart.hit(point) · chart.scale(channel) · chart.edits(query?)
chart.metrics() · chart.toInner(point) · chart.toClient(point)
chart.theme → Theme
chart.emit(event) → void
chart.destroy() → void
chart.destroyed → boolean
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `dom()` | `→ HTMLDivElement` |   | The chart's container. Append it where you like; it is the same node on every call. |
| `dataset` | `Dataset` |   | The dataset this chart reads and writes. For `Elicit(spec)`, the one built from the same spec. |
| `on("stage" \| "render" \| "destroy", cb)` | `→ unsubscribe` |   | `stage` fires when this chart’s [stage](https://elicitjs.github.io/editing/probe.md#basics) changes. `render` fires after every frame the chart draws, and `destroy` once when `destroy()` is called. `change`, `select` and `hover` are the dataset’s. |
| `getStage() / setStage(i) / nextStage() / getStageLabel()` | `→ number \| string \| void` |   | Read and drive a multi-step elicitation from outside. Stages are per chart. See [Stages](https://elicitjs.github.io/editing/probe.md#basics). |
| `control(name, target?)` | `→ EditControl` |   | Replay a gesture on this chart through a named edit (a slider, a picker). Same dispatch as the pointer — constraints, undo, and `change` all run. `target` is a row index (default `0`), or `{ index, channel, side }` to name [one handle of a row](https://elicitjs.github.io/editing/external-controls.md#targets). See [External controls](https://elicitjs.github.io/editing/external-controls.md). |
| `scene() / hit() / scale() / edits()` | `→ views` |   | Read what the chart draws: the drawn pieces, the piece at a point, a channel’s scale, and the edits that can run now. Every value is a copy. See [Reading the chart](https://elicitjs.github.io/editing/external-controls.md#reading). |
| `metrics() / toInner(point) / toClient(point)` | `→ ChartMetrics / Point` |   | The chart’s size and margins, and the conversion between viewport pixels (`clientX`, `clientY`) and plot pixels. |
| `theme` | `Theme` |   | A copy of the chart’s resolved theme: the defaults, then `setTheme()`, then `spec.theme`. |
| `emit(event)` | `void` |   | Low-level: inject a renderer-shaped gesture event (inner pixels). Prefer `control` unless you already hold pixels. |
| `destroy()` | `void` |   | Detach the chart from its dataset and stop its observers. Call it when you unmount the chart — a resize-observing chart outlives its node otherwise. Subscriptions through chart.on end. Dataset methods on the chart still work and can change other views. |
| `destroyed` | `boolean` | `false` | True once destroy() has run. Read-only. |

## Where to go next

- [**Core concepts** Schema, channels, scales, and the encode/edit duality](https://elicitjs.github.io/concepts.md)
- [**API index** Every name in the grammar, searchable](https://elicitjs.github.io/api.md)
- [**Marks** The drawing vocabulary, one page per mark](https://elicitjs.github.io/marks/bar.md)
- [**Editing** Gestures, handles, and multi-step stages](https://elicitjs.github.io/editing.md)
- [**Widgets** Ready-made survey instruments](https://elicitjs.github.io/widgets.md)
- [**Playground** Compose a chart from menus and read the code](https://elicitjs.github.io/playground/)
