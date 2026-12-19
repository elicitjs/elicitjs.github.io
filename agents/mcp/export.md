# Render and export a chart

> Source: https://elicitjs.github.io/agents/mcp/export/ · Elicit.js 0.7.0-alpha.2

Save a preview with `check_spec` or write an interactive page with `export_html`. Both tools accept JSON or JavaScript.

## Rendering a picture

`render: "png"` returns a picture from headless Chromium, and `render: "svg"` returns the SVG markup that jsdom draws. With `file`, `check_spec` also saves the picture in the folder that `ELICITJS_MCP_OUT` sets. A chart drawn with the canvas renderer has no SVG, so use `png` for a canvas chart.

## Exporting a page

`export_html` writes an HTML page with the chart, a live view of the chart's rows, and **Undo**, **Redo** and **Copy JSON** buttons. The page follows the system's light or dark mode. With `library: "inline"`, the default, the page carries the library and opens from disk with no network. With `library: "file"`, `export_html` writes a small page and `elicitjs.js` beside the page. `elicitjs.js` sets `window.elicitjs`, so your own page loads the library with `<script src="elicitjs.js"></script>`.

## Writing the spec as JSON or as code

Every tool takes a JSON spec, the form that `compile()` reads, in `spec`. [JSON specs](https://elicitjs.github.io/json.md) describes the form: each factory call becomes an object with a `type`.

`check_spec` and `export_html` also take JavaScript in `code`, written the way the docs examples are, so any docs example runs as written:

```js
const chart = Elicit({
  /* the spec, with barY(), move() and maintainSum() */
});
mount(chart.dom());
```

In `code`, marks, elements, constraints and universal edits are bare names, such as `barY`, `axisX`, `clamp` and `move`. Scoped edits keep their namespace, such as `edit.line.draw()`. The docs' GeoJSON sample, `vancouver`, is also in scope.

`code` runs on your machine with your permissions, as a local script would. A 5-second timeout stops an accidental endless loop. The timeout doesn't sandbox the code.

## Looking up the docs

`elicitjs_docs` reads one query string, in one of these forms:

- `guide` returns the skill's `SKILL.md`, and a reference's name, such as `steps`, `expressions` or `asking`, returns that reference.
- A namespace, such as `widgets`, lists the namespace's keywords.
- A keyword or a type, such as `barY` or `FieldSchema`, returns the keyword's options and the examples that use the keyword.
- A docs id, such as `marks/line` or `example:start/with-a-constraint`, returns that page or example.
- Any other words search the docs.

The server also offers every docs page as a resource, `elicitjs://docs/<page>`, and the skill as `skill://elicitjs/elicit/SKILL.md` for hosts that load skills.
