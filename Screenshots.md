# Screenshots

A visual tour of Kanfei's dashboard, features, and integrations.

Screenshots are organized by area. Each image is captioned with a brief description. To update a screenshot, replace the corresponding file in `images/` using the naming convention below and push to the wiki repo.

**Naming convention**: `images/<section>-<description>.png` (lowercase, hyphens, PNG preferred)

---

## Dashboard

The main dashboard features SVG gauges on a drag-and-resize 12-column grid with weather-driven background imagery.

![Dashboard — dark theme with weather background](images/dashboard-dark.png)

### Sparkline Trends

Tiles can expand to show sparkline trend charts for recent readings.

![Dashboard — sparkline trends](images/dashboard-sparklines.png)

### Light Theme

![Dashboard — light theme](images/dashboard-light.png)

### Classic Instrumental Theme

The brass-and-cream analog aesthetic.

![Dashboard — classic theme](images/dashboard-classic.png)

### Mobile Layout

Responsive layout on phone-width screens with stacked gauge tiles.

![Dashboard — mobile](images/dashboard-mobile.jpeg)

![Dashboard — mobile sparkline popup](images/dashboard-mobile-sparkline.jpeg)

---

## History Charts

Highcharts time-series with selectable sensor, date range, and resolution.

![History chart](images/history-chart.png)

---

## Forecast

Zambretti barometric algorithm blended with NWS API data.

![Forecast page](images/forecast.png)

---

## Astronomy

Sunrise/sunset arc, twilight bands, and moon phase with illumination.

![Astronomy page](images/astronomy.png)

---

## Nowcast

AI-powered hyper-local weather intelligence (optional add-on).

<!-- ![Nowcast page](images/nowcast.png) -->
*Screenshot needed: `images/nowcast.png`*

---

## Spray Advisor

Rule-based go/no-go engine with product thresholds and outcome feedback.

![Spray Advisor page](images/spray-advisor.png)

---

## NWS Alerts

Active alert monitoring for your station location.

<!-- ![NWS alerts](images/nws-alerts.png) -->
*Screenshot needed: `images/nws-alerts.png`*

---

## Setup Wizard

First-run wizard for hardware detection, location, preferences, and admin account creation.

### Step 1: Station

Select hardware type and configure connection settings.

![Setup wizard — station selection](images/setup-wizard-station.png)

Auto-detect confirms the station is reachable.

![Setup wizard — station detected](images/setup-wizard-detect.png)

### Step 2: Location

Set station coordinates and elevation via map or manual entry.

![Setup wizard — location](images/setup-wizard-location.png)

### Step 3: Preferences

Choose display units and enable optional services.

![Setup wizard — preferences](images/setup-wizard-preferences.png)

### Step 4: Account

Create the admin account for Settings and management access.

![Setup wizard — account creation](images/setup-wizard-account.png)

---

## Settings

### Station

Station connection, hardware config, and WeatherLink calibration.

![Settings — station](images/settings-station.png)

### Display

Units, theme, timezone, and weather background settings.

![Settings — display](images/settings-display.png)

### Services

Weather Underground and CWOP/APRS upload integrations.

![Settings — services](images/settings-services.png)

### Bots

Telegram and Discord bot configuration.

![Settings — bots](images/settings-bots.png)

### Alerts

Custom alert threshold configuration.

![Settings — alerts](images/settings-alerts.png)

### Database

Database overview, table stats, and sensor reading compaction.

![Settings — database](images/settings-database.png)

### Backup

Automatic backup scheduling, manual backup, and backup archive management.

![Settings — backup](images/settings-backup.png)

### System

Application logs, password management, and service management commands.

![Settings — system](images/settings-system.png)

---

## About

Project info, software stack, credits, and sponsorship.

![About page](images/about.png)

---

## Telegram Bot

Commands and notifications as seen in the Telegram client.

### Mobile client

![Telegram — /current on mobile](images/telegram-current.jpeg)

### Desktop client

![Telegram — /current on desktop](images/telegram-desktop.png)

---

## Discord Bot

Slash commands and notifications as seen in the Discord client.

![Discord — /current command in channel](images/discord-current.png)

---

## Login

Session authentication login page.

![Login page](images/login.png)

---

## Adding Screenshots

1. Take the screenshot and save as PNG.
2. Name it following the convention: `images/<section>-<description>.png`
3. Place it in the `images/` directory in the wiki repo.
4. Uncomment the `![...]()` image line and remove the *Screenshot needed* placeholder.
5. Commit and push.

To replace an existing screenshot, overwrite the file with the same name — all references update automatically.
