# MCP configuration and troubleshooting

> Source: https://elicitjs.github.io/agents/mcp/configuration/ · Elicit.js 0.7.0-alpha.2

Choose where the server stores charts and exports. Connect a local checkout or diagnose a missing tool.

## Configuration

The server reads three environment variables.

| Variable | Default | Effect | | --- | --- | --- | | `ELICITJS_MCP_MODE` | `all` | Sets the tools that the server offers: `chat`, `build` or `all`. | | `ELICITJS_MCP_OUT` | `elicitjs-out` in the client's working folder | Sets the folder where `export_html` and `check_spec` save a relative `file`. When the client's working folder is `/` or can't be written, the default is `elicitjs-out` in your home folder. An absolute `file` is saved where it names. | | `ELICITJS_MCP_CHARTS` | `~/.elicitjs-mcp/charts` | Sets the folder where the server keeps the charts that cards show. |

## Pointing a project's agents at the skill

Run `elicitjs-mcp setup` in a project's folder to point every coding agent in the project at the `elicit` skill:

```bash
npx -y elicitjs-mcp setup
```

`elicitjs-mcp setup` writes a short block into the project's `AGENTS.md`. The block tells an agent to read `node_modules/elicitjs/skills/elicit/SKILL.md` before writing Elicit.js code. [Coding agents](https://elicitjs.github.io/start/agents.md#skill) describes the skill and the block.

## Running your own checkout

To run the server from a clone of the Elicit.js repository, replace `npx -y elicitjs-mcp` with `node <repo>/packages/mcp/src/cli.js`. In the monorepo, the server runs the `elicitjs` workspace package, so the tools use the library you are editing. The server loads the library once, so restart the server after you edit the library. In Claude Code, run `/mcp` and reconnect the server.

From the repository root, `npm run build:mcp` builds the card and the docs index that a checkout needs. `npm run inspect -w elicitjs-mcp` opens the MCP Inspector, where you can call each tool by hand.

## Troubleshooting

- **The server is missing from the client.** Run `npx -y elicitjs-mcp` in a terminal. The server prints `[elicitjs-mcp] ready` and the mode on stderr, then waits for a client.
- **A PNG render fails with a Playwright or Chromium message.** Run `npx playwright install chromium`. Use `render: "svg"` until Chromium is installed.
- **The card says that the assistant can't read the card.** The host didn't run the card's calls to the server. Press **Submit** or type your answer: the message still reaches the agent.
- **`ask_with_visual` says that the card is not built.** In a checkout, run `npm run build:mcp`.
- **A search says that the docs index is missing.** In a checkout, run `npm run build:mcp`.
