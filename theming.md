# Theming & style

> Source: https://elicitjs.github.io/theming/ · Elicit.js 0.9.1-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

The **theme** sets every default colour, font and affordance token that a chart draws with. Pass a partial `theme` on `Elicit` or on any widget. Elicit.js deep-merges the partial over the built-in defaults, so you name only the tokens you change. A per-datum paint channel (`fill`, `stroke`) overrides any theme token. A theme also sets how a hovered, selected or grabbed mark looks: see [Highlights](#highlights). Elicit.js ships twenty [named themes](https://elicitjs.github.io/theming/themes.md): `theme: "nyt"` restyles a whole chart by name.

## API reference

### `theme (on Elicit)`

The style tokens of a chart, passed as `theme` on `Elicit` or on any widget. Elicit.js deep-merges the partial over the built-in `DEFAULT_THEME`, so you name only the tokens you change. The most specific setting applies: a per-datum channel or a mark option overrides `theme.marks[name]`, `theme.marks[name]` overrides the theme token, and the theme token overrides the renderer default.

```ts
theme: { extends, ink, accent, muted, handle, handleStroke, background, palette, ramp, diverging,
         font, title, subtitle, caption, axis, grid, panel, bandPadding, guide, constraint,
         effects, ghost, widget, ui, marks }
theme: "nyt"   // a named theme — see /theming/themes
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `ink` | `string` | `steelblue` | The primary mark colour. Every mark without a paint channel of its own draws in `ink`: bar, point, line, area, rect and the others. |
| `accent` | `string` | `#2563eb` | The colour of interactive emphasis: draggable handles, a committed survey answer and the handle of an editable axis. |
| `muted` | `string` | `#9ca3af` | The secondary colour, for a de-emphasised mark or a supporting label. `muted` also paints a value outside a closed colour domain. |
| `handle / handleStroke` | `string` | `#2563eb / #fff` | `handle` fills a drag grip, and `handleStroke` draws the grip’s rim. A `line` or `area` fills its grips with the series’ own colour and keeps `handleStroke` as the rim. A mark’s own `handleColor` overrides the grip’s fill. |
| `background` | `string \| null` | `null` | The chart’s backdrop, set as the CSS background of the svg or the canvas, margins included. `null` leaves the chart transparent, so the host page shows through. Set `background` for a dark chart that paints its own surface, as `themes.dark` does. |
| `palette / ramp / diverging` | `string[]` | `Tableau10 · blues · RdBu` | The default colours for a `fill` or `stroke` channel that names no range or scheme: `palette` for categories, `ramp` for a sequential scale and `diverging` for a diverging scale. |
| `font` | `{ family, size, labelSize, titleSize }` | `family: null, size: 10` | `family` sets the typeface. Elicit.js sets a non-null `family` on the root svg, and the canvas renderer draws with it, so every label takes the family. `null` draws text in the host page’s font. `size` sets the base text size. `labelSize` sets the size of a guide’s label (a rule’s label, a tip, a crosshair’s readout) when the guide sets no `fontSize`. `titleSize` sets the size of an axis title when neither the axis nor `axis.titleFontSize` sets one. Both default to `null`: `labelSize` then draws one px above `size`, and `titleSize` one px above the axis’s `fontSize`. |
| `extends` | `theme name` |   | Starts the theme from a [named theme](https://elicitjs.github.io/theming/themes.md), and deep-merges the rest of the object over the named theme. A bare string (`theme: "nyt"`) equals `{ extends: "nyt" }`. |
| `axis` | `{ stroke, strokeWidth, line, tickSize, tickPadding, labelFill, fontSize, fontFamily, fontWeight, labelAngle, labelAlign, labelOffset, titleFill, titleFontSize, titleFontWeight, titlePadding, titleAnchor, handle, discrete, continuous }` | `grey spine, 6px ticks` | The axis chrome. Each token is also an [`axis()` option](https://elicitjs.github.io/marks/axes.md#styling) of the same name, and the option overrides the token. `line: false` removes the spine, and `tickSize: 0` removes the ticks. `discrete` and `continuous` override any token on axes of that kind: `{ continuous: { line: false } }` removes the spine of the value axis and keeps the spine of the category axis. |
| `grid` | `{ stroke, strokeWidth, strokeDash, opacity, show, zero, bandPosition }` | `show: "none"` | The gridline paint. `show` picks which axes get a grid when the chart asks for none: `"none"`, `"value"` (the axis the value runs along), `"continuous"` or `"all"`. `zero` draws an emphasised line at 0, styled by `{ stroke, strokeWidth, strokeDash }`. `bandPosition` places the gridlines of a band axis at that fraction of each band, and `bandPosition: null` places the gridlines at the centre of each band. |
| `panel` | `{ fill, stroke, strokeWidth }` | `none` | `fill` paints the plot area under the grid, and `stroke` draws a frame around the plot area. `background` paints the margins as well. |
| `bandPadding` | `number` | `0.1` | The gap between bars on a band axis, as a fraction of the step. A channel’s `scale: { padding }` overrides `bandPadding`. |
| `guide` | `{ rule, region, legend, bounds, catchment, track, annotate }` | `neutral greys` | The paint of guides. Write a dash pattern as `strokeDash`, as in `guide: { rule: { strokeDash: "5 4" } }`. `legend` also takes `swatchSize`, `gap`, `swatchRadius` (half of `swatchSize` draws round chips) and `titleFontWeight`. |
| `title / subtitle / caption` | `{ fill, fontSize, fontWeight, fontFamily, fontStyle }` | `fontSize 16 (weight 600) / 12 / 11` | The text style of the spec’s [`title`, `subtitle` and `caption`](#titles). A `null` `fill`, the default, takes `axis.labelFill`. |
| `constraint` | `{ color }` | `#e4572e` | The colour in which an edit’s [guide](https://elicitjs.github.io/guides/edit.md) draws its bounds, catchment and track. A per-edit `guide: { color }` overrides `constraint.color`. |
| `effects` | `object` | `see Highlights` | The default look of a mark in each interaction state, keyed by `hovered`, `selected`, `target` and `grabbed`. Takes the same options as the [`effects`](https://elicitjs.github.io/effects.md) option on the spec, which overrides the theme option by option. See [Highlights](#highlights). |
| `ghost` | `{ opacity, fill, stroke, strokeDash }` | `opacity: 0.45` | The style of a [probe](https://elicitjs.github.io/editing/probe.md) preview. A ghost multiplies its opacity by `opacity`, and a non-null `fill`, `stroke` or `strokeDash` replaces the committed paint. |
| `widget` | `object` | `survey tokens` | The widget tokens. `design` names how the [widgets](https://elicitjs.github.io/widgets.md#designs) are drawn, and the other tokens set the colours and sizes that the design reads. [Widgets](https://elicitjs.github.io/widgets.md) lists every token. |
| `ui` | `{ surface, ink, muted, border, accent, danger, shadow, radius, size, gap, fontSize }` | `white surface, #2563eb accent, 22px buttons` | The colours and sizes of the [UI layer](https://elicitjs.github.io/ui.md): its menus, icon buttons and grips. `surface` fills a menu or a button, `ink` draws labels and icons, and `muted` draws a heading or an unavailable item. `accent` marks hover, focus and the active icon, and `danger` marks an action that removes. `radius` sets a menu’s corner radius, `size` sets the side of an icon button, and `gap` sets the space between a mark and the controls beside the mark, all in px. Elicit.js hands the tokens to the layer as CSS variables. |
| `marks` | `Record<mark, style>` | `{}` | Default style overrides for single marks, keyed by mark name, such as `{ bar: { fill: "crimson" } }`. Besides paint, `bar.cornerRadius` and `rect.cornerRadius` set a corner radius, and `point.size` sets a radius. |

### `themes`

The twenty [named themes](https://elicitjs.github.io/theming/themes.md): `default`, `survey`, `surveyBlocks`, `surveyLines`, `dark` and `dd`, and fourteen house styles from [Flint](https://github.com/microsoft/flint-chart). Each named theme is a partial theme. Pass the object or its name as `theme`, or start a theme from one with `extends`.

```ts
themes.default · survey · dark
themes.nyt · economist · bbc · datawrapper
themes.swiss · nature · deStijl
themes.mckinsey · powerbi · powerbiLight
themes.apple · material · pop · cartoon
```

### `setTheme(partial)`

Sets the application-wide default theme, as a partial or a theme’s name. Every chart created after the call starts from that theme, and a chart’s own `theme` deep-merges over it. Pass `null` to restore the built-in theme.

No JSON form: this is called in JavaScript.

```ts
setTheme(themes.survey)
setTheme('economist')
setTheme({ ink: '#4f46e5' })
setTheme(null)
```

## A themed instrument

`themes.survey` restyles the survey [widgets](https://elicitjs.github.io/widgets.md). Pass `themes.survey` as a widget's `theme` to restyle the answer ink and the chrome. The widget's gestures stay the same.

The survey themes also set the widgets' [design](https://elicitjs.github.io/widgets.md#designs): `survey` draws outlined boxes, `surveyBlocks` draws filled blocks, and `surveyLines` draws hairlines. `theme.widget` holds the widget tokens: `design` names the design, and the other tokens set the colours and sizes that the design reads.

### Example: The survey theme

The likert widget takes theme: themes.survey, which sets its answer ink, its chrome and its box design.

Try: **Click** an option to answer. The chosen option takes the survey theme's indigo accent.

```javascript
// `themes.survey` restyles the answer ink, the chrome,
// and the widget's boxes, rings and labels.
const chart = Elicit(
  widgets.likert({
    question: "How satisfied are you with the result?",
    options: [
      "Very low",
      "Low",
      "Neutral",
      "High",
      "Very high",
    ],
    theme: themes.survey,
  }),
);
mount(chart.dom());
```

## Dark mode

The `background` token paints the chart's surface, margins included. `themes.dark` sets `background` to a dark slate and draws light ink, light labels and a slate grid, so a dark chart needs no CSS from the host page. The hover and selection outlines take a lighter shade of the mark's colour, where the light themes take a darker shade. Change only `theme` to draw the same spec light or dark.

### Example: A bar chart drawn with themes.dark

themes.dark paints a slate background behind the plot and the margins, and draws the bars, the axes and the grid in light colours.

Try: **Drag** a bar up or down to set its value.

```javascript
// `themes.dark` sets a `background` token, so the chart
// paints its own dark surface and needs no CSS from the
// host page. Change only `theme` to draw this spec
// light.
const chart = Elicit({
  width: 440,
  height: 240,
  margins: {
    top: 20,
    right: 20,
    bottom: 30,
    left: 36,
  },
  data: [
    { cat: "A", n: 30 },
    { cat: "B", n: 55 },
    { cat: "C", n: 40 },
    { cat: "D", n: 22 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  theme: themes.dark,
  axes: {
    x: {},
    y: { grid: true },
  },
  marks: [
    barY({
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

## A theme on a plain chart

Elicit.js deep-merges a theme object into the defaults: a nested object merges key by key, and an array or a single value replaces the default. `ink` sets the primary mark colour, which every mark without a paint channel of its own draws in. The `axis` and `grid` tokens style the chrome. A token you leave out keeps its default.

### Example: A bar chart restyled by ink, axis and grid tokens

ink recolours the bars. axis recolours the axis lines and the labels, and grid recolours the gridlines.

Try: **Drag** a bar up or down to set its value.

```javascript
// `ink` recolours every mark that has no paint channel
// of its own. `axis` and `grid` recolour the chrome. A
// token left out keeps its default.
const chart = Elicit({
  width: 440,
  height: 240,
  margins: {
    top: 20,
    right: 20,
    bottom: 30,
    left: 36,
  },
  data: [
    { cat: "A", n: 30 },
    { cat: "B", n: 55 },
    { cat: "C", n: 40 },
    { cat: "D", n: 22 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  theme: {
    ink: "#EE7B5E",
    axis: {
      stroke: "#BCC9D4",
      labelFill: "light-dark(#586D80, #93A8BC)",
    },
    grid: { stroke: "light-dark(#EDF7F8, #21374C)" },
  },
  axes: {
    x: {},
    y: { grid: true },
  },
  marks: [
    barY({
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

## Axes, grids and the plot panel

The `axis` tokens style every axis:

- `stroke` and `strokeWidth` set the colour and the width of the spine and the ticks.
- `line: false` removes the spine and keeps the ticks and the labels.
- `tickSize` sets the tick length in px. `tickSize: 0` draws no ticks.
- `tickPadding` sets the gap between a tick and its label, in px.
- `labelAngle` rotates the labels, in degrees counter-clockwise.

Each `axis` token is also an [`axis()` option](https://elicitjs.github.io/marks/axes.md#styling) of the same name, and the option overrides the token. `grid.show` draws gridlines on the axes that Elicit.js adds for you, with no `grid()` element. `panel.fill` paints the plot area under the grid, and `panel.stroke` draws a frame around the plot area. `background` paints the margins as well as the plot area. `bandPadding` sets the gap between bars.

### Example: A grey panel under white gridlines

The theme's panel, grid, axis, bandPadding and ink tokens draw this look. The bar mark sets no style of its own.

Try: **Drag** a bar up or down to set its value.

```javascript
// The theme's tokens alone draw a ggplot2 look: a grey
// panel under white gridlines, short ticks with no
// spine, and wider gaps between the bars.
const chart = Elicit({
  width: 440,
  height: 260,
  theme: {
    panel: { fill: "#EAF0F4" },
    grid: {
      stroke: "#ffffff",
      strokeWidth: 1.2,
      show: "all",
    },
    axis: {
      line: false,
      tickSize: 3,
      stroke: "light-dark(#14283A, #EAF0F4)",
      labelFill: "light-dark(#46596B, #BCC9D4)",
    },
    bandPadding: 0.35,
    ink: "#46596B",
  },
  data: [
    { cat: "A", n: 30 },
    { cat: "B", n: 55 },
    { cat: "C", n: 40 },
    { cat: "D", n: 22 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  axes: { y: { title: "count" } },
  marks: [
    barY({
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

`axis.discrete` overrides any `axis` token on a category axis, and `axis.continuous` overrides any `axis` token on a value axis. Use the two to remove the spine from the value axis and keep the spine under the categories. `grid.show: "value"` draws gridlines on the value axis: the continuous axis, or y when both axes are continuous. `grid.zero` draws an emphasised line at 0.

### Example: Axes styled by kind, with a rule at zero

axis.discrete draws a spine under the quarters, and axis.continuous removes the spine from the value axis. grid.show: "value" draws dotted gridlines across the values, and grid.zero draws a rule at 0.

Try: **Drag** the Q2 bar above zero. The bar crosses the rule at 0.

```javascript
// `axis.discrete` styles the category axis, and
// `axis.continuous` styles the value axis, so only the
// category axis draws a spine. `grid.show: "value"`
// draws dotted gridlines on the value axis, and
// `grid.zero` draws a rule at 0.
const chart = Elicit({
  width: 440,
  height: 260,
  theme: {
    axis: {
      tickSize: 0,
      tickPadding: 6,
      discrete: {
        line: true,
        stroke: "#20555A",
      },
      continuous: { line: false },
    },
    grid: {
      show: "value",
      strokeDash: "1 3",
      stroke: "#94A5B3",
      zero: {
        stroke: "#20555A",
        strokeWidth: 1.5,
      },
    },
  },
  data: [
    { q: "Q1", d: 12 },
    { q: "Q2", d: -8 },
    { q: "Q3", d: 20 },
    { q: "Q4", d: 5 },
  ],
  schema: {
    q: {
      type: "categorical",
      domain: ["Q1", "Q2", "Q3", "Q4"],
    },
    d: {
      type: "quantitative",
      domain: [-20, 30],
    },
  },
  marks: [
    barY({
      channels: {
        x: { field: "q" },
        y: {
          field: "d",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Typography

`font.family` sets the chart's typeface. `font.family` defaults to `null`, which draws text in the host page's font. The `title`, `subtitle` and `caption` tokens each take `fontFamily`, `fontStyle`, `fontWeight`, `fontSize` and `fill`, so a serif headline can sit over sans-serif labels. The `axis` tokens take `fontFamily` and `fontWeight` for the tick labels, and `titleFill`, `titleFontSize` and `titleFontWeight` for the axis title. A [`text`](https://elicitjs.github.io/marks/text.md) mark takes `fontWeight`, `fontStyle` and `fontFamily`, each as a constant or as a channel.

### Example: A serif title over sans-serif labels

The theme sets font.family, a Georgia title, an italic subtitle and bold axis titles. A text mark writes each claim's name in bold.

Try: **Drag** a bar up or down to set your confidence in the claim.

```javascript
// The theme sets a body font, a serif title and bold
// axis titles. A text mark takes `fontWeight`,
// `fontStyle` and `fontFamily` for each label.
const chart = Elicit({
  width: 440,
  height: 280,
  title: "How sure are you?",
  subtitle: "Drag each bar to your confidence",
  theme: {
    font: {
      family:
        "'Helvetica Neue', Helvetica, Arial, sans-serif",
    },
    title: {
      fontFamily: "Georgia, serif",
      fontSize: 20,
    },
    subtitle: { fontStyle: "italic" },
    axis: {
      titleFontWeight: "bold",
      titleFill: "light-dark(#20555A, #7FC4CB)",
    },
  },
  axes: {
    x: false,
    y: { title: "Confidence (%)" },
  },
  data: [
    { claim: "Claim 1", c: 70 },
    { claim: "Claim 2", c: 35 },
    { claim: "Claim 3", c: 55 },
  ],
  schema: {
    claim: {
      type: "categorical",
      domain: ["Claim 1", "Claim 2", "Claim 3"],
    },
    c: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    barY({
      cornerRadius: 3,
      channels: {
        x: { field: "claim" },
        y: {
          field: "c",
          edit: move(),
        },
      },
    }),
    text({
      dy: -10,
      fontWeight: "bold",
      fill: "#0D1B2A",
      channels: {
        x: { field: "claim" },
        y: { datum: 0 },
        text: { field: "claim" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Titles and captions

`title` and `subtitle` on the `Elicit` spec draw text above the plot, and `caption` draws text below the plot. All three are left-aligned with the plot. The three texts reserve space as a legend does: the chart keeps its declared `width` and `height`, and the plot shrinks to make room.

The theme's `title`, `subtitle` and `caption` tokens style the three texts, each with `fill`, `fontSize`, `fontWeight`, `fontFamily` and `fontStyle` (see [Typography](#typography)). A title token with no `fill` takes the axis label colour, so the titles stay legible under a dark theme.

### Example: A titled chart with a caption

The spec sets title, subtitle and caption. theme.title recolours the title, and theme.caption recolours the caption.

Try: **Drag** a bar sideways to set a party's share. The plot sits between the title block and the caption.

```javascript
const chart = Elicit({
  width: 440,
  height: 260,
  margins: {
    top: 12,
    right: 40,
    bottom: 12,
    left: 56,
  },
  title: "How will the vote split?",
  subtitle: "Drag each bar to your estimate",
  caption:
    "Shares in percent; they need not sum to 100.",
  // `theme.title` and `theme.caption` recolour the
  // title and the caption. The subtitle keeps its
  // default style.
  theme: {
    title: { fill: "light-dark(#20555A, #7FC4CB)" },
    caption: { fill: "light-dark(#586D80, #93A8BC)" },
  },
  axes: { x: false },
  data: [
    { party: "Left", n: 38 },
    { party: "Centre", n: 24 },
    { party: "Right", n: 33 },
  ],
  schema: {
    party: {
      type: "categorical",
      domain: ["Left", "Centre", "Right"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  marks: [
    barX({
      fill: "#50AEB7",
      channels: {
        y: {
          field: "party",
          scale: { reverse: true },
        },
        x: {
          field: "n",
          edit: move(),
        },
      },
    }),
    text({
      dx: 6,
      textAnchor: "start",
      fontSize: 12,
      format: ".0f",
      channels: {
        y: { field: "party" },
        x: { field: "n" },
        text: { field: "n" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Highlights

`theme.effects` sets the default look of a mark in each [interaction state](https://elicitjs.github.io/effects.md): `hovered`, `selected`, `target` and `grabbed`. The built-in theme darkens a hovered mark with `brightness(0.94)` and draws a 1.5 px outline at 0.75 opacity. A selected mark takes a 2 px outline at 0.9 opacity. The effects page lists [every default](https://elicitjs.github.io/effects.md#defaults).

`theme.effects` takes the same options as `effects` on the spec. Elicit.js merges three sources option by option, and the first source in this list that sets an option decides the option's value:

1. `effects` on the spec, for one chart.
2. `effects` in the spec's `theme`, for each chart that takes the theme.
3. `effects` in `setTheme()`, for every chart in the application.

An option that no source sets keeps the built-in default. The built-in hover has a `filter`, so set `filter: null` for a hover that leaves the mark's paint unchanged.

### Example: A theme with stronger highlights

theme.effects draws a 3 px hover outline without the default darkening, and a 4 px coral outline on a selected bar. The spec sets no effects of its own.

Try: **Hover** a bar to outline the bar. **Click** a bar to select the bar.

```javascript
// `theme.effects` sets the look of a hovered and a
// selected mark. An option left out keeps its default.
const chart = Elicit({
  width: 440,
  height: 240,
  margins: {
    top: 20,
    right: 20,
    bottom: 30,
    left: 36,
  },
  data: [
    { cat: "A", n: 30 },
    { cat: "B", n: 55 },
    { cat: "C", n: 40 },
    { cat: "D", n: 22 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  theme: {
    effects: {
      // `null` removes the default darkening.
      hovered: {
        filter: null,
        outline: {
          width: 3,
          opacity: 1,
        },
      },
      selected: {
        outline: {
          color: "#EE7B5E",
          width: 4,
        },
      },
    },
  },
  marks: [
    barY({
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

To set the highlights of a whole application, call `setTheme` once at startup:

```js
import { setTheme } from "elicitjs";

setTheme({
  effects: {
    hovered: {
      outline: {
        width: 3,
        opacity: 1,
      },
    },
    selected: {
      outline: {
        width: 3.5,
        opacity: 1,
      },
    },
  },
});
```

The `dark` theme sets a negative `outline.darken`, which lightens the outline. A theme that extends `dark` inherits the lighter outline. For a transparent chart on a dark page, set `darken` in your own theme:

```js
setTheme({
  background: null,
  effects: {
    hovered: { outline: { darken: -0.6 } },
    selected: { outline: { darken: -1.5 } },
  },
});
```

[Keyboard focus](https://elicitjs.github.io/editing/gestures.md#keyboard) reuses the hover outline's colour. Elicit.js draws the focus outline at full opacity and at least 3 px wide, unless `effects.hovered.outline` on the spec styles the outline.

## Overrides & precedence

Elicit.js applies the most specific style setting. A per-datum channel or a mark option overrides `theme.marks[name]`. `theme.marks[name]` overrides a theme token such as `ink`, and a theme token overrides the renderer's default. A theme sets the look of the whole chart, and a single mark can override the theme.

### Example: theme.marks.point recolouring the dots

ink colours the bars. theme.marks.point overrides ink for the dots.

Try: **Drag** a dot up or down. The dot keeps the colour from theme.marks.point, and the bar under the dot follows it.

```javascript
// `ink` colours the bars. `theme.marks.point` overrides
// `ink` for the dots, and a `fill` channel on the dots
// would override both.
const chart = Elicit({
  width: 440,
  height: 240,
  margins: {
    top: 20,
    right: 20,
    bottom: 30,
    left: 36,
  },
  data: [
    { cat: "A", n: 30 },
    { cat: "B", n: 55 },
    { cat: "C", n: 40 },
    { cat: "D", n: 22 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    n: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  theme: {
    ink: "#2B5D87",
    marks: { point: { fill: "#F2B94B" } },
  },
  marks: [
    barY({
      channels: {
        x: { field: "cat" },
        y: { field: "n" },
      },
    }),
    point({
      size: 6,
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

## App-wide defaults

Call `setTheme(partial)` once at startup to set the default theme of every chart in an application. Every chart built after the call starts from that theme, and a chart's own `theme` deep-merges over it. `setTheme(themes.survey)` makes the survey look the default. `setTheme` also takes a theme's name. `setTheme(null)` restores the built-in theme.

```js
import { setTheme, themes } from "elicitjs";

// Every chart built after this call starts from survey.
setTheme(themes.survey);
// setTheme also takes the name of a named theme.
setTheme("economist");
// A partial changes only the tokens it names.
setTheme({ ink: "#4f46e5" });
```
