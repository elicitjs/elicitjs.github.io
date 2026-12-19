# History & undo

> Source: https://elicitjs.github.io/editing/history/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`chart.undo()` and `chart.redo()` step back and forward one gesture at a time. Each step restores the data rows, the schema's domains and the chart size.

## API reference

### `chart.undo() · chart.redo()`

Every chart on a dataset shares the dataset’s history. An undo restores the snapshot from before the last gesture or group of writes.

No JSON form: this is called in JavaScript.

```ts
chart.transaction(run, { actor? }?) → void
chart.transaction({ actor? }?) → () => void
chart.undo() → boolean
chart.redo() → boolean
chart.canUndo() → boolean
chart.canRedo() → boolean
```

Options:

| Option | Type | Description |
| --- | --- | --- |
| `transaction(run, options?) / transaction(options?)` | `→ void / () => void` | Groups several writes into one undo step. Pass a synchronous callback, or call the returned function to close the group when your gesture ends. Pass `{ actor }` (`'person'` or `'agent'`) to attribute the transaction. |
| `gesture` |   | A drag commits on every pointer move, so a history of single commits would replay the drag backwards one pixel at a time. Elicit.js opens a transaction when a gesture starts and closes the transaction when the gesture ends. The first commit inside the transaction records the state from before the gesture, once. A click, a keyboard nudge and a typed commit each make their own step. |
| `undo() / redo()` | `→ boolean` | Returns `true` when the history moved, and `false` at the end of the stack. Both fire the ordinary `change` event, so a `change` listener receives an undo as new data. |
| `canUndo() / canRedo()` | `→ boolean` | Use `canUndo()` and `canRedo()` for a button’s disabled state. Check both again on `change`, which fires after an edit, an undo and a redo. Check both yourself after `setData()`. |
| `what a snapshot holds` | `data + schema + size + touched` | A snapshot holds the rows, the schema, the chart size and the dataset’s touched cells (`getTouched()`). `edit.axis.*` writes the schema’s **domain** and can grow the chart, so undoing a category addition restores the domain, the rows and the size together. |
| `a new edit drops the redo branch` |   | History keeps one line of steps. Undo twice and then edit, and the two undone steps are gone. |
| `setData() clears it` |   | A reseed sets a new starting point, so `setData()` clears the history. Undoing past a reseed would bring back rows that the caller replaced, under a [lock](https://elicitjs.github.io/editing/existence.md#seed) that no longer covers those rows. |
| `depth` | `100 gestures` | History keeps the last 100 steps and drops the oldest step first. |

Returns / emits: The **dataset** owns the history. Charts over one dataset share one history, so an undo steps back the last gesture in any of the charts. An undo restores a chart’s size on the chart whose size changed. Charts over separate datasets each keep their own history. See [Datasets & linked charts](https://elicitjs.github.io/dataset.md#history).

### `Keyboard editing`

Tab moves focus to each SVG mark that accepts a click or an arrow key. Enter and Space activate a click edit. An arrow key runs the same edit as a drag. A mark with a click edit exposes the button role. A mark that accepts only arrow keys exposes a labelled group.

No JSON form: this is called in JavaScript.

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `Arrow keys` |   |   | Move the focused mark along each axis that carries an edit. On a **continuous** scale, one press moves the mark 1% of the axis length. On a **band** or **point** scale, one press steps one category, so a ranking moves by rank. |
| `Shift + arrow` |   |   | Moves the mark 10% of the axis length. On a band or point scale, Shift+arrow steps one category, as an arrow does. |
| `focusOutline` | `boolean` | `true` | The SVG renderer traces the focused mark with the hover outline. In forced colours, the browser draws the focus ring. Set `focusOutline` to `false` if you supply a focus indicator. Tab and the arrow keys still work. |
| `Constraints & locks apply` |   |   | A nudge runs the same edit and the same dataset invariants as a drag, so Elicit.js clamps, snaps and repairs a nudge as it does a drag. A [locked](https://elicitjs.github.io/editing/existence.md#seed) row takes no keyboard focus. |
| `Each key press is one undo step` |   |   | A key press has no drag start or drag end to group its commits, so each press commits as its own transaction. Three arrow presses take three undos. |

Returns / emits: A nudge moves the value one step, as a short drag would. A nudge reaches `move()`, `slide()`, `resize()` and `rotate()` with a `direct`, `nearest` or `sweep` pick, and `edit.stack.edge()`. An edit with a `plane` or `probe` pick and the brush edits take no nudge.

## Gesture-level undo & redo

Elicit.js opens a history transaction when a gesture starts and closes the transaction when the gesture ends, so a whole drag makes one undo step.

`undo()` and `redo()` return `true` when the history moved, and `false` at the end of the history. Each step that moves fires `change` once.

### Example: A bar chart with Undo and Redo buttons

chart.undo() and chart.redo() step the answer back and forward. canUndo() and canRedo() set whether each button is enabled.

Try: **Drag** a bar, then press **Undo**. Press **Set all to 50**, then press **Undo** once to restore all four bars.

```javascript
const chart = Elicit({
  width: 420,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 30,
    left: 40,
  },
  schema: {
    q: ["Q1", "Q2", "Q3", "Q4"],
    n: [0, 100],
  },
  data: [
    { q: "Q1", n: 40 },
    { q: "Q2", n: 55 },
    { q: "Q3", n: 35 },
    { q: "Q4", n: 60 },
  ],
  marks: [
    barY({
      channels: {
        x: "q",
        y: {
          field: "n",
          edit: move(),
        },
      },
    }),
  ],
});
mount(chart.dom());

// `transaction` groups the four writes, so one Undo
// restores all four quarters.
const level = document.createElement("button");
level.textContent = "Set all to 50";
level.onclick = () =>
  chart.transaction(() => {
    chart
      .getData()
      .forEach((row, index) =>
        chart.set("n", 50, { index }),
      );
  });

const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;gap:8px;margin-top:10px;font:12px system-ui";
const undo = document.createElement("button");
const redo = document.createElement("button");
undo.textContent = "↶ Undo";
redo.textContent = "↷ Redo";
undo.onclick = () => chart.undo();
redo.onclick = () => chart.redo();

// `canUndo()` and `canRedo()` set whether each button
// is enabled. `change` fires after an edit, an undo and
// a redo, so `sync` runs after each one.
const sync = () => {
  undo.disabled = !chart.canUndo();
  redo.disabled = !chart.canRedo();
};
chart.on("change", sync);
sync();

controls.append(level, undo, redo);
mount(controls);
```

## Transaction boundaries & snapshots

Use [`chart.transaction(run, { actor })`](https://elicitjs.github.io/editing/external-controls.md#transaction) to group the writes from your own controls into one undo step and optionally attribute the step to `"person"` or `"agent"`. `transaction` requires a synchronous callback, and throws a `TypeError` for an async one. Each write inside the callback still fires `change`. If the callback throws, Elicit.js closes the group, and one undo reverts the writes that completed.

A snapshot holds the data rows, the schema’s domains (added categories, rescaled axes), the chart size and the touched cells reported by [`getTouched()`](https://elicitjs.github.io/dataset.md#shared).

- **Gesture unit**: a drag, a sweep, a category addition and a keyboard nudge each make one transaction.
- **Redo branch**: a new edit after an undo drops the redo branch.
- **Reseed**: `chart.setData()` sets a new baseline and clears both stacks. `setData()` fires no `change`, so refresh your buttons after calling `setData()`.
