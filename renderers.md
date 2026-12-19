# Renderers

> Source: https://elicitjs.github.io/renderers/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A mark builds plain-data **scene nodes**, such as a circle at `cx, cy`, a rect or a path. Elicit.js hands the whole scene to a **renderer**, which draws the nodes and reports the pointer's gestures back to the engine. Only the renderer touches the screen, so marks, edits, scales, guides and constraints behave the same under any renderer. Set the renderer with `renderer` on the spec.

`renderer` defaults to `"svg"`, which draws with the SVG renderer, `D3Renderer`. `renderer: "canvas"` selects `CanvasRenderer`, which draws to a `<canvas>` through the same contract: the engine calls `render(context)`, and the renderer reports events through `context.onEvent`. A JSON spec takes the same two names. A JS spec also takes any object that meets the contract, given as an instance. The examples below run on canvas. Every pointer edit behaves as it does under SVG, because the engine runs the edits and the renderer only reports the pointer. [What each renderer supports](#supports) lists where the two renderers differ.

## Direct-pick drag, on canvas

Under SVG, the browser finds the element under the pointer. A canvas draws everything into one element, so the canvas renderer finds the mark under the pointer by geometry, with the same distance tests as the `nearest` pick. The engine then runs the same `move` edit as under SVG: a drag on a bar converts the pointer through the `y` scale and writes the new value to the row.

### Example: Dragging bars drawn on a canvas

The chart sets renderer: 'canvas', and y carries edit: move(). The canvas renderer finds the bar under the pointer by testing the geometry of the scene nodes.

Try: **Drag** a bar up or down. The bar's y value follows the pointer.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  renderer: "canvas",
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  data: [
    { x: "A", y: 20 },
    { x: "B", y: 45 },
    { x: "C", y: 30 },
    { x: "D", y: 60 },
  ],
  schema: {
    x: {
      type: "categorical",
      domain: ["A", "B", "C", "D"],
    },
    y: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    bar({
      fill: "#50AEB7",
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Plane gestures, on canvas

A plane edit, such as `sweep`, `draw`, `nearest` or `create`, finds its target from the pointer's coordinates. The canvas renderer reports those coordinates through the same pointer handling as the SVG renderer, so a you-draw-it sweep behaves as it does under SVG.

### Example: Sweeping a line drawn on a canvas

move({ pick: "sweep" }) writes demand at each month that the pointer crosses. The sweep converts the pointer's coordinates through the scales, so the sweep needs no node under the pointer.

Try: **Drag** from left to right across the chart. The line follows the path of the pointer.

```javascript
const chart = Elicit({
  width: 420,
  height: 260,
  renderer: "canvas",
  margins: {
    top: 16,
    right: 16,
    bottom: 40,
    left: 44,
  },
  data: [
    { month: 0, demand: 50 },
    { month: 1, demand: 50 },
    { month: 2, demand: 50 },
    { month: 3, demand: 50 },
    { month: 4, demand: 50 },
    { month: 5, demand: 50 },
  ],
  schema: {
    month: {
      type: "quantitative",
      domain: [0, 5],
    },
    demand: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  axes: {
    x: { title: "Month" },
    y: { title: "Demand" },
  },
  marks: [
    lineY({
      stroke: "#315228",
      strokeWidth: 3,
      curve: "catmullRom",
      channels: {
        x: { field: "month" },
        y: {
          field: "demand",
          edit: move({
            pick: "sweep",
            guide: true,
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## What each renderer supports

Both renderers draw every mark, element, guide and effect, and report every pointer gesture. A renderer declares each further capability in `supports`. When a spec asks for a capability that its renderer does not declare, Elicit.js warns.

| `supports` | Covers | `D3Renderer` | `CanvasRenderer` |
| --- | --- | --- | --- |
| `keyboard` | Tab focus on editable marks, arrow-key nudges, `focusOutline` | yes | no |
| `textEditor` | Typing into a mark with `edit.editText()` | yes | no |
| `filter` | The `filter` prop of an [effect](https://elicitjs.github.io/effects.md#mechanisms) | yes | in browsers whose 2D context has `filter` |
| `overflow` | `overflow: "visible"` | yes | no |
| `shaders` | Shader [looks](https://elicitjs.github.io/looks.md) | no | in browsers with WebGL |

The canvas renderer also differs from the SVG renderer in three ways that no `supports` key covers:

- The canvas renderer finds the mark under the pointer by geometry, with a 4px tolerance around every shape. The SVG renderer tests the drawn shape exactly.
- The canvas renderer tests a path node along the node's `points`, so a custom mark that emits only `d` draws the path, and the path takes no press.
- The canvas renderer draws pixels, so a mark has no DOM element to style with CSS, to select in a test, or to expose to a screen reader.

A custom renderer sets `supports` to the capabilities that the renderer implements. A renderer with no `supports` declares no capability. A custom renderer can also define `destroy()`, which `chart.destroy()` calls so the renderer can release its listeners and caches.
