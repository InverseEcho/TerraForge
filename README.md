# TerraForge

A minecraft clone made with AI assistance.

# Terraforge — Voxel Edition

A voxel sandbox game ("Zero polygons wasted!"). All styles/scripts are inlined
into `index.html` (a Vite single-file production build — React 19 + Three.js
WebGL voxel renderer), so there are no other asset files to download. The
favicon is an inline data URI; fonts load from Google Fonts.

## Project contents

- **`index.html`** — the complete application (runnable artifact).
- **`app.js`** / **`app.css`** — the beautified source of the inlined bundle and
  styles (handy for editing; `index.html` is the built/runnable artifact).
- **`server.js`** — zero-dependency Node static file server for local preview.
- **`package.json`** — npm scripts.

## Run

```bash
npm start          # or: node server.js
```

Then open `http://localhost:3000` in a browser.

## Changes made

1. **Creative inventory GUI alignment** — the creative catalog grid
   (9 × 40px slots) was left-aligned inside the 404px panel, leaving ~44px of
   dead space on the right and making the panel look bigger than its content.
   The grid is now centered in the panel (`.creative-scroll { justify-content:
   center }`), the "No items found" empty state is centered too, and the
   scrollbar gutter no longer shifts the grid off-center. The grid now aligns
   exactly with the panel and hotbar row.

2. **Chat** — chat is fully working and hardened:
   - The input is explicitly focused whenever chat opens (in addition to
     `autoFocus`), so typing works reliably.
   - Enter sends a message or runs a `/command`; Esc closes chat from the
     input; commands work (`/gamemode`, `/time`, `/weather`, `/tp`, `/give`,
     `/seed`, `/difficulty`, `/fly`, `/locate`, `/heal`).
   - Up/Down arrows navigate previously sent messages (history).

3. **Default skin** — the player's default face texture got a subtle
   improvement: the mouth is now a soft smile instead of a flat line.
