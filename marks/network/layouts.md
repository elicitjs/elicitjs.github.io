# Network layouts

> Source: https://elicitjs.github.io/marks/network/layouts/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

A `layout.network.*` layout places a network’s nodes from the links between them. Declare a layout in the spec’s `layout` array. Eight layouts draw ranks, trees, spreads, and four kinds of drawing found by search. `place` sets whether a layout moves only new rows or every row.

## API reference

### `layout.network.*`

Place nodes from the links between them. Each layout places the nodes that one links table joins. Every layout but `tree` takes the dataset’s only links table. `tree` takes the links table declared `tree: true` or `nesting: true`. Name the table with `table` when several tables fit.

JSON keyword: `layout.network.layered`, `layout.network.flow`, `layout.network.untangled`, `layout.network.compact`, `layout.network.hub`, `layout.network.readable`, `layout.network.tree`, `layout.network.force`

```ts
layout.network.layered({ direction?, gap?, rankGap?, place?, where?, table? }) → Layout
layout.network.flow({ direction?, gap?, rankGap?, place?, where?, table? }) → Layout
layout.network.untangled({ direction?, gap?, rankGap?, place?, where?, table? }) → Layout
layout.network.compact({ direction?, gap?, rankGap?, place?, where?, table? }) → Layout
layout.network.hub({ gap?, place?, where?, table? }) → Layout
layout.network.readable({ direction?, gap?, rankGap?, place?, where?, table? }) → Layout
layout.network.tree({ direction?, gap?, rankGap?, place?, where?, table? }) → Layout
layout.network.force({ length?, gap?, place?, where?, table? }) → Layout
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `direction` | `'down' \| 'right' \| 'up' \| 'left' (tree also 'radial')` | `'down'` | Sets the way links run, or the way the tree grows from its root in `tree`. `untangled` and `compact` run a link another way to save a crossing or room. |
| `gap` | `number` | `24 (layered), 12 (tree), 8 (force), 40 (the others)` | Sets the space in px between neighbouring boxes. |
| `rankGap` | `number` | `48 (layered), 40 (tree), 56 (the others)` | Sets the space in px between ranks or depths. In `layered`, a gap that link labels cross grows to fit the largest of those labels, plus room on each side. In the layouts found by search, a gap also grows with the number of links that turn in the gap. |
| `force.length` | `number` | `100` | Sets the distance in px between the centres of two linked nodes. |
| `place` | `'new' \| 'all'` | `'new'` | `"new"` positions only rows with no position. `"all"` redraws every row when the nodes or links change. The layouts found by search redraw only when the new drawing is clearly better. Locked rows keep their places under both settings. |
| `where` | `(d, i, rows) => boolean` | `every node (the top-level rows in a chart that draws containers)` | Picks the nodes that the layout places. The other nodes stay where they are. In a chart that draws containers, a link from a row inside a placed container counts as a link from the container. |
| `table` | `string` | `the only table that fits` | Names the links table that the layout follows. `tree` draws a tree from any links table you name, and leaves out the links that break the tree. |

## Network layouts

Each `layout.network.*` layout places the nodes that one links table joins. Every layout but `tree` takes the dataset's only links table. `tree` takes the links table declared `tree: true` or `nesting: true`. When several tables fit, name one with `table`. When no table fits, the layout logs a warning and places nothing. `where` picks the nodes that the layout places.

| Layout | The drawing | Use for | | --- | --- | --- | | `layered` | Puts the nodes in ranks and runs every link one way. | Flowcharts, and networks of any size | | `tree` | Centres each parent on its children. | Trees and mind maps | | `force` | Spreads the nodes by how many links lie between them. | Concept maps that must stay inside the plot | | [`flow`](#flow) | Runs every link one way, with fewer crossings than `layered`. | Causal maps, plans and processes | | [`untangled`](#untangled) | Crosses the fewest links. | Networks with many links | | [`compact`](#compact) | Takes the least room. | Small charts | | [`hub`](#hub) | Puts the node with the most links in the middle. | Networks around one idea or person | | [`readable`](#readable) | Draws the four above and keeps the drawing that reads best. | Networks whose shape you don’t know in advance |

- `layout.network.layered({ direction, gap, rankGap, place, where, table })` places nodes in ranks, for flowcharts and causal maps. Every link runs in one `direction`: `"down"`, `"right"`, `"up"` or `"left"`. Elicit.js orders the nodes in each rank to cut crossings. Each node lines up with a node that it links to wherever no other link is in the way, so a chain runs straight down. A link already drawn straight stays straight, so the yes branches of a flowchart, drawn as one line, stay one line. One link in each cycle points back against `direction`, because a cycle cannot run one way.
- `layout.network.tree({ direction, gap, rankGap, place, where, table })` places nodes as a tidy tree, for trees and mind maps. Each parent sits centred on its children, and siblings keep the order in which the drawing shows them. Siblings with no position yet keep the order of their rows. `direction: "radial"` puts the root in the middle and places each depth on a ring. The root is the node that no link points to. Name any links table with `table` to draw a tree from that table. Elicit.js leaves out of the layout every link that makes a cycle or gives a node a second parent, and logs a warning.
- `layout.network.force({ length, gap, place, where, table })` spreads the nodes of a concept map. Linked nodes sit about `length` px apart, and `length` defaults to `100`. Other pairs of nodes sit farther apart the more links lie between them. Elicit.js draws each group of linked nodes on its own, and packs the groups round the middle of the plot, biggest first, `gap` px apart. The same rows always give the same drawing, and a settled drawing stays in place when the layout runs again. Nodes stay inside the plot. When the plot is too small for `length`, the links come out shorter and Elicit.js logs a warning.

`flow`, `untangled`, `compact`, `hub` and `readable` find their drawings by search. See [Layouts found by search](#search).

A layout runs when an edit commits: on release after a drag, or when you finish typing. While you type a node’s name, the node grows in place, and the other nodes keep their places until you commit the name.

`gap` sets the space in px between neighbouring boxes, and `rankGap` sets the space between ranks or depths. When a `link` mark draws labels on the links, `layered` widens each gap between two ranks to fit the largest label that crosses the gap, plus a little room on each side. `layered` also keeps labels that sit side by side apart. The layouts found by search leave room for the label of a link between two nodes that sit next to each other. `force` draws a labelled link longer than `length` when the label needs more room between the two boxes. A link without a label keeps the spacing that `rankGap` and `length` set.

In a chart that draws containers, a layout places whole containers. A link from a row inside a container counts as a link from the nearest row that the layout places. With no `where`, the layout places the top-level rows, so links between the fields of two tables place the two tables. A placed container moves its contents with it. See [Lists inside nodes](https://elicitjs.github.io/marks/hierarchy/arrange.md#lists).

### Example: A causal map laid out in ranks

layout.network.layered places the factors, which have no position, and curve: "orthogonal" runs each link at right angles between the ranks. The cycle through Supply has one link that points back up.

Try: **Drag** a factor anywhere, and the factor stays where you drop it. **Drag** from a port to another factor to add a cause.

```javascript
const chart = Elicit({
  width: 560,
  height: 440,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      factors: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
            type: "categorical",
            open: true,
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
        },
      },
      causes: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // No row has a position, so the layout places every
  // row.
  data: {
    factors: [
      { id: "rates", label: "Interest rates" },
      { id: "mort", label: "Mortgage cost" },
      { id: "wages", label: "Wages" },
      { id: "migr", label: "Migration" },
      { id: "demand", label: "Demand" },
      { id: "rents", label: "Rents" },
      { id: "price", label: "House prices" },
      { id: "build", label: "Construction" },
      { id: "supply", label: "Supply" },
    ],
    causes: [
      { source: "rates", target: "mort" },
      { source: "mort", target: "demand" },
      { source: "wages", target: "demand" },
      { source: "migr", target: "demand" },
      { source: "migr", target: "rents" },
      { source: "demand", target: "price" },
      { source: "rents", target: "price" },
      { source: "price", target: "build" },
      { source: "build", target: "supply" },
      { source: "supply", target: "price" },
    ],
  },
  layout: [
    layout.network.layered({
      direction: "down",
      gap: 20,
      rankGap: 28,
    }),
  ],
  marks: [
    link({
      arrow: true,
      curve: "orthogonal",
      motion: true,
      stroke: "#7D8B99",
    }),
    sticker({
      fill: "#ECF3F9",
      stroke: "#1D4467",
      cornerRadius: 8,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

### Example: A mind map as a tidy tree

layout.network.tree({ direction: "right", place: "all" }) redraws the tree on every change.

Try: **Drag** Hiking below Museums and let go, and Hiking and Museums swap places.

```javascript
const chart = Elicit({
  width: 560,
  height: 440,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      ideas: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
            type: "categorical",
            open: true,
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
        },
      },
      // `tree: true` declares that each idea has one
      // parent, so `layout.network.tree` takes this
      // table.
      branches: {
        tree: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  data: {
    ideas: [
      { id: "trip", label: "Trip", x: 50, y: 50 },
      { id: "travel", label: "Travel", x: 20, y: 80 },
      { id: "stay", label: "Stay", x: 80, y: 85 },
      { id: "budget", label: "Budget", x: 85, y: 20 },
      { id: "acts", label: "Activities", x: 25, y: 20 },
      { id: "flights", label: "Flights", x: 45, y: 90 },
      { id: "train", label: "Train", x: 8, y: 55 },
      { id: "hotel", label: "Hotel", x: 95, y: 55 },
      { id: "friends", label: "Friends", x: 70, y: 65 },
      { id: "hike", label: "Hiking", x: 50, y: 15 },
      { id: "museum", label: "Museums", x: 8, y: 8 },
      { id: "cap", label: "Daily cap", x: 68, y: 35 },
    ],
    branches: [
      { source: "trip", target: "travel" },
      { source: "trip", target: "stay" },
      { source: "trip", target: "acts" },
      { source: "trip", target: "budget" },
      { source: "travel", target: "flights" },
      { source: "travel", target: "train" },
      { source: "stay", target: "hotel" },
      { source: "stay", target: "friends" },
      { source: "acts", target: "hike" },
      { source: "acts", target: "museum" },
      { source: "budget", target: "cap" },
    ],
  },
  layout: [
    layout.network.tree({
      direction: "right",
      gap: 8,
      place: "all",
    }),
  ],
  marks: [
    link({ stroke: "#7D8B99" }),
    sticker({
      fill: "#F3F0FA",
      stroke: "#4B3D78",
      cornerRadius: 8,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Layouts found by search

`layered` puts every node in a rank before it orders the ranks, so some links cross in any order. Two causes that both lead to the same two effects are the smallest case. `flow`, `untangled`, `compact` and `hub` can put a node in any column and row, so one cause can sit between the two effects.

Each of the four layouts tries up to several thousand drawings of the network. Elicit.js scores each drawing by its crossings, its turns, the length of its links, the room it takes and the direction its links run. The four layouts weigh those five measures differently, so each layout keeps a different kind of drawing. The same nodes and links always give the same drawing.

The method is simulated annealing, which [Kirkpatrick, Gelatt and Vecchi (1983)](https://doi.org/10.1126/science.220.4598.671) introduced and [Davidson and Harel (1996)](https://doi.org/10.1145/234535.234538) applied to drawing networks. Elicit.js places the nodes on a grid and draws the links at right angles, where Davidson and Harel draw straight links between freely placed nodes. The sections below cite the work behind the aim of each layout. The weights are Elicit.js’s own, tuned by eye.

The page waits while a search runs. One search takes about 0.1 seconds for 12 nodes, 0.5 seconds for 30 nodes and 1 second for 60 nodes on a laptop. Larger networks also take about a second, because Elicit.js tries fewer drawings of a larger network, so more crossings stay. `layered` places 300 nodes in about 50 ms, so use `layered` for a large network.

`gap` sets the space in px between neighbours across `direction` and defaults to `40`. `rankGap` sets the space between neighbours along `direction` and defaults to `56`. Elicit.js widens a gap when several links turn in the gap.

## Flow: every link runs one way

`layout.network.flow({ direction, gap, rankGap, place, where, table })` runs every link in `direction`, so the drawing reads from start to end. One link in each cycle runs back. `flow` crosses two links rather than run one link back. The drawing is often longer than a drawing by the other layouts.

The aim comes from layered drawing, which [Sugiyama, Tagawa and Toda (1981)](https://doi.org/10.1109/TSMC.1981.4308636) introduced for hierarchies and which `layered` follows. `flow` keeps the one direction and drops the fixed ranks.

### Example: Causes of health with every link running down

layout.network.flow({ direction: "down" }) places the eight factors, which have no position.

Try: **Drag** a factor anywhere, and the factor stays where you drop it. **Drag** from a port to another factor to add a cause.

```javascript
const chart = Elicit({
  width: 480,
  height: 480,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      factors: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
            type: "categorical",
            open: true,
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
        },
      },
      causes: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // No row has a position, so the layout places every
  // row.
  data: {
    factors: [
      { id: "poverty", label: "Poverty" },
      { id: "work", label: "Work" },
      { id: "stress", label: "Stress" },
      { id: "diet", label: "Diet" },
      { id: "sleep", label: "Sleep" },
      { id: "income", label: "Income" },
      { id: "weight", label: "Weight" },
      { id: "health", label: "Health" },
    ],
    causes: [
      { source: "poverty", target: "stress" },
      { source: "poverty", target: "diet" },
      { source: "work", target: "stress" },
      { source: "work", target: "sleep" },
      { source: "work", target: "income" },
      { source: "income", target: "diet" },
      { source: "stress", target: "sleep" },
      { source: "stress", target: "health" },
      { source: "sleep", target: "health" },
      { source: "diet", target: "weight" },
      { source: "diet", target: "health" },
      { source: "weight", target: "health" },
    ],
  },
  layout: [
    layout.network.flow({
      direction: "down",
      gap: 20,
      rankGap: 28,
    }),
  ],
  marks: [
    link({
      arrow: true,
      curve: "orthogonal",
      motion: true,
      stroke: "#7D8B99",
    }),
    sticker({
      fill: "#ECF3F9",
      stroke: "#1D4467",
      cornerRadius: 8,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Untangled: the fewest crossings

`layout.network.untangled({ direction, gap, rankGap, place, where, table })` gives crossings the most weight. A link runs against `direction` when that saves a crossing.

[Purchase (1997)](https://doi.org/10.1007/3-540-63938-1_67) compared five properties of network drawings, and crossings made the drawings hardest to read by far. [Garey and Johnson (1983)](https://doi.org/10.1137/0604033) proved that finding the fewest possible crossings is NP-complete, so no fast exact method is known. `untangled` searches for a drawing with few crossings, and a drawing with fewer can exist.

### Example: Who asks whom for advice, drawn with no crossings

layout.network.untangled() places the nine people so that none of the thirteen links cross. Some of the links run against direction.

Try: **Drag** from a port to another person to add a link.

```javascript
const chart = Elicit({
  width: 480,
  height: 320,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      people: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
            type: "categorical",
            open: true,
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
        },
      },
      advice: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // No row has a position, so the layout places every
  // row.
  data: {
    people: [
      { id: "ana", label: "Ana" },
      { id: "ben", label: "Ben" },
      { id: "chloe", label: "Chloe" },
      { id: "dev", label: "Dev" },
      { id: "eli", label: "Eli" },
      { id: "fay", label: "Fay" },
      { id: "gus", label: "Gus" },
      { id: "hana", label: "Hana" },
      { id: "ivo", label: "Ivo" },
    ],
    advice: [
      { source: "ana", target: "ivo" },
      { source: "dev", target: "ivo" },
      { source: "hana", target: "fay" },
      { source: "gus", target: "chloe" },
      { source: "ben", target: "ivo" },
      { source: "ana", target: "ben" },
      { source: "eli", target: "ana" },
      { source: "eli", target: "dev" },
      { source: "ben", target: "gus" },
      { source: "ben", target: "fay" },
      { source: "eli", target: "ivo" },
      { source: "fay", target: "ana" },
      { source: "dev", target: "fay" },
    ],
  },
  layout: [
    layout.network.untangled({
      direction: "right",
      gap: 20,
      rankGap: 30,
    }),
  ],
  marks: [
    link({
      arrow: true,
      curve: "orthogonal",
      motion: true,
      stroke: "#7D8B99",
    }),
    sticker({
      fill: "#ECF3F9",
      stroke: "#1D4467",
      cornerRadius: 8,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Compact: the least room

`layout.network.compact({ direction, gap, rankGap, place, where, table })` gives the width and height of the drawing the most weight. Links run in any direction, and a link may cross another when the crossing saves room. On a few networks another layout still finds a smaller drawing, because each search tries only some of the possible drawings.

[Freivalds and Glagolevs (2014)](https://doi.org/10.1007/978-3-319-09174-7_22) draw compact networks in a similar way: nodes on a grid, links at right angles, and a search that moves and swaps nodes. Their method makes the links as short as possible, and `compact` also scores the size of the whole drawing.

### Example: Causes of health in a small chart

layout.network.compact({ gap: 16, rankGap: 20 }) places the same factors and links as the flow example in a chart 400 px wide.

Try: **Drag** a factor anywhere, and the factor stays where you drop it.

```javascript
const chart = Elicit({
  width: 400,
  height: 320,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      factors: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
            type: "categorical",
            open: true,
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
        },
      },
      causes: {
        role: "links",
        directed: true,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // No row has a position, so the layout places every
  // row.
  data: {
    factors: [
      { id: "poverty", label: "Poverty" },
      { id: "work", label: "Work" },
      { id: "stress", label: "Stress" },
      { id: "diet", label: "Diet" },
      { id: "sleep", label: "Sleep" },
      { id: "income", label: "Income" },
      { id: "weight", label: "Weight" },
      { id: "health", label: "Health" },
    ],
    causes: [
      { source: "poverty", target: "stress" },
      { source: "poverty", target: "diet" },
      { source: "work", target: "stress" },
      { source: "work", target: "sleep" },
      { source: "work", target: "income" },
      { source: "income", target: "diet" },
      { source: "stress", target: "sleep" },
      { source: "stress", target: "health" },
      { source: "sleep", target: "health" },
      { source: "diet", target: "weight" },
      { source: "diet", target: "health" },
      { source: "weight", target: "health" },
    ],
  },
  layout: [
    layout.network.compact({
      gap: 16,
      rankGap: 20,
    }),
  ],
  marks: [
    link({
      arrow: true,
      curve: "orthogonal",
      motion: true,
      stroke: "#7D8B99",
    }),
    sticker({
      fill: "#ECF3F9",
      stroke: "#1D4467",
      cornerRadius: 8,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Hub: the busiest node in the middle

`layout.network.hub({ gap, place, where, table })` puts the node with the most links in or near the middle, and draws short links, so the nodes linked to the middle node sit close around it. When two nodes have the same number of links, the node of the earlier row goes in the middle. `hub` has no `direction` and no `rankGap`, because links leave the middle node on every side. `gap` sets the space both ways.

[Brandes, Kenis and Wagner (2003)](https://doi.org/10.1109/TVCG.2003.1196010) draw the most central actors of a policy network closest to the centre of the drawing. `hub` takes one node, counts the links of the node as its centrality, and leaves the other nodes to the search.

### Example: Ideas tied to sleep, with Sleep in the middle

layout.network.hub({ gap: 28 }) finds Sleep, the idea with the most links, and draws the other nine ideas around Sleep.

Try: **Drag** from a port to another idea to tie the two ideas together.

```javascript
const chart = Elicit({
  width: 480,
  height: 420,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      ideas: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
            type: "categorical",
            open: true,
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
        },
      },
      ties: {
        role: "links",
        directed: false,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // No row has a position, so the layout places every
  // row.
  data: {
    ideas: [
      { id: "stress", label: "Stress" },
      { id: "caffeine", label: "Caffeine" },
      { id: "screens", label: "Screens" },
      { id: "sleep", label: "Sleep" },
      { id: "exercise", label: "Exercise" },
      { id: "mood", label: "Mood" },
      { id: "noise", label: "Noise" },
      { id: "naps", label: "Naps" },
      { id: "work", label: "Work" },
      { id: "light", label: "Light" },
    ],
    ties: [
      { source: "sleep", target: "stress" },
      { source: "sleep", target: "caffeine" },
      { source: "sleep", target: "screens" },
      { source: "sleep", target: "exercise" },
      { source: "sleep", target: "mood" },
      { source: "sleep", target: "noise" },
      { source: "sleep", target: "naps" },
      { source: "stress", target: "mood" },
      { source: "stress", target: "work" },
      { source: "exercise", target: "mood" },
      { source: "caffeine", target: "work" },
      { source: "screens", target: "light" },
      { source: "light", target: "sleep" },
    ],
  },
  layout: [layout.network.hub({ gap: 28 })],
  marks: [
    link({
      curve: "orthogonal",
      motion: true,
      stroke: "#7D8B99",
    }),
    sticker({
      fill: "#ECF3F9",
      stroke: "#1D4467",
      cornerRadius: 8,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
        ports: {
          value: true,
          edit: edit.network.connect(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Readable: trying all four

`layout.network.readable({ direction, gap, rankGap, place, where, table })` draws the network with `flow`, `untangled`, `compact` and `hub`, scores the four drawings by one measure, and keeps the best drawing. The measure works in this order of weight:

1. A drawing that fits the plot beats a drawing that does not fit, unless the drawing that fits is far more tangled.
2. Each crossing costs more than any other fault of a link. The order follows Purchase (1997): crossings first, then turns.
3. When the links table declares `directed: true`, each link that runs against `direction` costs about a third of a crossing.
4. Turns, long links and room cost the least.

The result is the same drawing that the chosen layout gives on its own. `readable` runs four searches, so the page waits about four times as long: 0.3 seconds for 12 nodes, 0.8 seconds for 20 nodes and 2 seconds for 30 nodes. For a network of more than about 20 nodes, or to keep one kind of drawing when the data changes, declare `flow`, `untangled`, `compact` or `hub`.

### Example: One causal map drawn by each of the five layouts

Each button draws the same eight factors and twelve links with another layout. readable draws the map with the other four and keeps one of the four drawings.

Try: **Click** each button. **readable** keeps the drawing by **untangled**, in which no links cross. **flow** runs every link down, and one pair of links crosses. **hub** puts Stress in the middle.

```javascript
const draw = (name) =>
  Elicit({
    width: 470,
    height: 460,
    margins: {
      top: 16,
      right: 16,
      bottom: 16,
      left: 16,
    },
    axes: false,
    schema: {
      structure: "network",
      tables: {
        factors: {
          role: "nodes",
          fields: {
            id: {
              type: "categorical",
              key: true,
              open: true,
            },
            label: {
              type: "categorical",
              open: true,
            },
            x: {
              type: "quantitative",
              domain: [0, 100],
            },
            y: {
              type: "quantitative",
              domain: [0, 100],
            },
          },
        },
        causes: {
          role: "links",
          directed: true,
          fields: {
            source: { type: "source" },
            target: { type: "target" },
          },
        },
      },
    },
    data: {
      factors: [
        { id: "poverty", label: "Poverty" },
        { id: "stress", label: "Stress" },
        { id: "work", label: "Work" },
        { id: "sleep", label: "Sleep" },
        { id: "income", label: "Income" },
        { id: "health", label: "Health" },
        { id: "diet", label: "Diet" },
        { id: "housing", label: "Housing" },
      ],
      causes: [
        { source: "poverty", target: "stress" },
        { source: "work", target: "stress" },
        { source: "work", target: "sleep" },
        { source: "work", target: "income" },
        { source: "stress", target: "sleep" },
        { source: "sleep", target: "health" },
        { source: "diet", target: "health" },
        { source: "income", target: "stress" },
        { source: "housing", target: "stress" },
        { source: "housing", target: "sleep" },
        { source: "poverty", target: "housing" },
        { source: "income", target: "health" },
      ],
    },
    layout: [
      // `hub` has no direction and takes one gap.
      layout.network[name](
        name === "hub"
          ? { gap: 20 }
          : {
              direction: "down",
              gap: 16,
              rankGap: 24,
            },
      ),
    ],
    marks: [
      link({
        arrow: true,
        curve: "orthogonal",
        stroke: "#7D8B99",
      }),
      sticker({
        fill: "#ECF3F9",
        stroke: "#1D4467",
        cornerRadius: 8,
        channels: {
          x: { field: "x" },
          y: { field: "y" },
          text: { field: "label" },
        },
      }),
    ],
  });

const stage = document.createElement("div");
const buttons = document.createElement("div");
buttons.style.cssText =
  "display:flex;flex-wrap:wrap;gap:6px;margin-top:8px";
mount(stage);
mount(buttons);

// Each button draws the same rows in a new chart with
// another layout.
let chart;
const show = (name) => {
  chart?.destroy();
  chart = draw(name);
  stage.replaceChildren(chart.dom());
  for (const b of buttons.children) {
    const on = b.textContent === name;
    b.setAttribute("aria-pressed", String(on));
    b.style.fontWeight = on ? "700" : "400";
  }
};
for (const name of [
  "readable",
  "flow",
  "untangled",
  "compact",
  "hub",
]) {
  const b = document.createElement("button");
  b.textContent = name;
  b.style.cssText =
    "padding:4px 10px;font:12px system-ui;cursor:pointer";
  b.onclick = () => show(name);
  buttons.append(b);
}
show("readable");
```

## Placing new rows or every row

`place` sets which rows a network layout moves.

- `place: "new"`, the default, positions only rows that have no `x` or `y` value yet: rows in the seed data, rows from a `setData` call, or rows added from outside the chart. Every row that has a position keeps the position, so Elicit.js never redraws a participant’s arrangement. In every layout but `force`, Elicit.js compares the free spots inside the plot by link crossings first, then by turns and length, and puts each new row in the best spot. The layouts found by search compare the spots by their own weights, and run no search for a new row, so a new row takes a few milliseconds. A new row stands after the rows that link to it, unless the links would cross more there. A new row with no links goes beside the placed rows. When the plot has no free spot, a new row keeps the offset that a full drawing gives it from the placed row nearest to it by links, and may overlap another row.
- `place: "all"` redraws every row whenever the nodes or links change. The layout starts from the current drawing, so a dragged node changes the node’s rank order, sibling order or starting point instead of springing back. The layouts found by search keep the current drawing unless the search finds a clearly better drawing, and search again only when a node’s size, a link or a link’s label changes. A dropped node stays where you drop the node while the links read about as well as before. In `flow`, dropping a node before a node that leads to the dropped node lays every row out again.

Locked rows keep their places under both settings.

### Example: New concepts placed around the ones already drawn

layout.network.force({ length: 80 }) places the seven concepts that have no position. The three placed concepts stay where they are.

Try: **Drag** any concept, and the other concepts keep their places.

```javascript
const chart = Elicit({
  width: 560,
  height: 360,
  margins: {
    top: 16,
    right: 16,
    bottom: 16,
    left: 16,
  },
  axes: false,
  schema: {
    structure: "network",
    tables: {
      concepts: {
        role: "nodes",
        fields: {
          id: {
            type: "categorical",
            key: true,
            open: true,
          },
          label: {
            type: "categorical",
            open: true,
          },
          x: {
            type: "quantitative",
            domain: [0, 100],
          },
          y: {
            type: "quantitative",
            domain: [0, 100],
          },
        },
      },
      relations: {
        role: "links",
        directed: false,
        fields: {
          source: { type: "source" },
          target: { type: "target" },
        },
      },
    },
  },
  // Three concepts have a position. The other seven
  // have none, so the layout places them.
  data: {
    concepts: [
      { id: "co2", label: "CO₂", x: 50, y: 55 },
      {
        id: "temp",
        label: "Temperature",
        x: 75,
        y: 55,
      },
      { id: "emis", label: "Emissions", x: 25, y: 55 },
      { id: "energy", label: "Energy" },
      { id: "coal", label: "Coal" },
      { id: "solar", label: "Solar" },
      { id: "forest", label: "Forests" },
      { id: "ice", label: "Ice melt" },
      { id: "sea", label: "Sea level" },
      { id: "ocean", label: "Oceans" },
    ],
    relations: [
      { source: "energy", target: "coal" },
      { source: "energy", target: "solar" },
      { source: "coal", target: "emis" },
      { source: "emis", target: "co2" },
      { source: "forest", target: "co2" },
      { source: "co2", target: "temp" },
      { source: "temp", target: "ice" },
      { source: "ice", target: "sea" },
      { source: "temp", target: "ocean" },
      { source: "ocean", target: "co2" },
    ],
  },
  layout: [layout.network.force({ length: 80 })],
  marks: [
    link({ stroke: "#7D8B99" }),
    sticker({
      fill: "#EDF7F1",
      stroke: "#22573A",
      cornerRadius: 8,
      channels: {
        x: {
          field: "x",
          edit: move({
            channels: ["x", "y"],
            mode: "relative",
          }),
        },
        y: { field: "y" },
        text: { field: "label" },
      },
    }),
  ],
});
mount(chart.dom());
```

## Layouts and link shapes together

A layout places the nodes, and the `link` mark’s `curve` draws the links between the nodes. `sourceSide` and `targetSide` pin where a link leaves and arrives, so the link’s ends follow the layout’s direction. Ends that share a side of a node spread `gap` px apart. An `"orthogonal"` link routes around the nodes in its way. Every other curve takes its shape from its two ends alone, so a long link in a layered drawing can pass close to the nodes that the link skips.
