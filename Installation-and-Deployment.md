# Installation and Deployment

This page covers practical deployment options.

## Option A: Manual Service on Linux (Recommended for self-hosting)

### 1. Prepare app

```bash
git clone https://github.com/cnighswonger/kanfei.git
cd kanfei
python station.py setup
```

### 2. Configure environment

Edit `.env`:

- `KANFEI_SERIAL_PORT` (serial stations only)
- `KANFEI_BAUD_RATE` (serial stations only)
- `KANFEI_LATITUDE`
- `KANFEI_LONGITUDE`
- `KANFEI_ELEVATION_FT`

Network stations (Ecowitt, Tempest, WeatherLink Live, Ambient) are configured through the setup wizard or Settings UI rather than `.env`.

### 3. Run directly (simple mode)

```bash
python station.py run
```

For production, run this under a process manager/systemd.

### 4. Systemd service (optional)

The repo includes a sample unit file at `kanfei.service`:

```bash
sudo cp kanfei.service /etc/systemd/system/kanfei.service
sudo systemctl daemon-reload
sudo systemctl enable --now kanfei
```

Edit `Environment=` values in the unit file for your hardware/location before enabling it.

## Option B: Debian Package (if using release artifacts)

Download the latest `.deb` from the [releases page](https://github.com/cnighswonger/kanfei/releases):

```bash
wget https://github.com/cnighswonger/kanfei/releases/download/v0.1.0-beta26/kanfei_0.1.0.beta26_all.deb
sudo apt install ./kanfei_0.1.0.beta26_all.deb
```

The installer creates a Python virtual environment, installs all dependencies, and starts the services. The setup wizard guides you through hardware detection on first launch.

Configuration file: `/etc/kanfei/kanfei.conf`

Verify and manage services:

```bash
sudo systemctl status kanfei-logger kanfei-web
sudo systemctl restart kanfei-logger kanfei-web
```

## Option C: Windows Service (Windows 10+)

### 1. Prepare app

```powershell
git clone https://github.com/cnighswonger/kanfei.git
cd kanfei
python station.py setup
```

### 2. Configure environment

Edit `.env`:

- `KANFEI_SERIAL_PORT` — use Windows COM port name (e.g. `COM3`; check Device Manager > Ports)
- `KANFEI_BAUD_RATE` (serial stations only)
- `KANFEI_LATITUDE`
- `KANFEI_LONGITUDE`
- `KANFEI_ELEVATION_FT`

Network stations (Ecowitt, Tempest, WeatherLink Live, Ambient) are configured through the setup wizard or Settings UI.

### 3. Install services

Run from an **Administrator** PowerShell or Command Prompt:

```powershell
python station.py install-service
```

This installs two Windows services via [WinSW](https://github.com/winsw/winsw):

| Service ID | Display Name | Role |
|------------|-------------|------|
| `KanfeiLogger` | Kanfei Weather Logger | Owns station connection, polls sensors, writes to SQLite, exposes IPC |
| `KanfeiWeb` | Kanfei Weather Web | FastAPI dashboard on port 8000 (depends on KanfeiLogger) |

The installer downloads WinSW automatically (no Python dependencies required), generates service XML configs under `tools/winsw/`, and creates a `logs/` directory for service output.

Both services are registered with **auto-start** (launch on boot) and **auto-restart** on crash (escalating delay: 5s, 10s, 30s).

### 4. Start services

```powershell
net start KanfeiLogger
net start KanfeiWeb
```

Or reboot — the services start automatically.

### 5. Manage services

```powershell
# Query status
python station.py service-status

# Windows native tools
sc query KanfeiLogger
sc query KanfeiWeb
services.msc                          # GUI
```

### 6. Uninstall services

```powershell
python station.py uninstall-service
```

Stops both services and removes them from the Windows service registry.

### Service logs

Logs are written to `<repo>/logs/` with automatic rotation (10 MB per file, 5 files retained).

## Option D: Container-Oriented Setup

The repo includes a `docker-compose.yml` and `Dockerfile`.
Use this if your environment standardizes on container deployment. For serial stations, configure serial device pass-through appropriately. Network stations require no special container configuration beyond network access.

## Operational Notes

- Logger daemon must retain exclusive ownership of the station connection; avoid multiple processes touching the same serial device or polling the same network station.
- For serial stations on Linux, ensure the runtime user has access to the serial device (commonly `dialout` group on Debian/Ubuntu). On Windows, the COM port is accessed by the service account (LocalSystem by default).
- SQLite file location is controlled by config (`db_path`), and should be included in backups.
- Prefer graceful restarts after major config/network changes.

## Backup and Restore

Kanfei includes a built-in backup system. Enable automatic backups in **Settings > Backup**, or use the CLI:

```bash
python station.py backup
python station.py restore --input /path/to/backup.tar.gz
```

Also back up your configuration file (`.env` or `/etc/kanfei/kanfei.conf`) separately — it is not included in the backup archive.

See [Backup and Restore Playbook](Backup-and-Restore-Playbook) for full details.
