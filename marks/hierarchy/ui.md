# Hierarchy UI

> Source: https://elicitjs.github.io/marks/hierarchy/ui/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

The [UI layer](https://elicitjs.github.io/ui.md) fires a hierarchy’s edits from icons and a menu. `ui.actions` draws icons beside a node that fold, open and remove the node. `ui.contextMenu` adds a node, changes a node’s kind and removes a node. Each action fires a named edit from the spec, so the containment rules and undo apply to the action.

## Folding from icons

To fold from your own controls, put `fold: { field }` on the node mark with no edit, so Elicit.js draws no button. Put `edit.hierarchy.fold()` in the mark’s `edits`, with a `name` and with `gesture: "commit"`, a gesture that no pointer makes. `ui.actions` then shows the named edit as icons beside a container, and `chart.control("fold", index).fire()` runs the edit from your code. The fold edit changes only a node that holds others.

```js
edits: [
  edit.hierarchy.fold({
    name: "fold",
    gesture: "commit",
  }),
],
```

On a `composite`, the glyph puts `fold` on its main shape, as the glyph does with `ports`.

### Example: Themes folded from icons of the UI layer

The composite glyph sets fold: { field: "folded" } with no edit, and ui.actions fires the named fold edit from icons.

Try: **Hover** a theme and **click** the theme’s **−** icon to fold the theme, then **click** **+** to open the theme. **Drag** a quote onto a folded theme.

```javascript
const chart = Elicit({
  width: 560,
  height: 340,
  margins: {
    top: 24,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: {
          type: "categorical",
          key: true,
          open: true,
        },
        label: {
          type: "categorical",
          open: true,
        },
        kind: {
          type: "categorical",
          domain: ["theme", "quote"],
        },
        x: {
          type: "quantitative",
          domain: [0, 100],
        },
        y: {
          type: "quantitative",
          domain: [0, 100],
        },
        w: {
          type: "quantitative",
          domain: [0, 600],
          default: 120,
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
          default: 34,
        },
        folded: { type: "boolean" },
      },
      nesting: {
        nesting: true,
        fields: {
          child: { type: "child" },
          parent: { type: "parent" },
        },
      },
    },
  },
  data: {
    nodes: [
      {
        id: "cost",
        label: "Cost",
        kind: "theme",
        x: 25,
        y: 55,
        w: 130,
        h: 80,
        folded: false,
      },
      {
        id: "trust",
        label: "Trust",
        kind: "theme",
        x: 72,
        y: 55,
        w: 130,
        h: 80,
        folded: false,
      },
      {
        id: "q1",
        label: "Too pricey",
        kind: "quote",
        x: 25,
        y: 66,
        w: 100,
        h: 26,
        folded: false,
      },
      {
        id: "q2",
        label: "Hidden fees",
        kind: "quote",
        x: 25,
        y: 48,
        w: 100,
        h: 26,
        folded: false,
      },
      {
        id: "q3",
        label: "Worth it",
        kind: "quote",
        x: 25,
        y: 30,
        w: 100,
        h: 26,
        folded: false,
      },
      {
        id: "q4",
        label: "Who sees it?",
        kind: "quote",
        x: 72,
        y: 62,
        w: 100,
        h: 26,
        folded: false,
      },
      {
        id: "q5",
        label: "Felt safe",
        kind: "quote",
        x: 72,
        y: 44,
        w: 100,
        h: 26,
        folded: false,
      },
    ],
    nesting: [
      { child: "q1", parent: "cost" },
      { child: "q2", parent: "cost" },
      { child: "q3", parent: "cost" },
      { child: "q4", parent: "trust" },
      { child: "q5", parent: "trust" },
    ],
  },
  constraints: [
    constraints.contain({
      parent: (d) => d.kind === "theme",
    }),
  ],
  layout: [
    layout.hierarchy.contain({
      padding: 14,
      fit: true,
    }),
    layout.dodge(),
  ],
  marks: [
    composite({
      id: "topic",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        // `fold` carries no edit, so Elicit.js draws no
        // button. The `ui.actions` icons below fold
        // each theme.
        fold: { field: "folded" },
      },
      parts: [
        rect({
          id: "topic/box",
          cornerRadius: 6,
          stroke: "#46596B",
          edits: [
            move({
              channels: ["x", "y"],
              mode: "relative",
            }),
            edit.hierarchy.nest(),
            // `gesture: "commit"` lets only the UI
            // layer or `chart.control` run the edit, by
            // name.
            edit.hierarchy.fold({
              name: "fold",
              gesture: "commit",
            }),
          ],
          channels: {
            width: {
              field: "w",
              scale: null,
            },
            height: {
              field: "h",
              scale: null,
            },
            fill: {
              fn: (d) =>
                d.kind === "theme"
                  ? "#EDF7F8"
                  : "#EBD6AD",
            },
          },
        }),
        text({
          id: "topic/label",
          fontSize: 11,
          channels: {
            fill: {
              fn: (d) =>
                d.kind === "theme" && !d.folded
                  ? null
                  : "#14283A",
            },
            text: { field: "label" },
            dy: {
              fn: (d) =>
                d.kind === "theme" && !d.folded
                  ? -d.h / 2 - 8
                  : 0,
            },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());

ui.attach(
  chart,
  [
    ui.actions({
      on: { mark: "topic/box" },
      placement: "top-right",
      items: [
        {
          edit: "fold",
          icon: "minus",
          label: "Fold",
          show: (v) => !v.datum.folded,
        },
        {
          edit: "fold",
          icon: "plus",
          label: "Open",
          show: (v) => v.datum.folded,
        },
      ],
    }),
  ],
  { motion: true },
);
```

## A board edited from a menu and icons

In this example, `ui.contextMenu` lists the values of the node mark’s `fill` channel. Right-click empty space to add a node of the chosen kind at that point. Right-click a node to change the node’s kind or remove the node. `ui.actions` puts the fold and remove icons beside a node.

The box and the label are parts of one `composite`, so a right-click on either part targets the node. `constraints.contain` lets only a theme take a drop, so a quote changed into a theme can then hold other quotes. Removing a theme removes the quotes inside the theme, and one undo restores the theme and its quotes.

### Example: Themes and quotes added and changed from a menu

The create, remove and fold edits each take a name and gesture: "commit", so only the UI fires them. The menu sets kind through the fill channel.

Try: **Right-click** empty space to add a theme, then **drag** a quote into the new theme. **Right-click** a quote to change the quote into a theme. **Hover** a theme and **click** the theme’s fold icon.

```javascript
const chart = Elicit({
  width: 560,
  height: 340,
  margins: {
    top: 24,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      nodes: {
        id: {
          type: "categorical",
          key: true,
          open: true,
        },
        label: {
          type: "categorical",
          open: true,
          default: "New",
        },
        kind: {
          type: "categorical",
          domain: ["theme", "quote"],
          default: "quote",
        },
        x: {
          type: "quantitative",
          domain: [0, 100],
        },
        y: {
          type: "quantitative",
          domain: [0, 100],
        },
        w: {
          type: "quantitative",
          domain: [0, 600],
          default: 110,
        },
        h: {
          type: "quantitative",
          domain: [0, 400],
          default: 28,
        },
        folded: { type: "boolean" },
      },
      nesting: {
        nesting: true,
        fields: {
          child: { type: "child" },
          parent: { type: "parent" },
        },
      },
    },
  },
  data: {
    nodes: [
      {
        id: "cost",
        label: "Cost",
        kind: "theme",
        x: 26,
        y: 55,
        w: 130,
        h: 80,
        folded: false,
      },
      {
        id: "q1",
        label: "Too pricey",
        kind: "quote",
        x: 26,
        y: 60,
        w: 110,
        h: 28,
        folded: false,
      },
      {
        id: "q2",
        label: "Hidden fees",
        kind: "quote",
        x: 26,
        y: 40,
        w: 110,
        h: 28,
        folded: false,
      },
      {
        id: "q3",
        label: "Felt safe",
        kind: "quote",
        x: 70,
        y: 70,
        w: 110,
        h: 28,
        folded: false,
      },
      {
        id: "q4",
        label: "Who sees it?",
        kind: "quote",
        x: 74,
        y: 40,
        w: 110,
        h: 28,
        folded: false,
      },
    ],
    nesting: [
      { child: "q1", parent: "cost" },
      { child: "q2", parent: "cost" },
    ],
  },
  constraints: [
    constraints.contain({
      parent: (d) => d.kind === "theme",
    }),
  ],
  layout: [
    layout.hierarchy.contain({
      padding: {
        top: 28,
        right: 12,
        bottom: 12,
        left: 12,
      },
      fit: true,
    }),
    layout.dodge(),
  ],
  marks: [
    // The box and the label are parts of one glyph, so
    // a right-click on either part targets the node.
    composite({
      id: "card",
      channels: {
        x: { field: "x" },
        y: { field: "y" },
        fold: { field: "folded" },
      },
      parts: [
        rect({
          id: "card/box",
          cornerRadius: 6,
          stroke: "#46596B",
          edits: [
            move({
              channels: ["x", "y"],
              mode: "relative",
            }),
            edit.hierarchy.nest(),
            // No pointer makes the `commit` gesture, so
            // only the UI fires these three edits.
            create({
              name: "add",
              gesture: "commit",
            }),
            remove({
              name: "delete",
              gesture: "commit",
            }),
            edit.hierarchy.fold({
              name: "fold",
              gesture: "commit",
            }),
          ],
          channels: {
            width: {
              field: "w",
              scale: null,
            },
            height: {
              field: "h",
              scale: null,
            },
            fill: {
              field: "kind",
              scale: { range: ["#EDF7F8", "#EBD6AD"] },
            },
          },
        }),
        text({
          id: "card/label",
          fontSize: 11,
          fill: "#14283A",
          channels: {
            text: { field: "label" },
            dy: {
              fn: (d) =>
                d.kind === "theme" && !d.folded
                  ? -d.h / 2 + 14
                  : 0,
            },
          },
        }),
      ],
    }),
  ],
});
mount(chart.dom());

ui.attach(
  chart,
  [
    ui.contextMenu({
      items: [
        // On empty space, this entry adds a theme or a
        // quote at the point.
        {
          edit: "add",
          channel: "fill",
          mark: "card/box",
          label: "Add a",
        },
        // On a node, the menu lists the node's kind,
        // then Remove.
        {
          channel: "fill",
          mark: "card/box",
          label: "Kind",
        },
        { separator: true },
        { edit: "delete" },
      ],
    }),
    ui.actions({
      on: { mark: "card/box" },
      placement: "top-right",
      items: [
        {
          edit: "fold",
          icon: "minus",
          label: "Fold",
          show: (v) =>
            v.datum.kind === "theme" && !v.datum.folded,
        },
        {
          edit: "fold",
          icon: "plus",
          label: "Open",
          show: (v) => v.datum.folded,
        },
        {
          edit: "delete",
          icon: "trash",
          label: "Remove",
        },
      ],
    }),
  ],
  { motion: true },
);
```

## What the spec declares

Each action requires one named edit. When an item’s `edit` names no edit in the spec, Elicit.js logs a warning and leaves the item out.

| Action | Edit | Where the edit goes | | --- | --- | --- | | Fold and open icons | `edit.hierarchy.fold({ name, gesture: "commit" })` | the node mark, with `fold: { field }` | | Add a node | `create({ name })` | the node mark | | Remove a node | `remove({ name })` | the node mark | | Change a node’s kind | none | a categorical `fill` on the node mark. The menu entry names the mark with `mark`. | | Drag into a container | `edit.hierarchy.nest()` | the node mark, beside `move` |

`gesture: "commit"` on `create` and `remove` leaves both edits to the UI, so a plain click on the board adds no node and removes no node.
