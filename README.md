# Glance

**Document Last Updated**: 2026-10-12  
**Project Status**: Production

A Progressive Web Application that turns idle Android tablets into full-screen dashboards for a home lab. Data flows over the local network via MQTT — no cloud dependency. Swipe between various panels on always-on displays.

## How It Works

```
Tablet (PWA, kiosk mode)
 ├── Reads config from HTTP server (/glance/config/global.json + /config/<device>.json)
 ├── Builds carousel with panels from device config
 ├── Each panel dynamically imports its own module
 ├── Weather panel: MQTT ws://<host>:9001/mqtt → subscribes to forecast topics
 ├── Health monitor runs every 5s → applies opacity/grayscale decay per-panel or per-stream
 └── All JS, CSS, fonts, and icons are self-hosted on the HTTP server

Deployment: rsync ./glance/ <user>@<nas>:/media/www/html/glance/
```

The tablet opens `/glance/` in Chrome. The app loads `global.json` for system defaults, then `<device>.json` for panel layout overrides. The carousel renders one full-screen panel per device swipe gesture. Panels that receive live data through MQTT signal freshness to the health monitor. Unhealthy panels fade over time.

## Requirements

- Android tablet with Chrome (or any PWA-capable browser)
- A local HTTP server to serve static files (e.g., nginx on NAS)
- Mosquitto MQTT broker listening on a LAN WebSocket port (default `192.168.1.98:9001`)

## Quick Start

1. Copy the `glance/` directory to your HTTP server root.
2. Edit `glance/config/global.json` for your MQTT host, timezone, and locale.
3. Add one device config file per tablet (e.g., `kitchen.json`).
4. Install the PWA on each tablet by adding `/glance/` to Chrome Home Screen.

The tablets enter kiosk mode automatically: full screen, landscape locked, wake lock active.

## Usage

Add or remove panels in a device config file. Each panel entry has three fields:

```json
{
  "device_id": "kitchen",
  "panels": [
    { "type": "clock" },
    {
      "type": "weather",
      "config": { "live": true }
    }
  ]
}
```

To deploy changes, run `./sync.sh` for a live sync or `./sync.sh 1` for a dry-run. The script rsyncs the `glance/` directory to the NAS HTTP server over SSH. Refresh the tablet PWA to apply config changes (the web server disables caching for `/glance`).

The tablet must be installed as a PWA first. Browsers without standalone display support show an install gate instead of the app. Configure the device ID via URL parameter (`?device=kitchen`) or accept the stored default from `localStorage`.

## Configuration

### Global config — `glance/config/global.json`

Sets system-wide defaults for all tablets:

- `locale` / `timezone` — date and language format
- `date_format` — weekday, month, day display options
- `time_format` — clock hour12 / hour / minute display options
- `health.tick_ms` / `health.signal_ms` — health monitor tick and panel health-signal interval (ms)
- `fade.start_sec` / `fade.full_sec` / `fade.min_opacity` — default fade control for live panels
- `mqtt.host`, `mqtt.ws_port`, `mqtt.path` — MQTT broker connection
- `kiosk.wake_lock` — keep the screen awake (boolean)
- `kiosk.orientation_lock` — lock screen orientation (`landscape`)
- `kiosk.hide_system_ui` — enter fullscreen and hide status bar (boolean)

### Device config — `glance/config/<device_id>.json`

Per-tablet overrides. A device config contains:

- `device_id` — identifier for this tablet
- `panels` — ordered list of `{ type, config? }` objects
  - `type` — the panel folder name under `panels/`
  - `config.live` — signal health updates (boolean; default false)
  - `config.fade_start_sec` / `config.fade_full_sec` / `config.min_opacity` — fade control for live panels
  - `config.subscriptions` — MQTT topic array for live data streaming
  - `config.icons_path` — base URL for weather icons (weather)
  - `config.max_chart_hours` — hourly chart point cap (weather)
  - `config.max_daily_days` — daily forecast day cap (weather)
  - `config.icon.size` / `config.icon.margin` / `config.icon.bottom_offset` — chart icon layout (weather)
  - `config.chart_font_size` — chart tick font size (weather)
  - `config.weather_props` — properties used for change detection (weather)

The app deep-merges device config into global config. Device values win on conflict. The `device_id` and `panels` fields are not merge candidates — they replace the global defaults entirely.

### Available panels

| Type | Live Data | Purpose |
|------|-----------|---------|
| `clock`        | No  | Static clock with calendar and localization |
| `weather`      | Yes | Current conditions, daily forecast, hourly temperature chart via MQTT |
| `debug`        | No  | Locale and carousel verification for development |

## Repository Structure

```
glance/
├── app.js               # Application core: config loading, panel lifecycle, health monitor
├── index.html           # PWA entry point with install gate
├── manifest.json        # PWA manifest (fullscreen display, icons)
├── style.css            # Global CSS variables, reset, carousel layout
├── config/              # JSON configs — one global + one per device
├── lib/                 # Self-hosted dependencies (Paho MQTT, Chart.js)
├── panels/              # Panel modules — each has panel.js + style.css
│   ├── clock/           # Static clock with locale-aware calendar
│   ├── weather/         # Live weather via MQTT + temperature chart
│   └── debug/           # Locale/carousel verification (dev use only)
└── assets/              # Fonts, icons, images
```

## Attribution

This project was built using AI-assisted development. Claude helped design the architecture. Grok handled documentation and code review. Self-hosted Claude/Qwen agents with local Qwen/Muse LLMs did the implementation work. Commits with AI contributions are marked appropriately.
