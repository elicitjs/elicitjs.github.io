# Interaction effects

> Source: https://elicitjs.github.io/effects/ · Elicit.js 0.9.1-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

An **effect** restyles a mark while the mark's row is in an interaction state: hovered, selected, a drop target, or grabbed in a drag. Set effects in `effects: { ... }` on the `Elicit` spec. An effect paints over the mark and writes no data, so a data-driven `fill` returns when the state ends. To draw the rules that a gesture obeys, such as a `clamp`'s bounds, see [Edit guides](https://elicitjs.github.io/guides/edit.md).

## API reference

### `effects (on Elicit)`

Restyles marks by interaction state. Pass `effects` on `Elicit`, keyed by state. A state’s object merges over the defaults, so you set only the options you change. The theme’s `effects` sets the defaults that the spec’s `effects` overrides. An edit’s rules, such as constraint bounds, a pick’s reach and a handle’s track, are drawn by the edit’s `guide`.

```ts
effects: { hovered, selected, target, grabbed, motion }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `hovered` | `false \| object` | `brightness(0.94), 1.5 px outline` | Applies while the pointer is over the mark, or while a proximity pick resolves to the mark. Both draw the same effect. `false` turns the state off. |
| `selected` | `false \| object` | `2 px outline` | Applies while the mark’s row is in the selection, which `edit.select` and `chart.select` set. `selected` takes precedence over `hovered`. See [The default look of each state](#defaults). |
| `target` | `false \| object` | `outline #2563eb, padding 3` | Applies to the container that a dragged node would join if released now. See [Hierarchy](https://elicitjs.github.io/marks/hierarchy.md). |
| `grabbed` | `false \| string \| object` | `brightness(0.82)` | Applies while a drag holds the mark. A string sets the state’s `filter`. |
| `motion` | `boolean` | `on with a mute, neighbours or a linked hover` | Fades each change of state in and out over the spec’s `motion.duration`. `true` fades every state, and `false` switches every state at once. The fade is off when the spec sets `motion: false` or the reader’s system asks for reduced motion. |
| `<state>.filter` | `string \| null` | `brightness(0.94) on hovered, brightness(0.82) on grabbed` | A CSS filter, such as `brightness(0.82)`, on the mark’s own element while the state holds. `null` removes the state’s default filter. |
| `<state>.opacity · fill · stroke · strokeWidth · cursor` | `any` |   | Element props, applied as CSS properties. The props override the mark's paint while the state holds, and Elicit.js removes the props when the state ends. |
| `<state>.others` | `false \| { opacity, filter, fill, stroke, strokeWidth }` | `— (a linked hover: { opacity: 0.3 })` | The mute: a restyle for every mark in no state, while this state holds at least one row. `false` turns the mute off. |
| `<state>.neighbours` | `boolean` | `false` | Extends the highlight to the rows linked to the row in this state: a node's links and the nodes at their other ends, a link's two nodes, and every row nested inside a hierarchy node in the highlight. Applies to a dataset whose schema links rows, such as a network or a hierarchy. |
| `hovered.link` | `true \| 'receive' \| false` | `true with two or more charts on the dataset` | Whether this chart shares hover with the dataset. `true` sends this chart’s hover and shows the other charts’ hover. `'receive'` shows the other charts’ hover and sends none. `false` keeps hover in this chart. |
| `<state>.outline` | `false \| { color, darken, fallback, width, padding, dash, opacity }` | `{ color: 'auto', padding: 0 }, with width and opacity set by state` | An overlay traced on the mark’s edge, above every other layer. The outline traces a circle, an ellipse, a rect, a line or a path. When the whole of a composite is highlighted, one outline traces the silhouette of the composite’s parts. A text label takes an outline only when the spec sets `outline`, as a box around the label. `color: 'auto'` reads the mark’s fill, or the mark’s stroke when the fill is missing or near-white, and darkens the colour by `darken`. `darken` defaults to 0.6 for `hovered` and 1.5 for `selected`, and a negative value lightens. `'fill'` or `'stroke'` reads only that paint. A CSS colour sets the outline’s colour. A function `(color, node) => string` receives the darkened colour and returns the colour to paint. `fallback` sets the colour when the mark’s paint can’t be read. `padding` moves the trace out from the edge. `width` defaults to 1.5 px on `hovered` and to 2 px on `selected`. `opacity` defaults to 0.75 on `hovered` and to 0.9 on `selected`. |

Returns / emits: Elicit.js draws an effect as CSS properties on the mark’s element or as overlay nodes. An effect leaves the `fill` and `stroke` attributes that the mark’s channels write unchanged, so a data-driven style returns when the state ends.

## The parts of an effect

Four options set an effect, one for each question in this table:

| Question | Option | Default | | --- | --- | --- | | Which rows are in a state? | the state: `hovered`, `selected`, `target`, `grabbed` | set by the pointer and the selection | | How does a row in the state look? | the state's own options: element props and `outline` | [one look for each state](#defaults) | | How do the other rows look meanwhile? | `others`, the mute | unchanged | | Which rows count as in the state? | `neighbours`, and `hovered.link` across charts | the row itself, in this chart |

A state's own options set its **highlight**. The state's `others` option sets its **mute**, which restyles every row that is in no state while the state holds at least one row. Elicit.js never mutes a row that is in a state.

By default, `hovered` highlights only the editable mark under the pointer. When `hovered` sets `others` or `neighbours`, or when hover is linked across charts, `hovered` highlights the whole row: every mark that draws the row, including view-only marks. In a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md), a whole-row hover also highlights every row nested inside the hovered row, so the mute leaves a hovered container's contents unchanged.

`motion` sits beside the states and fades each change of state in and out. `motion` is on by default when a highlight changes other rows: a mute, `neighbours` or a linked hover. See [Fade in and out](#motion).

```js
effects: {
  // Highlight the hovered row and its linked rows,
  // and fade the other rows.
  hovered: {
    neighbours: true,
    others: { opacity: 0.2 },
  },
  selected: { outline: { width: 4 } },
  // Fade every state, including a plain hover.
  motion: true,
},
```

## The states

`effects` is keyed by state, and every state takes the same options.

- `hovered` applies when the pointer is over the mark, or when a proximity pick resolves to the mark. Pointing at a mark and a `pick: "nearest"` edit choosing the mark draw the same effect.
- `selected` applies when the mark's row is in the interface's selection.
- `target` outlines the container that a dragged node would join if you released the node now. See [Hierarchy](https://elicitjs.github.io/marks/hierarchy.md). The default outline is `#2563eb`, padded 3 px out from the edge.
- `grabbed` applies while you drag the mark, and defaults to the filter `brightness(0.82)`. A string sets the state's `filter`.

Set a state to `false` to turn the state off.

## The default look of each state

Every chart starts from these highlights:

| State | `filter` | `outline.color` | `outline.darken` | `outline.width` | `outline.opacity` | `outline.padding` | | --- | --- | --- | --- | --- | --- | --- | | `hovered` | `brightness(0.94)` | `"auto"` | 0.6 | 1.5 | 0.75 | 0 | | `selected` | none | `"auto"` | 1.5 | 2 | 0.9 | 0 | | `target` | none | `#2563eb` | — | 2.5 | 0.9 | 3 | | `grabbed` | `brightness(0.82)` | no outline | — | — | — | — |

A hovered mark darkens slightly and takes a thin outline. A grabbed mark darkens further. A selected mark keeps its paint and takes a thicker outline in a deeper shade.

The defaults belong to the [theme](https://elicitjs.github.io/theming.md#highlights), under `theme.effects`. Three places change the defaults:

- `effects` on the spec sets the highlights of one chart, and overrides the theme.
- `theme: { effects }` on the spec sets the highlights as part of a theme object that charts can share.
- `setTheme({ effects })` sets the highlights of every chart built after the call.

All three take the same options and merge option by option, so an option you leave out keeps its default. `hovered: { outline: { width: 3 } }` widens the outline and keeps the darkening. Set `filter: null` to remove the darkening, and `outline: false` to remove the outline.

```js
effects: {
  hovered: {
    // Leave the hovered mark's paint unchanged.
    filter: null,
    outline: {
      width: 3,
      opacity: 1,
    },
  },
},
```

## Hover on an editable mark

`hovered` applies to every editable mark by default, with or without a `pick`. Point at a draggable bar, and the bar darkens and takes an outline before you press.

### Example: Draggable bars highlighted on hover

The bar mark sets one move() edit on y and no effects, so the hover highlight comes from the defaults.

Try: **Move** the pointer across the bars without pressing. The bar under the pointer darkens slightly and takes a thin outline. Then **drag** a bar.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 28,
    left: 34,
  },
  data: [
    { cat: "A", n: 62 },
    { cat: "B", n: 38 },
    { cat: "C", n: 81 },
    { cat: "D", n: 24 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    bar({
      channels: {
        x: { field: "cat" },
        // A direct-pick edit: you press on the bar
        // itself. `hovered` outlines the bar like any
        // other editable mark.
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

## Highlighting with element props and outlines

A state's highlight paints in two ways, element props and an outline, and a state can use both at once.

**Element props** restyle the mark itself: `filter`, `opacity`, `fill`, `stroke`, `strokeWidth` and `cursor`. Element props override the mark's own paint while the state holds, and the mark's paint returns when the state ends. Every prop paints in both [renderers](https://elicitjs.github.io/renderers.md). Safari applies no CSS `filter` to a shape inside an SVG, so Safari draws a default hover as an outline alone, and draws no change on a grabbed mark. Set `renderer: "canvas"` for a chart whose `filter` must show in Safari.

**`outline`** draws an overlay on the mark's edge, above every other layer. `outline` takes `color`, `darken`, `fallback`, `width`, `padding`, `dash` and `opacity`. The outline traces the mark's shape: a ring around a circle or an ellipse, a box around a rect with the rect's corner radius, the segment of a tick, and the path itself for an arc slice, a line or a polygon. `padding` moves the trace out from the edge and defaults to 0.

When a row's highlight covers a whole [glyph](https://elicitjs.github.io/marks/composite.md), Elicit.js draws one outline around the glyph's silhouette, in the colour of the glyph's largest filled part. A selected row and a whole-row hover highlight the whole glyph. A hover also highlights the whole glyph when the pointer is on the part that takes the composite's own edits. If one part contains all the others, as a face's head does, the outline traces that part. When the pointer is on a part that carries an edit of its own, `hovered` outlines only that part, which shows the handle that a drag would grab.

A text label takes no outline by default. The cursor change and the default `filter` show the label's hover. Set `outline` on a state in `effects` to draw a box around each label in that state. The outline of a whole glyph leaves out the glyph's labels, unless the glyph draws only text.

With the default `color: "auto"`, the outline takes the mark's fill, or the mark's stroke when the fill is missing or near-white, and darkens the colour by `darken`. `darken` defaults to 0.6 for `hovered` and 1.5 for `selected`, and a negative value lightens. The [`dark` theme](https://elicitjs.github.io/theming.md#dark) sets negative values, so an outline shows against the dark background. A teal bar takes a deep teal outline, and a coral dot a deep coral outline. `color` also takes these values:

- `"fill"` or `"stroke"` reads only that paint, darkened.
- A CSS colour sets the outline to that colour, without `darken`.
- A function `(color, node) => string` receives the darkened colour and returns the colour to paint.

`fallback` sets the colour when Elicit.js can't read the mark's paint, such as a gradient fill, and defaults to `#475569`.

Element props restyle the mark's own element, so the props move with the mark. An outline copies the mark's rotation: rotate a mark with an [`angle` channel](https://elicitjs.github.io/marks/point.md#angle), and the outline turns with the mark. Proximity picking measures the same rotated shape, so the outlined mark is the mark that a drag grabs.

### Example: Hover drawn with element props and with an outline

The left chart brightens the hovered dot and widens its stroke with element props. The right chart sets filter: null, which leaves the dot's paint unchanged, and draws a dashed ring around the dot. In both charts, group sets each dot's fill.

Try: **Hover** a dot in each chart. The left dot brightens, and the right dot takes a ring.

```javascript
// Every state paints in two ways. Element props
// (`filter`, `opacity`, `fill`, `stroke`,
// `strokeWidth`, `cursor`) restyle the mark itself and
// leave the mark's own paint attributes unchanged. An
// `outline` draws an overlay around the mark, above
// every layer.
//
// The left chart uses element props, and the right
// chart uses an outline. In both charts, the `group`
// field sets each dot's fill.
const rows = [
  { x: 22, y: 34, group: "a" },
  { x: 50, y: 66, group: "b" },
  { x: 78, y: 40, group: "a" },
];
const schema = {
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
    domain: ["a", "b"],
  },
};
const dots = () =>
  point({
    size: 11,
    channels: {
      x: {
        field: "x",
        edit: move(),
      },
      y: {
        field: "y",
        edit: move(),
      },
      fill: { field: "group" },
    },
  });

// Element props brighten the dot and widen its stroke,
// with no overlay.
mount(
  Elicit({
    width: 300,
    height: 220,
    margins: {
      top: 14,
      right: 14,
      bottom: 26,
      left: 30,
    },
    data: rows,
    schema,
    effects: {
      hovered: {
        filter: "brightness(1.25)",
        strokeWidth: 4,
      },
      grabbed: { filter: "brightness(0.8)" },
      selected: false,
    },
    marks: [dots()],
  }).dom(),
);

// `filter: null` turns off the default darkening, so
// the dot keeps its paint and only takes a ring.
mount(
  Elicit({
    width: 300,
    height: 220,
    margins: {
      top: 14,
      right: 14,
      bottom: 26,
      left: 30,
    },
    data: rows,
    schema,
    effects: {
      hovered: {
        filter: null,
        outline: {
          color: "#20555A",
          width: 2,
          padding: 7,
          dash: "3 3",
          opacity: 0.9,
        },
      },
      selected: false,
    },
    marks: [dots()],
  }).dom(),
);
```

## Hovered and selected together

`selected` takes precedence over `hovered`: a selected mark draws as selected while you hover the mark. Give the two states different weights. `hovered` shows which mark a gesture would take, and `selected` shows which mark you picked.

The interface holds the selection apart from the data, so `edit.select` leaves the rows unchanged. See [Editing a selected item](https://elicitjs.github.io/marks/legend.md#dynamic-target).

### Example: A thin hover outline and a thick selection outline

select({ when: when.alt }) selects on Alt-click, so a plain press still drags. hovered draws a thin outline in a light shade, and selected draws a thick outline in a deep shade.

Try: **Alt-click** a bar to select the bar. **Hover** the other bars, then **drag** any bar.

```javascript
const chart = Elicit({
  width: 380,
  height: 250,
  margins: {
    top: 14,
    right: 14,
    bottom: 28,
    left: 34,
  },
  data: [
    { cat: "A", n: 62 },
    { cat: "B", n: 38 },
    { cat: "C", n: 81 },
    { cat: "D", n: 24 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  // `hovered` shows which bar a gesture would take, and
  // `selected` shows which bar you picked. `selected`
  // takes precedence over `hovered`. Both states keep
  // the default `color: "auto"`, a shade of the bar's
  // own colour, and `darken` sets how deep the shade
  // is.
  effects: {
    hovered: {
      outline: {
        darken: 0.3,
        width: 2,
      },
    },
    selected: {
      outline: {
        darken: 2,
        width: 4,
      },
    },
    grabbed: { filter: "brightness(0.85)" },
  },
  marks: [
    bar({
      channels: {
        x: { field: "cat" },
        y: {
          field: "n",
          edit: move(),
        },
      },
      // The interface holds the selection apart from
      // the data, so `select` leaves the rows
      // unchanged. `when.alt` selects on Alt-click, so
      // a plain press still drags.
      edits: [select({ when: when.alt })],
    }),
  ],
});
mount(chart.dom());
```

## Highlight and mute

A state's own options set the highlight, the look of a mark in that state. The state's `others` option sets the mute, which restyles every mark that is in no state while the state holds at least one row. `others` takes the element props `opacity`, `filter`, `fill`, `stroke` and `strokeWidth`.

Every state takes `others`. On `selected`, `others` keeps the unselected marks muted until you clear the selection.

### Example: Fading the unselected bars

selected keeps its default outline, and others: { opacity: 0.25 } fades the unselected bars.

Try: **Click** a bar to select the bar. **Click** the bar again to clear the selection.

```javascript
const chart = Elicit({
  width: 380,
  height: 250,
  margins: {
    top: 14,
    right: 14,
    bottom: 28,
    left: 34,
  },
  data: [
    { cat: "A", n: 62 },
    { cat: "B", n: 38 },
    { cat: "C", n: 81 },
    { cat: "D", n: 24 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  // `others` styles the bars that are in no state while
  // one bar is selected.
  effects: { selected: { others: { opacity: 0.25 } } },
  marks: [
    bar({
      channels: {
        x: { field: "cat" },
        y: { field: "n" },
      },
      edits: [select({ toggle: true })],
    }),
  ],
});
mount(chart.dom());
```

`others` on `hovered` makes hover apply to the whole row, so every mark that draws the row takes the highlight, including view-only marks.

## Neighbours in a network

`neighbours: true` extends a state's highlight to the rows linked to the state's row. Hover a node, and the highlight covers the node's links and the nodes at their other ends. Hover a link, and the highlight covers the link's two nodes. In a [hierarchy](https://elicitjs.github.io/marks/hierarchy.md), each node in the highlight also brings every row nested inside the node, so a container highlighted across a link highlights its contents too. In a [sets chart](https://elicitjs.github.io/marks/sets.md), hovering a set highlights the set's members, and hovering an item highlights the sets that hold the item.

`neighbours` applies to a dataset whose schema links rows, such as a network dataset with a links table. On a dataset that links no rows, `neighbours` changes nothing and Elicit.js logs a warning.

### Example: Highlighting a factor's links and neighbours on hover

neighbours highlights the hovered factor's links and the factors at their other ends. others fades every other node and link to 0.2 opacity.

Try: **Hover** a factor, then a link. The highlight covers the factor's links and neighbours, then the link's two factors.

```javascript
// The nodes table holds the factors, and the links
// table holds which factor causes which.
const chart = Elicit({
  width: 440,
  height: 260,
  margins: {
    top: 24,
    right: 44,
    bottom: 24,
    left: 44,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: {
          type: "categorical",
          key: true,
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
      links: {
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
    nodes: [
      { id: "Interest rates", x: 16, y: 80 },
      { id: "Migration", x: 16, y: 20 },
      { id: "New supply", x: 50, y: 88 },
      { id: "Speculation", x: 50, y: 12 },
      { id: "House prices", x: 84, y: 50 },
    ],
    links: [
      {
        source: "Interest rates",
        target: "House prices",
      },
      {
        source: "Interest rates",
        target: "New supply",
      },
      { source: "Migration", target: "House prices" },
      { source: "Speculation", target: "House prices" },
    ],
  },
  // Hovering a factor highlights the factor's links and
  // neighbours, and fades every other row.
  effects: {
    hovered: {
      neighbours: true,
      others: { opacity: 0.2 },
    },
  },
  marks: [
    link({
      inset: 3,
      stroke: "#94A5B3",
      strokeWidth: 1.5,
    }),
    node({
      fill: "#50AEB7",
      size: 9,
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        text: { field: "id" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Hover across charts

`hovered` takes one more option, `link`, which shares the chart's hover with the dataset. With `link: true`, a row hovered in one chart is highlighted in every chart on the dataset, and the other rows fade to opacity 0.3. `hovered.others` replaces that mute. `link` defaults to `true` when two or more charts draw the dataset. `link: 'receive'` shows the other charts' hover and sends none, and `link: false` keeps hover in this chart. See [Linked hover](https://elicitjs.github.io/dataset.md#hover).

## Fade in and out

`effects.motion` fades each change of state in and out, in place of an instant switch. The highlight, the outline and the mute all ease, and a row that leaves a state fades out.

`effects.motion` is on by default when a highlight also changes other rows: a state with `others` or `neighbours`, or a hover linked across charts. A plain hover switches at once. `motion: true` fades every state, and `motion: false` switches every state at once.

The fade lasts the spec's `motion.duration`, which defaults to 220 ms. `motion: false` on the spec turns the fade off along with the rest of the chart's motion. A reader's system setting for reduced motion also turns the fade off. Only the drawing fades. The data and the selection change at once.

### Example: A linked hover that fades

Two charts draw one dataset, so their hover is linked. A district hovered in either chart is highlighted in both, and the other rows fade to 0.2 opacity.

Try: **Move** the pointer across the bars, then across the dots. The highlight and the fade ease in both charts.

```javascript
// Each of the six districts has a rent and an income.
const ds = Elicit.dataset({
  schema: {
    district: {
      type: "categorical",
      domain: [
        "Ash",
        "Birch",
        "Cedar",
        "Dale",
        "Elm",
        "Fern",
      ],
    },
    rent: {
      type: "quantitative",
      domain: [0, 3000],
    },
    income: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  data: [
    { district: "Ash", rent: 2400, income: 82 },
    { district: "Birch", rent: 1500, income: 48 },
    { district: "Cedar", rent: 1900, income: 71 },
    { district: "Dale", rent: 900, income: 35 },
    { district: "Elm", rent: 2100, income: 55 },
    { district: "Fern", rent: 1200, income: 62 },
  ],
});

// Two charts on one dataset link their hover. Both
// charts mute the other rows, so both charts fade in
// and out by default.
const bars = ds.chart({
  width: 440,
  height: 200,
  margins: {
    top: 10,
    right: 16,
    bottom: 30,
    left: 44,
  },
  axes: { y: { title: "Rent" } },
  effects: { hovered: { others: { opacity: 0.2 } } },
  marks: [
    bar({
      fill: "#50AEB7",
      channels: {
        x: { field: "district" },
        y: {
          field: "rent",
          edit: move(),
        },
      },
    }),
  ],
});

const scatter = ds.chart({
  width: 440,
  height: 220,
  margins: {
    top: 10,
    right: 16,
    bottom: 36,
    left: 44,
  },
  axes: {
    x: { title: "Income" },
    y: { title: "Rent" },
  },
  effects: { hovered: { others: { opacity: 0.2 } } },
  marks: [
    point({
      fill: "#F4A259",
      size: 7,
      channels: {
        x: { field: "income" },
        y: { field: "rent" },
      },
    }),
  ],
});

mount(bars.dom());
mount(scatter.dom());
```

Set `effects: { motion: false }` on a chart to switch the chart's states at once.

To fade the [UI layer](https://elicitjs.github.io/ui.md#motion) too, pass `{ motion: true }` to `ui.attach`.

## Switching a state off

`false` turns a state off. Turn a state off where the mark reads clearly without the state's feedback, such as a dense grid where an outline on each cell adds clutter.

### Example: Bars with feedback only while dragged

hovered: false and selected: false turn both states off, so only the grabbed filter shows, during a drag.

Try: **Hover** a bar, then **drag** the bar. The bar darkens only while you drag.

```javascript
// `false` turns a state off. Hover and selection are
// off here, so only the `grabbed` filter shows, during
// a drag.
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 14,
    right: 14,
    bottom: 28,
    left: 34,
  },
  data: [
    { cat: "A", n: 62 },
    { cat: "B", n: 38 },
    { cat: "C", n: 81 },
    { cat: "D", n: 24 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  effects: {
    hovered: false,
    selected: false,
    grabbed: {
      filter: "brightness(0.78) saturate(1.4)",
    },
  },
  marks: [
    bar({
      channels: {
        x: { field: "cat" },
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

## Hover and proximity drawing the same outline

A `pick: "nearest"` edit draws a ring and an outline. The ring is the pick's `catchment`, a [guide](https://elicitjs.github.io/guides/edit.md#parts) on the edit. The highlight on the resolved dot is the `hovered` effect, the same effect that pointing at a mark draws.

### Example: A proximity pick that outlines the nearest dot

move with pick: "nearest" and threshold: 45 resolves the pointer to the nearest dot within 45 px and outlines that dot. guide: true draws the catchment ring.

Try: **Move** near a dot to outline the dot. **Drag** from empty space to move the nearest dot.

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

## Restyled effects

This example restyles the proximity pick above. The states' styles go in `effects`. The ring's style goes in the edit's `guide: { catchment }`, because the ring describes the pick, not a state of the mark. The outlines draw as overlays, so the dots' own `fill` stays unchanged.

### Example: A proximity pick with restyled effects and ring

hovered draws a fixed-colour outline padded 8 px out from the dot, and selected sets a thicker outline. grabbed lightens the dot with brightness(1.08). guide: { catchment } draws the ring as a dotted line.

Try: **Move** near a dot to see the padded outline and the dotted ring, then **drag** the dot.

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
  // Effects restyle a mark by interaction state. Each
  // state takes element props (`filter`, `opacity`,
  // `fill`, `stroke`, `strokeWidth`, `cursor`), which
  // Elicit.js applies as CSS over the mark's own paint,
  // and an `outline` overlay.
  effects: {
    hovered: {
      outline: {
        color: "#50AEB7",
        width: 2,
        padding: 8,
        opacity: 0.7,
      },
    },
    selected: {
      outline: {
        color: "#50AEB7",
        width: 4,
        padding: 8,
        opacity: 1,
      },
    },
    grabbed: { filter: "brightness(1.08)" },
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
      // The catchment ring is a guide that shows the
      // pick's reach, so the ring is styled in the
      // edit's `guide`, not in `effects`.
      edits: [
        move({
          channels: ["x", "y"],
          pick: "nearest",
          threshold: 45,
          guide: {
            catchment: {
              color: "#50AEB7",
              dash: "1 3",
              width: 1.5,
              opacity: 0.5,
            },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```
