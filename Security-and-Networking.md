# Security and Networking

Kanfei is typically deployed on a trusted LAN/self-hosted environment. This page covers hardening basics.

## Network Exposure

Default app bind is `0.0.0.0:8000`.

Recommendations:
1. Restrict inbound access at firewall/router.
2. Prefer reverse proxy with TLS if exposing beyond LAN.
3. Avoid direct internet exposure of raw app port.

## Reverse Proxy Considerations

If using nginx/caddy/traefik:
- forward HTTP traffic to app backend
- pass WebSocket upgrade headers for `/ws/live`
- set sane timeouts for long-lived WS connections

## Secrets and Sensitive Config

Sensitive values include:
- API keys (`nowcast_api_key`, `anthropic_admin_api_key`, WU keys)
- station identifiers and callsigns (context-dependent)

Handling guidance:
- restrict filesystem permissions on `.env` and DB
- avoid sharing full config exports publicly
- rotate keys if leaked

## Authentication Model

Current repo implementation focuses on local/self-host operation and does not implement a full authN/authZ layer for API routes.

If exposing beyond trusted networks, place an authentication layer at the proxy boundary (VPN, SSO proxy, or HTTP auth gateway).

## Host Security

Baseline host hardening:
- run under non-root service user
- keep OS and dependencies patched
- minimize open ports
- isolate service account privileges

## Hardware Device Access

- **Serial stations**: Grant device access via group membership (for example `dialout` on Debian/Ubuntu). Do not run broad privileged processes unnecessarily.
- **Network stations**: Ensure the station's network port is accessible from the Kanfei host. Consider isolating IoT/weather station devices on a dedicated VLAN or subnet with appropriate firewall rules.

## Data Protection

Primary at-rest data:
- weather/time-series DB
- configuration values in `station_config`
- optional custom asset uploads

Recommendations:
- encrypted disk or encrypted backup target
- regular backup validation restores
- retention policies to limit unnecessary data growth

## Availability and Recovery

- Use service manager restarts for crash recovery.
- Keep backup/restore steps documented and tested.
- Monitor critical endpoints (`/api/station`, `/api/current`) for freshness.
