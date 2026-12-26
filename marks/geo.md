# Geo

> Source: https://elicitjs.github.io/marks/geo/ · Elicit.js 0.9.0-alpha.0
>
> Examples name keywords bare (`barY`, `move()`) and call the docs' `mount(node)`. In your code, destructure them from `plot`, `edit`, `elements` or `constraints`, and append `chart.dom()` to the page.

Geo marks place each row by longitude and latitude through the chart’s `projection`, in place of x and y scales. To frame a place, fit GeoJSON or a lon/lat bounding box with `projection.domain`, or pass a live `d3.geo*` instance with your own `center` and `scale`. `geoBasemap({ geojson })` draws a vector map, and `geoTile()` draws Web Mercator raster tiles behind your marks.

## API reference

### `projection (ElicitSpec)`

A chart option that places `lon` and `lat`. A projection name fits the world. An options object fits a GeoJSON `domain`. A live `d3.geo*` instance takes your own `center` and `scale`, which the options object does not accept. The projection frames the first view, and [zoom and pan](https://elicitjs.github.io/marks/geo.md#zoom-pan) move the view through the `lon` and `lat` domains. With a projection, `axes` defaults to `false`.

JSON keyword: `spec`

```ts
projection: "mercator" | "albers-usa" | "equal-earth" | "orthographic" | …
projection: { type, domain?, rotate?, parallels?, clipAngle?, precision?, inset?, … }
projection: d3.geoMercator().center([lon, lat]).scale(s).translate([w / 2, h / 2])
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `string \| fn` |   | A projection name, such as "mercator", "albers-usa", "equal-earth", "orthographic" or "identity", or a d3.geo* factory. |
| `domain` | `GeoJSON` | `{ type: "Sphere" }` | The GeoJSON FeatureCollection, Feature or Geometry that the projection fits into the plot frame. Pass `{ type: "MultiPoint", coordinates: [[w, s], [e, n]] }` to frame a lon/lat box, which has no ring winding to reverse. |
| `inset / insetTop / …` | `number` | `0` | The padding in px inside the plot frame when the projection fits domain. |
| `rotate` | `[λ, φ, γ?]` |   | Spherical rotation in degrees. Pass [-lon, -lat] to centre a globe or conic projection on [lon, lat]. |
| `parallels / clipAngle / precision` | `d3-geo` | `— / — / 0.15` | Elicit.js passes each option to the d3-geo projection. |

### `geoBasemap({ geojson, … })`

Draws a background map that edits leave unchanged. Pass the GeoJSON as the `geojson` mark option, apart from the `Elicit` data. Load your own file with `const map = await fetch("…").then(r => r.json())`, then call `geoBasemap({ geojson: map })`. A FeatureCollection draws one path per feature, so the boundaries between features show.

JSON keyword: `plot.geoBasemap`

```ts
geoBasemap({ geojson, fill, stroke, strokeWidth, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `geojson` | `GeoJSON` |   | The FeatureCollection, Feature or Geometry to draw. Without geojson, the basemap draws nothing. |
| `fill / stroke / strokeWidth` | `style` | `'#e2e8f0' / theme.muted / 0.75` | The basemap's fill, stroke and stroke width. A { value } channel of the same name can also set each of the three. |

### `geoTile({ url, … })`

Draws a raster basemap from a slippy-map tile server, such as OSM, CARTO, a satellite service or your own server. Tiles are pre-rendered in Web Mercator, so `geoTile()` requires `projection: "mercator"` or a `d3.geoMercator()` instance. Under any other projection, `geoTile()` draws no tiles and logs a warning. Like `geoBasemap`, `geoTile()` draws a background that edits leave unchanged. Layer `geoBasemap` over `geoTile()` to draw boundaries over the imagery.

JSON keyword: `plot.geoTile`

```ts
geoTile() → Mark  // OSM standard + attribution
geoTile({ url, subdomains, tileSize, opacity, attribution, attributionSize, minZoom, maxZoom, zoomOffset, id }) → Mark
```

Options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `string \| fn` | `OSM standard` | A URL template such as `{s}/{z}/{x}/{y}`, or a function that takes the tile and returns its URL. |
| `subdomains` | `string[]` | `[]` | The subdomains that fill `{s}` in turn, such as a, b and c. |
| `opacity` | `number` | `1` | The tiles' opacity. Lower the opacity to dim the imagery under your marks. |
| `attribution` | `string \| null` | `"© OpenStreetMap contributors"` | The credit text, drawn at the bottom right. Every tile service requires the credit as a licence condition. Pass null only when you draw the credit yourself. |
| `attributionSize` | `number` | `9` | The attribution's font size in px. |
| `zoomOffset / minZoom / maxZoom` | `number` | `0 / 0 / 19` | geoTile() picks the tile zoom level from the projection's scale. zoomOffset shifts that level, and minZoom and maxZoom clamp it. |
| `tileSize` | `number` | `256` | Edge length of one tile in px. Set it for a server that serves retina tiles. |

Returns / emits: A mark that draws image nodes in the background layer. Each node's key is its {z}/{x}/{y}, so a tile on screen stays loaded through a re-render.

## Framing a location

A projection name alone, such as `projection: "mercator"`, fits the whole world. Frame a smaller place in one of three ways:

- To fit a GeoJSON object, pass the object as `domain`: `projection: { type: "mercator", domain: geojson, inset: 6 }`. The projection fits any FeatureCollection, Feature or Geometry to the plot frame. `d3-geo` expects exterior rings wound clockwise, the opposite of RFC 7946. `d3-geo` reads a polygon wound counterclockwise, the RFC 7946 winding, as covering the rest of the globe. The map then fits the whole world, and Elicit.js logs a warning.
- To fit a lon/lat bounding box, pass a `MultiPoint` of the southwest and northeast corners as `domain`: `domain: { type: "MultiPoint", coordinates: [[west, south], [east, north]] }`. A `MultiPoint` has no rings to wind, so the projection fits the box in any region, with no GeoJSON file.
- To centre on `[lon, lat]` at a zoom level, pass a live `d3.geoMercator()` instance as `projection`. Set `center` and `scale` on the `d3.geo*` instance, because the `projection` options object takes neither. For Web Mercator tiles, `(256 * 2 ** z) / (2 * Math.PI)` converts slippy-map zoom level `z` to a scale. `translate([innerWidth / 2, innerHeight / 2])` puts `center` in the middle of the plot.

To centre a globe or regional projection, such as `"orthographic"` or `"conic-conformal"`, on `[lon, lat]`, pass `rotate: [-lon, -lat]` in the `projection` options object.

The projection places `lon` and `lat`, so each field’s `schema` entry needs only `{ type: "quantitative" }`. Declare a `domain` on either field to limit where a pin can be dropped or dragged. With [zoom and pan](#zoom-pan), the two domains hold the window that the map shows.

### Example: A map of London framed by a bounding box

projection.domain takes the southwest and northeast corners of central London as a GeoJSON MultiPoint. Change the two coordinate pairs to frame another region.

Try: **Click** the map to drop a pin. **Drag** a pin to move it.

```javascript
// `projection.domain` fits the map to a GeoJSON
// MultiPoint of the region's southwest and northeast
// corners. A MultiPoint has no rings, so ring winding
// cannot reverse the fit.
const londonBounds = {
  type: "MultiPoint",
  coordinates: [
    [-0.22, 51.46], // [west, south]
    [0.02, 51.56], // [east, north]
  ],
};

const chart = Elicit({
  width: 520,
  height: 360,
  margins: {
    top: 0,
    right: 0,
    bottom: 0,
    left: 0,
  },
  projection: {
    type: "mercator",
    domain: londonBounds,
  },
  data: [
    {
      lon: -0.1276,
      lat: 51.5072,
      place: "Westminster",
    },
    {
      lon: -0.0877,
      lat: 51.5136,
      place: "City of London",
    },
    { lon: -0.0098, lat: 51.4826, place: "Greenwich" },
  ],
  schema: {
    lon: { type: "quantitative" },
    lat: { type: "quantitative" },
    place: { type: "categorical" },
  },
  marks: [
    geoTile(),
    geoPoint({
      size: 7,
      fill: "#EE7B5E",
      stroke: "#fff",
      strokeWidth: 2,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [
        edit.geo.move(),
        edit.geo.create({
          defaults: { place: "new pin" },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

### Example: A map centred on Tokyo, with buttons that switch cities

A live d3.geoMercator() with .center([lon, lat]), .scale(scaleForZoom(z)) and .translate([W / 2, H / 2]) frames the first view. Each button writes a city's window to the lon and lat domains with setDomain(), and the map moves to the city.

Try: **Click** a city button to move the map to the city. **Click** the map to drop a pin, and **drag** a pin to move it.

```javascript
const W = 520,
  H = 360;

// `scaleForZoom` converts a Web Mercator slippy-map
// zoom level `z` to a d3.geoMercator scale. Zoom 4
// shows about a continent, zoom 11 a city, and zoom 15
// a neighbourhood or campus.
const scaleForZoom = (z) =>
  (256 * 2 ** z) / (2 * Math.PI);

const PLACES = {
  Tokyo: {
    center: [139.6917, 35.6895],
    zoom: 11,
    pins: [
      {
        lon: 139.7006,
        lat: 35.6896,
        place: "Shinjuku",
      },
      {
        lon: 139.7671,
        lat: 35.6812,
        place: "Tokyo Station",
      },
    ],
  },
  London: {
    center: [-0.1276, 51.5072],
    zoom: 11,
    pins: [
      {
        lon: -0.1276,
        lat: 51.5072,
        place: "Westminster",
      },
      {
        lon: -0.0759,
        lat: 51.5055,
        place: "Tower Bridge",
      },
    ],
  },
  "New York": {
    center: [-73.9857, 40.7484],
    zoom: 11,
    pins: [
      { lon: -73.9857, lat: 40.7484, place: "Midtown" },
      {
        lon: -73.9654,
        lat: 40.7829,
        place: "Central Park",
      },
    ],
  },
  Vancouver: {
    center: [-123.1207, 49.268],
    zoom: 12,
    pins: [
      {
        lon: -123.1207,
        lat: 49.2827,
        place: "Downtown",
      },
      {
        lon: -123.156,
        lat: 49.268,
        place: "Kitsilano",
      },
    ],
  },
};

// `projectionAt` returns a projection centred on
// `center` at slippy-map zoom `zoom`.
const projectionAt = (center, zoom) =>
  d3
    .geoMercator()
    .center(center)
    .scale(scaleForZoom(zoom))
    .translate([W / 2, H / 2]);

// Pass a live d3.geoMercator() instance to frame the
// first view.
const proj = projectionAt(
  PLACES.Tokyo.center,
  PLACES.Tokyo.zoom,
);

const chart = Elicit({
  width: W,
  height: H,
  margins: {
    top: 0,
    right: 0,
    bottom: 0,
    left: 0,
  },
  projection: proj,
  data: PLACES.Tokyo.pins,
  schema: {
    lon: { type: "quantitative" },
    lat: { type: "quantitative" },
    place: { type: "categorical" },
  },
  marks: [
    geoTile(),
    geoPoint({
      size: 7,
      fill: "#EE7B5E",
      stroke: "#fff",
      strokeWidth: 2,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [
        edit.geo.move(),
        edit.geo.create({
          defaults: { place: "new pin" },
        }),
      ],
    }),
  ],
});
mount(chart.dom());

const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;flex-wrap:wrap;gap:6px;align-items:center;margin-top:10px;font:12px system-ui";
const readout = document.createElement("span");

// `windowAt` returns the lon and lat window that a
// projection at `center` and `zoom` shows.
const windowAt = (center, zoom) => {
  const p = projectionAt(center, zoom);
  return {
    lon: [
      p.invert([0, H / 2])[0],
      p.invert([W, H / 2])[0],
    ],
    lat: [
      p.invert([W / 2, H])[1],
      p.invert([W / 2, 0])[1],
    ],
  };
};

// The lon and lat domains set the map's view, so
// setDomain() moves the map to the city.
const goTo = (name) => {
  const { center, zoom, pins } = PLACES[name];
  const { lon, lat } = windowAt(center, zoom);
  chart.setDomain("lon", lon);
  chart.setDomain("lat", lat);
  chart.setData(pins);
  readout.textContent = `${name} · [${center[0].toFixed(2)}, ${center[1].toFixed(2)}] · z${zoom}`;
};

for (const name of Object.keys(PLACES)) {
  const b = document.createElement("button");
  b.textContent = name;
  b.onclick = () => goTo(name);
  b.style.cssText =
    "padding:4px 10px;border:1px solid #BCC9D4;border-radius:6px;background:transparent;color:inherit;cursor:pointer";
  controls.append(b);
}
controls.append(readout);
mount(controls);
readout.textContent = `Tokyo · [${PLACES.Tokyo.center[0].toFixed(2)}, ${PLACES.Tokyo.center[1].toFixed(2)}] · z${PLACES.Tokyo.zoom}`;
```

## Zooming and panning

A map takes the same view edits as any chart: `view: { edits: [edit.view.zoom(), edit.view.pan()] }`. The wheel zooms about the place under the pointer. A drag on open map pans the view. A drag on a pin, a vertex or a study box edits that mark.

On a map, the view edits write the `lon` and `lat` domains, and the projection moves to show that window. You can therefore undo a zoom or a pan. `chart.setDomain("lon", [west, east])` with `chart.setDomain("lat", [south, north])` sets the window from a button. `chart.setDomain("lon", null)` restores the declared domain, or the view that the projection framed when no domain is declared. A zoom changes the view only. A pin can still be dragged anywhere in the declared `lon` and `lat` domains, or anywhere on the map when no domain is declared.

- `min` and `max` set the zoom limits, as multiples of the view that the projection frames. A declared `lon` or `lat` domain sets the widest window that the view reaches, and `limit: false` removes that bound.
- Elicit.js ignores `channels` and `minSpan` on a map, because a projection places longitude and latitude together and the view moves both.
- On a cylindrical projection such as `"mercator"` or `"equirectangular"`, the view shows the window exactly. On a conic or azimuthal projection, the view fits the window’s bounding box and shows a little more at the corners.
- Pins, strokes and labels keep their pixel size as the map zooms. `edit.view.zoom({ mode: "magnify" })` scales pins, strokes and labels with the map. `geoBasemap()` keeps its stroke width in both modes, and `geoTile()` draws the same tiles in both modes.

Set `margins: { top: 0, right: 0, bottom: 0, left: 0 }` so that tiles, vector outlines and marks clip to the frame. `geoTile()` loads the tiles for the zoom level that the map shows.

### Example: An OpenStreetMap basemap of Tokyo that zooms and pans

The view takes edit.view.zoom({ min, max }) and edit.view.pan(). The buttons write the same lon and lat domains with setDomain().

Try: **Scroll** to zoom, and **drag** open map to pan. **Drag** a pin to move it, or **click** open map to add a pin.

```javascript
const W = 520,
  H = 360;
const scaleForZoom = (z) =>
  (256 * 2 ** z) / (2 * Math.PI);

// The home view centres on Tokyo at slippy-map zoom
// 11. Zoom and pan leave the projection unchanged.
const HOME_ZOOM = 11;
const proj = d3
  .geoMercator()
  .center([139.6917, 35.6895])
  .scale(scaleForZoom(HOME_ZOOM))
  .translate([W / 2, H / 2]);
// `min` and `max` are multiples of the home view, so
// the map zooms out to z2 and in to z18.
const [MIN, MAX] = [
  2 ** (2 - HOME_ZOOM),
  2 ** (18 - HOME_ZOOM),
];

const chart = Elicit({
  width: W,
  height: H,
  margins: {
    top: 0,
    right: 0,
    bottom: 0,
    left: 0,
  },
  projection: proj,
  data: [
    { lon: 139.7006, lat: 35.6896, place: "Shinjuku" },
    {
      lon: 139.7671,
      lat: 35.6812,
      place: "Tokyo Station",
    },
    {
      lon: 139.7454,
      lat: 35.6586,
      place: "Tokyo Tower",
    },
  ],
  schema: {
    lon: { type: "quantitative" },
    lat: { type: "quantitative" },
    place: { type: "categorical" },
  },
  // A map takes the same view edits as any chart.
  // geoTile() loads the tiles for the zoom level that
  // the map shows.
  view: {
    edits: [
      edit.view.zoom({
        min: MIN,
        max: MAX,
      }),
      edit.view.pan(),
    ],
  },
  marks: [
    geoTile(),
    // A drag on a pin moves the pin, and a drag on open
    // map pans the view.
    geoPoint({
      size: 7,
      fill: "#EE7B5E",
      stroke: "#fff",
      strokeWidth: 2,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [
        edit.geo.move(),
        edit.geo.create({
          defaults: { place: "new pin" },
        }),
      ],
    }),
  ],
});
mount(chart.dom());

// `windowNow` returns the window that the map shows:
// the lon and lat domains, or the home view before any
// zoom.
const edge = (x, y) => proj.invert([x, y]);
const HOME = {
  lon: [edge(0, H / 2)[0], edge(W, H / 2)[0]],
  lat: [edge(W / 2, H)[1], edge(W / 2, 0)[1]],
};
const windowNow = () => {
  const s = chart.getSchema();
  return {
    lon: s.lon.domain || HOME.lon,
    lat: s.lat.domain || HOME.lat,
  };
};
const levelNow = () => {
  const [lo, hi] = windowNow().lon;
  return (HOME.lon[1] - HOME.lon[0]) / (hi - lo);
};

// A button writes the same domains the wheel does.
const zoomBy = (k) => {
  const level = levelNow() * k;
  if (level < MIN || level > MAX) return;
  const win = windowNow();
  for (const field of ["lon", "lat"]) {
    const [lo, hi] = win[field];
    const mid = (lo + hi) / 2;
    const half = (hi - lo) / 2 / k;
    chart.setDomain(field, [mid - half, mid + half]);
  }
};

const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;flex-wrap:wrap;gap:6px;align-items:center;margin-top:10px;font:12px system-ui";
const readout = document.createElement("span");

const addButton = (label, onclick) => {
  const b = document.createElement("button");
  b.textContent = label;
  b.onclick = onclick;
  b.style.cssText =
    "padding:4px 10px;border:1px solid #BCC9D4;border-radius:6px;background:transparent;color:inherit;cursor:pointer";
  controls.append(b);
};
addButton("Zoom in", () => zoomBy(1.5));
addButton("Zoom out", () => zoomBy(1 / 1.5));
// setDomain(field, null) clears the written domain, and
// the map returns to the view that the projection
// framed.
addButton("Reset", () => {
  chart.setDomain("lon", null);
  chart.setDomain("lat", null);
});
controls.append(readout);
mount(controls);

const show = () => {
  const { lon, lat } = windowNow();
  const z = HOME_ZOOM + Math.log2(levelNow());
  readout.textContent = `z${z.toFixed(1)} · [${((lon[0] + lon[1]) / 2).toFixed(3)}, ${((lat[0] + lat[1]) / 2).toFixed(3)}]`;
};
chart.on("change", show);
show();
```

### Example: A GeoJSON basemap of Vancouver that zooms and pans

A d3.geoMercator() fitted to the GeoJSON frames the first view. Zoom and pan write the lon and lat domains, and Reset clears both domains with setDomain(field, null).

Try: **Scroll** to zoom, and **drag** open map to pan. **Drag** a pin to move it, or **click** open map to add a pin.

```javascript
const W = 520,
  H = 360,
  PAD = 12;

// The home view comes from a projection fitted to the
// GeoJSON. Zoom and pan leave the projection unchanged.
const proj = d3.geoMercator().fitExtent(
  [
    [PAD, PAD],
    [W - PAD, H - PAD],
  ],
  vancouver,
);
const [MIN, MAX] = [0.6, 12];

const chart = Elicit({
  width: W,
  height: H,
  margins: {
    top: 0,
    right: 0,
    bottom: 0,
    left: 0,
  },
  projection: proj,
  data: [
    { lon: -123.1207, lat: 49.2827, place: "Downtown" },
    { lon: -123.156, lat: 49.268, place: "Kitsilano" },
    {
      lon: -123.1,
      lat: 49.263,
      place: "Mount Pleasant",
    },
  ],
  schema: {
    lon: { type: "quantitative" },
    lat: { type: "quantitative" },
    place: { type: "categorical" },
  },
  // A map takes the same view edits as any chart. On a
  // map, the view edits write the lon and lat domains,
  // and the projection moves to show that window.
  view: {
    edits: [
      edit.view.zoom({
        min: MIN,
        max: MAX,
      }),
      edit.view.pan(),
    ],
  },
  marks: [
    geoBasemap({
      geojson: vancouver,
      fill: "#EDF7F8",
      stroke: "#46596B",
      strokeWidth: 0.8,
    }),
    geoPoint({
      size: 7,
      fill: "#50AEB7",
      stroke: "#fff",
      strokeWidth: 1.5,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [
        edit.geo.move(),
        edit.geo.create({
          defaults: { place: "new pin" },
        }),
      ],
    }),
  ],
});
mount(chart.dom());

// `windowNow` returns the window that the map shows:
// the lon and lat domains, or the home view before any
// zoom.
const edge = (x, y) => proj.invert([x, y]);
const HOME = {
  lon: [edge(0, H / 2)[0], edge(W, H / 2)[0]],
  lat: [edge(W / 2, H)[1], edge(W / 2, 0)[1]],
};
const windowNow = () => {
  const s = chart.getSchema();
  return {
    lon: s.lon.domain || HOME.lon,
    lat: s.lat.domain || HOME.lat,
  };
};
const levelNow = () => {
  const [lo, hi] = windowNow().lon;
  return (HOME.lon[1] - HOME.lon[0]) / (hi - lo);
};

// A button writes the same domains the wheel does.
const zoomBy = (k) => {
  const level = levelNow() * k;
  if (level < MIN || level > MAX) return;
  const win = windowNow();
  for (const field of ["lon", "lat"]) {
    const [lo, hi] = win[field];
    const mid = (lo + hi) / 2;
    const half = (hi - lo) / 2 / k;
    chart.setDomain(field, [mid - half, mid + half]);
  }
};

const controls = document.createElement("div");
controls.style.cssText =
  "display:flex;flex-wrap:wrap;gap:6px;align-items:center;margin-top:10px;font:12px system-ui";
const readout = document.createElement("span");

const addButton = (label, onclick) => {
  const b = document.createElement("button");
  b.textContent = label;
  b.onclick = onclick;
  b.style.cssText =
    "padding:4px 10px;border:1px solid #BCC9D4;border-radius:6px;background:transparent;color:inherit;cursor:pointer";
  controls.append(b);
};
addButton("Zoom in", () => zoomBy(1.5));
addButton("Zoom out", () => zoomBy(1 / 1.5));
// setDomain(field, null) clears the written domain, and
// the map returns to the view that the projection
// framed.
addButton("Reset", () => {
  chart.setDomain("lon", null);
  chart.setDomain("lat", null);
});
controls.append(readout);
mount(controls);

const show = () => {
  readout.textContent = `${levelNow().toFixed(1)}×`;
};
chart.on("change", show);
show();
```

## Providing basemap data

`geoBasemap` draws a background map from GeoJSON instead of from the dataset’s rows, so no edit changes the map. Pass the GeoJSON as `geojson`, and pass the same object as `projection.domain` so that the map fills the frame. The examples on the geo pages use Vancouver’s 22 local areas, which the docs provide as `vancouver`. Your app imports or fetches its own file.

### Example: Vancouver's local areas drawn as a basemap

geoBasemap({ geojson }) draws any FeatureCollection, and projection.domain fits the map to the same object. In your app, load the file first: const map = await fetch('…/my-map.geojson').then(r => r.json()).

```javascript
// The docs provide `vancouver`. Your app loads the
// GeoJSON first: const vancouver = await
// fetch("data/vancouver-neighborhoods.json").then(r =>
// r.json());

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
  schema: {},
  marks: [
    geoBasemap({
      geojson: vancouver,
      fill: "#EDF7F8",
      stroke: "#46596B",
      strokeWidth: 0.8,
    }),
  ],
});
mount(chart.dom());
```

## Raster tile basemaps

`geoTile()` draws a raster basemap behind your marks from a tile server’s pyramid of 256 px tiles. Tiles are pre-rendered in Web Mercator, so `geoTile()` requires an unrotated `projection: "mercator"` or a `d3.geoMercator()` instance. Under any other projection, `geoTile()` draws no tiles and logs a warning. Lon/lat marks and `edit.geo.*` edits use the same projection as the tiles, so marks and edits line up with the tiles. Every tile service requires attribution as a licence condition, and `geoTile()` draws the attribution by default. Public OSM tiles are rate-limited, so in production set `url` to your own server or a paid provider.

### Example: Pins on OpenStreetMap

geoTile() draws the basemap from OpenStreetMap tiles in place of geoBasemap, so the chart loads no GeoJSON. A two-corner MultiPoint in projection.domain frames the view.

Try: **Click** to drop a pin, and **drag** a pin to move it. Each pin’s lon and lat appear in the data.

```javascript
const chart = Elicit({
  width: 520,
  height: 360,
  margins: {
    top: 0,
    right: 0,
    bottom: 0,
    left: 0,
  },
  // The projection fits a two-corner lon/lat box, so
  // the chart needs no GeoJSON.
  projection: {
    type: "mercator",
    domain: {
      type: "MultiPoint",
      coordinates: [
        [-123.225, 49.198], // [west, south]
        [-123.023, 49.297], // [east, north]
      ],
    },
  },
  data: [
    { lon: -123.1207, lat: 49.2827, place: "Downtown" },
    { lon: -123.156, lat: 49.268, place: "Kitsilano" },
  ],
  schema: {
    lon: { type: "quantitative" },
    lat: { type: "quantitative" },
    place: { type: "categorical" },
  },
  marks: [
    // `geoTile()` defaults to OSM standard tiles and
    // the OSM attribution.
    geoTile(),

    geoPoint({
      size: 7,
      fill: "#EE7B5E",
      stroke: "#fff",
      strokeWidth: 2,
      channels: {
        lon: { field: "lon" },
        lat: { field: "lat" },
      },
      edits: [
        edit.geo.move(),
        edit.geo.create({
          defaults: { place: "new pin" },
        }),
      ],
    }),
  ],
});
mount(chart.dom());
```

### Example: Tiles under the neighbourhood outlines

geoTile() draws CARTO tiles, and geoBasemap() with fill: 'none' draws the local-area boundaries over the tiles. The geoRect study boxes draw on top of both. opacity: 0.85 dims the tiles so that the boxes stay readable.

Try: **Drag** a study box’s edge to resize the box, or the box’s middle to move the box. **Click** open map to add a box.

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
      name: "study area",
      west: -123.14,
      south: 49.275,
      east: -123.1,
      north: 49.29,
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
    // CARTO's light tiles show less detail than OSM
    // standard. `url` takes any {z}/{x}/{y} server.
    geoTile({
      url: "https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png",
      subdomains: ["a", "b", "c"],
      opacity: 0.85,
      attribution: "© OpenStreetMap · © CARTO",
    }),

    // geoBasemap draws the vector boundaries over the
    // tiles.
    geoBasemap({
      geojson: vancouver,
      fill: "none",
      stroke: "#20555A",
      strokeWidth: 0.8,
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
