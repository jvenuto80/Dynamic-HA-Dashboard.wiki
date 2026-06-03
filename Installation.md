# Installation

There are two ways to run Glance: as a **Home Assistant add-on** (recommended for
most people) or **locally** for development.

---

## Option 1 — Home Assistant Add-on (Ingress)

Runs on the HA server itself and shows up as the **Glance** panel in the sidebar.
Requires a Supervisor (**HA OS** or **Supervised**). HA Container/Core have no
add-on store and cannot use this.

### One-click

Open the **Add repository** dialog pre-filled in your own HA:

`https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fjvenuto80%2FDynamic-HA-Dashboard`

Then click **Add**.

> The button only *adds the repository* — it does not install the add-on, and on
> some HA/browser versions it just opens the Add-on Store without the dialog. If
> that happens, use the manual steps below.

### Manual (always works)

1. **Settings → Add-ons → Add-on Store**.
2. Top-right **⋮** menu → **Repositories**.
3. Paste and **Add**, then **Close**:
   ```
   https://github.com/jvenuto80/Dynamic-HA-Dashboard
   ```
4. Refresh the store. A new **Glance — HA Dashboard Add-ons** section appears.
5. Open **Glance — HA Dashboard** → **Install** → **Start** → **Open Web UI**
   (it also appears as **Glance** in the sidebar).

> **First install builds from source on your device** (clones the repo + `npm run
> build`), so it can take several minutes and needs internet access.

Next: **[Configuration](Configuration)** for first-time token setup.

### Direct port access (Fully Kiosk Browser, tablets, wall displays)

By default the add-on is served through **Ingress** only (no exposed port — it
inherits HA's authentication). To point a kiosk browser straight at the
dashboard, give it a direct port:

1. Open the add-on → **Configuration** tab. You'll see a **Network** card with a
   row labeled **`3000/tcp`** and an empty box to its left.
2. In that empty box, type the **host port** you want — enter **`3000`** (or any
   other free port).
3. Click **Save**, then **Restart** the add-on.

Then browse to **`http://<home-assistant-ip>:<port>`** — e.g.
`http://192.168.1.10:3000`. Leaving the box **empty** keeps the add-on on Ingress
only (sidebar panel).

> The box on the **left** is the **host** port (the number you type in your
> browser). The **`3000/tcp`** label on the **right** is the container's fixed
> port — don't change it. There is no separate top-level "Network" tab; the card
> lives on the **Configuration** tab (visible once the add-on is started).

---

## Option 2 — Local development

```bash
npm install
npm run dev        # Vite dev server on http://localhost:3000
npm run build      # tsc -b + vite build  → dist/
npm run preview    # serve the production build
```

Strict TypeScript is enforced (`noUnusedLocals`); **the build must be 0 errors.**

Set connection values via `.env` (copy `.env.example` → `.env`) or in the in-app
Settings modal. See **[Configuration](Configuration)**.

---

## Updating the add-on

When a new version is published, the add-on page shows an **Update** button. After
updating, **restart** the add-on so the sidebar panel re-registers (see
**[Troubleshooting](Troubleshooting)** if the panel name looks stale).
