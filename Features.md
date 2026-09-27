# Features

## Layout & editing

- **Multiple views/pages** with a left **Sidebar** + **RoomNav**.
- **Edit mode** — drag-and-drop tiles (`@dnd-kit`), add/remove tiles, add/reorder/
  remove scenes per view, reset to defaults. Saved to `layouts.json` (syncs across
  devices on the same host; persists to `/data` on the app).
- **Per-tile settings** (`TileSettings`) — camera entity, links, quick actions,
  flyout config, reverse slider, custom artwork entity, tile size/span.
- **Tile sizes** — by default tiles are compact 1x1; vacuums and covers (with a
  current_position attribute) auto-pick a tall 1x2 to fit their controls. Light
  tiles stay 1x1 even when on (the brightness slider works across the compact
  tile) so toggling a light doesn't reflow the grid. You can override any tile's
  size in **TileSettings** (1x1, 2x1, 1x2, 2x2) — those manual choices are always
  preserved on the auto-sized defaults.
- **Gap-filling layout** — the tile grid uses `grid-auto-flow: dense`, so 1x1
  tiles backfill empty space left by taller (1x2) tiles instead of leaving holes.
- **Compact sections** (Settings → Appearance, on by default) — flows whole room
  sections into a responsive masonry so short sections sit side-by-side and fill
  the screen width instead of each claiming a full-width band with a tall empty
  gap. Section headings and separation stay intact; column count scales with the
  viewport (1 → 4). Turn it off to stack every section full-width.
- **Header layout** — the **People** avatars live in the header's top-right in
  their own glass bubble, level with the **weather** widget. **Scenes** render in
  a card at the **bottom** of the page so the room tiles appear sooner without
  scrolling.
- **Layout export / import** (Settings → Dashboard data) — see
  **[Layout: Backup & Restore](Layout-Backup-and-Restore)**.

## Tiles & cards

- `DeviceTile` — lights, switches, media players, covers, locks, buttons, etc.
  with slide-to-dim, live artwork backgrounds, and per-domain controls.
- `ClimateCards`, `LockCards`, `VacuumCard`, `CameraGrid`, `SensorWidgets`,
  `RoomCard` / `RoomPanel`, `PersonTracker`, `Sparkline`, `ScenePills`.
- `DashboardView` renders a view's scenes + tile grid; `RoomNav` switches rooms.
- `DetailPanel` flyout — full controls, camera feed, history graph, scenes, links.

## Room Summary tiles

A **Room Summary** tile turns a Home Assistant **area** into one card: the room's
temperature, humidity and how many lights are on — e.g. `74.3°F · 68% · 4 lights`
— plus an amber (warning) or red (critical) **badge** when something needs
attention. Tap it for a **room flyout** with Climate, Problems and a Devices list;
tap any row to open that entity's full controls. Several rooms can sit on the
same page. See **[Recipes → Add a Room Summary tile](Recipes#add-a-room-summary-tile)**.

**What counts as "in the room".** Every entity assigned to the area in Home
Assistant — directly, or through its device's area. Disabled and hidden entities
are skipped, and so are **diagnostic / config** entities (a smart plug's chip
temperature, restart buttons, firmware updates), so they never skew the numbers or
clutter the list.

**How the numbers are worked out.**

- **Temperature / humidity** — in order: the sensor you picked in the tile's
  settings → the area's own **Temperature / Humidity sensor** set in Home
  Assistant (Settings → Areas) → the average of the room's sensors (never mixing
  °C with °F).
- **Lights on** — each physical light counts once:
  - **Light groups** (group helpers, including nested ones) aren't counted on top
    of their member lights. A group whose members all live in *other* rooms still
    counts as one light.
  - **Segments** (Govee / WLED "… Segment 001") fold under their main light on the
    same device.
- **Problems** — *critical*: a smoke, gas, moisture (leak) or problem sensor that
  is on. *Warning*: an unavailable light, lock or thermostat. One offline device
  shows as a single warning (`unavailable ×15`), not one per segment.

**Room flyout.** Devices are grouped by type (Lights, Switches, Covers…), with
groups listed first and marked **Group**, folded segments shown as a `+N` badge,
and readable values (`Off`, `100%`, `75.2°F`, formatted dates). Offline entities
are dimmed. By default only controllable types are listed; a footer tells you how
many entities the filter is hiding.

**Per-tile settings** (Edit mode → gear on the tile):

| Setting | Default | What it does |
|---|---|---|
| Room (area) | — | Which HA area the tile summarises. Changing it clears the sensor picks and excludes (they belonged to the old room). |
| Show on tile | all on | Temperature, Humidity, Lights on, Problems. |
| Flag offline lights, locks & thermostats | on | Turn off to stop "unavailable" warnings. |
| Fold light segments under their main entity | on | Turn off to list and count every segment separately. |
| Temperature source / Humidity source | Auto | Pick one of the room's sensors (shown with its current value). |
| Devices list shows | Lights, Switches, Fans, Covers, Locks, Climate, Media, Vacuums | Also available: Cameras, Scenes, Scripts, Buttons, Sensors, Binary sensors, Other. |
| Excluded entities | none | Ignored everywhere on this tile — stats, problems and the devices list. The picker only offers the room's own entities. |

The tile shows the area's **live name** from Home Assistant (renaming the area
renames the tile) unless you type a custom name. Area, device and entity changes
made in Home Assistant appear automatically — no reload needed.

**Performance.** The area data is only downloaded when a Room tile is on the
dashboard or edit mode is open, using Home Assistant's compact
`list_for_display` registry (about 7× smaller than the full list on a large
install). Works with non-admin tokens.

> **Credit.** Room Summary tiles were contributed by
> [@efimofline](https://github.com/efimofline) in
> [#50](https://github.com/jvenuto80/Dynamic-HA-Dashboard/pull/50) (2.2.0).

## Alarm panel card

Add any `alarm_control_panel` entity (Alarmo, UniFi NVR alarm, Ring,
Envisalink, Total Connect, …) from the tile picker.

- **Tile** — a shield icon and the panel's state: **green** when armed, **amber**
  while arming / pending, **pulsing red** when triggered (no pulse with
  reduced motion).
- **Flyout** — tap the tile to arm or disarm:
  - Only the modes the panel supports are offered (**Home / Away / Night /
    Vacation / Custom bypass**), read from its `supported_features`.
  - A **keypad** (numeric codes) or a **code field** (text codes) appears
    automatically when the panel has a code; nothing is shown for code-less
    panels. Disarm always sends the code; arming does only when the panel's
    `code_arm_required` is on. A wrong code shows Home Assistant's error.
  - **Trigger** (panic) is shown only if the panel supports it and needs a
    second tap to fire.
  - "Last changed by" appears when the integration reports it.

## Vacuum control center

The vacuum tile shows the **live map** as its background with battery, status and
quick Clean/Dock buttons; its flyout is a full control center (large live map,
status summary, Clean/Stop/Dock/Locate, suction + cleaning-mode selectors with
friendly **Vac & Mop / Vac / Mop / Vac → Mop** labels, per-room selection with
one-tap clean, and maintenance bars for brushes/filter/sensors). Built for the
Dreame (Tasshack `dreame_vacuum`) integration.

**Add it yourself** by picking any `vacuum.*` entity in the tile picker — the rich
tile + flyout apply automatically, and the map, rooms, modes and consumables are
auto-discovered from the entity's companion `camera.*_map` and `select.*` entities
(it degrades gracefully for non-Dreame vacuums).

## Media & Music Assistant

- **Auto "Now Playing" media view** (`MediaAutoView`, page `kind: 'media'`) —
  automatically lists every media device and shows transport controls only when
  something is actually playing on that device. No manual tile placement needed.
- **Media de-duplication** (`lib/mediaDevices.ts`) — one physical device that
  exposes several `media_player` entities (e.g. an Android TV with ADB + Cast +
  remote) is collapsed to a single entry. The same matching rule feeds the Media
  page, the header subtitle, and the at-a-glance strip so they always agree.
- **Manual merge** — when name heuristics can't tell two entities are the same
  device (abbreviations, possessives), select them in the Media page edit mode
  and **Merge into one**; a badge + split button let you undo. Persists on the
  view (`view.mediaMerge`).
- **Collapse synchronized speaker groups** — when speakers play together as a
  group, the page shows just the **group** card instead of the group plus each
  member. Recognises standard `group_members` groups (Cast / Sonos / Squeezebox),
  **Music Assistant** sync groups (shared `active_queue`), and the silent passive
  speaker outputs an MA group drives — and never hides a lone playing speaker.
  Toggle per page with **Combine grouped speakers** (on by default,
  `view.mediaSplitGroups`).
- **Per-page controls (edit mode)** — type-ahead device filter to show/hide
  devices, a **Small / Medium / Large** tile-size selector (fixed-width columns
  so a lone playing tile doesn't span the page), and a toggle for the Music
  Assistant button.
- **Per-device artwork settings (edit mode)** — each device row has an **image
  icon** ("Artwork and media settings") that opens a popup to toggle **Show
  artwork** and pick an **Artwork source** (a companion `media_player` to borrow
  album art from). Saved per device on the view (`view.mediaOverrides`) and applied
  to every `media_player` merged into that device. See
  **[Recipes → Fix missing media artwork](Recipes#fix-missing-media-artwork)**.
- **Music Assistant search** (`MusicAssistantSearch`) — search the MA library
  (artists, albums, tracks, playlists) from a right-side flyout and tap a result
  to play it on any MA player. The player list is filtered to MA devices via the
  entity registry and narrowed to **only active (available) players**; sync /
  speaker groups remain. Artwork shows by default (opt-out per tile).

### How Music Assistant search works

The **Music Search** tile is a launcher: tapping it opens a right-side flyout
where you search the [Music Assistant](https://www.music-assistant.io/) library
and cast a result to any player — all from the dashboard, without leaving for the
HA media browser.

- **Requirement.** The [Music Assistant](https://www.music-assistant.io/)
  integration must be set up in Home Assistant (it adds the `music_assistant.*`
  services and exposes its players as `media_player.*` entities). Glance
  auto-discovers the integration's config entry — there's nothing to configure in
  the dashboard.
- **Search.** Type a term and (optionally) narrow by type — **All / Artists /
  Albums / Tracks / Playlists / Radio** — set a result **limit**, and toggle
  **Library only** (your own library vs. streaming providers) and **Favourites
  only**. Results come back grouped with artwork and a subtitle (artist / album /
  version). Under the hood this calls the `music_assistant.search` service.
- **Cast.** Pick a player from the dropdown and tap any result to play it
  (`music_assistant.play_media`). Your last-used player is remembered. The player
  list is **only Music Assistant players** (resolved from the entity registry by
  `platform === 'music_assistant'`) and **only active ones** — players you
  disabled in MA drop off, while sync / speaker groups stay.
- **Adding the tile.** In **Edit mode**, add the **Music Search** special tile
  from the tile picker (it appears alongside your entities). On a **Media** page
  you can also toggle the Music Assistant button on/off in the page's edit
  controls. See **[Recipes](Recipes#search-and-cast-with-music-assistant)**.

> **Credit.** The Music Assistant search idea was inspired by
> [fastxl2024/mass-search-card](https://github.com/fastxl2024/mass-search-card).

## Voice & Assist

A floating **microphone button** (bottom-right) opens a chat-style **Home
Assistant Assist** panel (`AssistFlyout`), so you can control your home or ask a
question without leaving the dashboard.

- **Any conversation agent.** Commands go through Home Assistant's
  `conversation/process` API — the same one the HA frontend's Assist box uses — so
  whatever agent your server is configured with (built-in Assist, Home Assistant
  Cloud, or an LLM) answers. Follow-up messages reuse the returned
  `conversation_id`, so context carries across turns.
- **Voice or text.** On browsers that expose speech recognition
  (Chrome/Edge/Safari, over a secure origin) tap the mic and speak, with a live
  transcript; the speech language follows your interface language. Where speech
  isn't available the panel falls back to a text box with a short note.
- **Clear feedback.** Assist's spoken reply is shown as a chat bubble; intents it
  can't fulfil come back as an error-styled bubble.
- **Optional.** Turn the button off in **Settings → Appearance → Assist button**
  (on by default, synced across devices). It's hidden while editing, during
  onboarding, and before the first connection.

## Touch gestures

- **Swipe navigation** — on phone widths (where the sidebar is hidden) swipe left/
  right on the page to move between pages; it wraps around the ends. Swipes that
  begin inside a horizontal carousel (scenes row, camera strip) scroll that
  instead.
- **Pull-to-refresh** (`usePullRefresh`) — on touch screens, drag down from the
  very top of the page to stretch a floating **elastic indicator** with iOS-style
  rubber-band resistance; the arrow winds up as you approach the threshold, arms
  with an accent glow and a haptic tick, and releasing reloads the app (fresh code
  + a clean HA socket — the wall-tablet "unstick it" gesture). Release early and
  it springs back. It only engages at the top of the scroll, yields to swipe
  navigation, and is disabled in edit mode (where a downward drag is tile
  drag-and-drop). Toggle in **Settings → Appearance → Pull to refresh** (on by
  default).

## In-app page management

- **PagesManager** — create, rename, re-icon, reorder, and delete pages directly
  in the app, no layout JSON editing by hand. Each page also has a **board-type**
  selector (**Tiles**, **Sensor graphs**, **NOC (servers)**, **Cameras**, **Now
  Playing**) and **per-page header toggles** to hide the greeting/weather/people.
  See **[Pages & Board Types](Pages-and-Board-Types)** for what each board type does
  and every per-page setting, plus the recipes for
  **[Now Playing](Recipes#switch-a-page-to-now-playing-media)**,
  **[Sensor graphs](Recipes#switch-a-page-to-sensor-graphs)** and
  **[Cameras](Recipes#switch-a-page-to-a-cameras-page)**.
- **NOC (servers) board** — a monitoring page for infrastructure. See the
  dedicated **[NOC / Servers Dashboard](NOC-Servers-Dashboard)** page.
- **Guided onboarding & empty states** — first-run guidance, friendlier
  empty/loading states, and optimistic toggles (tiles respond instantly and
  reconcile with HA).

## Theming

- **4 themes** — Midnight, Slate, OLED Black, Light (Settings modal).
- **Accent color** picker (8 swatches + custom). `applyTheme()` sets
  `--accent-orange`, `--accent-primary`, and an **`--accent-rgb` triplet** so the
  accent recolors the entire UI (no hardcoded orange).
- **Date & time format** — choose how timestamps render (e.g. `MM/DD/YY · 12-hour`,
  `DD/MM/YY · 24-hour`, `YYYY-MM-DD`, or your system locale) and a **duration /
  uptime style** (`3d 4h 23m`, `3:04:23:24`, or words). Everything is drawn in the
  **browser's own timezone**, and uptime/boot sensors are auto-shown as elapsed
  time.
- **Language** — the entire UI ships in seven languages (English, Russian, German,
  French, Polish, Dutch, Spanish) with correct per-language plural rules (CLDR). Switch it in
  Settings → Appearance → Interface language; the choice is remembered per device
  and any untranslated key falls back to English.

## At-a-glance header strip

`GlanceStrip` shows a row of summary buttons (lights on, who's home, climate,
media, etc.). **Fully configurable in edit mode**:

- Pick each button's **metric** (lights/switches/fans/locks/covers/climate/people/media).
- Set a **custom label**.
- Toggle the **flyout** on/off (tap a button to see the entities behind the number).
- Build a per-button **exclude list** — tablet/kiosk screen lights are filtered by
  default so they aren't counted as room lights.

Config persists on the view (`view.glance`) so it syncs across devices. The header
**greeting is dynamic** — it names whoever is actually home from the `person.*`
states (e.g. "Good night, Alex & Sam!" or just one name). When nobody is home
it drops the names entirely and shows only the time-of-day greeting ("Good
morning") — so a user viewing the dashboard while away isn't greeted by name.

## "Premium feel" polish

**Top picks**
- **Album-art color extraction** — dominant color from now-playing artwork tints
  the media tile/flyout glow (`useArtworkColor` + `colorExtract`).
- **Shared-element artwork → flyout** — media artwork morphs into the flyout via
  the View Transitions API.
- **Animated media progress bar / equalizer** on playing media tiles.
- **Haptics + spring press** — a delegated `pointerdown` listener fires
  `navigator.vibrate(8)` on touch/pen taps; tiles snap on `:active`.

**Motion & micro-interactions**
- Spring-physics flyout open (scale + blur-in).
- Staggered tile-entrance cascade on view switch.
- Animated value transitions — count-up temps, smooth brightness fills,
  crossfading album art.
- **Scene color wash** (`lib/sceneWash`) — activating a scene plays a quick
  full-screen wash in that scene's own color. Pick the style in **Settings →
  Appearance → Scene color wash**: **Radial burst** (erupts from the tapped
  scene pill), **Curtain sweep** (a sheet of color drops and dissolves), **Edge
  glow** (the screen edges pulse, bias-light style), or **Off**. Changing the
  style previews it live so you can feel each one before saving.

**Living, ambient feel** (`AmbientBackdrop`)
- **Time-of-day ambiance** — dawn/day/dusk/night gradient tint, refreshed each minute.
- **Weather-reactive backdrop** — rain streaks / snow flakes driven by the weather
  entity; nothing renders for clear weather; lightning during thunderstorms.
- **Live light color** — a light tile's glow matches its real RGB / color-temp.

All animations respect `prefers-reduced-motion: reduce`.
