# Symbol & Emoji

> Source: https://elicitjs.github.io/marks/symbol/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

The `symbol` channel assigns each category a **glyph**, an emoji or a unicode shape, as `fill` assigns each category a colour. `point`, `dotStack` and `waffle` draw the glyph in place of their circle or cell, and [`shape`](https://elicitjs.github.io/marks/shape.md) draws the `symbol` value as a named shape or an SVG path. The category is the elicited value, and `cycle()` or `edit.legend.category()` changes the category.

## API reference

### `channels.symbol`

An ordinal scale assigns each category a glyph. `point`, `dotStack`, `waffle` and `shape` draw the channel. Set the glyphs with `scale: { range: [...] }` or a named `scale: { scheme: 'faces' }`. The channel has no position, so a drag cannot convert the pointer into a glyph. Change the category with `cycle()`, `edit.legend.category()` or `create()`.

```ts
symbol: { field, scale: { range | scheme }, edit? }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `scale.range` | `string[]` | `unicode shapes` | The glyphs, assigned in domain order. Defaults to ●■▲◆★✚▼◀▶⬟. |
| `scale.scheme` | `string` |   | A named set of glyphs: 'faces', 'faces5', 'hearts', 'weather', 'arrows' or 'shapes'. Each set runs from low to high, to match a sorted ordinal domain. |
| `size` | `number` | `mark default` | The mark's radius sets the glyph's extent in px, so a glyph point and a circle point of one size take the same room. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `symbol` | `ordinal` | Assigns each value of the field a glyph. The range takes an array of glyphs, such as `scale: { range: ["😢","😐","😊"] }`, or a scheme. |

Returns / emits: No mark. The channel changes how the mark that holds the channel draws each row.

## Emoji points that cycle on click

In this example, `y` and `symbol` both encode `mood`. `cycle()` on the `symbol` channel sets `mood` to the next category on each click. The face changes and the point moves to the row of the new mood, because both channels encode `mood`.

### Example: Mood over the week

symbol assigns each value of the ordinal field mood a face. cycle() sets mood to the next value on each click.

Try: **Click** a face to cycle its mood. The face and its row change together.

```javascript
const chart = Elicit({
  width: 380,
  height: 250,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 64,
  },
  data: [
    { day: "Mon", mood: "ok" },
    { day: "Tue", mood: "good" },
    { day: "Wed", mood: "bad" },
    { day: "Thu", mood: "good" },
    { day: "Fri", mood: "great" },
  ],
  schema: {
    day: {
      type: "categorical",
      domain: ["Mon", "Tue", "Wed", "Thu", "Fri"],
    },
    mood: {
      type: "ordinal",
      domain: ["bad", "ok", "good", "great"],
    },
  },
  marks: [
    point({
      size: 15,
      channels: {
        x: { field: "day" },
        y: { field: "mood" },
        symbol: {
          field: "mood",
          scale: { range: ["😢", "😐", "🙂", "😄"] },
          edit: cycle(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## One glyph for every point

The `symbol: '⚽'` shorthand draws one glyph on every point. The shorthand sets a constant channel, which draws without the scale, as `fill: 'red'` does. In this example, the elicited value is `goals`, and you drag a ball up or down to set the stage's total.

### Example: World Cup goals

symbol: '⚽' draws the same glyph on every point, without a scale. move() on y writes goals for the stage.

Try: **Drag** a ⚽ up or down to change that stage's goals.

```javascript
const chart = Elicit({
  width: 420,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 40,
  },
  data: [
    { stage: "Group", goals: 3 },
    { stage: "R16", goals: 2 },
    { stage: "QF", goals: 2 },
    { stage: "SF", goals: 1 },
    { stage: "Final", goals: 2 },
  ],
  schema: {
    stage: {
      type: "categorical",
      domain: ["Group", "R16", "QF", "SF", "Final"],
    },
    goals: {
      type: "quantitative",
      domain: [0, 6],
    },
  },
  marks: [
    point({
      size: 15,
      // A constant `symbol` draws one glyph on every
      // point, without a scale.
      symbol: "⚽",
      channels: {
        x: { field: "stage" },
        y: {
          field: "goals",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Emoji tokens that you add and remove

A constant `symbol` draws every token as the same glyph. `create` and `remove` add and delete tokens as they do on plain dots. In this example, the tokens count ⭐ ratings.

### Example: Star tokens

dotStack draws one ⭐ per rating. create() adds a star to the column you click, and remove() deletes the star you click.

Try: **Click** a column to add a ⭐, or **click** a ⭐ to remove it.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 30,
  },
  data: [
    { rating: 3 },
    { rating: 3 },
    { rating: 5 },
    { rating: 4 },
  ],
  schema: {
    rating: {
      type: "ordinal",
      domain: [1, 2, 3, 4, 5],
    },
  },
  constraints: [count({ max: 24 })],
  marks: [
    dotStack({
      symbol: "⭐",
      size: 12,
      channels: { x: { field: "rating" } },
      edits: [
        create({
          gesture: "click",
          channels: ["x"],
        }),
        remove(),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Emoji waffle cells that count in glyphs

A `symbol` channel draws every waffle cell as its category's glyph, so the chart counts a quantity in 🍎. `edit.waffle.fill()` sets the count as you drag. Empty cells draw at 20% opacity and still take a grab.

### Example: Fruit basket

Each fruit's cells draw the fruit's emoji. edit.waffle.fill() on count sets n as you drag.

Try: **Drag** up or down a column. The column fills or empties to the pointer.

```javascript
const chart = Elicit({
  width: 380,
  height: 280,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 30,
  },
  data: [
    { fruit: "apples", n: 6 },
    { fruit: "bananas", n: 4 },
    { fruit: "cherries", n: 9 },
  ],
  schema: {
    fruit: {
      type: "categorical",
      domain: ["apples", "bananas", "cherries"],
    },
    n: {
      type: "quantitative",
      domain: [0, 12],
    },
  },
  constraints: [snap({ step: 1 })],
  marks: [
    waffleY({
      channels: {
        x: { field: "fruit" },
        count: {
          field: "n",
          edit: edit.waffle.fill(),
        },
        symbol: {
          field: "fruit",
          scale: { range: ["🍎", "🍌", "🍒"] },
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## A glyph legend that sets the category

`legendSymbol({ edit: edit.legend.category() })` draws a row of glyphs, and a click on a glyph sets the category. `legendSymbol` draws the same [legend](https://elicitjs.github.io/marks/legend.md) as a colour legend, with glyphs in place of swatches.

### Example: A weather picker drawn as a glyph legend

The data holds one row, and a click on a legend glyph sets the row's sky.

Try: **Click** a glyph in the legend to set today's weather.

```javascript
const chart = Elicit({
  width: 360,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  data: [{ sky: "cloudy" }],
  schema: {
    sky: {
      type: "ordinal",
      domain: [
        "sunny",
        "partly",
        "cloudy",
        "rain",
        "storm",
      ],
    },
  },
  axes: false,
  marks: [
    point({
      size: 40,
      channels: {
        x: { value: 60 },
        y: { value: 100 },
        symbol: {
          field: "sky",
          scale: { scheme: "weather" },
        },
      },
    }),
    // `legendSymbol` draws the row of glyphs, and
    // `edit.legend.category()` sets `sky` to the glyph
    // you click.
    legendSymbol({
      anchor: "bottom",
      swatchSize: 22,
      edit: edit.legend.category(),
    }),
  ],
});
mount(chart.dom());
```
