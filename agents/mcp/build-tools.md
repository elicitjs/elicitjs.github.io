# Build tools

> Source: https://elicitjs.github.io/agents/mcp/build-tools/ · Elicit.js 0.7.0-alpha.2

Look up examples, check a chart and export a standalone page. See [chat tools](https://elicitjs.github.io/agents/mcp/tools.md) for cards and answers.

## elicitjs_docs

`elicitjs_docs` looks up the skill, a keyword, a docs page or an example. [Looking up the docs](https://elicitjs.github.io/agents/mcp/export.md#docs) lists the queries.

Modes: `chat`, `build`, `all`.

Description the agent reads:

> How to build an ElicitJS card, by name: "guide" (how to write a spec), a guide reference ("spec", "asking", "design", "steps"), a namespace ("widgets", "edit"), a keyword or type ("barY", "maintainSum", "FieldSchema"), a docs id ("index", "marks/line", "example:…"), or words to search ("allocate a budget"). Or a list of up to 6.

| Input | Type | Description |
| --- | --- | --- |
| `q` (required) | `string | string[]` | `guide`, a reference's name, a namespace, a keyword or type, a docs id, or words to search. |

## check_spec

`check_spec` builds a spec headlessly, answers the spec with steps and renders the chart. [Building with an agent](https://elicitjs.github.io/agents/mcp/build.md) steps through a check.

Modes: `build`, `all`.

Description the agent reads:

> Build a spec headlessly: what to fix (errors and [elicit] warnings) and the edit names. With steps, answers it: what each step changed, and the final rows. With render, also a picture.

| Input | Type | Description |
| --- | --- | --- |
| `spec` | `object` | A JSON spec: { "widget": { "type", … } }, or { "width", "height", "data", "schema", "marks": [{ "type": "barY", "channels": { … } }], … }. |
| `specId` | `string` | Instead of spec: an earlier result's specId. |
| `patch` | `any[]` | With specId: JSON Patch ops to apply, e.g. [{ "op": "replace", "path": "/width", "value": 500 }]. |
| `code` | `string` | Instead of spec: JavaScript in the docs-example dialect (elicitjs_docs "code"). |
| `steps` | `object[]` | Answer it as a person would: { "control": "m0.y.move", "index": 1, "set": 30 } drives an edit by value; { "stroke": [[x0, y0], [x1, y1]] } or { "click": [x, y] } in data units; { "undo": true }. elicitjs_docs "steps" lists every step. |
| `render` | `"png" | "svg"` | Also draw it: png from headless Chromium, svg markup from jsdom. |
| `data` | `boolean` | Include the starting rows and the schema. |
| `file` | `string` | With render: also save the picture here. A relative path goes under /private/var/folders/w3/63wl6cvn3d3d4jml_70b7v9h0000gn/T/elicitjs-demos-FvLKff/elicitjs-out. |

## export_html

`export_html` writes an HTML page that runs the chart. [Exporting a page](https://elicitjs.github.io/agents/mcp/export.md#export) describes the page.

Modes: `build`, `all`.

Description the agent reads:

> Write a page with the chart, its live rows and Undo/Redo, carrying the library these tools run, so it opens from disk and offline. Reports what to fix first.

| Input | Type | Description |
| --- | --- | --- |
| `spec` | `object` | A JSON spec: { "widget": { "type", … } }, or { "width", "height", "data", "schema", "marks": [{ "type": "barY", "channels": { … } }], … }. |
| `specId` | `string` | Instead of spec: an earlier result's specId. |
| `patch` | `any[]` | With specId: JSON Patch ops to apply, e.g. [{ "op": "replace", "path": "/width", "value": 500 }]. |
| `code` | `string` | Instead of spec: JavaScript in the docs-example dialect (elicitjs_docs "code"). |
| `file` | `string` | Output path. A relative path goes under /private/var/folders/w3/63wl6cvn3d3d4jml_70b7v9h0000gn/T/elicitjs-demos-FvLKff/elicitjs-out. |
| `title` | `string`, defaults to `"ElicitJS chart"` | The page's title. Without a `file`, `export_html` also names the file after the title. |
| `open` | `boolean`, defaults to `false` | Open it in the default browser. |
| `library` | `"inline" | "file"`, defaults to `"inline"` | inline: one file (~650 KB). file: elicitjs.js and a short page that mounts the spec, to edit; needs no chart. |
