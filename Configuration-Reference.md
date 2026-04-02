# Configuration Reference

Kanfei stores runtime configuration in `station_config` (SQLite key/value). Defaults are defined in `backend/app/api/config.py`.

## How Config Is Applied

- Base defaults come from `.env` via `Settings` (`backend/app/config.py`)
- Effective config = DB values overriding defaults
- Settings page writes to `/api/config`
- Most services re-read config each cycle or operation

## Connection Settings

Which keys apply depends on the station's driver type.

- `station_driver_type` (string, default `"legacy"`) — driver to use for hardware communication
- `serial_port` (string) — serial device path (serial drivers only)
- `baud_rate` (int, commonly `2400` or `19200`) — serial baud rate (serial drivers only)
- `poll_interval` (seconds)

Network driver keys (`station_ip`, `station_port`) will be added as network driver issues land.

## Location

- `latitude` / `longitude` / `elevation`
- `setup_complete` (bool)

## Units and Display

- `temp_unit` (`F`/`C`)
- `pressure_unit` (`inHg`/`hPa`/`mb`)
- `wind_unit` (`mph`/`kph`/`knots`)
- `rain_unit` (`in`/`mm`)
- `station_timezone` (IANA timezone string or empty)

## UI Preferences

Persisted server-side so they survive browser resets:

- `ui_theme` (`dark`/`light`/`classic`)
- `ui_sidebar_collapsed` (bool)
- `ui_timezone` (`auto` or IANA timezone)
- `ui_weather_bg_enabled` (bool)
- `ui_weather_bg_intensity` (int, 0–100)
- `ui_weather_bg_transparency` (int, 0–100)
- `ui_dashboard_layout` (JSON string — drag/resize grid state)

## Forecast / NWS / METAR

- `nws_enabled` (bool)
- `metar_enabled` (bool)
- `metar_station` (string)

## Alerts

- `alert_thresholds` (JSON string array)

## Upload Services

Weather Underground:
- `wu_enabled`
- `wu_station_id`
- `wu_station_key`
- `wu_upload_interval`

CWOP/APRS:
- `cwop_enabled`
- `cwop_callsign`
- `cwop_upload_interval`

## Nowcast

Core:
- `nowcast_enabled`
- `nowcast_disclaimer_accepted`
- `nowcast_mode` (`local` or `remote` — see [Nowcast System](Nowcast-System))
- `nowcast_remote_url` (URL of remote nowcast service, used when mode is `remote`)
- `nowcast_remote_api_key` (API key for remote nowcast service authentication)
- `nowcast_model` (default `claude-haiku-4-5-20251001`)
- `nowcast_interval`
- `nowcast_horizon`
- `nowcast_max_tokens`
- `nowcast_radius`
- `nowcast_knowledge_auto_accept_hours`

Data sources:
- `nowcast_radar_enabled`
- `nowcast_nearby_iem_enabled`
- `nowcast_nearby_wu_enabled`
- `nowcast_wu_api_key`
- `nowcast_nearby_max_iem`
- `nowcast_nearby_max_wu`
- `nowcast_nearby_aprs_enabled`
- `nowcast_nearby_max_aprs`


## Spray Advisor

- `spray_enabled`
- `spray_ai_enabled`

## Telegram Bot

- `bot_telegram_enabled` (bool) — master enable/disable
- `bot_telegram_token` (string) — bot API token from @BotFather
- `bot_telegram_chat_id` (string) — comma-separated chat IDs to respond to
- `bot_telegram_commands` (string, default `"current,status,help"`) — comma-separated enabled commands
- `bot_telegram_notifications` (string, default `"nowcast,alerts"`) — comma-separated notification types
- `bot_telegram_last_error` (string, read-only) — last error message, auto-populated

See [Telegram Bot](Telegram-Bot) for setup guide.

## Discord Bot

- `bot_discord_enabled` (bool) — master enable/disable
- `bot_discord_token` (string) — bot token from Discord Developer Portal
- `bot_discord_guild_id` (string) — target server ID for slash command registration
- `bot_discord_channel_id` (string) — comma-separated channel IDs for notifications
- `bot_discord_commands` (string, default `"current,status,help"`) — comma-separated enabled commands
- `bot_discord_notifications` (string, default `"nowcast,alerts"`) — comma-separated notification types
- `bot_discord_last_error` (string, read-only) — last error message, auto-populated

See [Discord Bot](Discord-Bot) for setup guide.

## Map

- `map_enabled` (bool) — enable interactive weather map view
- `map_isobar_interval` (int, default `1`) — pressure contour interval in hPa
- `map_default_layer` (string, default `"Roads"`) — default base layer (`Roads`, `Map`, `Satellite`, `Terrain`)
- `map_max_radius` (int, default `450`) — maximum station search radius in miles

## Rain Tracking

- `rain_yesterday` (float — automatically updated at midnight reset)

## Backup

- `backup_enabled` (bool) — enable automatic scheduled backups
- `backup_interval_hours` (int) — hours between automatic backups
- `backup_retention_count` (int) — maximum number of backups to keep
- `backup_directory` (string) — directory for backup archives
- `backup_last_success` (ISO timestamp, read-only)
- `backup_last_error` (string, read-only)

## Usage / Budget

- `anthropic_admin_api_key`
- `usage_budget_monthly_usd`
- `usage_budget_auto_pause`
- `usage_budget_paused`

## CORS

Controlled via environment variable (not in `station_config`):

- `KANFEI_CORS_ORIGINS` (env var, default `""`) — comma-separated list of allowed cross-origin domains. Empty means same-origin only, which is correct for the default deployment where the frontend is served by the same uvicorn instance.

## Notes

- Admin API endpoints require session or API key authentication. Public weather data endpoints (`/api/current`, `/api/history`, `/api/forecast`, `/api/astronomy`, `/api/nowcast`) are unauthenticated. See [Security and Networking](Security-and-Networking) for details.
- `GET /api/config` masks sensitive values (bot tokens, API keys). Full values are accepted on write but never echoed back.
- Hardware operations (archive sync, calibration writes, rain resets) are available through dedicated API endpoints and IPC commands. Not all operations are supported by all hardware — the driver declares its capabilities, and the UI adapts accordingly.
- Some config changes are immediate; connection parameter changes may require reconnect.
