# Update a card

> Source: https://elicitjs.github.io/agents/mcp/updates/ · Elicit.js 0.7.0-alpha.2

Follow an agent as it revises a chart, handles a conflicting edit and repairs a spec that the server rejected.

## Changing the chart from the agent

`update_chart` accepts either whole rows in `data` (in the shape that `read_chart` returns) or delta operations in `ops` (such as `{ op: "set", key: "A", values: { share: 40 } }`, `{ op: "add", row }`, `{ op: "remove", key }` or `{ control, index, set }`), paired with the `rev` that `read_chart` gave. The server checks the rows the way the library does: the server refuses a value that contradicts the schema's type, a write against a locked row, and rows that break a `maintainSum` total. Every 2 seconds while the card is visible, the card asks the server for newer rows, so the agent's rows appear on the card within a poll.

In this demo, the server refuses the agent's first write, accepts the second, and the person takes the change back with **Undo**.

**Demo: The agent changing the rows on the card.** Recorded from the server.

1. Person: Move the travel money to tools and show me.

2. Agent calls `update_chart`. The server checks the rows against the chart's schema and constraints. These shares add up to 110, so the server refuses them and writes nothing.

   ```json
   {
     "chartId": "c3f9a1b",
     "rev": 1,
     "data": [
       { "cat": "Hiring", "share": 40 },
       { "cat": "Marketing", "share": 30 },
       { "cat": "Tools", "share": 30 },
       { "cat": "Travel", "share": 10 }
     ]
   }
   ```

   Result (error):

   ```text
   Nothing was written. Fix these, then call update_chart again:
   ✗ The "share" values add up to 110, but maintainSum keeps 100: send values that add up to 100.
   ```

3. Agent calls `update_chart`. `rev` names the version of the rows that the agent read. The rows add up to 100, so the server writes them as rev 2.

   ```json
   {
     "chartId": "c3f9a1b",
     "rev": 1,
     "data": [
       { "cat": "Hiring", "share": 40 },
       { "cat": "Marketing", "share": 30 },
       { "cat": "Tools", "share": 30 },
       { "cat": "Travel", "share": 0 }
     ]
   }
   ```

   Result:

   ```text
   Chart c3f9a1b is at rev 2. The card on screen shows your rows within a few seconds, and Undo there takes them back. If the person may not see the card (far up the chat, or closed), draw it again with ask_with_visual and chartId "c3f9a1b".
   ```

4. The card polls the server. Every 2 seconds, the card asks the server for rows newer than its own. The card draws the agent's rows and says who changed them.

   ```json
   {"data":[{"cat":"Hiring","share":40},{"cat":"Marketing","share":30},{"cat":"Tools","share":30},{"cat":"Travel","share":0}],"stage":null,"by":"model","rev":2}
   ```

5. Agent: Done: travel's 10 now sits in tools.

6. The person presses Undo. **Undo** on the card puts back the rows from before the agent's write. The card saves those rows as the person's change, rev 3.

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

7. Agent calls `read_chart`. The next read shows that the person changed the chart last.

   ```json
   { "chartId": "c3f9a1b" }
   ```

   Result:

   ```text
   "How would you split next quarter’s budget?" (chart c3f9a1b, spec s1): rev 3, last changed by the person.
   Changes from the starting rows (4):
   - row 0: share 25 → 40
   - row 1: share 25 → 30
   - row 2: share 25 → 20
   - row 3: share 25 → 10
   Data: [{"cat":"Hiring","share":40},{"cat":"Marketing","share":30},{"cat":"Tools","share":20},{"cat":"Travel","share":10}]
   To change it, call update_chart with chartId "c3f9a1b", rev 3 and the whole data.
   ```

## Changes from you and the agent at the same time

Every write adds one to the chart's `rev`. `update_chart` requires the `rev` that the agent read. When you changed the chart after that read, the server writes nothing and returns your rows with the current `rev`, and the agent makes its change on your rows. A change you make on the card always lands, because the card shows what you did. When your change replaces an agent write that your card hadn't drawn yet, the next `read_chart` tells the agent.

**Demo: The person and the agent changing the chart at once.** Recorded from the server.

1. Person: Start me off with a sensible split.

2. Agent calls `read_chart`. The agent reads the chart at rev 0, the seed rows.

   ```json
   { "chartId": "c3f9a1b" }
   ```

   Result:

   ```text
   "How would you split next quarter’s budget?" (chart c3f9a1b, spec s1): rev 0, nobody has changed it yet: these are the seed rows.
   No card has synced this chart yet, so the person may have changed it since. If a readback from the card came with their message ("The person is answering…" or "pressed Submit"), it is newer than these rows: answer from it.
   Data: [{"cat":"Hiring","share":25},{"cat":"Marketing","share":25},{"cat":"Tools","share":25},{"cat":"Travel","share":25}]
   To change it, call update_chart with chartId "c3f9a1b", rev 0 and the whole data.
   ```

3. The person changes the card. Before the agent writes, the person drags the hiring bar. The card saves the rows as rev 1.

   Context for the agent:

   ```text
   The person is answering "How would you split next quarter’s budget?" (chart c3f9a1b, specId s1) on screen.
   Changes from the starting rows (4):
   - row 0: share 25 → 55
   - row 1: share 25 → 15
   - row 2: share 25 → 15
   - row 3: share 25 → 15
   These rows are their answer so far. read_chart("c3f9a1b") gives the chart as it is now, and update_chart changes it.
   ```

4. Agent calls `update_chart`. The agent's write names rev 0, which is out of date. The server writes nothing and returns the person's rows with rev 1.

   ```json
   {
     "chartId": "c3f9a1b",
     "rev": 0,
     "data": [
       { "cat": "Hiring", "share": 35 },
       { "cat": "Marketing", "share": 30 },
       { "cat": "Tools", "share": 20 },
       { "cat": "Travel", "share": 15 }
     ]
   }
   ```

   Result (error):

   ```text
   Nothing was written: the chart changed since rev 0. Make your change on these rows and send rev 1.
   "How would you split next quarter’s budget?" (chart c3f9a1b, spec s1): rev 1, last changed by the person.
   Changes from the starting rows (4):
   - row 0: share 25 → 55
   - row 1: share 25 → 15
   - row 2: share 25 → 15
   - row 3: share 25 → 15
   Data: [{"cat":"Hiring","share":55},{"cat":"Marketing","share":15},{"cat":"Tools","share":15},{"cat":"Travel","share":15}]
   To change it, call update_chart with chartId "c3f9a1b", rev 1 and the whole data.
   ```

5. Agent calls `update_chart`. The agent keeps the person's hiring share, moves 5 from travel to marketing, and sends rev 1.

   ```json
   {
     "chartId": "c3f9a1b",
     "rev": 1,
     "data": [
       { "cat": "Hiring", "share": 55 },
       { "cat": "Marketing", "share": 20 },
       { "cat": "Tools", "share": 15 },
       { "cat": "Travel", "share": 10 }
     ]
   }
   ```

   Result:

   ```text
   Chart c3f9a1b is at rev 2. The card on screen shows your rows within a few seconds, and Undo there takes them back. If the person may not see the card (far up the chat, or closed), draw it again with ask_with_visual and chartId "c3f9a1b".
   ```

6. The card polls the server. The card picks up rev 2 on its next poll.

   ```json
   {"data":[{"cat":"Hiring","share":55},{"cat":"Marketing","share":20},{"cat":"Tools","share":15},{"cat":"Travel","share":10}],"stage":null,"by":"model","rev":2}
   ```

7. Agent: I kept your 55 on hiring and moved 5 from travel to marketing.

## Fixing a spec before the card draws

`ask_with_visual` runs the same checks as `check_spec` before the host draws anything. Before checking, `ask_with_visual` applies unambiguous structural repairs from `repairSpec` (such as singular root keys, bare objects in array slots, misplaced channel domains or `color`/`r` aliases) and notes each repair in the response. When a check still fails, the result batches every compile error and warning in one list, the card says that the agent is revising the chart, and the server draws nothing. Besides errors and `[elicit]` warnings, the server checks how the card asks:

- Seed values that break a `maintainSum` total need a fix, because the first drag would jump the other values.
- A chart wider than 600 px needs a fix, because a chat card is often 400 to 700 px wide and a wider chart scrolls sideways under a drag.
- A `likert` or `multipleChoice` widget with no `options`, or a `matrix` widget with no `options` or no `questions`, needs a fix. The lists default to empty, so the widget would draw only its question.
- A spec with edits and no `title` or `caption` draws, with a note to put the question and the gestures on the card.

The server keeps every spec under a `specId` (`s1`, `s2`, …), including a spec that fails a check. The agent then sends the `specId` and a [JSON Patch](https://datatracker.ietf.org/doc/html/rfc6902) in place of the whole spec, and the patched spec gets a new `specId`. A patch path names an array item by its index, its `id` or its `name`, or by its `type` when one item has that type: `/marks/barY/channels/y` or `/constraints/maintainSum/total`. The server keeps the last 100 specs in memory and forgets them when the server restarts.

**Demo: Fixing a spec before the card draws.** Recorded from the server.

1. Person: I'm deciding whether to take the startup offer. Help me think it through.

2. Agent calls `ask_with_visual`. The agent decides to start with how sure the person feels, and picks a `likert` widget. The widget has no `options`, so the widget would draw only its question. The server draws nothing, lists the fix, and keeps the spec under a `specId`.

   ```json
   {
     "spec": {
       "widget": { "type": "likert", "question": "How sure are you that you want the startup job?" }
     }
   }
   ```

   Result (error):

   ```text
   Nothing was drawn. Fix these, then call ask_with_visual again.

   Fix:
   ✗ The likert widget has no "options", so it draws only its question. List them: "options": ["Strongly disagree", "Disagree", "Neutral", "Agree", "Strongly agree"].
   specId: s1 (to change it, send specId and a JSON patch, not the whole spec)
   ```

3. Agent calls `ask_with_visual`. The agent sends the `specId` and a JSON Patch that adds the options, in place of the whole spec. The patched spec gets a new `specId`, and the card draws.

   ```json
   {
     "specId": "s1",
     "patch": [
       {
         "op": "add",
         "path": "/widget/options",
         "value": [
           "Not at all sure",
           "Slightly sure",
           "Fairly sure",
           "Very sure",
           "Certain"
         ]
       }
     ]
   }
   ```

   Result:

   ```text
   Nothing to fix: the card is on screen and the person sees it, so don't describe it. Say in one sentence what to do on it, then end your turn. They may answer with Submit or by typing, and may change the card at any time: read it with read_chart before you answer about it, not from the seed.
   chartId: c3f9a1b
   specId: s2 (to change it, send specId and a JSON patch, not the whole spec)
   ```

4. Agent: Before we list pros and cons: pick the answer closest to how sure you are.

5. The person changes the card. The person clicks an answer, and the card saves the row.

   Context for the agent:

   ```text
   The person is answering "How sure are you that you want the startup job?" (chart c3f9a1b, specId s2) on screen.
   Changes from the starting rows (1):
   - row 0 added: {"choice":"Fairly sure"}
   These rows are their answer so far. read_chart("c3f9a1b") gives the chart as it is now, and update_chart changes it.
   ```

6. The person presses Submit. **Submit** names the choice in the message.

   Message: My answer to "How sure are you that you want the startup job?" (chart c3f9a1b): Fairly sure.

   Context for the agent:

   ```text
   The person pressed Submit on "How sure are you that you want the startup job?" (chart c3f9a1b, specId s2): this is their answer.
   Changes from the starting rows (1):
   - row 0 added: {"choice":"Fairly sure"}
   These rows are their answer. read_chart("c3f9a1b") gives the chart as it is now, and update_chart changes it.
   ```
