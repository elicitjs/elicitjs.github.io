# A face, a plant and an hourglass

> Source: https://elicitjs.github.io/case-studies/glyphs/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

This page builds three elicitation glyphs from existing marks and edits: a face whose colour you slide, a plant that you grow, and an hourglass that you fill. Each glyph takes the same steps: declare the fields, draw the parts, then put an edit on each channel that a gesture writes.

## The steps

1. **Declare the answer.** Declare one field for each question you ask. The `schema` declares each field's data type and domain.
2. **Draw the glyph.** A [`composite` in box mode](https://elicitjs.github.io/marks/composite.md#box) places every part in the glyph's own units: `x` and `y` run from `-1` to `1`, with y up. The composite's `size` sets the box's half-size, so the whole glyph scales with `size`.
3. **Encode the fields.** A channel with a `field` and a `frame: [lo, hi]` range converts the field's domain to the slice of the box from `lo` to `hi`. Two parts that encode the same field over the same range always line up.
4. **Add the gestures.** An edit on a channel writes the channel's field. Use `move` for a position, and `slide` for a size, a colour or an angle. A part with no edit takes no pointer events, so a drag on that part reaches the part below.

## A face that changes colour

[`face()`](https://elicitjs.github.io/marks/face.md) draws a head, eyes, brows and a mouth. The face's `fill` channel colours the head, so encoding a field on `fill` adds a question without adding a part.

The schema declares `feeling` from `-1` (anger) to `1` (disgust). A `diverging` scale converts `feeling` to a colour from red through yellow to green. `slide({ axis: "x" })` on `fill` writes `feeling`, so you drag the head left for anger and right for disgust. `slide` can write a colour channel because `slide` converts the pointer's travel into a change along the field's domain, without the colour scale. The mouth keeps its own `slide` on `valence`, so each answer comes from its own part.

### Example: A face coloured from anger to disgust

The mouth bends with valence, as in the face's emotion preset. The head's fill encodes feeling: red for anger, green for disgust.

Try: **Drag the head** left or right to colour the head, or **drag the mouth** up or down to bend the mouth.

```javascript
const chart = Elicit({
  width: 320,
  height: 320,
  margins: {
    top: 12,
    right: 12,
    bottom: 28,
    left: 12,
  },
  data: [{ valence: -0.4, feeling: 0 }],
  schema: {
    valence: {
      type: "quantitative",
      domain: [-1, 1],
    },
    // `feeling` runs from -1 for anger to 1 for
    // disgust, with 0 for neither.
    feeling: {
      type: "quantitative",
      domain: [-1, 1],
    },
  },
  marks: [
    face({
      channels: {
        // The mouth bends with `valence`, as in the
        // emotion preset.
        mouthCurve: {
          field: "valence",
          edit: slide({
            axis: "y",
            increase: "up",
          }),
        },
        // `fill` encodes `feeling` on a diverging scale
        // from red through yellow to green. A sideways
        // slide on the head writes `feeling`.
        fill: {
          field: "feeling",
          scale: {
            type: "diverging",
            range: ["#d62728", "#ffd666", "#2ca02c"],
          },
          edit: slide({
            axis: "x",
            increase: "right",
          }),
        },
      },
    }),
    text({
      channels: {
        x: { value: 20 },
        y: { value: 304 },
        text: { value: "← anger" },
        textAnchor: { value: "start" },
        fill: { value: "light-dark(#B72728, #FF8989)" },
      },
    }),
    text({
      channels: {
        x: { value: 288 },
        y: { value: 304 },
        text: { value: "disgust →" },
        textAnchor: { value: "end" },
        fill: { value: "light-dark(#237323, #80D880)" },
      },
    }),
  ],
});
mount(chart.dom());
```

## A plant that grows

One plant holds three answers about your week. `energy` sets how tall the plant grows, `joy` sets how big the bloom opens, and `support` sets how full the leaves are.

The stem's top and the flower both encode `energy` over the same range, `frame: [-0.15, 0.65]`, so the flower always sits on the stem. `move({ channels: ["y"] })` on the flower writes `energy` when you drag the flower up or down. A `slide` on the flower's `size` writes `joy` when you drag the flower sideways. Each edit reads one direction of the drag, so one diagonal drag sets both fields.

Each leaf's centre and width both encode `support`. As a leaf widens, the leaf's centre moves outward by the same amount, so the leaf's inner edge stays on the stem. Drag either leaf outward to make both leaves fuller.

### Example: A plant that shows how your week is going

A ruleX draws the stem, two ellipses draw the leaves, a rect draws the pot and two points draw the flower. Each part is placed in the glyph's own units.

Try: **Drag the flower** up to grow the plant or sideways to open the bloom, and **drag a leaf** outward to fill out the leaves.

```javascript
const chart = Elicit({
  width: 320,
  height: 340,
  margins: {
    top: 10,
    right: 10,
    bottom: 10,
    left: 10,
  },
  // One plant holds three answers about your week.
  data: [{ energy: 0.5, joy: 0.4, support: 0.5 }],
  schema: {
    // `energy` sets the plant's height.
    energy: {
      type: "quantitative",
      domain: [0, 1],
    },
    // `joy` sets the size of the bloom.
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
    // Every part is placed in the glyph's own units.
    // `x` and `y` run from -1 to 1, with y up.
    composite({
      channels: { size: { value: 150 } },
      parts: [
        // The stem's top encodes `energy`. The flower
        // encodes the same field over the same range,
        // so the flower always sits on the stem.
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
        // A leaf's centre and width both encode
        // `support`, so the leaf's inner edge stays on
        // the stem as the leaf grows.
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

## An hourglass you fill

The hourglass asks how long a piece of work will take. The timer holds 12 weeks of sand. The top bulb holds your estimate, and the bottom bulb holds the rest of the 12 weeks.

A `rect` draws each pile of sand as a plain bar. The top pile's upper edge, `y2`, encodes `weeks` over `frame: [0, 0.8]`. The bottom pile encodes the same field over the mirrored range, `[0, -0.8]`, so the bottom pile grows as the top pile shrinks. Both piles carry `move({ mode: "relative" })`, so you can drag either pile and the pile's surface stays under the pointer. `snap({ step: 1 })` rounds the answer to whole weeks.

A [`shape`](https://elicitjs.github.io/marks/shape.md) draws the glass from an SVG path. A second `shape` draws a mask: a box with the glass cut out of the box, painted over the sand in the background colour. The mask trims each bar to the curve of its bulb. Neither shape carries an edit, so a drag on either shape reaches the sand below.

### Example: An hourglass filled with an estimate in weeks

Two bars encode weeks over mirrored ranges. A masking shape trims the bars to the glass, and snap rounds weeks to whole numbers.

Try: **Drag either pile of sand** up or down. The other pile moves the opposite way.

```javascript
// The SVG path draws two curved bulbs that meet at a
// narrow neck, in the path's own units with y down.
// `shape` scales the path to fit `size`, so the path's
// half-height of 0.8 matches `size: { frame: 0.8 }`.
const GLASS =
  "M-0.42,-0.8 L0.42,-0.8 C0.42,-0.3 0.05,-0.12 0.05,0 C0.05,0.12 0.42,0.3 0.42,0.8 " +
  "L-0.42,0.8 C-0.42,0.3 -0.05,0.12 -0.05,0 C-0.05,-0.12 -0.42,-0.3 -0.42,-0.8 Z";
// The mask path draws a box with the glass cut out. The
// mask is painted over the sand in the background
// colour, so the mask trims each bar to its bulb.
const MASK =
  "M-0.46,-0.82 L-0.46,0.82 L0.46,0.82 L0.46,-0.82 Z " +
  GLASS;

const chart = Elicit({
  width: 320,
  height: 340,
  margins: {
    top: 10,
    right: 10,
    bottom: 10,
    left: 10,
  },
  // The timer holds 12 weeks of sand. The top bulb
  // holds the estimate, and the bottom bulb holds the
  // rest.
  data: [{ weeks: 4 }],
  schema: {
    weeks: {
      type: "quantitative",
      domain: [0, 12],
    },
  },
  // `snap` rounds `weeks` to whole weeks.
  constraints: [snap({ step: 1 })],
  marks: [
    composite({
      channels: { size: { value: 140 } },
      parts: [
        // The top sand runs from the neck up to
        // `weeks`.
        rect({
          channels: {
            x1: { frame: -0.42 },
            x2: { frame: 0.42 },
            y1: { frame: 0 },
            y2: {
              field: "weeks",
              frame: [0, 0.8],
              edit: move({ mode: "relative" }),
            },
            fill: { value: "#eab308" },
          },
        }),
        // The bottom sand encodes `weeks` over the
        // mirrored range, so the bottom pile grows as
        // the top pile shrinks. A drag on the bottom
        // pile also writes `weeks`.
        rect({
          channels: {
            x1: { frame: -0.42 },
            x2: { frame: 0.42 },
            y1: { frame: -0.8 },
            y2: {
              field: "weeks",
              frame: [0, -0.8],
              edit: move({ mode: "relative" }),
            },
            fill: { value: "#eab308" },
          },
        }),
        // The mask draws first, and the glass outline
        // draws over the mask.
        shape({
          symbol: MASK,
          channels: {
            size: { frame: 0.82 },
            fill: { value: "#ffffff" },
            stroke: { value: "none" },
          },
        }),
        shape({
          symbol: GLASS,
          channels: {
            size: { frame: 0.8 },
            fill: { value: "none" },
            stroke: { value: "#64748b" },
            strokeWidth: { value: 2.5 },
          },
        }),
        // Two rects draw the wooden caps.
        rect({
          channels: {
            x1: { frame: -0.52 },
            x2: { frame: 0.52 },
            y1: { frame: 0.8 },
            y2: { frame: 0.88 },
            cornerRadius: { value: 4 },
            fill: { value: "#78350f" },
          },
        }),
        rect({
          channels: {
            x1: { frame: -0.52 },
            x2: { frame: 0.52 },
            y1: { frame: -0.88 },
            y2: { frame: -0.8 },
            cornerRadius: { value: 4 },
            fill: { value: "#78350f" },
          },
        }),
        // The label shows `weeks` as text.
        text({
          channels: {
            y: { frame: 1 },
            text: {
              fn: (d) =>
                `${d.weeks} week${d.weeks === 1 ? "" : "s"}`,
            },
            fontSize: { value: 18 },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Glyphs as points

A glyph's own `x` and `y` place the glyph on the chart's scales, as on a `point`. Encode a field on each, and the composite draws one glyph per row: a scatter plot when both fields are quantitative, or a grid when both fields are categorical. The positions come from data you already have, and the glyphs collect the answers. Every part keeps its edit, so you answer each glyph on its own.

With `x` and `y` on band scales, each glyph fills its cell by default. On a continuous scale, set `size` to fix the box's half-size in pixels.

A `move` on the composite's `x` moves the whole glyph and writes both position fields. A press would start both the move and the parts' edits, so `when` splits the gestures by modifier key:

- `move({ channels: ["x", "y"], pick: "nearest", when: when.shift })` takes a Shift-drag and moves the nearest glyph.
- Every part's own edit takes `when: when.noShift`, so a plain drag answers with the part you grab.

On a categorical axis, the move snaps to the nearest category, so a Shift-drag moves a plant into another cell.

### Example: A face for each person, placed by hours slept and worked

face() encodes slept on x and worked on y, so the chart draws one face per person. A Shift-drag moves a face.

Try: **Drag a head** sideways to colour that face, **drag a mouth** up or down, or **Shift-drag** a face to move the face.

```javascript
const chart = Elicit({
  width: 400,
  height: 340,
  axes: {
    x: { title: "Hours slept" },
    y: { title: "Hours worked" },
  },
  // Each face asks how a person feels. Hours slept and
  // hours worked place the face, and the face's
  // channels hold the answer.
  data: [
    {
      name: "Ana",
      slept: 8,
      worked: 4,
      valence: 0.6,
      feeling: 0,
    },
    {
      name: "Ben",
      slept: 5,
      worked: 10,
      valence: -0.5,
      feeling: -0.6,
    },
    {
      name: "Cai",
      slept: 6.5,
      worked: 7,
      valence: 0,
      feeling: 0.3,
    },
    {
      name: "Dee",
      slept: 9,
      worked: 9,
      valence: 0.2,
      feeling: 0,
    },
    {
      name: "Eli",
      slept: 4.5,
      worked: 3,
      valence: -0.2,
      feeling: 0.7,
    },
  ],
  schema: {
    name: { type: "categorical" },
    slept: {
      type: "quantitative",
      domain: [4, 10],
    },
    worked: {
      type: "quantitative",
      domain: [0, 12],
    },
    valence: {
      type: "quantitative",
      domain: [-1, 1],
    },
    feeling: {
      type: "quantitative",
      domain: [-1, 1],
    },
  },
  marks: [
    face({
      channels: {
        // `x` and `y` place the face on the chart's
        // scales, as on a point. A Shift-drag moves the
        // nearest face, and a plain drag answers with
        // the part you grab.
        x: {
          field: "slept",
          edit: move({
            channels: ["x", "y"],
            pick: "nearest",
            when: when.shift,
          }),
        },
        y: { field: "worked" },
        size: { value: 30 },
        mouthCurve: {
          field: "valence",
          edit: slide({
            axis: "y",
            increase: "up",
            when: when.noShift,
          }),
        },
        fill: {
          field: "feeling",
          scale: {
            type: "diverging",
            range: ["#d62728", "#ffd666", "#2ca02c"],
          },
          edit: slide({
            axis: "x",
            increase: "right",
            when: when.noShift,
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: A plant for each person in each week

A function builds the plant from its x and y channels. The chart places each plant on an ordinal x for the week and a categorical y for the person.

Try: **Drag any flower** up or down to grow that plant, or **Shift-drag** a plant to another cell.

```javascript
// The plant from the single-chart example. The function
// takes the channels that place the plant.
const plant = (channels) =>
  composite({
    channels,
    parts: [
      ruleX({
        channels: {
          x: { frame: 0 },
          y1: { frame: -0.55 },
          y2: {
            field: "energy",
            frame: [-0.15, 0.65],
          },
          stroke: { value: "#4d7c0f" },
          strokeWidth: { value: 3 },
        },
      }),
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
              when: when.noShift,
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
              when: when.noShift,
            }),
          },
          ry: { frame: 0.07 },
          angle: { value: 25 },
          fill: { value: "#65a30d" },
        },
      }),
      rect({
        channels: {
          x1: { frame: -0.3 },
          x2: { frame: 0.3 },
          y1: { frame: -0.95 },
          y2: { frame: -0.55 },
          fill: { value: "#b45309" },
        },
      }),
      point({
        channels: {
          y: {
            field: "energy",
            frame: [-0.15, 0.65],
            edit: move({
              channels: ["y"],
              when: when.noShift,
            }),
          },
          size: {
            field: "joy",
            frame: [0.08, 0.3],
            edit: slide({
              axis: "x",
              increase: "right",
              when: when.noShift,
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
  });

const people = ["Ana", "Ben", "Cai"];
const weeks = ["Week 1", "Week 2", "Week 3"];

const chart = Elicit({
  width: 400,
  height: 360,
  // The data holds a row for each person in each week.
  // Both positions are categorical, so each plant fills
  // its cell.
  data: people.flatMap((person, p) =>
    weeks.map((week, w) => ({
      person,
      week,
      energy: 0.3 + 0.2 * w,
      joy: 0.3 + 0.1 * p,
      support: 0.5,
    })),
  ),
  schema: {
    person: {
      type: "categorical",
      domain: people,
    },
    week: {
      type: "ordinal",
      domain: weeks,
    },
    energy: {
      type: "quantitative",
      domain: [0, 1],
    },
    joy: {
      type: "quantitative",
      domain: [0, 1],
    },
    support: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    plant({
      // A Shift-drag moves the nearest plant to another
      // cell. A plain drag answers with the part you
      // grab.
      x: {
        field: "week",
        edit: move({
          channels: ["x", "y"],
          pick: "nearest",
          when: when.shift,
        }),
      },
      y: { field: "person" },
    }),
  ],
});
mount(chart.dom());
```

### Example: An hourglass for each task's estimate

The chart draws one hourglass per task, on an ordinal x for the task and a quantitative y for the team size.

Try: **Drag the sand** in any hourglass to change that task's estimate, or **Shift-drag** an hourglass to move the hourglass.

```javascript
// The hourglass from the single-chart example. The
// function takes the channels that place the glass.
const GLASS =
  "M-0.42,-0.8 L0.42,-0.8 C0.42,-0.3 0.05,-0.12 0.05,0 C0.05,0.12 0.42,0.3 0.42,0.8 " +
  "L-0.42,0.8 C-0.42,0.3 -0.05,0.12 -0.05,0 C-0.05,-0.12 -0.42,-0.3 -0.42,-0.8 Z";
const MASK =
  "M-0.46,-0.82 L-0.46,0.82 L0.46,0.82 L0.46,-0.82 Z " +
  GLASS;

const hourglass = (channels) =>
  composite({
    channels,
    parts: [
      rect({
        channels: {
          x1: { frame: -0.42 },
          x2: { frame: 0.42 },
          y1: { frame: 0 },
          y2: {
            field: "weeks",
            frame: [0, 0.8],
            edit: move({
              mode: "relative",
              when: when.noShift,
            }),
          },
          fill: { value: "#eab308" },
        },
      }),
      rect({
        channels: {
          x1: { frame: -0.42 },
          x2: { frame: 0.42 },
          y1: { frame: -0.8 },
          y2: {
            field: "weeks",
            frame: [0, -0.8],
            edit: move({
              mode: "relative",
              when: when.noShift,
            }),
          },
          fill: { value: "#eab308" },
        },
      }),
      shape({
        symbol: MASK,
        channels: {
          size: { frame: 0.82 },
          fill: { value: "#ffffff" },
          stroke: { value: "none" },
        },
      }),
      shape({
        symbol: GLASS,
        channels: {
          size: { frame: 0.8 },
          fill: { value: "none" },
          stroke: { value: "#64748b" },
          strokeWidth: { value: 1.5 },
        },
      }),
      rect({
        channels: {
          x1: { frame: -0.52 },
          x2: { frame: 0.52 },
          y1: { frame: 0.8 },
          y2: { frame: 0.88 },
          fill: { value: "#78350f" },
        },
      }),
      rect({
        channels: {
          x1: { frame: -0.52 },
          x2: { frame: 0.52 },
          y1: { frame: -0.88 },
          y2: { frame: -0.8 },
          fill: { value: "#78350f" },
        },
      }),
      text({
        channels: {
          x: { frame: 0.62 },
          text: { fn: (d) => `${d.weeks} wk` },
          textAnchor: { value: "start" },
          fontSize: { value: 11 },
        },
      }),
    ],
  });

const chart = Elicit({
  width: 400,
  height: 340,
  axes: { y: { title: "Team size" } },
  // Each hourglass asks how long a task will take. `x`
  // places the task and `y` places the team size.
  data: [
    { task: "Design", team: 2, weeks: 3 },
    { task: "Build", team: 6, weeks: 8 },
    { task: "Test", team: 4, weeks: 4 },
    { task: "Launch", team: 3, weeks: 1 },
  ],
  schema: {
    task: {
      type: "ordinal",
      domain: ["Design", "Build", "Test", "Launch"],
    },
    team: {
      type: "quantitative",
      domain: [0, 8],
    },
    weeks: {
      type: "quantitative",
      domain: [0, 12],
    },
  },
  constraints: [
    snap({
      step: 1,
      field: "weeks",
    }),
  ],
  marks: [
    hourglass({
      // A Shift-drag moves the nearest hourglass. A
      // plain drag on the sand sets the estimate.
      x: {
        field: "task",
        edit: move({
          channels: ["x", "y"],
          pick: "nearest",
          when: when.shift,
        }),
      },
      y: { field: "team" },
      size: { value: 30 },
    }),
  ],
});
mount(chart.dom());
```
