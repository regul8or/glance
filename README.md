# Glance Project Philosophy

Glance turns idle tablets into serene, real-time windows into your home lab — no cloud, no bloat, just insight at a glance

## 🌟 Vision

**Glance turns idle tablets into serene, real-time windows into home lab — no cloud, no bloat, just insight at a glance.**

It is not a generic dashboard.

It is a *personal observatory*: a full-screen, swipeable interface where each **Panel** reveals a facet of your system’s state — time, weather, health, intent — delivered with minimal latency, zero external dependencies, and maximal calm.

> _“It works on my kitchen tablet.”_
> 
> North star. Success metric. Official motto.

## 🔑 Core Principles

### 1. **Trusted LAN Only**

Glance assumes a hardened perimeter. All communication occurs over the local network.

- No TLS in MVP. No auth on MQTT. No internet access required.
- External services (e.g. Immich) are consumed only if *self-hosted* and *LAN-accessible*.

### 2. **MQTT Is the Nervous System**

Real-time data flows over MQTT. Every live panel subscribes; every sensor publishes.

- Topics are configurable, templated, and scoped (e.g., `glance/<device-id>/…`).
- WebSockets (`ws://`) are used — LAN-bound, anonymous.

### 3. **Configuration as Truth**

No magic strings. No hardcoded IPs, ports, or topics.

- All infrastructure (`mqtt.host`, `ws_port`, `base_topic`) lives in `config/global.json`.
- All device behavior (panels, overrides) lives in `config/<device-id>.json`.
- JS core reads config → computes endpoints → connects. Nothing is baked in.

### 4. **Panels, Not Widgets**

A **Panel** is a full-screen, self-contained view (e.g., `clock`, `weather`, `metrics`).

- Panels are *not* drag-and-droppable by end users.
- Panels are authored by *me* — plain HTML/JS/CSS, no framework lock-in.
- Layout, interactivity, and data binding are panel-internal concerns.
- **Structure**: `/panels/<type>/panel.js` + optional `style.css` + `assets/`.

### 5. **Vanilla First, Framework Never**

- ES6+ JavaScript, CSS Grid/Flexbox, native APIs (`wakeLock`, `orientation`, `localStorage`).
- Minimal external libs: `paho-mqtt.js`, `chart.js` — *self-hosted, versioned, audited*.
- **No build step. No bundler. No `node_modules`.**

### 6. **Kiosk by Default, Debuggable by Design**

- Full-screen, landscape-locked, wake-locked on install.
- **Installation gate**: CSS-based (`@media (display-mode: browser)`) shows install banner — no JS detection; PWA hides it.
- Dev mode (`?dev=1`) enables console logs, keyboard nav, config reload.
- Fallback: show last-known values + static clock if MQTT disconnects.

### 7. **Assets Are Explicit, Not Implicit**

- Global assets: `/assets/icons/`, `/assets/fonts/`, `/assets/img/` — predictable, cacheable.
- Panel-local assets: `/panels/<type>/assets/` — co-located, optional, isolated.
- Manifest icons point to `/assets/icons/icon-{192,512}.png`.

### 8. **Start Minimal, Grow Organically**

- MVP proves the loop: config → carousel → panel → MQTT → update.
- New panels are *additive*: drop folder + register in config.
- Backend services (Python) are added only when the frontend demands it.

### 10. **Browser vs Home Screen Experience**  

- URL parameters preserved: `?device=kitchen` → PWA shortcut  
- CSS detects `display-mode: standalone` for kiosk optimizations  
- Service Worker caches essentials for offline static panels

## 🚫 Non-Goals (v1.0)

| Feature | Reason |
|---------|--------|
| User accounts / roles | Overhead. Devices are trusted; config is dev-managed. |
| Mobile (portrait/phone) support | Tablets only — landscape, 10"+ screens. |
| Drag-and-drop layout editor | Too much JS. Layout is intentional, not emergent. |
| OTA updates | Manual `rsync` & refresh is sufficient for personal use. |
| Cloud sync / backup | My NAS is the backup. |
| Internationalization (i18n) | English-first; strings are few and static. But regional settings for time and calendars are buil-it |
| Docker / containerization | I prefer bare-metal Python; Glance frontend is static. |

## 🧩 Architecture Snapshot

```
[Android Tablet]
     │
     ▼
PWA (Chromium, kiosk mode)
 ├─ index.html + manifest.json + sw.js
 ├─ app.js → config loader → carousel → panel mounter
 ├─ style.css (global)
 ├─ assets/
 │   ├── icons/            ← app icons, favicon (pre-generated set)
 │   ├── fonts/            ← optional (e.g., Inter)
 │   └── img/              ← global graphics
 ├─ panels/
 │   └── clock/
 │       ├── panel.js
 │       ├── style.css     ← optional
 │       └── assets/       ← optional
 └─ lib/
     ├─ paho-mqtt.js
     └─ chart.umd.js       ← optional

[HTTP Server]
 ├─ /glance/               → static files
 └─ /glance/config/        → global.json, kitchen.json, …

[Mosquitto]
 └─ listener 9001 (LAN-only, ws, anon; configurable)
     → topics: configured base e.g., glance/<device-id>/#

[Other Services]
 └─ Tunnel Manager, NAS monitor, Immich, etc.
     → publish to configured topics
```

## 📜 License & Scope

- **License**: Think it later — it’s my lab
- **Scope**: Personal use. No team. No budget. Infinite curiosity.
- **Longevity**: Designed to run for years without breaking.
- **Ethos**: *“If it’s not simple, it’s not finished.”*

# Attribution

This project was built using AI-assisted development with Qwen. I told it what to build and the AI did a lot of typing. Commits with AI contributions are marked appropriately because I'm not going to pretend otherwise.
