# Looks

> Source: https://elicitjs.github.io/looks/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A **look** changes how Elicit.js draws the finished chart: by hand with `looks.rough()`, or through a shader with `looks.sketch()`, `looks.cartoon()`, `looks.halftone()` and `looks.custom()`. List the looks in `looks: [...]` on the `Elicit` spec. A look leaves the data, the scales and the gestures as they are. Looks are experimental, so their names and options may change.

## API reference

### `looks (on Elicit) · experimental`

Import `looks` from `elicitjs` and list the looks in the chart’s `looks: [...]`. A look changes how Elicit.js draws the chart, and leaves the data, the scales and the gestures as they are. `rough` draws in both renderers. `sketch`, `cartoon`, `halftone` and `custom` run as shaders and require `CanvasRenderer`.

JSON keyword: `looks.rough`, `looks.sketch`, `looks.cartoon`, `looks.halftone`, `looks.custom`

```ts
looks.rough({ scope?, roughness?, fill?, seed? }) → Look
looks.sketch({ scope?, amount?, grain?, seed? }) → Look
looks.cartoon({ scope?, levels?, outline?, ink? }) → Look
looks.halftone({ scope?, size?, angle? }) → Look
looks.custom(fragment, { scope?, uniforms?, seed? }) → Look
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `scope` | `'marks' \| 'frame'` | `'marks'` | `'marks'` covers the marks that draw data, and `'frame'` covers the whole chart. |
| `rough.roughness` | `number` | `1` | How far the lines stray, from 0 to 3. `0` draws true lines. |
| `rough.fill` | `'hachure' \| 'solid'` | `'hachure'` | `'hachure'` hatches a mark’s fill with lines, and `'solid'` fills the mark with colour. |
| `rough.seed / sketch.seed / custom.seed` | `number` | `1` | Sets the randomness of the look, so the same seed draws the same chart. A custom shader reads the seed as `u_seed`. |
| `sketch.amount` | `number` | `1.2` | How far the lines wobble, from 0 to 2. |
| `sketch.grain` | `number` | `0.25` | The strength of the pencil grain, from 0 to 1. |
| `cartoon.levels` | `number` | `4` | The number of colour steps per colour channel, from 2 to 16. |
| `cartoon.outline` | `number` | `1` | The strength of the ink line, from 0 to 1. |
| `cartoon.ink` | `string` | `near-black` | The ink line's colour. |
| `halftone.size` | `number` | `5` | The distance between dots in px, from 2 to 40. |
| `halftone.angle` | `number` | `30` | The angle of the dot screen, in degrees. |
| `custom fragment` | `string` |   | GLSL ES 1.00 source that defines `vec4 look(vec2 uv)`. |
| `custom.uniforms` | `{ [name]: number \| number[] }` |   | Numbers that the fragment reads by name. A number arrives as a `float`, and two to four numbers arrive as a `vec2`, `vec3` or `vec4`. |

## Drawn by hand

`looks.rough()` redraws each shape as a hand-held pen would: lines wobble and are drawn twice, corners overshoot, and a mark's fill is hatched. `looks.rough()` draws in both [renderers](https://elicitjs.github.io/renderers.md).

The pointer hits each shape's true outline, so a drag grabs a bar where the bar is drawn. `roughness` sets how far the lines stray, from 0 to 3. `fill: "solid"` fills a mark with colour in place of hatching. `seed` sets the randomness of the strokes, and the same `seed` draws the same chart every time.

### Example: A hand-drawn bar chart

looks: [looks.rough()] hatches the bars and makes their edges wobble. The drag reads each bar's true shape.

Try: **Drag** a bar up or down.

```javascript
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  looks: [looks.rough()],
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
    barY({
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move(),
        },
        fill: { field: "x" },
      },
    }),
  ],
});
mount(chart.dom());
```

## What a look covers

`scope` defaults to `"marks"`: the look covers the marks that draw data, and the axes, labels, legends and guides stay as drawn. `scope: "frame"` covers the whole chart.

`looks.rough()` leaves text as drawn in either scope. A shader look with `scope: "frame"` also runs over text, so tick labels wobble or break into dots.

### Example: A rough look over the whole frame

scope: "frame" redraws the axis lines and ticks along with the marks. fill: "solid" fills the dots.

Try: **Drag** a dot. The line follows the dot and is redrawn by hand.

```javascript
const points = d3.range(11).map((t) => ({
  t,
  v: 30 + 40 * Math.sin(t / 2) + t * 2,
}));
const chart = Elicit({
  width: 380,
  height: 260,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 30,
  },
  // `scope: "frame"` also redraws the axes.
  // `looks.rough()` leaves the text as drawn.
  looks: [
    looks.rough({
      scope: "frame",
      fill: "solid",
      roughness: 1.5,
    }),
  ],
  data: points,
  schema: {
    t: {
      type: "quantitative",
      domain: [0, 10],
    },
    v: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  marks: [
    lineY({
      strokeWidth: 2,
      curve: "catmullRom",
      channels: {
        x: { field: "t" },
        y: { field: "v" },
      },
    }),
    point({
      size: 6,
      channels: {
        x: { field: "t" },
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

## Shader looks

A shader look runs over the chart's pixels after the canvas renderer paints the chart. A shader look requires `renderer: "canvas"`. Under SVG, the chart draws without the shader look and logs a warning.

- `looks.sketch()` wobbles and doubles every line and gives fills a pencil grain. `amount` sets the wobble, from 0 to 2, and `grain` sets the grain, from 0 to 1.
- `looks.cartoon()` flattens the colours into `levels` steps and draws an ink line where the colour changes. `outline` sets the strength of the ink line, and `ink` sets the line's colour.
- `looks.halftone()` redraws the chart as dots `size` px apart, on a screen turned by `angle` degrees.

`sketch` and `cartoon` move each pixel by less than 4px, so the pointer hits a mark where the mark is drawn. `halftone` keeps each pixel within 4px up to a `size` of about 5.7. At a larger `size`, a dot can sit more than 4px from its mark, beyond the reach of a press.

### Example: Sketch

looks.sketch() on the canvas renderer wobbles the bars' edges and adds a pencil grain.

Try: **Drag** a bar.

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
  looks: [looks.sketch()],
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
    barY({
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move(),
        },
        fill: { field: "x" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Cartoon

looks.cartoon() flattens the bars' colours and draws an ink line round each bar.

Try: **Drag** a bar.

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
  looks: [looks.cartoon()],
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
    barY({
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move(),
        },
        fill: { field: "x" },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Halftone

looks.halftone() redraws the bars as a screen of dots. The axes stay as drawn, because the default scope covers only the marks.

Try: **Drag** a bar.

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
  looks: [looks.halftone()],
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
    barY({
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move(),
        },
        fill: { field: "x" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Your own shader

`looks.custom(fragment, options)` runs your GLSL. `fragment` is GLSL ES 1.00 source that defines `vec4 look(vec2 uv)`, which returns the pixel at `uv`. Both the frame you read and the pixel you return hold colour premultiplied by alpha.

A fragment can read and call:

| Name | Type | Description |
| --- | --- | --- |
| `u_frame` | `sampler2D` | The painted chart. |
| `u_resolution` | `vec2` | The frame's size in device px. |
| `u_pixelRatio` | `float` | The number of device px per chart px. |
| `u_seed` | `float` | The look's `seed` option. |
| `chartPx(uv)` | `vec2` | Converts a `uv` into chart px, with the origin at the top-left corner. |
| `toUv(px)` | `vec2` | Converts chart px into a `uv`. |
| `hash(p)` | `float` | Returns noise from 0 to 1 at a `vec2`, with a new value at every point. |
| `noise(p)` | `float` | Returns noise from 0 to 1 at a `vec2`, smooth between whole numbers. |

`uniforms` passes your own numbers under their own names: a number arrives as a `float`, and two to four numbers arrive as a `vec2`, `vec3` or `vec4`.

Elicit.js skips a fragment that fails to compile, and logs the compiler's error. A shader that moves a pixel further than 4px draws a mark away from the place where the pointer hits the mark.

### Example: A custom shader

looks.custom(wave, { uniforms }) runs the fragment in wave. The fragment shifts each row of pixels sideways by the strength uniform and mixes in the tint uniform.

Try: **Edit** `strength` or `tint` in the code. The chart redraws with the new values.

```javascript
// `look` returns the pixel at `uv`. This `look` shifts
// each row of pixels sideways and tints the row.
const wave = `
vec4 look(vec2 uv) {
  vec2 p = chartPx(uv);
  p.x += sin(p.y / 9.0) * strength;
  vec4 c = texture2D(u_frame, toUv(p));
  return vec4(mix(c.rgb, tint * c.a, 0.3), c.a);
}`;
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
  looks: [
    looks.custom(wave, {
      uniforms: {
        strength: 2.5,
        tint: [1, 0.3, 0.6],
      },
    }),
  ],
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
    barY({
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move(),
        },
        fill: { field: "x" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Several looks

`looks.rough()` runs first. Shader looks with `scope: "marks"` run next, in list order, and shader looks with `scope: "frame"` run last, in list order.

### Example: Rough and sketch looks applied in order

looks.rough() redraws the shapes by hand. looks.sketch() then adds a light wobble and a pencil grain to the whole frame.

Try: **Drag** a bar.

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
  looks: [
    looks.rough({ scope: "frame" }),
    looks.sketch({
      scope: "frame",
      amount: 0.5,
      grain: 0.4,
    }),
  ],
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
    barY({
      channels: {
        x: { field: "x" },
        y: {
          field: "y",
          edit: move(),
        },
        fill: { field: "x" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Faces, emoji and glyphs

A look covers a glyph part by part, and each part keeps its own edit. `looks.rough()` redraws shapes, so `looks.rough()` covers a [`face`](https://elicitjs.github.io/marks/face.md) and a [`composite`](https://elicitjs.github.io/marks/composite.md) glyph, such as the plant from the [glyph case study](https://elicitjs.github.io/case-studies/glyphs.md). A [`symbol`](https://elicitjs.github.io/marks/symbol.md) channel draws an emoji as text, so `looks.rough()` leaves the emoji as drawn, and a shader look covers the emoji.

### Example: A face drawn by hand

looks.rough({ fill: "solid", roughness: 1.6 }) redraws the head, the eyes, the brows and the mouth of a face by hand.

Try: **Drag** the mouth, an eye or a brow.

```javascript
const chart = Elicit({
  width: 340,
  height: 340,
  // `looks.rough()` redraws every part by hand, and
  // each part keeps its own drag.
  looks: [
    looks.rough({
      fill: "solid",
      roughness: 1.6,
    }),
  ],
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
  },
  data: [
    {
      curve: 0.7,
      smirk: 0.5,
      aperture: 0.6,
      squint: 0.2,
      browH: 0.5,
      browT: 0.4,
    },
  ],
  schema: {
    curve: {
      type: "quantitative",
      domain: [0, 1],
    },
    smirk: {
      type: "quantitative",
      domain: [0, 1],
    },
    aperture: {
      type: "quantitative",
      domain: [0, 1],
    },
    squint: {
      type: "quantitative",
      domain: [0, 1],
    },
    browH: {
      type: "quantitative",
      domain: [0, 1],
    },
    browT: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    face({
      channels: {
        // The mouth is one part, so one drag sets both
        // mouth channels: the vertical motion sets
        // `mouthCurve`, and the horizontal motion sets
        // `mouthAsym`, which tilts the mouth into a
        // smirk.
        mouthCurve: {
          field: "curve",
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
        mouthAsym: {
          field: "smirk",
          edit: slide({
            axis: "x",
            increase: "right",
          }),
        },
        // Each eye is one ellipse. A horizontal drag
        // sets `eyeScale`, which opens the eye, and a
        // vertical drag sets `eyeSquint`, which narrows
        // the eye.
        eyeScale: {
          field: "aperture",
          edit: slide({
            axis: "x",
            increase: "right",
          }),
        },
        eyeSquint: {
          field: "squint",
          edit: slide({
            axis: "y",
            increase: "down",
          }),
        },
        // Each brow is one tick. `browHeight` is a
        // position in the face's frame, so `move()`
        // converts the pointer back into a height.
        // `browTilt` is a magnitude, so `slide()` sets
        // the tilt.
        browHeight: {
          field: "browH",
          edit: move({ channels: ["y"] }),
        },
        browTilt: {
          field: "browT",
          edit: slide({
            axis: "x",
            increase: "right",
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: A face drawn as a cartoon

looks.cartoon() draws the same face on canvas, with flat colour and an ink line round every part.

Try: **Drag** the mouth, an eye or a brow.

```javascript
const chart = Elicit({
  width: 340,
  height: 340,
  renderer: "canvas",
  looks: [looks.cartoon()],
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
  },
  data: [
    {
      curve: 0.7,
      smirk: 0.5,
      aperture: 0.6,
      squint: 0.2,
      browH: 0.5,
      browT: 0.4,
    },
  ],
  schema: {
    curve: {
      type: "quantitative",
      domain: [0, 1],
    },
    smirk: {
      type: "quantitative",
      domain: [0, 1],
    },
    aperture: {
      type: "quantitative",
      domain: [0, 1],
    },
    squint: {
      type: "quantitative",
      domain: [0, 1],
    },
    browH: {
      type: "quantitative",
      domain: [0, 1],
    },
    browT: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    face({
      channels: {
        // The mouth is one part, so one drag sets both
        // mouth channels: the vertical motion sets
        // `mouthCurve`, and the horizontal motion sets
        // `mouthAsym`, which tilts the mouth into a
        // smirk.
        mouthCurve: {
          field: "curve",
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
        mouthAsym: {
          field: "smirk",
          edit: slide({
            axis: "x",
            increase: "right",
          }),
        },
        // Each eye is one ellipse. A horizontal drag
        // sets `eyeScale`, which opens the eye, and a
        // vertical drag sets `eyeSquint`, which narrows
        // the eye.
        eyeScale: {
          field: "aperture",
          edit: slide({
            axis: "x",
            increase: "right",
          }),
        },
        eyeSquint: {
          field: "squint",
          edit: slide({
            axis: "y",
            increase: "down",
          }),
        },
        // Each brow is one tick. `browHeight` is a
        // position in the face's frame, so `move()`
        // converts the pointer back into a height.
        // `browTilt` is a magnitude, so `slide()` sets
        // the tilt.
        browHeight: {
          field: "browH",
          edit: move({ channels: ["y"] }),
        },
        browTilt: {
          field: "browT",
          edit: slide({
            axis: "x",
            increase: "right",
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: Emoji inked by the cartoon look

looks.cartoon() inks the emoji symbols. The axes stay as drawn, because the default scope covers only the marks.

Try: **Click** an emoji to cycle its mood.

```javascript
const chart = Elicit({
  width: 380,
  height: 250,
  renderer: "canvas",
  // The `symbol` channel draws each emoji as text, so
  // only a shader look covers the emoji.
  looks: [looks.cartoon()],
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

### Example: Emoji drawn with the sketch look

looks.sketch({ amount: 2, grain: 0.5 }) makes the emoji wobble and gives the emoji a pencil grain.

Try: **Click** an emoji to cycle its mood.

```javascript
const chart = Elicit({
  width: 380,
  height: 250,
  renderer: "canvas",
  looks: [
    looks.sketch({
      amount: 2,
      grain: 0.5,
    }),
  ],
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

### Example: A plant glyph hatched by hand

looks.rough() hatches the plant glyph from the glyph case study. The hatching leaves gaps between its lines, so the stem shows through the flower.

Try: **Drag** the flower up, down or sideways, or drag a leaf outwards.

```javascript
const chart = Elicit({
  width: 320,
  height: 340,
  looks: [looks.rough()],
  margins: {
    top: 10,
    right: 10,
    bottom: 10,
    left: 10,
  },
  // The single row holds three answers about the
  // reader's week, and the plant glyph draws all three.
  data: [{ energy: 0.5, joy: 0.4, support: 0.5 }],
  schema: {
    // `energy` sets the height of the stem.
    energy: {
      type: "quantitative",
      domain: [0, 1],
    },
    // `joy` sets the size of the flower.
    joy: {
      type: "quantitative",
      domain: [0, 1],
    },
    // `support` sets the size of the leaves.
    support: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    // Each part takes positions in the glyph's own
    // units: x and y run from -1 to 1, with y pointing
    // up.
    composite({
      channels: { size: { value: 150 } },
      parts: [
        // `energy` sets the top of the stem. The flower
        // below reads the same field over the same
        // frame range, so the flower stays on the stem.
        ruleX({
          channels: {
            x: { frame: 0 },
            y1: { frame: -0.55 },
            y2: {
              field: "energy",
              frame: [-0.15, 0.65],
            },
            stroke: { value: "#4d7c0f" },
            strokeWidth: { value: 6 },
          },
        }),
        // Each of the two leaves reads `support` for
        // both its centre and its width, so the leaf's
        // inner edge stays on the stem as the leaf
        // grows.
        ellipse({
          channels: {
            x: {
              field: "support",
              frame: [-0.08, -0.3],
            },
            y: { frame: -0.3 },
            rx: {
              field: "support",
              frame: [0.06, 0.28],
              edit: slide({
                axis: "x",
                increase: "left",
              }),
            },
            ry: { frame: 0.07 },
            angle: { value: -25 },
            fill: { value: "#65a30d" },
          },
        }),
        ellipse({
          channels: {
            x: {
              field: "support",
              frame: [0.08, 0.3],
            },
            y: { frame: -0.3 },
            rx: {
              field: "support",
              frame: [0.06, 0.28],
              edit: slide({
                axis: "x",
                increase: "right",
              }),
            },
            ry: { frame: 0.07 },
            angle: { value: 25 },
            fill: { value: "#65a30d" },
          },
        }),
        // The rect draws the pot.
        rect({
          channels: {
            x1: { frame: -0.3 },
            x2: { frame: 0.3 },
            y1: { frame: -0.95 },
            y2: { frame: -0.55 },
            fill: { value: "#b45309" },
          },
        }),
        // Drag the flower up or down to set `energy`,
        // or sideways to set `joy`.
        point({
          channels: {
            y: {
              field: "energy",
              frame: [-0.15, 0.65],
              edit: move({ channels: ["y"] }),
            },
            size: {
              field: "joy",
              frame: [0.08, 0.3],
              edit: slide({
                axis: "x",
                increase: "right",
              }),
            },
            fill: { value: "#db2777" },
          },
        }),
        point({
          channels: {
            y: {
              field: "energy",
              frame: [-0.15, 0.65],
            },
            size: {
              field: "joy",
              frame: [0.03, 0.11],
            },
            fill: { value: "#fde047" },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

### Example: A plant glyph drawn in halftone dots

looks.halftone({ size: 4 }) draws the same plant on canvas as a screen of dots.

Try: **Drag** the flower or a leaf.

```javascript
const chart = Elicit({
  width: 320,
  height: 340,
  renderer: "canvas",
  looks: [looks.halftone({ size: 4 })],
  margins: {
    top: 10,
    right: 10,
    bottom: 10,
    left: 10,
  },
  // The single row holds three answers about the
  // reader's week, and the plant glyph draws all three.
  data: [{ energy: 0.5, joy: 0.4, support: 0.5 }],
  schema: {
    // `energy` sets the height of the stem.
    energy: {
      type: "quantitative",
      domain: [0, 1],
    },
    // `joy` sets the size of the flower.
    joy: {
      type: "quantitative",
      domain: [0, 1],
    },
    // `support` sets the size of the leaves.
    support: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    // Each part takes positions in the glyph's own
    // units: x and y run from -1 to 1, with y pointing
    // up.
    composite({
      channels: { size: { value: 150 } },
      parts: [
        // `energy` sets the top of the stem. The flower
        // below reads the same field over the same
        // frame range, so the flower stays on the stem.
        ruleX({
          channels: {
            x: { frame: 0 },
            y1: { frame: -0.55 },
            y2: {
              field: "energy",
              frame: [-0.15, 0.65],
            },
            stroke: { value: "#4d7c0f" },
            strokeWidth: { value: 6 },
          },
        }),
        // Each of the two leaves reads `support` for
        // both its centre and its width, so the leaf's
        // inner edge stays on the stem as the leaf
        // grows.
        ellipse({
          channels: {
            x: {
              field: "support",
              frame: [-0.08, -0.3],
            },
            y: { frame: -0.3 },
            rx: {
              field: "support",
              frame: [0.06, 0.28],
              edit: slide({
                axis: "x",
                increase: "left",
              }),
            },
            ry: { frame: 0.07 },
            angle: { value: -25 },
            fill: { value: "#65a30d" },
          },
        }),
        ellipse({
          channels: {
            x: {
              field: "support",
              frame: [0.08, 0.3],
            },
            y: { frame: -0.3 },
            rx: {
              field: "support",
              frame: [0.06, 0.28],
              edit: slide({
                axis: "x",
                increase: "right",
              }),
            },
            ry: { frame: 0.07 },
            angle: { value: 25 },
            fill: { value: "#65a30d" },
          },
        }),
        // The rect draws the pot.
        rect({
          channels: {
            x1: { frame: -0.3 },
            x2: { frame: 0.3 },
            y1: { frame: -0.95 },
            y2: { frame: -0.55 },
            fill: { value: "#b45309" },
          },
        }),
        // Drag the flower up or down to set `energy`,
        // or sideways to set `joy`.
        point({
          channels: {
            y: {
              field: "energy",
              frame: [-0.15, 0.65],
              edit: move({ channels: ["y"] }),
            },
            size: {
              field: "joy",
              frame: [0.08, 0.3],
              edit: slide({
                axis: "x",
                increase: "right",
              }),
            },
            fill: { value: "#db2777" },
          },
        }),
        point({
          channels: {
            y: {
              field: "energy",
              frame: [-0.15, 0.65],
            },
            size: {
              field: "joy",
              frame: [0.03, 0.11],
            },
            fill: { value: "#fde047" },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Limits

- A shader look reads the chart's pixels. A chart that draws [`geoTile()`](https://elicitjs.github.io/marks/geo.md) tiles from a server without CORS headers draws without its shader looks and logs a warning.
- A browser with no WebGL draws the chart without its shader looks and logs a warning.
- A chart wider or taller than the GPU's texture limit, in device px, draws without its shader looks and logs a warning.
- `looks.rough()` leaves text and images as drawn.
