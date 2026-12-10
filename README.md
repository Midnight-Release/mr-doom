# MR Doom

Doom in a web page, with touch controls for phones. The MR Chat app opens it from the arcade machine in its chat rooms,
and it works in any browser too.

- **Engine:** [Chocolate Doom](https://github.com/chocolate-doom/chocolate-doom) compiled to WebAssembly, from
  Cloudflare's [doom-wasm](https://github.com/cloudflare/doom-wasm). GPL-2.0, see [COPYING.md](COPYING.md). This
  repository is the complete source of what's published.
- **Game:** [Freedoom: Phase 1](https://freedoom.github.io/) (BSD license), downloaded when the site is built. No id
  Software game data is used or included.

## Playing

The left stick walks and turns. FIRE shoots, OPEN opens doors and flips switches, GUN changes weapon, and holding SIDE
makes the stick sidestep. MENU, ENTER, MAP and YES are along the top. On a computer, use the arrow keys, Ctrl to fire,
Space to open, Alt to sidestep, `]` and `[` to change weapon and Esc for the menu.

## Changes from doom-wasm

- `src/index.html`: a new page with touch controls and a loading screen. It sends `loading:<n>`, `ready`, `started`
  and `quit` to a React Native web view when it's in one.
- `configure.ac`: no SAFE_HEAP, stack checks or source maps, so it runs well on phones.
- `src/default.cfg`, `src/extra.cfg`: arrow-key layout (WASD clashes with the menu's letter shortcuts), always run, no
  mouse, and keys for the next and previous weapon.
- `.github/workflows/pages.yml`: builds with Emscripten 2.0.20, adds Freedoom, and publishes to GitHub Pages.

## Building

Push to `main`; the workflow builds and publishes. To build by hand you need Emscripten 2.0.20, autoconf, automake and
pkg-config, then run `scripts/build.sh` and put `freedoom1.wad` in `src/`.

## License

Chocolate Doom and this port are distributed under the GNU GPL, version 2. Freedoom is distributed under its own
BSD-style license, published alongside the game as `FREEDOOM-LICENSE.txt`.
