# Face (emotion)

> Source: https://elicitjs.github.io/marks/face/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`face()` draws each row as a face whose features encode the row's fields. `face()` returns a [composite in box mode](https://elicitjs.github.io/marks/composite.md#box): a `point` head, two `ellipse` eyes, two `tickY` brows and a `curveY` mouth, placed in the face's box. Each of the six face parameters is a channel on one part. Give a parameter a `field` and an `edit`, and a drag on the feature writes the field: pull the mouth into a smile, widen an eye, or tilt a brow.

## API reference

### `face(options)`

Draws each row as a face. Import `plot` from `elicitjs`. `face()` returns a [composite in box mode](https://elicitjs.github.io/marks/composite.md#box): a `point` head, two `ellipse` eyes, two `tickY` brows and a `curveY` mouth, each placed in the face’s box. Each feature is a separate drag target, and each parameter takes the ordinary edits. The `x` and `y` channels place the face’s centre. Without `x` and `y`, the face sits at the centre of the plot.

JSON keyword: `plot.face`

```ts
face({ channels, size, ink, edits, id }) → Mark[]
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `FaceChannels` | `emotion preset` | The six face parameters are channels. Give a parameter a field and an edit, as in `mouthCurve: { field: 'joy', edit: slide({ axis: 'y' }) }`, or a constant with `{ value: 0.8 }`, a fraction of the parameter’s travel from 0 to 1. A parameter left out stays at its neutral value. When `channels` sets none of the six, `face()` applies the emotion preset: `mouthCurve` encodes `valence` and `eyeScale` encodes `arousal`, without edits. Setting any one parameter replaces the preset. |
| `size` | `number \| ChannelSpec` | `half a band slot, else min(w,h)·0.35` | Sets the box’s half-size and the head’s radius, so every feature scales with `size`. Set `size` when you draw many faces, so neighbouring faces stay apart. |
| `ink` | `string` | `'#1f2937'` | The colour of the eyes, brows and mouth. |
| `channels.x / .y` | `ChannelSpec` |   | Place the face’s centre in the plot, for a row of faces or a scatter in emotion space. An edit on `x` or `y` goes on the box, which covers the whole face, so `move()` picks the face up from anywhere on the face. |
| `fill, stroke` | `style` | `'#FFD666' / '#B7791F'` | The head's fill and outline colours. |
| `edits` | `Edit[]` |   | Mark-level edits. `face()` puts mark-level edits on the box, which covers the whole face, so an edit such as `create` fires once per gesture. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `mouthCurve` | `→ mouth curvature` | Bends the mouth from a deep frown ∩ at the low end of the domain to a deep smile ∪ at the high end. Suggested edit: `slide({ axis: 'y', increase: 'up' })`. The emotion preset encodes `valence` on `mouthCurve`. |
| `mouthAsym` | `→ mouth angle` | Tilts the mouth from centred into a smirk, by up to 20° either way. Suggested edit: `rotate({ pivot: 'mark', pick: 'direct' })`. |
| `eyeScale` | `→ eye rx` | Sets each eye’s horizontal radius, from pinpricks at the low end to wide eyes at the high end. Suggested edit: `slide({ axis: 'x', increase: 'right' })`. The emotion preset encodes `arousal` on `eyeScale`. |
| `eyeSquint` | `→ eye ry` | Sets each eye’s vertical radius, from round at the low end to flat at the high end. Suggested edit: `slide({ axis: 'y', increase: 'down' })`. When `eyeSquint` is left out, each eye’s vertical radius follows `eyeScale`, so the eyes stay round as they widen. |
| `browHeight` | `→ brow y` | Raises the brows, from low over the eyes at the low end to high at the high end. Suggested edit: `slide({ axis: 'y', increase: 'up' })`. |
| `browTilt` | `→ brow angle` | Tilts each brow about the brow’s midpoint, from sad, with the outer ends down, at the low end to angry, with the inner ends down, at the high end. The two brows tilt in mirror image, by up to 45°. Suggested edit: `slide({ axis: 'x', increase: 'right' })`. A `rotate` about the brow’s midpoint sweeps the whole range in a few pixels, because every point on a brow lies close to the midpoint. |
| `x, y` | `→ box x, y` | Place the face’s centre. Without `x` and `y`, the face sits at the centre of the plot. `move()` on either channel picks up the whole face. |
| `size` | `→ box size` | Sets the box’s half-size, which the head draws as its radius. `resize()` on `size` scales the whole face. |

Returns / emits: An **array of marks**, which `Elicit` flattens. The composite’s **box** comes first and draws one invisible circle per row, so `move()` or `resize()` on `x`, `y` or `size` picks up the whole face. The head, eyes, brows and mouth follow.

## Valence and arousal on one face

When `channels` sets none of the six parameters, `face()` applies the emotion preset: `mouthCurve` encodes `valence` and `eyeScale` encodes `arousal`. The preset carries no edits, so a preset face draws the two fields and writes neither. To make the mouth and eyes draggable, declare both channels with an `edit`, as in this example. Setting any parameter in `channels` replaces the whole preset.

A face's edits are ordinary edits on the parts' channels. In this example, a `slide` sets the mouth's curvature, and a `slide` sets each eye's horizontal radius. Each drag converts the pointer back into a value through the field's scale, and the whole face re-derives.

### Example: A face that sets valence and arousal

mouthCurve writes valence and eyeScale writes arousal, the two fields of the emotion preset. You drag the mouth and the eyes themselves.

Try: **Drag** the mouth up or down to set valence, or **drag** an eye sideways to set arousal.

```javascript
const chart = Elicit({
  width: 320,
  height: 320,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
  },
  data: [{ valence: 0.3, arousal: 0.1 }],
  schema: {
    valence: {
      type: "quantitative",
      domain: [-1, 1],
    },
    arousal: {
      type: "quantitative",
      domain: [-1, 1],
    },
  },
  marks: [
    // The emotion preset encodes `valence` with
    // `mouthCurve` and `arousal` with `eyeScale`,
    // without edits. Declaring the two channels here
    // with a `slide()` makes `valence` and `arousal`
    // editable. Each parameter is a channel on one
    // part, so each parameter takes the ordinary edits.
    face({
      channels: {
        mouthCurve: {
          field: "valence",
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
        eyeScale: {
          field: "arousal",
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

## Binding all six parameters

Set any of the six parameters in `channels`, each as a `{ field }` with an `edit`. A parameter left out stays at its neutral value. In this example, all six parameters encode a field:

- `mouthCurve` and `mouthAsym`: a vertical drag on the mouth bends the mouth, and a horizontal drag tilts the mouth into a smirk.
- `eyeScale` and `eyeSquint`: a horizontal drag on an eye opens the eye, and a vertical drag squints the eye.
- `browHeight` and `browTilt`: a vertical drag on a brow raises or lowers the brow, and a horizontal drag tilts the brow.

Two parameters on one part share one drag. `eyeScale` sets the eye's `rx` and `eyeSquint` sets the eye's `ry`, two channels on one `ellipse`. Elicit.js runs every edit on a part on each drag of that part, so give the two edits different axes: `axis: "x"` on one and `axis: "y"` on the other. Two slides with the same `axis` write both fields from the same pointer travel.

`browTilt` sets a brow's `angle`, and this example edits the tilt with `slide`. A `rotate` with `pivot: "mark"` turns the brow about the brow's midpoint, and every point you can grab on a brow lies close to that midpoint. A drag of a few pixels near the midpoint then sweeps the tilt from one end of its range to the other.

### Example: A Chernoff face with six editable parameters

Each of the six parameters encodes its own field and carries an edit. A drag on the mouth, an eye or a brow changes the expression.

Try: **Drag** the mouth, an eye or a brow. Each feature is a separate mark, so a drag changes only the fields of that feature.

```javascript
const chart = Elicit({
  width: 340,
  height: 340,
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
        // of the mouth's parameters. The drag's
        // vertical component bends the mouth, and the
        // horizontal component tilts the mouth into a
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
        // sets `rx`, which opens the eye, and a
        // vertical drag sets `ry`, which squints the
        // eye.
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
        // Each brow is one tick. The brow's height is a
        // positional channel in the face's box, so
        // `move()` converts the pointer back through
        // the height's scale. The tilt is an angle, so
        // a `slide()` sets the tilt.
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

## Many faces in one chart

With an `x` or `y` channel, `face()` places each row's face like a `point`, and each face gets its own box. Set `x: { field: 'valence' }` and `y: { field: 'arousal' }`, and the faces form a scatter in emotion space. An edit to a face's valence or arousal then moves the face.

### Example: A face for each person's mood

x places one face per person along a categorical axis. A drag on a face's mouth or eyes sets that person's valence or arousal.

Try: **Drag** a face's mouth or an eye. Only that person's row changes.

```javascript
const chart = Elicit({
  width: 540,
  height: 260,
  margins: {
    top: 16,
    right: 20,
    bottom: 34,
    left: 20,
  },
  axes: {
    x: {},
    y: false,
  },
  data: [
    { who: "Ana", valence: 0.6, arousal: 0.4 },
    { who: "Ben", valence: -0.5, arousal: -0.2 },
    { who: "Cy", valence: 0.1, arousal: 0.8 },
  ],
  schema: {
    who: {
      type: "categorical",
      domain: ["Ana", "Ben", "Cy"],
    },
    valence: {
      type: "quantitative",
      domain: [-1, 1],
    },
    arousal: {
      type: "quantitative",
      domain: [-1, 1],
    },
  },
  marks: [
    face({
      size: 46,
      channels: {
        x: { field: "who" },
        // The emotion preset draws the same two fields
        // without edits. Declaring the channels with an
        // edit makes `valence` and `arousal` the fields
        // that a drag writes. Each face draws its own
        // row, so a drag on Ana's mouth writes only
        // Ana's row.
        mouthCurve: {
          field: "valence",
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
        eyeScale: {
          field: "arousal",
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

## Moving and resizing a face

`x`, `y` and `size` place the face's box, which lies under the head. Give `x` and `y` fields and put `move()` on `x`, and a drag on the head moves the whole face. The eyes, brows and mouth draw above the box, so a drag on one of them still edits the expression.

### Example: Moving a face by its head

x carries move() with channels: ["x", "y"], so a drag on the head writes px and py. The mouth and eyes still write valence and arousal.

Try: **Drag** the head to move the face, or **drag** the mouth or an eye to change the expression.

```javascript
const chart = Elicit({
  width: 340,
  height: 320,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
  },
  data: [
    { px: 0.1, py: 0.1, valence: 0.4, arousal: 0.2 },
  ],
  schema: {
    px: {
      type: "quantitative",
      domain: [-1, 1],
    },
    py: {
      type: "quantitative",
      domain: [-1, 1],
    },
    valence: {
      type: "quantitative",
      domain: [-1, 1],
    },
    arousal: {
      type: "quantitative",
      domain: [-1, 1],
    },
  },
  marks: [
    face({
      size: 62,
      channels: {
        // `x` and `y` place the face's box, which lies
        // under the head. The `move()` on `x` goes to
        // the box, so a drag on the head moves the
        // face. The eyes, brows and mouth draw above
        // the box, so a drag on one of them edits the
        // expression.
        x: {
          field: "px",
          edit: move({ channels: ["x", "y"] }),
        },
        y: { field: "py" },
        mouthCurve: {
          field: "valence",
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
        eyeScale: {
          field: "arousal",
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

`size` sets both the head's radius and the box's half-size, so a `resize()` on `size` scales every feature. Put either `resize()` or `move()` on a face. The two edits share one grab target, the box, and Elicit.js runs both edits on every drag of the box, so one drag would move and resize the face at once.

### Example: Resizing a face by its head

size encodes mag and carries resize(). The eyes, brows and mouth sit at fractions of the box, so they grow with the head.

Try: **Drag** the head outward to grow the face, or inward to shrink the face.

```javascript
const chart = Elicit({
  width: 340,
  height: 320,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
  },
  data: [{ mag: 55, valence: 0.4 }],
  schema: {
    mag: {
      type: "quantitative",
      domain: [30, 90],
    },
    valence: {
      type: "quantitative",
      domain: [-1, 1],
    },
  },
  marks: [
    face({
      channels: {
        // `size` sets the head's radius and the box's
        // half-size, so resizing the head scales every
        // feature. Give `size` a range in px, because
        // the default size range, [3, 18], suits a dot.
        size: {
          field: "mag",
          scale: { range: [30, 92] },
          edit: resize(),
        },
        mouthCurve: {
          field: "valence",
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Showing a handle's track

A positional channel inside the box draws through a scale of its own, so a `move()` on the channel travels the scale's range and stops at either end. `guide: { track: true }` on the edit draws that range as a dashed segment. `track` is off by default, even under `guide: true`.

### Example: A brow drawn with its dashed track

browHeight encodes brow and carries move() on y. The dashed segment shows the range of the brow's frame scale, and a drag past either end stops at the end of the domain.

Try: **Drag** a brow up and down along its dashed track.

```javascript
const chart = Elicit({
  width: 320,
  height: 300,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
  },
  data: [{ brow: 0.5 }],
  schema: {
    brow: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    face({
      channels: {
        // A brow's height is a positional channel in
        // the face's box, so `move()` converts the
        // pointer back into `brow` through the scale
        // that placed the brow. The scale's pixel range
        // sets the brow's travel, and `guide: { track:
        // true }` draws that range.
        browHeight: {
          field: "brow",
          edit: move({
            channels: ["y"],
            guide: { track: true },
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Adding a face for each day

`create` adds a face as it adds a `point` (see [what can be created](https://elicitjs.github.io/editing/existence.md#what-can-create)). A click on empty space converts the pointer through the x and y scales into a new row, and every part of the face draws the new row. `face()` puts mark-level `edits` on the face's box, so `create` fires once per click.

In this example, three days of the week start with a face. Click an empty day to add a face for that day. The click's height sets `mood`, and `mouthCurve` also encodes `mood`, so the new face smiles more the higher you click. `unique({ field: "day" })` rejects a second row for a day, so each day holds at most one face.

### Example: Adding a face by clicking an empty day

create() writes day from the ordinal x scale and mood from the y scale. unique({ field: "day" }) rejects a second face for a day. mouthCurve encodes the same mood field, so a new face's smile matches the height of the click.

Try: **Click** an empty day to add a face, or **drag** a mouth to change that day's mood.

```javascript
const chart = Elicit({
  width: 560,
  height: 300,
  margins: {
    top: 16,
    right: 20,
    bottom: 32,
    left: 34,
  },
  axes: {
    x: {},
    y: {},
  },
  data: [
    { day: "Mon", mood: 0.7 },
    { day: "Wed", mood: 0.4 },
    { day: "Sat", mood: 0.9 },
  ],
  schema: {
    // `day` is ordinal, so x lists the days from Mon to
    // Sun on a band scale.
    day: {
      type: "ordinal",
      domain: [
        "Mon",
        "Tue",
        "Wed",
        "Thu",
        "Fri",
        "Sat",
        "Sun",
      ],
    },
    // `mood` records how good the day felt, from 0 to
    // 1. `mood` sets both y and the smile.
    mood: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  constraints: [unique({ field: "day" })],
  marks: [
    face({
      size: 24,
      channels: {
        x: { field: "day" },
        y: { field: "mood" },
        // The smile encodes `mood`, the field on y, so
        // a click higher up creates a happier face with
        // no extra field to seed. The `slide()` makes a
        // drag on the mouth write `mood` too, so the
        // smile and the y position always show the same
        // value.
        mouthCurve: {
          field: "mood",
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
      },
      // A click on an empty day converts the pointer
      // into a `day` and a `mood` and mints one face
      // there. `face()` puts mark-level edits on the
      // face's box, so `create` fires once per click. A
      // click on an existing face goes to that face and
      // creates no row. `unique` rejects a click in a
      // day that already has a face.
      edits: [create({ channels: ["x", "y"] })],
    }),
  ],
});
mount(chart.dom());
```

## Building a face from a composite

`face()` builds the face from public marks, so you can assemble a face yourself. A composite can also [draw a network's nodes as faces](https://elicitjs.github.io/marks/network/drawing.md#faces). The example below writes out a smaller face in full: a `point` head, two `ellipse` eyes, two `tickY` brows and a `curveY` mouth, each placed in the [composite's box](https://elicitjs.github.io/marks/composite.md#box).

`frame:` places a number in the box's units: `x` and `y` run from `-1` to `1` with y up, and radii are fractions of the half-size. A part with no position sits at the box's centre, where the head goes. A channel with a field and `frame: [0.05, 0.19]` converts the field's declared domain into that slice of the box. The channel's edit converts a drag back through the same scale.

Each brow is a `tickY` that spans a chord, and `worry` sets both the brow's height and its tilt. The tilt ranges mirror each other, `[45, -45]` on the left brow and `[-45, 45]` on the right, so a rising `worry` tilts both brows into the same expression. Elicit.js builds a separate `frame:` scale for each part, so the two ranges stay independent.

### Example: A face written out as a composite

composite() groups a point head, two ellipse eyes, two tickY brows and a curveY mouth, as face() does.

Try: **Drag** an eye sideways to open the eye, **drag** a brow down to raise worry, or **drag** the mouth up and down to set mood.

```javascript
const chart = Elicit({
  width: 320,
  height: 300,
  margins: {
    top: 12,
    right: 12,
    bottom: 12,
    left: 12,
  },
  data: [{ openness: 0.7, mood: 0.8, worry: 0.35 }],
  schema: {
    openness: {
      type: "quantitative",
      domain: [0, 1],
    },
    mood: {
      type: "quantitative",
      domain: [0, 1],
    },
    worry: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    // This composite builds the parts that `face()`
    // returns. A part with a `frame:` channel switches
    // the composite to box mode. The composite's x, y
    // and size place the box. A `frame:` channel places
    // a part inside the box: x and y run from -1 to 1
    // with y up, and radii are fractions of the
    // half-size.
    composite({
      id: "myface",
      channels: { size: { value: 92 } },
      parts: [
        // The head fills the box with radius 1 in box
        // units. The head sets no position, so the head
        // sits at the box's centre.
        point({
          channels: {
            size: { frame: 1 },
            fill: { value: "#FFD666" },
            stroke: { value: "#B7791F" },
          },
        }),
        // `rx` converts the domain of `openness` into a
        // slice of the box, so a drag across the same
        // fraction of the head sets the same value at
        // any head size.
        ellipse({
          channels: {
            x: { frame: -0.4 },
            y: { frame: 0.16 },
            rx: {
              field: "openness",
              frame: [0.05, 0.19],
              edit: slide({
                axis: "x",
                increase: "right",
              }),
            },
            ry: { frame: 0.12 },
            fill: { value: "#1f2937" },
          },
        }),
        ellipse({
          channels: {
            x: { frame: 0.4 },
            y: { frame: 0.16 },
            rx: {
              field: "openness",
              frame: [0.05, 0.19],
              edit: slide({
                axis: "x",
                increase: "right",
              }),
            },
            ry: { frame: 0.12 },
            fill: { value: "#1f2937" },
          },
        }),
        // Each brow is a `tickY` that spans a chord in
        // the box. `worry` sets both the height,
        // through a slide on y, and the tilt. The two
        // tilt ranges mirror each other, so a rising
        // `worry` turns the two brows in opposite
        // directions into one expression. Each part
        // takes a frame scale of its own, so one brow
        // holds [45, -45] while the other holds [-45,
        // 45].
        tickY({
          channels: {
            x1: { frame: -0.14 },
            x2: { frame: -0.5 },
            y: {
              field: "worry",
              frame: [0.57, 0.23],
              edit: slide({
                axis: "y",
                increase: "down",
              }),
            },
            angle: {
              field: "worry",
              frame: [45, -45],
            },
            stroke: { value: "#1f2937" },
            strokeWidth: { frame: 0.055 },
          },
        }),
        tickY({
          channels: {
            x1: { frame: 0.14 },
            x2: { frame: 0.5 },
            y: {
              field: "worry",
              frame: [0.57, 0.23],
              edit: slide({
                axis: "y",
                increase: "down",
              }),
            },
            angle: {
              field: "worry",
              frame: [-45, 45],
            },
            stroke: { value: "#1f2937" },
            strokeWidth: { frame: 0.055 },
          },
        }),
        // The mouth is a `curveY`, a chord in the box
        // bowed by `curvature`. Positive curvature bows
        // up, so the descending range turns a rising
        // `mood` into a deeper smile.
        curveY({
          channels: {
            x1: { frame: -0.36 },
            x2: { frame: 0.36 },
            y: { frame: -0.34 },
            curvature: {
              field: "mood",
              frame: [0.6, -0.6],
              edit: slide({
                axis: "y",
                increase: "up",
              }),
            },
            stroke: { value: "#1f2937" },
            strokeWidth: { frame: 0.055 },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```
