# Edit guides

> Source: https://elicitjs.github.io/guides/edit/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`guide:` on an edit draws the edit's own rules in three parts: `bounds` draws the edit's constraints, `catchment` draws how far a proximity pick reaches, and `track` draws where a handle can travel. The edit already knows its channel, its scale and its constraints, so you repeat none of them. `guide: true` turns on `bounds` and `catchment`, and an object turns each part on and restyles the part. `annotate` writes the edit's gesture beside its mark. See [Annotations](https://elicitjs.github.io/guides/annotate.md).

## API reference

### `guide (on an edit)`

Draws an edit’s own rules. `guide: true` turns on `bounds` and `catchment` at their defaults. An object turns each part on and restyles the part.

```ts
guide: true | false | { bounds, catchment, track, annotate, color }
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `bounds` | `boolean \| object` | `on with guide: true` | Draws the constraint boundaries on the edit’s value channel: a `clamp`’s band and limit lines, a `snap`’s stops and a `maintainSum` cap. |
| `catchment` | `boolean \| object` | `on with guide: true` | Draws the reach of a proximity pick: the radius within which the pointer resolves to a mark. Only an edit whose pick selects a target draws a catchment, and such an edit draws the catchment when `guide` is unset. |
| `track` | `boolean \| object` | `off` | Draws where a handle can travel, or a track mark’s whole route, faintly beneath its bar. Turn `track` on when the mark does not show the handle’s range. |
| `annotate` | `boolean \| string \| object` | `off` | Draws an annotation that points at the edit’s mark, with the options of `guides.annotate`. `true` writes the edit’s gesture. |
| `color` | `string` | `theme.constraint.color` | Sets one colour for every part. A part’s own `color` overrides the guide’s. |
| `<part>.dash · width · opacity` | `any` |   | The stroke dash, width and opacity of one part. `bounds` also takes `bandOpacity`, `fontSize`, `tickLength` and `tickOpacity`. |

## Drawing an edit's constraints

`guide: true` on an edit turns on `bounds` and `catchment`. `bounds` draws every constraint whose `field` matches the field of the edit's first channel, every constraint that names no field, and the edit's own `constrain`. A constraint written as a bare function draws nothing. An edit of both `x` and `y`, with a `clamp` on each field, also draws the box that the two clamps allow.

The bounds follow the edit's axis: the same `clamp` draws horizontal lines on an edit of `y` and vertical lines on an edit of `x`.

### Example: A clamp drawn by a bar's edit

guide: true on the move edit draws the band that the clamp allows on n, with a labelled line at 20 and at 85.

Try: **Drag** a bar past a limit. The bar stops at the limit line.

```javascript
const chart = Elicit({
  width: 400,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 36,
  },
  data: [
    { cat: "A", n: 55 },
    { cat: "B", n: 30 },
    { cat: "C", n: 70 },
  ],
  schema: {
    cat: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  // The dataset declares a `clamp` on `n`. An edit of
  // `n` with `guide: true` draws the `clamp`.
  constraints: [
    clamp({
      field: "n",
      min: 20,
      max: 85,
    }),
  ],
  marks: [
    bar({
      channels: {
        x: { field: "cat" },
        // `guide: true` turns on bounds and catchment.
        // This edit has no proximity pick, so only the
        // bounds draw: the band that the `clamp` allows
        // and a labelled line at each limit. The edit
        // draws every constraint whose `field` is `n`.
        y: {
          field: "n",
          edit: move({ guide: true }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Restyling the parts

`guide: true` turns on `bounds` and `catchment` at their defaults. Pass an object to turn each part on or off and to restyle the part.

- `bounds` draws the constraint boundaries: a `clamp`'s band and limits, a `snap`'s stops and a `maintainSum` cap. `guide: true` turns `bounds` on.
- `catchment` draws the radius within which a proximity pick resolves the pointer to a mark. `guide: true` turns `catchment` on. An edit that selects a target (`pick: "nearest"`, `pick: "sweep"`, `brushSpan`, `brushRect`, `edit.geo.brush`) also draws its catchment when `guide` is unset. Set `guide: false` to turn the catchment off.
- `track` draws the segment that a handle travels along, for an edited `x` or `y` channel that a composite part places with `frame:`. `track` is off by default. Turn `track` on where the mark does not show the range, as on [a face's parameters](https://elicitjs.github.io/marks/face.md#track). On a [track](https://elicitjs.github.io/marks/track.md#route), `track` draws the whole route faintly beneath the bar, in the bar's own colour.

`bounds` draws a `snap`'s stops as short ticks at the plot edge, where the axis also sits. Raise `bounds.tickLength` and `bounds.tickOpacity` to set the stops apart from the axis ticks.

Each part takes `color`, `dash`, `width` and `opacity`. `bounds` also takes `bandOpacity`, `fontSize`, `tickLength` and `tickOpacity`. A `color` on the guide sets the colour of all three parts, and a part's own `color` overrides the guide's. To restyle the parts on every chart, set `theme.guide.bounds`, `theme.guide.catchment` and `theme.guide.track`. `theme.constraint.color` sets the default colour of all three parts.

### Example: Two charts that restyle the bounds and the catchment

The left chart sets one colour for the bounds and the catchment. The right chart styles each part separately and sets tickLength to 18 to lengthen the snap ticks.

Try: **Move** the pointer near a dot to see the catchment ring, then **drag** the dot into the band.

```javascript
// An object in `guide` turns each part on and restyles
// the part. `guide: true` turns on bounds and catchment
// at their defaults.
const rows = [
  { x: 30, y: 45 },
  { x: 60, y: 62 },
  { x: 84, y: 28 },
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
};
const bounds = [
  clamp({
    field: "y",
    min: 15,
    max: 80,
  }),
  snap({
    field: "y",
    step: 10,
  }),
];

// `color` on the guide sets one colour for every part.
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
    constraints: bounds,
    marks: [
      point({
        size: 9,
        channels: {
          x: { field: "x" },
          y: {
            field: "y",
            edit: move({
              pick: "nearest",
              threshold: 40,
              guide: {
                bounds: true,
                catchment: true,
                color: "light-dark(#20555A, #7FC4CB)",
              },
            }),
          },
        },
      }),
    ],
  }).dom(),
);

// Here each part takes its own style. `snap` stops draw
// as short ticks at the plot edge, where the axis sits.
// A larger `tickLength` and `tickOpacity` set the stops
// apart from the axis ticks.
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
    constraints: bounds,
    marks: [
      point({
        size: 9,
        channels: {
          x: { field: "x" },
          y: {
            field: "y",
            edit: move({
              pick: "nearest",
              threshold: 40,
              guide: {
                bounds: {
                  color: "light-dark(#A33C25, #EE7B5E)",
                  dash: "6 2",
                  width: 1.5,
                  opacity: 1,
                  tickLength: 18,
                  tickOpacity: 0.9,
                },
                catchment: {
                  color: "#94A5B3",
                  dash: "1 4",
                  width: 1,
                  opacity: 0.35,
                },
              },
            }),
          },
        },
      }),
    ],
  }).dom(),
);
```
