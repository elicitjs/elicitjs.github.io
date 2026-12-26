# Named themes

> Source: https://elicitjs.github.io/theming/themes/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **named theme** restyles a whole chart by name: `theme: "nyt"`. Elicit.js ships twenty named themes. Fourteen transcribe the house styles of [Flint](https://github.com/microsoft/flint-chart), Microsoft's chart grammar, from Flint's presets. `default`, `survey`, `surveyBlocks`, `surveyLines`, `dark` and `dd` are Elicit.js's own. The three survey themes also set the [design](https://elicitjs.github.io/widgets.md#designs) that the widgets are drawn in. Each named theme is a partial [theme](https://elicitjs.github.io/theming.md), so a chart can start from a named theme and change any token.

## Using a named theme

Pass the name as `theme`, or pass the object from `themes`: `theme: "nyt"` and `theme: themes.nyt` draw the same chart. `setTheme("nyt")` makes `nyt` the default theme of every chart built afterwards.

A Flint theme sets the surface, the ink and the palettes, the fonts of the labels and the title, which axes draw a spine and ticks, which axes draw gridlines, the zero line, the band padding, and the colour of the hover and selection outline. Some Flint themes also set corner radii, line widths and the point size. A named theme changes style tokens only, so the marks, axes and guides stay where your spec places them.

### Example: A forecast line drawn with theme: "nyt"

nyt sets the headline in Georgia over sans-serif labels. nyt also removes the value axis's spine, and draws a quiet grid and a rule at zero.

Try: **Drag** a dot after 2024 to set your forecast. The rows up to 2024 are context and stay fixed.

```javascript
// `theme` takes a named theme's name. `theme:
// themes.nyt` draws the same chart.
const chart = Elicit({
  width: 480,
  height: 300,
  theme: "nyt",
  title: "Where will unemployment go next?",
  subtitle:
    "Rate, %. Drag the dots after 2024 to your forecast.",
  caption: "Up to 2024 is observed; the rest is yours.",
  context: (d) => d.year <= 2024,
  data: [
    { year: 2020, rate: 8.1 },
    { year: 2021, rate: 5.4 },
    { year: 2022, rate: 3.6 },
    { year: 2023, rate: 3.6 },
    { year: 2024, rate: 4.0 },
    { year: 2025, rate: 4.2 },
    { year: 2026, rate: 4.4 },
    { year: 2027, rate: 4.5 },
  ],
  schema: {
    year: {
      type: "quantitative",
      domain: [2020, 2027],
    },
    rate: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  // `tickValues` leaves out 2020, so the first year
  // label stays clear of the lowest rate label in the
  // corner.
  axes: {
    x: {
      tickFormat: "d",
      tickValues: [2021, 2023, 2025, 2027],
    },
  },
  marks: [
    lineY({
      channels: {
        x: { field: "year" },
        y: { field: "rate" },
      },
    }),
    point({
      channels: {
        x: { field: "year" },
        y: {
          field: "rate",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Newsroom

`nyt`, `economist`, `bbc` and `datawrapper` transcribe newsroom styles. The four themes remove the spine and the ticks from the value axis, draw a light value grid, and draw a rule at zero. `nyt` sets its headline in Georgia. `economist` draws a blue-grey grid and sets `bandPadding` to `0.32`, up from the default `0.1`, so its bars draw narrower. `bbc` draws large type, a four-colour palette and a heavy rule at zero. `datawrapper` sets its text in Roboto over a light solid grid.

### Example: A grouped bar chart under the four newsroom themes

The example draws the same grouped bar chart once under each newsroom theme.

Try: **Drag** any bar to set its chance. Every theme keeps the same drag.

```javascript
// `chart` builds the same chart under each theme that
// it is given, so only `theme` differs between the
// charts.
const chart = (theme) =>
  Elicit({
    width: 320,
    height: 240,
    theme,
    title: theme,
    subtitle: "Chance of each outcome, %",
    data: [
      { outcome: "Rain", who: "You", p: 40 },
      { outcome: "Rain", who: "Experts", p: 55 },
      { outcome: "Sun", who: "You", p: 35 },
      { outcome: "Sun", who: "Experts", p: 30 },
      { outcome: "Snow", who: "You", p: 25 },
      { outcome: "Snow", who: "Experts", p: 15 },
    ],
    schema: {
      outcome: {
        type: "categorical",
        domain: ["Rain", "Sun", "Snow"],
      },
      who: {
        type: "categorical",
        domain: ["You", "Experts"],
      },
      p: {
        type: "quantitative",
        domain: [0, 60],
      },
    },
    marks: [
      barY({
        channels: {
          x: { field: "outcome" },
          xOffset: { field: "who" },
          y: {
            field: "p",
            edit: move(),
          },
          fill: {
            field: "who",
            legend: {
              anchor: "top",
              title: false,
            },
          },
        },
      }),
    ],
  });
const row = document.createElement("div");
row.style.cssText =
  "display:flex;flex-wrap:wrap;gap:20px;max-width:680px";
for (const name of [
  "nyt",
  "economist",
  "bbc",
  "datawrapper",
])
  row.append(chart(name).dom());
mount(row);
```

## Print and science

`swiss` draws the International Typographic Style: warm paper, black spines, short outward ticks on the value axis and one signal red. `nature` draws a journal figure in black Arial, with full spines, long ticks, no gridlines and the Okabe–Ito colours. `deStijl` draws red, yellow and blue on off-white, with heavy black gridlines on the value axis and an italic Futura title.

### Example: A grouped bar chart under the print and science themes

The example draws the same grouped bar chart under swiss, nature and deStijl.

Try: **Drag** a bar to set its chance.

```javascript
// `chart` builds the same chart under each theme that
// it is given, so only `theme` differs between the
// charts.
const chart = (theme) =>
  Elicit({
    width: 320,
    height: 240,
    theme,
    title: theme,
    subtitle: "Chance of each outcome, %",
    data: [
      { outcome: "Rain", who: "You", p: 40 },
      { outcome: "Rain", who: "Experts", p: 55 },
      { outcome: "Sun", who: "You", p: 35 },
      { outcome: "Sun", who: "Experts", p: 30 },
      { outcome: "Snow", who: "You", p: 25 },
      { outcome: "Snow", who: "Experts", p: 15 },
    ],
    schema: {
      outcome: {
        type: "categorical",
        domain: ["Rain", "Sun", "Snow"],
      },
      who: {
        type: "categorical",
        domain: ["You", "Experts"],
      },
      p: {
        type: "quantitative",
        domain: [0, 60],
      },
    },
    marks: [
      barY({
        channels: {
          x: { field: "outcome" },
          xOffset: { field: "who" },
          y: {
            field: "p",
            edit: move(),
          },
          fill: {
            field: "who",
            legend: {
              anchor: "top",
              title: false,
            },
          },
        },
      }),
    ],
  });
const row = document.createElement("div");
row.style.cssText =
  "display:flex;flex-wrap:wrap;gap:20px;max-width:680px";
for (const name of ["swiss", "nature", "deStijl"])
  row.append(chart(name).dom());
mount(row);
```

## Business

`mckinsey` draws no axis lines, ticks or gridlines, and draws a baseline at zero. The `mckinsey` palette starts with a near-black and continues in electric blues. `powerbiLight` and `powerbi` draw a dashboard tile, on a white canvas and on a near-black canvas. Both set text in Segoe UI, draw a quiet grid and round the bars by 3px. The sequential ramp of `powerbi` runs from dim to bright, so a higher value draws brighter.

### Example: A grouped bar chart under the business themes

The example draws the same grouped bar chart under mckinsey, powerbiLight and powerbi.

Try: **Drag** a bar to set its chance.

```javascript
// `chart` builds the same chart under each theme that
// it is given, so only `theme` differs between the
// charts.
const chart = (theme) =>
  Elicit({
    width: 320,
    height: 240,
    theme,
    title: theme,
    subtitle: "Chance of each outcome, %",
    data: [
      { outcome: "Rain", who: "You", p: 40 },
      { outcome: "Rain", who: "Experts", p: 55 },
      { outcome: "Sun", who: "You", p: 35 },
      { outcome: "Sun", who: "Experts", p: 30 },
      { outcome: "Snow", who: "You", p: 25 },
      { outcome: "Snow", who: "Experts", p: 15 },
    ],
    schema: {
      outcome: {
        type: "categorical",
        domain: ["Rain", "Sun", "Snow"],
      },
      who: {
        type: "categorical",
        domain: ["You", "Experts"],
      },
      p: {
        type: "quantitative",
        domain: [0, 60],
      },
    },
    marks: [
      barY({
        channels: {
          x: { field: "outcome" },
          xOffset: { field: "who" },
          y: {
            field: "p",
            edit: move(),
          },
          fill: {
            field: "who",
            legend: {
              anchor: "top",
              title: false,
            },
          },
        },
      }),
    ],
  });
const row = document.createElement("div");
row.style.cssText =
  "display:flex;flex-wrap:wrap;gap:20px;max-width:680px";
for (const name of [
  "mckinsey",
  "powerbiLight",
  "powerbi",
])
  row.append(chart(name).dom());
mount(row);
```

## Product interfaces

`apple` draws in the system colours, with a hairline grid, no spines or ticks, and bars rounded by 4px. `material` follows Material Design 3: a purple-led tonal palette, Google Sans for the title and Roboto for the labels, outline-variant gridlines, rounded bars and round legend chips.

### Example: A grouped bar chart under the product themes

The example draws the same grouped bar chart under apple and material.

Try: **Drag** a bar to set its chance.

```javascript
// `chart` builds the same chart under each theme that
// it is given, so only `theme` differs between the
// charts.
const chart = (theme) =>
  Elicit({
    width: 320,
    height: 240,
    theme,
    title: theme,
    subtitle: "Chance of each outcome, %",
    data: [
      { outcome: "Rain", who: "You", p: 40 },
      { outcome: "Rain", who: "Experts", p: 55 },
      { outcome: "Sun", who: "You", p: 35 },
      { outcome: "Sun", who: "Experts", p: 30 },
      { outcome: "Snow", who: "You", p: 25 },
      { outcome: "Snow", who: "Experts", p: 15 },
    ],
    schema: {
      outcome: {
        type: "categorical",
        domain: ["Rain", "Sun", "Snow"],
      },
      who: {
        type: "categorical",
        domain: ["You", "Experts"],
      },
      p: {
        type: "quantitative",
        domain: [0, 60],
      },
    },
    marks: [
      barY({
        channels: {
          x: { field: "outcome" },
          xOffset: { field: "who" },
          y: {
            field: "p",
            edit: move(),
          },
          fill: {
            field: "who",
            legend: {
              anchor: "top",
              title: false,
            },
          },
        },
      }),
    ],
  });
const row = document.createElement("div");
row.style.cssText =
  "display:flex;flex-wrap:wrap;gap:20px;max-width:680px";
for (const name of ["apple", "material"])
  row.append(chart(name).dom());
mount(row);
```

## Playful

`pop` extends `swiss` with process colours on yellow, heavy black spines, thick outlines on every filled mark, oversized points and Arial Black. `cartoon` draws on cream paper in a comic typeface, with dark outlines, rounded bars, thick lines and a dashed grid.

### Example: A grouped bar chart under the playful themes

The example draws the same grouped bar chart under pop and cartoon. Both themes outline every bar in a dark ink.

Try: **Drag** a bar to set its chance.

```javascript
// `chart` builds the same chart under each theme that
// it is given, so only `theme` differs between the
// charts.
const chart = (theme) =>
  Elicit({
    width: 320,
    height: 240,
    theme,
    title: theme,
    subtitle: "Chance of each outcome, %",
    data: [
      { outcome: "Rain", who: "You", p: 40 },
      { outcome: "Rain", who: "Experts", p: 55 },
      { outcome: "Sun", who: "You", p: 35 },
      { outcome: "Sun", who: "Experts", p: 30 },
      { outcome: "Snow", who: "You", p: 25 },
      { outcome: "Snow", who: "Experts", p: 15 },
    ],
    schema: {
      outcome: {
        type: "categorical",
        domain: ["Rain", "Sun", "Snow"],
      },
      who: {
        type: "categorical",
        domain: ["You", "Experts"],
      },
      p: {
        type: "quantitative",
        domain: [0, 60],
      },
    },
    marks: [
      barY({
        channels: {
          x: { field: "outcome" },
          xOffset: { field: "who" },
          y: {
            field: "p",
            edit: move(),
          },
          fill: {
            field: "who",
            legend: {
              anchor: "top",
              title: false,
            },
          },
        },
      }),
    ],
  });
const row = document.createElement("div");
row.style.cssText =
  "display:flex;flex-wrap:wrap;gap:20px;max-width:680px";
for (const name of ["pop", "cartoon"])
  row.append(chart(name).dom());
mount(row);
```

## Elicit.js's own themes

`default` draws the built-in look. `survey` restyles the [survey widgets](https://elicitjs.github.io/widgets.md) with an indigo accent and the Inter typeface. `dark` paints its own slate surface, so a `dark` chart stays legible on a dark page with no CSS from the host. `dd` draws in the Data & Dialogue Lab's colours: the lab's teal for the ink, the lab's blue for handles and answers, and coral, gold, violet, leaf, rose and slate after teal and blue in the category palette. `dd` rounds a bar's corners to 3 px and a rect's corners to 2 px, and sets `bandPadding` to `0.22`. Every chart on this site starts from `dd`.

A scale's `scheme` also takes the `dd` colours: `scheme: "dd"` for categories, `"ddramp"` for a sequential channel and `"dddiverging"` for a diverging channel.

### Example: A grouped bar chart under dd, survey and dark

The example draws the same grouped bar chart under each of Elicit.js's own themes.

Try: **Drag** a bar to set its chance.

```javascript
// `chart` builds the same chart under each theme that
// it is given, so only `theme` differs between the
// charts.
const chart = (name) =>
  Elicit({
    width: 320,
    height: 240,
    // The dark chart takes two light category colours,
    // which show on its dark surface. The dd and survey
    // charts keep their own palettes.
    theme:
      name === "dark"
        ? {
            extends: "dark",
            palette: ["#50AEB7", "#F2B94B"],
          }
        : name,
    title: name,
    subtitle: "Chance of each outcome, %",
    data: [
      { outcome: "Rain", who: "You", p: 40 },
      { outcome: "Rain", who: "Experts", p: 55 },
      { outcome: "Sun", who: "You", p: 35 },
      { outcome: "Sun", who: "Experts", p: 30 },
      { outcome: "Snow", who: "You", p: 25 },
      { outcome: "Snow", who: "Experts", p: 15 },
    ],
    schema: {
      outcome: {
        type: "categorical",
        domain: ["Rain", "Sun", "Snow"],
      },
      who: {
        type: "categorical",
        domain: ["You", "Experts"],
      },
      p: {
        type: "quantitative",
        domain: [0, 60],
      },
    },
    marks: [
      barY({
        channels: {
          x: { field: "outcome" },
          xOffset: { field: "who" },
          y: {
            field: "p",
            edit: move(),
          },
          fill: {
            field: "who",
            legend: {
              anchor: "top",
              title: false,
            },
          },
        },
      }),
    ],
  });
const row = document.createElement("div");
row.style.cssText =
  "display:flex;flex-wrap:wrap;gap:20px;max-width:680px";
for (const name of ["dd", "survey", "dark"])
  row.append(chart(name).dom());
mount(row);
```

## Extending a theme

`extends` starts a partial theme from a named theme, and Elicit.js deep-merges the rest of the object over the named theme. The key's name comes from Flint. Use `extends` to keep a house style and change its colour, a radius or a font.

### Example: The swiss theme extended with a blue ink

The theme extends swiss, and sets a blue ink, rounded bar corners and an italic title.

Try: **Drag** a bar to set its share of the budget.

```javascript
// `extends` names the theme to start from, and the
// other keys deep-merge over that theme.
const chart = Elicit({
  width: 420,
  height: 260,
  theme: {
    extends: "swiss",
    // A blue ink replaces the signal red of swiss.
    ink: "#2B5D87",
    marks: { bar: { cornerRadius: 2 } },
    title: { fontStyle: "italic" },
  },
  title: "Budget split",
  subtitle: "Drag each bar to your estimate, %",
  data: [
    { line: "Staff", v: 45 },
    { line: "Rent", v: 25 },
    { line: "Tools", v: 30 },
  ],
  schema: {
    line: {
      type: "categorical",
      domain: ["Staff", "Rent", "Tools"],
    },
    v: {
      type: "quantitative",
      domain: [0, 60],
    },
  },
  marks: [
    barY({
      channels: {
        x: { field: "line" },
        y: {
          field: "v",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## What carries over from Flint

Each Flint theme keeps Flint's colours, font stacks, font weights and proportions. Elicit.js translates Flint's tokens into theme tokens:

- `bandFraction` becomes `bandPadding`, set to one minus `bandFraction`.
- A point's area becomes a radius.
- The presence word `omit` turns a spine off or sets `tickSize: 0`.
- A grid on the value axis becomes `grid.show: "value"`, and a grid on the category axis becomes `grid.show: "all"`.
- The type-size tokens `text.100` to `text.500` become sizes from 11 to 24 px.

Some parts of a Flint theme place content rather than style it, and the Elicit.js themes leave those parts to your spec: data labels on marks, series names at line ends, a value axis on the right, and furniture such as The Economist's red tab or the BBC's footer rule. Draw those parts with marks and [guides](https://elicitjs.github.io/guides.md) where you need them.

Flint is MIT-licensed. Flint publishes its theme specification at [docs/theme-spec.md](https://github.com/microsoft/flint-chart/blob/main/docs/theme-spec.md), and its theme gallery at [microsoft.github.io/flint-chart](https://microsoft.github.io/flint-chart/#/themes).
