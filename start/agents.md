# Using Elicit.js with coding agents

> Source: https://elicitjs.github.io/start/agents/ · Elicit.js 0.9.0-alpha.0

The `elicit` skill teaches a coding agent to write Elicit.js, and the docs publish every page as Markdown for agents to read. The `elicitjs-mcp` server adds tools that let an agent ask you questions with a card in a chat, and check and test a spec before writing the spec into your app. For apps that embed Elicit.js into their own agent loop without MCP, the `elicitjs/agent` subpath exports catalog prompts, pruned JSON Schemas, static validation, repair and a live co-authoring protocol.

## The skill

The `elicit` skill is a short `SKILL.md` plus reference files on writing a spec, asking well, designing a new technique and building Elicit.js into an app. The skill ships inside the `elicitjs` package, at `node_modules/elicitjs/skills/elicit/SKILL.md`, so an agent reads the version that matches the library you installed.

To point every agent in a project at the skill, run this command in the project's folder:

```bash
npx -y elicitjs-mcp setup
```

`elicitjs-mcp setup` adds a short block that points to the skill to the project's `AGENTS.md`, and creates `AGENTS.md` when the file is missing. When the project has a `CLAUDE.md` that does not mention `AGENTS.md`, setup adds the block there too. Running setup again replaces the block and leaves the rest of each file unchanged.

To add the skill to your agent's own skills folder instead:

```bash
npx skills add elicitjs/elicitjs --skill elicit
```

`skills add` copies the skill from the GitHub repository, so the copy matches the latest source, which can differ from your installed version.

## The MCP server

The `elicitjs-mcp` server gives an agent tools for Elicit.js. In a chat host such as Claude Desktop, the agent shows a card, you answer by dragging, drawing or clicking, and the agent reads your answer as rows. In a codebase, the agent checks a spec headlessly, answers the spec with simulated gestures and renders the chart before writing the chart into your app.

[The MCP server](https://elicitjs.github.io/agents/mcp.md) section covers [setup](https://elicitjs.github.io/agents/mcp/setup.md), [asking in a chat](https://elicitjs.github.io/agents/mcp/chat.md), [building with an agent](https://elicitjs.github.io/agents/mcp/build.md) and the [tools reference](https://elicitjs.github.io/agents/mcp/tools.md), with demos that step through the server's tool calls.

## The agent SDK

When you build your own agent host (with Vercel AI SDK, LangGraph, WebSockets or a custom chat UI), import from `elicitjs/agent` directly. The subpath exports `createCatalog` for scoped prompts and structured-output JSON Schemas, `validateSpec` and `repairSpec` for collect-all static checks and deterministic normalisation, `patchSpec` for named JSON Patches, `readback` for compact row diffs, and `exchange(chart)` for revision-checked co-authoring and submission readiness.

[Agents & LLMs](https://elicitjs.github.io/agents.md) introduces both integrations, and [Agent SDK](https://elicitjs.github.io/agents/sdk.md) and [Co-authoring & exchange](https://elicitjs.github.io/agents/co-authoring.md) document each function and option.

## The docs as Markdown

The docs site publishes its pages as Markdown in three forms:

- [`/llms.txt`](https://elicitjs.github.io/llms.txt) lists every page with a one-line description, in the sidebar's groups.
- [`/llms-full.txt`](https://elicitjs.github.io/llms-full.txt) holds every page in one file.
- A page's route plus `.md` serves that page alone: its prose, each example's title and code, and its API reference. This page's Markdown is at [`/start/agents.md`](https://elicitjs.github.io/start/agents.md).

The examples name marks, elements, constraints and universal edits without their namespace, and call the docs' `mount(node)` helper. [Reading the examples](https://elicitjs.github.io/start.md#examples) shows the imports that give your code the same names, and the line that replaces `mount(node)`.
