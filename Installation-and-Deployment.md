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
wget https://github.com/cnighswonger/kanfei/releases/download/v0.1.0-beta3/kanfei_0.1.0.beta3_all.deb
sudo apt install ./kanfei_0.1.0.beta3_all.deb
```

The installer creates a Python virtual environment, installs all dependencies, and starts the services. The setup wizard guides you through hardware detection on first launch.

Configuration file: `/etc/kanfei/kanfei.conf`

Verify and manage services:

```bash
sudo systemctl status kanfei-logger kanfei-web
sudo systemctl restart kanfei-logger kanfei-web
```

## Option C: Container-Oriented Setup

The repo includes a `docker-compose.yml` and `Dockerfile`.
Use this if your environment standardizes on container deployment. For serial stations, configure serial device pass-through appropriately. Network stations require no special container configuration beyond network access.

## Operational Notes

- Logger daemon must retain exclusive ownership of the station connection; avoid multiple processes touching the same serial device or polling the same network station.
- For serial stations, ensure the runtime user has access to the serial device (commonly `dialout` group on Debian/Ubuntu).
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
