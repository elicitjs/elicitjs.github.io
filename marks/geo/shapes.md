# Lines and areas

> Source: https://elicitjs.github.io/marks/geo/shapes/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

`geoLine` draws a path and `geoPolygon` draws a region over a map, from GeoJSON or from rows of `lon` and `lat`. `geoRect` draws a box from the box’s four edges. `edit.geo.draw` draws new lines and regions, `edit.geo.moveSeries` moves a whole line or region, and `edit.geo.brush` resizes and moves a box.

## API reference

### `geoLine / geoPolygon / geoRect`

Import `plot` from `elicitjs`. `geoLine` draws a path and `geoPolygon` draws a region, from rows of `lon` and `lat` or from GeoJSON on each row. `geoRect` draws a box whose edges follow meridians and parallels.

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
| `closed` | `boolean` | `false` | On a `geoLine` with `lon` and `lat` channels, joins the last vertex to the first and fills the region. A `geoPolygon` with `lon` and `lat` channels draws this closed form. On the `coordinates` form, `closed` logs a warning and has no effect. |
| `handles / handleSize / handleColor` | `boolean \| 'hit' / number / string` | `handles where an edit reaches the row / 5 / the line's stroke` | Vertex handles on `geoLine` and a `lon`/`lat` `geoPolygon`, as on `line`. `true` draws a handle at every vertex, `false` draws none, and `"hit"` keeps each handle draggable but hidden. A line from a `coordinates` cell draws handles only when you set `handles`. A `geoPolygon` drawn from `geometry` has no vertex rows, so the three options log a warning there. |

Channels:

| Channel | Type | Description |
| --- | --- | --- |
| `lon / lat` | `quantitative` | The position in degrees. geoPoint draws a dot at each row's position, and geoText anchors a label there. geoLine joins the rows into one path, and geoPolygon joins the rows into one closed region. |
| `geometry` | `GeoJSON` | The GeoJSON geometry of each row's region on geoPolygon, drawn as given. To edit vertices, use lon and lat rows. |
| `coordinates` | `[[lon,lat],…]` | The vertex list of each row's line on geoLine, drawn as given. To edit vertices, use lon and lat rows. |
| `west/south/east/north` | `quantitative` | The edges of a geoRect box, in degrees. |
| `fill / stroke / size` | `style` | Style channels on ordinary scales. The projection places only lon and lat. |

Returns / emits: Marks that draw path and rect nodes at projected pixel positions.

### `edit.geo.draw() · edit.geo.moveSeries() · edit.geo.brush() · edit.geo.createRect()`

Edits with `scope: "geo"`. The edits convert the pointer through the chart’s projection and write `lon` and `lat`, or a box’s edges. A declared domain on each of those fields limits where the edits write. `edit.geo.move()` drags a vertex. Delete a vertex or a box with `remove`.

JSON keyword: `edit.geo.draw`, `edit.geo.moveSeries`, `edit.geo.brush`, `edit.geo.createRect`

```ts
edit.geo.draw({ minDist }) — drag to draw a geoLine or geoPolygon, a row per vertex (minDist: 8 px between vertices)
edit.geo.moveSeries() — drag a whole geoLine, or a geoPolygon by its inside
edit.geo.brush({ resize, move, edgeInset }) — resize/move a geoRect (resize: 'both' | 'x' | 'y' | 'none')
edit.geo.createRect({ width, height, edgeInset }) — click open map to mint a bbox (degrees)
```

## Recolouring neighbourhoods

To collect an answer for each of a set of existing regions, copy the basemap features into the data as rows with a `geometry` field. `geoPolygon` with a `geometry` channel draws one region per row, and the basemap underneath stays unchanged. To reshape a region, see [Reshaping regions](#regions).

### Example: Four local areas whose fill cycles on click

The data holds Kitsilano, Fairview, Mount Pleasant and Downtown, each with a geometry field. cycle() on the fill channel steps a region's category through A, B and C.

Try: **Click** a shaded neighbourhood to cycle its colour.

```javascript
const editable = vancouver.features
  .filter((f) =>
    [
      "Kitsilano",
      "Fairview",
      "Mount Pleasant",
      "Downtown",
    ].includes(f.properties.name),
  )
  .map((f) => ({
    name: f.properties.name,
    geometry: f.geometry,
    fill: "A",
  }));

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
  data: editable,
  schema: {
    name: { type: "categorical" },
    fill: {
      type: "categorical",
      domain: ["A", "B", "C"],
    },
    geometry: { type: "categorical" },
  },
  marks: [
    geoBasemap({
      geojson: vancouver,
      fill: "#EDF7F8",
      stroke: "#6F8294",
      strokeWidth: 0.7,
    }),
    geoPolygon({
      stroke: "#20555A",
      strokeWidth: 1.2,
      fillOpacity: 0.75,
      channels: {
        geometry: {
          field: "geometry",
          scale: null,
        },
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

## Drawing lines over the city

A `geoLine` with `lon` and `lat` channels draws one line through the rows, and each row holds one vertex. `edit.geo.draw` adds a row every `minDist` px along a drag, 8 px by default. With a `series` channel on the mark, each stroke starts a new line. `edit.geo.move` drags a vertex by the vertex’s handle, and `remove` deletes a vertex. Put `draw` and `move` on one mark: a press on a handle reshapes the line, and a drag anywhere else draws.

### Example: Routes drawn across Vancouver

Each stroke starts a new route, with a new key in the route field. Each vertex is a row with the vertex's own lon and lat.

Try: **Drag** across the map to draw a route. **Drag** a vertex to reshape the route.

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
  data: [],
  schema: {
    // `route` is the series key, and each stroke takes
    // a new key.
    route: { type: "categorical" },
    lon: {
      type: "quantitative",
      domain: [-123.27, -123.02],
    },
    lat: {
      type: "quantitative",
      domain: [49.2, 49.32],
    },
  },
  marks: [
    geoBasemap({
      geojson: vancouver,
      fill: "#EDF7F8",
      stroke: "#46596B",
      strokeWidth: 0.8,
    }),
    geoLine({
      stroke: "#EE7B5E",
      strokeWidth: 2.5,
      handleSize: 4,
      channels: {
        series: { field: "route" },
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      // A press on a vertex moves the vertex, and a
      // drag anywhere else draws a new route.
      edits: [edit.geo.draw(), edit.geo.move()],
    }),
  ],
});
mount(chart.dom());
```

### Example: A seeded line along Broadway with draggable vertices

The data seeds five rows, one for each vertex. edit.geo.move() drags each vertex by the vertex's handle.

Try: **Drag** a vertex handle to reshape the line.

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
  // Each row holds one vertex, in the order that the
  // line connects the vertices.
  data: [
    { lon: -123.185, lat: 49.264 },
    { lon: -123.155, lat: 49.263 },
    { lon: -123.12, lat: 49.263 },
    { lon: -123.08, lat: 49.262 },
    { lon: -123.05, lat: 49.261 },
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
  },
  marks: [
    geoBasemap({
      geojson: vancouver,
      fill: "#EDF7F8",
      stroke: "#46596B",
      strokeWidth: 0.8,
    }),
    geoLine({
      stroke: "#EE7B5E",
      strokeWidth: 2.5,
      handleSize: 6,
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

A `geoLine` and a `geoPoint` over the same rows draw a trail and the trail’s stops. A drag of a stop moves the stop’s row, and Elicit.js re-derives the trail from the rows. The line joins the rows in array order. An `order` channel sorts the rows by a column, and a `series` channel draws one trail per group.

To draw lines that you already have, give `geoLine` a `coordinates` channel, which reads a `[[lon, lat], …]` list on each row, or a `geometry` channel, which reads a GeoJSON `LineString`. Either form draws one line per row.

### Example: A route across Vancouver

A geoLine joins five stops in the order of the stop field. A geoPoint mark with edit.geo.move() draws the dots, and the trail follows a dragged dot because both marks draw the same rows.

Try: **Drag** a stop to reroute the trail. **Click** the map to append a stop.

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
    {
      stop: 1,
      lon: -123.185,
      lat: 49.272,
      place: "Kitsilano",
    },
    {
      stop: 2,
      lon: -123.148,
      lat: 49.266,
      place: "Fairview",
    },
    {
      stop: 3,
      lon: -123.115,
      lat: 49.264,
      place: "Mount Pleasant",
    },
    {
      stop: 4,
      lon: -123.1,
      lat: 49.279,
      place: "Strathcona",
    },
    {
      stop: 5,
      lon: -123.1207,
      lat: 49.287,
      place: "Downtown",
    },
  ],
  schema: {
    stop: { type: "quantitative" },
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

    // With `lon` and `lat` channels, geoLine draws one
    // path through the rows, in `stop` order.
    geoLine({
      stroke: "#EE7B5E",
      strokeWidth: 2,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
        // The `order` channel names the column that
        // sorts the trail.
        order: { field: "stop" },
      },
    }),

    // geoPoint draws the stops as a separate mark, so a
    // drag picks one dot.
    geoPoint({
      size: 6,
      fill: "#EE7B5E",
      stroke: "#fff",
      strokeWidth: 1.5,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [
        edit.geo.move(),
        edit.geo.create({
          defaults: { place: "new stop" },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Reshaping regions

A `geoPolygon` with `lon` and `lat` channels draws a closed region through the rows, and each row holds one vertex. A `series` channel draws one region per group. `edit.geo.move` drags a vertex, `edit.geo.moveSeries` drags the whole region by the region’s inside, and `remove` deletes a vertex. `edit.geo.draw` adds a region. With `when: when.far`, `edit.geo.draw` runs only on a press away from the existing regions. A `geoLine` with `closed: true` draws the same closed region.

### Example: A region with draggable vertices

Four seeded rows hold the vertices of one region. A drag on open map, away from the region, draws another region.

Try: **Drag** a vertex to reshape the region, or **drag** the region’s inside to move the region. **Drag** across open map to draw another region.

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
  // Each row holds one vertex. `area` groups the rows
  // into regions.
  data: [
    { area: "a", lon: -123.16, lat: 49.28 },
    { area: "a", lon: -123.105, lat: 49.286 },
    { area: "a", lon: -123.09, lat: 49.258 },
    { area: "a", lon: -123.14, lat: 49.248 },
  ],
  schema: {
    area: {
      type: "categorical",
      domain: ["a"],
      open: true,
    },
    lon: {
      type: "quantitative",
      domain: [-123.27, -123.02],
    },
    lat: {
      type: "quantitative",
      domain: [49.2, 49.32],
    },
  },
  marks: [
    geoBasemap({
      geojson: vancouver,
      fill: "#EDF7F8",
      stroke: "#46596B",
      strokeWidth: 0.8,
    }),
    geoPolygon({
      stroke: "#EE7B5E",
      strokeWidth: 2,
      handleSize: 5,
      channels: {
        series: { field: "area" },
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [
        // `move` drags a vertex by the vertex's handle.
        edit.geo.move(),
        // `moveSeries` drags the whole region by its
        // inside.
        edit.geo.moveSeries(),
        // `draw` adds a region on a press away from the
        // other regions.
        edit.geo.draw({ when: when.far }),
      ],
    }),
  ],
});
mount(chart.dom());
```

## Geographic rectangles

The edges of a `geoRect` box follow meridians and parallels, so the box draws as a rectangle under Mercator and as a curved shape under other projections. `west` lies west of `east`. To write a box that crosses the antimeridian, set `east` past 180, as in `west: 170, east: 190`. When `west` lies more than 180 degrees east of `east`, Elicit.js draws the box the long way round the globe and logs a warning.

With `edit.geo.brush()`, drag an edge or a corner to reshape a box, or drag the box’s body to move the box. With `edit.geo.createRect()`, click empty space to add a box. The zone that you press, an edge, a corner or the body, holds for the whole drag. The cursor shows the zone before you press.

### Example: Study areas over the city

edit.geo.brush() resizes and moves a box. edit.geo.createRect() mints a box on a click in open space, and a click on an existing box grabs that box. Pass move: false to allow resizing only, or set edgeInset to widen the band that grabs an edge.

Try: **Drag** a corner or an edge to reshape a box, or **drag** the middle to move the box. **Click** empty map to add a box.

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
    {
      name: "downtown",
      west: -123.14,
      south: 49.275,
      east: -123.1,
      north: 49.29,
    },
    {
      name: "west side",
      west: -123.185,
      south: 49.245,
      east: -123.15,
      north: 49.262,
    },
  ],
  schema: {
    name: { type: "categorical" },
    west: {
      type: "quantitative",
      domain: [-123.27, -123.02],
    },
    south: {
      type: "quantitative",
      domain: [49.2, 49.32],
    },
    east: {
      type: "quantitative",
      domain: [-123.27, -123.02],
    },
    north: {
      type: "quantitative",
      domain: [49.2, 49.32],
    },
  },
  marks: [
    geoBasemap({
      geojson: vancouver,
      fill: "#EDF7F8",
      stroke: "#6F8294",
      strokeWidth: 0.7,
    }),
    geoRect({
      fill: "rgba(80, 174, 183, 0.18)",
      stroke: "#37919B",
      strokeWidth: 1.5,
      channels: {
        west: { field: "west" },
        south: { field: "south" },
        east: { field: "east" },
        north: { field: "north" },
      },
      edits: [
        edit.geo.brush({ edgeInset: 10 }),
        edit.geo.createRect({
          width: 0.024,
          height: 0.014,
          defaults: { name: "new area" },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```
