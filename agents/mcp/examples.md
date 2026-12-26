# Example chats

> Source: https://elicitjs.github.io/agents/mcp/examples/ · Elicit.js 0.9.0-alpha.0

Try six live cards and read the answer that each card sends to the agent.

## Example chats

Each chat below holds a live card. In some chats you ask for a visual, and in others the agent decides to ask with one. As you answer on a card, the line under the card shows your answer as the agent reads it. **Submit** sends that answer as your next message.

### Splitting a budget

You: We have $100k for next quarter across hiring, marketing, tools and travel. Help me plan the split.

Agent: A split is quicker to show than to type. Drag each bar to where you'd start; the four always add up to 100.

```json
{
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
```

### Drawing a forecast

You: I have a hunch about our sign-ups for the next ten weeks. Let me draw it instead of typing numbers.

Agent: Draw your forecast on the card. I'll compare it with the real numbers as they come in.

```json
{
  "title": "Weekly sign-ups, the next 10 weeks",
  "caption": "Draw the line from left to right. Draw again to redo a stretch.",
  "width": 440,
  "height": 300,
  "margins": {
    "top": 14,
    "right": 16,
    "bottom": 30,
    "left": 40
  },
  "data": [],
  "schema": {
    "s": {
      "type": "categorical"
    },
    "week": {
      "type": "quantitative",
      "domain": [
        1,
        10
      ]
    },
    "signups": {
      "type": "quantitative",
      "domain": [
        0,
        500
      ]
    }
  },
  "marks": [
    {
      "type": "lineY",
      "stroke": "#50AEB7",
      "strokeWidth": 3,
      "curve": "catmullRom",
      "channels": {
        "series": {
          "field": "s"
        },
        "x": {
          "field": "week"
        },
        "y": {
          "field": "signups"
        }
      },
      "edits": [
        {
          "type": "line.draw",
          "along": "x",
          "value": "y",
          "series": "s",
          "samples": 10
        }
      ]
    }
  ]
}
```

### Showing a feeling on a face

You: The launch is next week, and I keep going back and forth about it.

Agent: Before we dig in, shape the face until it looks the way you feel.

```json
{
  "title": "How do you feel about the launch?",
  "caption": "Drag the mouth up or down, and an eye sideways.",
  "width": 300,
  "height": 320,
  "margins": {
    "top": 12,
    "right": 12,
    "bottom": 12,
    "left": 12
  },
  "data": [
    {
      "valence": 0,
      "arousal": 0
    }
  ],
  "schema": {
    "valence": {
      "type": "quantitative",
      "domain": [
        -1,
        1
      ]
    },
    "arousal": {
      "type": "quantitative",
      "domain": [
        -1,
        1
      ]
    }
  },
  "marks": [
    {
      "type": "face",
      "channels": {
        "mouthCurve": {
          "field": "valence",
          "edit": {
            "type": "slide",
            "axis": "y",
            "increase": "up"
          }
        },
        "eyeScale": {
          "field": "arousal",
          "edit": {
            "type": "slide",
            "axis": "x",
            "increase": "right"
          }
        }
      }
    }
  ]
}
```

### Setting a likelihood on a gauge

You: Should we promise the client a March ship date?

Agent: That depends on how likely you think March is. Point the needle at your best guess.

```json
{
  "title": "Will we ship by March?",
  "caption": "Drag the needle.",
  "width": 380,
  "height": 255,
  "margins": {
    "top": 64,
    "right": 80,
    "bottom": 20,
    "left": 80
  },
  "axes": false,
  "overflow": "visible",
  "data": [
    {
      "chance": "Toss-up"
    }
  ],
  "schema": {
    "chance": {
      "type": "ordinal",
      "domain": [
        "Very unlikely",
        "Unlikely",
        "Somewhat unlikely",
        "Toss-up",
        "Somewhat likely",
        "Likely",
        "Very likely"
      ]
    }
  },
  "marks": [
    {
      "type": "axisRadial",
      "outerRadius": 110,
      "bands": true,
      "bandWidth": 22,
      "tickSize": 0,
      "tickPadding": 18,
      "fontSize": 8,
      "channels": {
        "theta": {
          "field": "chance",
          "scale": {
            "range": [
              180,
              0
            ]
          }
        },
        "fill": {
          "field": "chance",
          "scale": {
            "scheme": "dddiverging"
          }
        }
      }
    },
    {
      "type": "needle",
      "length": 95,
      "fill": "#EE7B5E",
      "channels": {
        "theta": {
          "field": "chance",
          "scale": {
            "range": [
              180,
              0
            ]
          },
          "edit": {
            "type": "rotate",
            "pivot": "mark",
            "fold": false,
            "pick": "direct"
          }
        }
      }
    },
    {
      "type": "text",
      "fontSize": 14,
      "dy": 32,
      "channels": {
        "text": {
          "field": "chance"
        },
        "textAnchor": {
          "value": "middle"
        },
        "lineAnchor": {
          "value": "middle"
        }
      }
    }
  ]
}
```

### Building a diagram together

You: Help me map what drives churn. Start a diagram and I'll add to it.

Agent: Here's a start with three ideas. Add yours, link what causes what, and rename anything.

```json
{
  "title": "What drives churn?",
  "caption": "Drag a node to move it. Click empty space to add one. Shift-drag from one node to another to link them. Double-click a label to rename it.",
  "width": 460,
  "height": 300,
  "margins": {
    "top": 24,
    "right": 24,
    "bottom": 24,
    "left": 24
  },
  "axes": false,
  "schema": {
    "structure": "network",
    "tables": {
      "nodes": {
        "id": {
          "type": "categorical",
          "key": true,
          "open": true
        },
        "label": {
          "type": "categorical",
          "open": true
        },
        "x": {
          "type": "quantitative",
          "domain": [
            0,
            100
          ]
        },
        "y": {
          "type": "quantitative",
          "domain": [
            0,
            100
          ]
        }
      },
      "links": {
        "source": {
          "type": "source"
        },
        "target": {
          "type": "target"
        }
      }
    }
  },
  "data": {
    "nodes": [
      {
        "id": "n1",
        "label": "Price",
        "x": 20,
        "y": 72
      },
      {
        "id": "n2",
        "label": "Onboarding",
        "x": 22,
        "y": 26
      },
      {
        "id": "n3",
        "label": "Churn",
        "x": 78,
        "y": 50
      }
    ],
    "links": [
      {
        "source": "n1",
        "target": "n3"
      }
    ]
  },
  "marks": [
    {
      "type": "link",
      "inset": 3,
      "stroke": "#94A5B3",
      "strokeWidth": 1.5
    },
    {
      "type": "node",
      "size": 10,
      "fill": "#50AEB7",
      "edits": [
        {
          "type": "network.connect",
          "when": "shift"
        },
        {
          "type": "create",
          "defaults": {
            "label": "New idea"
          }
        },
        {
          "type": "remove",
          "when": "alt"
        }
      ],
      "channels": {
        "x": {
          "field": "x",
          "edit": {
            "type": "move",
            "channels": [
              "x",
              "y"
            ],
            "when": "noShift"
          }
        },
        "y": {
          "field": "y"
        },
        "text": {
          "field": "label",
          "edit": {
            "type": "editText"
          }
        }
      }
    }
  ]
}
```

### Writing a card into your app

In `build` mode, the agent checks the spec with `check_spec`, then writes the card into your code. [Building with an agent](https://elicitjs.github.io/agents/mcp/build.md) steps through that loop.

You: Add a question to our onboarding survey where people rank five features.

Agent: I've added it to the survey. Here's the code, and the card it draws:

```javascript
import { Elicit, compile } from "elicitjs";

const chart = Elicit(compile({
  widget: {
    type: "ranking",
    question: "Rank these features by how much you would use them",
    options: ["Offline mode", "Shared lists", "Reminders", "Dark theme", "Export"],
  },
}));
document.querySelector("#feature-rank").append(chart.dom());

// The rows are the answer: save them with the rest of the survey.
chart.on("change", (rows) => survey.save("featureRank", rows));
```

```json
{
  "widget": {
    "type": "ranking",
    "question": "Rank these features by how much you would use them",
    "options": [
      "Offline mode",
      "Shared lists",
      "Reminders",
      "Dark theme",
      "Export"
    ]
  }
}
```
