# Lines and areas

> Source: https://elicitjs.github.io/marks/geo/shapes/ · Elicit.js 0.7.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`geoLine` and `geoPolygon` draw paths and regions over a map, from GeoJSON or from rows of `lon` and `lat`, and `geoRect` draws a box by its edges. `edit.geo.draw`, `moveSeries` and `brush` draw, move and resize them.

## API reference

### `geoLine / geoPolygon / geoRect`

Import `plot` from `elicitjs`. `geoLine` and `geoPolygon` draw a path or a region, from rows of `lon` and `lat` or from GeoJSON on each row. `geoRect` draws a box aligned to lon/lat.

JSON keyword: `plot.geoLine`, `plot.geoPolygon`, `plot.geoRect`

```ts
geoPolygon({ channels: { geometry, fill } }) → Mark  // one region per row, drawn from GeoJSON
geoPolygon({ channels: { lon, lat, series }, handles, handleSize, handleColor }) → Mark  // one region across rows; a vertex is a row
geoLine({ channels: { lon, lat, series, order }, handles, handleSize, handleColor, closed }) → Mark  // one line across rows; a vertex is a row
geoLine({ channels: { coordinates }, handles }) → Mark  // one line per row, drawn from a list
geoRect({ channels: { west, south, east, north } }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `closed` | `boolean` | `false` | `geoLine` with `lon`/`lat` channels: join the last vertex to the first and fill the region. A `geoPolygon` with those channels is this form. On the `coordinates` form it logs a warning. |
| `handles / handleSize / handleColor` | `boolean \| 'hit' / number / string` | `handles where an edit reaches the row / 5 / the line's stroke` | Vertex handles on `geoLine` and a `lon`/`lat` `geoPolygon`, as on `line`. `true` draws one at every vertex, `false` draws none, and `"hit"` keeps them grabbable but unseen. A line from a `coordinates` cell draws them only when you set `handles`. A `geometry` `geoPolygon` has no vertex rows, so these options log a warning there. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `lon / lat` | `quantitative` | Position in degrees. One dot per row on geoPoint, the anchor on geoText; on geoLine, connects the rows into one path; on geoPolygon, into one closed region. |
| `geometry` | `GeoJSON` | geoPolygon path geometry on each row. Drawn as given; to edit vertices use lon / lat rows. |
| `coordinates` | `[[lon,lat],…]` | geoLine vertex list, one line per row. Drawn as given; to edit vertices use lon / lat rows. |
| `west/south/east/north` | `quantitative` | geoRect geographic AABB. |
| `fill / stroke / size` | `style` | Ordinary style scales (not projected). |

Returns / emits: Marks emitting path / rect nodes in projected pixel space.

### `edit.geo.draw() · edit.geo.moveSeries() · edit.geo.brush() · edit.geo.createRect()`

Geo-scoped edits (`scope: "geo"`). They write `lon`/`lat` through the chart projection, and a declared domain on those fields limits them. `edit.geo.move()` drags a vertex. Delete a vertex or a box with `remove`.

JSON keyword: `edit.geo.draw`, `edit.geo.moveSeries`, `edit.geo.brush`, `edit.geo.createRect`

```ts
edit.geo.draw({ minDist }) — drag to draw a geoLine or geoPolygon, a row per vertex (minDist: 8 px between vertices)
edit.geo.moveSeries() — drag a whole geoLine, or a geoPolygon by its inside
edit.geo.brush({ resize, move, edgeInset }) — resize/move a geoRect (resize: 'both' | 'x' | 'y' | 'none')
edit.geo.createRect({ width, height, edgeInset }) — click open map to mint a bbox (degrees)
```

## Recolour neighbourhoods

Regions you already have are dataset rows with a `geometry` field: the basemap features you want answers for, copied into the data. The basemap underneath stays as it is. To reshape a region, see [Regions you can reshape](#regions).

### Example: Cycle fill on selected local areas

Kitsilano, Fairview, Mount Pleasant, Downtown — click to cycle category.

Try: **Click** a shaded neighbourhood to cycle its colour.

```javascript
const editable = vancouver.features
  .filter(f => ["Kitsilano", "Fairview", "Mount Pleasant", "Downtown"].includes(f.properties.name))
  .map(f => ({
    name: f.properties.name,
    geometry: f.geometry,
    fill: "A",
  }));

const chart = Elicit({
  width: 520, height: 360,
  margins: { top: 8, right: 8, bottom: 8, left: 8 },
  projection: { type: "mercator", domain: vancouver, inset: 6 },
  data: editable,
  schema: {
    name: { type: "categorical" },
    fill: { type: "categorical", domain: ["A", "B", "C"] },
    geometry: { type: "categorical" },
  },
  marks: [
    geoBasemap({ geojson: vancouver, fill: "#EDF7F8", stroke: "#6F8294", strokeWidth: 0.7 }),
    geoPolygon({
      stroke: "#20555A", strokeWidth: 1.2, fillOpacity: 0.75,
      channels: {
        geometry: { field: "geometry", scale: null },
        fill: {
          field: "fill",
          scale: { scheme: "dd" },
          edit: cycle(),
        },
      },
    }),
  ],
});
mount(chart.dom());
```

## Draw lines over the city

A `geoLine` with `lon`/`lat` channels draws one line across the rows, so each vertex is a row. `edit.geo.draw` adds a row at every step of a drag. Give the mark a `series` channel and each stroke starts a new line. `edit.geo.move` drags a vertex by its handle, and `remove` deletes one. Put `draw` and `move` on one mark: press a handle to reshape, or drag anywhere else to draw.

### Example: Draw a path across Vancouver

Each stroke is one route. Every vertex is a row with its own lon and lat.

Try: **Drag** across the map to sketch a route · **drag** a vertex to reshape it.

```javascript
const chart = Elicit({
  width: 520, height: 360,
  margins: { top: 8, right: 8, bottom: 8, left: 8 },
  projection: { type: "mercator", domain: vancouver, inset: 6 },
  data: [],
  schema: {
    route: { type: "categorical" },  // the series key: one per stroke
    lon: { type: "quantitative", domain: [-123.27, -123.02] },
    lat: { type: "quantitative", domain: [49.20, 49.32] },
  },
  marks: [
    geoBasemap({ geojson: vancouver, fill: "#EDF7F8", stroke: "#46596B", strokeWidth: 0.8 }),
    geoLine({
      stroke: "#EE7B5E", strokeWidth: 2.5, handleSize: 4,
      channels: {
        series: { field: "route" },
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      // Press a vertex to move it; drag anywhere else to draw.
      edits: [edit.geo.draw(), edit.geo.move()],
    }),
  ],
});
mount(chart.dom());
```

### Example: Reshape a seeded Broadway line

Five seeded rows, one per vertex. edit.geo.move() drags each by its handle.

Try: **Drag** a vertex handle.

```javascript
const chart = Elicit({
  width: 520, height: 360,
  margins: { top: 8, right: 8, bottom: 8, left: 8 },
  projection: { type: "mercator", domain: vancouver, inset: 6 },
  // One row per vertex, in the order they connect.
  data: [
    { lon: -123.185, lat: 49.264 },
    { lon: -123.155, lat: 49.263 },
    { lon: -123.120, lat: 49.263 },
    { lon: -123.080, lat: 49.262 },
    { lon: -123.050, lat: 49.261 },
  ],
  schema: {
    lon: { type: "quantitative", domain: [-123.27, -123.02] },
    lat: { type: "quantitative", domain: [49.20, 49.32] },
  },
  marks: [
    geoBasemap({ geojson: vancouver, fill: "#EDF7F8", stroke: "#46596B", strokeWidth: 0.8 }),
    geoLine({
      stroke: "#EE7B5E", strokeWidth: 2.5, handleSize: 6,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [edit.geo.move()],
    }),
  ],
});
mount(chart.dom());
```

## Connected scatter over the map

A `geoLine` and a `geoPoint` over the same rows draw a trail and its stops. Dragging a stop re-derives the trail. Rows connect in array order. An `order` channel sorts them by a column, and a `series` channel draws one trail per group.

For a line you already have, give `geoLine` a `coordinates` channel (a `[[lon, lat], …]` list on each row) or a `geometry` channel (a GeoJSON `LineString`). It draws one line per row.

### Example: A route across Vancouver

Five stops connected in `stop` order. The dots are a geoPoint mark with edit.geo.move(). The trail follows because both marks read the same dataset.

Try: **Drag** a stop to reroute; **click** the map to append one.

```javascript
const chart = Elicit({
  width: 520, height: 360,
  margins: { top: 8, right: 8, bottom: 8, left: 8 },
  projection: { type: "mercator", domain: vancouver, inset: 6 },
  data: [
    { stop: 1, lon: -123.1850, lat: 49.2720, place: "Kitsilano" },
    { stop: 2, lon: -123.1480, lat: 49.2660, place: "Fairview" },
    { stop: 3, lon: -123.1150, lat: 49.2640, place: "Mount Pleasant" },
    { stop: 4, lon: -123.1000, lat: 49.2790, place: "Strathcona" },
    { stop: 5, lon: -123.1207, lat: 49.2870, place: "Downtown" },
  ],
  schema: {
    stop:  { type: "quantitative" },
    lon:   { type: "quantitative", domain: [-123.27, -123.02] },
    lat:   { type: "quantitative", domain: [49.20, 49.32] },
    place: { type: "categorical" },
  },
  marks: [
    geoBasemap({ geojson: vancouver, fill: "#EDF7F8", stroke: "#6F8294", strokeWidth: 0.7 }),

    // The connector: lon/lat channels -> one path across the rows, in `stop` order.
    geoLine({
      stroke: "#EE7B5E", strokeWidth: 2,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
        // `order` is a channel: it names the column the trail is sorted by.
        order: { field: "stop" },
      },
    }),

    // The stops: their own feature, so a drag lands on one dot.
    geoPoint({
      size: 6, fill: "#EE7B5E", stroke: "#fff", strokeWidth: 1.5,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [edit.geo.move(), edit.geo.create({ defaults: { place: "new stop" } })],
    }),
  ],
});
mount(chart.dom());
```

## Regions you can reshape

Give `geoPolygon` `lon`/`lat` channels and it draws a closed region across the rows, a row per vertex. A `series` channel draws one region per group. `edit.geo.move` drags a vertex, `edit.geo.moveSeries` drags the whole region by its inside, and `remove` deletes a vertex. `edit.geo.draw` adds a region: `when: when.far` keeps it to presses away from the regions already there. A `geoLine` takes the same form with `closed: true`.

### Example: A region you can reshape

Four seeded rows make one region. Draw another anywhere outside it.

Try: **Drag** a vertex to reshape · **drag** the inside to move it · **drag** across open map to draw another.

```javascript
const chart = Elicit({
  width: 520, height: 360,
  margins: { top: 8, right: 8, bottom: 8, left: 8 },
  projection: { type: "mercator", domain: vancouver, inset: 6 },
  // One row per vertex. `area` groups the rows into regions.
  data: [
    { area: "a", lon: -123.160, lat: 49.280 },
    { area: "a", lon: -123.105, lat: 49.286 },
    { area: "a", lon: -123.090, lat: 49.258 },
    { area: "a", lon: -123.140, lat: 49.248 },
  ],
  schema: {
    area: { type: "categorical", domain: ["a"], open: true },
    lon: { type: "quantitative", domain: [-123.27, -123.02] },
    lat: { type: "quantitative", domain: [49.20, 49.32] },
  },
  marks: [
    geoBasemap({ geojson: vancouver, fill: "#EDF7F8", stroke: "#46596B", strokeWidth: 0.8 }),
    geoPolygon({
      stroke: "#EE7B5E", strokeWidth: 2, handleSize: 5,
      channels: {
        series: { field: "area" },
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [
        edit.geo.move(),                     // a vertex, by its handle
        edit.geo.moveSeries(),               // the whole region, by its inside
        edit.geo.draw({ when: when.far }),   // a new region, away from the others
      ],
    }),
  ],
});
mount(chart.dom());
```

## Geographic rectangles

`geoRect` boxes are aligned to lon/lat: their edges follow meridians and parallels, so a box is a true rectangle under Mercator and curves under other projections. `west` lies west of `east`; write a box that crosses the antimeridian with `east` past 180 (`west: 170, east: 190`). Drag an edge or corner to reshape a box, drag its body to move it, or click empty space to add another. The zone you press in holds for the whole drag. The cursor shows the zone before you press.

### Example: Study areas over the city

edit.geo.brush() resizes and moves; edit.geo.createRect() mints a new box on a click in open space (a click on an existing box grabs it). Pass move: false for resize only, or { edgeInset } to widen the grab band.

Try: **Drag** a corner or edge to reshape · **drag** the middle to move · **click** empty map to add a box.

```javascript
const chart = Elicit({
  width: 520, height: 360,
  margins: { top: 8, right: 8, bottom: 8, left: 8 },
  projection: { type: "mercator", domain: vancouver, inset: 6 },
  data: [
    { name: "downtown",  west: -123.140, south: 49.275, east: -123.100, north: 49.290 },
    { name: "west side", west: -123.185, south: 49.245, east: -123.150, north: 49.262 },
  ],
  schema: {
    name:  { type: "categorical" },
    west:  { type: "quantitative", domain: [-123.27, -123.02] },
    south: { type: "quantitative", domain: [49.20, 49.32] },
    east:  { type: "quantitative", domain: [-123.27, -123.02] },
    north: { type: "quantitative", domain: [49.20, 49.32] },
  },
  marks: [
    geoBasemap({ geojson: vancouver, fill: "#EDF7F8", stroke: "#6F8294", strokeWidth: 0.7 }),
    geoRect({
      fill: "rgba(80, 174, 183, 0.18)", stroke: "#37919B", strokeWidth: 1.5,
      channels: {
        west:  { field: "west" },
        south: { field: "south" },
        east:  { field: "east" },
        north: { field: "north" },
      },
      edits: [
        edit.geo.brush({ edgeInset: 10 }),
        edit.geo.createRect({ width: 0.024, height: 0.014, defaults: { name: "new area" } }),
      ],
    }),
  ],
});
mount(chart.dom());
```
