# Setting up the MCP server

> Source: https://elicitjs.github.io/agents/mcp/setup/ · Elicit.js 0.9.0-alpha.0

Every client starts `elicitjs-mcp` with the same command, `npx -y elicitjs-mcp`. The `ELICITJS_MCP_MODE` variable picks the tools that the server offers: `chat` to ask you questions in a chat host, `build` for an agent that writes Elicit.js into your app.

## Requirements

`elicitjs-mcp` requires Node 20.11 or later. `npx` downloads the server and the `elicitjs` library that the server runs.

`check_spec` renders a PNG in Playwright's Chromium. Install Chromium once with `npx playwright install chromium`. Every other tool, and `check_spec` with `render: "svg"`, runs without Chromium.

## Choosing a mode

`ELICITJS_MCP_MODE` sets the tools, the instructions and the server name that a host lists. The mode defaults to `all`.

| Mode | Server name | Tools |
| --- | --- | --- |
| `chat` | `elicitjs` | `ask_with_visual`, `read_chart`, `update_chart`, `elicitjs_docs` |
| `build` | `elicitjs-build` | `elicitjs_docs`, `check_spec`, `export_html` |
| `all` | `elicitjs` | `ask_with_visual`, `read_chart`, `update_chart`, `elicitjs_docs`, `check_spec`, `export_html` |

- `chat` asks you questions in a chat host that draws MCP App cards, such as Claude Desktop. The agent sends specs as JSON only.
- `build` serves an agent that writes Elicit.js into an app, such as Claude Code. The server's instructions send the agent to the skill's `build` reference: installing the library, mounting a chart, reading and saving the answer.
- `all` offers every tool, for development and testing.

To use both jobs in one client, add the server twice, once in each mode. Both prompts appear in every mode.

## Connecting a client

### Claude Code

Add the server in `build` mode for every project:

```bash
claude mcp add elicitjs-build --scope user -e ELICITJS_MCP_MODE=build -- npx -y elicitjs-mcp
```

Leave out `-e ELICITJS_MCP_MODE=build` to add every tool. Claude Code shows the server's prompts as slash commands, such as `/mcp__elicitjs-build__author_elicit_chart a forecast of unemployment for 2024–2030, drawn as a line`.

### Claude Desktop

Add the server in `chat` mode to `claude_desktop_config.json`, then restart Claude Desktop:

```json
{
  "mcpServers": {
    "elicitjs": {
      "command": "npx",
      "args": ["-y", "elicitjs-mcp"],
      "env": { "ELICITJS_MCP_MODE": "chat" }
    }
  }
}
```

Claude Desktop starts servers in `/`, where the server can't write files. In `all` mode, set `ELICITJS_MCP_OUT` to the folder for exported pages and pictures. The `chat` mode writes no files.

### VS Code

Add the server to `.vscode/mcp.json` in your project:

```json
{
  "servers": {
    "elicitjs": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "elicitjs-mcp"]
    }
  }
}
```

### Other clients

Any client that starts a stdio server runs the same command, `npx -y elicitjs-mcp`, with `ELICITJS_MCP_MODE` in its environment. The server speaks MCP 2026-07-28 and also answers clients from 2025.

- [Configuration](https://elicitjs.github.io/agents/mcp/configuration.md#configuration)
- [Pointing a project's agents at the skill](https://elicitjs.github.io/agents/mcp/configuration.md#project)
- [Running your own checkout](https://elicitjs.github.io/agents/mcp/configuration.md#checkout)
- [Troubleshooting](https://elicitjs.github.io/agents/mcp/configuration.md#troubleshooting)
