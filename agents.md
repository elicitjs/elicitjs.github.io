# Agents & LLMs

> Source: https://elicitjs.github.io/agents/ · Elicit.js 0.7.0-alpha.2

Elicit.js turns an agent's question into an interactive visual input whose gestures write back to structured rows. Use the `elicitjs-mcp` server to put live cards inside MCP hosts such as Claude Desktop and Claude Code, or import the `elicitjs/agent` SDK to embed scoped spec generation, repair and co-authoring inside your own agent app.

## Choosing how to connect an agent

Each integration builds on the same declarative [JSON spec](https://elicitjs.github.io/json.md) format and core dataset engine. Pick the entry point that matches your host:

| Need | Entry point | Where to read | | --- | --- | --- | | Ask questions in Claude Desktop or another MCP chat host | `elicitjs-mcp` in `chat` mode | [MCP server](https://elicitjs.github.io/agents/mcp.md) and [Asking in a chat](https://elicitjs.github.io/agents/mcp/chat.md) | | Let a coding agent check, simulate and render charts in your repo | `elicitjs-mcp` in `build` mode | [Building with an agent](https://elicitjs.github.io/agents/mcp/build.md) | | Embed Elicit.js inside your own chat UI, Vercel AI SDK or LangGraph loop | `elicitjs/agent` subpath | [Agent SDK](https://elicitjs.github.io/agents/sdk.md) | | Drive a live chart from both a person and an agent with revision checks | `exchange(chart)` from `elicitjs/agent` | [Co-authoring & exchange](https://elicitjs.github.io/agents/co-authoring.md) | | Create buttons from a chart’s edits | `exchange(chart).describe()` | [Host actions](https://elicitjs.github.io/agents/co-authoring/actions.md) | | Share chart rows with React | `$bindState` | [json-render](https://elicitjs.github.io/agents/co-authoring/json-render.md) | | Send edits and submissions from an A2UI surface | `@path` and actions | [A2UI](https://elicitjs.github.io/agents/co-authoring/a2ui.md) | | Let a model choose a registered chart in OpenUI Lang | `ElicitChart("mood", $answer)` | [OpenUI](https://elicitjs.github.io/agents/co-authoring/openui.md) | | Stream edits between a chart and an agent | `useElicitAgent` | [AG-UI and the AI SDK](https://elicitjs.github.io/agents/co-authoring/ag-ui.md) | | Teach a coding agent Elicit.js conventions in a repository | `elicit` skill and Markdown docs | [Coding agents](https://elicitjs.github.io/start/agents.md) |

## Generating and repairing specs with the Agent SDK

The Agent SDK validates JSON in browsers, Edge runtimes and Node without a DOM. The subpath stays outside the core `elicitjs` bundle so browser charts carry no schemas or validators unless your app imports them.

- `createCatalog(options)` restricts an agent to a curated preset (`questions`, `boards`, `quantitative`, `spatial`, `diagrams`, `glyphs` or `full`), compiles a compact system prompt and builds a pruned JSON Schema for structured outputs.
- `validateSpec(json, options)` collects every compile error, warning and pre-flight audit note in one pass, with fuzzy keyword suggestions.
- `repairSpec(input, options)` fixes unambiguous LLM slips without mutating the input, and `patchSpec(spec, ops)` applies RFC 6902 JSON Patches with named array paths.
- `readback(options)` formats changed cells, untouched seed rows and row diffs into a compact summary for a model's context window.

[Agent SDK](https://elicitjs.github.io/agents/sdk.md) documents every function and option.

## Co-authoring a live chart

A person and an agent can edit the same chart together. `exchange(chart, options)` wraps any mounted chart in a transport-agnostic protocol with monotonic revisions (`rev`), optimistic concurrency (`baseRev`), single-undo delta operations, host-renderable commit actions and declarative submission readiness rules.

Underneath `exchange(chart)`, the core Elicit.js dataset tracks who initiated each write (`"person"`, `"agent"` or `"seed"`), which rows and fields were edited (`getTouched()`), undoable row operations (`ds.apply`) and actor-aware `lock` predicates. [Co-authoring & exchange](https://elicitjs.github.io/agents/co-authoring.md) walks through both layers.

## Using the MCP server

`elicitjs-mcp` wires `elicitjs/agent` into a ready-to-run Model Context Protocol server with six tools, two prompts and an interactive card UI. In `chat` mode, `ask_with_visual` shows a card, `read_chart` reads the person's rows and `update_chart` writes whole rows or delta operations back to the card. In `build` mode, `check_spec` tests a spec headlessly with simulated gestures and renders PNG or SVG previews.

[Setup](https://elicitjs.github.io/agents/mcp/setup.md) covers client configuration. Try the [example chats](https://elicitjs.github.io/agents/mcp/examples.md) or step through the [recorded tool calls](https://elicitjs.github.io/agents/mcp.md).

## Reading the docs from an LLM

Every page on this site publishes plain Markdown with its examples inline:

- [`/llms.txt`](https://elicitjs.github.io/llms.txt) lists every page with a one-line summary.
- [`/llms-full.txt`](https://elicitjs.github.io/llms-full.txt) combines every page into one Markdown file.
- Any route plus `.md`, such as [`/agents/sdk.md`](https://elicitjs.github.io/agents/sdk.md), serves that page alone.

[Coding agents](https://elicitjs.github.io/start/agents.md) describes how to install the `elicit` skill in a repository with `npx -y elicitjs-mcp setup`.
