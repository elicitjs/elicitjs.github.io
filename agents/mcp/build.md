# Building with an agent

> Source: https://elicitjs.github.io/agents/mcp/build/ · Elicit.js 0.9.0-alpha.0

In `build` mode, an agent writes Elicit.js into your app. `check_spec` builds the agent's spec headlessly, lists what to fix, answers the chart with simulated gestures and renders the chart. `export_html` writes a page that runs the chart offline, and `elicitjs_docs` looks up any keyword, docs page or example.

## Checking a spec until nothing needs fixing

An agent writes a spec, checks the spec with `check_spec`, fixes what the report lists and checks again. When a JSON spec has compile errors, `check_spec` batches every static error with fuzzy keyword suggestions and deterministic repair hints in one report, rather than stopping on the first error. The report lists nothing to fix only when Elicit.js raised no error and no `[elicit]` warning. Elicit.js warns when a spec draws but is wrong: an option that the mark ignores, a column that the schema doesn't declare, or an edit that can never fire. `check_spec` also runs the card checks from [Fixing a spec before the card draws](https://elicitjs.github.io/agents/mcp/updates.md#checks), except the 600 px width limit, which applies to chat cards only.

The headless check has no WebGL and no filters, so a renderer warning goes under "Noted" in place of "Fix". `check_spec` with `render: "png"` draws those charts in Chromium.

The report names each edit. An edit without a `name` is named by its position: `m0.y.move` is the `move` edit on mark 0's `y` channel. A `name` you set on an edit replaces the position name.

**Demo: Checking a spec and patching the problem.** Recorded from the server.

1. Person: Build a chart where people split 100 points across four city priorities.

2. Agent calls `elicitjs_docs`. The agent looks up `maintainSum` before it writes the spec. `elicitjs_docs` returns the keyword's options and the docs examples that use it.

   ```json
   { "q": "maintainSum" }
   ```

   Result:

   ````text
   # constraints.maintainSum  (constraint)

   `constraints.maintainSum(options?: MaintainSumOptions): Constraint`

   JSON: { "type": "maintainSum", … } under "constraints", "constrain"

   Options: { total?: number; field?: string; strategy?: 'cap' | 'normalize' | 'redistribute' }
   - total: The total the rows must sum to.
   - field: The column the rule is about.
   Docs: https://elicitjs.github.io/constraints (elicitjs_docs id: constraints)

   Example example:start/with-a-constraint — Four bars that sum to 100:
   ```json
   {"width":380,"height":240,"margins":{"top":16,"right":16,"bottom":28,"left":40},"data":[{"cat":"A","n":25},{"cat":"B","n":25},{"cat":"C","n":25},{"cat":"D","n":25}],"schema":{"cat":["A","B","C","D"],"n":[0,100]},"constraints":[{"type":"clamp","min":0},{"type":"maintainSum","total":100,"strategy":"redistribute"}],"marks":[{"type":"barY","fill":"#50AEB7","channels":{"x":"cat","y":{"field":"n","edit":{"type":"move"}}}}]}
   ```
   Options of what it uses:
   - constraints.clamp: { min?; max?: number | Date; field?: string | string[] }
   - edit.move: { mode? }
   ````

3. Agent calls `check_spec`. `check_spec` builds the chart headlessly. The seed values add up to 120 while `maintainSum` keeps 100, so the report lists one fix.

   ```json
   {
     "spec": {
       "title": "Split 100 points across four priorities",
       "caption": "Drag a bar. The other bars change to keep the total at 100.",
       "width": 420,
       "height": 260,
       "data": [
         { "priority": "Housing", "points": 40 },
         { "priority": "Transit", "points": 30 },
         { "priority": "Parks", "points": 30 },
         { "priority": "Schools", "points": 20 }
       ],
       "schema": {
         "priority": { "type": "categorical" },
         "points": {
           "type": "quantitative",
           "domain": [
             0,
             100
           ]
         }
       },
       "constraints": [
         { "type": "clamp", "min": 0 },
         { "type": "maintainSum", "total": 100, "strategy": "redistribute" }
       ],
       "marks": [
         {
           "type": "barY",
           "fill": "#50AEB7",
           "channels": {
             "x": { "field": "priority" },
             "y": {
               "field": "points",
               "edit": { "type": "move" }
             }
           }
         }
       ]
     }
   }
   ```

   Result:

   ```text
   Fix these, then call check_spec again.

   Fix:
   ✗ The starting "points" values add up to 120, but maintainSum keeps 100: the first drag will jump the other values. Seed values that add up to 100.
   specId: s1 (to change it, send specId and a JSON patch, not the whole spec)

   Edits: m0.y.move (writes points), a drag, { "stroke": [[x0, y0], [x1, y1]] }.
   ```

4. Agent calls `check_spec`. The agent patches two seed values. The report has nothing to fix and names the chart's one edit, `m0.y.move`.

   ```json
   {
     "specId": "s1",
     "patch": [
       { "op": "replace", "path": "/data/1/points", "value": 20 },
       { "op": "replace", "path": "/data/2/points", "value": 20 }
     ]
   }
   ```

   Result:

   ```text
   Nothing to fix: ask the person with ask_with_visual, or answer it yourself with steps.
   specId: s2 (to change it, send specId and a JSON patch, not the whole spec)

   Edits: m0.y.move (writes points), a drag, { "stroke": [[x0, y0], [x1, y1]] }.
   ```

Each spec gets a `specId`, and the agent sends a JSON Patch on that `specId` in place of the whole spec. [Fixing a spec before the card draws](https://elicitjs.github.io/agents/mcp/updates.md#checks) describes the paths that a patch takes.

## Answering a spec with steps

`check_spec` with `steps` answers the chart as a person would, then reports what each step changed and the final rows. Each step goes through the same gesture handling as a pointer, so constraints, stages, locks and undo behave as they do for a person.

| Step | Effect | | --- | --- | | `{ "control": "m0.y.move", "index": 1, "set": 30 }` | Drives the named edit on row `index` with a data value. | | `{ "control": …, "index": 0, "fire": true }` | Fires a trigger edit, such as `cycle`, `remove` or `toggle`, on row `index`. | | `{ "control": "link", "index": 0, "to": 2 }` | Drags row `index` onto row `to`, such as a link from one box to another box or a card into a column. A step names a row by its index or by its key. | | `{ "stroke": [[2024, 5], [2030, 9]] }` | Drags the pointer through points in data units, for `line.draw`, brushes and other gestures that follow a path. | | `{ "click": [x, y] }` | Presses at a point in data units. `"shift": true` or `"alt": true` holds a key. | | `{ "undo": true }` | Steps back through the history. |

A step that changes nothing says why: a constraint rejected the value, the edit isn't live at the current stage, the row is locked, or the edit finds its row from the pointer and needs a `stroke` or a `click`. `elicitjs_docs("steps")` returns the full list of steps, including stages, selection and raw events.

In this demo, the agent drags one bar, renders the chart as SVG and exports the chart as a page.

**Demo: Answering a spec with steps, rendering it and exporting it.** Recorded from the server.

1. Person: Check the total holds when someone drags housing up to 60.

2. Agent calls `check_spec`. A step drives the edit `m0.y.move` on row 0 the way a drag would, so the constraints run. The report lists what the step changed and the final rows.

   ```json
   {
     "specId": "s2",
     "steps": [
       { "control": "m0.y.move", "index": 0, "set": 60 }
     ]
   }
   ```

   Result:

   ```text
   Nothing to fix: the final rows below are what this answer produces.
   specId: s2 (to change it, send specId and a JSON patch, not the whole spec)

   Edits: m0.y.move (writes points), a drag, { "stroke": [[x0, y0], [x1, y1]] }.

   Steps:
   0. {"control":"m0.y.move","index":0,"set":60}:
      row 0: points 40 → 60
      row 1: points 20 → 13.333
      row 2: points 20 → 13.333
      row 3: points 20 → 13.333
   Only a control step answered m0.y.move; a control skips the pointer, so a stroke or click tests the gesture a person makes.

   Final rows: [{"priority":"Housing","points":60},{"priority":"Transit","points":13.333333},{"priority":"Parks","points":13.333333},{"priority":"Schools","points":13.333333}]
   ```

3. Agent calls `check_spec`. `render: "svg"` also returns the chart as SVG markup, drawn in jsdom. `render: "png"` returns a picture from headless Chromium.

   ```json
   { "specId": "s2", "render": "svg" }
   ```

   Result:

   ```text
   Nothing to fix: ask the person with ask_with_visual, or answer it yourself with steps.
   specId: s2 (to change it, send specId and a JSON patch, not the whole spec)

   Edits: m0.y.move (writes points), a drag, { "stroke": [[x0, y0], [x1, y1]] }.
   ```

4. Agent calls `export_html`. `export_html` writes a page that carries the library, so the page opens from disk with no network.

   ```json
   { "specId": "s2", "file": "priorities" }
   ```

   Result:

   ```text
   Nothing to fix: the page is at /path/to/project/elicitjs-out/priorities.html.

   {
     "saved": "/path/to/project/elicitjs-out/priorities.html",
     "url": "file:///path/to/project/elicitjs-out/priorities.html",
     "bytes": 1392401,
     "library": "elicitjs 0.9.0-alpha.0, embedded in the page"
   }
   ```

5. Agent: Dragging housing from 40 to 60 takes the extra 20 from the other three bars, about 6.67 from each, and the total stays 100. The page is in elicitjs-out.

## Use the checked spec

- [Rendering a picture](https://elicitjs.github.io/agents/mcp/export.md#render)
- [Exporting a page](https://elicitjs.github.io/agents/mcp/export.md#export)
- [Writing the spec as JSON or as code](https://elicitjs.github.io/agents/mcp/export.md#specs)
- [Looking up the docs](https://elicitjs.github.io/agents/mcp/export.md#docs)
