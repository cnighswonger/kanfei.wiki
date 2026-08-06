# 3D Pressure Field

The Pressure page is an exploratory 3D visualization of the pressure field
around the configured station. It is available when the Map feature is enabled.
Open it from the **Pressure** item in the sidebar.

## What It Shows

Kanfei interpolates nearby station pressure observations into a grid. The grid
is rendered as a Three.js surface: lower pressure appears as wells and higher
pressure as ridges. Station markers remain selectable so the source observations
can be inspected.

The visualization is not a numerical weather model and should not replace an
official forecast or warning.

## Layers

The Layers panel can enable:

- **Radar** — IEM NEXRAD tiles draped over the pressure surface
- **Temperature** — interpolated temperature coloring above the surface
- **Flow** — pressure-gradient streamlines, with an optional Coriolis rotation
  approximation
- **Vorticity** — a wind-field rotation overlay
- **Convergence/divergence** — a wind-field convergence overlay

Radar imagery refreshes approximately every five minutes. The surface can be
rotated, zoomed, and set to auto-rotate. Layer opacity controls are available
for radar and the diagnostic overlays.

## Screenshots

<a href="images/pressure-field-overview.png" target="_blank"><img src="images/pressure-field-overview.png" alt="3D Pressure Field overview with radar and station markers"></a>

<a href="images/pressure-field-radar-flow.png" target="_blank"><img src="images/pressure-field-radar-flow.png" alt="3D Pressure Field with radar and flow layers"></a>

<a href="images/pressure-field-perspective.png" target="_blank"><img src="images/pressure-field-perspective.png" alt="3D Pressure Field rotated perspective"></a>

## API

The page loads its data from the public endpoint:

```text
GET /api/map/pressure-grid
```

The response contains the interpolated grid, geographic bounds, pressure range,
station markers, and the configured display units. The endpoint is available
when `map_enabled` is true.

See [Map View](Map-View) for the conventional 2D map and [API Reference](API-Reference)
for the complete endpoint list.
