# Chat tools and prompts

> Source: https://elicitjs.github.io/agents/mcp/tools/ · Elicit.js 0.7.0-alpha.2

Ask a question, read the answer and update the card. The server supplies the input tables for the chat tools and the [build tools](https://elicitjs.github.io/agents/mcp/build-tools.md).

## ask_with_visual

`ask_with_visual` shows a chart as a card in the chat and returns the chart's `chartId`. [Asking in a chat](https://elicitjs.github.io/agents/mcp/chat.md) describes the card.

Modes: `chat`, `all`.

Description the agent reads:

> Ask the person with an interactive card in the chat, or build or edit a visual with them: rate, choose, rank, split a budget, estimate with a range, draw a trend, drop pins on a map, add to or prune a diagram, plan or mind map. Prefer it to an HTML widget, artifact or image you draw yourself: only this sends their changes back to you. The spec is checked first: if something needs fixing, nothing is drawn and the result says what. The result names the chart's chartId: read what they did with read_chart, change its data with update_chart. With chartId, draws that chart again with its current rows (and a new spec, if you send one).

| Input | Type | Description |
| --- | --- | --- |
| `spec` | `object` | A JSON spec: { "widget": { "type", … } }, or { "width", "height", "data", "schema", "marks": [{ "type": "barY", "channels": { … } }], … }. |
| `specId` | `string` | Instead of spec: an earlier result's specId. |
| `patch` | `any[]` | With specId: JSON Patch ops to apply, e.g. [{ "op": "replace", "path": "/width", "value": 500 }]. |
| `chartId` | `string` | Draw this chart again with its current rows; add spec or specId to change its look. |
| `display` | `"inline" | "fullscreen" | "pip"` | Ask the host for inline, fullscreen or pip (floating). |

## read_chart

`read_chart` returns a chart's rows as the server holds them now. [Reading your answer](https://elicitjs.github.io/agents/mcp/chat.md#reading) describes the result.

Modes: `chat`, `all`.

Description the agent reads:

> The chart as it is now: what the person changed from the seed, and all its rows. Call it before you answer anything about a chart: the person may change it at any time, with or without Submit. Without chartId, lists the latest charts.

| Input | Type | Description |
| --- | --- | --- |
| `chartId` | `string` | The chart to read. Without a `chartId`, `read_chart` lists the 10 newest charts. |

## update_chart

`update_chart` writes a chart's rows, or asks the card for a display mode. [Changing the chart from the agent](https://elicitjs.github.io/agents/mcp/updates.md#update) steps through a write.

Modes: `chat`, `all`.

Description the agent reads:

> Write rows (data) or delta ops ([{ op: "add"|"set"|"remove", ... } | { control, index, set }]) with the rev read_chart gave; the card picks them up within seconds. Stale rev is refused with the person's rows. Or set display (inline, fullscreen, pip).

| Input | Type | Description |
| --- | --- | --- |
| `chartId` (required) | `string` | The chart to change. |
| `data` | `any` | All of the chart's rows, in the shape that `read_chart` returns them. Send `data` or `ops`, not both; both require `rev`. |
| `ops` | `object[]` | Delta operations to apply through `exchange(chart)`: `{ op: "add" \| "set" \| "remove", … }` or `{ control, index, set \| fire }`. Requires `rev`. |
| `rev` | `number` | The `rev` that `read_chart` returned. The server refuses a write made on an older `rev`. |
| `display` | `"inline" | "fullscreen" | "pip"` | Asks the host to show the card `inline`, `fullscreen` or as `pip`, a floating window. |

- [elicitjs_docs](https://elicitjs.github.io/agents/mcp/build-tools.md#elicitjs_docs)
- [check_spec](https://elicitjs.github.io/agents/mcp/build-tools.md#check_spec)
- [export_html](https://elicitjs.github.io/agents/mcp/build-tools.md#export_html)

## Prompts

Hosts that list prompts show the server's two prompts as slash commands. Each prompt takes a `goal` and gives the agent the skill's `SKILL.md`.

- `author_elicit_chart` asks the agent to put the goal to you with `ask_with_visual` in `chat` mode. In the other modes, the prompt asks the agent to write a spec for the goal, run `check_spec` until nothing needs fixing, and answer the spec with steps.
- `design_elicitation` also gives the agent the skill's `principles`, `design` and `glyphs` references, and asks the agent to build a new technique or glyph for the goal from existing marks and gestures.

The table shows the descriptions in `all` mode.

- `author_elicit_chart` (Ask with ElicitJS): Design, test and answer an ElicitJS chart for a question. Argument: `goal`, What to ask, and how. For example: "a diagram of why Vancouver is a great city that I can add reasons to and remove reasons from".
- `design_elicitation` (Design a new way to ask): Invent an ElicitJS technique or glyph for a question, composed from existing marks and gestures. Argument: `goal`, What to ask. For example: "how my week went, as a glyph I can shape".

## Resources

The server offers the skill, the docs and the card as resources:

- `skill://elicitjs/elicit/SKILL.md` and the skill's references, through the MCP Skills extension. A host that loads skills through the extension shows the agent the skill's name and description, and loads the files when the agent needs them.
- `elicitjs://docs/<page>` for each docs page, as Markdown with the examples inline.
- `ui://elicitjs/view.html`, the card that `ask_with_visual` draws in.

The card also calls `card_sync`, a tool that the host hides from the agent. The card sends your rows to the server with `card_sync`, and polls with `card_sync` for the agent's rows.
