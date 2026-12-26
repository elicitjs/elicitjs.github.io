# Renderers

> Source: https://elicitjs.github.io/renderers/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A mark builds plain-data **scene nodes**, such as a circle at `cx, cy`, a rect or a path. Elicit.js hands the whole scene to a **renderer**, which draws the nodes and reports the pointer's gestures back to the engine. Only the renderer touches the screen, so marks, edits, scales, guides and constraints behave the same under any renderer. Set the renderer with `renderer` on the spec.

`renderer` defaults to `"svg"`, which draws with the SVG renderer, `D3Renderer`. `renderer: "canvas"` selects `CanvasRenderer`, which draws to a `<canvas>` through the same contract: the engine calls `render(context)`, and the renderer reports events through `context.onEvent`. A JSON spec takes the same two names. A JS spec also takes any object that meets the contract, given as an instance. The examples below run on canvas. Every edit behaves as it does under SVG, because the engine runs the edits and the renderer only reports the gestures. [What each renderer supports](#supports) lists where the two renderers differ.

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

## Keyboard and typing, on canvas

The canvas renderer keeps one hidden element inside the `<canvas>` for each mark that takes [keyboard focus](https://elicitjs.github.io/editing/gestures.md#keyboard). The hidden element gives the mark a Tab stop, and gives a screen reader the mark's role and name. When a mark has focus, the canvas renderer paints the mark's outline.

`editText()` opens the same text field as under SVG. The canvas renderer lays the field over the mark and redraws the mark as you type.

### Example: Typing into notes drawn on a canvas

The chart sets renderer: "canvas". editText() opens a text field over a note, and move() on x and y takes a drag and the arrow keys.

Try: **Double-click** a note and type. **Click** outside the note to commit the text. Press **Tab** to focus a note, then press the **arrow keys** to move the note.

```javascript
const chart = Elicit({
  width: 380,
  height: 220,
  renderer: "canvas",
  axes: false,
  margins: {
    top: 10,
    right: 10,
    bottom: 10,
    left: 10,
  },
  schema: {
    note: {
      type: "categorical",
      open: true,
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
  data: [
    { note: "Ask the nurses", x: 25, y: 50 },
    { note: "Count the beds", x: 75, y: 50 },
  ],
  marks: [
    sticker({
      fill: "#EBD6AD",
      edits: [editText({ multiline: true })],
      channels: {
        // `move()` on `x` drags the note and takes the
        // arrow keys.
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        width: { value: 130 },
        text: { field: "note" },
      },
    }),
  ],
});
mount(chart.dom());
```

## What each renderer supports

Both renderers draw every mark, element, guide and effect, and report every pointer and keyboard gesture. A renderer declares each further capability in `supports`. When a spec asks for a capability that its renderer does not declare, Elicit.js warns.

| `supports` | Covers | `D3Renderer` | `CanvasRenderer` |
| --- | --- | --- | --- |
| `keyboard` | Tab focus on editable marks, arrow-key nudges, `focusOutline` | yes | yes |
| `textEditor` | Typing into a mark with `edit.editText()` | yes | yes |
| `filter` | The `filter` prop of an [effect](https://elicitjs.github.io/effects.md#mechanisms) | yes | yes |
| `overflow` | `overflow: "visible"` | yes | yes |
| `shaders` | Shader [looks](https://elicitjs.github.io/looks.md) | no | in browsers with WebGL |

The canvas renderer also differs from the SVG renderer in two ways that no `supports` key covers:

- The canvas renderer finds the mark under the pointer by geometry, with a 4px tolerance around every shape. The SVG renderer adds the 4px tolerance to lines and tests a filled shape exactly.
- The canvas renderer draws pixels, so a mark has no DOM element to style with CSS. The hidden element of a focusable mark carries only the mark's role and name.

A custom renderer sets `supports` to the capabilities that the renderer implements. A renderer with no `supports` declares no capability. A custom renderer can also define `destroy()`, which `chart.destroy()` calls so the renderer can release its listeners and caches.
