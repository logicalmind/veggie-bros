# AGENTS.md — Veggie Bros.

Vanilla JS (ES modules) + HTML5 Canvas platformer. **Zero dependencies, no build step, no package.json, no linter/formatter, no test files added to the repo.** All art is procedural (painted in code at 4× a 256×240 logical playfield) — never add image assets. Never use port 8000 (reserved for the splash inference engine).

## Commands

| Task | Command |
| --- | --- |
| Syntax-check a changed file (required after every `src/*.js` edit) | `node --input-type=module --check < src/<file>.js` (must print nothing) |
| Run the game (dev server, default port 8010) | `./serve-local.sh [port]` — detach it; never run in foreground |
| LAN/server for touch testing | `./serve-network.sh [port]` |
| Stop the dev server | `./stop-server.sh [port]` |
| Render-pipeline verification (`tools/hd-verify.mjs`) | Paste into browser DevTools console with server running: `window.__hd = await (0, eval)(await (await fetch('/tools/hd-verify.mjs')).text())` — expect `{"ok":true,...,"seam":{"cam140":true,"cam420":true}}` |

`tools/verify.mjs` (54-check legacy suite) is parked: it cannot run on `main` (digests pin the pre-HD 8-bit atlas; imports the deleted `src/sprites.js`). Gameplay correctness is by playtest + pixel probes recorded in `REALISTIC_STATE.md`.

## Architecture & Boundaries

- `index.html` — page shell; loads `src/main.js` as a module.
- `src/config.js` — constants, palette, `SOLID` tile set. Change here first; other modules import from it.
- `src/terrain.js` (largest, ~1.3k lines) — HD terrain baker, strip LRU, seam contract.
- `src/chars.js` / `props.js` / `fx.js` / `composite.js` — procedural HD art: characters, props, effects, two-pass composite (scene at `SCENE_SCALE` 4 → downscale).
- `src/render.js`, `src/camera.js`, `src/ui.js` — render pipeline, side-scroll camera, HUD/menus.
- `src/player.js`, `src/enemy.js`, `src/items.js` — entity logic (physics, stomping, pickups).
- `src/level.js` (DOM-free parser/tile helpers) + `src/levels.js` (the 3 level maps).
- `src/main.js` — game loop + state machine; `src/input.js` (keyboard + touch), `src/audio.js` (Web Audio synth), `src/pixels.js`.
- `tools/` — dev server (`serve.py`), verifiers. `docs/`, `*.md` at root — design/history docs.

**Boundaries:** level parser (`level.js`) stays DOM-free; UI must not touch physics; art generation lives in chars/props/fx/terrain, not in entity modules. Invariants that must hold forever (checked by hd-verify): scene backing 1024×960, deterministic bakes across `invalidate()`, byte-identical seam contract across strip phases 0/8.

## Conventions

- ES2023, ES modules, JSDoc-typed JS: `jsconfig.json` has `checkJs: true`, `strictNullChecks: false`. Match surrounding style; no build tooling.
- Input: edge-consume pattern for start/pause/mute/restart; keys matched by char AND `e.code`; ignore Cmd/Ctrl/Alt chords (Shift exempt).
- All content original (no Nintendo assets/branding). Names are fixed: Poppy, Turnip Troopers, Bromely, Sunfruit, Mega Berry, Melon Gate.
- `architecture.md` "Deviations" section is the authority where plan docs and code disagree. Its `file:line` citations are stale — locate code by expression, not by number.

## Session Continuity (PROGRESS.md)

- At session start, read `PROGRESS.md` (if present) before proposing changes.
- When finishing a milestone or asked to save progress, **prepend** a dated entry (`## YYYY-MM-DD HH:MM`, local time) to `PROGRESS.md` with **Completed**, **Current State**, **Next Steps**.
- Keep `PROGRESS.md` under ~80 lines: trim/condense older entries, newest first.
- Ongoing HD-graphics log lives in `REALISTIC_STATE.md`; append there for graphics work.
