# Map View

The Map View is an interactive full-page weather map that displays nearby station observations, pressure isobars, and NWS alert polygons centered on your station's location.

## Enabling

Enable the map in **Settings > Features** by toggling `map_enabled`, or via the API:

```bash
curl -s -X PUT "$BASE/api/config" \
  -H "Content-Type: application/json" \
  -d '[{"key":"map_enabled","value":true}]'
```

Once enabled, the Map page appears in the sidebar navigation.

## Features

### Station Observations

The map displays nearby weather stations from two data sources:

- **IEM ASOS/COOP** — airport and cooperative observer stations via the Iowa Environmental Mesonet API
- **APRS/CWOP** — citizen weather observer stations via APRS-IS

Each station is shown as a colored pill badge displaying the selected metric (temperature, wind speed, or precipitation). Stations load dynamically based on zoom level — zooming in shows more stations in a tighter area, zooming out shows fewer stations across a wider region.

### Pressure Isobars

Pressure contour lines are computed server-side using IDW (inverse distance weighting) interpolation of nearby station barometric readings, with marching squares contour extraction. Isobars are drawn at configurable intervals (default 1 hPa) with halo outlines for contrast against any base layer. Even-hPa levels are labeled inline.

### NWS Alert Polygons

Active NWS weather alerts for the station area are drawn as color-coded polygons on the map, categorized by severity. Alerts refresh every 2 minutes.

### Controls

- **Base layer**: Roads (default), Map, Satellite, Terrain
- **Display mode**: Temperature, Wind, or Precipitation — controls what value is shown on station badges
- **Isobars**: Toggle pressure contour overlay
- **Alerts**: Toggle NWS alert polygon overlay

## 3D Pressure Field

When `map_enabled` is active, the sidebar also exposes the **Pressure** page. It
renders the `/api/map/pressure-grid` result as an interactive Three.js surface:

- pressure lows and ridges appear as an elevated, color-coded surface
- station markers can be selected for local observations
- IEM NEXRAD tiles can be draped over the surface
- optional temperature, gradient-flow, vorticity, and convergence/divergence layers
  can be enabled from the Layers panel
- gradient flow can include an optional Coriolis rotation approximation
- the view supports orbit controls, zoom, and automatic rotation

This is an exploratory visualization of interpolated nearby-station data, not a
numerical weather model or a replacement for an official forecast.

### Zoom and Coverage

- Minimum zoom: level 7 (~450 mile radius)
- Maximum station density increases as you zoom in
- Server-side spatial thinning ensures even station distribution at every zoom level

## Configuration

| Key | Default | Description |
|-----|---------|-------------|
| `map_enabled` | `false` | Enable the Map page |
| `map_isobar_interval` | `1` | Isobar contour interval (hPa) |
| `map_default_layer` | `"Roads"` | Default base map layer |
| `map_max_radius` | `450` | Maximum station search radius (miles) |

## API Endpoints

All map endpoints are public (no authentication required) when the map is enabled:

- `GET /api/map/nearby-stations` — station observations within radius
- `GET /api/map/alerts` — NWS alert polygons
- `GET /api/map/isobars` — pressure isobar contour data
- `GET /api/map/pressure-grid` — gridded pressure data for the 3D Pressure page

See [API Reference](API-Reference) for details.

## Caching

- Station and isobar data are cached for 5 minutes
- NWS alerts refresh every 2 minutes
- APRS/CWOP stations have a 2-hour TTL in the persistent disk cache

## Screenshots

See the [Screenshots](Screenshots#map-view) page for visual examples.
