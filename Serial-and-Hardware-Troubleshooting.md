# Hardware and Connection Troubleshooting

This guide covers logger daemon, station connectivity, and hardware control issues for all supported station types.

## General: Check Station Status

Use the station endpoint first:

```bash
curl -s http://localhost:8000/api/station | jq .
```

If `connected=false` and no recent polling timestamps, the logger is not successfully communicating with the station. Review connection parameters for your hardware type below.

## Serial Stations (Davis Legacy, Vantage Pro/Pro2, Vue)

### Confirm Device Presence

On Linux, verify expected serial device path exists:

```bash
ls -l /dev/ttyUSB* /dev/ttyS* 2>/dev/null
```

If nothing appears, check cable/adapter, power, and kernel device detection.

### Verify Permissions

Ensure runtime user can read/write serial device.

Typical Debian/Ubuntu pattern:

```bash
sudo usermod -aG dialout <user>
```

Re-login or restart service after group change.

### Validate Port/Baud Configuration

Kanfei supports probe/autodetect endpoints.

```bash
curl -s http://localhost:8000/api/setup/serial-ports | jq .
curl -s -X POST http://localhost:8000/api/setup/probe \
  -H "Content-Type: application/json" \
  -d '{"port":"/dev/ttyUSB0","baud_rate":2400}' | jq .
```

Try common baud rates (`2400` for legacy, `19200` for Vantage) if uncertain.

### Common Serial Failures

**Timeouts / no data:**
- wrong device path
- wrong baud rate
- cable/adapter instability
- port already in use by another process

**CRC / packet integrity errors:**
- line noise / poor adapter quality
- unstable power
- physical connection quality

## Network Stations (Ecowitt, WeatherLink Live, Tempest, Ambient)

### Verify Network Reachability

Confirm the station's IP address is reachable from the Kanfei host:

```bash
ping <station-ip>
curl -s http://<station-ip>:<port>/ 2>&1 | head -5
```

### Common Network Failures

**Connection refused / timeout:**
- station not powered on or not connected to WiFi
- wrong IP address (check DHCP lease or station's app/display)
- firewall blocking the port between Kanfei host and station
- station on a different VLAN/subnet

**Intermittent drops:**
- weak WiFi signal at the station
- DHCP lease expiration changing the station's IP (use a static lease or reservation)
- network congestion or interference

### Station Discovery

Some station types support network auto-discovery. If manual IP entry doesn't work, try the auto-detect endpoint:

```bash
curl -s -X POST http://localhost:8000/api/setup/auto-detect | jq .
```

## Hardware Control Endpoints

Hardware control operations vary by station type and driver capabilities. Not all stations support all operations.

```bash
# Check what your station supports via /api/station capabilities field
curl -s http://localhost:8000/api/station | jq .capabilities
```

If hardware control commands fail:
- verify logger is running and station is connected
- check that the operation is supported by your hardware (see [Supported Hardware](Supported-Hardware))
- retry once, then inspect logs

## Reconnect Workflow

From API:

```bash
curl -s -X POST http://localhost:8000/api/setup/reconnect | jq .
```

From UI: Settings/Setup controls can trigger reconnect after config changes.

## Logging Focus Areas

Review logs for:
- logger daemon startup and auto-connect results
- station detect/type output
- poller warnings (timeouts, CRC, connection errors)
- reconnect attempts and errors

## Escalation Checklist

Collect before requesting support:
- station model and firmware version
- connection method (serial adapter chipset, or network IP/port)
- configured driver type and connection parameters
- `/api/station` output
- relevant log excerpts around failure window

## Related Pages

- [Supported Hardware](Supported-Hardware)
- [Troubleshooting](Troubleshooting)
- [Operations Runbook](Operations-Runbook)
- [API Examples](API-Examples)
