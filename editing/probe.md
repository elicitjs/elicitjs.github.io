# Probe & stages

> Source: https://elicitjs.github.io/editing/probe/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`pick: "probe"` previews an edit before the edit commits. As the pointer moves, the chart draws an uncommitted ghost, and `getData()` keeps the last committed answer. **Stages** split a question into steps. An edit with a numeric `stage` runs only in that stage, and an edit with no `stage` runs in every stage. `nextStage()`, `setStage(n)` and `getStage()` move and read the stage, `on("stage", cb)` reports each change, and a staged probe edit moves the chart to the next stage when the edit commits.

## API reference

### `anyEdit({ pick: "probe", stage, advance })`

A **pick** that you give an existing edit. The probe runs the edit twice. On `hover` or `drag`, Elicit.js keeps the proposal as a preview and draws the preview as an inert **ghost**. On `click` or `dragend`, Elicit.js commits the same proposal, so the ghost shows exactly what a commit writes. Both gestures commit, so you can drag a knob as well as click to place the knob.

JSON keyword: `edit`

```ts
rotate({ pick: "probe", stage: 0 })          // line follows the pointer; click sets it
move({ pick: "probe", advance: false })      // a knob that tracks then settles
create({ pick: "probe", advance: false })    // a tentative dot, made real on click
toggle({ pick: "probe", channels: ["x","y"] })  // preview a cell being (un)picked
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `stage` | `number` | `null` | The stage in which the edit runs. Unless advance is false, a commit moves the chart to the next stage, which turns the edit off and keeps the committed value. |
| `advance` | `boolean` | `true` | Set `false` so that a commit leaves the stage unchanged. The edit then stays active for repeated answers. |

Returns / emits: A preview never reaches `onChange`, `getData()` or the dataset’s committed rows. Moving the pointer off the plot discards the proposal. Constraints run on the preview too. The ghost draws a repaired proposal as the constraint repaired it, and a proposal that a constraint rejects clears the ghost.

### `edit({ stage }) · container.setStage / nextStage / getStage`

Add `stage` to any edit factory. One check of the current stage decides which edits respond to gestures, set the cursor, take the plot’s pick order and draw guides.

No JSON form: this is called in JavaScript.

```ts
move({ stage: 1 })            // active only in stage 1
const chart = Elicit({ stage: 0, ... });
chart.getStage() → number
chart.setStage(n)            // set, emit "stage", re-render
chart.nextStage()            // setStage(current + 1), stopping at done: one past the last stage an edit declares
chart.on("stage", (n) => …)  // subscribe; returns an unsubscribe fn
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `edit.stage` | `number` | `null` | The stage in which the edit runs. When stage is unset, the edit runs in every stage. |
| `spec.stage` | `number` | `0` | The stage that the chart starts in. |
| `spec.stageLabels` | `string[]` | `[]` | A caption for each stage. getStageLabel() returns the caption of the current stage. |
| `edit.advance` | `boolean` | `true` | Whether a committed [probe](#preview) edit moves the chart to the next stage. Set `false` to answer repeatedly within one stage. |

Returns / emits: `setStage` and `nextStage` fire the `stage` event and redraw the chart. A stage change also clears the selection and any gesture in progress. An edit outside the current stage takes no gesture, sets no cursor and draws no guide.

## Ghost proposals

`pick: "probe"` splits an edit into a preview and a commit. As the pointer moves, the marks draw an inert **ghost** of the rows that a commit would write.

Elicit.js draws the proposal for the whole table, so every mark that draws those rows shows the ghost. `getData()` and `onChange` stay unchanged until you commit.

### Example: A single value set with a probe

move({ pick: 'probe' }) draws a ghost knob that follows the pointer. A click, or the end of a drag, commits the knob's value.

Try: **Move** the pointer along the track and **click** to set the value, or **drag** the knob. The committed value below the chart changes on each commit.

```javascript
const chart = Elicit({
  width: 380,
  height: 130,
  margins: {
    top: 20,
    right: 24,
    bottom: 34,
    left: 24,
  },
  axes: {
    x: {},
    y: false,
  },
  data: [{ v: 20 }],
  schema: {
    v: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  constraints: [
    clamp({
      min: 0,
      max: 100,
      field: "v",
    }),
  ],
  marks: [
    point({
      id: "belief",
      size: 9,
      fill: "#50AEB7",
      channels: {
        x: {
          field: "v",
          edit: move({
            pick: "probe",
            advance: false,
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
const out = document.createElement("div");
out.style.cssText = "font:12px ui-monospace,monospace";
const show = () => {
  out.textContent =
    "committed: " + chart.getData()[0].v.toFixed(0);
};
chart.on("change", show);
show();
mount(out);
```

## Two ways to commit

A probe edit commits on either of two gestures:

1. **Move, then click**: move the pointer without pressing to place the ghost, then click to commit the ghost.
2. **Grab and drag**: press on the mark, drag to the value and release.

## Placing and then sizing a point in two stages

In stage 0, a drag moves the point along `x`, to say where. In stage 1, a drag resizes the point, to say how confident you are. Only the edit for the current stage responds.

A staged probe edit moves the chart to the next stage when the edit commits. Set `advance: false` on the edit to change the stage from your own code instead.

### Example: A point moved in stage 0 and resized in stage 1

move({ stage: 0 }) on x and resize({ stage: 1 }) on size edit the same point mark. The Next button calls chart.nextStage().

Try: **Drag** the point sideways. Press **Next**, then **drag** outward from the point to make the point larger.

```javascript
const chart = Elicit({
  width: 380,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 16,
  },
  axes: {
    x: {},
    y: false,
  },
  stage: 0,
  data: [{ x: 5, mag: 12 }],
  onChange: (d) => console.log(d[0]),
  schema: {
    x: {
      type: "quantitative",
      domain: [0, 10],
    },
    mag: {
      type: "quantitative",
      domain: [0, 14],
    },
  },
  marks: [
    point({
      channels: {
        x: {
          field: "x",
          edit: move({ stage: 0 }),
        },
        size: {
          field: "mag",
          edit: resize({ stage: 1 }),
        },
      },
    }),
  ],
});
mount(chart.dom());
const label = document.createElement("div");
const render = () => {
  label.textContent = "stage: " + chart.getStage();
};
chart.on("stage", render);
render();
const btn = document.createElement("button");
btn.textContent = "Next";
btn.onclick = () => chart.nextStage();
const controls = document.createElement("div");
controls.style.cssText =
  "margin-top:8px;display:flex;gap:10px;align-items:center";
controls.append(btn, label);
mount(controls);
```

## Probe across stages

A probe edit with a `stage` moves the chart to the next stage when the edit commits, unless the edit sets `advance: false`. In this example, `edit.trend.slope()` sets the slope in stage 0, and `edit.trend.slopeSpread()` sets the spread in stage 1. Both edits use `pick: "probe"`, so each click commits a value and moves the chart to the next stage.

### Example: A trend line aimed in stage 0 and widened into a cone in stage 1

In stage 0, edit.trend.slope() sets the slope of the trend line. In stage 1, edit.trend.slopeSpread() opens the confidence cone around the line.

Try: **Move** the pointer to aim the line, and **click** to set the slope. Then **move** the pointer to open the confidence cone, and **click** to set the spread.

```javascript
const chart = Elicit({
  width: 320,
  height: 320,
  margins: {
    top: 20,
    right: 20,
    bottom: 20,
    left: 20,
  },
  axes: false,
  data: [{ r: 0, spread: 0 }],
  schema: {
    x: {
      type: "quantitative",
      domain: [-1, 1],
    },
    y: {
      type: "quantitative",
      domain: [-1, 1],
    },
    r: {
      type: "quantitative",
      domain: [-1, 1],
    },
    spread: {
      type: "quantitative",
      domain: [0, 1],
    },
  },
  marks: [
    trendBand({
      render: "samples",
      samples: 60,
      channels: {
        intercept: { datum: 0 },
        slope: { field: "r" },
        slopeSpread: { field: "spread" },
      },
    }),
    trend({
      id: "belief",
      handles: false,
      stroke: "#EE7B5E",
      strokeWidth: 3,
      channels: {
        intercept: { datum: 0 },
        // In stage 0, `handles: false` leaves no handle
        // to grab, so the line follows the pointer. A
        // click sets the slope and moves the chart to
        // stage 1.
        slope: {
          field: "r",
          edit: edit.trend.slope({
            pick: "probe",
            stage: 0,
          }),
        },
        // In stage 1, `slopeSpread` sets the cone's
        // half-width in slope units, so the cone's edge
        // passes under the pointer.
        slopeSpread: {
          field: "spread",
          edit: edit.trend.slopeSpread({
            pick: "probe",
            stage: 1,
          }),
        },
      },
    }),
  ],
});
mount(chart.dom());
const out = document.createElement("div");
out.style.cssText =
  "font:12px ui-monospace,monospace;margin-top:6px";
const show = () => {
  const d = chart.getData()[0] || {};
  out.textContent =
    "stage " +
    chart.getStage() +
    "  ·  committed r=" +
    (d.r ?? 0).toFixed(2) +
    " spread=" +
    (d.spread ?? 0).toFixed(2);
};
chart.on("change", show);
chart.on("stage", show);
show();
mount(out);
```
