# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Tetris in vanilla JavaScript + HTML5 Canvas. No dependencies, no `package.json`, no build step, no linter, no tests. The README and UI text are in Spanish; keep user-facing strings in Spanish.

## Running

Open `index.html` directly, or serve statically (e.g. `python -m http.server 8000`, then http://localhost:8000). Verification is manual in the browser.

## Architecture

Three files: `index.html` (DOM + two canvases), `style.css`, and `game.js` (all logic, loaded as a classic script, `'use strict'`).

`game.js` uses module-level mutable state (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `animId`, ...) declared in one `let` line and reset by `init()`. Key points that span the file:

- **Board**: `ROWS × COLS` matrix; `0` = empty, `1–7` = index into `COLORS`/`PIECES` (both are 1-indexed with `null` at index 0).
- **Pieces**: square matrices whose cell values are their own color index. Rotation is `rotateCW` (no per-piece rotation states); `tryRotate` applies simple horizontal kicks `[0,-1,1,-2,2]`.
- **Piece lifecycle**: `lockPiece()` = `merge()` → `clearLines()` → `spawn()`. `spawn()` promotes `next`, draws a new `next`, and calls `endGame()` if the new piece collides. Hard drop, soft drop, and the gravity tick in `loop()` all funnel into `lockPiece()`.
- **Loop**: `requestAnimationFrame` loop accumulates `dropAccum` against `dropInterval`. Pause/game-over use `cancelAnimationFrame(animId)`; resuming resets `lastTime` and calls `loop` directly. `init()` is also the restart handler.
- **Scoring/levels** live in `clearLines()` (`LINE_SCORES[cleared] * level`; level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`). Hard drop adds 2/cell, soft drop 1/cell.

## Gotchas

- Canvas size is hardcoded in `index.html` (`#board` 300×600, `#next-canvas` 120×120). Changing `COLS`, `ROWS`, or `BLOCK` in `game.js` requires updating the `width`/`height` attributes to match (`COLS*BLOCK` × `ROWS*BLOCK`).
- `drawNext` uses a fixed 4×4 cell area with block size 30, tied to the 120×120 canvas.
- The README documents controls/constants in detail; update it if behavior changes.
