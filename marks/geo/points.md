# Points and labels

> Source: https://elicitjs.github.io/marks/geo/points/ · Elicit.js 0.7.0-alpha.2
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`geoPoint` draws a dot, and `geoText` draws a label, at each row’s `lon` and `lat`. `edit.geo.move()` drags a dot or a label, `edit.geo.create()` adds a row where you click, and `editText()` retypes a label.

## API reference

### `geoPoint / geoText`

Import `plot` from `elicitjs`. `geoPoint` draws a dot, and `geoText` draws a label, at each row’s `lon` and `lat`. `geoText` draws a `text` mark that the projection places, so `editText`, `cycle` and `rotate` apply to `geoText` unchanged.

JSON keyword: `plot.geoPoint`, `plot.geoText`

```ts
geoPoint({ channels: { lon, lat, size, fill }, edits }) → Mark
geoText({ channels: { lon, lat, text }, dx, dy, format }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `format` | `string \| fn` | `String` | Formats the `text` channel’s value for display on `geoText`. The row keeps the unformatted value. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `lon / lat` | `quantitative` | The position in degrees. geoPoint draws a dot at each row's position, and geoText anchors a label there. geoLine joins the rows into one path, and geoPolygon joins the rows into one closed region. |
| `text` | `string` | The label’s text on geoText, drawn without a scale. `editText()` retypes the text. |
| `fontSize / textAnchor / lineAnchor / angle` | `literal` | Set the glyphs of geoText, as on the `text` mark. |
| `dx / dy` | `px` | Offsets the label from the anchor in px on geoText. A drag still writes the anchor's lon and lat. |
| `fill / stroke / size` | `style` | Style channels on ordinary scales. The projection places only lon and lat. |

Returns / emits: Marks that draw circle and text nodes at projected pixel positions.

### `edit.geo.move() · edit.geo.create()`

Edits with `scope: "geo"`. The edits convert the pointer through the chart’s projection and write `lon` and `lat`. A declared domain on `lon` or `lat` limits where the edits write. Delete a pin with `remove`.

JSON keyword: `edit.geo.move`, `edit.geo.create`

```ts
edit.geo.move() — drag a geoPoint, a geoText or a geoLine vertex
edit.geo.create() — click to place a lon/lat row
```

## Placing and moving points

`geoPoint` draws a dot for each row at the row’s `lon` and `lat`, through the projection. With `edit.geo.create()`, a click on empty space adds a row. With `edit.geo.move()`, a drag moves a dot. `onChange` and `getData()` return each row’s new `lon` and `lat`.

### Example: Pins on Vancouver

The seed data places two pins, near Downtown and Kitsilano. edit.geo.create() adds a pin wherever you click on open map.

Try: **Click** the map to place a pin, and **drag** a pin to move it.

```javascript
const chart = Elicit({
  width: 520,
  height: 360,
  margins: {
    top: 8,
    right: 8,
    bottom: 8,
    left: 8,
  },
  projection: {
    type: "mercator",
    domain: vancouver,
    inset: 6,
  },
  data: [
    { lon: -123.1207, lat: 49.2827, label: "Downtown" },
    { lon: -123.156, lat: 49.268, label: "Kits" },
  ],
  schema: {
    lon: {
      type: "quantitative",
      domain: [-123.27, -123.02],
    },
    lat: {
      type: "quantitative",
      domain: [49.2, 49.32],
    },
    label: { type: "categorical" },
  },
  marks: [
    geoBasemap({
      geojson: vancouver,
      fill: "#EDF7F8",
      stroke: "#46596B",
      strokeWidth: 0.8,
    }),
    geoPoint({
      size: 8,
      fill: "#50AEB7",
      stroke: "#fff",
      strokeWidth: 1.5,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [edit.geo.move(), edit.geo.create()],
    }),
  ],
});
mount(chart.dom());
```

## Labelling and renaming places

`geoText` draws a text mark that the projection places, in place of x and y scales. The other text edits apply unchanged: `editText()` retypes the text, `cycle()` steps a categorical label to the next category, and `rotate()` on `angle` turns the label. Draw a `geoPoint` over the same rows, and the label follows the dot when you drag the dot. `dx` and `dy` offset the text from the anchor in px and leave `lon` and `lat` unchanged.

### Example: Named pins with editable labels

geoPoint takes the drag, and geoText draws the label above the dot. editText() opens an inline editor on double-click and writes the typed string to the row's place field.

Try: **Double-click** a name to retype it. **Drag** a dot, and the label follows the dot. **Click** the map to add a pin.

```javascript
const chart = Elicit({
  width: 520,
  height: 360,
  margins: {
    top: 8,
    right: 8,
    bottom: 8,
    left: 8,
  },
  projection: {
    type: "mercator",
    domain: vancouver,
    inset: 6,
  },
  data: [
    { lon: -123.1207, lat: 49.2827, place: "Downtown" },
    { lon: -123.156, lat: 49.268, place: "Kitsilano" },
    { lon: -123.1, lat: 49.263, place: "Mt Pleasant" },
  ],
  schema: {
    lon: {
      type: "quantitative",
      domain: [-123.27, -123.02],
    },
    lat: {
      type: "quantitative",
      domain: [49.2, 49.32],
    },
    place: { type: "categorical" },
  },
  marks: [
    geoBasemap({
      geojson: vancouver,
      fill: "#EDF7F8",
      stroke: "#6F8294",
      strokeWidth: 0.7,
    }),

    geoPoint({
      size: 6,
      fill: "#1B3F60",
      stroke: "#fff",
      strokeWidth: 1.5,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [
        edit.geo.move(),
        edit.geo.create({
          defaults: { place: "new place" },
        }),
      ],
    }),

    // geoText draws the same rows through the same
    // projection, and `dy` moves each label 12 px above
    // the dot.
    geoText({
      dy: -12,
      fontSize: 12,
      fill: "#20555A",
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
        text: { field: "place" },
      },
      edits: [editText({ channel: "text" })],
    }),
  ],
});
mount(chart.dom());
```
