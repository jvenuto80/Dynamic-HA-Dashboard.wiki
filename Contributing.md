# Contributing

## Dev setup

```bash
npm install
npm run dev        # Vite dev server on http://localhost:3000
npm run build      # tsc -b + vite build  → dist/
npm run preview    # serve the production build
npm test           # unit tests (vitest)
npm run test:e2e   # Playwright e2e (build first)
```

The e2e suite starts its own `vite preview` on port **4179** with its layout,
settings and connection files in the OS temp dir, so tests that reset the layout
never touch your real `layouts.json`. Build **without** your `.env` token (e.g.
`VITE_HA_TOKEN= VITE_HA_URL= npm run build`) — the i18n tests expect the
first-run onboarding screen, which a baked-in token skips.

## Guidelines

- **Strict TypeScript** (`noUnusedLocals`) — the build **must be 0 errors**. Run
  `npm run build` before committing.
- **Single stylesheet** — all styling/animation lives in `src/styles/theme.css`.
  Use the accent CSS variables (`--accent-rgb`, `color-mix`) rather than
  hardcoding colors so themes/accents recolor correctly.
- **Respect `prefers-reduced-motion: reduce`** for any new animation.
- **One component per surface** under `src/components/`.
- **Keep translations in sync** — all user-facing text lives in `src/i18n.ts`, and
  every locale is typed `const xx: typeof ru`, so adding or changing a key means
  updating all seven languages (en/ru/de/fr/pl/nl/es) or the build fails. Use `t()` for
  new UI strings instead of hardcoding English.
- **Don't commit personal data** — `layouts.json` and
  `my-dashboard-layout.backup.json` are gitignored on purpose.

## Keep docs + wiki in sync

Whenever you change anything users or developers need to know (features, install
steps, architecture, file layout, versions, names, deployment), update **all** of:

- `README.md` (features, architecture, install, settings persistence)
- `addon/README.md` (install guide, first-time setup, layout import/export)
- `addon/CHANGELOG.md` (an entry per app version bump)
- `TODO.md` (mark items done / add new)
- **This wiki** (the relevant pages)

## Versioning

Keep `package.json` and `addon/config.yaml` versions **in sync**. Bump the app
version on every app change. See [App Development](App-Development).

## License

This project uses a custom license: owner **jvenuto80**, **non-commercial**, and
**modify-with-attribution** (derivatives must keep the same terms). See the
`LICENSE` file. By contributing you agree your contributions are licensed under the
same terms.
