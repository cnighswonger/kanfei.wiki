# API Reference

Base path: `/api`
Live stream: `/ws/live`

## Authentication

Kanfei uses a two-tier API. **Public** endpoints (weather data) require no authentication. **Admin** endpoints (configuration, management, secrets) require a valid session or API key.

- `POST /api/auth/setup-admin` — create the initial admin account (only works when no users exist)
- `POST /api/auth/login` — authenticate; returns `knf_session` cookie
- `POST /api/auth/logout` — revoke current session
- `GET /api/auth/me` — current user info or `setup_required` flag
- `POST /api/auth/change-password` — update admin password
- `POST /api/auth/api-keys` — generate new API key (full key shown once)
- `GET /api/auth/api-keys` — list API keys (prefix and metadata only)
- `DELETE /api/auth/api-keys/{id}` — revoke an API key

Admin endpoints return **401** if unauthenticated or **403** if insufficient permissions. Authenticate via session cookie (browser) or `Authorization: Bearer knf_...` header (scripts).

## Current and History (public)

- `GET /api/current`
Latest sensor reading + derived values.

- `GET /api/history?sensor=<id>&start=<iso>&end=<iso>&resolution=<raw|5m|hourly|daily>`
Time-series sensor data.

- `GET /api/export?...`
CSV export for a selected range/resolution.

## Forecast and Astronomy (public)

- `GET /api/forecast`
- `GET /api/astronomy`

## Station / Setup / Config

Public:
- `GET /api/station` — station info and connection status
- `GET /api/setup/status` — setup completion state

Admin:
- `POST /api/station/sync-time`
- `GET /api/setup/serial-ports`
- `POST /api/setup/probe`
- `POST /api/setup/auto-detect`
- `POST /api/setup/complete`
- `POST /api/setup/reconnect`
- `GET /api/config/flags` — public feature-flag state used by the frontend
- `GET /api/config` — returns config with secrets masked
- `PUT /api/config`

## Station Diagnostics and Controls (admin unless noted)

- `GET /api/station/drivers` — driver catalog used by setup
- `GET /api/station/signal-quality` — console reception diagnostics
- `GET /api/station/barometer-calibration`
- `POST /api/station/barometer-calibration` — Vantage `BAR=` calibration
- `GET /api/station/barometer-reference` — nearby METAR reference observations
- `GET /api/station/calibration` — Vantage temperature/humidity offsets
- `POST /api/station/calibration`
- `POST /api/station/calibration/clear`
- `GET /api/station/location`
- `POST /api/station/location` — write the configured location to a Vantage console
- `GET /api/station/highs-lows` — console-maintained extremes
- `GET /api/station/rain-preflight`
- `POST /api/station/yearly-rain` — requires `confirm=OVERWRITE`; irreversible
- `GET /api/station/archive-preflight`
- `POST /api/station/clear-archive` — requires `confirm=CLEAR`; irreversible

## Hardware Control (admin)

These endpoints are capability-gated — availability depends on the connected station's driver. Not all hardware supports all operations.

- `GET /api/weatherlink/config`
- `POST /api/weatherlink/config`
- `POST /api/weatherlink/clear-rain-daily`
- `POST /api/weatherlink/clear-rain-yearly`
- `POST /api/weatherlink/force-archive`

## Output Formats (public)

- `GET /api/metar` — METAR-formatted string from current conditions (requires `metar_enabled`)
- `GET /api/aprs` — APRS-formatted weather packet string (requires CWOP configuration)
- `GET /api/public/weather` — public weather data endpoint

## Backgrounds (admin)

Custom weather background image management:

- `GET /api/backgrounds` — list which scenes have custom images
- `POST /api/backgrounds/{scene}` — upload image for a scene (max 5 MB; jpg/png/webp)
- `DELETE /api/backgrounds/{scene}` — remove custom image for a scene

Valid scenes: `clear-day`, `clear-night`, `dawn`, `dusk`, `rain`, `rain-night`, `storm`, `snow`.

## Map Data (public)

Interactive map station observations, alert polygons, and isobar contours. Requires `map_enabled`.

- `GET /api/map/nearby-stations?radius=<mi>&limit=<n>&zoom=<z>` — nearby station observations (IEM ASOS, APRS/CWOP) within radius, thinned for zoom level
- `GET /api/map/alerts` — NWS alert polygons for the station's location
- `GET /api/map/isobars` — pressure isobar contours computed via IDW interpolation of nearby station data
- `GET /api/map/pressure-grid` — interpolated pressure grid and station markers for the 3D Pressure view

## Public Weather Schema

`GET /api/public/weather` returns a versioned JSON document containing station metadata,
current conditions in both imperial and metric units, daily extremes, and
`meta.api_version`. See the [Public Weather Data Schema](https://github.com/cnighswonger/kanfei/blob/main/docs/api/public-weather-schema-v1.md)
in the application repository for the canonical response shape.

## Nowcast

Public:
- `GET /api/nowcast`

Admin:
- `POST /api/nowcast/generate`
- `GET /api/nowcast/status`
- `GET /api/nowcast/presets`
- `GET /api/nowcast/alerts`

Additional endpoints (local mode with full package only):
- `GET /api/nowcast/history`
- `GET /api/nowcast/knowledge`
- `PUT /api/nowcast/knowledge/{id}`
- `GET /api/nowcast/verifications`
- `GET /api/nowcast/radar`
- `GET /api/nowcast/radar/{id}`

## Spray Advisor (admin)

- `GET /api/spray/products`
- `POST /api/spray/products`
- `PUT /api/spray/products/{id}`
- `DELETE /api/spray/products/{id}`
- `POST /api/spray/products/reset-presets`

- `GET /api/spray/schedules`
- `POST /api/spray/schedules`
- `PUT /api/spray/schedules/{id}`
- `DELETE /api/spray/schedules/{id}`
- `PUT /api/spray/schedules/{id}/status`
- `POST /api/spray/schedules/{id}/evaluate`
- `POST /api/spray/schedules/{id}/outcome`

- `POST /api/spray/evaluate`
- `GET /api/spray/conditions`
- `GET /api/spray/outcomes`
- `GET /api/spray/products/{id}/outcomes`
- `GET /api/spray/products/{id}/stats`

## Telegram Bot (admin)

- `POST /api/telegram/test` — send a test message using saved token and chat ID; returns success/error (token sanitized from errors)

## Discord Bot (admin)

- `POST /api/discord/test` — send a test message to a channel; accepts `token` and `channel_id` in request body; returns success/error (token sanitized from errors)

## Backup (admin)

- `POST /api/backup` — trigger a backup, returns manifest
- `GET /api/backup/list` — list existing backups
- `GET /api/backup/download/{name}` — download a backup archive
- `POST /api/backup/restore` — upload and restore a backup (requires `confirm=RESTORE`)
- `DELETE /api/backup/{name}` — delete a backup

## Usage and DB Admin (admin)

- `GET /api/usage/local`
- `GET /api/usage/status`
- `GET /api/usage/anthropic`
- `GET /api/usage/anthropic/cost`

- `GET /api/db-admin/stats`
- `GET /api/db-admin/export/backup`
- `GET /api/db-admin/export/json/{table}`
- `DELETE /api/db-admin/purge/{table}`
- `DELETE /api/db-admin/purge-all`
- `POST /api/db-admin/compact`

## Logs (admin)

- `GET /api/logs?level=WARNING&limit=100` — recent log entries from the in-memory ring buffer (WARNING+ by default)

## Channel Mute Status

- `GET /api/mute/status` — muted sensor-reporting channels for authenticated operators;
  anonymous callers receive an empty list

## WebSocket (`/ws/live`, public)

Behavior:
- Server sends initial `connection_status` message.
- Server relays IPC messages from logger daemon to connected clients.
- Client may send `{ "type": "ping" }`; server replies `{ "type": "pong" }`.

Common event types observed:
- `connection_status`
- `sensor_update`
- alert events (for threshold notifications)
