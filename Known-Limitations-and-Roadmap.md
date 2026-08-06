# Known Limitations and Roadmap

This page summarizes current limitations and near-term evolution themes based on repository code and docs.

## Current Limitations

## Multi-hardware drivers are in testing

The driver abstraction layer (`StationDriver` ABC) is in place. Davis legacy and
Vantage protocol drivers are implemented, including a growing set of Vantage
console controls. WeatherLink Live, WeatherLink IP, Ecowitt, Ambient, and
WeatherFlow Tempest drivers are also present, but hardware validation and feature
coverage remain uneven — see [Supported Hardware](Supported-Hardware).

## Single-node SQLite architecture

SQLite is appropriate for self-hosted single-instance deployments, but requires operational care for long-term retention and backup discipline.

## Security model is LAN/self-host oriented

Built-in session authentication and API key support protect all admin endpoints. However, Kanfei does not include TLS — HTTPS should be provided via a reverse proxy for any non-trusted-LAN deployment. See [Security and Networking](Security-and-Networking).

## External dependency sensitivity

Optional capabilities depend on third-party services and network availability:
- NWS/forecast data
- AI nowcast provider API
- WU/CWOP uploads

## Feature maturity varies

Core polling/dashboard paths are mature relative to some optional advanced workflows.

## Roadmap Signals in Repo Docs

Repository history indicates active work around:
- hardware validation and capability-specific controls
- pressure-field and radar visualization
- data quality, archive backfill, calibration, and operational safety
- community testing for non-legacy drivers

Notable references:
- `docs/DRIVER_ROADMAP.md` — full hardware driver roadmap with protocol details
- `docs/HARDWARE_TEST_PLAN.md` — field testing checklist for new drivers
- Hardware testing issues: [#1](https://github.com/cnighswonger/kanfei/issues/1) (Vantage), [#2](https://github.com/cnighswonger/kanfei/issues/2) (Ecowitt), [#3](https://github.com/cnighswonger/kanfei/issues/3) (Tempest), [#4](https://github.com/cnighswonger/kanfei/issues/4) (Ambient), [#5](https://github.com/cnighswonger/kanfei/issues/5) (WL Live), [#6](https://github.com/cnighswonger/kanfei/issues/6) (WL IP)

## Practical Guidance for Operators

- Treat optional integrations as additive, not required for core station logging.
- Use backups and runbook practices before major upgrades.
- Keep a staging test path for higher-risk changes.

## Practical Guidance for Contributors

- Verify feature claims against code paths before documenting.
- Keep wiki updates synchronized with API/config changes.
- Prioritize test coverage for protocol parsing and critical service behaviors.
- New hardware drivers should implement the `StationDriver` ABC and follow the test plan in `docs/HARDWARE_TEST_PLAN.md`.

## Change Management Note

Given active development, prefer "as implemented" wording in docs and avoid assuming roadmap completion without matching code evidence.
