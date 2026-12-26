# Getting started

> Source: https://elicitjs.github.io/start/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`Elicit(spec)` builds an elicitation chart from one spec object. An `edit` on a channel turns a drag into a new value in the row, and `onChange` receives the dataset after each commit. Each example on these pages runs the code shown beside the chart.

## Install

Elicit.js ships as ES modules only. Load the package through a bundler, such as Vite, webpack or Next.js, or through an import map.

```bash
npm install elicitjs
```

Elicit.js declares `d3` v7 as a peer dependency. npm 7+ and pnpm 8+ install `d3` along with `elicitjs`. On Yarn, install both packages: `yarn add elicitjs d3`.

```javascript
import {
  Elicit,
  plot,
  edit,
  constraints,
} from "elicitjs";
```

The package includes its TypeScript types, so TypeScript needs no `@types` package. `elicitjs/dist` serves a prebuilt single-file bundle, which imports `d3` as a separate module.

For a plain HTML page, map both `d3` and `elicitjs` in an import map:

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

## The spec

`Elicit(spec)` takes one spec object and returns a chart. Append `chart.dom()` to the page. The spec has three main keys:

- `data` holds the rows of the dataset. A mark draws the rows as shapes: one bar or dot per row, or one line per series.
- `schema` declares each field's data **type** and **domain**. Every scale takes its domain from the schema, so marks declare no domain.
- `marks` lists the marks that draw the rows.

`schema` is the only required key. Without `data`, the chart starts with no rows. To draw one dataset in several charts, see [Datasets & linked charts](https://elicitjs.github.io/dataset.md).

### Example: A static bar chart

The spec sets data, schema and one barY mark. The mark draws a bar for each of the four rows, and the next example makes the bars draggable.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 40,
  },
  // The rows of the dataset.
  data: [
    { cat: "A", n: 30 },
    { cat: "B", n: 55 },
    { cat: "C", n: 22 },
    { cat: "D", n: 44 },
  ],
  // The schema declares each field's data type and
  // domain: `cat` is categorical, and `n` is
  // quantitative from 0 to 60.
  schema: {
    cat: ["A", "B", "C", "D"],
    n: [0, 60],
  },
  // `barY` draws a bar for each row.
  marks: [
    barY({
      fill: "#50AEB7",
      channels: {
        x: "cat",
        y: "n",
      },
    }),
  ],
});
mount(chart.dom());
```

A mark names the fields it draws in `channels`. `x: "cat"` is shorthand for `x: { field: "cat" }`, and places each bar along the x axis by category. The schema's array of strings declares `cat` categorical, so the bar draws `cat` on a `band` scale, with one slot of equal width per category.

## Names in the examples

The examples on this site call marks, elements, constraints, universal edits and `when` by their bare names: `barY(...)`, `axisX(...)`, `clamp(...)`, `move()`. The package exports each of these names as a member of a namespace: `plot`, `elements`, `constraints` or `edit`. Destructure the namespaces to write the same short names:

```javascript
import {
  Elicit,
  plot,
  elements,
  edit,
  constraints,
} from "elicitjs";

const { barY } = plot;
const { axisX } = elements;
const { clamp } = constraints;
const { move, when } = edit;
```

The examples keep the namespace on scoped edits, guides, layouts, looks and widgets: `edit.line.draw()`, `guides.rule()`, `widgets.likert()`.

`mount(node)` appends a node to the docs page, beside the code. In your page, write `parent.append(chart.dom())`.

## Edits

A channel encodes a field through a scale. An `edit` on the channel converts a gesture back through the same scale into a new value, and writes the value to the field the channel names.

### Example: The bar chart with a move edit

edit: move() sits on the y channel. A drag converts the pointer's y position through the y scale into a new value of n.

Try: **Drag** a bar up or down. The bar's height follows the pointer, and n takes the new value.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 40,
  },
  data: [
    { cat: "A", n: 30 },
    { cat: "B", n: 55 },
    { cat: "C", n: 22 },
    { cat: "D", n: 44 },
  ],
  schema: {
    cat: ["A", "B", "C", "D"],
    n: [0, 60],
  },
  marks: [
    barY({
      fill: "#50AEB7",
      channels: {
        x: "cat",
        // `move()` turns a drag on y into a new `n`.
        y: {
          field: "n",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

To add the edit, expand `y: "n"` to `y: { field: "n", edit: move() }`. `x` keeps its short form.

`move()` belongs to the universal edits, which apply to any mark that draws the channels they govern. Other edits create and delete rows, draw a path, turn a needle, pick a category from a legend or set a scale's domain. [Editing](https://elicitjs.github.io/editing.md) lists the edits, and the [API index](https://elicitjs.github.io/api.md) lists every exported name.

## Reading the answer

Elicit.js returns the elicited data in three ways:

- `onChange(data)` on the spec receives the whole dataset after every commit: an edit, `set()`, `setDomain()`, `undo()` or `redo()`.
- `chart.getData()` returns a deep copy of the dataset when called.
- `chart.on("change", cb)` adds a listener, which receives the same data as `onChange` after the same commits.

### Example: Reading the elicited data

onChange writes each bar's value of n into the text under the chart.

Try: **Drag** a bar. The value of n under the chart follows the drag.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 40,
  },
  data: [
    { cat: "A", n: 30 },
    { cat: "B", n: 55 },
    { cat: "C", n: 22 },
    { cat: "D", n: 44 },
  ],
  schema: {
    cat: ["A", "B", "C", "D"],
    n: [0, 60],
  },
  // `onChange` receives the whole dataset after every
  // commit.
  onChange: (data) => {
    readout.textContent = data
      .map((d) => `${d.cat}: ${Math.round(d.n)}`)
      .join("   ");
  },
  marks: [
    barY({
      fill: "#50AEB7",
      channels: {
        x: "cat",
        y: {
          field: "n",
          edit: move(),
        },
      },
    }),
  ],
});

const readout = document.createElement("pre");
readout.style.cssText = "font-size:12px;margin:8px 0 0";
readout.textContent = chart
  .getData()
  .map((d) => `${d.cat}: ${d.n}`)
  .join("   ");

mount(chart.dom());
mount(readout);
```

`getSchema()` returns the current domains, and `setData()` replaces the rows. `transaction(run)` [groups writes](https://elicitjs.github.io/editing/history.md#transactions) into one undo step, so one `undo()` or `redo()` reverts or reapplies every write in the group. [What each chart keeps](https://elicitjs.github.io/dataset.md#shared) lists the arguments of each listener. When a framework unmounts the chart, call `destroy()`. `destroy()` detaches the chart from its dataset, stops its resize observer and removes its pointer listeners.

## Constraints

A **constraint** checks each proposed change to the dataset, and rejects the change or returns corrected rows. Declare constraints once, in `constraints: [...]` on the spec. Every edit on every mark passes through them.

### Example: Four bars that sum to 100

clamp({ min: 0 }) holds each n between 0 and the domain maximum, 100. maintainSum with strategy: "redistribute" keeps the dragged bar's value and rescales the other bars so the total stays 100.

Try: **Drag** a bar. The other three bars rescale, and the four values still sum to 100.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 40,
  },
  data: [
    { cat: "A", n: 25 },
    { cat: "B", n: 25 },
    { cat: "C", n: 25 },
    { cat: "D", n: 25 },
  ],
  schema: {
    cat: ["A", "B", "C", "D"],
    n: [0, 100],
  },
  // Constraints check every edit, from any mark.
  constraints: [
    clamp({ min: 0 }),
    maintainSum({
      total: 100,
      strategy: "redistribute",
    }),
  ],
  marks: [
    barY({
      fill: "#50AEB7",
      channels: {
        x: "cat",
        y: {
          field: "n",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

[Constraints](https://elicitjs.github.io/constraints.md) lists every constraint.

## Widgets

Each function in `widgets` returns the spec of one survey instrument. Pass the spec to `Elicit`, or change the spec's keys first.

```javascript
import { Elicit, widgets } from "elicitjs";

const chart = Elicit(
  widgets.likert({
    question: "How confident are you?",
    options: [
      "Not at all",
      "Slightly",
      "Moderately",
      "Very",
      "Extremely",
    ],
  }),
);
document.body.append(chart.dom());
```

[Widgets](https://elicitjs.github.io/widgets.md) documents `likert`, `multipleChoice`, `slider`, `matrix`, `lineCone`, `ranking`, `allocation`, `probabilityTokens`, `interval`, `histogram`, `region`, `thermometer` and `labeledValue`. [Diagrams](https://elicitjs.github.io/widgets/diagrams.md) documents `kanban`, `flowchart`, `dataModel`, `conceptMap`, `causalMap`, `decisionTree`, `cardSort`, `whiteboard`, `stateMachine`, `architecture`, `swimlanes`, `classDiagram`, `sequence` and `phases`.

## API reference

### `Elicit(spec)`

Import with `import { Elicit } from "elicitjs"`. `Elicit` builds a dataset and one chart over the dataset from one spec, and returns the **chart**. Append `chart.dom()` to the page. The spec takes the dataset keys and the chart keys below. For several charts over one dataset, call `Elicit.charts` for one spec or `Elicit.dataset` and `ds.chart` programmatically. See [Datasets & linked charts](https://elicitjs.github.io/dataset.md).

JSON keyword: `spec`

```ts
Elicit({ schema, data?, marks, width?, height?, … }) → Chart
parent.append(chart.dom())
Elicit.dataset({ schema, data?, … }).chart({ marks, … })   // the same thing, in two calls
```

Returns / emits: A **Chart**, which also carries the dataset’s methods. The dataset keeps a deep copy of `data`. Marks re-derive from the committed rows on every render.

### `Dataset keys`

The keys `Elicit.dataset(spec)` reads: the part of an `Elicit(spec)` spec that describes the data. Every chart over the dataset shares these keys.

JSON keyword: `spec`

```ts
Elicit.dataset({ schema, data?, constraints?, lock?, context?, onChange? }) → Dataset
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `schema` | `SchemaInput` | `required` | Declares each field’s data type, **domain** and default value. Every scale takes its domain from the schema, so marks declare no domain. See [Data schema](https://elicitjs.github.io/schema.md). |
| `data` | `Datum[] \| Record<string, Datum[]>` | `[]` | The seed rows: an array for the primary table, or arrays keyed by table name. Every mark in every chart draws from these rows. Leave `data` empty when `create` mints rows from the schema. |
| `constraints` | `Constraint[]` | `[]` | Rules that check every edit, from every chart, and reject the edit or repair the rows. Declare constraints here and nowhere else. See [Constraints](https://elicitjs.github.io/constraints.md). |
| `lock` | `LockSpec` |   | Rows that no gesture and no `set()` can change or delete. See [Locked rows](https://elicitjs.github.io/editing/existence.md#seed). |
| `context` | `ContextSpec` |   | Reference rows. Every mark over the table draws context rows, the lock holds them fixed, and `getData()` leaves them out. See [Context rows](https://elicitjs.github.io/editing/existence.md#context). |
| `onChange` | `(data) => void` |   | Called with the committed data once per commit, from whichever chart made the commit. A hover preview commits nothing, so a hover never calls `onChange`. |

### `Chart keys`

The keys `ds.chart(spec)` reads: how one chart draws and edits the dataset. Each chart over a dataset takes its own chart keys.

JSON keyword: `spec`

```ts
ds.chart({ marks, width?, height?, … }) → Chart
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `marks` | `Mark[]` | `[]` | The marks, such as `bar(...)`, `point(...)` and `composite(...)`, drawn in array order, so later marks draw on top. Automatic axes draw in a layer behind the marks, and edit guides in a layer in front of them. |
| `elements` | `ChartElement[]` | `[]` | Scale elements: [axis](https://elicitjs.github.io/marks/axes.md), grid, [legend](https://elicitjs.github.io/marks/legend.md) and [axisRadial](https://elicitjs.github.io/marks/axis-radial.md). Elicit.js draws `elements` and `marks` as one list. The separate key keeps scale elements apart from data marks in your source. |
| `scales` | `Record<channel, ScaleSpec>` | `derived` | Scale specs for the whole chart, keyed by channel (`x`, `y`, `fill`, …). An entry overrides the channel’s own `scale`. Domains stay on the schema. See [Scales & channels](https://elicitjs.github.io/scales.md). |
| `width / height` | `number` | `600 / 400` | The chart’s outer size in pixels. |
| `margins` | `{top,right,bottom,left}` | `{20,20,30,40}` | The space in pixels between the chart’s edge and the plot. The axes draw in the margins. |
| `responsive` | `'fixed' \| 'scale' \| 'reflow' \| true` | `'fixed'` | The sizing mode. `true` selects `'reflow'`. See [Responsive sizing](https://elicitjs.github.io/sizing.md). |
| `motion` | `false \| { duration }` | `{ duration: 220 }` | Eases drawing. A hierarchy's layout, and every mark with `motion: true`, moves to its new place over `duration` ms. Effects fade over the same duration (see [Effects](https://elicitjs.github.io/effects.md#motion)). `false` draws every change at once. Motion turns off when the reader's system asks for reduced motion. See [Hierarchy](https://elicitjs.github.io/marks/hierarchy/editing.md#gestures) and [Ranking](https://elicitjs.github.io/widgets.md#ranking). |
| `looks` | `Look[]` | `none` | Experimental. Redraws the finished chart in a hand-drawn style or through a shader. See [Looks](https://elicitjs.github.io/looks.md). |
| `layout` | `LayoutSpec[]` | `none` | Spatial layouts. After an edit, each layout places the marks in pixels and writes the new positions back to the rows. See [Layout](https://elicitjs.github.io/layout.md). |
| `clip` | `boolean \| { padding }` | `on with edit.view.zoom or edit.view.pan` | Clips the marks to the plot rect, so a zoomed mark stops at the axes. `padding` grows the rect by that many pixels. See [Clipping to the plot](https://elicitjs.github.io/editing/axis.md#clip). |
| `focusOutline` | `boolean` | `true` | Highlights the focused mark with the hover outline. Set `false` if you supply a focus indicator. Tab and the arrow keys still work. See [Keyboard nudging](https://elicitjs.github.io/editing/gestures.md#keyboard). |
| `axes` | `object \| false` | `auto` | Configures the automatic axis and grid marks. `false` removes them. |
| `view` | `{ edits }` |   | Edits on the view: `edit.view.zoom()` and `edit.view.pan()`. See [Zoom & pan](https://elicitjs.github.io/editing/axis.md#wheel). |
| `guides` | `Guide[]` | `[]` | Annotations, redrawn on every render. A guide takes no edit. |
| `effects` | `object` | `defaults` | Styles for interaction states: `hovered`, `selected`, `target` and `grabbed`. See [Hover & selection effects](https://elicitjs.github.io/effects.md). |
| `legends` | `boolean \| object` | `none` | `true` draws one legend per non-positional channel bound to a field. An object configures each legend, and `false` on a channel removes its legend. Legends default to none, unlike `axes`, because a legend reserves layout space. See [Legend](https://elicitjs.github.io/marks/legend.md). |
| `title / subtitle / caption` | `string` |   | Text above the plot (`title`, then `subtitle`) and below the plot (`caption`). Each text reserves layout space, like a legend: the chart keeps its declared size and the plot shrinks. The theme’s `title`, `subtitle` and `caption` tokens set the styles. See [Theming](https://elicitjs.github.io/theming.md#titles). |
| `theme` | `object \| string` | `the app default` | This chart’s theme, applied over the theme `setTheme()` set. A string names a built-in theme. See [Theming](https://elicitjs.github.io/theming.md). |
| `projection` | `string \| object` |   | Turns the plane into a map. When `projection` is set, the automatic axes default to off. See [Geo](https://elicitjs.github.io/marks/geo.md). |
| `stage / stageLabels` | `number / string[]` | `0 / []` | The stage a multi-step elicitation starts on, and a caption for each stage. See [Stages](https://elicitjs.github.io/editing/probe.md#basics). |
| `overflow` | `'hidden' \| 'visible'` | `'hidden'` | `'hidden'` clips marks to the plot viewport. `'visible'` lets a radial or gauge label draw in the margin. |
| `renderer` | `'svg' \| 'canvas' \| Renderer` | `'svg'` | Draws the scene and reports gestures. `'svg'` draws SVG, and `'canvas'` draws to a canvas. A JSON spec takes the same names. In JavaScript, you can also pass a renderer instance of your own. See [Renderers](https://elicitjs.github.io/renderers.md). |

### `The dataset`

What `Elicit.dataset` returns. The dataset’s methods read and write the data from outside any chart, and every chart over the dataset redraws after a change. A chart carries the same methods: `chart.getData()` calls `chart.dataset.getData()`.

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
| `chart(spec)` | `→ Chart` | Creates a chart over this dataset. Create as many charts as you need. See [Datasets & linked charts](https://elicitjs.github.io/dataset.md). |
| `getData()` | `→ DatasetData` | Returns a deep copy of the answer, without context rows. A bare schema, or a single table named `data`, returns an array. A network or renamed tables return arrays keyed by table name. |
| `getSchema()` | `→ SchemaOutput` | Returns a deep copy of the schema, with each shorthand field definition expanded into an object. The copy includes any domain an [editable axis](https://elicitjs.github.io/editing/axis.md) changed. Elicit.js never mutates your `spec.schema`. |
| `setData(data)` | `void` | Replaces the rows and redraws every chart. A non-empty selection clears and fires `select`. `setData` sets trusted seed rows, so the new rows skip the constraints and the [undo history](https://elicitjs.github.io/editing/history.md) clears. |
| `view` | `ChartView` | Programmatic view controls: `zoomBy(factor, aboutOrOptions?)`, `panBy(dx, dy, options?)`, `reset(options?)` and `get()`. Each write commits all affected axes in one undo step and reuses the chart’s declared view limits. See [Zooming and panning from your own controls](https://elicitjs.github.io/editing/axis.md#programmatic-view). |
| `setDomain(field, domain)` | `→ boolean` | Sets a field’s domain as one undo step, for a zoom button or a reset. `null` restores the declared domain. A temporal end may be an ISO string, and `null` at one end leaves that side unbounded. An unchanged domain returns `false` and adds no undo step. Every chart over the dataset draws the new domain. See [Zoom & pan](https://elicitjs.github.io/editing/axis.md#set-domain). |
| `set(field, value, options?)` | `→ boolean` | Writes one cell from outside any chart, as one undo step. The write runs the dataset’s constraints and then the lock. See [Writing from outside a chart](https://elicitjs.github.io/dataset.md#set). |
| `on(type, cb)` | `→ unsubscribe` | `change` fires once per commit with the new data. `select` fires when the [selection](https://elicitjs.github.io/editing/selection.md) changes, and `hover` fires when the [linked hover](https://elicitjs.github.io/dataset.md#hover) changes. Returns a function that removes the listener. |
| `undo() / redo()` | `→ boolean` | Reverts or reapplies one **gesture**, from whichever chart made the gesture. Each returns whether the history moved. See [History & undo](https://elicitjs.github.io/editing/history.md). |
| `transaction(run) / transaction()` | `→ void / () => void` | Groups writes into one undo step. Pass a synchronous callback, or call `transaction()` and later call the closer it returns. See [Grouping several writes into one undo step](https://elicitjs.github.io/editing/external-controls.md#transaction). |
| `hover(row) / getHover()` | `→ boolean / RowRef \| null` | Sets and reads the hovered row, which every chart with a linked hover draws. A row of the primary table is its index. A row of another table is `{ table, index }`. `hover(null)` clears the hover. See [Linked hover](https://elicitjs.github.io/dataset.md#hover). |
| `select(i) / selectWhere / toggleSelection / selectAll / clearSelection` | `→ boolean` | Selects rows by row reference, field value or predicate. `selectWhere` selects the first match, and `{ all: true }` selects every match. Every chart draws the selection. See [Selection](https://elicitjs.github.io/editing/selection.md). |
| `getSelection() / getSelectionAll()` | `→ RowRef \| null / RowRef[]` | `getSelection()` returns the first selected row or `null`. `getSelectionAll()` returns every selected row. A row of the primary table is its index. A row of another table is `{ table, index }`. |

Returns / emits: A survey posts `getData()` on submit. A live app listens for `change` and saves the data after every commit.

### `The chart`

What `Elicit` and `ds.chart` return: a plain object. `dom()` returns the node to append. The chart carries every dataset method above, plus the methods below.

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
| `dom()` | `→ HTMLDivElement` |   | Returns the chart’s container element, the same node on every call. Append the node anywhere on the page. |
| `dataset` | `Dataset` |   | The dataset the chart reads and writes. For `Elicit(spec)`, the dataset built from the same spec. |
| `on("stage" \| "render" \| "destroy", cb)` | `→ unsubscribe` |   | `stage` fires when this chart’s [stage](https://elicitjs.github.io/editing/probe.md#basics) changes. `render` fires after every frame the chart draws. `destroy` fires once, when `destroy()` is called. `change`, `select` and `hover` subscribe to the dataset’s events. |
| `getStage() / setStage(i) / nextStage() / getStageLabel()` | `→ number \| string \| void` |   | Read and set the stage of a multi-step elicitation from outside the chart. Each chart keeps its own stage. See [Stages](https://elicitjs.github.io/editing/probe.md#basics). |
| `control(name, target?)` | `→ EditControl` |   | Runs the edit named `name` on this chart from outside, such as from a slider or a picker. The control takes the same path as a pointer gesture, so constraints, undo and `change` all run. `target` is a row index (default `0`), or `{ index, channel, side }` to name [one handle of a row](https://elicitjs.github.io/editing/external-controls.md#targets). See [External controls](https://elicitjs.github.io/editing/external-controls.md). |
| `scene() / hit() / scale() / edits()` | `→ views` |   | Read what the chart draws. `scene()` returns the drawn pieces, `hit()` the piece at a point, `scale()` a channel’s scale, and `edits()` the edits the marks declare, with whether each can run now. Every returned value is a copy. See [Reading the chart](https://elicitjs.github.io/editing/external-controls.md#reading). |
| `metrics() / toInner(point) / toClient(point)` | `→ ChartMetrics / Point` |   | `metrics()` returns the chart’s size and margins. `toInner` converts viewport pixels (`clientX`, `clientY`) into plot pixels, and `toClient` converts plot pixels back. |
| `theme` | `Theme` |   | A copy of the chart’s resolved theme: the defaults, then `setTheme()`, then `spec.theme`, each layer over the one before. |
| `emit(event)` | `void` |   | Low-level: sends a renderer-shaped gesture event, in inner pixels, to the chart. Use `control` unless you already hold pixels. |
| `destroy()` | `void` |   | Detaches the chart from its dataset, stops its observers and releases its renderer. Call `destroy()` when you unmount the chart: a chart with `responsive: 'reflow'` otherwise keeps observing the removed node. Listeners added through `chart.on` stop firing. Dataset methods on the destroyed chart still run and still change the other charts. |
| `destroyed` | `boolean` | `false` | `true` after `destroy()` runs. The property has no setter. |

## Next pages

- [**Core concepts** The schema, channels, scales, and how an edit writes through a scale](https://elicitjs.github.io/concepts.md)
- [**API index** A searchable list of every exported name](https://elicitjs.github.io/api.md)
- [**Marks** A page for each mark, with live examples](https://elicitjs.github.io/marks/bar.md)
- [**Editing** Gestures, handles and multi-step stages](https://elicitjs.github.io/editing.md)
- [**Widgets** Functions that each build a survey instrument](https://elicitjs.github.io/widgets.md)
- [**Playground** Write a JSON spec and see the chart it builds](https://elicitjs.github.io/playground/)
