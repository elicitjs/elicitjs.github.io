# Mark & element contracts

> Source: https://elicitjs.github.io/concepts/contracts/ · Elicit.js 0.9.0-alpha.0

This page lists each factory's kind, how well create and remove edits suit the factory, and the part of the mark that you grab. `elements.*` exports the axes, grids and legends.

## Kinds of factory

| Kind | Meaning |
| --- | --- |
| **data** | Draws the dataset’s rows. The channels name the fields. |
| **parametric** | The channels encode a curve’s parameters, as on `trend`. A gesture does not create rows freely. |
| **map chrome** | Draws a basemap or map tiles, and lets the pointer through to the marks. |
| **element** | Draws a scale. An element’s edits write the scale’s domain, not rows. |

Data, parametric and map-chrome factories all build marks. Data and parametric marks draw the dataset's rows. Map-chrome marks draw their own shapes in place of rows. An element draws a scale. Guides, the third kind of feature on [Core concepts](https://elicitjs.github.io/concepts.md#feature-kinds), draw interaction state; see [Guides](https://elicitjs.github.io/guides.md).

A mark stays **inert**, ignoring the pointer, until one of the mark's channels carries an edit. An edit writes a **field**, so an edit goes on a `{ field }` channel. A constant `{ value }` channel takes no edit.

## Data marks

| Factory | Create and remove | What you grab |
| --- | --- | --- |
| `point` | natural | the mark |
| `shape` | natural | the shape |
| `bar` / `barX` / `barY` | remove fits well, create fits poorly | the bar |
| `rect` / `rectX` / `rectY` | natural | the rect, or a zone that `brushRect` draws |
| `tick` / `tickX` / `tickY` | natural | the tick |
| `ellipse` | natural | the mark. `rx` and `ry` encode separate magnitudes. |
| `image` | natural | the picture. A row with no `src` draws no picture. |
| `track` | natural | any point on the route. `move` on `length` reads the pointer’s place along the route. |
| `curve` / `curveX` / `curveY` | less natural | a wide transparent hit path over the stroke |
| `text` / `textX` / `textY` | create fits poorly. Use `editText` to change a label. | the label |
| `line` / `path` / `polygon` / `area` (+ X/Y) | natural (`edit.line.*`) | a circle per row or per edge. `edit.line.moveSeries` grabs the inside of a closed path. |
| `rule` / `ruleX` / `ruleY` | less natural | the segment, when a channel of the rule carries an edit |
| `dotStack` | natural, the mark’s main use | a token |
| `waffle` | N/A. Use `edit.waffle.fill`. | a cell |
| `needle` | N/A | the needle’s path and hub. `handleSize` sets the hub’s radius, and the hub takes the needle’s paint. |
| `arc` / `donut` | `edit.stack.cut` / `edit.stack.merge` | the dots on the rim between slices |
| `composite` | depends on the parts | each part, which Elicit.js builds as its own feature. In box mode, each row’s parts sit in a **local frame**. |
| `node` / `sticker` | depends on the parts | the dot or the note. Both factories return a `composite`. |
| `link` | `edit.network.connect` / `remove` | a transparent hit path, and a handle at each end that an edit writes |

On every mark that draws a grip, `handles` takes one of three values:

- `true` draws the grip, and you can grab the grip.
- `false` hides the grip and turns the grip off.
- `'hit'` hides the grip and keeps the grip grabbable.

## Parametric glyphs

| Factory | Notes | Affordance |
| --- | --- | --- |
| `trend` | `x` and `y` name the **axes**. The intercept and the slope encode the line’s parameters. | a circle at `anchor`, and a slope circle at each end of the line. With `grip: "probe"`, one slope circle sits at `probe`. |
| `trendBand` | draws the spread around a `trend`, from the same rows | spread grips, wherever an edit can write the row |
| `face` | a **preset** that returns a box-mode `composite` of ordinary marks. When no face parameter encodes a field, the emotion preset encodes `valence` and `arousal`. | the shape of each part. Each part is its own mark, so the general edits apply, and Elicit.js has no `edit.face.*`. |

Set a stage on the edit, as in `edit.trend.slope({ stage: 1 })`. The mark takes no `stage` option.

## Geographic

| Factory | Kind | Create and remove |
| --- | --- | --- |
| `geoPoint` / `geoLine` / `geoPolygon` / `geoRect` / `geoText` | data | natural (`edit.geo.*`) |
| `geoBasemap` / `geoTile` | map chrome | N/A |

## Chart elements

`elements.*` exports the chart elements. Pass an element in `elements: [...]` on the spec, or inside `marks`. Elicit.js draws both lists, with `elements` before `marks`.

| Factory | Edits | Handles |
| --- | --- | --- |
| `axis` / `axisX` / `axisY` | `edit.axis.scale`, `edit.scale.categories` | grips at the domain ends, or the category labels |
| `grid` / `gridX` / `gridY` | none | — |
| `legend` / … | `edit.legend.category` / `edit.legend.value` | the ramp handle, or the swatches |
| `axisRadial` | none. `edit`, `edits`, `field` and `table` each warn. | none. `x` and `y` can place one axis per row. |

See [Axis, Grid & Rule](https://elicitjs.github.io/marks/axes.md#chart-elements) and [Legend](https://elicitjs.github.io/marks/legend.md).

## Guides and effects

An edit's `guide` option draws the edit's rules: `bounds`, `catchment`, `track` and `annotate`. An **effect** draws an interaction state: `hovered`, `selected` or `grabbed`. When you omit `guide`, an edit that selects a target turns on `catchment`: `pick: "nearest"`, `pick: "sweep"`, `brushSpan`, `brushRect` and `edit.geo.brush`. Set `guide: false` to turn the catchment ring off. See [Edit guides](https://elicitjs.github.io/guides/edit.md) and [Effects](https://elicitjs.github.io/effects.md).
