# Kanfei Wiki

Kanfei is a self-hosted weather station platform supporting personal weather stations from multiple manufacturers.
It combines a logger daemon, a FastAPI web app, and a React dashboard with live updates.

## What Kanfei Does

- Polls weather stations via serial, TCP, HTTP, or UDP using pluggable hardware drivers
- Stores readings in SQLite
- Serves a modern browser dashboard with live WebSocket updates
- Provides history charts, astronomy, forecast, alerts, and station controls
- Provides a 2D station map and an optional interactive 3D pressure-field view with radar overlays
- Exposes a versioned public weather-data schema for integrations
- Supports optional AI nowcast and spray advisory workflows

## Project Status

- Current release: `0.1.0~beta26`
- License: GPL-3.0
- Designed for self-hosted Linux deployments, but development tooling is cross-platform

## Quick Links

- [Screenshots](Screenshots)
- [Map View](Map-View)
- [3D Pressure Field](Pressure-Field)
- [Getting Started](Getting-Started)
- [Supported Hardware](Supported-Hardware)
- [Installation and Deployment](Installation-and-Deployment)
- [Architecture](Architecture)
- [Configuration Reference](Configuration-Reference)
- [Feature Flags and Settings Tabs](Feature-Flags-and-Settings-Tabs)
- [API Reference](API-Reference)
- [API Examples](API-Examples)
- [Nowcast System](Nowcast-System)
- [Spray Advisor](Spray-Advisor)
- [Telegram Bot](Telegram-Bot)
- [Discord Bot](Discord-Bot)
- [Operations Runbook](Operations-Runbook)
- [Security and Networking](Security-and-Networking)
- [Troubleshooting](Troubleshooting)
- [Hardware and Connection Troubleshooting](Serial-and-Hardware-Troubleshooting)
- [Upgrade and Migration](Upgrade-and-Migration)
- [Backup and Restore Playbook](Backup-and-Restore-Playbook)
- [Known Limitations and Roadmap](Known-Limitations-and-Roadmap)
- [FAQ](FAQ)
- [Glossary](Glossary)
- [Driver Development](Driver-Development)
- [Development and Contributing](Development-and-Contributing)

## High-Level Architecture

Kanfei uses a two-process backend model:

1. **Logger daemon** (`backend/logger_main.py`)
   - Owns the hardware connection (serial, TCP, HTTP, or UDP)
   - Polls the weather station via the configured driver
   - Writes sensor data to SQLite
   - Exposes IPC commands

2. **Web app** (`backend/app/main.py`)
   - Serves REST API and frontend
   - Relays real-time data to browsers over WebSocket
   - Communicates with logger daemon via IPC

This separation keeps hardware I/O isolated and improves reliability.

## Sponsorship

Kanfei development is sponsored by [Veritas Supera IT Solutions](https://veritassuperaitsolutions.com/).
