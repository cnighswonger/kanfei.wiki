# Troubleshooting

## UI Loads but No Live Weather Data

Check:
1. Logger daemon is running.
2. Station is connected and powered.
3. Connection parameters are correct (serial port/baud for serial stations, IP/port for network stations).
4. `/api/station` reports `connected: true`.

If web app is up but logger is down, Kanfei runs in degraded mode.

## Serial Port Permission Errors (Linux)

Typical fix (for serial-connected stations):

```bash
sudo usermod -aG dialout <service-user>
```

Then re-login/restart service so group changes apply.

## Wrong Connection Parameters

List available ports via setup API/UI and re-run probe/auto-detect.

- `GET /api/setup/serial-ports` (serial stations)
- `POST /api/setup/probe`
- `POST /api/setup/auto-detect`

## Station Commands Timeout

Hardware operations can contend with poll cycles and may take longer on some station types. Retry command, and verify logger health.

## Network Station Unreachable

For WiFi/network stations (Ecowitt, Tempest, WeatherLink Live, Ambient):
- verify station IP is reachable (`ping`)
- check that the station is on the same network/VLAN as the Kanfei host
- ensure no firewall is blocking the station's port
- check if the station's IP changed (DHCP lease renewal)

See [Hardware and Connection Troubleshooting](Serial-and-Hardware-Troubleshooting) for detailed network troubleshooting.

## WebSocket Not Updating

Check browser dev tools and backend logs:
- WebSocket path is `/ws/live`
- Proxy (if used) must pass WebSocket upgrade headers
- Logger IPC must be reachable by web app

## Nowcast Not Generating

Verify:
- `nowcast_enabled=true`
- valid `nowcast_api_key`
- budget settings not auto-paused (`usage_budget_paused`)
- location coordinates configured

Inspect:
- `/api/usage/status`
- `/api/nowcast`
- `/api/nowcast/history`

## Upload Integrations Not Sending

For WU/CWOP:
- credentials/callsign configured
- feature enabled (`wu_enabled` / `cwop_enabled`)
- upload interval sane
- internet connectivity available

## Database Growth / Performance

Use DB admin endpoints to compact or purge old data where appropriate:
- `POST /api/db-admin/compact`
- `DELETE /api/db-admin/purge/{table}`
- `DELETE /api/db-admin/purge-all`

Back up before destructive actions.
