# Glance — HA Dashboard Wiki

**Glance** is a custom, high-polish Home Assistant dashboard built with **React 19 +
TypeScript + Vite**. It talks directly to Home Assistant over its WebSocket API,
renders a fully editable tile/room layout, and layers on a lot of "premium feel"
motion and ambient effects. It can run as a local dev app **or** as a
Supervisor-managed **Home Assistant app** (sidebar panel via Ingress).

> Repo: https://github.com/jvenuto80/Dynamic-HA-Dashboard

## Start here

- **[Installation](Installation)** — run as an HA app or locally.
- **[Configuration](Configuration)** — connect to HA, no-code setup, themes.
- **[Features](Features)** — tiles, Room Summary tiles, glance strip, media, vacuum, ambient backdrop.
- **[Pages & Board Types](Pages-and-Board-Types)** — what Tiles / Sensor graphs / NOC / Cameras / Now Playing do, and every per-page setting.
- **[Recipes](Recipes)** — quick how-tos: camera on a tile, Room Summary tile, reverse a slider, UniFi NOC.
- **[NOC / Servers Dashboard](NOC-Servers-Dashboard)** — infrastructure monitoring board.
- **[Layout: Backup & Restore](Layout-Backup-and-Restore)** — export/import your dashboard.
- **[Architecture](Architecture)** — source layout and data flow.
- **[App Development](App-Development)** — build, versioning, releasing.
- **[Troubleshooting / FAQ](Troubleshooting)** — common issues.
- **[Screenshots & Motion](Screenshots)** — the full gallery and animation clips.
- **[Contributing](Contributing)** — dev guidelines.

## At a glance

| | |
|---|---|
| **Sidebar panel name** | Glance |
| **App / repo name** | Glance — HA Dashboard |
| **Connection** | Direct WebSocket to Home Assistant |
| **Languages** | English, Russian, German, French, Polish, Dutch, Spanish |
| **Deploy options** | Local Vite dev, or HA app (Ingress) |
| **Layout storage** | `layouts.json` (app: `/data/layouts.json`) |
| **Settings storage** | `localStorage` (per browser/device) |
| **License** | Custom — non-commercial, modify-with-attribution |
