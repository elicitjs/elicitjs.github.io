# Stacked dots

> Source: https://elicitjs.github.io/marks/dotstack/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`dotStack` draws a **dot histogram**: each row draws one token, and the tokens in one slot stack into a countable column. A `create` edit adds a token to the slot where the reader clicks, and a `remove` edit deletes the clicked token. The answer is the number of tokens in each slot: `data.filter(d => d.bin === b).length`.

## API reference

### `dotStack(options) · dotStackY(options) · dotStackX(options)`

Import `plot` from `elicitjs`. The category axis takes a band or point scale over the discrete slots. `dotStackY` stacks the tokens upward, with the slots on x. `dotStackX` stacks the tokens rightward, with the slots on y. A bare `dotStack` reads the direction from its channels: the slot channel’s axis holds the categories, and the tokens stack along the other axis.

JSON keyword: `plot.dotStack`, `plot.dotStackY`, `plot.dotStackX`

```ts
dotStack({ channels, orientation, size, gap, ghost, label, edits, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `object` | `{}` | One category channel, on a band or point axis. The field’s `domain` lists the slots. Without a declared domain, the slots follow the distinct values in the data. |
| `image` | `string \| (d) => string \| ChannelSpec` |   | The shape's background image: a URL painted inside each shape in place of the fill. Takes `fit`, `position` and `repeat` as channel params, as in CSS. See [Image](https://elicitjs.github.io/marks/image.md#settings). |
| `orientation` | `'vertical' \| 'horizontal'` | `from the channel map` | Sets the direction the tokens stack. `dotStackY` and `dotStackX` fix the direction. Otherwise the direction follows the slot channel you bind, as on `bar` and `waffle`. |
| `size` | `number` | `7` | Sets the token radius in px. Each token takes `2·size + gap` px along the stack, so `size` takes one constant for every token. A field or a function on `size` triggers a warning, and the tokens draw at 7 px. |
| `gap` | `number` | `2` | Sets the gap between stacked tokens, in px, along the stack direction. |
| `ghost` | `boolean` | `true` | Draws a faint open ring at the next free position in each slot, to show where a click drops a token. |
| `label` | `boolean` | `false` | Draws each slot's count past the end of the slot's column. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x / y` | `band \| point` | Encode the slot. The other axis counts the stacked tokens. |

Returns / emits: A **mark** that draws one `circle` per token, plus the ghost rings and the count labels when `ghost` and `label` are on.

## Dropping tokens

With `create({ gesture: "click", channels: ["x"] })`, a click on the plot drops a token into the slot whose centre lies nearest the click. With `remove()`, a click on a token deletes the token. The `count()` constraint caps the total number of tokens.

### Example: Probability tokens dropped into eleven bins

x takes a point scale over eleven bins from 0 to 1, and count({ max: 25 }) caps the budget at 25 tokens.

Try: **Click** the plot to add a token, or **click** a dot to remove the dot.

```javascript
const bins = [
  0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1,
];
const chart = Elicit({
  width: 560,
  height: 260,
  margins: {
    top: 20,
    right: 16,
    bottom: 28,
    left: 16,
  },
  axes: {
    x: {},
    y: false,
  },
  data: [
    { bin: 0.3 },
    { bin: 0.3 },
    { bin: 0.3 },
    { bin: 0.4 },
    { bin: 0.4 },
    { bin: 0.5 },
  ],
  onChange: (d) => console.log("tokens:", d.length),
  schema: {
    bin: {
      type: "categorical",
      domain: bins,
    },
  },
  scales: { x: { type: "point" } },
  constraints: [count({ max: 25 })],
  marks: [
    dotStack({
      channels: { x: { field: "bin" } },
      edits: [
        create({
          gesture: "click",
          channels: ["x"],
        }),
        remove(),
      ],
      label: true,
    }),
  ],
});
mount(chart.dom());
```

### Example: A preview token that follows the pointer until a click commits it

create({ pick: "probe" }) previews the token at the pointer, and a click commits the token.

Try: **Hover** a bin to preview a dot, **click** to commit the dot, or **Alt-click** a dot to remove the dot.

```javascript
const bins = [
  0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1,
];
const chart = Elicit({
  width: 560,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 16,
  },
  axes: {
    x: {},
    y: false,
  },
  data: [],
  schema: {
    bin: {
      type: "categorical",
      domain: bins,
    },
  },
  scales: { x: { type: "point" } },
  constraints: [
    count({
      max: 20,
      strategy: "reject",
    }),
  ],
  marks: [
    dotStack({
      id: "tokens",
      channels: { x: { field: "bin" } },
      edits: [
        // Hovering previews the token, and a click
        // commits the token. `advance: false` keeps the
        // stage, so each click drops another token.
        create({
          pick: "probe",
          channels: ["x"],
          advance: false,
          when: when.noAlt,
        }),
        // `pick: "probe"` raises the interaction plane
        // above the tokens, so a click reaches the
        // plane and no token. `remove` finds the token
        // nearest the click with `pick: "nearest"`.
        remove({
          pick: "nearest",
          when: when.alt,
        }),
      ],
    }),
  ],
});
mount(chart.dom());
const out = document.createElement("div");
out.style.cssText = "font:12px ui-monospace,monospace";
const show = () => {
  out.textContent =
    "committed tokens: " +
    chart.getData().length +
    " / 20";
};
chart.on("change", show);
show();
mount(out);
```

### Example: Columns capped at five tokens by unique

unique({ field: "bin", max: 5 }) rejects a sixth token in any column.

```javascript
const cats = ["A", "B", "C", "D"];
const chart = Elicit({
  width: 420,
  height: 240,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 16,
  },
  axes: {
    x: {},
    y: false,
  },
  data: [{ bin: "A" }, { bin: "B" }, { bin: "B" }],
  schema: {
    bin: {
      type: "categorical",
      domain: cats,
    },
  },
  scales: { x: { type: "band" } },
  constraints: [
    unique({
      field: "bin",
      max: 5,
      strategy: "reject",
    }),
  ],
  marks: [
    dotStack({
      channels: { x: { field: "bin" } },
      edits: [
        create({
          gesture: "click",
          channels: ["x"],
        }),
        remove(),
      ],
      label: true,
    }),
  ],
});
mount(chart.dom());
```

## Orientation

Put the slots on `y`, and the tokens stack rightward. `dotStackY` and `dotStackX` fix the direction. A bare `dotStack` reads the direction from its channels: the slot channel's axis holds the categories, and the tokens stack along the other axis. `orientation: "horizontal" | "vertical"` sets the direction explicitly, as on `bar` and `waffle`.

### Example: Tokens that stack rightward

dotStackX places the slots on y, and each column grows from the left edge.

Try: **Click** a row to add a token, or **click** a token to remove the token.

```javascript
const bins = [
  "never",
  "rarely",
  "sometimes",
  "often",
  "always",
];
const chart = Elicit({
  width: 460,
  height: 260,
  margins: {
    top: 16,
    right: 16,
    bottom: 28,
    left: 84,
  },
  data: [
    { bin: "rarely" },
    { bin: "rarely" },
    { bin: "sometimes" },
    { bin: "sometimes" },
    { bin: "sometimes" },
    { bin: "often" },
  ],
  onChange: (d) => console.log("tokens:", d.length),
  schema: {
    bin: {
      type: "ordinal",
      domain: bins,
    },
  },
  scales: { y: { type: "point" } },
  marks: [
    dotStackX({
      size: 8,
      fill: "#2B5D87",
      // The category is on y, so tokens stack along x.
      channels: { y: { field: "bin" } },
      edits: [
        create({
          gesture: "click",
          channels: ["y"],
        }),
        remove(),
      ],
    }),
  ],
});
mount(chart.dom());
```
