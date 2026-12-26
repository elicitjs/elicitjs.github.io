# Image

> Source: https://elicitjs.github.io/marks/image/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`image()` draws one picture per row at `x` and `y` from its `src` channel, as an `<img>` does. On `bar`, `rect`, `area`, `point`, `ellipse`, `shape`, `waffle` and `dotStack`, the `image` channel sets the shape's background image, which Elicit.js paints inside the shape in place of the fill. Both channels take the CSS settings `fit` and `position` as params, and `image` also takes `repeat`. For a picture behind the whole chart, use [`guides.image`](https://elicitjs.github.io/guides/rules.md#image).

## API reference

### `image(options)`

Import `plot` from `elicitjs`. `image` draws one picture per row, as an `<img>` does, centred at `x` and `y` in a square of side `2 * size`.

JSON keyword: `plot.image`

```ts
image({ src, channels, edits, id }) → Mark
image({ channels: { x, y, src: { field: "photo", fit: "cover", position: "top" } } })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channels` | `Channels` | `{}` | The channel map: `x`, `y`, `src`, `size`, `angle` and the standard style channels. |
| `src` | `string \| (d) => string` |   | The picture’s URL for every row. Sets `channels.src = { value }`. |
| `size` | `number \| ChannelSpec` | `16` | Half the square's side, in px. |
| `stroke, opacity, …` | `style` |   | A stroke outlines the square, and opacity fades the picture. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `x, y` | `linear \| band \| point` | The picture's centre. On an axis without a channel, the picture sits at the centre of the plot. |
| `src` | `raw` | The picture’s URL: a column of URLs (`{ field }`), one URL (`{ value }`) or a function of the row (`{ fn }`). Elicit.js reads the URL as written, without a scale. Takes `fit`, which defaults to `'contain'`, and `position` as params. |
| `angle` | `linear` | The rotation about the centre, in degrees counter-clockwise from east. |

Returns / emits: A **mark** that draws one picture for each row with a URL.

### `image channel (on marks)`

Sets a shape’s background image. `bar`, `rect`, `area`, `point`, `ellipse`, `shape`, `waffle` and `dotStack` paint the picture inside each shape in place of the fill. The settings are params of the channel.

JSON keyword: `mark`

```ts
barY({ image: "photo.jpg", channels })
barY({ channels: { x, y, image: { value: "icon.svg", fit: "contain", position: "bottom", repeat: "repeat-y" } } })
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `string \| (d) => string` |   | The picture’s URL. Sets `channels.image = { value }`. |
| `fit` | `'cover' \| 'contain' \| 'fill' \| 'none' \| 'scale-down'` | `'cover' on image · 'contain' on src` | Sizes the picture in its box, as CSS `object-fit` does. |
| `position` | `string` | `'center'` | Places the picture in its box, as CSS `object-position` does. Takes keywords (`'top'`, `'bottom left'`) and percentages (`'25% 75%'`). |
| `repeat` | `'no-repeat' \| 'repeat' \| 'repeat-x' \| 'repeat-y'` | `'no-repeat'` | Repeats the picture from where `position` puts the picture, as CSS `background-repeat` does. |

## One picture per row

`image()` centres each picture on its row's `x` and `y`, in a square of side `2 * size`. `size` defaults to 16, which draws a 32 px square. Give one URL with the `src` shorthand, or a column of URLs with `channels: { src: { field } }`. A row with no URL draws nothing.

Elicit.js draws each picture as a rect filled with the picture, so a picture takes edits, picks and hover outlines like any other mark. `move()` places a picture.

### Example: Weather icons placed by chance and impact

The src channel reads each row's icon URL from the icon field. move() writes chance and impact as you drag an icon.

Try: **Drag** each icon to how likely and how disruptive you think that day's weather is.

```javascript
const chart = Elicit({
  width: 420,
  height: 300,
  margins: {
    top: 16,
    right: 20,
    bottom: 40,
    left: 48,
  },
  axes: {
    x: { title: "how likely (%)" },
    y: { title: "how disruptive" },
  },
  data: [
    {
      day: "Mon",
      icon: "/images/sun.svg",
      chance: 70,
      impact: 1,
    },
    {
      day: "Tue",
      icon: "/images/cloud.svg",
      chance: 45,
      impact: 3,
    },
    {
      day: "Wed",
      icon: "/images/storm.svg",
      chance: 25,
      impact: 8,
    },
  ],
  schema: {
    day: { type: "categorical" },
    icon: { type: "categorical" },
    chance: {
      type: "quantitative",
      domain: [0, 100],
    },
    impact: {
      type: "quantitative",
      domain: [0, 10],
    },
  },
  marks: [
    image({
      size: 18,
      channels: {
        x: { field: "chance" },
        y: { field: "impact" },
        // `src` reads one URL from each row. `fit` and
        // `position` size and place the picture, as on
        // an <img>.
        src: {
          field: "icon",
          fit: "contain",
        },
      },
      edits: [move({ channels: ["x", "y"] })],
    }),
  ],
});
mount(chart.dom());
```

## Pictures inside marks

Set the `image` channel on a mark that draws a shape, and the picture replaces the shape's fill. The mark keeps its stroke, its edits and its geometry. `fillOpacity` and `opacity` fade the picture. A hover or selection effect that sets `fill` shows the effect's colour in place of the picture.

`repeat` repeats the picture from where `position` puts the picture, as `background-repeat` does. With `fit: 'contain'`, `position: 'bottom'` and `repeat: 'repeat-y'`, each copy of the picture takes the bar's width, and the copies stack up from the bar's base. A taller bar then shows more copies.

### Example: People in a bar

The image channel sets fit: "contain", position: "bottom" and repeat: "repeat-y", so copies of the person icon stack up from the base of each bar. move() on y sets people.

Try: **Drag** a bar up or down. The bar shows more or fewer people.

```javascript
const chart = Elicit({
  width: 380,
  height: 300,
  margins: {
    top: 14,
    right: 14,
    bottom: 26,
    left: 34,
  },
  data: [
    { group: "18–34", people: 40 },
    { group: "35–54", people: 65 },
    { group: "55+", people: 25 },
  ],
  schema: {
    group: {
      type: "categorical",
      domain: ["18–34", "35–54", "55+"],
    },
    people: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  scales: {
    x: {
      type: "band",
      padding: 0.55,
    },
  },
  marks: [
    barY({
      channels: {
        x: { field: "group" },
        y: {
          field: "people",
          edit: move(),
        },
        // As in CSS, each copy of the picture takes the
        // bar's width, and the copies stack up from the
        // bar's base.
        image: {
          value: "/images/person.svg",
          fit: "contain",
          position: "bottom",
          repeat: "repeat-y",
        },
      },
    }),
  ],
});
mount(chart.dom());
```

On a `waffle`, each filled cell shows the picture, and empty cells keep the track colour. With one cell per person, the waffle draws a pictogram.

### Example: A pictogram that you fill

The waffle draws 100 cells, one for each person. edit.waffle.fill() on count sets how many cells are filled.

Try: **Drag** up or down the grid to set how many people out of 100.

```javascript
const chart = Elicit({
  width: 260,
  height: 300,
  margins: {
    top: 16,
    right: 12,
    bottom: 24,
    left: 12,
  },
  data: [{ cat: "of 100 people", value: 30 }],
  schema: {
    cat: {
      type: "categorical",
      domain: ["of 100 people"],
    },
    value: {
      type: "quantitative",
      domain: [0, 100],
    },
  },
  scales: { x: { type: "band" } },
  marks: [
    waffleY({
      multiple: 10,
      channels: {
        x: { field: "cat" },
        count: {
          field: "value",
          edit: edit.waffle.fill(),
        },
        // Each filled cell shows the picture, and empty
        // cells keep the track colour.
        image: {
          value: "/images/person.svg",
          fit: "contain",
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Fit, position and repeat

Set `fit`, `position` and `repeat` as params of the channel, next to its `field` or `value`: `image: { field: 'photo', fit: 'contain', position: 'top' }`. On a mark, the picture's box is the shape's bounding box. On `image()`, the box is the picture's square.

- `fit` sizes the picture, as `object-fit` does. `'cover'` fills the box and crops the overflow. `'contain'` shows the whole picture. `'fill'` stretches the picture to the box. `'none'` keeps the picture's own size. `'scale-down'` takes the smaller size of `'none'` and `'contain'`. `fit` defaults to `'cover'` on `image` and `'contain'` on `src`.
- `position` places the picture in the room left in the box, as `object-position` and `background-position` do. `position` takes keywords (`'center'`, `'top'`, `'bottom left'`) and percentages (`'25% 75%'`), and defaults to `'center'`.
- `repeat` repeats the picture across the box, as `background-repeat` does: `'no-repeat'`, `'repeat'`, `'repeat-x'` or `'repeat-y'`. `repeat` defaults to `'no-repeat'`. Only the `image` channel takes `repeat`, as an `<img>` has no repeat. On `src`, `repeat` logs a warning.

Every `fit` except `'fill'` reads the picture's natural width and height, as the browser reports them. `'none'` and `'scale-down'` draw the picture at that size, and `'cover'` and `'contain'` take the picture's aspect ratio from it. Chrome and Safari report 300 × 150 px for an SVG without `width` and `height` attributes, whatever the SVG's `viewBox`. Give an SVG explicit `width` and `height` attributes.

`arc`, `line`, `text` and the other marks ignore an `image` channel and log a warning.
