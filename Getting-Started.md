# Getting Started

This page gets Kanfei running locally with the least friction.

## Prerequisites

- Python `3.10+`
- Node.js `18+`
- npm
- Optional: connected weather station (see [Supported Hardware](Supported-Hardware))

## Quick Start

### 1. Clone the Repo

```bash
git clone https://github.com/cnighswonger/kanfei.git
cd kanfei
```

### 2. Setup Dependencies

```bash
python station.py setup
```

What this does:

- Creates `backend/.venv`
- Installs backend dependencies
- Installs frontend dependencies
- Builds frontend assets
- Creates `.env` from `.env.example` if missing

### 3. Run the Application

```bash
python station.py run
```

Open:

- `http://localhost:8000`

## First-Run Behavior

Kanfei checks setup state from the database. If setup is incomplete, the UI opens a setup wizard to collect:

- **admin account** — username and password (created once; required for all configuration and management)
- hardware type and connection parameters (serial port or network address)
- location (lat/lon/elevation)
- units and selected options

The wizard auto-detects connected station hardware when possible. After setup, you'll need to log in to access Settings and other admin features. Weather data pages (Dashboard, History, Forecast, Astronomy) are always publicly accessible.

## No Hardware Connected

Kanfei can still start in degraded mode:

- UI and routes are available
- live sensor values will be empty/placeholder
- station-dependent actions may fail until hardware is connected

## Platform Notes

Kanfei runs on Linux, macOS, and Windows 10+. A few things vary by platform:

- **Serial port names** — Linux: `/dev/ttyUSB0`, macOS: `/dev/tty.usbserial-XXXX`, Windows: `COM3` (check Device Manager > Ports)
- **Production service** — Linux: systemd (`kanfei.service`), Windows: `python station.py install-service` (uses WinSW)
- **Windows restore paths** — in Git Bash, use forward slashes or quote paths: `python station.py restore --input "C:/Users/you/backups/kanfei-backup.tar.gz"`

See [Installation and Deployment](Installation-and-Deployment) for full service setup on each platform.

## Useful Commands

```bash
python station.py dev              # backend + frontend dev server
python station.py test             # backend tests
python station.py status           # environment readiness
python station.py clean            # remove build artifacts/venv/node_modules
python station.py backup           # create a backup archive
python station.py restore          # restore from a backup archive
python station.py install-service  # install as Windows service (Windows only)
python station.py service-status   # check Windows service state (Windows only)
```

## Related Pages

- [Supported Hardware](Supported-Hardware)
- [Installation and Deployment](Installation-and-Deployment)
- [Troubleshooting](Troubleshooting)
- [Hardware and Connection Troubleshooting](Serial-and-Hardware-Troubleshooting)
