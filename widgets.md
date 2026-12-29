# Widgets

> Source: https://elicitjs.github.io/widgets/ · Elicit.js 0.9.1-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **widget** function builds a ready-made elicitation chart for a survey question, such as `Elicit(widgets.likert({…}))`. The function returns an `ElicitSpec` built from ordinary marks, edits and constraints, and draws the chrome with [guides](https://elicitjs.github.io/guides.md#widget-guides). A [design](#designs) sets how all thirteen widgets are drawn, and `theme` picks the design. The board and diagram widgets have their own page, [Diagrams](https://elicitjs.github.io/widgets/diagrams.md).

## API reference

### `widgets.likert · multipleChoice · slider · matrix · lineCone · ranking · allocation · …`

Import `widgets` from `elicitjs`. Each widget function returns an `ElicitSpec`, which you pass to `Elicit`. The chart draws one dataset, so `getData()` returns the answer.

JSON keyword: `widgets.allocation`, `widgets.histogram`, `widgets.interval`, `widgets.labeledValue`, `widgets.likert`, `widgets.lineCone`, `widgets.matrix`, `widgets.multipleChoice`, `widgets.probabilityTokens`, `widgets.ranking`, `widgets.region`, `widgets.slider`, `widgets.thermometer`

```ts
likert({ question, options, value, onChange }) → ElicitSpec
multipleChoice({ question, options, maxChoices, value, onChange }) → ElicitSpec
slider({ question, domain, step, value, format, onChange }) → ElicitSpec
thermometer({ question, domain, step, value, onChange }) → ElicitSpec
matrix({ question, questions, options, value, onChange }) → ElicitSpec
ranking({ question, options, onChange }) → ElicitSpec
allocation({ question, options, total, strategy, step, labels, value, onChange }) → ElicitSpec
histogram({ question, bins, domain, value, onChange }) → ElicitSpec
probabilityTokens({ question, bins, maxTokens, onChange }) → ElicitSpec
interval({ question, category, value: { mean, lo, hi }, domain, symmetric, onChange }) → ElicitSpec
region({ question, domain: { x, y }, value: { x1, x2, y1, y2 }, onChange }) → ElicitSpec
lineCone({ question, xTitle, yTitle, value: { r, spread }, render, samples, seed, onChange }) → ElicitSpec
labeledValue({ question, input, value, domain, label, onChange }) → ElicitSpec
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `string` | `''` | The prompt that Elicit.js draws in the chart’s top margin. An empty `question` draws no prompt. |
| `onChange` | `(data) => void` |   | Elicit.js calls `onChange` with each committed answer. A hover preview does not call `onChange`. |
| `width / height / stage / theme` |   | `per widget` | Ordinary spec options that every widget passes through to its spec, so a survey can size and theme every instrument in one place. `lineCone` sets its own two stages, so `lineCone` takes no `stage`. An option that a widget does not read logs a warning. See [Theming](https://elicitjs.github.io/theming.md) and [Stages](https://elicitjs.github.io/editing/probe.md#basics). |
| `options` | `any[]` | `[] / ['A','B','C','D']` | The choices, placed on a band scale. `likert` answers with one choice, `matrix` with one choice for each question and `multipleChoice` with up to `maxChoices` choices. These three default to no choices. `ranking` puts the choices in order, and `allocation` splits its budget between the choices. Both default to `['A','B','C','D']`. |
| `value` | `any` |   | The starting answer, on every widget that takes one. One value for `likert`, `slider`, `thermometer` and `labeledValue`. A list for `multipleChoice` and `matrix`, and one number per option for `allocation` and one per bin for `histogram`. An object for `interval` (`{ mean, lo, hi }`), `region` (`{ x1, x2, y1, y2 }`) and `lineCone` (`{ r, spread }`). A key you leave out keeps its default. `ranking` and `probabilityTokens` take none. |
| `maxChoices` | `number` | `∞` | `multipleChoice`: the most picks allowed. A `count()` constraint rejects a pick over the limit. |
| `domain / step` | `[min, max] / number` | `[0, 100] / —` | The value range, on every widget that has one: `slider`, `thermometer`, `labeledValue`, `interval`, and `histogram`’s count axis (default `[0, 40]`). `region` takes one per axis, `{ x, y }` (default `[0, 10]` each). `step` sets the increment that a `slider`, `thermometer` or `allocation` answer snaps to. An `allocation` with a `step` that divides `total` keeps the sum exact: every share lands on a step. |
| `format` | `string \| fn` | `auto` | `slider`: the format of the end labels. |
| `questions` | `any[]` | `[]` | `matrix`: the questions, one for each row. |
| `total` | `number` | `100` | `allocation`: the amount to split between the `options`. A `maintainSum` constraint holds the bars to the total in the way that `strategy` sets. |
| `strategy` | `'redistribute' \| 'cap'` | `'redistribute'` | `allocation`: how the bars keep to `total`, named as on `maintainSum`. With `'redistribute'`, the bars start equal and always sum to `total`, so a drag on one bar adjusts the other bars. With `'cap'`, the bars start at 0 unless `value` sets them, the sum stays at or under `total`, and a drag stops at the amount left. A `'cap'` allocation also draws `guides.remaining`, which shows the amount left. |
| `labels` | `boolean` | `false` | `allocation`: `true` writes each bar’s value above the bar. The value follows the bar during a drag. The value shows as many decimals as `step` has, so a whole `step` shows whole numbers. With no `step`, the value shows up to two decimals. |
| `bins / maxTokens` | `any[] / number` | `— / 20` | `histogram` and `probabilityTokens`: the bins, and the number of tokens that `probabilityTokens` lets you place. |
| `category` | `string` | `'estimate'` | `interval`: the name of the estimated quantity. `value` sets the starting estimate and bounds, and defaults to 50%, 30% and 70% of the domain. |
| `symmetric` | `boolean` | `false` | `interval`: a drag on one cap mirrors the other cap about the mean. `symmetric: true` adds `constraints.symmetric` to the widget’s `follow`, `ordering` and `clamp`. |
| `xTitle / yTitle` | `string` | `'x' / 'y'` | `lineCone`: the two axis titles, drawn on the quadrant frame. `value` sets the starting correlation `r` and its width `spread`, which both default to 0. |
| `render / samples / seed` | `string / number` | `'samples' / 60 / 7` | `lineCone`: how the cone draws the spread (`'samples'`, `'region'` or `'gradient'`), the number of sample lines, and the seed that keeps the sample lines the same across renders. |
| `input / label` | `'number' \| 'text' / string` | `'number' / 'value'` | `labeledValue`: `input` picks a number or a text answer, and `label` sets the name drawn beside the answer. |

Returns / emits: An **ElicitSpec**: an ordinary spec that you can read, change and pass on. Each widget draws its chrome with [guides](https://elicitjs.github.io/guides.md#widget-guides): `guides.prompt`, `guides.options`, `guides.cellGrid`, `guides.sliderTrack` and `guides.quadrants`. The Likert plain-API version on this page draws the same look with `guides.custom`.

### `theme.widget`

The widget tokens. Set them through `theme` on a widget, on `Elicit` or with `setTheme`. `design` names the [design](#designs), and the other tokens set the colours and sizes that the design reads. A widget reads its theme when the widget function builds the spec.

JSON keyword: `spec`

```ts
theme: "survey" | "surveyBlocks" | "surveyLines"
theme: { extends: "survey", widget: { design, accent, corner, … } }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `design` | `"ring" \| "box" \| "block" \| "line" \| string` | `"ring"` | How the widgets are drawn: a built-in design, or one you [registered](#new-design). |
| `accent / onAccent` | `string` | `"#2563eb" / "#ffffff"` | The colour of a committed answer, and of the text and ticks drawn on the answer. |
| `tint` | `string` | `"#e9f0fe"` | The wash on a chosen option in the box design, and on a grabbed card in the block design. |
| `surface / soft / stroke` | `string` | `white / light grey / grey` | The fill of an option box or a card, the fill of a block or a bar's track, and the edge of a box or a card. |
| `ring / track` | `string` | `"#cbd5e1" / "#e2e8f0"` | The colour of an empty control, and of a track or a hairline. |
| `cellFill / cellStroke` | `string` | `"#f8fafc" / "#e2e8f0"` | The fill and the edge of a matrix cell in the ring design. |
| `label / question` | `string` | `"#334155" / "#0f172a"` | The colour of an option's label, and of the prompt. |
| `grip / shadow` | `string` | `grey / translucent black` | The colour of a ranking card's drag handle, and of the shadow under a lifted card. |
| `labelSize / itemSize` | `number` | `12 / 13` | The text size of an option's label, and of a list row or a card. |
| `questionSize / questionWeight` | `number` | `13 / 400` | The prompt's size and weight. |
| `radius` | `number` | `11` | The radius of a ring or a radio, and half a checkbox's side. |
| `corner` | `number` | `10` | The corner radius of a box, a block or a card. |
| `gap` | `number` | `8` | The space between options and between cards. |
| `optionHeight / rowHeight` | `number` | `74 / 40` | The height of an option in a row of boxes, and of a list row or a card. |

### `authoring.registerDesign(name, design)`

Adds a design. Every widget draws with the design when `theme.widget.design` names the design. State the parts you change, and the design takes the other parts from `extends`. See [Adding a design](#new-design).

No JSON form: this is called in JavaScript.

```ts
authoring.registerDesign(name, { extends, list, tiles, option, answer, grid, track, thumb, card, slots, bar, theme })
authoring.designNames() → string[]
authoring.labelNode(text, x, y, tokens, { width, anchor, fill, fontSize, fontWeight }) → node
authoring.checkNode(cx, cy, tokens) → node
authoring.controlNodes(cx, cy, control, selected, tokens) → node[]
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `extends` | `string` | `"ring"` | The design that supplies every part you leave out. |
| `list / tiles` | `boolean` | `false` | `list` stacks multiple choice as a list. `tiles` sizes the plot to the options from `optionHeight`, `rowHeight` and `gap`. |
| `option` | `(option, tokens) => node[]` | `from extends` | Draws one option: its box, its empty control and its label. |
| `answer` | `(option, tokens) => { shape, size, corner, left, top }` | `from extends` | Returns the answer's ink: a `dot` or a `square` on the control, or a `block` that fills the option. |
| `grid / slots` | `(box, tokens) => node[]` | `from extends` | Draw the chrome around a whole matrix, and the lines between the slots of a ranking list. |
| `track / thumb` | `(track, tokens) => node[] / (tokens) => { size, fill, stroke, strokeWidth }` | `from extends` | Draws a slider's track, and returns the style of the slider's handle. |
| `card` | `(card, tokens) => part[]` | `from extends` | Returns a ranking card's parts, back to front: `body`, `badge`, `rank`, `label`, `grip`. Each part takes `left` or `right` and its own paint. |
| `bar` | `(tokens) => { corner, fillOpacity, track }` | `from extends` | Returns the style of a bar in the widgets drawn on chart axes. |
| `theme` | `ThemeSpec` |   | Registers a named theme under the design's name, with `widget.design` set to it. |

## Likert scale as a widget and in the plain API

`widgets.likert` draws the answer as a point on a band scale of options. `create({ pick: "probe" })` previews the answer under the pointer, and a click sets the answer. `count({ max: 1, strategy: "replace" })` keeps one answer, so a new click replaces the old answer. The plain-API version below uses the same mark, edit and constraint, and draws the same look with inline `guides.custom` helpers.

### Example: A Likert scale built by widgets.likert

guides.options draws the rings, the track between the rings and the labels.

Try: **Hover** across the scale to preview an answer, then **click** to set the answer.

```javascript
const chart = Elicit(
  widgets.likert({
    question: "This tool is easy to use",
    options: [
      "Strongly disagree",
      "Disagree",
      "Neutral",
      "Agree",
      "Strongly agree",
    ],
  }),
);
mount(chart.dom());
```

### Example: The Likert scale written in the plain API

widgets.likert expands to this spec. The spec uses the same mark, edit and constraint as the widget, and two guides.custom helpers draw the prompt and the rings.

Try: **Hover** and **click** as in the widget. Change any line of the spec to customise the chart.

```javascript
const options = [
  "Strongly disagree",
  "Disagree",
  "Neutral",
  "Agree",
  "Strongly agree",
];
const radius = 11;

const prompt = (text) =>
  guides.custom(({ theme }) => [
    {
      type: "text",
      x: 0,
      y: -18,
      text,
      textAnchor: "start",
      fontSize: 13,
      fill: theme.widget.question,
    },
  ]);

const rings = () =>
  guides.custom((ctx) => {
    const cats = ctx.scales.x.domainConfig || [];
    const cy = ctx.height / 2;
    const cxOf = (c) => ctx.scales.x.encode(c);
    const nodes = [];
    for (let i = 0; i < cats.length - 1; i++) {
      nodes.push({
        type: "line",
        x1: cxOf(cats[i]) + radius,
        y1: cy,
        x2: cxOf(cats[i + 1]) - radius,
        y2: cy,
        stroke: "#D9E2E9",
        strokeWidth: 3,
        background: true,
      });
    }
    for (const c of cats) {
      nodes.push({
        type: "circle",
        cx: cxOf(c),
        cy,
        r: radius,
        fill: "none",
        stroke: "#BCC9D4",
        strokeWidth: 1.5,
      });
      nodes.push({
        type: "text",
        x: cxOf(c),
        y: cy + 30,
        text: String(c),
        textAnchor: "middle",
        fontSize: 12,
        fill: ctx.theme.widget.label,
      });
    }
    return nodes;
  });

const chart = Elicit({
  width: 560,
  height: 130,
  margins: {
    top: 34,
    right: 60,
    bottom: 44,
    left: 60,
  },
  axes: false,
  data: [],
  schema: {
    choice: {
      type: "ordinal",
      domain: options,
    },
  },
  scales: { x: { type: "band" } },
  constraints: [
    count({
      max: 1,
      strategy: "replace",
    }),
  ],
  guides: [prompt("This tool is easy to use"), rings()],
  marks: [
    point({
      id: "likert",
      size: radius - 3,
      fill: "#50AEB7",
      channels: { x: { field: "choice" } },
      edits: [
        create({
          pick: "probe",
          channels: ["x"],
          advance: false,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Multiple choice

`widgets.multipleChoice` puts a `toggle()` edit on the options, which creates or removes an answer with one gesture. Click an empty option to pick the option, and click a picked option to take the pick back. `maxChoices` adds a `count()` constraint that rejects a pick over the limit.

### Example: Multiple choice with at most two picks

The hover preview shows whether a click will pick an option or take the pick back.

Try: **Click** two options to pick them, then **click** one again to take the pick back.

```javascript
const chart = Elicit(
  widgets.multipleChoice({
    question: "Which apply?",
    options: ["Fast", "Cheap", "Reliable", "Simple"],
    maxChoices: 2,
  }),
);
mount(chart.dom());
```

## Slider

`widgets.slider` draws one knob with a `move({ pick: "probe" })` edit. The knob follows the pointer and settles when you click or release a drag. With `step`, a `snap()` constraint moves the value to the nearest step.

### Example: Slider

guides.sliderTrack draws the track, the end caps and the value labels.

Try: **Move** across the track and **click** to set the value, or **drag** the knob.

```javascript
const chart = Elicit(
  widgets.slider({
    question: "How likely is it? (%)",
    domain: [0, 100],
    step: 5,
    value: 40,
  }),
);
mount(chart.dom());
```

## Question matrix

`widgets.matrix` places the questions on a band y scale and the options on a band x scale. `toggle()` on x and y picks a cell, and `unique({ field: "question", strategy: "replace" })` keeps one answer for each question.

### Example: Question matrix

guides.cellGrid draws the cells and takes no pointer events, so a click on a cell reaches the toggle edit.

Try: **Click** a cell in each row to answer the question. **Click** another cell in the same row to change the answer.

```javascript
const chart = Elicit(
  widgets.matrix({
    question: "Rate each aspect",
    questions: ["Speed", "Cost", "Support"],
    options: ["Poor", "OK", "Good", "Great"],
  }),
);
mount(chart.dom());
```

## Line and cone

`widgets.lineCone` asks a correlation question in two steps. Aim the line and click to set `r`, then open the cone and click to set `spread`. `getData()` returns `[{ r, spread }]`, and `on("stage")` reports the current step, with `2` once both steps are answered.

`widgets.lineCone` builds a [`trendBand`](https://elicitjs.github.io/marks/trend.md#band) and a [`trend`](https://elicitjs.github.io/marks/trend.md) on one dataset. A pinned `intercept: { datum: 0 }` channel fixes the line at the origin, and two `clamp` constraints keep `r` between -1 and 1 and `spread` between 0 and 1. The trend page writes [the same spec out](https://elicitjs.github.io/marks/trend.md#correlation). The widget keeps the inner plot square, so the line's angle on screen reads as `r`.

### Example: Line and cone

guides.quadrants draws the crosshair frame and the high and low labels of each variable.

Try: **Move** the pointer to aim the line, and **click**. Then **move** to open the cone, and **click** again.

```javascript
const chart = Elicit(
  widgets.lineCone({
    question: "What is the relationship?",
    xTitle: "Exercise amount",
    yTitle: "Body weight",
  }),
);
mount(chart.dom());
const out = document.createElement("div");
out.style.cssText = "font:12px ui-monospace,monospace";
const show = () => {
  const d = chart.getData()[0];
  out.textContent =
    "stage " +
    chart.getStage() +
    "  ·  r=" +
    d.r.toFixed(2) +
    "  spread=" +
    d.spread.toFixed(2);
};
chart.on("change", show);
chart.on("stage", show);
show();
mount(out);
```

## Ranking

`widgets.ranking` draws each option as a card. Drag a card to reorder the list. `rank()` on the card's body writes the new order each time the card crosses a slot, and the other cards shift by one place. The grabbed card follows the pointer, the other cards ease into their slots, and the grabbed card eases into its own slot when you let go. With reduced motion on, the cards step from slot to slot.

### Example: Ranking

The widget draws a card for each option, and a press anywhere on a card grabs the card.

Try: **Drag** a card up or down. The other cards move to make room.

```javascript
const chart = Elicit(
  widgets.ranking({
    question: "Rank these priorities",
    options: ["Cost", "Speed", "Quality", "Risk"],
  }),
);
mount(chart.dom());
```

A [`composite`](https://elicitjs.github.io/marks/composite.md) draws each card. A `rect` body carries the `rank()` edit, and `text` parts draw the rank and the label on the body. `motion: true` on the composite eases the card's parts when the order changes. The y channel encodes `rank` on a band scale of slots, and during a drag Elicit.js draws the grabbed card at the pointer along y. Any mark accepts `motion: true`, and [`spec.motion`](https://elicitjs.github.io/start.md#api) sets the duration.

### Example: The ranking written in the plain API

A composite draws each card, rank() on the body takes the drag, and motion: true eases the cards.

Try: **Drag** a card by its label. The label is inert, so the press reaches the body.

```javascript
// `widgets.ranking` expands to a spec like this one. A
// composite draws one card per row, a `rank` edit sits
// on the card's body, and `motion: true` on the
// composite eases the card.
const items = ["Cost", "Speed", "Quality", "Risk"];
const chart = Elicit({
  width: 420,
  height: 238,
  margins: {
    top: 34,
    right: 16,
    bottom: 4,
    left: 16,
  },
  axes: false,
  schema: {
    item: {
      type: "categorical",
      domain: items,
    },
    rank: {
      type: "ordinal",
      domain: [1, 2, 3, 4],
    },
  },
  // The band runs down the plot, so rank 1 is at the
  // top.
  scales: {
    y: {
      type: "band",
      padding: 0.17,
      range: [0, 200],
    },
  },
  data: items.map((item, i) => ({
    item,
    rank: i + 1,
  })),
  effects: {
    hovered: {
      outline: false,
      filter: null,
      stroke: "#94a3b8",
    },
    grabbed: {
      stroke: "#2563eb",
      strokeWidth: 1.5,
      cursor: "grabbing",
      filter:
        "drop-shadow(0 6px 9px rgba(15, 23, 42, 0.18))",
    },
  },
  marks: [
    composite({
      id: "card",
      motion: true,
      channels: {},
      parts: [
        // The body spans the plot and takes the drag.
        rect({
          height: 40,
          cornerRadius: 10,
          fill: "#ffffff",
          stroke: "#d5dbe5",
          channels: {
            y: {
              field: "rank",
              edit: rank({ cursor: "grab" }),
            },
          },
        }),
        // The rank and the label are inert, so a press
        // on them reaches the body.
        text({
          fill: "#2563eb",
          fontWeight: 600,
          channels: {
            x: { value: 20 },
            y: { field: "rank" },
            text: { field: "rank" },
          },
        }),
        text({
          fill: "#0f172a",
          fontSize: 13,
          channels: {
            x: { value: 40 },
            y: { field: "rank" },
            text: { field: "item" },
            textAnchor: { value: "start" },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Designs

A **design** sets how every widget draws its parts: the options, the answer inside an option, a slider's track, a ranking card and a bar. Elicit.js ships four designs, and a named theme selects each one:

- `ring`, the default design, draws rings on a track and the answer as a filled dot. The default theme selects `ring`.
- `theme: "survey"` selects `box`, which draws each option as an outlined box that holds a radio or a checkbox.
- `theme: "surveyBlocks"` selects `block`, which draws the options as soft blocks and turns the chosen block solid.
- `theme: "surveyLines"` selects `line`, which draws controls and hairlines and puts no box around an option.

Pass the theme to a widget, or call `setTheme("survey")` once to draw every widget with the survey theme. `box`, `block` and `line` stack the options of a multiple-choice question as a list. Every design keeps the same gestures, data and constraints.

### Example: theme: "survey"

The box design draws each option as an outlined box with a checkbox.

Try: **Click** a row to pick the option, and **click** the row again to take the pick back.

```javascript
// `theme: "survey"` draws each option as an outlined
// box that holds a checkbox, and stacks the options as
// a list.
const chart = Elicit(
  widgets.multipleChoice({
    question: "Which apply?",
    options: ["Fast", "Cheap", "Reliable", "Simple"],
    maxChoices: 2,
    value: ["Fast"],
    theme: "survey",
  }),
);
mount(chart.dom());
```

### Example: theme: "surveyBlocks"

The block design draws each option as a soft block, and the chosen block turns solid.

Try: **Hover** across the blocks to preview an answer, then **click** to set the answer.

```javascript
// `theme: "surveyBlocks"` draws the options as soft
// blocks, and the chosen block turns solid.
const chart = Elicit(
  widgets.likert({
    question: "This tool is easy to use",
    options: [
      "Strongly disagree",
      "Disagree",
      "Neutral",
      "Agree",
      "Strongly agree",
    ],
    value: "Agree",
    theme: "surveyBlocks",
  }),
);
mount(chart.dom());
```

### Example: theme: "surveyLines"

The line design draws a control for each option and hairlines between the rows.

Try: **Click** an option in each row to answer the question.

```javascript
// `theme: "surveyLines"` draws controls and hairlines,
// and puts no box around an option.
const chart = Elicit(
  widgets.matrix({
    question: "Rate each quality",
    questions: ["Easy to learn", "Fast", "Reliable"],
    options: ["Poor", "Fair", "Good", "Great"],
    value: [{ question: "Fast", option: "Great" }],
    theme: "surveyLines",
  }),
);
mount(chart.dom());
```

## Customising styles

Every widget accepts a `theme`, which restyles the answer ink, the chrome and the affordances together. See [Theming](https://elicitjs.github.io/theming.md). `theme.widget` holds the widget tokens. `design` names the design, and the other tokens set the colours and sizes that the design reads. Start from a named theme with `extends`, and change the tokens you need.

### Example: A ranking drawn with changed widget tokens

The theme sets extends: "survey" and changes the accent, tint, corner and rowHeight tokens.

Try: **Drag** a card. The card takes the new accent colour, corner and row height.

```javascript
// `extends: "survey"` starts from the survey theme, and
// `widget` changes four of its tokens: `accent`,
// `tint`, `corner` and `rowHeight`.
const chart = Elicit(
  widgets.ranking({
    question: "Rank these priorities",
    options: ["Cost", "Speed", "Quality", "Risk"],
    theme: {
      extends: "survey",
      widget: {
        accent: "#0f766e",
        tint: "#dff3f0",
        corner: 4,
        rowHeight: 36,
      },
    },
  }),
);
mount(chart.dom());
```

The `design` token and the colour tokens change independently, so any theme can use any design. `theme: { extends: "dark", widget: { design: "block" } }` draws blocks in the dark theme's colours.

### Example: A slider restyled by a theme

widgets.slider({ …, theme: themes.survey }) passes one theme object, which restyles the whole slider.

Try: **Drag** the knob. The slider responds as before, and only the look has changed.

```javascript
// `themes.survey` restyles this slider. The answer ink,
// the track and the labels all follow the theme. See
// /theming.
const chart = Elicit(
  widgets.slider({
    question: "How confident are you?",
    domain: [0, 100],
    value: 60,
    theme: themes.survey,
  }),
);
mount(chart.dom());
```

For a one-off change to a single widget, edit the widget's [plain-API version](#likert): repaint the answer mark or replace a guide. The edits and constraints stay the same.

## Adding a design

`authoring.registerDesign(name, design)` adds a design. The `design` object holds a drawer for each part that the design changes. Each drawer takes the box to draw in and the widget tokens, and returns [scene nodes](https://elicitjs.github.io/authoring.md#custom-mark) in plot pixels. Name the design to start from in `extends`, and the new design takes every part that it leaves out from that design. Every widget then draws with the new design when `theme.widget.design` names it.

### Example: A pill design

The pill design extends box, states two drawers, option and answer, and registers a theme named pill.

Try: **Click** a pill to pick the option. Then change `extends` to `"line"` to take the other parts from the line design.

```javascript
// A design states the parts that it changes, and takes
// the other parts from the design that `extends` names.
authoring.registerDesign("pill", {
  extends: "box",
  // `option` draws each option as a pill with the label
  // inside.
  option: (o, t) => [
    {
      type: "rect",
      x: o.x,
      y: o.y,
      width: o.width,
      height: o.height,
      rx: o.height / 2,
      fill: t.surface,
      stroke: o.selected ? t.accent : t.stroke,
      strokeWidth: 1,
    },
    authoring.labelNode(o.label, o.cx, o.cy, t, {
      width: o.width - 12,
      fill: o.selected ? t.onAccent : t.label,
    }),
  ],
  // `answer` returns a block that fills the chosen
  // pill, under the pill's label.
  answer: (o, t) => ({
    shape: "block",
    corner: o.height / 2,
  }),
  // `theme` registers `theme: "pill"` with the design's
  // own tokens.
  theme: {
    extends: "survey",
    widget: {
      accent: "#0f766e",
      optionHeight: 40,
      gap: 6,
    },
  },
});

const chart = Elicit(
  widgets.likert({
    question: "How often do you cycle to work?",
    options: [
      "Never",
      "Rarely",
      "Sometimes",
      "Often",
      "Daily",
    ],
    value: "Often",
    theme: "pill",
  }),
);
mount(chart.dom());
```

A design can state these parts:

- `option(o, t)` draws one option. `o` holds the option's box (`x`, `y`, `width`, `height`, `cx`, `cy`), its `label`, `selected`, `control` (`"radio"` or `"check"`) and `layout` (`"row"`, `"list"` or `"cell"` for a matrix).
- `answer(o, t)` returns the answer's ink as `{ shape: "dot" | "square" | "block", size, corner, left, top }`. A `block` fills the option. `left` and `top` place a dot or a square on the control.
- `grid(g, t)` draws the chrome around a whole matrix. `slots(l, t)` draws the lines between the slots of a ranking list.
- `track(s, t)` draws a slider's track from `x1`, `x2`, `y` and `at`, the value's pixel. `thumb(t)` returns the style of the slider's handle.
- `card(c, t)` returns a ranking card's parts, back to front: `body`, `badge`, `rank`, `label` and `grip`. Place each part with `left` or `right`, measured from the card's edge. The `body` part takes the drag, and the body's `hovered` and `grabbed` styles become the chart's [effects](https://elicitjs.github.io/effects.md).
- `bar(t)` returns the style of a bar in the widgets drawn on chart axes: `{ corner, fillOpacity, track }`.
- `list` stacks multiple choice as a list. `tiles` sizes the plot to the options from `optionHeight`, `rowHeight` and `gap`.
- `theme` registers a named theme under the design's name, so `theme: "pill"` selects both the design and the theme's tokens.

Read colours and sizes from the tokens `t`, so that a theme can change them. `authoring.labelNode`, `authoring.checkNode` and `authoring.controlNodes` draw the label, the tick and the empty control that the built-in designs share. A design holds functions, so register the design in JavaScript. A JSON spec then names the design like any built-in one: `"theme": "pill"`.

## More instruments

This section shows seven more widgets: allocation, probability tokens, intervals, histograms, regions, thermometers and labelled values. Each of the seven accepts `question`, `onChange`, `stage` and `theme`. A widget that takes a starting answer reads the answer from `value`, and a widget with a range reads the range from `domain`. `interval` starts from `value: { mean, lo, hi }`, and `region` starts from `value: { x1, x2, y1, y2 }` inside `domain: { x, y }`.

### Example: Allocation

maintainSum with strategy: "redistribute" spreads each change over the other bars, so the bars keep a fixed sum.

Try: **Drag** a bar. The other bars rebalance so that the total stays at 100.

```javascript
const chart = Elicit(
  widgets.allocation({
    question: "Allocate 100 points",
    options: ["A", "B", "C", "D"],
    total: 100,
  }),
);
mount(chart.dom());
```

### Example: Allocation that counts the points left

With strategy: "cap", each bar starts at 0 and the bars sum to at most the total. step: 1 snaps each share to a whole point, and labels: true writes each value above its bar.

Try: **Drag** up anywhere in a bar's column. The value above the bar follows the drag, and the count of points left at the top right drops. A bar stops when no points are left.

```javascript
// `strategy: "cap"` starts each bar at 0 and stops a
// drag at the points left. `step: 1` snaps each share
// to a whole point, and `labels` writes each bar's
// value above the bar.
const chart = Elicit(
  widgets.allocation({
    question: "Split 100 points among five factors",
    options: [
      "Cost",
      "Speed",
      "Safety",
      "Comfort",
      "Range",
    ],
    total: 100,
    strategy: "cap",
    step: 1,
    labels: true,
  }),
);
mount(chart.dom());
```

### Example: Region

A rect mark with a brushRect edit draws the 2-D region.

Try: **Drag** an edge or a corner to resize the region, or **drag** the body to move the region.

```javascript
const chart = Elicit(
  widgets.region({
    question: "Where do you expect the outcome?",
  }),
);
mount(chart.dom());
```

### Example: Interval

A drag on the mean moves the whole interval. A drag on a cap moves one end.

Try: **Drag** the centre, and lo and hi follow. **Drag** a cap, and the mean stays where it is.

```javascript
const chart = Elicit(
  widgets.interval({
    question: "Your estimate and range",
    value: {
      mean: 50,
      lo: 30,
      hi: 70,
    },
  }),
);
mount(chart.dom());
```

`interval` draws three `move()` handles on one row, and [constraints](https://elicitjs.github.io/constraints.md#follow) couple the handles. `follow` carries the caps with the mean, `ordering` keeps lo ≤ mean ≤ hi, and `clamp` holds all three values inside `domain`. `symmetric: true` adds the `symmetric` constraint, so a drag on one cap mirrors the other cap about the mean.

### Example: Symmetric interval

widgets.interval({ symmetric: true }) adds the symmetric constraint, so one cap mirrors the other about the mean.

Try: **Drag** a cap. The other cap moves the same distance the opposite way. **Drag** the centre, and the whole interval follows.

```javascript
const chart = Elicit(
  widgets.interval({
    question: "Your estimate, ± the same either way",
    value: {
      mean: 50,
      lo: 35,
      hi: 65,
    },
    symmetric: true,
  }),
);
mount(chart.dom());
```

### Example: Thermometer

A vertical bar draws one value. move({ pick: "probe" }) sets the value, and step: 5 snaps the value to steps of 5.

Try: **Drag** the bar, or **move** the pointer and **click**. The value snaps to the nearest step.

```javascript
const chart = Elicit(
  widgets.thermometer({
    question: "How likely is rain tomorrow?",
    domain: [0, 100],
    step: 5,
    value: 40,
  }),
);
mount(chart.dom());
```

### Example: Histogram

Each bar holds the count of one bin, and a drag on the bar sets the count.

Try: **Drag** a bar up or down to set its count.

```javascript
const chart = Elicit(
  widgets.histogram({
    question: "How many cups of coffee per day?",
    bins: ["0", "1", "2", "3", "4+"],
    domain: [0, 40],
  }),
);
mount(chart.dom());
```

### Example: Probability tokens

Stacked tokens show how likely each bin is. A create edit with pick: "probe" previews a ghost token, a click drops the token, and Alt-click removes a token.

Try: **Hover** a bin and **click** to drop a token. **Alt-click** a token to remove the token.

```javascript
const chart = Elicit(
  widgets.probabilityTokens({
    question:
      "Spread 20 tokens over the outcomes you expect",
    bins: ["Low", "Med", "High"],
    maxTokens: 20,
  }),
);
mount(chart.dom());
```

### Example: Labelled value

A text mark draws the number, and a drag on the number changes the value.

Try: **Drag** the number up or down.

```javascript
const chart = Elicit(
  widgets.labeledValue({
    question: "Your point estimate",
    value: 42,
    domain: [0, 100],
  }),
);
mount(chart.dom());
```
