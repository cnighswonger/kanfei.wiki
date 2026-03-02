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

- hardware type and connection parameters (serial port or network address)
- location (lat/lon/elevation)
- units and selected options

The wizard auto-detects connected station hardware when possible.

## No Hardware Connected

Kanfei can still start in degraded mode:

- UI and routes are available
- live sensor values will be empty/placeholder
- station-dependent actions may fail until hardware is connected

## Useful Commands

```bash
python station.py dev      # backend + frontend dev server
python station.py test     # backend tests
python station.py status   # environment readiness
python station.py clean    # remove build artifacts/venv/node_modules
python station.py backup   # create a backup archive
python station.py restore  # restore from a backup archive
```

## Related Pages

- [Supported Hardware](Supported-Hardware)
- [Installation and Deployment](Installation-and-Deployment)
- [Troubleshooting](Troubleshooting)
- [Hardware and Connection Troubleshooting](Serial-and-Hardware-Troubleshooting)
