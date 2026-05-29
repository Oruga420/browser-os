# NimbusOS

A complete **browser "operating system" in a single self-contained `index.html`** — no build step, no external libraries, no CDN. Open the file in Chrome (or visit the live link) and you get a full desktop: window manager, taskbar, start menu, and 8 apps including **two from-scratch 3D games** rendered by a hand-written software 3D engine.

🌐 **Live:** https://browser-os-khaki.vercel.app

## Features

- **Window manager** — draggable / resizable windows with minimize · maximize · close, focus z-ordering, and a glass taskbar + start menu.
- **8 applications:**
  - 🚗 **Liberty Drive** — a **GTA-style** third-person open-world driver: procedural city, real car physics, AI traffic, collectible cargo, chase camera, speedometer + live minimap.
  - 🚀 **Star Fighter** — a first-person 3D space shooter: warp through a recycling asteroid field, fire, dodge, shield/score/game-over loop.
  - 📝 Notes · 🧮 Calculator · 🎨 Paint (PNG export) · ⌨️ Terminal (real commands) · ⚙️ Settings
  - ⏳ **Chronos** — the special feature (below)
- **Wallpaper engine** — 7 gradient presets (incl. animated Nebula), solid colors, or upload your own image.
- **Software 3D engine** — perspective projection → near-plane clipping → painter's algorithm → flat shading with a light vector and distance fog, drawn on a plain 2D canvas. Zero 3D libraries.

## ⭐ Special feature — Chronos, a desktop time-machine

Most browser-"OS" demos are amnesiac: one refresh wipes everything. **Chronos treats your entire session as a recordable, rewindable document.** It continuously snapshots the full OS state — every open window's app, position & size, your wallpaper, accent color, and notes — into a scrubbable timeline. Slide back (or hit **Restore**) and the whole desktop reassembles itself at that moment. Your latest state also auto-restores on reload, so the OS feels genuinely persistent.

## Run it

Just open `index.html` in a modern browser. Everything (Chronos snapshots, notes, wallpaper, high scores) persists per-browser via `localStorage`.

## Tech

Vanilla HTML + CSS + JavaScript in one file. Deployed as a static site on Vercel with Git-based CI/CD — every push to `main` ships to production automatically.
