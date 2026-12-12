# Points and labels

> Source: https://elicitjs.github.io/marks/geo/points/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`geoPoint` places a dot and `geoText` a label at each row’s `lon` and `lat`. `edit.geo.move()` drags them, `edit.geo.create()` adds one where you click, and `editText()` renames a label.

## API reference

### `geoPoint / geoText`

Import `plot` from `elicitjs`. `geoPoint` draws a dot and `geoText` a label at each row’s `lon` and `lat`. `geoText` is `text` placed by the projection, so `editText`, `cycle` and `rotate` work on it unchanged.

JSON keyword: `plot.geoPoint`, `plot.geoText`

```ts
geoPoint({ channels: { lon, lat, size, fill }, edits }) → Mark
geoText({ channels: { lon, lat, text }, dx, dy, format }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `format` | `string \| fn` | `String` | `geoText` display formatter for the `text` channel. Display-only. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `lon / lat` | `quantitative` | Position in degrees. One dot per row on geoPoint, the anchor on geoText; on geoLine, connects the rows into one path; on geoPolygon, into one closed region. |
| `text` | `string` | geoText label content (raw, unscaled). Retype it with `editText()`. |
| `fontSize / textAnchor / lineAnchor / angle` | `literal` | geoText glyph channels — same as the `text` mark. |
| `dx / dy` | `px` | geoText visual nudge off the anchor (does not move the lon/lat a drag writes). |
| `fill / stroke / size` | `style` | Ordinary style scales (not projected). |

Returns / emits: Marks emitting circle / text nodes in projected pixel space.

### `edit.geo.move() · edit.geo.create()`

Geo-scoped edits (`scope: "geo"`). They write `lon`/`lat` through the chart projection, and a declared domain on those fields limits them. Delete a pin with `remove`.

JSON keyword: `edit.geo.move`, `edit.geo.create`

```ts
edit.geo.move() — drag a geoPoint, a geoText or a geoLine vertex
edit.geo.create() — click to place a lon/lat row
```

## Place and move points on the map

`geoPoint` places a row at its lon/lat through the projection. Click empty space to add a point, and drag one to move it. Lon/lat come back through `onChange` and `getData()`.

### Example: Pins on Vancouver

Seeded near Downtown & Kitsilano; click elsewhere to add more.

Try: **Click** to place a pin; **drag** an existing one.

```javascript
const chart = Elicit({
  width: 520, height: 360,
  margins: { top: 8, right: 8, bottom: 8, left: 8 },
  projection: { type: "mercator", domain: vancouver, inset: 6 },
  data: [
    { lon: -123.1207, lat: 49.2827, label: "Downtown" },
    { lon: -123.1560, lat: 49.2680, label: "Kits" },
  ],
  schema: {
    lon: { type: "quantitative", domain: [-123.27, -123.02] },
    lat: { type: "quantitative", domain: [49.20, 49.32] },
    label: { type: "categorical" },
  },
  marks: [
    geoBasemap({ geojson: vancouver, fill: "#EDF7F8", stroke: "#46596B", strokeWidth: 0.8 }),
    geoPoint({
      size: 8, fill: "#50AEB7", stroke: "#fff", strokeWidth: 1.5,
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

## Label and rename places

`geoText` is a text mark positioned by the projection instead of x/y scales. Every other text behaviour carries over: `editText()` to retype the content, `cycle()` to advance a categorical label, `rotate()` on `angle`. Pair it with a `geoPoint` that reads the same rows, and the label follows when you drag the dot. `dx`/`dy` offset the text from its anchor and leave the lon/lat unchanged.

### Example: Named pins you can rename

geoPoint carries the drag; geoText carries the label. editText() opens an inline editor on double-click and writes the string back to the row.

Try: **Double-click** a name to retype it · **drag** a dot (the label follows) · **click** the map to add a pin.

```javascript
const chart = Elicit({
  width: 520, height: 360,
  margins: { top: 8, right: 8, bottom: 8, left: 8 },
  projection: { type: "mercator", domain: vancouver, inset: 6 },
  data: [
    { lon: -123.1207, lat: 49.2827, place: "Downtown" },
    { lon: -123.1560, lat: 49.2680, place: "Kitsilano" },
    { lon: -123.1000, lat: 49.2630, place: "Mt Pleasant" },
  ],
  schema: {
    lon:   { type: "quantitative", domain: [-123.27, -123.02] },
    lat:   { type: "quantitative", domain: [49.20, 49.32] },
    place: { type: "categorical" },
  },
  marks: [
    geoBasemap({ geojson: vancouver, fill: "#EDF7F8", stroke: "#6F8294", strokeWidth: 0.7 }),

    geoPoint({
      size: 6, fill: "#1B3F60", stroke: "#fff", strokeWidth: 1.5,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [edit.geo.move(), edit.geo.create({ defaults: { place: "new place" } })],
    }),

    // The label: same rows, positioned by the same projection, nudged above the dot.
    geoText({
      dy: -12, fontSize: 12, fill: "#20555A",
      channels: {
        lon:  { field: "lon" },
        lat:  { field: "lat" },
        text: { field: "place" },
      },
      edits: [editText({ channel: "text" })],
    }),
  ],
});
mount(chart.dom());
```
