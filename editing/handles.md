# Handles & affordances

> Source: https://elicitjs.github.io/editing/handles/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **handle** gives you a point to grab on a continuous shape: a vertex of a line or area, a boundary between two slices, or an end of a span. `handles` sets whether a mark draws each handle as a visible grip, as an invisible grab target (`handles: 'hit'`) or not at all. Every mark that takes `handles` sizes, colours and hit-tests its handles the same way.

## API reference

### `handles`

The handle options of the marks that draw grips on continuous geometry: [line](https://elicitjs.github.io/marks/line.md), [area](https://elicitjs.github.io/marks/area.md), [arc](https://elicitjs.github.io/marks/arc.md), [bar](https://elicitjs.github.io/marks/bar.md), `link`, [trend](https://elicitjs.github.io/marks/trend.md), `trendBand`, `geoLine` and `geoPolygon`. Every one of these marks reads the options the same way.

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `handles` | `boolean \| "hit"` | `true with an edit` | When handles is unset, the mark draws a handle where an edit reaches the row. true always draws the handles, as ink on a mark with no edit. "hit" keeps a transparent grab target and draws no circle. false draws no handle and leaves nothing to grab, so a sweep, nearest or draw edit on the mark has no target, and Elicit.js warns. |
| `handleSize` | `number` | `5` | The radius of the grip and of its grab target, in px. |
| `handleColor` | `string` | `series colour · theme.handle` | The grip's fill. On line, a grip takes the row's fill when the mark encodes fill, and otherwise the row's stroke, so each series' grips match the series' line. On area, a grip takes the row's stroke, and otherwise the row's fill. trend fills its grips with the trend's own fill, and other marks use theme.handle. theme.handleStroke colours the ring. handleColor replaces every one of these fills. |

Returns / emits: On a mark with an edit, Elicit.js draws a grip only on the rows that an edit active in the current stage reaches, and draws no grip on a locked row. A mark with no edit draws grips only with `handles: true`, as ink.

### `moveSpan(options)`

Moves both ends of a span together, so the span keeps its width.

JSON keyword: `edit.moveSpan`

```ts
moveSpan({ channels, when, stage }) → Edit
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `channels` | `[string, string]` | The span pair that the edit moves, such as ["x1", "x2"] or ["y1", "y2"]. Name both channels: without channels, moveSpan() writes nothing and logs a warning. |

### `brushSpan(options)`

Resizes or moves a span, as on a Gantt bar. A grab near one end moves that end alone, and a grab on the body moves both ends. `brushSpan` picks the zone once, when the drag starts.

JSON keyword: `edit.brushSpan`

```ts
brushSpan({ channels, edgeInset, guide, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `[string, string]` | `injected` | The span pair that the edit writes, such as ["x1", "x2"] or ["y1", "y2"]. With no channels, brushSpan takes the mark’s own span pair. |
| `edgeInset` | `number` | `8` | The width in px of the zone at each end. A grab inside the zone moves that end, and a grab outside it moves the whole span. |
| `pick` |   | `'brush'` | Fixed to 'brush'. brushSpan reads a zone that only the brush driver sets, so brushSpan warns and keeps 'brush' when you pass another pick. |

Returns / emits: An **Edit**. During the drag, one end may pass the other. `brushSpan` puts the pair back in order once, when you release.

### `brushRect(options)`

Resizes or moves a rect in two dimensions. A grab on an edge resizes one side, a grab on a corner resizes two sides, and a grab on the body moves the whole rect. resize and move choose which zones respond.

JSON keyword: `edit.brushRect`

```ts
brushRect({ resize, move, edgeInset, when }) → Edit
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `resize` | `'both' \| 'x' \| 'y' \| 'none'` | `'both'` | The axes whose edges and corners resize the rect. 'none' turns resizing off, so a drag only moves the rect. |
| `move` | `boolean` | `true` | Whether a drag on the body moves the whole rect. false makes brushRect resize only. |
| `edgeInset` | `number` | `8` | The width in px of the zone along each edge. |
| `channels` | `string[]` | `['x1','x2','y1','y2']` | The two endpoint pairs that the edit writes. |

Returns / emits: An **Edit**. When `move` is on, a grab in a zone that `resize` turns off moves the body instead. `resize: 'x'` therefore resizes like `brushSpan` on `x1` and `x2`, and a body drag moves the rect on both axes.

### `edit.stack.edge(options)`

Drag an interior boundary to move value between the two segments on either side of the boundary. One segment grows by the amount the other loses, so the group total stays the same.

JSON keyword: `edit.stack.edge`

```ts
edit.stack.edge(options?) → Edit
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `—` | `EditOptions` | The universal edit options. You grab the boundary handle itself, so stack.edge reads no threshold and draws no guide. |

## Visible grips vs. invisible hit targets

A line or area draws one path for each series, so the path offers no separate shape to grab at each row. Handles add a grab target at each vertex.

When `handles` is unset, a mark draws a handle on each row that an edit reaches. `handles: true` draws a circular grip on each vertex, and draws the grips as ink when the mark has no edit. `handles: 'hit'` draws no circles but keeps a transparent grab target at each vertex, so the chart stays uncluttered and the path stays easy to drag. `handles: false` draws no handles. An edit that aims at the handles, such as a sweep or a nearest pick, then has nothing to grab, and Elicit.js warns.

On a `line`, a grip takes the row's resolved `fill` when the mark encodes `fill`, and otherwise the row's `stroke`. On an `area`, a grip takes the row's `stroke`, and otherwise the row's `fill`. The theme's `handleStroke` colours the ring around each grip. On a chart with several series, each line's grips therefore match the line's colour. `handleColor` sets one fill for every grip.

### Example: An area with invisible grab targets

handles: 'hit' draws no dots on the area. move() on y still lets you drag each vertex of the top edge.

Try: **Drag** a point on the top edge of the area. The top edge redraws at the new value of n.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 34,
  },
  data: [
    { t: 1, n: 20 },
    { t: 2, n: 55 },
    { t: 3, n: 35 },
    { t: 4, n: 70 },
    { t: 5, n: 45 },
  ],
  schema: {
    t: {
      type: "quantitative",
      domain: [1, 5],
    },
    n: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    areaY({
      handles: "hit",
      fill: "#50AEB7",
      opacity: 0.7,
      channels: {
        x: { field: "t" },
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

## Boundary seams (arcs & stacked bars)

On a pie, a donut or a stacked bar, the handles sit on the **interior boundaries** between neighbouring slices. A pie or stacked bar of *n* slices draws *n* − 1 boundary handles.

Drag a boundary with `edit.stack.edge()`, and one slice grows by the amount that the slice beside it loses. The total stays the same.

### Example: A pie with a handle on each boundary between slices

edit.stack.edge() on the arc mark moves share between the two slices beside the dragged boundary. The three shares keep their total of 100.

Try: **Drag** a slice boundary. One slice grows, and the slice beside it shrinks by the same share.

```javascript
const chart = Elicit({
  width: 300,
  height: 260,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [
    { source: "Solar", share: 45 },
    { source: "Wind", share: 35 },
    { source: "Hydro", share: 20 },
  ],
  schema: {
    source: { type: "categorical" },
    share: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    arc({
      outerRadius: 95,
      edits: [edit.stack.edge()],
      channels: {
        theta: { field: "share" },
        fill: { field: "source" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Resizing and moving a span

On a mark that draws a span from `x1` to `x2` or from `y1` to `y2`, the handles sit at the span's two ends.

`brushSpan()` gives one mark two drags. Grab within `edgeInset` pixels of an end to move that end, or grab the body to move the whole span. If you drag the lower end past the upper end, `brushSpan()` swaps the two fields when you release, so the order holds without a jump during the drag.

### Example: Gantt bars that resize at the ends and move by the body

brushSpan() on x1 and x2 moves one end of a task when you grab within edgeInset: 12 pixels of that end. A grab on the rest of the bar moves the whole task.

Try: **Drag** an end of a bar to change the task's start or end. **Drag** the middle of the bar to move the whole task.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
  margins: {
    top: 14,
    right: 16,
    bottom: 26,
    left: 60,
  },
  data: [
    { task: "Research", start: 2, end: 6 },
    { task: "Design", start: 4, end: 9 },
    { task: "Build", start: 7, end: 12 },
  ],
  schema: {
    task: {
      type: "categorical",
      domain: ["Research", "Design", "Build"],
    },
    start: {
      type: "quantitative",
      domain: [0, 14],
    },
    end: {
      type: "quantitative",
      domain: [0, 14],
    },
  },
  marks: [
    barX({
      fill: "#50AEB7",
      channels: {
        y: { field: "task" },
        x1: { field: "start" },
        x2: { field: "end" },
      },
      edits: [
        brushSpan({
          channels: ["x1", "x2"],
          threshold: 30,
          edgeInset: 12,
          guide: true,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```
