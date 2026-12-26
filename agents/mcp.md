# The Elicit.js MCP server

> Source: https://elicitjs.github.io/agents/mcp/ · Elicit.js 0.9.0-alpha.0

`elicitjs-mcp` is a Model Context Protocol server that puts Elicit.js charts into a conversation with an agent. In a chat, you ask for a chart to work on, or the agent decides to ask with one. You change the card by dragging, drawing or clicking, the agent reads and changes the same rows, and both see each other's changes. In a codebase, the agent checks an Elicit.js spec, tests the spec with simulated gestures and writes the chart into your app.

## Quick start

Paste this prompt into your agent. The prompt asks the agent to add the server, run `elicitjs-mcp setup`, list the widgets and give you a first chart to work on.

```text
Help me set up Elicit.js for my agent.

1. Add the Elicit.js MCP server to my client. It runs with: npx -y elicitjs-mcp
   Set ELICITJS_MCP_MODE to "chat" if we will work on charts in this chat,
   or "build" if you are writing Elicit.js into this project.
2. If we are in a project folder, run: npx -y elicitjs-mcp setup
   so every agent here reads the Elicit.js skill.
3. Check it works: list the Elicit.js widgets.
4. Then give me a chart to plan my week on: how I split it between
   work, sleep, people and play.
```

[Setup](https://elicitjs.github.io/agents/mcp/setup.md) covers clients and modes. [Configuration](https://elicitjs.github.io/agents/mcp/configuration.md) lists the environment variables.

## Working on one card with the agent

The agent calls `ask_with_visual` with a JSON spec. The server checks the spec and keeps the chart under a `chartId`, and the host draws the chart as a card in the conversation. You and the agent then change the same rows. When you change the card, the card saves your rows on the server, and the agent reads them with `read_chart`. When the agent writes rows with `update_chart`, the card draws them on its next poll.

When a host streams partial tool arguments, the card previews the title and up to six option labels. For a chart with a row array, the preview shows the row count if the spec supplies no labels. The card enables editing after the server checks the complete spec. Cancelling the call clears the preview.

Step through the conversation below with **Next**. You ask for a diagram to plan a job application, and you and the agent each add to the board. Each tool call shows the input that the agent sent and the result that the server returned, both recorded from the real server. The card on the right shows the board after each step.

**Demo: Planning a job application on a shared whiteboard.** Recorded from the server.

1. Person: Give me a diagram so we can plan together what I need to gather for the job application.

2. Agent calls `ask_with_visual`. The person asked for something to build, so the agent picks the `whiteboard` board widget. The agent seeds the board with the application and three items, each linked to the application.

   ```json
   {
     "spec": {
       "widget": {
         "type": "whiteboard",
         "question": "What do you need to gather for the application?",
         "notes": [
           { "id": "app", "label": "Job application", "kind": "box", "color": "blue" },
           { "id": "cv", "label": "Updated CV", "color": "yellow" },
           { "id": "letter", "label": "Cover letter", "color": "yellow" },
           { "id": "refs", "label": "Two references", "color": "yellow" }
         ],
         "links": [
           { "source": "cv", "target": "app" },
           { "source": "letter", "target": "app" },
           { "source": "refs", "target": "app" }
         ]
       }
     }
   }
   ```

   Result:

   ```text
   Nothing to fix: the card is on screen and the person sees it, so don't describe it. Say in one sentence what to do on it, then end your turn. They may answer with Submit or by typing, and may change the card at any time: read it with read_chart before you answer about it, not from the seed.
   chartId: c3f9a1b
   specId: s1 (to change it, send specId and a JSON patch, not the whole spec)
   ```

3. Agent: Here's a start. Add what I missed, link it to the application, and remove anything that doesn't apply.

4. The person changes the card. The person adds two notes, Portfolio and Transcript, and links each one to the application. The card saves the rows, and the host passes the changes to the agent.

   Context for the agent:

   ```text
   The person is answering "What do you need to gather for the application?" (chart c3f9a1b, specId s1) on screen.
   Changes from the starting rows (4):
   - notes "portfolio" added: {"id":"portfolio","label":"Portfolio","kind":"sticky","color":"green","x":18,"y":40}
   - notes "transcript" added: {"id":"transcript","label":"Transcript","kind":"sticky","color":"green","x":82,"y":40}
   - links[3] added: {"source":"portfolio","target":"app","label":""}
   - links[4] added: {"source":"transcript","target":"app","label":""}
   These rows are their answer so far. read_chart("c3f9a1b") gives the chart as it is now, and update_chart changes it.
   ```

5. Person: The posting also wants a writing sample. What else am I missing?

6. Agent calls `read_chart`. The agent reads the board before it changes the board, so the agent builds on the person's notes.

   ```json
   { "chartId": "c3f9a1b" }
   ```

   Result:

   ```text
   "What do you need to gather for the application?" (chart c3f9a1b, spec s1): rev 1, last changed by the person.
   Changes from the starting rows (4):
   - notes "portfolio" added: {"id":"portfolio","label":"Portfolio","kind":"sticky","color":"green","x":18,"y":40}
   - notes "transcript" added: {"id":"transcript","label":"Transcript","kind":"sticky","color":"green","x":82,"y":40}
   - links[3] added: {"source":"portfolio","target":"app","label":""}
   - links[4] added: {"source":"transcript","target":"app","label":""}
   Data: {"notes":[{"id":"app","label":"Job application","kind":"box","color":"blue","x":50,"y":95.132743},{"id":"cv","label":"Updated CV","kind":"sticky","color":"yellow","x":38.028169,"y":69.911504},{"id":"letter","label":"Cover letter","kind":"sticky","color":"yellow","x":61.971831,"y":69.911504},{"id":"refs","label":"Two references","kind":"sticky","color":"yellow","x":50,"y":39.823009},{"id":"portfolio","label":"Portfolio","kind":"sticky","color":"green","x":18,"y":40},{"id":"transcript","label":"Transcript","kind":"sticky","color":"green","x":82,"y":40}],"links":[{"source":"cv","target":"app","label":""},{"source":"letter","target":"app","label":""},{"source":"refs","target":"app","label":""},{"source":"portfolio","target":"app","label":""},{"source":"transcript","target":"app","label":""}]}
   To change it, call update_chart with chartId "c3f9a1b", rev 1 and the whole data.
   ```

7. Agent calls `update_chart`. The agent writes the whole board with two new notes, the writing sample and a deadline for the references, and sends the `rev` that it read.

   ```json
   {
     "chartId": "c3f9a1b",
     "rev": 1,
     "data": {
       "notes": [
         { "id": "app", "label": "Job application", "kind": "box", "color": "blue", "x": 50, "y": 95.13274336283186 },
         { "id": "cv", "label": "Updated CV", "kind": "sticky", "color": "yellow", "x": 38.028169014084504, "y": 69.91150442477876 },
         { "id": "letter", "label": "Cover letter", "kind": "sticky", "color": "yellow", "x": 61.97183098591549, "y": 69.91150442477876 },
         { "id": "refs", "label": "Two references", "kind": "sticky", "color": "yellow", "x": 50, "y": 39.82300884955752 },
         { "id": "portfolio", "label": "Portfolio", "kind": "sticky", "color": "green", "x": 18, "y": 40 },
         { "id": "transcript", "label": "Transcript", "kind": "sticky", "color": "green", "x": 82, "y": 40 },
         { "id": "sample", "label": "Writing sample", "kind": "sticky", "color": "pink", "x": 88, "y": 70 },
         { "id": "ask", "label": "Ask referees by Friday", "kind": "sticky", "color": "pink", "x": 50, "y": 12 }
       ],
       "links": [
         { "source": "cv", "target": "app", "label": "" },
         { "source": "letter", "target": "app", "label": "" },
         { "source": "refs", "target": "app", "label": "" },
         { "source": "portfolio", "target": "app", "label": "" },
         { "source": "transcript", "target": "app", "label": "" },
         { "source": "sample", "target": "app", "label": "" },
         { "source": "ask", "target": "refs", "label": "" }
       ]
     }
   }
   ```

   Result:

   ```text
   Chart c3f9a1b is at rev 2. The card on screen shows your rows within a few seconds, and Undo there takes them back. If the person may not see the card (far up the chat, or closed), draw it again with ask_with_visual and chartId "c3f9a1b".
   ```

8. The card polls the server. The card picks up the agent's notes on its next poll.

   ```json
   {"data":{"notes":[{"id":"app","label":"Job application","kind":"box","color":"blue","x":50,"y":95.13274336283186},{"id":"cv","label":"Updated CV","kind":"sticky","color":"yellow","x":38.028169014084504,"y":69.91150442477876},{"id":"letter","label":"Cover letter","kind":"sticky","color":"yellow","x":61.97183098591549,"y":69.91150442477876},{"id":"refs","label":"Two references","kind":"sticky","color":"yellow","x":50,"y":39.82300884955752},{"id":"portfolio","label":"Portfolio","kind":"sticky","color":"green","x":18,"y":40},{"id":"transcript","label":"Transcript","kind":"sticky","color":"green","x":82,"y":40},{"id":"sample","label":"Writing sample","kind":"sticky","color":"pink","x":88,"y":70},{"id":"ask","label":"Ask referees by Friday","kind":"sticky","color":"pink","x":50,"y":12}],"links":[{"source":"cv","target":"app","label":""},{"source":"letter","target":"app","label":""},{"source":"refs","target":"app","label":""},{"source":"portfolio","target":"app","label":""},{"source":"transcript","target":"app","label":""},{"source":"sample","target":"app","label":""},{"source":"ask","target":"refs","label":""}]},"stage":null,"by":"model","rev":2}
   ```

9. Agent: I added the writing sample, and a reminder to ask your referees by Friday.

10. The person changes the card. The person removes the transcript, which this job doesn't need, and moves the referee deadline to Thursday.

   Context for the agent:

   ```text
   The person is answering "What do you need to gather for the application?" (chart c3f9a1b, specId s1) on screen.
   Changes from the starting rows (6):
   - notes "portfolio" added: {"id":"portfolio","label":"Portfolio","kind":"sticky","color":"green","x":18,"y":40}
   - notes "sample" added: {"id":"sample","label":"Writing sample","kind":"sticky","color":"pink","x":88,"y":70}
   - notes "ask" added: {"id":"ask","label":"Ask referees by Thursday","kind":"sticky","color":"pink","x":50,"y":12}
   - links[3] added: {"source":"portfolio","target":"app","label":""}
   - links[4] added: {"source":"sample","target":"app","label":""}
   - links[5] added: {"source":"ask","target":"refs","label":""}
   These rows are their answer so far. read_chart("c3f9a1b") gives the chart as it is now, and update_chart changes it.
   ```

11. The person presses Submit. **Submit** sends a message that names the chart. A board holds more than one table, so the message says that the person answered, and the agent reads the rows.

   Message: My answer to "What do you need to gather for the application?" (chart c3f9a1b): 7 notes, 6 links.

   Context for the agent:

   ```text
   The person pressed Submit on "What do you need to gather for the application?" (chart c3f9a1b, specId s1): this is their answer.
   Changes from the starting rows (6):
   - notes "portfolio" added: {"id":"portfolio","label":"Portfolio","kind":"sticky","color":"green","x":18,"y":40}
   - notes "sample" added: {"id":"sample","label":"Writing sample","kind":"sticky","color":"pink","x":88,"y":70}
   - notes "ask" added: {"id":"ask","label":"Ask referees by Thursday","kind":"sticky","color":"pink","x":50,"y":12}
   - links[3] added: {"source":"portfolio","target":"app","label":""}
   - links[4] added: {"source":"sample","target":"app","label":""}
   - links[5] added: {"source":"ask","target":"refs","label":""}
   These rows are their answer. read_chart("c3f9a1b") gives the chart as it is now, and update_chart changes it.
   ```

12. Agent calls `read_chart`. The read lists every change from the seed, by the person and by the agent.

   ```json
   { "chartId": "c3f9a1b" }
   ```

   Result:

   ```text
   "What do you need to gather for the application?" (chart c3f9a1b, spec s1): rev 4, last changed by the person. The person pressed Submit on these rows.
   Changes from the starting rows (6):
   - notes "portfolio" added: {"id":"portfolio","label":"Portfolio","kind":"sticky","color":"green","x":18,"y":40}
   - notes "sample" added: {"id":"sample","label":"Writing sample","kind":"sticky","color":"pink","x":88,"y":70}
   - notes "ask" added: {"id":"ask","label":"Ask referees by Thursday","kind":"sticky","color":"pink","x":50,"y":12}
   - links[3] added: {"source":"portfolio","target":"app","label":""}
   - links[4] added: {"source":"sample","target":"app","label":""}
   - links[5] added: {"source":"ask","target":"refs","label":""}
   Data: {"notes":[{"id":"app","label":"Job application","kind":"box","color":"blue","x":50,"y":95.132743},{"id":"cv","label":"Updated CV","kind":"sticky","color":"yellow","x":38.028169,"y":69.911504},{"id":"letter","label":"Cover letter","kind":"sticky","color":"yellow","x":61.971831,"y":69.911504},{"id":"refs","label":"Two references","kind":"sticky","color":"yellow","x":50,"y":39.823009},{"id":"portfolio","label":"Portfolio","kind":"sticky","color":"green","x":18,"y":40},{"id":"sample","label":"Writing sample","kind":"sticky","color":"pink","x":88,"y":70},{"id":"ask","label":"Ask referees by Thursday","kind":"sticky","color":"pink","x":50,"y":12}],"links":[{"source":"cv","target":"app","label":""},{"source":"letter","target":"app","label":""},{"source":"refs","target":"app","label":""},{"source":"portfolio","target":"app","label":""},{"source":"sample","target":"app","label":""},{"source":"ask","target":"refs","label":""}]}
   To change it, call update_chart with chartId "c3f9a1b", rev 4 and the whole data.
   ```

13. Agent: Here's your list: an updated CV, a cover letter, two references (ask them by Thursday), your portfolio and a writing sample. Want me to turn it into a checklist with dates?

## When the agent decides to ask with a card

The server's instructions tell the agent to call `ask_with_visual` when an answer is easier to show than to tell: a split, a ranking, a range, a trend or a diagram. In the conversation below, you ask for help with a budget, and the agent asks for your starting split with a card. **Submit** sends your answer as your next message, and the agent reads the rows before it answers.

**Demo: The agent deciding to ask with a card.** Recorded from the server.

1. Person: We have $100k for next quarter across hiring, marketing, tools and travel. Help me plan the split.

2. Agent calls `ask_with_visual`. A split is easier to show than to type, so the agent asks with the `allocation` widget. The server checks the spec, keeps the chart under a new `chartId`, and the host draws the card.

   ```json
   {
     "spec": {
       "widget": {
         "type": "allocation",
         "question": "How would you split next quarter’s budget?",
         "options": [
           "Hiring",
           "Marketing",
           "Tools",
           "Travel"
         ],
         "total": 100
       }
     }
   }
   ```

   Result:

   ```text
   Nothing to fix: the card is on screen and the person sees it, so don't describe it. Say in one sentence what to do on it, then end your turn. They may answer with Submit or by typing, and may change the card at any time: read it with read_chart before you answer about it, not from the seed.
   chartId: c3f9a1b
   specId: s1 (to change it, send specId and a JSON patch, not the whole spec)
   ```

3. Agent: A split is quicker to show than to type. Drag each bar to where you'd start; the four always add up to 100.

4. The person changes the card. The person drags the bars. The card saves the rows on the server with `card_sync`, and the host adds the card's summary of the changes to the agent's context.

   Context for the agent:

   ```text
   The person is answering "How would you split next quarter’s budget?" (chart c3f9a1b, specId s1) on screen.
   Changes from the starting rows (4):
   - row 0: share 25 → 40
   - row 1: share 25 → 30
   - row 2: share 25 → 20
   - row 3: share 25 → 10
   These rows are their answer so far. read_chart("c3f9a1b") gives the chart as it is now, and update_chart changes it.
   ```

5. The person presses Submit. **Submit** sends the answer as a message from the person. The message names the chart and each row's value.

   Message: My answer to "How would you split next quarter’s budget?" (chart c3f9a1b): Hiring 40; Marketing 30; Tools 20; Travel 10.

   Context for the agent:

   ```text
   The person pressed Submit on "How would you split next quarter’s budget?" (chart c3f9a1b, specId s1): this is their answer.
   Changes from the starting rows (4):
   - row 0: share 25 → 40
   - row 1: share 25 → 30
   - row 2: share 25 → 20
   - row 3: share 25 → 10
   These rows are their answer. read_chart("c3f9a1b") gives the chart as it is now, and update_chart changes it.
   ```

6. Agent calls `read_chart`. The person can change the card after Submit, so the agent reads the chart before it answers.

   ```json
   { "chartId": "c3f9a1b" }
   ```

   Result:

   ```text
   "How would you split next quarter’s budget?" (chart c3f9a1b, spec s1): rev 2, last changed by the person. The person pressed Submit on these rows.
   Changes from the starting rows (4):
   - row 0: share 25 → 40
   - row 1: share 25 → 30
   - row 2: share 25 → 20
   - row 3: share 25 → 10
   Data: [{"cat":"Hiring","share":40},{"cat":"Marketing","share":30},{"cat":"Tools","share":20},{"cat":"Travel","share":10}]
   To change it, call update_chart with chartId "c3f9a1b", rev 2 and the whole data.
   ```

7. Agent: Good starting point. Hiring at 40% covers about one hire; if travel at 10% is mostly for conferences, we could move some of it to tools. Want me to adjust the card?

[Update a card](https://elicitjs.github.io/agents/mcp/updates.md) shows the agent changing the card, two writes that conflict, and a spec that the server refuses to draw.

[Example chats](https://elicitjs.github.io/agents/mcp/examples.md#examples)

## Server tools

The server offers six tools and two prompts. See the inputs for [chat tools](https://elicitjs.github.io/agents/mcp/tools.md) and [build tools](https://elicitjs.github.io/agents/mcp/build-tools.md).

- **Ask in a chat** (`ask_with_visual`, `read_chart`, `update_chart`): ask_with_visual shows a card in the conversation. read_chart reads the card's current rows, and update_chart writes new rows to the card. Your changes and the agent's changes appear on the same card.
- **Look up the docs** (`elicitjs_docs`): elicitjs_docs takes one query string and returns the skill, a keyword's reference, a docs page, an example or search results.
- **Check and test** (`check_spec`): check_spec builds a spec headlessly and lists what to fix. Given steps, check_spec answers the spec as a person would and returns the final rows. check_spec also renders the chart to PNG or SVG.
- **Export** (`export_html`): export_html writes an HTML page that carries the card and the library, so the page opens from disk with no network.
- **Prompts** (`author_elicit_chart`, `design_elicitation`): Hosts that list prompts show the two prompts as slash commands. author_elicit_chart asks a question with a card, and design_elicitation designs a new way to ask.

`ELICITJS_MCP_MODE` sets which tools the server offers. The `chat` mode offers the tools that ask you in a chat host such as Claude Desktop. The `build` mode offers the tools that write Elicit.js into an app. The `all` mode, the default, offers all six. `elicitjs-mcp` is an alpha release.
