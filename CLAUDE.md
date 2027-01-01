# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla-JS Tetris: three files (`index.html`, `style.css`, `game.js`), no dependencies, no `package.json`, no build step, no tests, no linter. Do not introduce a toolchain, bundler, or module system unless asked — "open the file and play" is the point of the project.

## Running

```bash
start index.html                # Windows — opens directly, works fine (no fetch/modules)
python3 -m http.server 8000     # or any static server, then open http://localhost:8000
```

There is nothing to build, install, or test. Verification is manual: open the page, play, check the browser console.

## Architecture

All game logic lives in `game.js` as top-level functions over module-scope mutable state (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `lastTime`, `dropAccum`, `dropInterval`, `animId`, declared in one `let` at game.js:43). The script is a classic (non-module) `<script>`, so every function and constant is a global; there are no exports, classes, or closures to go through.

Key design points that span files:

- **Cell value = piece type = color index.** A board cell or shape cell holds `0` (empty) or `1`–`7`. That same integer indexes both `PIECES` and `COLORS`, whose index `0` entries are deliberately `null` placeholders. Any new piece must keep its own number in every cell of its shape matrix, or it will render with the wrong color.
- **Rotation** is transpose-and-reverse (`rotateCW`), and `tryRotate` applies a simplified wall kick: try x-offsets `[0, -1, 1, -2, 2]` and take the first that doesn't collide. This is not the SRS kick table, so expect non-standard rotation near walls and in O/I-piece spins.
- **Canvas size is hardcoded in HTML, not derived.** `<canvas id="board">` is `300 × 600` to match `COLS × BLOCK` and `ROWS × BLOCK`; `<canvas id="next-canvas">` is `120 × 120`, assuming the 4×4 grid at 30px that `drawNext` draws into. Changing `COLS`, `ROWS`, or `BLOCK` in `game.js` requires editing the matching `width`/`height` attributes in `index.html`.
- **`init()` is the only state-reset path** and doubles as the restart-button handler and the bottom-of-file bootstrap. Any new piece of state must be initialized there, not just declared at line 43.
- **The `loop` body has no `gameOver`/`paused` guard** — it always re-arms `requestAnimationFrame` at the end. Pausing and ending work by calling `cancelAnimationFrame(animId)` from outside the loop (`togglePause`, `endGame`), and `togglePause` resumes by calling `loop(lastTime)` directly after resetting `lastTime`. Because of this, control flow that reaches `endGame` from *inside* a frame (`loop` → `lockPiece` → `spawn` → `endGame`) still schedules another frame. Keep this ordering in mind when touching the loop or the lock/spawn chain.
- **Gravity is accumulator-based**: `dropAccum += dt` each frame, and a row-step fires when it reaches `dropInterval`, which is recomputed on line clears as `max(100, 1000 - (level - 1) * 90)`.
- **HUD updates are explicit.** `updateHUD()` must be called after any change to `score`/`lines`/`level`; the render loop only draws the canvases. The keydown handler calls it unconditionally at the end.

## Conventions

- `'use strict'` at the top of `game.js`; ES6+ syntax, 2-space indent, semicolons.
- All user-facing text (overlays, control labels, `index.html` `lang="es"`) is **Spanish** — match it when adding UI strings. Code identifiers and most comments are English.
- Colors are literal hex values in `COLORS` (`game.js`) and in `style.css`; the two palettes are maintained by hand and share the dark/retro-arcade scheme (`#0f0f17` background, `#7aa2f7` accent).
- `README.md` is a detailed Spanish walkthrough of the mechanics, the game flow, and a table of tunable constants. Update it when behavior, controls, or those constants change.
