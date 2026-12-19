# JSON specs

> Source: https://elicitjs.github.io/json/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A JSON spec describes a chart as data, with the same keywords and options as the JavaScript API. `compile(json)` returns the spec `Elicit()` takes, so a chart can be stored, sent or generated. The examples on this site show both forms: switch between **JavaScript** and **JSON** above the code.

## API reference

### `compile(json, options?)`

Converts a JSON spec into the spec that `Elicit()`, `Elicit.charts()`, `Elicit.dataset()` or `ds.chart()` takes. `compile` throws an error that gives the path into the JSON for an unknown keyword, an unregistered function or an expression that `compile` cannot read.

No JSON form: this is called in JavaScript.

```ts
compile(json, { functions? }) → ElicitSpec
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `functions` | `Record<string, Function>` | `{}` | The functions that the spec names with `{ "fn": "<name>" }`. A name in `functions` overrides the same name set with `registerFunction`. |

Returns / emits: A spec that builds one chart. Call compile again for each further chart.

### `registerFunction(name, fn)`

Registers a function for every later `compile()`. Registering a name again replaces the earlier function.

No JSON form: this is called in JavaScript.

```ts
registerFunction(name, fn) → void
```

### `recorder(options?)`

Writes a spec built in JavaScript as JSON. `recorder()` returns the namespaces `plot`, `elements`, `edit`, `constraints`, `layout`, `guides`, `looks`, `widgets` and `format`. Build the spec from these namespaces, then call `toJSON(spec)`. While recording, a factory returns its JSON descriptor. `live(fn)` runs `fn` with factories that build real objects, for a function in the spec that calls a factory. `stop()` ends the recording, and the factories build real objects from then on.

No JSON form: this is called in JavaScript.

```ts
recorder({ functions? }) → Recorder
recorder.toJSON(spec) → { json, functions }
recorder.live(fn) → the value fn returns
recorder.stop() → void
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `functions` | `Record<string, Function>` | `{}` | Names for the functions that the spec uses. toJSON names a function left out after its option. |

## A factory call is an object with a type

Write each factory call as an object whose `type` is the factory's name. `barY({ fill: "teal" })` becomes `{ "type": "barY", "fill": "teal" }`. Options keep their names. A scoped edit takes its dotted path: `edit.line.draw()` is `{ "type": "line.draw" }`.

JSON accepts the same [short field definitions](https://elicitjs.github.io/schema.md#short-forms) as JavaScript. Inside `channels`, `"x": "party"` means `"x": { "field": "party" }`. Write the object form to add an edit or to change the channel's scale. The JavaScript call `edit.move("y")` records as `{ "type": "move", "channel": "y" }`, and `edit.move(["x", "y"])` records as `"channels": ["x", "y"]`.

The key that holds a descriptor sets the namespace in which Elicit.js reads the descriptor's `type`:

| Key | Holds |
| --- | --- |
| `marks`, and a composite's `parts` | marks and chart elements |
| `elements` | chart elements |
| `guides` | guides |
| `constraints`, and an edit's `constrain` | constraints |
| `layout` | layouts |
| `looks` | looks |
| a mark's `edits`, and `edit` on a channel, an axis or a legend | edits |

`compile` takes single-chart specs, multi-chart specs (`charts: [...]`), dataset specs and chart specs:

```js
Elicit(compile(json));

const { dataset, charts, destroy } = Elicit.charts(
  compile(multiChartJson),
);

const ds = Elicit.dataset(compile(datasetJson));
ds.chart(compile(chartJson));
```

`Elicit.charts(compile(json))` also accepts a single-chart or widget spec and returns the same `{ dataset, charts, destroy }` shape, so a host that renders arbitrary JSON specs needs no branch between one chart and several.

The TypeScript types distinguish a multi-chart spec (`charts`), a widget spec, a dataset spec and a bare chart spec. When the shape of a JSON object is unknown, pass `compile(json)` to `Elicit.charts()` or check for `schema` before calling `Elicit()`.

```ts
const spec = compile(json); // `json` is a JsonSpec.
if (spec.schema)
  Elicit({ ...spec, schema: spec.schema });
else ds.chart(spec);
```

### Example: A chart from JSON

The spec writes one mark, one edit and one constraint, each as an object with a type.

Try: **Drag** a bar. The clamp stops the bar at 60.

```javascript
// The whole chart is plain data: each factory call
// becomes an object with a `type`.
const json = {
  width: 420,
  height: 250,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 40,
  },
  data: [
    { party: "Red", share: 38 },
    { party: "Blue", share: 34 },
    { party: "Green", share: 28 },
  ],
  schema: {
    party: "categorical",
    share: [0, 100],
  },
  constraints: [{ type: "clamp", min: 0, max: 60 }],
  marks: [
    {
      type: "barY",
      fill: "#50AEB7",
      channels: {
        x: "party",
        y: {
          field: "share",
          edit: { type: "move" },
        },
      },
    },
  ],
};

const chart = Elicit(compile(json));
mount(chart.dom());
```

## Expressions

An option that takes a function in JavaScript takes `{ "expr": "…" }` in JSON. The expression is one JavaScript expression over the option's variables:

| Option | Variables |
| --- | --- |
| a channel's `expr`, a mark's style options (`fill`, `opacity`, `dy`, …), `width`, `height`, `path`, `wrap`, `contains`, `constraints.contain` (`parent`, `child`), and `layout.*` (`where`, `in`) | `datum`, `index`, `data` |
| `lock`, `context` | `datum`, `index`, `table` |
| `format`, `tickFormat` | `value` |
| an axis's `tickSize`, `stroke`, `fill`, `fontWeight`, and a grid's `stroke`, `strokeWidth`, `strokeDash` | `value`, `index` |
| a guide's options, an axis's `transform`, an edit's `when` | the keys of the context: `data`, `scales`, `width`, `height`, … |
| `tip`, and a tip's `text` | `datum`, `ctx` |

A channel holds its expression directly: `"fill": { "expr": "…" }` is the JSON form of `fill: { fn: (d) => … }`. Like a function channel, an expression channel takes no `edit`.

An expression reads properties with `.` and `[]`, and takes numbers, strings, `true`, `false`, `null`, arrays and objects. An expression takes the operators `+ - * / %`, `< <= > >=`, `== !=`, `&& || ??`, `!` and `? :`. `==` compares without converting, as `===` does in JavaScript. An expression calls only these functions:

| Functions | Result |
| --- | --- |
| `abs`, `min`, `max`, `round`, `floor`, `ceil`, `sqrt`, `pow`, `clamp(v, lo, hi)` | a number |
| `format(v, specifier)`, `timeFormat(date, specifier)` | text, through a d3 specifier |
| `year(date)`, `month(date)`, `day(date)` | part of a date, with January as month `0` |
| `length(v)`, `slice(v, start, end)`, `includes(v, item)`, `lower(v)`, `upper(v)`, `string(v)`, `number(v)` | text and list helpers |
| `sum`, `mean`, `median`, `minOf`, `maxOf`, `extent`, each taking `(rows, field)` | a column's summary |
| `count(rows)`, `distinct(rows, field)` | the number of rows, and a column's distinct values |

### Example: Expressions for a fill, a lock, a guide and a tick label

The fill expression re-derives each bar's colour from its row. The lock expression fixes the rows whose kind is actual.

Try: **Drag** a forecast bar above 5. The bar's fill changes and the mean line moves.

```javascript
// An `expr` is a function written as text. The option
// sets which variables the text can read.
const json = {
  width: 420,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 32,
    left: 48,
  },
  data: [
    { year: 2021, rate: 3.4, kind: "actual" },
    { year: 2022, rate: 6.8, kind: "actual" },
    { year: 2023, rate: 3.9, kind: "forecast" },
    { year: 2024, rate: 2.6, kind: "forecast" },
  ],
  schema: {
    year: { type: "ordinal" },
    rate: {
      type: "quantitative",
      domain: [0, 10],
    },
    kind: { type: "categorical" },
  },
  // `lock` fixes the actual rows, so only the forecast
  // bars move.
  lock: { expr: "datum.kind == 'actual'" },
  marks: [
    {
      type: "barY",
      channels: {
        x: { field: "year" },
        y: {
          field: "rate",
          edit: { type: "move" },
        },
        // The fill expression recomputes the colour
        // from the row after every edit.
        fill: {
          expr: "datum.kind == 'actual' ? '#94A5B3' : datum.rate > 5 ? '#EE7B5E' : '#50AEB7'",
        },
      },
    },
  ],
  // A guide option reads the chart's context. This rule
  // sits at the mean of the `rate` column.
  guides: [
    {
      type: "rule",
      y: { expr: "mean(data, 'rate')" },
      label: "mean",
    },
  ],
  axes: { y: { tickFormat: { expr: "value + ' %'" } } },
};

const chart = Elicit(compile(json));
mount(chart.dom());
```

## Named functions

Write code longer than one expression as a JavaScript function. Name the function in the spec with `{ "fn": "<name>" }`, and supply the function in one of two places:

- `compile(json, { functions: { name: fn } })` supplies the function for that spec.
- `registerFunction(name, fn)` supplies the function for every later `compile()`.

A name in `functions` overrides the same registered name. The function receives the same arguments as in the JavaScript API.

`custom` takes its function as the descriptor's `fn`: `edit.custom(fn, { gesture: "click" })` is `{ "type": "custom", "fn": "<name>", "gesture": "click" }`. `constraints.custom`, `layout.custom` and `guides.custom` take their function the same way. A channel takes a named function as `"fill": { "fn": "<name>" }`.

`onChange` takes a named function, and so does a d3 scale passed as a channel's `scale`.

### Example: A custom edit by name

The spec names snapToTens, and compile() receives the function in functions.

Try: **Drag** a point. The point's y moves to a multiple of 10.

```javascript
// A spec cannot hold `snapToTens`, so the spec names
// the function and `compile()` receives the function in
// `functions`.
const snapToTens = (ctx) => ({
  ...ctx.datum,
  y:
    Math.round(
      ctx.scales.y.invertValue(ctx.pointer.y) / 10,
    ) * 10,
});

const json = {
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 34,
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
    {
      type: "point",
      fill: "#50AEB7",
      size: 8,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
      },
      // `edit.custom(fn)` becomes a descriptor whose
      // `fn` names the function.
      edits: [{ type: "custom", fn: "snapToTens" }],
    },
  ],
};

const chart = Elicit(
  compile(json, { functions: { snapToTens } }),
);
mount(chart.dom());
```

## Predicates, formats, renderers and dates

Write the values that Elicit.js provides by name:

- **`when`** takes a predicate's name: `"when": "shift"`. The predicates are `plain`, `shift`, `noShift`, `alt`, `noAlt`, `near` and `far`. A predicate that takes an argument is a descriptor: `{ "type": "modifier", "key": "metaKey" }`, `{ "type": "noModifier", "key": "metaKey" }` and `{ "type": "nearWithin", "threshold": 12 }`.
- **`format`** and **`tickFormat`** take a d3-format string, as in JavaScript. A `format.*` helper becomes a descriptor: `{ "type": "time", "specifier": "%b %Y" }`, `{ "type": "percent", "specifier": ".0%" }`, `{ "type": "prefix", "prefix": "$", "inner": ",.0f" }`.
- **`renderer`** takes `"svg"` or `"canvas"`, the same names a JavaScript spec takes.
- **`theme`**, `projection`, `curve` and a scale's `scheme` take the names they take in JavaScript.

Write a date as an ISO string. `compile` turns the strings in a `temporal` field's rows into dates.

### Example: Names for predicates, formats and the renderer

The chart draws on canvas over a temporal column, and formats its ticks with a time format and a currency prefix.

Try: **Drag** a point to move it. **Shift-click** a point to remove it.

```javascript
// The spec names the predicates, the formats and the
// renderer.
const json = {
  width: 440,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 34,
    left: 44,
  },
  renderer: "canvas",
  data: [
    { month: "2024-01-01", price: 420 },
    { month: "2024-04-01", price: 465 },
    { month: "2024-07-01", price: 450 },
    { month: "2024-10-01", price: 510 },
  ],
  schema: {
    // A temporal column is written as ISO strings.
    month: {
      type: "temporal",
      domain: ["2024-01-01", "2024-10-01"],
    },
    price: {
      type: "quantitative",
      domain: [300, 600],
    },
  },
  marks: [
    {
      type: "lineY",
      channels: {
        x: { field: "month" },
        y: {
          field: "price",
          edit: {
            type: "move",
            when: "noShift",
          },
        },
      },
      // A shift-click removes a point, and a drag
      // without Shift moves the point.
      edits: [{ type: "remove", when: "shift" }],
    },
  ],
  axes: {
    x: {
      tickFormat: {
        type: "time",
        specifier: "%b",
      },
    },
    y: {
      tickFormat: {
        type: "prefix",
        prefix: "$",
        inner: ",.0f",
      },
    },
  },
};

const chart = Elicit(compile(json));
mount(chart.dom());
```

## Widgets

A widget returns a whole spec, so a JSON spec holds the widget's descriptor under `widget`. A chart key beside `widget` overrides the widget's own key: `{ ...widgets.slider(options), caption }` is `{ "widget": { "type": "slider", … }, "caption": … }`.

### Example: A slider widget

The slider's options sit in its descriptor, and caption sits beside the descriptor as a chart key.

Try: **Drag** the handle to set the chance of rain.

```javascript
// A widget returns a whole spec, so its descriptor sits
// under `widget`. Chart keys such as `caption` sit
// beside `widget`.
const json = {
  widget: {
    type: "slider",
    question: "How likely is rain tomorrow?",
    domain: [0, 100],
    value: 40,
    width: 420,
  },
  caption:
    "0 means it will stay dry. 100 means it will rain.",
};

const chart = Elicit(compile(json));
mount(chart.dom());
```

## From JavaScript to JSON

`recorder()` returns the library's namespaces in recording form, in which each factory returns its descriptor. Build a spec from the namespaces, and call `toJSON(spec)` to get the JSON and the functions that the JSON names. `toJSON` writes an arrow function that is a single expression over its own parameters as an `expr`. `toJSON` names any other function after its option, or by the name given in `recorder({ functions })`.

### Example: A bar chart drawn from a recorded spec

The spec is built with the recorder's factories, and the chart draws from the JSON that the recorder returns.

Try: **Drag** a bar past 25. The bar's fill changes through the expr that the fill arrow became.

```javascript
// Build the spec from the recorder's namespaces, then
// call `toJSON` for its JSON.
const rec = recorder();

const spec = {
  width: 380,
  height: 220,
  margins: {
    top: 14,
    right: 14,
    bottom: 30,
    left: 36,
  },
  data: [
    { option: "A", votes: 12 },
    { option: "B", votes: 30 },
  ],
  schema: {
    option: { type: "categorical" },
    votes: {
      type: "quantitative",
      domain: [0, 50],
    },
  },
  constraints: [
    rec.constraints.clamp({
      min: 0,
      max: 50,
    }),
  ],
  marks: [
    rec.plot.barY({
      channels: {
        x: { field: "option" },
        y: {
          field: "votes",
          edit: rec.edit.move(),
        },
        // `toJSON` writes an arrow that is one
        // expression as an `expr`.
        fill: {
          fn: (d) =>
            d.votes > 25 ? "#EE7B5E" : "#50AEB7",
        },
      },
    }),
  ],
};

const { json, functions } = rec.toJSON(spec);

const chart = Elicit(compile(json, { functions }));
mount(chart.dom());

const shown = document.createElement("pre");
shown.textContent = JSON.stringify(json.marks, null, 2);
shown.style.cssText =
  "font-size: 11px; margin: 8px 0 0;";
mount(shown);
```

## A JSON Schema for specs

The package ships `spec.schema.json`, a JSON Schema (draft 2020-12) of the specs that `compile` takes. Import the schema as `elicitjs/spec.schema.json`. The schema is generated from the library's own keyword and option tables, so the schema matches the version you installed.

The schema lists every keyword with exactly the options that its factory reads, and rejects any other key: an option that a mark would ignore with an `unknown-option` [warning](https://elicitjs.github.io/warnings.md) fails validation instead. The schema also checks the spec's top-level keys, the channel forms (`field`, `value`, `datum`, `fn`, `expr`), the field types, and the names that `when`, `format` and `renderer` take. The schema checks shape only. Elicit.js finds an undeclared field, a value outside its domain and an unregistered function name when it builds the chart.

Validate a spec with any draft 2020-12 validator, such as Ajv:

```js
import Ajv2020 from "ajv/dist/2020.js";
import schema from "elicitjs/spec.schema.json" with { type: "json" };

const validate = new Ajv2020({ strict: false }).compile(
  schema,
);
// e.g. /marks/0 must NOT have additional properties
if (!validate(json)) console.log(validate.errors);
```

To have a language model write specs, give the model the schema as a tool's input schema, so the tool's input is a spec. Each descriptor closes its key set with `additionalProperties: false`, so a decoder that enforces the schema cannot invent an option. The schema takes about 158 KB. Providers limit the size and the keywords that they accept for constrained decoding, so check your provider's limits before turning constrained decoding on.

## What stays in JavaScript

- **The authoring kit.** A mark or edit written with `authoring.*` is code, so write a spec that uses one in JavaScript.
- **Live objects.** Register a d3 scale instance or a projection instance, and name the instance with `{ "fn": "<name>" }`. A `ScaleSpec` or a projection name stays plain JSON.
- **Callbacks after the chart exists.** `chart.on(…)`, `chart.control(…)` and `ds.set(…)` run as calls on a built chart or dataset.

`compile` copies these keys as written, without reading inside them: `data`, `schema`, `theme`, `defaults`, `geojson`, `options`, a projection's `domain`, and a channel's `value` and `datum`. A row may hold a column called `type` or `fn`.

`compile` throws an error for a function reference in an option that takes no function, and for an unknown `type`. The error message gives the path, such as `marks[0].channels.fill.expr`.
